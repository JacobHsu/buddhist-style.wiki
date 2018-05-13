### webpack

webpack3 升级到 webpack4

`module.loaders` 替換為 `modules.rules`  

```
module: {
  loaders: [
    ...
  ]
}
```

替換為：
```
module: {
  rules: [
    ...
  ]
}
```

新的 webpack4 添加了默認的設定，我們可以不用在指定資料夾了  

entry 預設資料夾在 `./src`  
output.path 預設資料夾在 `./dist`  

[Webpack 4 更快打包，更少設定](https://medium.com/reactmaker/webpack-4-%E6%9B%B4%E5%BF%AB%E6%89%93%E5%8C%85-%E6%9B%B4%E5%B0%91%E8%A8%AD%E5%AE%9A-10ee88a82a14)  
