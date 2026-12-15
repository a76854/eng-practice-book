---
kernelspec:
  name: book-venv
  display_name: Python 3 (book)
---

# 综合实战：文档查询的分层实现

前面各章已经备好了部件：分层组织与可替换依赖、HTTP 的契约与状态码、持久化与参数化 SQL，以及性能优化的视角。本章用一个文档查询应用把它们装成一条完整链路：看一个 `GET /api/search` 如何穿过路由、服务与仓库三层调用搜索服务，一条收藏如何存入数据库。

```{mermaid}
flowchart LR
    A["GET /api/search?q=..."] --> C["路由层 Controller<br/>读取查询参数并返回响应"]
    C --> S["服务层 Service<br/>组织搜索结果"]
    S --> R["DocumentRepository<br/>调用外部搜索服务"]
    R --> S
    S --> C
    C --> E["200 + 文档列表"]
    F["POST /api/favorites"] --> G["路由层 Controller<br/>解析 doc_id 与映射状态码"]
    G --> H["服务层 Service<br/>检查重复收藏"]
    H --> I["FavoriteRepository<br/>参数化写入 SQLite"]
    I --> H
    H --> G
    G --> J["201 或 409"]
```

## 定义数据模型与接口

分层的第一步是把边界画清楚。搜索返回的是 `Document`；外部搜索与本地收藏是两种不同的数据来源，各自抽象成接口：`DocumentRepository` 负责"搜索结果从哪来"，`FavoriteRepository` 负责"收藏存到哪里"。

```{code-cell} ipython3
from dataclasses import dataclass
from typing import Protocol
from urllib.parse import urlparse

@dataclass
class Document:
    id: str
    title: str
    source: str
    url: str
    content: str

class DocumentRepository(Protocol):
    def search(self, query: str) -> list[Document]: ...

class FavoriteRepository(Protocol):
    def add(self, doc_id: str) -> None: ...
    def remove(self, doc_id: str) -> None: ...
    def list_all(self) -> list[str]: ...
    def exists(self, doc_id: str) -> bool: ...

print("models ready:", Document.__name__)
```

模型与接口就位。两种数据来源各自一个抽象，这是本章的骨架：搜索与收藏可以独立替换、独立测试。

## 搜索仓库

这一层把"搜索"抽象成一次调用。基于 Tavily 的 HTTP API 检索（类名沿用 `WebSearchRepository` 这一抽象命名），把网页结果整理成 `Document`；未配置 key 时返回空。

```{code-cell} ipython3
import os
from tavily import TavilyClient

class WebSearchRepository:
    def __init__(self, api_key: str) -> None:
        self._client = TavilyClient(api_key=api_key) if api_key else None

    def search(self, query: str) -> list[Document]:
        if self._client is None:
            return []
        response = self._client.search(query, max_results=5)
        docs = []
        for r in response.get("results", []):
            docs.append(Document(
                id=r["url"], title=r["title"], source=urlparse(r["url"]).netloc,
                url=r["url"], content=r["content"],
            ))
        return docs

repo = WebSearchRepository(os.environ.get("WEBSEARCH_API_KEY", ""))
print("repository ready:", type(repo).__name__)
```

## 收藏仓库

收藏不能只活在内存里，进程一退出就没了。这一层用标准库 `sqlite3` 实现持久化，沿用第 5 章的参数化占位符，`doc_id` 上挂 `PRIMARY KEY`，把"不重复收藏"从业务规则变成数据库门卫。

```{code-cell} ipython3
import sqlite3
import datetime

class SqliteFavoriteRepository:
    def __init__(self, path: str = ":memory:") -> None:
        self._conn = sqlite3.connect(path, check_same_thread=False)
        self._conn.execute(
            "CREATE TABLE IF NOT EXISTS favorites ("
            " doc_id TEXT PRIMARY KEY,"
            " created_at TEXT NOT NULL"
            ")"
        )
        self._conn.commit()

    def add(self, doc_id: str) -> None:
        self._conn.execute(
            "INSERT INTO favorites (doc_id, created_at) VALUES (?, ?)",
            (doc_id, datetime.datetime.now().isoformat()),
        )
        self._conn.commit()

    def remove(self, doc_id: str) -> None:
        self._conn.execute("DELETE FROM favorites WHERE doc_id = ?", (doc_id,))
        self._conn.commit()

    def list_all(self) -> list[str]:
        rows = self._conn.execute("SELECT doc_id FROM favorites ORDER BY created_at").fetchall()
        return [r[0] for r in rows]

    def exists(self, doc_id: str) -> bool:
        return self._conn.execute("SELECT 1 FROM favorites WHERE doc_id = ?", (doc_id,)).fetchone() is not None

favorite_repo = SqliteFavoriteRepository()
print("favorite repo ready, empty:", favorite_repo.list_all())
assert favorite_repo.list_all() == []
```

收藏存储就绪，初始为空。`PRIMARY KEY` 保证同一文档不会收藏两次，这与第 5 章“约束是数据库执行的门卫”一脉相承。

## Service 层

这一层承载业务规则，不感知 HTTP。搜索时校验关键词、按 URL 去重；收藏时查重。它持有两个依赖：DocumentRepository 与 FavoriteRepository。

```{code-cell} ipython3
class SearchService:
    def __init__(self, repo: DocumentRepository, favorites: FavoriteRepository) -> None:
        self.repo = repo
        self.favorites = favorites

    def search(self, query: str) -> list[Document]:
        q = query.strip()
        if not q:
            return []
        docs = self.repo.search(q)
        seen: set[str] = set()
        unique: list[Document] = []
        for d in docs:
            if d.url not in seen:
                seen.add(d.url)
                unique.append(d)
        return unique

    def add_favorite(self, doc_id: str) -> None:
        if self.favorites.exists(doc_id):
            raise ValueError("已收藏")
        self.favorites.add(doc_id)

    def list_favorites(self) -> list[str]:
        return self.favorites.list_all()

service = SearchService(repo, favorite_repo)

assert service.search("  ") == []   # 空关键词拦截

service.add_favorite("https://docs.pydantic.dev/latest/concepts/models/")
print("favorites after add:", service.list_favorites())
assert len(service.list_favorites()) == 1

try:
    service.add_favorite("https://docs.pydantic.dev/latest/concepts/models/")
except ValueError as e:
    print("重复收藏被拦截:", e)

print("service ready")
```

Service 不 import HTTP 模块，只面对两个接口。搜索与收藏的业务规则都落在这里，Controller 与两个数据源各司其职。

## Controller 层

最上面一层只做 HTTP 翻译。搜索成功回 200；收藏成功回 201、重复回 409。

```{code-cell} ipython3
from fastapi import FastAPI, HTTPException
from fastapi.testclient import TestClient
from pydantic import BaseModel

class FavoriteIn(BaseModel):
    doc_id: str

class DocOut(BaseModel):
    id: str
    title: str
    source: str
    url: str
    content: str

app = FastAPI(title="Doc Search API")

@app.get("/api/search", response_model=list[DocOut])
def search(q: str = ""):
    docs = service.search(q)
    return [DocOut(id=d.id, title=d.title, source=d.source, url=d.url, content=d.content) for d in docs]

@app.post("/api/favorites", status_code=201)
def add_favorite(payload: FavoriteIn):
    try:
        service.add_favorite(payload.doc_id)
    except ValueError as e:
        raise HTTPException(status_code=409, detail=str(e))
    return {"doc_id": payload.doc_id, "favorited": True}

@app.get("/api/favorites")
def list_favorites():
    return service.list_favorites()

print("routes:", [r.path for r in app.routes if getattr(r, "path", "").startswith("/api")])
```

路由函数又薄又清晰：不碰数据库、不发外部请求，只负责把 HTTP 的进出翻译好。业务错误 `ValueError("已收藏")` 在这里被映射成 409。

## 一个请求的完整往返

最后用 TestClient 走一遍：搜索走 WebSearch（未配置 key 时返回空），收藏落进 SQLite。

```{code-cell} ipython3
client = TestClient(app)

r1 = client.get("/api/search", params={"q": "python pydantic"})
print("搜索:", r1.status_code, "返回", len(r1.json()), "条")
assert r1.status_code == 200

r2 = client.get("/api/search", params={"q": "  "})
print("空关键词:", r2.status_code, len(r2.json()))
assert r2.status_code == 200
assert r2.json() == []

r3 = client.post("/api/favorites", json={"doc_id": "https://docs.pydantic.dev/"})
print("收藏:", r3.status_code)
assert r3.status_code == 201

r4 = client.post("/api/favorites", json={"doc_id": "https://docs.pydantic.dev/"})
print("重复收藏:", r4.status_code, r4.json()["detail"])
assert r4.status_code == 409

r5 = client.get("/api/favorites")
print("收藏列表:", r5.json())
assert "https://docs.pydantic.dev/" in r5.json()

# 收藏确实写进了数据库，而不只是返回里出现
assert favorite_repo.exists("https://docs.pydantic.dev/")
print("收藏已持久化到 SQLite")
```

一个 `GET /api/search` 从 TestClient 发出，经路由层翻译、服务层编排、搜索返回结果；一条 `POST /api/favorites` 落进 SQLite，从数据库层也能查回。

## 小结

| 视角 | 这一章用到了什么 |
|---|---|
| 分层 | Controller 薄、Service 厚、依赖抽象沿边界替换（DocumentRepository 与 FavoriteRepository）|
| HTTP | GET 查询、POST 创建，状态码表达责任（200 / 201 / 409）|
| 持久化 | 参数化 SQL 防注入，`PRIMARY KEY` 约束在库层兜底收藏不重复 |
| 并发视角 | 本章调用均为串行，便于跟读；多源聚合需要提速时，再按并发模型的选型引入并发（如用 `asyncio` 并发等待外部接口）；CPU 密集计算才考虑多进程并行 |
