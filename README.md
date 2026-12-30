# simulink建模审美 (`simulink-modeling-aesthetics`)

面向控制系统、动力总成与工科毕业论文的 **Simulink 建模审美与脚本化自动生成规范（Agent Skill）**。

本 Skill 提炼自 MathWorks Powertrain Blockset 官方参考架构、MAB（MathWorks Advisory Board）可读性规范，以及 MATLAB R2023b 工程实战经验，用于指导 AI Agent 或工程师构建、重构、审查高质量的 `.slx` 模型。

## 核心内容

- **顶层 4 列标准流向与低饱和度配色**：`01 工况输入 (Scenario)` → `02 分层控制策略 (Controllers)` → `03 物理对象 (Plant)` → `04 数据记录与示波器 (Visualization)`，底部反馈回路右向左归位，接口统一采用 `Simulink.Bus`。
- **子模型配置与多速率架构思路**：
  - 按物理/功能职责与控制周期拆分子模型（如 20 ms 监督/预测管理、5 ms 执行协调与纯延迟移位队列、1 ms 快速闭环/安全屏障、连续域单职责物理对象）；
  - 明确多速率边界 `ZOH/Rate Transition` 时序一致性（避免在观测器降采样前多加冗余 `Unit Delay`）、`Variant Subsystem` 变体隔离、独立命名空间防回归，以及父先子后脚本构建与外部台架 MAP `.mat` 缓存。
- **图形 + `%#codegen` `MATLAB Function` 混合建模黄金分工**：
  - 物理对象、经典线性闭环与顶层总线坚持纯图形连线；多步滚动预测、候选遍历优化与复杂约束仲裁统一封装为带中文注释的 `%#codegen` `MATLAB Function` 块（外部显式 `Unit Delay / ZOH` 管理跨拍记忆，并显式声明标量输出维度避免反馈推导报错）。
- **分级连线原则（避免“满屏 From/Goto 列表”）**：
  - 宽屏架构层（Controllers / Plant / Visualization）：水平多分区 Area + 主路径直连 + 少量局部 `Goto/From` 汇流；
  - 叶子算法子系统：拓扑左向右顺序直连，状态反馈（`Unit Delay` / `Integrator`）镜像到底部独立回流通道。
- **双语 `中文(英文缩写)` 标注与防截断自适配**：端口与子系统采用紧凑双语标签，内部 Bus 字段与工作区变量保持纯 ASCII，自动计算中英文字宽与微软雅黑字体适配。
- **中文多面板示波器规范**：支持中文图例、物理单位与自动网格，明确 `Mux` 输入线命名而输出线留空的避坑规则（杜绝 `:1 / :2 / :3` 乱码图例）。
- **MATLAB R2023b 兼容性与 5 道验收门禁**：覆盖 R2023b API 避坑（`Variant Subsystem`、`FastRestart`）、静态重叠检测、无代数环编译、`checkcode` 零告警、独立数值求解器交叉核验与 PNG 视觉复检。

## 目录结构

```text
simulink-modeling-aesthetics/
├── README.md
├── SKILL.md
└── references/
    └── r2023b_checklist.md
```

## 安装与使用

### Antigravity / 通用 Agent Skills

将本仓库克隆或下载到全局或项目级 skills 目录即可自动生效：

- **Windows 全局目录**：`%USERPROFILE%\.gemini\config\skills\simulink-modeling-aesthetics\`
- **macOS / Linux 全局目录**：`~/.gemini/config/skills/simulink-modeling-aesthetics/`
- **项目级目录**：`<你的项目>/.agents/skills/simulink-modeling-aesthetics/`
