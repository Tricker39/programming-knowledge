# 从零开始开发一个基于 Vue3 的开发模板（二）

## 集成 Sass

```bash:no-line-numbers
pnpm add sass -D
```

## 集成 UnoCSS

安装 UnoCSS

```bash:no-line-numbers
pnpm add -D unocss
```

修改 `vite.config.ts` 文件，配置 UnoCss 插件
```typescript
//vite.config.ts
import { defineConfig } from 'vite'
// ...
import UnoCSS from 'unocss/vite' // [!code ++]

// https://vite.dev/config/
export default defineConfig({
  plugins: [
    // ...
    UnoCSS(), // [!code ++]
  ],
  // ...
})

```

创建 `uno.config.ts` 文件：

```typescript
// uno.config.ts
import { defineConfig } from 'unocss'

export default defineConfig({
    // ...UnoCSS options
})
```

将 `virtual:uno.css` 导入到你的 `main.ts` 文件中：

```typescript
// main.ts
import 'virtual:uno.css' // [!code ++]
```
