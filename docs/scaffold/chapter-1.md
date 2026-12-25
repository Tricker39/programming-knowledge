# 从零开始开发一个基于 Vue3 的开发模板（一）

## 动机

说起这个话题，其实有些难以启齿。本人一直在小公司混口饭吃，但是天有不测风云，小公司倒闭了，本人也只能卷铺盖走人。经历一番波折（年底前面试），发现市面上的公司开始渐渐都在使用 vue3 进行开发，以前的公司都在使用 vue2，而且在公司上班的时候都在做 CRUD 的工作，没有接触过前端开发框架的工作。基于学习的目的，本人决定自己搭建一个基于 vue3 的开发模板，以备后用。好了，闲话少说，让我们开始吧 ！

## 准备工作

我准备使用 vite 作为开发的基础，使用 pnpm 作为包管理器。

::: tip 兼容性注意

Vite 需要 [Node.js](https://nodejs.org/) 版本 ^22.18.0 || >=24.12.0。然而，有些模板需要依赖更高的 Node 版本才能正常运行，当你的包管理器发出警告时，请注意升级你的 Node 版本。

:::

我使用的 nodejs 版本是 `v24.21.0`。

> [!TIP] 推荐的 vscode 插件
>
> [Vue - Official](https://marketplace.visualstudio.com/items?itemName=Vue.volar)
>
> [别名路径跳转](https://marketplace.visualstudio.com/items?itemName=lihuiwang.vue-alias-skip)

## 搭建 Vite 项目

```bash:no-line-numbers
pnpm create vue@latest
```

### 完整的目录结构

```:no-line-numbers
.
├─ .vscode
│ └─ extensions.json
├─ e2e
│ ├─ tsconfig.json
│ └─ vue.spec.ts
├─ node_modules
├─ public
│ └─ favicon.ico
├─ src
│ ├─ assets
│ │ ├─ base.css
│ │ ├─ logo.svg
│ │ └─ main.css
│ ├─ components
│ │ ├─ __test__
│ │ │  └─ HelloWorld.spec.ts
│ │ ├─ icons
│ │ │  ├─ IconCommunity.vue
│ │ │  ├─ IconDocumentation.vue
│ │ │  ├─ IconEcosystem.vue
│ │ │  ├─ IconSupport.vue
│ │ │  └─ IconTooling.vue
│ │ ├─ HelloWorld.vue
│ │ ├─ TheWelcome.vue
│ │ └─ WelcomeItem.vue
│ ├─ router
│ │ └─ index.ts
│ ├─ stores
│ │ └─ counter.ts
│ ├─ views
│ │ ├─ AboutView.vue
│ │ └─ HomeView.vue
│ ├─ App.vue
│ └─ main.ts
├─ .editorconfig
├─ .gitattributes
├─ .gitignore
├─ .oxfmtrc.json
├─ .oxlintrc.json
├─ env.d.ts
├─ eslint.config.ts
├─ index.html
├─ package.json
├─ playwright.config.ts
├─ pnpm-lock.yaml
├─ pnpm-workspace.yaml
├─ README.md
├─ tsconfig.app.json
├─ tsconfig.json
├─ tsconfig.node.json
├─ tsconfig.vitest.json
├─ vite.config.ts
└─ vitest.config.ts

```

### 运行项目

```bash:no-line-numbers
pnpm install
pnpm dev
```

看到这个界面就说明项目启动成功了。

![项目预览](https://pic1.imgdb.cn/i/035K7jnexeiEhvwaQoVTHb.png)

## 参考资料

::: details 参考资料

[Vue 官方文档](https://cn.vuejs.org/)

[Vite 官方文档](https://cn.vitejs.dev/)

:::
