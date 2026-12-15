---
kernelspec:
  name: book-venv
  display_name: Python 3 (book)
---

# 跨组件共享状态

搜索词、搜索结果、收藏列表、登录令牌，这些数据在多个页面都要用。用 props 一层层往下传，中间每加一个组件就要多传一次。这一节用三个小仓库把它们分开存，谁用谁取。

## 共享状态的场景

文档搜索应用里有三份数据天然要跨页面共享：

| 数据 | 谁在用 | 为什么不能各存各的 |
|---|---|---|
| 登录令牌与用户 | 导航栏、路由守卫、收藏页 | 刷新后不能掉线，各存各的会互相打架 |
| 关键词与搜索结果 | 搜索页、详情页返回 | 从详情页返回时不该丢结果 |
| 收藏列表 | 结果卡片上的收藏按钮、收藏页 | 卡片点了收藏，收藏页要立刻看到 |

这类“多个组件都要读、都可能改”的数据，交给 Pinia 管。判断标准可以简化成一句：数据只在一个组件里用，用 `ref`；要在多个页面之间共享，放进 store。

三个 store 各管一摊，名字与实验四一致：

| 文件 | 管什么 | 要点 |
|---|---|---|
| `stores/auth.js` | 令牌与用户 | 从 `localStorage` 恢复，退出时清理 |
| `stores/documents.js` | 关键词、列表、加载与错误 | 过滤逻辑收在 Getter 里 |
| `stores/favorites.js` | 收藏列表 | 增删各一个 Action，查重用 Getter |

## 装 Pinia

```bash
npm install pinia
```

挂到应用上，和路由一起：

```javascript
// src/main.js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import router from './router'

createApp(App).use(createPinia()).use(router).mount('#app')
```

`createPinia()` 要在 `mount` 之前调用，`use` 的顺序不影响功能。挂上之后，组件里调用 `useXxxStore()` 就能拿到同一份数据。

## 存登录态的 store

登录态要过两关：刷新后还在，退出后清干净。`localStorage` 负责持久，store 负责读写：

```javascript
// src/stores/auth.js
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'

export const useAuthStore = defineStore('auth', () => {
  const token = ref(localStorage.getItem('token') || '')
  const user = ref(localStorage.getItem('user') || '')

  const isAuthed = computed(() => token.value !== '')

  async function login(username, password) {
    const resp = await fetch('/api/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ username, password }),
    })
    if (!resp.ok) {
      return false
    }
    const data = await resp.json()
    token.value = data.token
    user.value = username
    localStorage.setItem('token', data.token)
    localStorage.setItem('user', username)
    return true
  }

  function logout() {
    token.value = ''
    user.value = ''
    localStorage.removeItem('token')
    localStorage.removeItem('user')
  }

  return { token, user, isAuthed, login, logout }
})
```

`defineStore` 的第一个参数是 store 的名字，必须唯一；第二个参数是一个函数，写法与组件的 `<script setup>` 一样：用 `ref` 存数据、`computed` 算派生、普通函数做操作，最后把要暴露的东西 `return` 出去。

登录页用它之后，上一节手写的 `fetch` 就可以收进 store，组件只保留表单与跳转：

```vue
<!-- src/views/LoginView.vue -->
<script setup>
import { ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useAuthStore } from '../stores/auth'

const route = useRoute()
const router = useRouter()
const auth = useAuthStore()
const username = ref('')
const password = ref('')
const message = ref('')

async function onLogin() {
  const ok = await auth.login(username.value, password.value)
  if (!ok) {
    message.value = '用户名或密码不对，再试一次'
    return
  }
  router.replace(route.query.redirect || '/search')
}
</script>

<template>
  <h2>登录</h2>
  <input v-model="username" placeholder="用户名" />
  <input v-model="password" type="password" placeholder="口令" />
  <button @click="onLogin">登录</button>
  <p v-if="message">{{ message }}</p>
</template>
```

导航栏与路由守卫都读 `isAuthed`，不再各自去翻 `localStorage`：

```vue
<!-- src/App.vue 片段 -->
<script setup>
import { useRouter } from 'vue-router'
import { useAuthStore } from './stores/auth'

const router = useRouter()
const auth = useAuthStore()

function onLogout() {
  auth.logout()
  router.push('/login')
}
</script>

<template>
  <nav>
    <router-link to="/search">搜索</router-link>
    <router-link to="/favorites">收藏</router-link>
    <button v-if="auth.isAuthed" @click="onLogout">退出</button>
    <router-link v-else to="/login">登录</router-link>
  </nav>
  <router-view />
</template>
```

## 存搜索结果的 store

搜索页要管四样数据：关键词和原始列表，以及加载态和错误态。过滤结果是派生值，放在 Getter 里，组件只负责展示：

```javascript
// src/stores/documents.js
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'

export const useDocumentsStore = defineStore('documents', () => {
  const keyword = ref('')
  const items = ref([])
  const loading = ref(false)
  const error = ref('')

  const filtered = computed(() => {
    const word = keyword.value.trim()
    if (!word) {
      return items.value
    }
    return items.value.filter((doc) => doc.title.includes(word))
  })

  const isEmpty = computed(() => !loading.value && filtered.value.length === 0)

  async function load() {
    loading.value = true
    error.value = ''
    try {
      const resp = await fetch(`/api/search?q=${keyword.value}`)
      items.value = await resp.json()
    } catch (e) {
      error.value = '搜索失败，稍后重试'
    } finally {
      loading.value = false
    }
  }

  return { keyword, items, loading, error, filtered, isEmpty, load }
})
```

组件里只剩绑定与事件转发，过滤算法不在组件里：

```vue
<!-- src/views/SearchView.vue -->
<script setup>
import { onMounted } from 'vue'
import { useDocumentsStore } from '../stores/documents'

const docs = useDocumentsStore()

onMounted(() => {
  docs.load()
})
</script>

<template>
  <input v-model="docs.keyword" placeholder="输入关键词" @input="docs.load()" />
  <p v-if="docs.loading">加载中</p>
  <p v-else-if="docs.error">{{ docs.error }}</p>
  <p v-else-if="docs.isEmpty">没有找到结果</p>
  <ul v-else>
    <li v-for="doc in docs.filtered" :key="doc.url">{{ doc.title }}</li>
  </ul>
</template>
```

加载中、出错、空列表三态各有一句文案，不能混在一起，这是实验四验收时要逐项检查的。

## 存收藏的 store

收藏列表的增删改都收在 Action 里，组件只调动作，不直接改数组：

```javascript
// src/stores/favorites.js
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'

export const useFavoritesStore = defineStore('favorites', () => {
  const items = ref([])

  const count = computed(() => items.value.length)

  function has(doc) {
    return items.value.some((item) => item.url === doc.url)
  }

  function add(doc) {
    if (!has(doc)) {
      items.value.push(doc)
    }
  }

  function remove(doc) {
    items.value = items.value.filter((item) => item.url !== doc.url)
  }

  function toggle(doc) {
    if (has(doc)) {
      remove(doc)
    } else {
      add(doc)
    }
  }

  return { items, count, has, add, remove, toggle }
})
```

结果卡片与收藏页共用这一份 `items`。在搜索页点了收藏，切到收藏页立刻能看到，因为 store 是单例：

```vue
<!-- src/views/FavoritesView.vue -->
<script setup>
import { useFavoritesStore } from '../stores/favorites'

const favs = useFavoritesStore()
</script>

<template>
  <h2>我的收藏（{{ favs.count }}）</h2>
  <p v-if="favs.count === 0">还没有收藏，先去搜索页逛逛</p>
  <ul v-else>
    <li v-for="doc in favs.items" :key="doc.url">
      {{ doc.title }}
      <button @click="favs.remove(doc)">取消收藏</button>
    </li>
  </ul>
</template>
```

## 解构会丢响应

下面这种写法是错的：

```javascript
const { keyword, filtered } = useDocumentsStore()   // 解构后失去响应
```

解构出来的是当时的值，后续 store 变了，`keyword` 不会跟着变。两种改法：

```javascript
// 写法一：不解构，统一用 store.xxx
const docs = useDocumentsStore()
console.log(docs.keyword)

// 写法二：确实想解构，用 storeToRefs
import { storeToRefs } from 'pinia'
const docs = useDocumentsStore()
const { keyword, filtered } = storeToRefs(docs)
```

注意 `storeToRefs` 只处理 state 和 getter；action 是函数，直接从 `store` 上取，比如 `docs.load()`。

## 三部分的分工

| 部分 | 写法 | 作用 | 例子 |
|---|---|---|---|
| state | `ref(...)` | 存原始数据 | `keyword`、`items`、`token` |
| getter | `computed(...)` | 由 state 算出的派生值 | `filtered`、`isAuthed`、`count` |
| action | `function(...)` | 改 state、发请求 | `load()`、`login()`、`toggle()` |

约定是：跨组件的状态变更收进 action；表单的 `v-model` 是例外，它直接写 store 的 `keyword`，换来输入框的简洁。若要求所有写入都可追踪，就改用 `:value` 加 `@input` 调用 action。这样“数据怎么变的”都写在 store 里，出问题只看一个文件。

对比一下两种写法：

```javascript
// 不推荐：组件里直接改
docs.items = await fetch(...).then((r) => r.json())

// 推荐：交给 action
await docs.load()
```

为什么拆成三个 store，而不是一个大 store 全装下。三个理由：登录态要持久化，搜索结果是临时数据，收藏列表以后可能换后端接口。混在一起，改一处要读完全部；分开后，每个文件只讲一件事。

Pinia 里的数据只在内存里，刷新页面就没有了。登录态这类要过刷新，写 `localStorage`；搜索结果这类临时数据，刷新后重新请求即可。需要长期保存的业务数据，最终以服务端为准。

## 常见错误

| 现象 | 原因 | 处理 |
|---|---|---|
| 页面不随 store 更新 | 解构丢了响应 | 用 `store.xxx` 或 `storeToRefs` |
| `useAuthStore` 报错 | 组件外调用，或没装 Pinia | 在 `setup` 里调用，确认 `app.use(createPinia())` |
| 刷新后登录态没了 | 只写了 `ref`，没写 `localStorage` | 登录成功时写入，初始化时读回 |
| 退出后还能进收藏页 | 守卫读的不是 store | 守卫与导航栏统一读 `isAuthed` |
| 两个组件数据不一致 | store 名重复或各建实例 | store 名唯一，统一从一个文件导出 |
| 过滤逻辑散在组件里 | 在模板里写 `filter` | 收进 Getter，组件只读 `filtered` |

## 动手改一改

1. 给 `documents` 加一个 `history` 数组，记录最近搜索过的五个关键词。
2. 在导航栏显示收藏数，让用户在任何页面都能看到。
3. 给 `auth` 的 `login` 加上连续失败三次后锁定一分钟的逻辑，状态存在 store 里。
4. 把 `favorites` 的增删改成调后端接口，失败时回退本地并给出提示。

## 本节小结

- 多个组件都要读写的数据，放进 Pinia，不要用 props 一层层传。
- 按领域拆成三个 store：登录态管持久，搜索结果管三态与过滤，收藏管增删。
- 一个 store 用 `defineStore` 定义，`ref` 存 state、`computed` 做 getter、函数做 action。
- store 是单例，任何组件拿到的都是同一份数据；组件通过 action 改数据，不直接改 state。
