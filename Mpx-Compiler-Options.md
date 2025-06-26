Mpx VS Code 插件支持读取 tsconfig.json 文件中的 `mpxCompilerOptions` 编译配置选项来实现更高级地自定义功能。

`tsconfig.json` 示例：

```diff
{
  "compilerOptions": {
    "lib": ["esnext", "dom"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "skipLibCheck": true,
    "allowJs": true,
    "declaration": true,
    "noEmit": true,
    "jsx": "preserve",
    "baseUrl": ".",
  },
+ "mpxCompilerOptions": {
+   "optionsComponentCtor": ["createComponent", "createComponentNew"]
+   "optionsPageCtor": ["createPage", "createPageNew"]
+   // ...
+ },
  "include": ["**/*"]
}
```

## optionsComponentCtor

- **Type** : `string[]`
- **Default** : `["createComponent"]`

选项式语法组件中，用于创建组件的默认方法，默认是用 `@mpxjs/core` 导入的 `createComponent`，如果有使用自定义的创建方法，比如自定义的 `createComponentNew`，可以通过该选项配置。注意需要和 `createComponent` 遵循相同的类型定义。

## optionsPageCtor

- **Type** : `string[]`
- **Default** : `["createPage"]`

选项式语法组件中，用于创建页面的默认方法，默认是用 `@mpxjs/core` 导入的 `createPage`，如果有使用自定义的创建方法，比如自定义的 `createPageNew`，可以通过该选项配置。注意需要和 `createPage` 遵循相同的类型定义。

## skipTemplateCheck

- **Type** : `boolean`
- **Default** : `false`

`true` 表示跳过 \<templaye\> 模块部分的类型检查、定义跳转等等 TS 功能，默认 `false` 不跳过。