# Phase 0: Architecture Scaffold

## 阶段目标

- 建立项目目录骨架。
- 明确分层边界与依赖规则。
- 明确 `service` 的业务领域拆分。
- 为后续 Phase 1 及之后的实现提供稳定落点。

## 本阶段范围

- 创建顶层分层目录：
  - `types`
  - `config`
  - `repo`
  - `service`
  - `runtime`
  - `ui`
  - `policy`
  - `audit`
- 在 `service` 下建立业务子域目录：
  - `market`
  - `sector`
  - `stock`
  - `pattern`
  - `trade`
  - `backtest`
- 为各层与各子域补充职责说明文档。
- 固化 Phase 0 的目标、范围、非目标、产出物与验收标准。

## 本阶段不做什么

- 不写业务实现代码。
- 不接入任何数据源。
- 不写 Tushare 相关代码。
- 不写 provider / LLM 调用。
- 不写回测实现逻辑。
- 不写 CLI 实现。
- 不写 UI 实现。
- 不引入实盘交易、broker、多账户相关内容。

## 预期产出物

- 清晰的项目目录骨架。
- 各层职责说明文档。
- `service` 各业务子域职责说明文档。
- 当前阶段文档 `phase_00_architecture_scaffold.md`。

## 验收标准

- 顶层目录结构清晰，且与 `AGENTS.md` 一致。
- `service` 业务领域拆分明确，目录命名体现业务意图。
- 各层与各子域都有明确的职责边界、允许依赖与禁止依赖说明。
- 当前仓库中没有业务实现代码污染骨架。
- 后续 Phase 1 可以直接在既有边界内补充 `types` 与 `config` 基础层。

## 当前状态

- 状态：completed
- `AGENTS.md` 已读取并作为本阶段约束来源。
- `plans/ROADMAP.md` 已读取并确认当前处于 Phase 0。
- 本阶段文档已建立。
- 目录骨架与职责说明文档已落地并与当前阶段目标一致。

## 遗留问题

- Phase 1 中需要进一步定义 `types` 与 `config` 的具体模块划分。
- Phase 2 中需要明确 `repo` 的接口颗粒度与标准化输入输出。
- Phase 7 的 UI 仅保留为调试/复盘工具占位，具体技术方案后续再定。
