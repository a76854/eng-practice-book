---
kernelspec:
  name: book-venv
  display_name: Python 3 (book)
---

# 组件测试

改完一个组件，手动打开浏览器点一遍，看完就忘；下次再改，还得从头点。这一节用测试把这些检查固定下来，改完跑一条命令就知道有没有坏。

## 手动测试的局限

手动点页面有三个问题：

1. **慢。** 每验证一个改动，都要启动、打开、点好几下。
2. **容易漏。** 这次只点了主流程，边界情况忘了点。
3. **没有记录。** 上次点过什么、结果对不对，过两天就记不清。

组件测试把"渲染出来应该有什么""点了按钮应该发什么事件"写成断言，交给机器反复执行。

## 装测试工具

用 `create-vue` 建项目时勾选 Vitest，它会一起装好并生成配置。手动装也可以：

```bash
npm install -D vitest @vue/test-utils jsdom
```

| 包 | 作用 |
|---|---|
| `vitest` | 测试框架，提供 `describe`、`it`、`expect` |
| `@vue/test-utils` | 提供 `mount`，把组件渲染出来 |
| `jsdom` | 在 Node 里模拟浏览器环境 |

新建 `vitest.config.js`：

```javascript
import { defineConfig } from 'vitest/config'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  test: {
    environment: 'jsdom',
  },
})
```

在 `package.json` 里加一条脚本：

```json
{
  "scripts": {
    "test:unit": "vitest"
  }
}
```

## 测渲染

先测一个纯展示组件。新建 `tests/ResultCard.spec.js`：

```javascript
import { describe, expect, it } from 'vitest'
import { mount } from '@vue/test-utils'
import ResultCard from '../src/components/ResultCard.vue'

describe('ResultCard', () => {
  it('显示文档标题与来源', () => {
    const wrapper = mount(ResultCard, {
      props: {
        result: {
          title: 'Pydantic 文档',
          source: 'docs.pydantic.dev',
          content: 'Pydantic 用类型标注校验数据。',
          url: 'https://docs.pydantic.dev',
        },
      },
    })

    expect(wrapper.text()).toContain('Pydantic 文档')
    expect(wrapper.text()).toContain('docs.pydantic.dev')
  })
})
```

三步走：`mount` 渲染组件，`props` 准备输入，`expect` 断言输出。和后端测一个函数是一样的顺序。

## 测点击

再测一个交互，确认按钮点击后发出了事件，而且参数正确：

```javascript
import { describe, expect, it } from 'vitest'
import { mount } from '@vue/test-utils'
import SearchBar from '../src/components/SearchBar.vue'

describe('SearchBar', () => {
  it('点击按钮时发出 search 事件', async () => {
    const wrapper = mount(SearchBar)

    await wrapper.find('button').trigger('click')

    expect(wrapper.emitted('search')).toHaveLength(1)
  })

  it('事件带上输入框里的关键词', async () => {
    const wrapper = mount(SearchBar)

    await wrapper.find('input').setValue('pydantic')
    await wrapper.find('button').trigger('click')

    expect(wrapper.emitted('search')[0]).toEqual(['pydantic'])
  })
})
```

几个要点：

| 写法 | 作用 |
|---|---|
| `find('button')` | 找到第一个按钮 |
| `setValue('pydantic')` | 给输入框填值，同时触发 `input` 事件 |
| `trigger('click')` | 模拟点击 |
| `emitted('search')` | 拿到这个事件的所有触发记录 |
| `await` | 交互是异步的，必须等它完成再断言 |

## 测条件渲染

状态不同，页面显示的内容也不同。先写一个组件：

```vue
<!-- src/components/ResultList.vue -->
<script setup>
defineProps({
  items: { type: Array, default: () => [] },
  loading: { type: Boolean, default: false },
})
</script>

<template>
  <p v-if="loading">加载中</p>
  <p v-else-if="items.length === 0">没有找到结果</p>
  <ul v-else>
    <li v-for="item in items" :key="item.url">{{ item.title }}</li>
  </ul>
</template>
```

三种状态各测一遍：

```javascript
import { describe, expect, it } from 'vitest'
import { mount } from '@vue/test-utils'
import ResultList from '../src/components/ResultList.vue'

describe('ResultList', () => {
  it('加载时显示加载中', () => {
    const wrapper = mount(ResultList, { props: { loading: true } })
    expect(wrapper.text()).toContain('加载中')
  })

  it('没有结果时显示空态', () => {
    const wrapper = mount(ResultList, { props: { items: [] } })
    expect(wrapper.text()).toContain('没有找到结果')
  })

  it('有结果时渲染条数', () => {
    const wrapper = mount(ResultList, {
      props: {
        items: [
          { title: 'Pydantic 文档', url: 'https://docs.pydantic.dev' },
          { title: 'FastAPI 教程', url: 'https://fastapi.tiangolo.com' },
        ],
      },
    })
    expect(wrapper.findAll('li')).toHaveLength(2)
  })
})
```

`findAll` 返回所有匹配的元素，`toHaveLength` 断言数量。

## 常用断言

| 断言 | 作用 |
|---|---|
| `expect(wrapper.text()).toContain('...')` | 渲染结果里有这段文字 |
| `expect(wrapper.findAll('li')).toHaveLength(2)` | 列表有几项 |
| `expect(wrapper.find('a').attributes('href'))` | 某个属性的值 |
| `expect(wrapper.classes()).toContain('active')` | 元素带了哪个类 |
| `expect(wrapper.emitted('search'))` | 事件有没有发 |
| `expect(wrapper.emitted('search')[0])` | 事件第一次触发时的参数 |

## 运行测试

```bash
npm run test:unit
```

全部通过时，终端会列出每个用例和耗时。失败时会指出哪一个断言不成立，以及期望值和实际值。

改组件时先跑一遍，红了的用例就是被改坏的地方。组件测试不启动真实浏览器，跑得快，适合每次提交都跑；真实浏览器的完整流程，再由端到端测试覆盖。

## 常见错误

| 现象 | 原因 | 处理 |
|---|---|---|
| 断言总是失败 | 忘了 `await` 交互 | `await wrapper.find(...).trigger(...)` |
| 找不到元素 | 选择器写错 | `find` 用标签名或类名，先打印 `wrapper.html()` 看看 |
| `emitted` 为空 | 事件名大小写不一致 | `defineEmits(['search'])` 与 `emitted('search')` 对齐 |
| props 报类型警告 | 传的对象缺字段 | 按组件声明的 props 补全 |
| 测试读不到 `.vue` 文件 | 没配 Vue 插件 | 在 `vitest.config.js` 里加 `plugins: [vue()]` |

## 动手改一改

1. 给 `ResultCard` 加一个"没有内容时不显示摘要"的逻辑，并为它写一条测试。
2. 给 `SearchBar` 的"清空"按钮写测试，断言点击后输入框为空且发出了 `clear` 事件。
3. 把 `ResultList` 的空态文案改掉，跑一遍测试，体验"改一处、测试立刻告诉你哪里坏了"。

## 本节小结

- 组件测试把"渲染出什么、点击后做什么"写成断言，避免每次手动点页面。
- `mount` 渲染组件并传入 props，`wrapper.text()` 断言文字，`trigger` 模拟交互。
- `emitted` 用来检查子组件有没有发出事件，`findAll` 用来数列表项。
- `npm run test:unit` 运行测试，改完组件先跑它。
