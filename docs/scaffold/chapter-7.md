# 从零开始开发一个基于 Vue3 的开发模板（七）

## 常用打包插件

Vite 打包插件主要分几类：体积分析、代码压缩、自动导入、资源优化和功能扩展。下面按用途整理。

📦 体积分析与构建诊断
- rollup-plugin-visualizer：生成打包产物依赖树图表，直观定位大模块，支持 gzip/brotli 大小显示。
- vite-plugin-perfsee：综合性能检测，结合 Lighthouse 打分和构建体积分析。
- speed-measure-vite-plugin：测量每个插件执行耗时，定位拖慢构建的插件。
- vite-plugin-inspect：可视化查看插件变换链路和中间代码，排查插件冲突。
- vite-plugin-bundle-stats：分析打包产物统计信息。

🗜️ 代码压缩与产物优化
- vite-plugin-compression：生成 gzip/br 压缩产物，服务端配合后传输体积收益明显。
- @rollup/plugin-terser：追求极致压缩率时替代 esbuild，但构建时间会显著增加。
- vite-plugin-remove-console：清除 console 语句，比 terser 配置更简单。
- vite-plugin-cdn-import：将外部依赖 CDN 化，快速完成 external + HTML 注入。

⚡ 自动导入与开发效率
- unplugin-auto-import：API 自动导入，减少样板 import，支持 vue、vue-router、vue-i18n、@vueuse/core 等。
- unplugin-vue-components：Vue 组件自动按需导入，配合 UI 库 resolver 显著降低引入成本。
- unplugin-icons：自动导入任意 Iconify 图标集，按需加载数千种图标。
- vite-plugin-style-import：按需引入 UI 库组件样式（如 message、notification 等）。

🖼️ 资源与静态文件优化
- vite-plugin-image-optimizer：基于 Sharp.js 的图片压缩，支持缓存。
- unplugin-imagemin：基于 squoosh/sharp 的图片压缩，支持多种格式。
- vite-svg-loader：SVG 文件处理，支持按需加载。
- vite-plugin-svg-icons：生成 SVG 雪碧图，方便使用.svg 文件。

🛠️ 功能扩展
- @vitejs/plugin-vue：编译.vue 单文件组件，Vue 项目必须。
- @vitejs/plugin-vue-jsx：支持 JSX/TSX 语法。
- @vitejs/plugin-legacy：面向老版本浏览器生成传统 chunk 降级包。
- vite-plugin-pwa：生成 Service Worker，实现离线访问和安装。
- vite-plugin-html：HTML 压缩与动态注入，支持 EJS 模板和多页面。
- vite-plugin-singlefile：打包成单文件。
- vite-plugin-monkey：开发用户脚本，兼容 Tampermonkey 等引擎。
- vite-plugin-mock：提供本地和生产 mock 服务。
- vite-plugin-restart：监听文件修改自动重启 vite 服务。
- vite-plugin-zip-zwf：打包后自动压缩成 zip。

> 建议组合：`rollup-plugin-visualizer` + `vite-plugin-compression` + `unplugin-auto-import` + `unplugin-vue-components` 是大部分项目的标配；图片多再加 `vite-plugin-image-optimizer`，面向 C 端用户加 `vite-plugin-pwa`。
