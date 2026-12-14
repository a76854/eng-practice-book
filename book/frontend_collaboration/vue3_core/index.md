---
kernelspec:
  name: book-venv
  display_name: Python 3 (book)
---

# Vue3 核心机制与状态设计

> **本章学习目标**
> - 能写一个最小的 Vue 页面，说清"改数据、页面自动变"是怎么回事
> - 能用插值、`v-bind`、`v-on`、`v-if`、`v-for`、`v-model` 把数据接到界面上
> - 能用 `ref` 存数据、`computed` 算派生值、`watch` 处理"数据变了要做事"
> - 能把页面拆成组件，用 props 往下传、用 emit 往上通知
> - 能用 Vue Router 做页面切换与登录拦截
> - 能用 Pinia 管理跨页面共享的状态
> - 能用 Vitest 给组件写一个渲染测试和一个点击测试

> **为什么需要掌握本章**
> 第 8 章讲了前端从哪来、框架怎么选、工程怎么搭。这一章开始写代码：从一段能直接运行的 HTML 开始，逐步加上模板、响应式、组件、路由与状态，最后用测试守住这些改动。全章只用到一个贯穿例子，也就是文档查询界面：搜索框、结果列表、收藏与登录。每一节都给完整代码，照着敲就能跑起来。

> **预计理论学时**：3学时

本章的代码有两种形态：第 1 节用单个 HTML 文件，之后用 `.vue` 单文件组件。动手练习交给实验指导书。章内结构如下：

- [第一个 Vue 页面](why_vue3_vite.md)：用一段 HTML 跑起 Vue，理解"改数据、页面自动变"
- [模板与指令](template_directives.md)：插值、属性绑定、事件绑定、条件、列表与双向绑定
- [响应式数据](reactivity_principles.md)：`ref`、`computed`、`watch` 的分工与 `.value` 规则
- [组件与通信](component_design.md)：props 往下传、emit 往上通知、挂载后拉数据
- [路由与页面切换](routing_management.md)：路由表、`router-link`、`router-view` 与登录守卫
- [跨组件共享状态](cross_component_state_pinia.md)：用 Pinia 存关键词、结果与收藏
- [组件测试](component_testing.md)：用 Vitest 测渲染与点击

本章的章节组织与部分概念表述参考了 [Vue.js 官方文档](https://cn.vuejs.org/)（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)），并按本书场景改写；示例代码为本书原创。
