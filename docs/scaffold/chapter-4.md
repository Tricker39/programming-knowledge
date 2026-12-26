# 从零开始开发一个基于 Vue3 的开发模板（四）

## 集成 `unplugin-auto-import`

`unplugin-auto-import` 可以自动导入 `node_modules` 安装的包

### 安装命令

```bash:no-line-numbers
pnpm add unplugin-auto-import -D
```

在 `src` 目录下创建 `types` 文件夹，存放 `.d.ts` 文件

修改 `vite.config.ts` 文件，配置插件

```typescript
//vite.config.ts
import { defineConfig } from 'vite'
// ...
import AutoImport from 'unplugin-auto-import/vite' // [!code ++]

// https://vite.dev/config/
export default defineConfig({
  plugins: [        
    // ...
    AutoImport({ // [!code ++]
      imports: ['vue', 'vue-router'], // [!code ++]
      dts: 'src/types/auto-imports.d.ts', // [!code ++]
    }, // [!code ++]
  ],
  // ...
})
```

## 集成 `unplugin-vue-components`

`unplugin-vue-components` 可以按需自动导入 `/src/components` 下的组件

### 安装命令

```bash:no-line-numbers
pnpm add unplugin-vue-components -D
```

修改 `vite.config.ts` 文件，配置插件

```typescript
//vite.config.ts
import { defineConfig } from 'vite'
// ...
import Components from 'unplugin-vue-components/vite' // [!code ++]

// https://vite.dev/config/
export default defineConfig({
  plugins: [        
    // ...
    Components({ // [!code ++]
      dirs: ['src/components'], // [!code ++]
      extensions: ['vue'], // [!code ++]
      deep: true, // [!code ++]
      resolvers: [], // [!code ++]
      dts: 'src/types/components.d.ts', // [!code ++]
      directoryAsNamespace: true, // [!code ++]
      globalNamespaces: [], // [!code ++]
      directives: true, // [!code ++]
      include: [/\.vue$/, /\.vue\?vue/], // [!code ++]
      exclude: [/[\\/]node_modules[\\/]/, /[\\/]\.git[\\/]/, /[\\/]\.nuxt[\\/]/], // [!code ++]
    }),
  ],
  // ...
})
```

## 参考资料

::: details 参考资料

[unplugin-auto-import 文档](https://github.com/unplugin/unplugin-auto-import)

[unplugin-vue-components 文档](https://github.com/unplugin/unplugin-vue-components/tree/main)

:::
