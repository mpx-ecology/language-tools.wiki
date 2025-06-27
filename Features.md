## 功能概览

| Feature                                 | New               |
| ----------------------------------------| ----------------- |
| 语法高亮                                 | ✅                |
| SFC blocks 语言支持                      | ✅                |
| Emmet 支持                              | ✅                |
| \<template\> 支持 TS 类型检查、补全提示... | ✅                |
| \<template\> 支持定义跳转、查找参考引用    | ✅                |
| \<template\> 样式类名跳转 \<style\>      | ✅                |
| \<template\> 自定义组件跳转              | in Progress       |
| \<script ts\> 支持关联 tsconfig 配置     | ✅                |
| SFC blocks 编辑器视图拆分                | ✅                |
| 原生组件标签及属性补全提示 (wx:xxx)        | ✅                |
| 格式化 formatter                        | in Progress (60%) |

## \<template\> TS 类型检查

> [!NOTE]
>
> 完善中..

## \<template\> 注释指令

### \<!-- @mpx-ignore --\>

类似 `// @ts-ignore` 注释指令，可以忽略下一行 TS 报错。

```html
<template>
  <view>
    <!-- @mpx-ignore -->
    <Popup title="{{error_unknownProp}}" />
  </view>
</template>
```

### \<!-- @mpx-expect-error --\>

类似 `// @ts-expect-error` 注释指令，可以临时忽略下一行 TS 报错。

```html
<template>
  <view>
    <view>
      <!-- @mpx-expect-error -->
      {{ error_unknownProp }}
    </view>
    <view>
      <!-- @mpx-expect-error 多余的注释会触发报错 TS Error: Unused '@ts-expect-error' directive. -->
      {{ knownProp }}
    </view>>
  </view>
</template>
```

### \<!-- @mpx-skip --\>

`<!-- @mpx-skip -->` 注释指令，不仅可以忽略下一行 TS 报错，而且会跳过下一行代码的所有 TS 功能特性（类型推导、定义跳转等等）。请谨慎使用。

```html
<template>
  <view>
    <!-- @mpx-skip -->
    <view> {{ error_unknownProp }} </view>
    <!-- @mpx-skip -->
    <view> {{ knownProp }} </view>
  </view>
</template>
```

