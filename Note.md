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
