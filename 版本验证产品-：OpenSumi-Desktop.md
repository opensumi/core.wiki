## 获取需要测试的 Sumi 版本

首先找到测试版本的 Pre Release 的 issue，比如：

- [🤖 OpenSumi Pre-Release 2.16.11-next](https://github.com/opensumi/core/issues/813)

评论中会有最新版本：

<img width="1032" alt="image" src="https://user-images.githubusercontent.com/13938334/163799887-b81e1689-e5c3-43ab-b6af-235fb2bc2c4f.png">


## 打开 OpenSumi Desktop 的仓库

OpenSumi Desktop 的链接为：https://github.com/opensumi/ide-electron

Clone 到本地后修改 `product.json` 中的 `sumiVersion` 为最新的版本。

```
git clone git@github.com:opensumi/ide-electron.git
```

修改 `product.json` 中的 `sumiVersion` 为刚才获取到的最新的版本。

```sh
node ./scripts/apply-product.js
yarn
yarn download-extension
yarn pack:arm64
# yarn pack:x64
```

注意，下载插件时可能需要翻越防火墙。


打包出的内容位于 `out-x64` 或者 `out-arm64` 的文件夹中。

### 不打包直接打开

修改 `product.json` 中的 `sumiVersion` 为刚才获取到的最新的版本。

```sh
node ./scripts/apply-product.js
yarn
yarn download-extension
yarn start
```


