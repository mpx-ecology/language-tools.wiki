> [!important]
>
> 本文章用于指导插件开发贡献者如何实现定制化的错误提示。完整的实现链路不在此赘述，主要描述需要修改和关注的部分源码。

开始前，开发者需要先阅读本仓库 [贡献指南](https://github.com/mpx-ecology/language-tools/blob/main/CONTRIBUTING.md)。

## `<template>`

模板中最重要的变量相关检测部分已经实现，并且依靠 TS Server 类型检测和错误提示，一般不需要开发者额外关注。语法层面和属性层面需要定制化开发。

### 语法层面

语法层面报错提示依赖编译时的错误收集，目前已经封装了错误收集方法，在 AST 编译转换过程中使用该方法进行错误收集即可，收集后会自动根据错误信息（包含位置信息）进行错误提示。参考如下源码。

- 模板错误收集方法：[`createMpxCompilerError`](https://github.com/mpx-ecology/language-tools/blob/01c6ad3ac38353ae83605bfd77dbcfbe05d35f75/packages/language-core/src/utils/errors.ts#L7)
- [具体使用示例](https://github.com/mpx-ecology/language-tools/blob/01c6ad3ac38353ae83605bfd77dbcfbe05d35f75/packages/language-core/src/utils/transformMpxTemplate.ts#L506)：如果 `wx:for`、`wx:if` 双括号表达式前后包含空格（会导致编译时错误），应当错误提示。
- 错误码 [`MpxErrorCodes`](https://github.com/mpx-ecology/language-tools/blob/01c6ad3ac38353ae83605bfd77dbcfbe05d35f75/packages/language-core/src/utils/errors.ts#L19)
- 错误码对应的错误提示信息 [`mpxErrorMessages`](https://github.com/mpx-ecology/language-tools/blob/01c6ad3ac38353ae83605bfd77dbcfbe05d35f75/packages/language-core/src/utils/errors.ts#L28)

done & todo：

- [x] `wx:for`、`wx:if` 双括号表达式前后不应该包含空格，否则会导致编译时错误
- [ ] `wx:elif` `wx:else` 在 `wx:if` 之前使用 ..

### 属性类型

这部分链路已经打通，后续按照现有模板补充完善组件属性类型。

- [`nativeComponentsTypes_refer.ts`](https://github.com/mpx-ecology/language-tools/blob/main/packages/language-core/src/codegen/globalTypes/nativeComponentsTypes_refer.ts)

## `<style>`

关于样式部分的限制提示，比如输出 RN 端的选择器和样式限制，目前是缺失的。

todo：

- [ ] 解析 style 源码根据 AST 遍历收集。

## `<json>`

`<script type="application/json">` 部分依靠自定义的 JSON Schema 进行 Lint 检测，后续需要的话可以进一步结合 AST 编译转换进行错误收集。

- [`mpxJsonSchema`](https://github.com/mpx-ecology/language-tools/blob/main/packages/language-service/src/data/mpxJsonSchema.ts)