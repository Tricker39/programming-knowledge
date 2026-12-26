# 从零开始开发一个基于 Vue3 的开发模板（三）

## 集成图标库（`Iconify`）

### 安装命令

```bash:no-line-numbers
pnpm install @iconify/vue -D
```

### 使用方式

```vue
<template>
  <div>
    <Icon icon="mdi-light:home" />
  </div>
</template>
<script setup>
import { Icon } from '@iconify/vue'
</script>
```

## 参考资料

::: details 参考资料

[Iconify for Vue](https://iconify.design/docs/icon-components/vue/)

[Iconify 图标](https://icon-sets.iconify.design/)

:::
