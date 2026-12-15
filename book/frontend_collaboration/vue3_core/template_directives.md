---
kernelspec:
  name: book-venv
  display_name: Python 3 (book)
---

# 模板与指令

上一节的页面里，`{{ name }}` 负责显示值，`@click` 负责响应点击。这一节把这些写法认全，一共六样：插值、属性绑定、事件绑定、条件渲染、列表渲染、双向绑定。每样都给一个能直接放进 `.vue` 文件的例子。

## 插值

把值显示在标签中间，用双大括号：

```vue
<script setup>
import { ref } from 'vue'

const doc = ref({
  title: 'Pydantic 文档',
  source: 'docs.pydantic.dev',
  content: 'Pydantic 用类型标注校验数据，是 FastAPI 的请求模型基础。',
})
</script>

<template>
  <h2>{{ doc.title }}</h2>
  <p>{{ doc.source }}</p>
  <p>{{ doc.content.slice(0, 20) }}...</p>
  <p>{{ doc.content.length }} 字</p>
</template>
```

`{{ }}` 里可以写表达式：

| 写法 | 结果 |
|---|---|
| `{{ 1 + 2 }}` | `3` |
| `{{ doc.title }}` | 变量的值 |
| `{{ doc.content.length }}` | 内容的字数 |
| `{{ doc.content.slice(0, 20) }}` | 截取前 20 个字 |

不能写 `if`、`for` 这类语句。需要条件就用后面讲的 `v-if`，需要循环就用 `v-for`。

## 属性绑定

把值绑到标签属性上，用 `v-bind`，简写是一个冒号：

```vue
<template>
  <a :href="doc.url">查看原文</a>
  <img :src="doc.cover" :alt="doc.title" />
  <button :disabled="loading">搜索</button>
</template>
```

写成 `href="doc.url"` 只会得到字面字符串 `doc.url`；写成 `:href="doc.url"` 才是取变量的值。

样式也可以绑。`:class` 接收一个对象，键是类名，值是是否启用：

```vue
<template>
  <span :class="{ active: doc.source === 'docs.pydantic.dev' }">
    {{ doc.source }}
  </span>
  <p :style="{ color: loading ? 'gray' : 'black' }">状态</p>
</template>
```

`doc.source === 'docs.pydantic.dev'` 为真时，`active` 这个类才会加上去。

## 事件绑定

响应用户操作，用 `v-on`，简写是一个 `@`：

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)

function search(keyword) {
  console.log('搜索：', keyword)
}
</script>

<template>
  <button @click="count++">加一</button>
  <button @click="search('pydantic')">搜 Pydantic</button>
  <input @keyup.enter="search('fastapi')" placeholder="回车搜索" />
</template>
```

`@click="search('pydantic')"` 可以直接传参数。`@keyup.enter` 表示只响应回车键。

常用修饰符：

| 修饰符 | 作用 | 例子 |
|---|---|---|
| `.prevent` | 阻止默认行为 | `@submit.prevent="save"` |
| `.stop` | 阻止事件冒泡 | `@click.stop="select"` |
| `.once` | 只触发一次 | `@click.once="start"` |
| `.enter` | 只响应回车 | `@keyup.enter="search"` |

## 条件渲染

按条件决定显示哪一块，用 `v-if`：

```vue
<script setup>
import { ref } from 'vue'

const loading = ref(false)
const error = ref('')
const results = ref([
  { title: 'Pydantic 文档', url: 'https://docs.pydantic.dev' },
])
</script>

<template>
  <p v-if="loading">加载中</p>
  <p v-else-if="error">出错了：{{ error }}</p>
  <ul v-else>
    <li v-for="doc in results" :key="doc.url">{{ doc.title }}</li>
  </ul>
</template>
```

`v-if`、`v-else-if`、`v-else` 是一条链，从上往下判断，第一个成立的就显示，后面都不再判断。

另有一个 `v-show`，用法一样，区别在实现：

| 指令 | 不满足条件时 | 适合 |
|---|---|---|
| `v-if` | 元素从页面里移除 | 不常切换的内容 |
| `v-show` | 元素还在，只是藏起来 | 频繁切换的内容 |

## 列表渲染

把数组的每一项渲染成一份，用 `v-for`：

```vue
<script setup>
import { ref } from 'vue'

const results = ref([
  { title: 'Pydantic 文档', source: 'docs.pydantic.dev', url: 'https://docs.pydantic.dev/' },
  { title: 'FastAPI 教程', source: 'fastapi.tiangolo.com', url: 'https://fastapi.tiangolo.com/' },
])
</script>

<template>
  <ul>
    <li v-for="(doc, index) in results" :key="doc.url">
      {{ index + 1 }}. {{ doc.title }}（{{ doc.source }}）
    </li>
  </ul>
</template>
```

`v-for="(doc, index) in results"` 读作"把 `results` 的每一项依次叫 `doc`，下标叫 `index`"。

也能遍历对象：

```vue
<template>
  <p v-for="(value, key) in doc" :key="key">{{ key }}：{{ value }}</p>
</template>
```

`:key` 不能省。Vue 靠它区分"这一行对应数组的哪一项"，列表增删时才知道该复用谁。省掉或写成固定值，列表一变动，页面上就可能出现内容错位。

## 双向绑定

输入框既要显示 `keyword`，又要把用户的输入写回 `keyword`，用 `v-model` 一行完成：

```vue
<script setup>
import { ref } from 'vue'

const keyword = ref('')
const size = ref('10')
const onlyDocs = ref(false)
</script>

<template>
  <input v-model="keyword" placeholder="输入关键词" />
  <select v-model="size">
    <option value="5">5 条</option>
    <option value="10">10 条</option>
  </select>
  <label><input type="checkbox" v-model="onlyDocs" /> 只看文档</label>
  <p>关键词：{{ keyword }}，条数：{{ size }}，只看文档：{{ onlyDocs }}</p>
</template>
```

`v-model` 等价于"把值绑到 `:value`，再监听 `@input` 写回去"，所以叫双向绑定。表单里的输入框、下拉框、复选框都用它。

常用修饰符：

| 修饰符 | 作用 |
|---|---|
| `.trim` | 自动去掉首尾空格 |
| `.number` | 把输入转成数字 |
| `.lazy` | 输入框失焦时才更新，而不是每敲一个字都更新 |

## 常用指令速查

| 写法 | 作用 | 例子 |
|---|---|---|
| `{{ }}` | 显示值 | `{{ doc.title }}` |
| `:href` | 绑定属性 | `:href="doc.url"` |
| `:class` | 按条件加类名 | `:class="{ active: isActive }"` |
| `@click` | 绑定事件 | `@click="search"` |
| `v-if` / `v-show` | 条件显示 | `v-if="loading"` |
| `v-for` | 渲染列表 | `v-for="doc in results"` |
| `v-model` | 双向绑定 | `v-model="keyword"` |

## 常见错误

| 现象 | 原因 | 处理 |
|---|---|---|
| `{{ }}` 原样显示 | 写在了 Vue 接管范围之外 | 放进 `#app` 或 `.vue` 的 `<template>` 内 |
| 属性值是字符串 `doc.url` | 漏了冒号 | 改成 `:href="doc.url"` |
| 列表变动后内容错位 | `:key` 用了下标或固定值 | 用数据里唯一且稳定的字段 |
| `v-if` 和 `v-for` 写在同一标签 | 优先级容易混淆 | 外层用 `<template v-for>` 包一层，或先过滤再渲染 |
| 输入框改不动 | `v-model` 绑到了只读的 `computed` | 绑回 `ref` |

## 动手改一改

1. 给结果列表加一列"来源"，用 `:class` 让来源等于 `docs.pydantic.dev` 的那一行变灰。
2. 把搜索框改成 `v-model.trim`，在页面下方实时显示去掉空格后的关键词。
3. 用 `v-if` 加一个"结果为空"的提示，条件是 `results.length === 0`。

## 本节小结

- `{{ }}` 把值放进文字，`v-bind`（简写 `:`）把值绑进属性，`v-on`（简写 `@`）把事件挂到元素上。
- `v-if` 按条件决定是否渲染，`v-show` 只是隐藏；`v-for` 逐项渲染列表，`:key` 用来区分每一项。
- `v-model` 是"绑值 + 监听输入"的合并写法，专用于用户能改的输入，还能加 `.trim`、`.number` 等修饰符。
- 模板里的表达式只算值，不做流程控制；流程控制交给 `v-if` 与 `v-for`。
