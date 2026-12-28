# Knowlyr（集识光年）

[Knowlyr（集识光年）](https://knowlyr.com) 预测数据半衰期，将真实企业数据与工作流转化为出处可查的 Rubric、隔离强化学习训练环境与组织上下文系统。[Seven Eighths Lab（八分之七实验室）](https://knowlyrlab.com) 是 Knowlyr 旗下的研究机构，研究如何把企业真实的软件、系统与工作流转化为可复现的评测基准与强化学习环境。

## 公开研究与在线沙箱

- [Half-Life Observatory（半衰期观测台）](https://knowlyr.com/insights/)：追踪前沿评测的饱和半衰期、开源数据集动态与人类判断基础设施研究。
- [Methodology（方法论）](https://knowlyr.com/insights/methodology/)：说明观测台的数据来源和计算方法。
- [Legal Environment（法律环境）](https://knowlyr.com/envs/legal/)：在浏览器中模拟律师的工作电脑，跨消息、邮箱和卷宗查找线索，并对照 AI 的处理过程。
- [Rubric & Verification Engine Sandbox（评分规则与验证引擎沙箱）](https://knowlyr.com/envs/rubric/)：对比不同候选轨迹，查看 Rubric 命中明细、判分器自检结果和强化学习任务包结构。

## 开源工具

完整介绍见 [Knowlyr 开源项目页](https://knowlyr.com/opensource/)。

| 项目 | 官网页 | 用途 |
| --- | --- | --- |
| [knowlyr-gym](https://github.com/knowlyr/knowlyr-gym) | [介绍](https://knowlyr.com/opensource/knowlyr-gym.html) | 面向 LLM 智能体的强化学习框架，提供 MDP 环境、过程奖励及 SFT/DPO/GRPO 训练。 |
| [model-audit](https://github.com/knowlyr/model-audit) | [介绍](https://knowlyr.com/opensource/model-audit.html) | 通过行为探测、文体特征和表征相似度检测模型蒸馏并识别模型指纹。 |
| [ensoul](https://github.com/knowlyr/ensoul) | [介绍](https://knowlyr.com/opensource/ensoul.html) | 为 AI 员工提供身份、记忆和决策推理功能的框架。 |
| [data-synth](https://github.com/knowlyr/data-synth) | [介绍](https://knowlyr.com/opensource/data-synth.html) | 生成 LLM 合成数据，支持模板识别、Schema 校验和质量与多样性优化。 |
| [data-recipe](https://github.com/knowlyr/data-recipe) | [介绍](https://knowlyr.com/opensource/data-recipe.html) | 对数据集进行逆向分析，并辅助估算数据生产的成本。 |
| [data-label](https://github.com/knowlyr/data-label) | [介绍](https://knowlyr.com/opensource/data-label.html) | 数据标注框架，支持 LLM 预标注、标注一致性分析和离线 HTML 标注界面。 |
| [data-check](https://github.com/knowlyr/data-check) | [介绍](https://knowlyr.com/opensource/data-check.html) | 用可组合规则检查 LLM 数据质量，支持异常检测和自动修复。 |
| [knowlyr-theme](https://github.com/knowlyr/knowlyr-theme) | — | VS Code 配色主题，提供浅色和深色两种模式。 |
| [ai-dataset-radar](https://github.com/liuxiaotong/ai-dataset-radar) | [介绍](https://knowlyr.com/opensource/ai-dataset-radar.html) | 从多个来源增量跟踪 AI 训练数据领域的动态，并检测异常变化。 |
