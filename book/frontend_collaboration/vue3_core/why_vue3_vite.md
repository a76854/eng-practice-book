---
kernelspec:
  name: book-venv
  display_name: Python 3 (book)
---

# 第一个 Vue 页面

这一节不装任何工具，先写一个能点的页面，再逐行解释它为什么能自动更新。看完这一节，你应该能独立改出一个"加一、减一、清零"的计数器。

## 先跑起来

新建一个文件 `hello.html`，把下面整段粘进去：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>第一个 Vue 页面</title>
  <style>
    body { font-family: sans-serif; padding: 24px; }
    button { padding: 6px 14px; margin-right: 8px; }
  </style>
</head>
<body>
  <div id="app">
    <p>你好，{{ name }}</p>
    <p>点了 {{ count }} 次</p>
    <button @click="increase">点我</button>
    <button @click="reset">清零</button>
  </div>

  <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
  <script>
    const { createApp, ref } = Vue

    createApp({
      setup() {
        const name = ref('Vue')
        const count = ref(0)

        function increase() {
          count.value++
        }

        function reset() {
          count.value = 0
        }

        return { name, count, increase, reset }
      },
    }).mount('#app')
  </script>
</body>
</html>
```

双击用浏览器打开。你应该看到两行文字和两个按钮：

1. 第一行显示"你好，Vue"。
2. 第二行显示"点了 0 次"。
3. 点"点我"，数字加一；点"清零"，回到 0。

整个过程没有 `getElementById`，也没有 `innerHTML`。页面上的数字是跟着 `count` 自己变的。

## 三块代码的分工

这份文件可以分成三块，对应 Vue 的三个基本概念：

| 区块 | 代码 | 作用 |
|---|---|---|
| 模板 | `<div id="app">` 里的内容 | 描述页面长什么样，用 `{{ }}` 取值、用 `@click` 绑事件 |
| 逻辑 | `setup()` 里 | 定义数据（`ref`）与函数（`increase`、`reset`） |
| 挂载 | `.mount('#app')` | 把逻辑接到模板上，接哪个元素由选择器决定 |

`<script src="...vue.global.js">` 这一行从网上加载 Vue 本身。它必须在你自己那段 `<script>` 之前，否则会报 `Vue is not defined`。

## 逐行看这个页面

| 代码 | 作用 |
|---|---|
| `<div id="app">` | 挂载点，Vue 只接管这个元素内部 |
| `{{ name }}` | 插值，把变量的值放进页面 |
| `{{ count }}` | 同上，值变了这里会自动更新 |
| `@click="increase"` | 点击时调用 `increase` 函数 |
| `createApp({...})` | 创建一个 Vue 应用 |
| `setup()` | 写数据与函数的地方 |
| `ref(0)` | 把值包成响应式的，改了页面会跟着变 |
| `return {...}` | 把模板要用的东西交出去 |
| `.mount('#app')` | 把应用挂到 `#app` 这个元素上 |

两个新手最容易卡住的地方：

1. **模板里写 `count`，JavaScript 里写 `count.value`。** `ref` 返回的是一个盒子，`.value` 是盒子里的值。模板由 Vue 解析，会自动拆盒子；你自己写的代码不会，所以 `.value` 不能省。
2. **`setup()` 里定义的变量和函数，必须 `return` 出去。** 不返回，模板取不到值，开发环境会给出未定义属性的警告，插值处显示为空；只有 Vue 未加载或模板不在接管范围内时，才会原样显示 `{{ count }}`。

## 与手写 DOM 的区别

同样做"点一下加一"，不用 Vue 要这样写：

```javascript
let count = 0
const label = document.querySelector('#count')
const button = document.querySelector('#add')

button.addEventListener('click', () => {
  count += 1
  label.textContent = `点了 ${count} 次`
})
```

这段代码里，"改数据"和"改页面"是两件事，每次都要写两遍，漏一句界面就不对。如果再加一个"清零"按钮，就得再写一遍 `label.textContent = ...`。

Vue 里只有一件事：改 `count`。页面上的 `{{ count }}` 自己变，加几个按钮都一样。

## 动手改一改

改完刷新浏览器，立刻能看到结果，这是熟悉语法最快的方式：

1. 把 `name` 的初始值改成你自己的名字。
2. 加一个"减一"按钮，点击时执行 `count.value--`。
3. 把第二行改成"已点击 {{ count }} 次"，观察刷新后文字是否跟着变。

## 建一个正式项目

单个 HTML 文件适合试手，正式项目用 `.vue` 文件组织，由 Vite 构建。建项目只要一条命令：

```bash
npm create vue@latest doc-search-frontend
cd doc-search-frontend
npm install
npm run dev
```

命令会问一串选项，初学可以全部选 No，用到路由和 Pinia 时再回来勾选。启动后终端会给一个地址，通常是 `http://localhost:5173/`，打开就能看到默认页面。

生成的项目里，先认识六个位置：

| 路径 | 放什么 |
|---|---|
| `index.html` | 页面骨架，只有一个空的挂载点 |
| `src/main.js` | 入口：创建应用，挂载路由与状态库 |
| `src/App.vue` | 根组件，所有页面都装在它里面 |
| `src/views/` | 页面级组件，一个页面一个文件 |
| `src/components/` | 可复用的小组件 |
| `src/assets/` | 图片、样式等静态资源 |

`npm run dev` 启动开发服务器，改代码浏览器立即刷新；`npm run build` 生成上线用的静态文件，产物在 `dist/`。整个前端开发过程，基本就围绕这两条命令。

## 常见错误

| 现象 | 原因 | 处理 |
|---|---|---|
| 页面直接显示 `{{ name }}` | Vue 没加载，或 `<script>` 顺序写反 | 看控制台有没有 `Vue is not defined` |
| 点按钮没反应 | 函数没 `return`，或名字写错 | 检查 `return` 列表与 `@click` 的名字 |
| 数字不变 | 改的是 `count` 而不是 `count.value` | 在 JavaScript 里补上 `.value` |
| 整页空白 | 挂载点选择器写错 | `mount('#app')` 要和 `id="app"` 对上 |

## 本节小结

- Vue 的写法是"改数据，页面自己变"，不再手写 DOM 同步。
- 一个页面由 `createApp` 创建、`setup` 提供数据与函数、`mount` 挂到某个元素上。
- `ref` 的值在 JavaScript 里要写 `.value`，模板里不用写。
- 正式项目用 Vite 创建，`npm run dev` 开发，`npm run build` 打包。
- 这一节的两个按钮，已经包含了后面所有内容的基本形状：状态、事件、渲染。
