# 从零开始开发一个基于 Vue3 的开发模板（五）

## 集成 `shadcn-vue`

由于我们使用 `UnoCSS`，我们使用 `shadcn-vue` 可以不使用 `Tailwind CSS`。核心做法是使用 `unocss-preset-shadcn` 这个预设来替代 `Tailwind` 的配置，并且跳过 `shadcn-vue` 的官方初始化命令，手动完成集成。

### 安装依赖

```bash:no-line-numbers
pnpm add @unocss/reset unocss-preset-animations unocss-preset-shadcn -D
```

### 修改配置

1.修改 `uno.config.ts` 配置

```typescript
// uno.config.ts
import { defineConfig, presetUno } from 'unocss' // [!code --]
import { defineConfig, presetWind4 } from 'unocss' // [!code ++]
import presetAnimations from 'unocss-preset-animations' // [!code ++]
import { presetShadcn } from 'unocss-preset-shadcn' // [!code ++]

export default defineConfig({
  // ...UnoCSS options
  presets: [
    // ...
    presetUno({ // [!code --]
      dark: 'class', // [!code --]
    }), // [!code --]
    presetWind4({ // [!code ++]
      dark: 'class', // [!code ++]
    }), // [!code ++]
    presetAnimations(), // [!code ++]
    presetShadcn(), // [!code ++]
  ],
  content: { // [!code ++]
    filesystem: [ // [!code ++]
      './src/components/ui/**/*.{js,ts,vue}', // [!code ++]
      './src/lib/**/*.{js,ts}', // [!code ++]
    ], // [!code ++]
    pipeline: { // [!code ++]
      include: [ // [!code ++]
        /\.(vue|svelte|[jt]sx|mdx?|astro|elm|php|phtml|html)($|\?)/, // [!code ++]
        './src/components/ui/**/*.{js,ts,vue}', // [!code ++]
        './src/lib/**/*.{js,ts}', // [!code ++]
      ], // [!code ++]
    }, // [!code ++]
  }, // [!code ++]
  theme: { // [!code ++]
    colors: { // [!code ++]
      // ...主题色
    }, // [!code ++]
  }, // [!code ++]
})

```

2.在 `main.ts` 中导入 `UnoCSS` 的 reset

```typescript
// main.ts
import '@unocss/reset/tailwind-compat.css' // [!code ++]
import 'virtual:uno.css'
// ...
```

3.在根目录下创建 `components.json` 文件

```json
{
  "$schema": "https://shadcn-vue.com/schema.json",
  "style": "new-york-v4",
  "typescript": true,
  "tailwind": {
    "config": "",
    "css": "src/assets/main.css",
    "baseColor": "neutral",
    "cssVariables": true,
    "prefix": ""
  },
  "iconLibrary": "lucide",
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "composables": "@/composables"
  }
}
```

4.修改 `tsconfig.json` 配置

```json
{
  // ...
  "compilerOptions": { // [!code ++]
    "baseUrl": ".", // [!code ++]
    "paths": { // [!code ++]
      "@/*": ["./src/*"] // [!code ++]
    } // [!code ++]
  }, // [!code ++]
}
```

5.添加组件

```bash
pnpm dlx shadcn-vue@latest add button
```

组件添加完存放的位置在 `/src/components/ui/*` 下面，结合之前安装的 `unplugin-vue-components` 插件，使用方式如下：

```vue
<ui-button-button variant="default">点击</ui-button-button>
```

## 参考资料

::: details 参考资料

[shadcn vue](https://shadcn-vue.com/docs/installation/vite)

[shadcn 主题配色](https://shadcn-vue.com/docs/theming)

:::
