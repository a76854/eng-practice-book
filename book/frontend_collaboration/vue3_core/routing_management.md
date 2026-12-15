---
kernelspec:
  name: book-venv
  display_name: Python 3 (book)
---

# 路由与页面切换

文档搜索应用不止一个页面：搜索页、文档详情页、收藏页、登录页。这一节把路由装起来，让页面之间能切换、能带参数、能拦截未登录用户，登录后还能回到原来想去的页面。

## 换页面不刷新

传统的多页网站，每点一个链接都向服务器要一个新 HTML，整页重新加载，导航栏闪一下，已经拿到的数据也没了。

单页应用把“换页面”交给浏览器里的路由：地址变了，只换中间那块内容，导航栏、登录态、已经请求过的数据都还在。

| | 多页应用 | 单页应用 |
|---|---|---|
| 站内跳转 | 向服务器要新页面 | 浏览器内换组件 |
| 浏览器刷新 | 整页重来 | 整页重来 |
| 状态 | 丢失 | 站内跳转时保留 |

## 建路由表

先装路由：

```bash
npm install vue-router@4
```

约定两个目录：

```text
src/
├── router/
│   └── index.js      # 路由表与守卫
└── views/
    ├── SearchView.vue
    ├── DocDetail.vue
    ├── FavoritesView.vue
    ├── LoginView.vue
    └── NotFound.vue
```

路由表就是一张“地址到组件”的表。下面这份可以直接用，包含重定向、动态参数、登录标记与兜底：

```javascript
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import SearchView from '../views/SearchView.vue'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', redirect: '/search' },
    { path: '/search', name: 'search', component: SearchView },
    {
      path: '/docs/:id',
      name: 'doc',
      component: () => import('../views/DocDetail.vue'),
    },
    {
      path: '/login',
      name: 'login',
      component: () => import('../views/LoginView.vue'),
    },
    {
      path: '/favorites',
      name: 'favorites',
      component: () => import('../views/FavoritesView.vue'),
      meta: { requiresAuth: true },
    },
    {
      path: '/:pathMatch(.*)*',
      name: 'not-found',
      component: () => import('../views/NotFound.vue'),
    },
  ],
})

export default router
```

字段的含义：

| 字段 | 作用 |
|---|---|
| `path` | 地址，`/docs/:id` 里的 `:id` 是动态参数 |
| `name` | 给路由起名，跳转时可以按名字跳，不写死路径 |
| `component` | 这个地址显示哪个组件 |
| `redirect` | 访问这个地址时转到别处 |
| `meta` | 自定义信息，守卫可以读，比如 `requiresAuth` |
| `() => import(...)` | 访问到这条路由时才加载代码，首屏更快 |

三点说明。第一，首页只用第一条做重定向，`/` 打开即进搜索页。第二，`meta.requiresAuth` 只是一个标记，真正拦人的是后面要写的守卫。第三，最后一条是兜底，所有没匹配上的地址都进 `NotFound`，避免用户看到空白页。`NotFound` 本身很简单，给一个回搜索页的链接即可。

## 在入口挂上路由

```javascript
// src/main.js
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

createApp(App).use(router).mount('#app')
```

`app.use(router)` 在 `mount` 之前调用。挂上之后，任何组件里都能用 `useRoute` 读地址、用 `useRouter` 跳转。

## router-link 与 router-view

在 `App.vue` 里放导航和占位：

```vue
<template>
  <nav>
    <router-link to="/search">搜索</router-link>
    <router-link to="/favorites">收藏</router-link>
    <router-link to="/login">登录</router-link>
  </nav>
  <router-view />
</template>
```

`router-link` 生成站内链接，点击不会刷新整页；`router-view` 是占位符，当前地址对应的组件就显示在这里。两个各管一件事，缺一不可。

`router-link` 自带一个好处：当前地址匹配时，会给链接加上 `router-link-active` 类名，可以直接写样式：

```vue
<style scoped>
nav a {
  margin-right: 12px;
}
nav a.router-link-active {
  font-weight: bold;
}
</style>
```

跳转到详情页时要带上文档编号，用对象写法把参数拼好：

```vue
<router-link :to="{ name: 'doc', params: { id: doc.id } }">
  {{ doc.title }}
</router-link>
```

按名字跳的好处是路径改了也不怕，模板里不用到处改字符串。

## 读参数与跳转

详情页要读地址里的编号，脚本里跳转用 `router.push`。下面是一份能直接用的详情页：

```vue
<!-- src/views/DocDetail.vue -->
<script setup>
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

const id = computed(() => route.params.id)
const keyword = computed(() => route.query.keyword || '')

function goBack() {
  router.push('/search')
}

function goFavorite() {
  router.push({ name: 'favorites' })
}
</script>

<template>
  <h2>文档 {{ id }}</h2>
  <p>来自搜索：{{ keyword }}</p>
  <button @click="goBack">返回搜索</button>
  <button @click="goFavorite">去收藏</button>
</template>
```

两个名字很像，注意区分：

| 写法 | 拿到的 | 用途 |
|---|---|---|
| `useRoute()` | 当前路由对象 | 读 `params`、`query` |
| `useRouter()` | 路由器实例 | 执行 `push`、`replace`、`back` |

`/docs/42?keyword=pydantic` 这样的地址，`route.params.id` 是 `42`，`route.query.keyword` 是 `pydantic`。路径里的参数用 `params` 读，问号后面的用 `query` 读。

注意一个细节：从 `/docs/1` 点到 `/docs/2`，组件不会重建，只是地址变了。用 `computed` 包一层 `route.params.id`，模板会自动更新；如果在 `setup` 里只读一次就存进普通变量，切文档时页面不会变。

脚本里跳转有三种常用写法：

| 写法 | 效果 |
|---|---|
| `router.push('/search')` | 跳到搜索页，留下历史记录，可后退 |
| `router.push({ name: 'favorites' })` | 按名字跳，路径改了也不用改调用处 |
| `router.replace('/login')` | 跳过去但不留历史，适合登录成功后的替换 |

## 登录守卫

跳转之前先检查有没有令牌，没有就送去登录页。完整的守卫要管两个方向：未登录不许进受保护页，已登录不必再进登录页。

登录态放在 Pinia 的 `auth` store 里（下一节细讲）。在引入之前，先用一个极小的响应式模块共享令牌，避免组件直接读 `localStorage` 却收不到更新：

```javascript
// src/auth.js
import { ref } from 'vue'

export const token = ref(localStorage.getItem('token') || '')

export function setToken(value) {
  token.value = value
  localStorage.setItem('token', value)
}

export function clearToken() {
  token.value = ''
  localStorage.removeItem('token')
}
```

守卫与导航栏都读同一个 `token` ref：

```javascript
// src/router/index.js，放在 createRouter 之后
import { token } from '../auth'

router.beforeEach((to) => {
  if (to.meta.requiresAuth && !token.value) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }
  if (to.name === 'login' && token.value) {
    return '/search'
  }
})
```

`beforeEach` 在每次跳转前执行，`to` 是目标路由。返回一个地址表示重定向，返回 `undefined` 表示放行。

第一次重定向里多带了一个 `redirect` 参数，记下用户本来想去哪。登录页用它跳回去：

```vue
<!-- src/views/LoginView.vue -->
<script setup>
import { ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { setToken } from '../auth'

const route = useRoute()
const router = useRouter()
const username = ref('')
const password = ref('')
const message = ref('')

async function login() {
  const resp = await fetch('/api/login', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ username: username.value, password: password.value }),
  })
  if (!resp.ok) {
    message.value = '用户名或密码不对，再试一次'
    return
  }
  const data = await resp.json()
  setToken(data.token)
  router.replace(route.query.redirect || '/search')
}
</script>

<template>
  <h2>登录</h2>
  <input v-model="username" placeholder="用户名" />
  <input v-model="password" type="password" placeholder="口令" />
  <button @click="login">登录</button>
  <p v-if="message">{{ message }}</p>
</template>
```

整个闭环是：未登录访问 `/favorites`，守卫记下 `redirect=/favorites` 并送到 `/login`；登录成功后读出 `redirect` 跳回去。已登录的人再打开 `/login`，守卫直接送回 `/search`。

导航栏也要跟着登录态变，不然用户不知道自己是谁：

```vue
<!-- src/App.vue -->
<script setup>
import { computed } from 'vue'
import { useRouter } from 'vue-router'
import { clearToken, token } from '../auth'

const router = useRouter()
const authed = computed(() => !!token.value)

function logout() {
  clearToken()
  router.push('/login')
}
</script>

<template>
  <nav>
    <router-link to="/search">搜索</router-link>
    <router-link to="/favorites">收藏</router-link>
    <button v-if="authed" @click="logout">退出</button>
    <router-link v-else to="/login">登录</router-link>
  </nav>
  <router-view />
</template>
```

守卫里常用的三种写法汇总：

| 场景 | 写法 |
|---|---|
| 未登录拦截并记住来源 | `return { name: 'login', query: { redirect: to.fullPath } }` |
| 已登录不进登录页 | `if (to.name === 'login' && token) return '/search'` |
| 直接放行 | 不返回任何值 |

要记住一点：前端守卫只是让用户少走一趟，真正的安全由后端校验令牌。只靠前端拦，改一下浏览器存储就绕过去了。

## 常见错误

| 现象 | 原因 | 处理 |
|---|---|---|
| 页面只有导航，没有内容 | 忘了写 `<router-view />` | 在 `App.vue` 里补上 |
| 点击链接整页刷新 | 用了 `<a href>` 而不是 `router-link` | 改成 `<router-link to="...">` |
| 刷新后 404 | history 模式需要服务器回退 | 开发期由 Vite 处理，部署时配 Nginx `try_files` |
| `useRoute` 报错 | 在路由外调用 | 只能在 `setup` 里或组件内使用 |
| 参数拿不到 | 用了 `route.query` 读路径参数 | 路径参数用 `params`，问号后面的用 `query` |
| 切文档页面不变 | 地址变了但组件没重建 | 用 `computed` 包住 `route.params.id` |
| 登录后回不到原页面 | 登录页没读 `redirect` | 用 `route.query.redirect \|\| '/search'` 跳回去 |

## 动手改一改

1. 加一个 `/about` 页面，并在导航里加链接。
2. 详情页加一个“下一条”按钮，点击后编号加一，地址跟着变，观察页面是否自动更新。
3. 把登录守卫的 `localStorage` 改成从 `auth` store 里读 `token`，对比两种写法的区别。
4. 退出后访问 `/favorites`，确认是否先到登录页，登录后是否回到收藏页。

## 本节小结

- 路由是一张“地址到组件”的表，`createRouter` 建表，`app.use(router)` 挂到应用上。
- `router-link` 负责跳转，`router-view` 负责显示当前页面，切换时不刷新整页。
- 路径里的参数用 `route.params` 读，问号后面的用 `route.query` 读；同组件切参数时用 `computed` 跟踪。
- 守卫在跳转前执行，管两个方向：未登录拦下并记住来源，已登录不再进登录页，真正的安全仍由后端负责。
