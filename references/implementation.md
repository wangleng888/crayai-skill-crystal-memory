# Crystal Memory Implementation Guide

## File Structure

```
E:\brain\                      # 共生大脑主目录
├── brain\
│   ├── index.md              # 知识索引（启动时读取）
│   ├── PROTOCOL.md           # Agent 启动协议
│   └── SERVER_DICT.md        # 服务器字典（密钥）
├── crystals\                  # 晶体记忆归档（冷存储）
│   └── YYYY-MM-DD_*.md       # 每日晶体
└── stream\
    └── active.md            # 当前任务实时踩坑

~/.workbuddy/memory/          # WorkBuddy 工作区记忆
├── MEMORY.md                 # 核心记忆（永久事实）
├── YYYY-MM-DD.md            # 每日日志
└── archive\                 # 历史日志归档
```

## Memory ID Generation

```python
import hashlib
from uuid import uuid4

def generate_memory_id(content: str) -> str:
    """基于内容生成稳定 ID，便于去重"""
    return hashlib.md5(content.encode()).hexdigest()[:12]

def generate_uuid() -> str:
    """生成唯一 ID"""
    return str(uuid4())
```

## Importance Calibration

| 内容类型 | 默认重要性 | 调整规则 |
|----------|-----------|----------|
| 用户身份、核心规则 | 0.9 | 不可更改 |
| 服务器凭证 | 1.0 | 最高保护 |
| 技术方案决策 | 0.7 | 有据可查 |
| 日常任务记录 | 0.5 | 自然衰减 |
| 临时查询结果 | 0.3 | 快速遗忘 |

## Hot Memory Management

```python
# 热存储最大容量
HOT_MAX = 50

# 淘汰策略：FIFO + 重要性加权
def evict_hot_memory():
    if len(hot_memory) >= HOT_MAX:
        # 找出最不重要的记忆
        worst = min(hot_memory, key=lambda m: m["importance"] * m["access_count"])
        hot_memory.remove(worst)

def add_hot(memory: dict):
    evict_hot_memory()
    hot_memory.append(memory)
```

## Warm Memory Archival

```python
# 归档规则
WARM_DAYS = 30  # 温存储保留天数
COLD_THRESHOLD = 0.4  # 低于此重要性的移至归档

def archive_old_warm():
    """将30天前的温记忆归档到 crystals/"""
    pass

def promote_to_permanent(memory_id: str):
    """将重要记忆提升到 MEMORY.md"""
    pass
```

## Query Expansion

```python
def expand_query(query: str) -> list:
    """扩展查询，提升召回率"""
    expansions = [
        query,
        query.replace("我", "用户"),
        query.replace("上次", "最近"),
    ]
    # 可以调用 LLM 生成同义词
    return expansions
```

## Memory Crystallization

```python
def crystallize(memory_id: str):
    """
    晶体化过程：重复访问的记忆变得更稳定
    - access_count++
    - importance 可以微调上升
    - 半衰期延长
    """
    memory = find_memory(memory_id)
    memory["access_count"] += 1
    memory["last_accessed"] = now()
    
    # 重要记忆被频繁访问，轻微提升重要性
    if memory["access_count"] > 10 and memory["importance"] < 0.9:
        memory["importance"] = min(0.9, memory["importance"] + 0.05)
```

## Integration with Skills

```python
# 当 SkillManage 保存技能时，同时记录为记忆
def save_skill_as_memory(skill_name: str, workflow: str):
    store(
        content=f"技能：{skill_name}，工作流：{workflow}",
        importance=0.7,
        type="skill",
        tags=["skill", "workflow"]
    )
```

## Backup Strategy

```python
# 每日备份
BACKUP_DIR = "E:\\brain\\backup\\"

def backup_memory():
    """每日将 MEMORY.md 备份到 backup/"""
    import shutil
    from datetime import datetime
    
    date = datetime.now().strftime("%Y-%m-%d")
    src = "~/.workbuddy/memory/MEMORY.md"
    dst = f"{BACKUP_DIR}MEMORY_{date}.md"
    
    shutil.copy(src, dst)
```

## Visualization

```
┌─────────────────────────────────────────────────────────┐
│                    Memory Pipeline                       │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  User Input ──→ Importance Score ──→ Layer Assignment   │
│       │                                   │              │
│       │                      ┌────────────┼────────────┐ │
│       │                      │            │            │ │
│       ▼                      ▼            ▼            ▼ │
│  ┌─────────┐         ┌──────────┐  ┌─────────┐  ┌─────────┐
│  │   Hot   │         │  Warm    │  │  Cold   │  │Archive  │
│  │ (Memory)│         │ (Daily)  │  │(Crystal)│  │         │
│  │  50条   │         │  500条   │  │  无限制  │  │         │
│  │  0ms    │         │  <10ms   │  │  按需   │  │         │
│  └─────────┘         └──────────┘  └─────────┘  └─────────┘
│                                                          │
│  Retrieval: Hybrid Score = Relevance×0.4 + Recency×0.2  │
│                          + Importance×0.3 + Freq×0.1    │
└─────────────────────────────────────────────────────────┘
```