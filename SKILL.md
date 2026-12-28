---
name: learning-tool-connections
description: Tool and connector integration: selection, guardrails, evaluation, handover discipline.
---

# 工具连接（WhatsApp 学习知识校准分装）

来源：2026-12-11～12-26 学习链接分类入库（12类索引），2026-12-26 校准修正版。
原则：只保留做法/开发方式/提示词结构/执行边界；作者收入、播放、星数、免费额度、效果宣称一律未核实，不作事实、不作承诺。

## 做法要点
- 连接器选型：官方优先，第三方托管交账号收费不接
- 护栏：权限长在工具代码里，危险指令/密钥读取要拦截
- 评测集先于指标：冻结同题重跑，确定性断言优先
- 交接：已验/推测分栏，Verified带命令与状态，接手重跑
- 记忆架构：分层、写入关卡、权限、遗忘，防投毒越权
- 本地模型选型：指标实测，不信对比宣称，下载先审来源

## 对应已有 skill（索引指向，不复制本体）
- `agent-library-router`
- `muse_agent_operations`
- `agent-memory-architecture`
- `muse-config-governance`
- `local-model-selection`
- `free-oss-stack-router`
- `learning_link_intake`

## 校准与边界
- 抓Cookie转API、多号矩阵、抗检测绕过：只记红线不做
- API key/注册/付费需本人授权，密钥进保险箱
- 免费额度/地区可用性未核实，当日实查
- 许可证未逐个核实的外部工具/仓库：标注未核，装前审计。
- 付费、注册、API key、收款、对外发布：停本人授权门。

联系：leishao251@gmail.com

## 闭环流程（2026-12-26 补足）
- 触发条件：接入或评估AI工具/API/连接器
- 输入：工具名、用途、账号与密钥归属、费用
- 步骤：确认需求与边界 → 按「做法要点」执行 → 本地实测/自检 → 交付并记录结果
- 输出：接入结论+实测记录+分工建议
- 验收：真调用一次成功才称接通；密钥只进保险箱不入文件
- 失败处理：注册/实名/付费停本人授权；工具不可达标降级与替代方案
- 授权：本 skill 专属权归权利方所有，仅授权使用，见 LICENSE-PROPRIETARY.md；二次/三次开发专利权利方享有 10% 份额。
