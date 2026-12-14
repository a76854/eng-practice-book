---
kernelspec:
  name: book-venv
  display_name: Python 3 (book)
---

## 本章小结

- **第一个页面**：`createApp` 创建应用、`setup` 提供数据与函数、`mount` 挂到元素上；改数据，页面自己变（见 [第一个 Vue 页面](why_vue3_vite.md)）。
- **模板与指令**：`{{ }}` 显示值，`v-bind`（`:`）绑属性，`v-on`（`@`）绑事件，`v-if`/`v-show` 管显隐，`v-for` 管列表且 `:key` 不能省，`v-model` 管输入（见 [模板与指令](template_directives.md)）。
- **响应式数据**：`ref` 存值（JavaScript 里写 `.value`），`computed` 算派生并缓存，`watch` 在值变化时做事（见 [响应式数据](reactivity_principles.md)）。
- **组件通信**：props 往下只读传值，emit 往上发事件，`onMounted` 里拉数据（见 [组件与通信](component_design.md)）。
- **路由**：路由表把地址映射到组件，`router-link` 跳转、`router-view` 占位，守卫在跳转前做拦截（见 [路由与页面切换](routing_management.md)）。
- **Pinia**：按领域拆成三个 store，state 存数据、getter 算派生、action 改数据；任何组件拿到的都是同一个 store（见 [跨组件共享状态](cross_component_state_pinia.md)）。
- **组件测试**：`mount` 渲染组件，断言文字与事件，`npm run test:unit` 跑测试（见 [组件测试](component_testing.md)）。

## 思考题

1. 把第 1 节的计数器改成"点一次加 2"，需要改哪一行？
2. 模板里写 `{{ keyword }}` 不用 `.value`，而 JavaScript 里要写 `keyword.value`，为什么？
3. 搜索结果列表的 `:key` 如果写成固定值 `1`，删除中间一条结果时页面可能怎样？
4. 一个"收藏"状态既要在收藏页用，也要在结果卡片上显示，你会用 props 还是 Pinia？说明判断依据。
5. 路由守卫已经拦住了未登录用户，为什么后端接口仍然必须校验令牌？
6. 给 `SearchBar` 写一个测试：点击按钮后应发出 `search` 事件。需要断言什么？
