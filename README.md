# my-microduck

Pollen Robotics **MicroDuck**（$399 开源 RL 双足鸭子机器人）的电子皮肤研究、商业分析与视频驱动舞蹈强化学习实验归档。

<!-- BEGIN EVA LAB -->
<!-- eva-run: 007-2026-12-20 -->
## 🦆 Eva 自主进化实验室

每期记录 MicroDuck 在 MuJoCo 仿真中如何挑选训练样例、优化参数，并用独立试验验证结果。

| 最新实验 | 最近更新 | 最新报告 | 历史实验 |
| --- | --- | --- | --- |
| [第 007 期](https://github.com/ReadbytheBeach/my-microduck/tree/eva-archives/eva/007-2026-12-20) | 2026-12-20 | [阅读本期报告](https://github.com/ReadbytheBeach/my-microduck/blob/eva-archives/eva/007-2026-12-20/%E5%AE%9E%E9%AA%8C%E6%A1%A3%E6%A1%88_%E7%AC%AC007%E6%9C%9F_20261220.md) · [今日进化的对谈](https://github.com/ReadbytheBeach/my-microduck/blob/eva-archives/eva/007-2026-12-20/%E4%BB%8A%E6%97%A5%E8%BF%9B%E5%8C%96%E7%9A%84%E5%AF%B9%E8%B0%88_%E7%AC%AC007%E6%9C%9F_20261220.md) | [查看全部实验档案](https://github.com/ReadbytheBeach/my-microduck/tree/eva-archives/eva) |

<!-- END EVA LAB -->

## 从问题进入文档

先按下方阅读路径与分类选择文档，再读文档顶部的核心问题、带证据标签的摘要和验证边界。需要检索或程序处理时，以 [content-index.json](content-index.json) 为权威导航元数据；英文标题和主题用于跨语言检索。

这里同时保存设计提案、历史安装记录、操作指南和仿真进展。设计预算不表示已经部署，单次仿真通过不表示真机可用，历史会话记录也不表示服务现在在线。`evidence_as_of` 只记录原文明确的证据截止；`indexed_on` 与 `updated_on` 仅表示阅读格式的维护日期。未知证据日期保持 `null`，不将存档或讨论日期推断为证据截止。

For model readers: start with the registry's `question_zh`, `topics_zh` / `topics_en`, `kind`, and `scope_zh`. Select a small relevant set of sources, then read their full conditions. Related IDs indicate relevance rather than a verified dependency or a shared evaluation protocol.

<!-- BEGIN GENERATED RESEARCH INDEX -->
## 推荐阅读路径 · Suggested Reading Routes

### 理解运行时与语言控制边界 · Understand runtime and language-control boundaries

1. [MD-001 robotd 设计文档深度解析：API 层（§3 全章）](docs/design/robotq-design.md)
2. [MD-007 语言控制 MicroDuck：原理介绍（M0–M2 + Web v2，M4 真机未来）](guides/%E8%AF%AD%E8%A8%80%E6%8E%A7%E5%88%B6MicroDuck%E5%8E%9F%E7%90%86%E4%BB%8B%E7%BB%8D.md)
3. [MD-005 网关的规则](guides/%E7%BD%91%E5%85%B3%E7%9A%84%E8%A7%84%E5%88%99.md)
4. [MD-009 语言控制 MicroDuck：方案流程图](guides/%E8%AF%AD%E8%A8%80%E6%8E%A7%E5%88%B6MicroDuck%E7%9A%84%E6%96%B9%E6%A1%88%E6%B5%81%E7%A8%8B%E5%9B%BE.md)

### 进入安装、Web 与语音仿真操作 · Explore setup, Web, and voice simulation operations

1. [MD-004 microduck 安装手册（DGX Spark / aarch64 实装记录）](guides/microduck%E5%AE%89%E8%A3%85%E6%89%8B%E5%86%8C.md)
2. [MD-006 MicroDuck 语言控制 Web v2 · 完整操作步骤与解释](guides/%E8%AF%AD%E8%A8%80%E6%8E%A7%E5%88%B6MicroDuckWeb%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97.md)
3. [MD-010 语言控制 MicroDuck：语音输入方案与操作说明（已实施）](guides/%E8%AF%AD%E8%A8%80%E6%8E%A7%E5%88%B6MicroDuck%E8%AF%AD%E9%9F%B3%E8%BE%93%E5%85%A5%E6%96%B9%E6%A1%88%E4%B8%8E%E6%93%8D%E4%BD%9C%E8%AF%B4%E6%98%8E.md)
4. [MD-008 语言控制 MicroDuck 方案操作手册（M1+M2）](guides/%E8%AF%AD%E8%A8%80%E6%8E%A7%E5%88%B6MicroDuck%E6%96%B9%E6%A1%88%E6%93%8D%E4%BD%9C%E6%89%8B%E5%86%8C.md)

### 连接电子皮肤与世界模型提案 · Connect electronic-skin and world-model proposals

1. [MD-012 Session 01 · MicroDuck 电子皮肤部署与商业分析](sessions/01-MicroDuck%E7%94%B5%E5%AD%90%E7%9A%AE%E8%82%A4%E9%83%A8%E7%BD%B2%E4%B8%8E%E5%95%86%E4%B8%9A%E5%88%86%E6%9E%90.md)
2. [MD-011 MicroDuck 电子皮肤部署方案（终版 · 全机 12×12）](report/MicroDuck%E7%94%B5%E5%AD%90%E7%9A%AE%E8%82%A4%E9%83%A8%E7%BD%B2%E6%96%B9%E6%A1%88_%E7%BB%88%E7%89%88_%E5%85%A8%E6%9C%BA12x12.md)
3. [MD-002 皮肤与新皮质对账 · 触觉通路的五次突破定位](docs/design/%E7%9A%AE%E8%82%A4%E4%B8%8E%E6%96%B0%E7%9A%AE%E8%B4%A8%E5%AF%B9%E8%B4%A6.md)
4. [MD-003 鸭子新皮质 · 设计 v1](docs/design/%E9%B8%AD%E5%AD%90%E6%96%B0%E7%9A%AE%E8%B4%A8_%E8%AE%BE%E8%AE%A1v1.md)
5. [MD-014 MicroDuck 夹爪、嘴喙与头部触觉交互后续研究计划](docs/research/%E8%A7%A6%E8%A7%89%E4%BA%A4%E4%BA%92%E5%90%8E%E7%BB%AD%E7%A0%94%E7%A9%B6%E8%AE%A1%E5%88%92.md)

### 核对舞蹈迭代和技能验收 · Inspect dance iterations and skill evaluation

1. [MD-013 Session 02 · MicroDuck 视频驱动舞蹈 V1–V4 两日进展](sessions/02-MicroDuck%E8%A7%86%E9%A2%91%E9%A9%B1%E5%8A%A8%E8%88%9E%E8%B9%88V1-V4%E8%BF%9B%E5%B1%95.md)
2. [MD-008 语言控制 MicroDuck 方案操作手册（M1+M2）](guides/%E8%AF%AD%E8%A8%80%E6%8E%A7%E5%88%B6MicroDuck%E6%96%B9%E6%A1%88%E6%93%8D%E4%BD%9C%E6%89%8B%E5%86%8C.md)
3. [MD-005 网关的规则](guides/%E7%BD%91%E5%85%B3%E7%9A%84%E8%A7%84%E5%88%99.md)

## 内容索引 · Content Index

### 电子皮肤与触觉 · Electronic Skin and Touch

| ID | 中文文档 | English Title | 类型 · Type | 日期与口径 · Dates |
|---|---|---|---|---|
| MD-002 | [皮肤与新皮质对账 · 触觉通路的五次突破定位](docs/design/%E7%9A%AE%E8%82%A4%E4%B8%8E%E6%96%B0%E7%9A%AE%E8%B4%A8%E5%AF%B9%E8%B4%A6.md) | Electronic Skin and the Neocortex Proposal: Organizing Touch Across Intelligence Layers | 设计提案 · Design proposal | 未注明 · Not specified |
| MD-011 | [MicroDuck 电子皮肤部署方案（终版 · 全机 12×12）](report/MicroDuck%E7%94%B5%E5%AD%90%E7%9A%AE%E8%82%A4%E9%83%A8%E7%BD%B2%E6%96%B9%E6%A1%88_%E7%BB%88%E7%89%88_%E5%85%A8%E6%9C%BA12x12.md) | MicroDuck Electronic-Skin Deployment Proposal: Four 12×12 Modules and a Shared Hub | 设计提案 · Design proposal | 2026-09-02 |
| MD-012 | [Session 01 · MicroDuck 电子皮肤部署与商业分析](sessions/01-MicroDuck%E7%94%B5%E5%AD%90%E7%9A%AE%E8%82%A4%E9%83%A8%E7%BD%B2%E4%B8%8E%E5%95%86%E4%B8%9A%E5%88%86%E6%9E%90.md) | MicroDuck Electronic Skin: Feasibility Discussion, Architecture, and Commercial Analysis | 解析与讨论 · Analysis note | 未注明 · Not specified |
| MD-014 | [MicroDuck 夹爪、嘴喙与头部触觉交互后续研究计划](docs/research/%E8%A7%A6%E8%A7%89%E4%BA%A4%E4%BA%92%E5%90%8E%E7%BB%AD%E7%A0%94%E7%A9%B6%E8%AE%A1%E5%88%92.md) | MicroDuck Future Research Topics: Gripper, Mouth and Beak Manipulation, and Head Touch Interaction | 设计提案 · Design proposal | 记录 2026-11-26；证据截止未注明 |

### 语言控制与会话 · Language Control and Sessions

| ID | 中文文档 | English Title | 类型 · Type | 日期与口径 · Dates |
|---|---|---|---|---|
| MD-005 | [网关的规则](guides/%E7%BD%91%E5%85%B3%E7%9A%84%E8%A7%84%E5%88%99.md) | MicroDuck Language-Control Gateway: Registry Sources, Checks, and Evidence Rules | 原理导读 · Technical guide | 2026-11-01 |
| MD-006 | [MicroDuck 语言控制 Web v2 · 完整操作步骤与解释](guides/%E8%AF%AD%E8%A8%80%E6%8E%A7%E5%88%B6MicroDuckWeb%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97.md) | MicroDuck Language-Control Web v2: Text, Voice, Preflight Checks, and Video Operations | 操作指南 · Operation guide | 2026-11-01 |
| MD-007 | [语言控制 MicroDuck：原理介绍（M0–M2 + Web v2，M4 真机未来）](guides/%E8%AF%AD%E8%A8%80%E6%8E%A7%E5%88%B6MicroDuck%E5%8E%9F%E7%90%86%E4%BB%8B%E7%BB%8D.md) | MicroDuck Language Control: Intent Proposals, Gateway Checks, and Simulation Feedback | 原理导读 · Technical guide | 2026-11-01 |
| MD-008 | [语言控制 MicroDuck 方案操作手册（M1+M2）](guides/%E8%AF%AD%E8%A8%80%E6%8E%A7%E5%88%B6MicroDuck%E6%96%B9%E6%A1%88%E6%93%8D%E4%BD%9C%E6%89%8B%E5%86%8C.md) | MicroDuck Language-Control Operations: Persistent Sessions, Skill Evaluation, and Web v2 | 操作指南 · Operation guide | 2026-11-01 |
| MD-009 | [语言控制 MicroDuck：方案流程图](guides/%E8%AF%AD%E8%A8%80%E6%8E%A7%E5%88%B6MicroDuck%E7%9A%84%E6%96%B9%E6%A1%88%E6%B5%81%E7%A8%8B%E5%9B%BE.md) | MicroDuck Language-Control Flowcharts: Input, Validation, Acknowledgments, and Results | 原理导读 · Technical guide | 未注明 · Not specified |
| MD-010 | [语言控制 MicroDuck：语音输入方案与操作说明（已实施）](guides/%E8%AF%AD%E8%A8%80%E6%8E%A7%E5%88%B6MicroDuck%E8%AF%AD%E9%9F%B3%E8%BE%93%E5%85%A5%E6%96%B9%E6%A1%88%E4%B8%8E%E6%93%8D%E4%BD%9C%E8%AF%B4%E6%98%8E.md) | MicroDuck Voice Input: Browser Recording, Local ASR, and Simulation Operations | 操作指南 · Operation guide | 2026-11-01 |

### 运行时与世界模型架构 · Runtime and World-Model Architecture

| ID | 中文文档 | English Title | 类型 · Type | 日期与口径 · Dates |
|---|---|---|---|---|
| MD-001 | [robotd 设计文档深度解析：API 层（§3 全章）](docs/design/robotq-design.md) | A Guide to robotd Design: APIs, Control-Loop Boundaries, and Runtime Responsibilities | 解析与讨论 · Analysis note | 未注明 · Not specified |
| MD-003 | [鸭子新皮质 · 设计 v1](docs/design/%E9%B8%AD%E5%AD%90%E6%96%B0%E7%9A%AE%E8%B4%A8_%E8%AE%BE%E8%AE%A1v1.md) | MicroDuck Neocortex v1: An Edge–Cloud World-Model Architecture Proposal | 设计提案 · Design proposal | 未注明 · Not specified |

### 动作学习与仿真验收 · Motion Learning and Simulation Evaluation

| ID | 中文文档 | English Title | 类型 · Type | 日期与口径 · Dates |
|---|---|---|---|---|
| MD-013 | [Session 02 · MicroDuck 视频驱动舞蹈 V1–V4 两日进展](sessions/02-MicroDuck%E8%A7%86%E9%A2%91%E9%A9%B1%E5%8A%A8%E8%88%9E%E8%B9%88V1-V4%E8%BF%9B%E5%B1%95.md) | MicroDuck Video-Driven Dance V1–V4: Training Progress and Cross-Simulator Evaluation | 进展记录 · Progress record | 2026-10-18 |

### 环境安装与验证 · Environment Setup and Validation

| ID | 中文文档 | English Title | 类型 · Type | 日期与口径 · Dates |
|---|---|---|---|---|
| MD-004 | [microduck 安装手册（DGX Spark / aarch64 实装记录）](guides/microduck%E5%AE%89%E8%A3%85%E6%89%8B%E5%86%8C.md) | MicroDuck Setup on DGX Spark ARM64: An Installation and Smoke-Test Record | 操作指南 · Operation guide | 2026-09-09 |

<!-- END GENERATED RESEARCH INDEX -->

## 方案一句话

以下保留原有电子皮肤设计概述；制造、安装与验收阶段以正文证据为准。

4 块 12×12 压阻电子皮肤（头部左右 + 两足底）→ STM32G030 扫描前端 → STM32G431 `skin_hub` 以 Dynamixel 从机 **ID 201** 挂舵机总线；软件侧新增 `tactiled` 独立守护进程（不碰总线，JSON-RPC 订阅 `robotd`），两阶段落地：先 I2C Stemma 零侵入验证，再并入总线进 50Hz 控制环。

技术插图随正文引用：电子皮肤报告包括总体架构拓扑、电路框图、软件架构与机械安装四类图；语言控制配图入口为 [guides/images/](guides/images/)。

## 新增主题与维护

今后新增 `docs/`、`guides/`、`report/` 或 `sessions/` 下的主文档，必须沿用本阅读格式。以 [templates/project-note.zh-CN.md](templates/project-note.zh-CN.md) 为起点，在同一次提交中同步 `content-index.json`、生成的 README 导航和文档入口摘要；具体约定见 [AGENTS.md](AGENTS.md)。模板本身不注册为主文档。

已有 `MD-NNN` 与路径保持稳定，新文档追加下一个未使用的 ID。证据日期只依据正文明确的证据截止填写；不能把本次格式更新日期当作研究、部署或复核日期。操作指南的命令、参数、状态和注意事项以正文为准，导航摘要不覆盖正文操作规范。

修改注册表后运行：

```bash
python3 scripts/build_reading_index.py
python3 scripts/build_reading_index.py --check
```

脚本只依赖 Python 标准库。格式检查通过仅表示索引与入口块一致，不表示实验重新运行或硬件得到验证。
