## 功能概览

| Feature                                    | New               |
| ------------------------------------------ | ----------------- |
| 语法高亮                                   | ✅                |
| SFC blocks 语言支持                        | ✅                |
| Emmet 支持                                 | ✅                |
| \<template\> 支持 TS 类型检查、补全提示... | ✅                |
| \<template\> 支持定义跳转、查找参考引用    | ✅                |
| \<template\> 样式类名跳转 \<style\>        | ✅                |
| \<template\> 自定义组件跳转                | in Progress       |
| \<script ts\> 支持关联 tsconfig 配置       | ✅                |
| SFC blocks 编辑器视图拆分                  | ✅                |
| 原生组件标签及属性补全提示 (wx:xxx)        | ✅ (enhanced)     |
| 格式化 formatter                           | in Progress (60%) |

## 功能详情

### \<template\> TS 类型检查

// todo

### 临时忽略 \<template\> TS 报错

类似 `// @ts-expect-error`（或者 `@ts-ignore`） 注释可以临时忽略 TS 报错，针对 \<template\> 模块中某一个行 TS 类型检查，我们提供 `<!-- @mpx-expect-error -->` 模板注释语句来临时忽略。

```html
<template>
  <!-- @mpx-expect-error 此注释会忽略预期报错：Property 'suppressed_error_unknownProp' does not exist on type [...]. ts-plugin(2339) -->
  {{ suppressed_error_unknownProp }}
  <!-- @mpx-expect-error 此注释多余，所以会触发注释报错 TS Error: Unused '@ts-expect-error' directive.ts-plugin(2578) -->
  {{ knownProp_will_trigger_unused_expect_error }}
</template>
```
