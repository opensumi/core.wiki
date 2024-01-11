##### 注解介绍：
​​
| 注解 | 描述 |
| --- | --- |
| 🏃 | 该项目已经正在进行 |
| 💪 | 强目标，一定会实现的目标 |
| 🚀 | 探索性目标，作为探索选项，不一定会在今年内实现 |

## 2024 年 Roadmap

2024 年我们的重点是发布 **OpenSumi 3.0（AI Native IDE Framework）**，围绕 3.0 要做的事情包括但不限于下列事项：

- AI Native 模块发布：提供 AI 原生的 IDE 交互体验
- OpenSumi Design 发布：提供 AI 原生的设计风格
- 通信层改造：去除 jsonrpc 协议，使用 fury 压缩后的二进制方式协议提高 IDE 通信性能
- 插件市场迁移：插件市场由阿里云迁移至支付宝小程序云，提供更稳定的服务
- 插件 API 适配：更新的 VS Code 插件 API 适配

### AI Native IDE Framework
大模型重构 IDE 能力，提高研发体验及 IDE 产品体验，涉及 IDE 能力包括：
- [ ] 🏃 代码补全
- [ ] 🏃 重构/代码优化等 inline chat 能力
- [ ] 🏃 运行/调试/测试
- [ ] 🏃 终端/问题诊断
- [ ] 🏃 搜索
- [ ] 🏃 IDE 设置/命令
- [ ] 🏃 IDE Agent 扩展
- [ ] 🏃 OpenSumi Design

### 基础依赖升级

- [ ] 🏃 React 18 升级，移除 mobx 依赖
- [ ] 🏃 monaco 升级至 0.45
- [ ] 💪 webpack 4 升级至 5

### 性能优化
- [ ] 🏃 去除 jsonrpc 协议，使用 fury 压缩后的二进制方式协议提高 IDE 通信性能

### 插件体系
- [ ] 💪 VS Code 1.85.0 API 适配
- [ ] 💪 插件市场由阿里云迁移至支付宝小程序云，提供更稳定的服务

### 架构改进
- [ ] 💪 自定义视图能力升级
- [ ] 💪 Node 多进程改造 @mmhunter
- [ ] 💪 Electron 原生弹窗支持 [#2242](https://github.com/opensumi/core/issues/2242)

## 文档

- [ ] 💪 AI Native IDE 模块集成文档
- [ ] 💪 新增自定义视图完整文档及案例
  - [ ] 自定义 OpenSumi 视图内容文档 [#83](https://github.com/opensumi/docs/issues/83)
