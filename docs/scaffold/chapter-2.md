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

修改 `uno.config.ts` 配置文件

```typescript
// uno.config.ts
import { defineConfig, presetUno, presetAttributify } from 'unocss'

export default defineConfig({
    // ...UnoCSS options
    presets: [
        presetUno({
            dark: 'class',
        }),
        presetAttributify({
            prefix: 'uno-',
            prefixedOnly: true, // 开启前缀模式，避免属性冲突
        }),
    ],
})
```

以上配置做好了 `UnoCSS` 的基础配置，以及属性化配置，使用方式如下：

```html
<button
    uno-bg="blue-700 hover:blue-500 dark:orange-500 dark:hover:orange-600"
    uno-text="12px white"
    uno-font="mono light"
    uno-p="y-2 x-4"
    uno-border="blue-200"
    uno-rounded="8px"
>
    Button
</button>
```


## 参考资料

::: details 参考资料

[UnoCSS 官方文档](https://www.unocss.cn/)

:::

