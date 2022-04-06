本文档记录自 `v2.14.0` 版本开始后续的部分集成方升级中可能遇到的一些 BK 问题。

## 新增 `@opensumi/ide-utils` 模块，部分工具方法引入方式调整

> 自 v2.17.0 版本起，见 [#784](https://github.com/opensumi/core/pull/784)

由于 opensumi 中的工具方法存在较多的重复性，该版本我们对 utils 相关的代码进行了归纳整理，移除了大部分非必要方法，抽取出了 `@opensumi/ide-utils` 模块，开发者依旧可以从 `@opensumi/ide-core-common`， `@opensumi/ide-core-browser`， `@opensumi/ide-core-node` 中引入相应的工具方法。同时使用上有下列变化：

#### 1. 部分工具方法使用方式调整

针对部分工具方法可能存在重复方法问题，如 `strings`, `objects`, `arrays`, `path` 等方法，后续需要通过如下方式获取具体的方法：
```ts
import { path } from '@opensumi/ide-core-common';

const { Path } = path;
```

详细改动见：[utils/src/index.ts](https://github.com/opensumi/core/blob/9a3001740d9e2b0c03d7351285b75ec6293cd956/packages/utils/src/index.ts)

#### 2. 替换 glob 中的 parse 方法

将 `glob` 工具方法中的 `parse` 方法替换为了 `parseGlob` 更明确的写法

#### 3. 移除了 platform 中定义的冗余 OS.type

后续 `platform.ts` 及 `os.ts` 文件中使用相同的 `OperatingSystem` 定义，同时，在 `ICommonService` 中使用 `getBackendOS` 方法返回类型将不会是 `OS.type` 而是 `OperatingSystem`。 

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
