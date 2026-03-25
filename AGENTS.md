# AGENTS.md

## 项目定位

这是一个面向 A 股的选股、形态评分与回测研究系统。

当前阶段只关注：
- 市场环境判断
- 板块强弱分析
- 个股粗筛
- 可选的形态评分
- 日频回测
- 可视化/调试与结果复盘

当前不考虑：
- 实盘交易
- broker 接入
- 多账户
- 复杂风控中心
- 生产级调度系统

---

## 核心架构

采用以下主分层：

types -> config -> repo -> service -> runtime

外围层：
- ui
- policy
- audit

在 `service` 下按业务领域拆分：
- market
- sector
- stock
- pattern
- trade
- backtest

---

## 各层职责

### types
放：
- 公共领域模型
- 枚举
- 输入输出 schema
- 状态对象
- 结果对象

不放：
- 业务逻辑
- 数据访问
- 运行流程
- 配置值

### config
放：
- 策略参数
- 回测参数
- provider 选择
- 阈值
- feature flags
- 版本标识

不放：
- 数据加载逻辑
- 规则执行逻辑
- repo 实现细节

### repo
放：
- 所有数据访问与持久化
- 市场数据读取
- 缓存读写
- 评分结果存储
- 回测结果存储
- 审计记录存储

不放：
- 市场判断
- 选股规则
- 评分决策
- 交易决策
- runtime 编排

### service
放：
- 全部业务逻辑
- 市场/板块/个股判断
- 样本构建
- 评分协调
- 交易规则
- 回测逻辑

不放：
- CLI 参数解析
- 调度 wiring
- UI 展示逻辑
- repo 底层细节

### runtime
放：
- workflows
- CLI
- jobs
- replay
- export

不放：
- 业务规则本体
- 硬编码选股逻辑
- 硬编码交易逻辑

### ui
放：
- 调试与复盘页面
- 图表查看
- 候选结果查看
- 评分结果查看
- 回测结果查看

不放：
- 核心业务逻辑
- repo 内部实现
- 隐式筛选逻辑

### policy
放：
- 规则包
- 策略版本组合
- 实验 preset

### audit
放：
- 决策留痕
- run 元数据
- provider / config / rule 版本追踪

---

## 依赖规则

允许：
- `config -> types`
- `repo -> types, config`
- `service -> types, config, repo`
- `runtime -> types, config, repo, service`
- `ui -> 稳定输出 / 展示适配层`
- `policy -> types, config`
- `audit -> types`

禁止：
- `types -> *`
- `config -> repo/service/runtime/ui`
- `repo -> service/runtime/ui`
- `service -> runtime/ui`
- `runtime -> ui`
- `ui -> repo 内部实现`

---

## 设计原则

1. 先做骨架，再做实现。
2. 业务逻辑必须放在 service，不能散落在脚本里。
3. repo 只做数据读写，不做业务判断。
4. runtime 只做编排，不定义规则。
5. ui 只消费结果，不反向驱动核心逻辑。
6. 评分相关逻辑统一放在 `pattern` 领域。
7. 回测只消费标准化结果或缓存产物，不直接依赖临时 provider 行为。
8. 优先结构化输出，不依赖自由文本。
9. 优先小而清晰的模块，不要堆一个“大而全”文件。

---

## 可视化 / 调试要求

可视化很重要，它是本项目的调试手段之一。

用途包括：
- 查看某日大盘、板块、候选股走势
- 核对结果是否符合预期
- 辅助修改粗筛、评分与规则

要求：
1. 可视化优先作为调试/复盘工具，而不是主业务逻辑的一部分。
2. 可视化应尽量消费标准化 artifact / snapshot / normalized result。
3. 不要让 UI 直接依赖 repo 内部实现或 service 内部细节。
4. 当前阶段允许先整合进现有项目，但应按未来可拆出的模块方式组织。

---

## 阶段计划规则

本项目采用：
- `plans/ROADMAP.md`：全局阶段路线
- `plans/phases/phase_xx_*.md`：当前阶段计划

规则：
1. 进入新阶段前，必须先阅读：
   - `AGENTS.md`
   - `plans/ROADMAP.md`
   - 当前 phase 文档（如果存在）
2. 若当前 phase 文档不存在，先创建草案，再开始实施。
3. Codex 可以维护当前 phase 文档，但不得擅自修改 roadmap 的大阶段定义。
4. phase 文档应记录：
   - 阶段目标
   - 本阶段范围
   - 本阶段不做什么
   - 产出物
   - 验收标准
   - 当前状态
   - 遗留问题
5. phase 文档不需要写成逐 step 流水账，只在阶段开始、重要变化、阶段结束时更新。

---

## 工作方式要求

当被要求开始新工作时，默认顺序为：

1. 先确认当前处于哪个 phase
2. 读取 AGENTS.md 与 ROADMAP.md
3. 创建或更新当前 phase 文档
4. 明确本轮范围与非目标
5. 再开始具体实现

当被要求做 scaffold 时，顺序为：

1. 先建目录
2. 再写职责说明
3. 再建 types/config 骨架
4. 再建 repo 接口
5. 再建 service
6. 再建 runtime
7. UI 放后面

---

## 命名要求

优先用清晰、体现业务意图的名字。

推荐：
- `market_regime_service`
- `sector_ranking_service`
- `pattern_score_orchestrator`
- `score_cache_repo`

避免：
- `utils`
- `helpers`
- `misc`
- `manager`（除非它真的是编排角色）

---

## 当前阶段的非目标

早期阶段不要过早加入：
- 实盘交易
- broker 接入
- 分钟级复杂逻辑
- 重 GUI
- 多 provider 并行实现
- 复杂优化系统

先把骨架和边界做对。