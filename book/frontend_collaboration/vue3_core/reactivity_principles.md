---
kernelspec:
  name: book-venv
  display_name: Python 3 (book)
---

# 响应式数据

上一节能显示值、能响应点击，靠的是数据变化后页面自己更新。这一节讲清楚三件事：值怎么存、派生值怎么算、值变了要做事怎么办。三样都配上完整代码。

## 从改数据到改页面

先看普通变量为什么不行：

```javascript
let count = 0
count = count + 1   // 页面上的数字不会变
```

JavaScript 本身没有"这个变量被改了，通知我一声"的能力。你改了它，页面不知道。

Vue 的办法是给值套一个盒子，也就是 `ref`。你读写都经过盒子，Vue 才有机会知道你改了什么，进而更新页面。这个能力叫响应式。

## 用 ref 存数据

`ref` 能装三种东西，写法一样：

```javascript
import { ref } from 'vue'

const keyword = ref('')                  // 字符串
const results = ref([])                  // 数组
const form = ref({ limit: 10 })          // 对象
```

读和写都要经过 `.value`：

```javascript
keyword.value = 'pydantic'               // 写
console.log(keyword.value)               // 读，pydantic
form.value.limit = 5                     // 改对象里的字段
results.value.push({ title: '新文档' })   // 改数组
```

放进模板就不用写 `.value` 了：

```vue
<script setup>
import { ref } from 'vue'

const keyword = ref('pydantic')
const results = ref([{ title: 'Pydantic 文档', url: 'https://docs.pydantic.dev' }])
</script>

<template>
  <input v-model="keyword" placeholder="输入关键词" />
  <p>当前关键词：{{ keyword }}</p>
  <p>共 {{ results.length }} 条结果</p>
  <ul>
    <li v-for="doc in results" :key="doc.url">{{ doc.title }}</li>
  </ul>
</template>
```

两条规则记住就够了：

| 位置 | 写法 | 原因 |
|---|---|---|
| JavaScript | `keyword.value` | 你自己读写盒子，得手动拆 |
| 模板 | `keyword` | 模板由 Vue 解析，它自动拆 |

## 用 computed 算派生值

有些值不需要单独存储，由别的值计算得到。比如"结果条数"：

```javascript
import { computed, ref } from 'vue'

const results = ref([])
const resultCount = computed(() => results.value.length)
```

模板里照常写 `{{ resultCount }}`。它有两个好处：

1. **少写重复代码。** 条数只在 `computed` 里定义一次，模板、函数里都能用。
2. **带缓存。** `results` 没变时，它直接返回上次的结果，不会每次都重新算。

再比如按关键词过滤：

```javascript
const filtered = computed(() =>
  results.value.filter((doc) => doc.title.includes(keyword.value)),
)
```

`computed` 是只读的。`resultCount.value = 10` 不会生效，派生值只能由依赖算出来。要改原始数据，改 `ref`。

## 用 watch 处理变化

有些事不是"算出一个值"，而是"值变了就去做"。最典型的是关键词一换就重新请求：

```javascript
import { ref, watch } from 'vue'

const keyword = ref('')
const results = ref([])
const loading = ref(false)
const error = ref('')

watch(keyword, async (value) => {
  if (!value) {
    results.value = []
    return
  }

  loading.value = true
  error.value = ''
  try {
    results.value = await fetch(`/api/search?q=${value}`).then((r) => r.json())
  } catch (e) {
    error.value = '搜索失败，请稍后重试'
  } finally {
    loading.value = false
  }
})
```

第一个参数是要盯的值，第二个参数是变化后执行的函数，函数的参数是新值。

`watch` 与 `computed` 的区别：

| | computed | watch |
|---|---|---|
| 产出 | 一个算出来的值 | 不产出值，执行动作 |
| 典型用途 | 计数、过滤、格式化 | 请求、打日志、存本地 |
| 写法 | `computed(() => ...)` | `watch(source, (value) => ...)` |

## 一个完整的搜索组件

把三样放在一起，就是一个能用的搜索框：

```vue
<script setup>
import { computed, ref, watch } from 'vue'

const keyword = ref('')
const results = ref([])
const loading = ref(false)
const error = ref('')

const resultCount = computed(() => results.value.length)

watch(keyword, async (value) => {
  if (!value) {
    results.value = []
    return
  }

  loading.value = true
  error.value = ''
  try {
    results.value = await fetch(`/api/search?q=${value}`).then((r) => r.json())
  } catch (e) {
    error.value = '搜索失败，请稍后重试'
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <input v-model="keyword" placeholder="输入关键词" />
  <p v-if="loading">加载中</p>
  <p v-else-if="error">{{ error }}</p>
  <p v-else>共 {{ resultCount }} 条结果</p>
  <ul>
    <li v-for="doc in results" :key="doc.url">{{ doc.title }}</li>
  </ul>
</template>
```

这段代码的分工值得对照一遍：`ref` 存关键词、结果、加载态、错误；`computed` 算条数；`watch` 负责在关键词变化时发请求。

## 页面没更新时的排查顺序

按这个顺序排查，通常三步内能定位：

1. **数据对不对。** 在改数据的地方加 `console.log(keyword.value)`，确认值真的变了。
2. **派生对不对。** 如果页面用的是 `computed`，打印 `resultCount.value`，看它有没有跟着变。
3. **副作用对不对。** 如果是 `watch` 没触发，检查盯的值是否写错，或值根本没有变。

## 常见错误

| 现象 | 原因 | 处理 |
|---|---|---|
| 改了数据页面不动 | 漏写 `.value` | 改成 `count.value = 1` |
| 改了 `computed` 没反应 | `computed` 只读 | 改它依赖的 `ref` |
| `watch` 不触发 | 盯的对象写错，或改的是副本 | 盯 `ref` 本身，不要解构后再盯 |
| 数组改了页面不更新 | 把响应式数组赋给了普通变量，或解构后丢失响应式引用 | 对 `results.value` 赋值，或调用 `push` 改原数组 |

## 动手改一改

1. 给上面的搜索组件加一个"清空"按钮，点击后把 `keyword` 置空。
2. 用 `computed` 算出"最后一个结果的标题"，显示在列表下方。
3. 给 `watch` 加一个长度为 1 的判断：关键词只有一个字时不发请求，直接提示"再输入一个字"。

## 本节小结

- `ref` 把值装进可观测的盒子，JavaScript 里用 `.value` 读写，模板里直接写名字。
- `computed` 由别的值算出结果并缓存，只读，不要赋值。
- `watch` 在某个值变化时执行一段逻辑，适合请求、日志、本地存储这类副作用。
- 先存（`ref`）、再算（`computed`）、后响（`watch`），这个顺序就是排查"页面为什么没更新"的顺序。
