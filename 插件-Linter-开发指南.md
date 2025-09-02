> [!important]
>
> 文档用于指导开发贡献者如何开发 Mpx 插件 Linter 错误提示功能。

开始前，开发者需要先阅读本仓库 [贡献指南](https://github.com/mpx-ecology/language-tools/blob/main/CONTRIBUTING.md)。

## `<template>`

模板中最重要的变量相关检测部分已经实现，并且依靠 TS Server 类型检测和错误提示，一般不需要开发者额外关注。语法层面和属性层面需要定制化开发。

### 语法层面

语法层面报错提示依赖编译时的错误收集，目前已经封装了错误收集方法，在 AST 编译转换过程中使用该方法进行错误收集即可，收集后会自动根据错误信息（包含位置信息）进行错误提示。参考如下源码。

- 模板错误收集方法：[`createMpxCompilerError`](https://github.com/mpx-ecology/language-tools/blob/01c6ad3ac38353ae83605bfd77dbcfbe05d35f75/packages/language-core/src/utils/errors.ts#L7)
- [具体使用示例](https://github.com/mpx-ecology/language-tools/blob/01c6ad3ac38353ae83605bfd77dbcfbe05d35f75/packages/language-core/src/utils/transformMpxTemplate.ts#L506)：如果 `wx:for`、`wx:if` 双括号表达式前后包含空格（会导致编译时错误），应当错误提示。
- 错误码 [`MpxErrorCodes`](https://github.com/mpx-ecology/language-tools/blob/01c6ad3ac38353ae83605bfd77dbcfbe05d35f75/packages/language-core/src/utils/errors.ts#L19)
- 错误码对应的错误提示信息 [`mpxErrorMessages`](https://github.com/mpx-ecology/language-tools/blob/01c6ad3ac38353ae83605bfd77dbcfbe05d35f75/packages/language-core/src/utils/errors.ts#L28)

### 原生组件属性类型校验

内置支持的原生组件的 TS 类型在文件 [`nativeComponentsTypes_refer.ts`](https://github.com/mpx-ecology/language-tools/blob/main/packages/language-core/src/codegen/globalTypes/nativeComponentsTypes_refer.ts) 中声明定义，比如：

```ts
// packages/language-core/src/codegen/globalTypes/nativeComponentsTypes_refer.ts
interface MpxIcon {
  type: string
  size?: number | string
  color?: string
}
```

其中必填的属性比如 `type` 如果缺失，会提示 TS 错误，如下图所示。属性类型不符合定义也会报错提示。

<img width="750" alt="image" src="https://github.com/user-attachments/assets/a131d79a-ec5d-437d-9d5d-b96b1ac5a598" />

注意：必填属性如果在输出不同端有差异时应当取更宽松的要求。比如某个属性在 RN 段要求必填，但是其他端非必填时，类型应当为可选，防止输出其他端意外错误提示。

> [!NOTE]
>
>目前文件中定义的属性类型参考自微信小程序官方文档，如果后续 Mpx 有组件属性变更或者新增组件需要同步更新这里的类型。

## `<style>`

- `<style>` 部分语法 Linter 依赖内置的 `CSS/SASS/Less` 语法检测。
- 未来会考虑增加输出 RN 端的选择器和样式限制。

## `<json>`

`<script type="application/json">` 目前依赖自定义的 [JSON Schema](https://github.com/mpx-ecology/language-tools/blob/main/packages/language-service/src/data/mpxJsonSchema.ts) 进行 Lint 检测提示。包括 hover 文案、属性提示补全、属性 value 类型等等。