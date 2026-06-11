# 🐉 LoongClaw — 气象AI科研助手框架

<div align="center">

**面向铁路短临降水智能预测的专属科研助手**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-EE4C2C?style=flat&logo=pytorch)](https://pytorch.org/)
[![License](https://img.shields.io/badge/许可证-MIT-green?style=flat)](LICENSE)
[![Project](https://img.shields.io/badge/项目-大学生创新训练计划-165DFF?style=flat)](https://github.com/NOBEL-Pxx)
[![Period](https://img.shields.io/badge/执行周期-2026.04--2027.04-orange?style=flat)]()

</div>

---

## 📖 项目简介

**LoongClaw（龙爪）** 是服务于「气候暖湿化背景下铁路沿线小流域短临降水智能预测与致灾风险推演」项目的**统一品牌**与核心科研框架。它将 AI 大模型辅助、数据处理、模型训练、风险推演等科研流程整合为统一的命令行 + API 接口。

> 🎯 中国龙，气象魂 — 用 AI 守护铁路大动脉

---

## 🏗️ 三层架构

```
┌─────────────────────────────────────────────────────────────┐
│                    LoongClaw 🐉                             │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐ │
│  │          🧠 科研助手层 (Assistant Layer)               │ │
│  │  Agent · Dialog · Memory · Skills · Workflow          │ │
│  │  任务管理 · 技能调度 · 记忆系统 · 对话交互              │ │
│  └───────────────────────────────────────────────────────┘ │
│                          │                                  │
│  ┌───────────────────────────────────────────────────────┐ │
│  │          📦 代码项目层 (Code Project Layer)            │ │
│  │  LoongClaw-Railway-Forecast                           │ │
│  │  数据处理 · 模型训练 · 风险推演                        │ │
│  └───────────────────────────────────────────────────────┘ │
│                          │                                  │
│  ┌───────────────────────────────────────────────────────┐ │
│  │          🏛️ 模型架构层 (Architecture Layer)           │ │
│  │  LoongClaw 动态路由混合智能框架                        │ │
│  │  AI专家 + 物理专家 + 气象专家 + 铁路专家               │ │
│  └───────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 四大专家协同

| 专家 | 核心模型 | 专长 |
|------|----------|------|
| 🤖 **AI专家** | MambaSwin-UNet-STA | 端到端降水预报、时空特征提取 |
| 🔬 **物理专家** | COTREC + WRF | 数值模式、物理约束推理 |
| 🌤️ **气象专家** | FY-4A + 多普勒雷达 | 多源数据融合、卫星反演 |
| 🚄 **铁路专家** | 致灾知识图谱 | 脆弱性曲线、风险评估 |

---

## 🚀 快速开始

### 安装

```bash
git clone https://github.com/NOBEL-Pxx/loongclaw.git
cd loongclaw
pip install -r requirements.txt
```

### 使用

```python
from loongclaw import Dragon

# 初始化
dragon = Dragon(
    project_path="LoongClaw",
    code_path="LoongClaw-Railway-Forecast"
)

# 查看项目状态
print(dragon.status())

# 查看今日任务
print(dragon.today())

# 对话式交互
dragon.chat("今天该做什么？")
dragon.chat("帮我检查数据质量")

# 执行技能
dragon.run("train-model", epochs=100, batch_size=32)

# 记录科研进展
dragon.remember("完成MambaSwin-UNet-STA架构搭建，TS评分提升至0.82")
dragon.remember("发现了雷达盲区数据的问题，决定用GAN插值", 
                entry_type="lesson", importance=4)

# 检索记忆
results = dragon.recall("雷达数据处理")

# 运行工作流
dragon.run_workflow("training_pipeline")

# 每日总结
print(dragon.daily_summary())
```

### CLI 模式

```bash
# 交互模式
python __init__.py

# 直接执行命令
python __init__.py --cmd "今天该做什么？"
```

---

## 📁 项目结构

```
LoongClaw/
├── __init__.py                    # 主入口（Dragon类 + CLI）
├── requirements.txt               # 依赖清单
│
├── core/                          # 核心引擎
│   ├── agent.py                   # 任务规划引擎（5阶段智能调度）
│   ├── dialog.py                  # 对话管理器
│   ├── memory.py                  # 记忆系统（短期/长期/检索）
│   ├── skills.py                  # 技能管理器
│   └── workflow.py                # 工作流引擎
│
├── configs/
│   └── config.yaml                # 项目配置（数据/模型/训练参数）
│
├── skills/                        # 项目专属技能
│   ├── data/                      # 数据相关（ERA5下载、质量控制等）
│   ├── models/                    # 模型相关（训练、调参、评估）
│   ├── paper/                     # 论文相关（写作、绘图）
│   └── viz/                       # 可视化
│
├── workflows/                     # 预定义工作流
│   ├── daily_research.yaml        # 日常研究工作流
│   ├── data_pipeline.yaml         # 数据处理流水线
│   └── training_pipeline.yaml     # 模型训练流水线
│
├── knowledge/                     # 项目知识库
│   ├── data/data_dict.md          # 数据字典
│   ├── models/architecture.md     # 模型架构文档
│   ├── project/plan.md            # 项目计划书
│   └── project/roadmap.md         # 技术路线图
│
├── memory/                        # 记忆存储目录
├── logs/                          # 日志目录
└── README.md
```

---

## 🗓️ 项目阶段规划

| 阶段 | 时间 | 核心任务 |
|------|------|----------|
| 📊 数据治理 | 2026.04 - 2026.05 | 雨量数据脱敏清洗、缺失值插补、地形特征计算、基线验证 |
| 🧪 模型训练 | 2026.05 - 2026.08 | MambaSwin-UNet-STA搭建、动态路由开发、超参调优、消融实验 |
| 🔗 系统集成 | 2026.08 - 2026.11 | SCS-CN水文模型集成、风险推演插件、端到端流程测试 |
| ✅ 验证评估 | 2026.12 - 2027.01 | 典型暴雨个例验证、铁路局实地调研、可用性评估 |
| 📝 结题验收 | 2027.02 - 2027.04 | 论文撰写、代码开源、答辩准备 |

---

## ⚙️ 配置示例

```yaml
# configs/config.yaml
model:
  name: "MambaSwin-UNet-STA"
  framework: "PyTorch Lightning"
  base_channels: 64
  time_steps: 6

training:
  epochs: 200
  batch_size: 16
  learning_rate: 0.0001
  optimizer: "AdamW"
  scheduler: "CosineAnnealingLR"

data:
  era5:
    variables: ["t2m", "d2m", "u10", "v10", "sp", "tp"]
    resolution: 0.25
  dem:
    source: "SRTM"
    resolution: 30
```

---

## 🔧 核心依赖

| 类别 | 库 | 用途 |
|------|-----|------|
| 深度学习 | PyTorch 2.0+, PyTorch Lightning | 模型训练框架 |
| 数据处理 | NumPy, Pandas, xarray, netCDF4 | 气象数据IO与处理 |
| 气象专业 | MetPy, CDSAPI | 气象计算、ERA5下载 |
| 可视化 | Matplotlib, Cartopy | 气象图表与地图投影 |
| 框架 | PyYAML, python-dateutil | 配置管理、时间处理 |

---

## 👥 团队

| 角色 | 信息 |
|------|------|
| **创建者** | 彭小溪 |
| **所属学校** | 兰州大学 |
| **指导老师** | 胡淑娟 教授 |
| **项目** | 大学生创新训练计划 |
| **执行周期** | 2026年4月 - 2027年4月 |

---

## 📄 许可证

MIT License © 2026 NOBEL-Pxx

---

## 🔗 相关项目

| 项目 | 说明 |
|------|------|
| [railway-ai-warning](https://github.com/NOBEL-Pxx/railway-ai-warning) | 微信小程序展示版 |
| [railway-ai-warning-web](https://github.com/NOBEL-Pxx/railway-ai-warning-web) | Web桌面版可视化平台 |

---

<div align="center">

**🐉 中国龙，气象魂 — AI赋能的铁路防灾科研引擎 🐉**

</div>
