## 功能概览

新版本插件功能特性与旧版本插件对比如下：

| Feature                                      | Legacy | New           |
| -------------------------------------------- | ------ | ------------- |
| 语法高亮                                     | ✅     | ✅            |
| SFC blocks 语言支持                          | ✅     | ✅            |
| Emmet 支持                                   | ✅     | ✅            |
| 代码片段 snippets                            | ✅     | ✅ (enhanced) |
| 格式化 formatter                             | ✅     | ✅ (enhanced) |
| \<template\> 原生组件标签及属性补全提示      | ✅     | ✅ (enhanced) |
| 关联 tsconfig 配置                           | ✅     | ✅ (enhanced) |
| 支持 Monorepo                                | ❌     | ✅            |
| 支持选择 typescript 版本                     | ❌     | ✅            |
| SFC 编辑器视图拆分                           | ❌     | ✅            |
| \<template\> 支持 TS 类型检查、补全提示...   | ❌     | ✅            |
| \<template\> 支持定义跳转、查找参考引用      | ❌     | ✅            |
| \<template\> 样式类名跳转 \<style\>          | ❌     | ✅            |
| \<template\> style 属性支持原生 CSS 补全提示 | ❌     | ✅            |
| \<template\> 原生组件属性检查                | ❌     | ✅            |
| \<template\> 自定义组件跳转                  | ❌     | ✅            |
| \<template\> `{{}}` 内插值代码高亮显示       | ❌     | ✅            |
| \<json\> mpx json 语法 schema 支持           | ❌     | ✅            |

> [!NOTE]
> 如果安装过 Mpx 两款历史就版本插件，右下角会出现“前往卸载”的提醒弹窗，请根据提示手动卸载或关闭就版本插件以避免潜在冲突。（如下图所示）
> <details>
> <summary>图片</summary>
> <img width="551" alt="Snipaste_2025-06-24_11-03-56" src="https://github.com/user-attachments/assets/82a0813d-6aaf-4f0b-9f1e-53d4f65e22e3" />
> </details>

## template 模板中的 TS 智能提示

Mpx `<template>` 模板中的变量支持 TS 类型提示、类型检查、自动补全、定义跳转等等 TS 相关功能，在当前文件使用 `<script lang="ts">` 情况下，将会提供更加严谨地类型检查。

<img width="750" alt="模板中的类型提示" src="https://github.com/user-attachments/assets/be37292e-c792-4c0a-99b6-f7dba276fc8f" />

<img width="750" alt="模板中的类型报错" src="https://github.com/user-attachments/assets/b5da54f5-101f-402c-893b-d4793b43da7d" />

另外，在 `wx:for`、`wx:if` 等模板指令下还支持类型推导和收窄，复杂对象变量还支持属性智能补全等等，更多 TS 惊喜功能期待您的解锁～

## template 标签和属性补全

- 原生组件标签补全

<img width="750" alt="原生组件标签补全" src="https://github.com/user-attachments/assets/a267d160-da98-4190-9682-6d16e43570c7" />

- 自定义组件标签补全

<img width="750" alt="自定义组件标签补全" alt="Snipaste_2025-07-11_21-26-44" src="https://github.com/user-attachments/assets/0c8b6d86-3963-4b5a-b575-85787fbff73e" />

- 模板指令/属性补全

<img width="750" alt="属性补全" src="https://github.com/user-attachments/assets/4f59c03d-9dd7-4a68-bce8-9a31bb63ce7d" />

## template 标签和属性 Hover

- 原生组件标签 Hover

<img width="750" alt="原生组件标签 Hover" src="https://github.com/user-attachments/assets/e68d76e0-1008-491e-9458-5747e29a1b9b" />

- 模板指令/属性 Hover

<img width="750" alt="模板指令/属性 Hover" src="https://github.com/user-attachments/assets/3591f467-8538-41c5-a6fa-ba38bea41722" />

## template style 属性支持原生 CSS 补全提示 + Hover 展示

> [!TIP]
>
> 此功能暂不支持包含任何 `{{xxx}}` 双花括号变量的 style 属性值，比如 `style="color: {{myColor}}"` 中此功能暂不可用。

<img width="750" alt="Snipaste_2025-07-01_21-12-15" src="https://github.com/user-attachments/assets/48762989-c7a0-47b0-95cd-a2befa603126" />

<img width="750" alt="Snipaste_2025-07-01_21-12-36" src="https://github.com/user-attachments/assets/acdf4b17-564e-4195-9f99-e86669fa0db7" />

<img width="750" alt="Snipaste_2025-07-01_21-13-14" src="https://github.com/user-attachments/assets/a6e60024-d3eb-43da-8983-7b69fbaea178" />

## template 自定义组件支持跳转

同时也支持多种可能的开源跳转：

<img width="750" alt="template 自定义组件支持跳转9" src="https://github.com/user-attachments/assets/e09b2db6-31f5-4f5d-99ae-c23640f5fce7" />

## json 模块支持路径跳转

<img width="750" alt="json 模块支持路径跳转" src="https://github.com/user-attachments/assets/d3eb5ef6-c617-45a3-8465-96281e501e8e" />

## json 模块路径正确性校验

<img width="750" alt="json 模块路径正确性校验" src="https://github.com/user-attachments/assets/46314a99-5eba-4f6c-8d13-cdbca8788fe3" />

## `<script type="application/json>` 模块支持 mpx-json schema 

mpx-json schema 为 json 提供自动补全、hover 提示、类型校验等功能

<img width="750" alt="mpx-json-schema" src="https://github.com/user-attachments/assets/c9f13989-eb07-45d8-b03c-00512cfec772" />

## 代码片段 snippets

支持快速使用预定义的 Mpx 代码片段模板 snippets。当然，用户也可以基于 [VS Code snippets](https://code.visualstudio.com/docs/editing/userdefinedsnippets#_create-your-own-snippets) 功能自行配置代码片段。

<img width="750" alt="代码片段 snippets" src="https://github.com/user-attachments/assets/f7abb56d-9c91-43e1-bee3-5c599efc3b66" />

## 格式化 formatter

`.mpx` 文件中右键选择格式化工具 -> 配置默认格式化工具

<img width="750" alt="格式化 formatter" src="https://github.com/user-attachments/assets/4501e262-7c18-494f-9f60-9265b7a620ca" />

### 模块级缩进

旧版本插件中 <script> 模块格式化会统一缩进一个 `tab`，新版本中默认不会缩进并且可以自行配置某个模块是否缩进。

<img width="750" alt="格式化设置" src="https://github.com/user-attachments/assets/7207d6fc-a335-458b-b5b9-ad14753c6697" />

### template 格式化

- `template` 采用 VS Code 内置的 HTML 插件提供的格式化能力，我们在 Mpx 插件配置中提供了额外的个性化配置选项（优先级高于 HTML 选项配置）。其他更多格式化选项请参考内置 HTML 插件提供的 format [格式化选项](https://code.visualstudio.com/docs/languages/html#_formatting)。

<img width="750" alt="template 格式化配置" src="https://github.com/user-attachments/assets/c1794c42-ddc3-40fd-97e8-69df6230e224" />

- 另外，我们还提供使用 `Prettier` 格式化 `<template>` 选项（如下图所示），默认关闭。开启后，会自动读取项目中的 [Prettier 配置文件](https://prettier.io/docs/configuration)。注意，开启此选项后，需要保证项目依赖中存在 `prettier` 安装包才会生效。

<img width="750" alt="template prettier 格式化配置" src="https://github.com/user-attachments/assets/6c1ed05f-a5db-41ce-9698-502726963464" />

### script 格式化

- `JS/JS` 默认采用 VS Code 内置的 Typescript 插件提供的格式化能力。更多格式化选项请参考内置 Typescript 插件提供的 format [格式化选项](https://code.visualstudio.com/docs/languages/typescript#_formatting)。

- 另外，我们还提供使用 `Prettier` 格式化 `JS/TS` 选项（如下图所示），默认关闭。开启后，会自动读取项目中的 [Prettier 配置文件](https://prettier.io/docs/configuration)。注意，开启此选项后，需要保证项目依赖中存在 `prettier` 安装包才会生效。

<img width="750" alt="script prettier 格式化配置" src="https://github.com/user-attachments/assets/30ac5733-bdb2-430a-8356-ab963dc5041a" />

### style 格式化

- `CSS`, `SCSS`, `Less`, `postcss` 均是采用 VS Code 内置的 CSS 插件提供的格式化能力。更多格式化选项请参考内置 CSS 插件提供的 format [格式化选项](https://code.visualstudio.com/docs/languages/css#_formatting)。


- `Stylus` 由于 CSS 插件不支持，所以我们采用开源 [Stylus Supremacy](https://thisismanta.github.io/stylus-supremacy) 工具进行格式化。更多格式化选项请参考 Stylus Supremacy [格式化选项](https://thisismanta.github.io/stylus-supremacy/#options)。

<img width="750" alt="Stylus 格式化配置" src="https://github.com/user-attachments/assets/5d361e69-8c7f-4a90-95f2-276d27415473" />

## SFC 编辑器视图拆分

### 使用方式

1. 打开 `.mpx` 文件后，点击右上角 Mpx 小图标：

<img width="750" alt="SFC 编辑器视图拆分" src="https://github.com/user-attachments/assets/fe908f64-6664-45b3-867a-1cd24020650b" />

2. VS Code 命令模式打开：
  
<img width="750" alt="Snipaste_2025-06-27_14-35-11" src="https://github.com/user-attachments/assets/7f7a8bbf-cb77-4506-b11c-01203fa6a104" />

### 拆分效果

- 默认是左右拆分布局：

<img width="750" alt="左右拆分布局" src="https://github.com/user-attachments/assets/8fc8669d-a6b7-4896-aedc-fc391eff1fda" />

- 点击 Mpx 拆分图标旁边的布局按钮，可以转换成上下拆分布局：

<img width="750" alt="上下拆分布局" src="https://github.com/user-attachments/assets/854d5fa6-4f44-4350-89f7-19b1cb7385a3" />

- 再次点击 Mpx 小图标即可关闭拆分效果。另外，如果想调整左右展示的模块，可以在 Mpx 插件设置中修改：

<img width="750" alt="拆分设置" src="https://github.com/user-attachments/assets/e5f35903-2065-4020-a650-0494e6a009f0" />

## 选择 typescript 版本

打开 `.mpx` 文件时，底部状态栏提供了 mpx 快捷指令面板，包括打开 `tsconfig.json` 和选择 typescript 版本。

类似 VS Code 中 `.ts` 文件，`.mpx`（`<script ts>`） 也支持选择 typescript 版本。通常在调试 TS 版本相关问题时可能用到此功能。

<img width="750" alt="Snipaste_2025-06-27_15-21-04" src="https://github.com/user-attachments/assets/c5e316f1-b7e4-483e-acc5-583084a8351e" />

可以选择 VS Code 内置 TS 版本 或者工作区版本（node_modules 中安装版本）：

<img width="750" alt="Snipaste_2025-06-27_15-31-28" src="https://github.com/user-attachments/assets/65ee723d-42de-412e-9cec-9e318bd95490" />

> [!TIP]
>
> 这里的 typescript 版本只会影响 VS Code 中 TS 功能，不会影响 CI/CD 中的 ts-loader 等功能（以 node_modules 版本为准）。

## tsconfig 支持 mpxCompilerOptions 选项

Mpx VS Code 插件支持读取 tsconfig.json 配置文件中的 `mpxCompilerOptions` 编译配置选项来实现更高级地自定义功能。

详见：[Mpx Compiler Options](https://github.com/mpx-ecology/language-tools/wiki/Mpx-Compiler-Options)。

## template 注释指令

### @mpx-ignore

类似 `// @ts-ignore` 注释指令，可以忽略下一行 TS 报错。

```html
<template>
  <view>
    <!-- @mpx-ignore -->
    <Popup title="{{error_unknownProp}}" />
  </view>
</template>
```

### @mpx-expect-error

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

### @mpx-skip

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

### \<template\> `{{}}` 内插值代码高亮显示

借鉴 Vue 插值代码高亮功能。

<img width="750" alt="Snipaste_2025-09-16_19-51-29" src="https://github.com/user-attachments/assets/1d1b2236-ca0f-4df8-a621-87377417abc8" />

此功能默认打开，可在设置中手动关闭。

<img width="750" alt="Snipaste_2025-09-16_19-54-28" src="https://github.com/user-attachments/assets/ec346b0f-ab71-4a8f-b9f8-763ff4c420c9" />

