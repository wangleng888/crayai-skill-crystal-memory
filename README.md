# CrayAI Skill - Crystal Memory

**让 AI 拥有记忆 — 分层持久化 + 智能遗忘**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/Version-1.0.0-blue)]()

> 一个基于 Mem0、Letta、MemoryOS 最佳实践的 AI Agent 记忆系统设计框架。支持热/温/冷三层存储、混合检索、重要性评分和智能遗忘。

## 🌟 Features

- **三层架构** — 热(会话)/温(30天)/冷(永久) 分层管理
- **混合检索** — 语义 + 关键词 + 重要性多信号融合
- **智能遗忘** — 基于 Ebbinghaus 曲线的重要性衰减
- **晶体化机制** — 频繁访问的记忆更稳定
- **商业预留** — 企业品牌定制支持
- **零依赖** — 可独立运行，也可与 Mem0/Letta 集成

## 📦 Installation

### 方式一：复制文件（推荐）

```bash
# 克隆仓库
git clone https://github.com/crayai/crayai-skill-crystal-memory.git

# 复制到 WorkBuddy skills 目录
cp -r crayai-skill-crystal-memory ~/.workbuddy/skills/crystal-memory
```

### 方式二：手动下载

下载本仓库，将 `SKILL.md` 和 `references/` 目录放入 `~/.workbuddy/skills/crystal-memory/`

## 🚀 Quick Start

### 1. 触发技能

在 WorkBuddy 中说：
- "设计记忆系统"
- "实现持久化记忆"
- "优化共生大脑记忆"
- "晶体记忆"
- "记忆结晶"

### 2. 核心概念

技能会介绍三层架构：

| 层级 | 介质 | 容量 | 生命周期 |
|------|------|------|----------|
| **Hot 热** | 内存变量 | ~50条 | 当前会话 |
| **Warm 温** | JSON/每日日志 | ~500条 | 1-30天 |
| **Cold 冷** | crystals/归档 | 无限制 | 月~年 |

### 3. 核心算法

技能会输出关键实现：

```python
# 综合评分公式
score = relevance × 0.4 + recency × 0.2 + importance × 0.3 + frequency × 0.1

# Ebbinghaus 遗忘曲线
decay = base_strength + (1 - base_strength) × 0.5^(hours / half_life)
```

## 📁 Project Structure

```
crayai-skill-crystal-memory/
├── SKILL.md                      # 主技能文件
├── README.md                     # 你在这里
├── LICENSE                      # MIT 协议
├── references/
│   └── implementation.md         # 完整实现指南
└── examples/
    ├── memory-example.md          # 记忆系统配置示例
    └── tiered-storage.md          # 分层存储实现示例
```

## 🔧 核心设计

### Memory Entry 结构

```json
{
  "id": "uuid-v4",
  "content": "记忆内容文本",
  "timestamp": 1715300000,
  "last_accessed": 1715300000,
  "importance": 0.8,
  "access_count": 5,
  "tags": ["服务器", "部署"],
  "type": "fact|experience|preference|skill"
}
```

### 重要性评分

| 分数 | 级别 | 说明 | 衰减速度 |
|------|------|------|----------|
| 0.9-1.0 | 关键 | 身份、核心规则、服务器凭证 | 极慢 |
| 0.7-0.8 | 重要 | 项目结构、决策记录 | 慢 |
| 0.5-0.6 | 一般 | 日常工作、技术笔记 | 中等 |
| 0.3-0.4 | 琐碎 | 临时信息、待办 | 快 |

### 三层存储路径

```
E:\brain\crystals\              # 冷存储（归档）
~/.workbuddy/memory/            # 温存储
$hot_memory                     # 热存储（内存变量）
```

## 📊 Memory Pipeline

```
┌─────────────────────────────────────────────────────────┐
│                    Memory Pipeline                       │
├─────────────────────────────────────────────────────────┤
│  User Input ──→ Importance Score ──→ Layer Assignment   │
│       │                                   │              │
│       │                      ┌────────────┼────────────┐ │
│       │                      │            │            │ │
│       ▼                      ▼            ▼            ▼ │
│  ┌─────────┐         ┌──────────┐  ┌─────────┐  ┌─────────┐
│  │   Hot   │         │  Warm     │  │  Cold   │  │Archive  │
│  │ (Memory)│         │ (Daily)   │  │(Crystal)│  │         │
│  │  50条   │         │  500条    │  │  无限制  │  │         │
│  │  0ms    │         │  <10ms    │  │  按需   │  │         │
│  └─────────┘         └──────────┘  └─────────┘  └─────────┘
│                                                          │
│  Retrieval: Hybrid Score = Relevance×0.4 + Recency×0.2  │
│                          + Importance×0.3 + Freq×0.1    │
└─────────────────────────────────────────────────────────┘
```

## 🏢 企业定制

本技能支持企业品牌定制服务：

| 服务 | 说明 | 联系方式 |
|------|------|----------|
| **企业记忆库** | 私有化部署的记忆系统 | [官网](https://crayai.cn) |
| **行业定制** | 金融/医疗/法律等专业记忆 | [商务合作](mailto:business@crayai.cn) |
| **集成服务** | 与现有系统对接 | [技术支持](mailto:tech@crayai.cn) |

> 🚧 **商业合作**：企业定制服务正在筹备中，详情请联系官方渠道

## 📚 技术参考

- [Mem0 - Long-Term Memory for AI](https://github.com/mem0ai/mem0)
- [Letta - Building agents with memory](https://github.com/letta-ai/letta)
- [MemoryOS Paper - arXiv:2506.06326](https://arxiv.org/abs/2506.06326)

## 🤝 Contributing

欢迎提交 Issue 和 Pull Request！

## 📄 License

MIT License - 详见 [LICENSE](LICENSE) 文件

---

## 🏠 About CrayAI

**CrayAI** — 8服务器集群智能管理系统

- 官网：https://crayai.cn
- GitHub：https://github.com/crayai
- 邮箱：contact@crayai.cn

> 让 AI 拥有记忆，让人回归创造