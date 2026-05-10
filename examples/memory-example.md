# Crystal Memory 配置示例

## 示例 1：WorkBuddy 日志记录

### 用户需求
> "给 WorkBuddy 设计一个记忆系统配置"

### 技能输出

```markdown
# WorkBuddy 记忆系统配置

## 存储路径
```
E:\brain\                      # 共生大脑主目录
├── brain\
│   ├── index.md              # 知识索引
│   ├── PROTOCOL.md           # Agent 协议
│   └── SERVER_DICT.md        # 服务器凭证（重要性 1.0）
├── crystals\                  # 晶体记忆（冷存储）
│   └── YYYY-MM-DD_*.md       # 每日晶体
└── stream\
    └── active.md            # 当前任务

~/.workbuddy/memory/          # WorkBuddy 工作区
├── MEMORY.md                 # 核心记忆（重要性 > 0.7）
├── YYYY-MM-DD.md            # 每日日志
└── archive\                 # 历史归档
```

## 分层策略

| 内容 | 目标位置 | 重要性 | 说明 |
|------|----------|--------|------|
| 用户偏好 | MEMORY.md | 0.8 | 极简、结论先行 |
| 服务器信息 | SERVER_DICT.md | 1.0 | 最高保护 |
| 技术决策 | YYYY-MM-DD.md | 0.7 | 有据可查 |
| 日常工作 | YYYY-MM-DD.md | 0.5 | 自然衰减 |
| 临时查询 | hot_memory | 0.3 | 会话后清除 |

## 记忆类型定义

```json
{
  "fact": "事实性知识，如服务器IP、用户信息",
  "experience": "经验总结，如踩坑记录、解决方案",
  "preference": "用户偏好，如沟通风格、技术选型",
  "skill": "可复用技能，如工作流、命令模板"
}
```

## 检索策略

每次搜索记忆时：
1. 先查 hot_memory（优先）
2. 再查 warm storage（最近7天）
3. 最后查 cold storage（按需）

综合评分 = 相关性×0.4 + 时效性×0.2 + 重要性×0.3 + 频率×0.1
```

---

## 示例 2：与 Mem0 集成

### 用户需求
> "我想用 Mem0 作为向量存储，怎么集成？"

### 技能输出

```python
# mem0_integration.py
from mem0 import Memory

# 初始化 Mem0
config = {
    "vector_store": "qdrant",  # 或 pinecone/chroma
    "llm": "openai",
    "embedding_model": "text-embedding-3-small"
}

memory = Memory.from_config(config)

# 存储记忆
memory.add(
    "用户偏好：极简风格，结论先行",
    user_id="workbuddy",
    importance=0.8,
    tags=["preference", "workbuddy"]
)

# 检索记忆
results = memory.search(
    "用户的沟通风格是什么？",
    user_id="workbuddy",
    limit=5
)

# 与本地三层存储同步
def sync_to_local(memory_id: str):
    """Mem0 的重要记忆同步到本地 MEMORY.md"""
    pass
```

## 环境变量

```bash
# .env
OPENAI_API_KEY=sk-xxx
MEM0_API_KEY=xxx  # Mem0 Cloud
QDRANT_HOST=localhost
QDRANT_PORT=6333
```