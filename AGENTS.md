# MicroDuck 阅读与维护约定

本仓库以中文工程与实验文档为主，阅读格式参考 `ReadbytheBeach/robot-rsi-research`。设计提案、原理导读、操作指南、讨论分析与进展记录必须保留各自的证据层次。

## 按需阅读

1. 先读根目录 `README.md`，按阅读路径和分类选择入口。
2. 读取 `content-index.json`，根据 `question_zh`、`topics_zh` / `topics_en`、`kind` 和 `reading_summary` 筛选少量相关文档。
3. 读选中文档顶部的元数据、带标签摘要与 `scope_zh`，再读所需正文、图和原始证据。关联 ID 只表示材料相关，不表示依赖成立、实验可直接比较或能力已经接通。
4. 操作前核对正文版本、前置条件、命令、参数、停止语义和已知缺口；导航摘要不覆盖正文操作规范，不据此启动机器人、训练或安装。

Use the README and canonical registry to select relevant documents. Read source conditions before relying on summaries. Historical setup and session records do not establish a currently running service or a hardware-ready capability.

## 保留证据层次

- `document_id` 是稳定引用；已有 ID 与路径不因排序或分类变化而重分配。新增文档只追加下一个未使用的 `MD-NNN`。
- `evidence_as_of` 仅使用正文明确的证据截止或实验结束日期；未知保持 JSON `null`。不把提案、修订、存档或讨论日期自行推断为证据截止。`indexed_on` 与 `updated_on` 是格式维护日期，不表示研究已重新核查。
- `[FACT]` 可描述可核查的文档、源码或接口事实，不自动表示本项目运行通过。接口设计文档应说明职责与取舍，不补造实现或部署状态。
- `[AUTHOR_REPORT]` 保留报告方、条件与日期；不改成独立复现。`[AUTHOR_HYPOTHESIS]`、`[DISCUSSION]` 与 `[PROPOSAL]` 不升级为已验证结论。
- `[LOCAL_RESULT]` 保留记录中的实际范围，例如单台机器安装、合成数据、固定种子仿真或单次冒烟。仿真不升级为真机结果，教学示例不升级为完整验证，启动成功不升级为技能成功。
- `[USER_CONTEXT]` 保留用户给定前提，不补造未知硬件规格、定位能力或使用条件。
- 电子皮肤、新皮质和真机未来阶段按提案处理；历史服务与会话记录不表示现在在线。舞蹈失败、技能 pending／unknown、契约限制及跨模型切换缺口要如实保留。
- 正文不同日期的增补可能保留演进痕迹。摘要应限定版本和证据范围；格式维护不负责裁定未重新核查的矛盾，也不得悄悄修改正文结论。
- 摘要与导航不得复述凭据。涉及凭据的操作只保留必要的字段名和占位符，不把真实密钥、会话 token 或私人地址复制进索引。

## 修改文档与注册表

- 导航元数据以 `content-index.json` 为准。README 生成区、各主文档顶部元数据与阅读摘要由 `scripts/build_reading_index.py` 维护，不手动改生成结果。
- 主文档扫描范围为 `docs/**/*.md`、`guides/**/*.md`、`report/**/*.md`、`sessions/**/*.md`。新增主题必须注册；模板、图像、第三方许可证、源码、模型与生成工程产物不注册为主文档。
- 从 `templates/project-note.zh-CN.md` 开始写新文档，正文结构可按内容调整。模板只有占位内容，不添加到 `documents`。
- 每条注册信息提供原 H1 中文标题、功能清楚的英文检索标题、类型、分类、对应的 3–6 个双语主题、一个核心问题、2–3 个带证据标签的短摘要、验证边界和真实关联 ID。
- 若研究有实质更新，先核查来源，再同步摘要、范围与证据日期；单纯调整排版不改变原证据日期。
- 新增或更新主文档时，在同一次提交中更新正文、JSON、README 导航与文档入口块。运行 `python3 scripts/build_reading_index.py`，再运行 `python3 scripts/build_reading_index.py --check`。
- 生成器必须保留原 H1 与完整正文。重建索引不得改变正文中的命令、参数、技能状态、操作规范或研究结论；实质修订需作为明确内容改动审阅。

The registry is canonical for navigation. Generate and check entry blocks and README navigation together, preserving original bodies. A passing format check verifies consistency, not scientific correctness, reproducibility, robot safety, or hardware performance.
