---
kernelspec:
  name: book-venv
  display_name: Python 3 (book)
---

# 组件与通信

页面一长，搜索框、结果卡片、加载提示全挤在一个文件里，改一处要翻半天。组件就是把这些部分拆成独立文件，各自负责一小块。这一节写三个组件，把"往下传数据、往上发事件"跑通。

## 拆组件的理由

文档搜索页天然能拆成三块：

| 组件 | 负责 | 复用在哪儿 |
|---|---|---|
| `SearchBar` | 输入关键词、点搜索 | 搜索页、收藏页顶部 |
| `ResultCard` | 显示一条文档 | 搜索页、收藏页 |
| `SearchView` | 管关键词与结果，把上面两块拼起来 | 搜索页 |

拆开之后，收藏页想复用结果卡片，直接引入就行；改搜索框也只动一个文件。

## 写第一个组件

新建 `src/components/ResultCard.vue`：

```vue
<script setup>
defineProps({
  result: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <article class="card">
    <h3>{{ result.title }}</h3>
    <p>{{ result.source }}</p>
    <p>{{ result.content.slice(0, 60) }}...</p>
    <a :href="result.url">查看原文</a>
  </article>
</template>

<style scoped>
.card {
  border: 1px solid #ddd;
  border-radius: 6px;
  padding: 12px;
  margin-bottom: 10px;
}
</style>
```

`defineProps` 声明这个组件需要哪些外部数据。它不需要 `import`，在 `<script setup>` 里直接写。

## 用 props 往下传

父组件把数据传进子组件，写在标签上：

```vue
<!-- src/views/SearchView.vue -->
<script setup>
import { ref } from 'vue'
import ResultCard from '../components/ResultCard.vue'

const results = ref([
  {
    title: 'Pydantic 文档',
    source: 'docs.pydantic.dev',
    content: 'Pydantic 用类型标注校验数据。',
    url: 'https://docs.pydantic.dev',
  },
])
</script>

<template>
  <ResultCard v-for="doc in results" :key="doc.url" :result="doc" />
</template>
```

`:result="doc"` 把每一项传给子组件的 `result`。props 有几条固定规则：

| 规则 | 说明 |
|---|---|
| 只读 | 子组件不能直接改 props |
| 类型 | 用 `type` 声明，传错时开发环境会警告 |
| 必填 | `required: true`，不传会警告 |
| 默认值 | `default` 给默认值，对象和数组要写成函数 |
| 命名 | 脚本里写 `docCount`，模板里传 `:doc-count="..."` |

```javascript
defineProps({
  result: { type: Object, required: true },
  compact: { type: Boolean, default: false },
  tags: { type: Array, default: () => [] },
})
```

## 用 emit 往上通知

子组件想告诉父组件"用户点了搜索"，用事件：

```vue
<!-- src/components/SearchBar.vue -->
<script setup>
import { ref } from 'vue'

const emit = defineEmits(['search', 'clear'])
const keyword = ref('')

function submit() {
  emit('search', keyword.value)
}

function clear() {
  keyword.value = ''
  emit('clear')
}
</script>

<template>
  <input v-model="keyword" placeholder="输入关键词" />
  <button @click="submit">搜索</button>
  <button @click="clear">清空</button>
</template>
```

父组件监听这个事件，并接收子组件传来的参数：

```vue
<script setup>
import { ref } from 'vue'
import SearchBar from '../components/SearchBar.vue'
import ResultCard from '../components/ResultCard.vue'

const results = ref([])

async function doSearch(keyword) {
  results.value = await fetch(`/api/search?q=${keyword}`).then((r) => r.json())
}

function onClear() {
  results.value = []
}
</script>

<template>
  <SearchBar @search="doSearch" @clear="onClear" />
  <ResultCard v-for="doc in results" :key="doc.url" :result="doc" />
</template>
```

| 方向 | 用什么 | 例子 |
|---|---|---|
| 父到子 | props | `:result="doc"` |
| 子到父 | emit | `emit('search', keyword.value)`，父组件 `@search="doSearch"` |

数据往下走用 props，消息往上走用 emit，这就是父子组件的固定分工。

## 挂载后拉数据

页面一打开就请求数据，写在 `onMounted` 里：

```vue
<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

const results = ref([])
const loading = ref(false)

onMounted(async () => {
  loading.value = true
  results.value = await fetch('/api/search?q=pydantic').then((r) => r.json())
  loading.value = false
})

onUnmounted(() => {
  // 组件从页面移除前执行，用来清理定时器、取消请求
})
</script>
```

`onMounted` 里的代码在组件显示到页面之后执行一次。点击才请求的逻辑，就放在按钮的事件函数里。

如果组件里起了定时器或长连接，要在 `onUnmounted` 里清掉，否则离开页面后它还在跑。

## 常见错误

| 现象 | 原因 | 处理 |
|---|---|---|
| 子组件显示空白 | 父组件没传 props | 检查标签上有没有 `:result="doc"` |
| 改 props 报错 | 子组件直接改输入 | 用 emit 通知父组件改 |
| 父组件收不到事件 | 事件名不一致 | `defineEmits` 与 `@xxx` 的名字对齐 |
| 组件找不到 | 路径或文件名写错 | 检查 `import` 的相对路径与 `.vue` 后缀 |
| 请求时机过早，组件尚未挂载 | 请求写在 `setup` 顶层 | 需要 DOM 已挂载再请求时，放进 `onMounted` |

## 动手改一改

1. 给 `ResultCard` 加一个"收藏"按钮，点击时 `emit('favorite', result.url)`，在父组件里打印出来。
2. 给 `SearchBar` 加一个 `placeholder` 属性，让父组件能改输入框的提示文字。
3. 把 `ResultCard` 拆出一个只显示标题的 `ResultTitle` 子组件，体会两层嵌套的传值。

## 本节小结

- 组件是独立的 `.vue` 文件，`defineProps` 声明输入，`defineEmits` 声明输出。
- 父组件用 props 往下传数据，子组件用 emit 往上发事件，数据单向流动。
- props 只读，子组件要改数据只能发事件让父组件改。
- 页面打开就请求数据用 `onMounted`，离开前需要清理的放 `onUnmounted`。
