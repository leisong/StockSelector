# runtime

## 负责什么

- 放置 workflows、CLI、jobs、replay、export 等运行编排入口。
- 负责把 `service`、`repo`、`config` 组织为可执行流程。
- 负责运行时装配，而不是业务规则定义。

## 不负责什么

- 不负责业务规则本体。
- 不负责硬编码选股逻辑。
- 不负责硬编码交易逻辑。

## 允许依赖

- 允许依赖 `types`。
- 允许依赖 `config`。
- 允许依赖 `repo`。
- 允许依赖 `service`。

## 禁止依赖

- 禁止依赖 `ui`。

## 当前阶段说明

- Phase 0 仅保留目录与职责说明，不放 CLI 或 workflow 实现。
