本文档记录自 `v2.14.0` 版本开始后续的部分集成方升级中可能遇到的一些 BK 问题。

## 部分模块导出结构调整

> 自 v2.17.0 版本起，见 [#639](https://github.com/opensumi/core/pull/639)

部分模块，如 `ExtensionModule`, `ProcessModule`, `ExpressFileServerModule`, `SearchModule` 不再导出 node 层内容，集成方需要进行修改，将下面的引入结构：

```ts
import { ExtensionModule } from '@opensumi/ide-extension';
import { ProcessModule } from '@opensumi/ide-process';
import { ExpressFileServerModule } from '@opensumi/ide-express-file-server';
import { SearchModule } from '@opensumi/ide-search';
```

修改为:

```ts
import { ExtensionModule } from '@opensumi/ide-extension/lib/node';`
import { ProcessModule } from '@opensumi/ide-process/lib/node';
import { ExpressFileServerModule } from '@opensumi/ide-express-file-server/lib/node';
import { SearchModule } from '@opensumi/ide-search/lib/node';
```

## Electron 端无法建立 ExtHost 的连接

> 自 v2.16.0 版本起，见 [#616](https://github.com/opensumi/core/pull/616)

该版本中修改了 Electron 下使用的连接后端的函数名, 请保持你的 preload.js 与 @opensumi/ide-core-electron-main/browser-preload/index.js 文件同步。
比如在你的 preload.js 中 require 该文件即可。

修改 `browser/app.tsx`:
```diff
- const netConnection = await window.createRPCNetConnection();
- app.start(mainDom, 'electron', createSocketConnection(netConnection));
+ app.start(mainDom, 'electron', electronEnv.getSocketConnection());
```

## Connection 模块中不再默认导出 `createSocketConnection` 方法

> 自 v2.15.0 版本起，见 [#551](https://github.com/opensumi/core/pull/551)

集成方如果集成中遇到了在 `@opensumi/ide-connection` 中找不到 `createSocketConnection` 的问题。

前端导出方法代码需修改为：

```ts
import { createSocketConnection } from '@opensumi/ide-connection/lib/browser';
```
后端导出方法代码需修改为：

```ts
import { createSocketConnection } from '@opensumi/ide-connection/lib/node';
```
