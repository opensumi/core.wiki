## 获取需要测试的 Sumi 版本

首先找到测试版本的 Pre Release 的 issue，比如：

- [🤖 OpenSumi Pre-Release 2.16.11-next](https://github.com/opensumi/core/issues/813)

评论中会有最新版本：

<img width="1032" alt="image" src="https://user-images.githubusercontent.com/13938334/163799887-b81e1689-e5c3-43ab-b6af-235fb2bc2c4f.png">


## 自动构建

打开：https://github.com/opensumi/ide-electron/actions/workflows/pack-for-test.yml

点击 Run Workflows, 然后输入相应参数即可。

<img width="335" alt="CleanShot 2022-07-11 at 10 15 22@2x" src="https://user-images.githubusercontent.com/13938334/178176146-c77ba0e3-6eef-4771-b08b-8853bf40387f.png">

随后就等待构建完成即可。

随后在 Workflow 详情中下载产物即可。

<img width="1500" alt="image" src="https://user-images.githubusercontent.com/13938334/163807372-6657f48d-f1ca-43f1-a714-9d4833dfcf43.png">


## 手动构建

### 打开 OpenSumi Desktop 的仓库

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


