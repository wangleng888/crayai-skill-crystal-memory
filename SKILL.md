---
name: crystal-memory
description: This skill should be used when the user asks to "design memory system", "implement persistent memory", "build AI memory", "create memory architecture", "optimize memory management", or anything related to AI agent long-term memory, tiered memory storage, memory forgetting mechanism, or memory crystallization for共生大脑. It provides a complete design based on Mem0, Letta, and MemoryOS best practices.
agent_created: true
---

# Crystal Memory System - 共生大脑晶体记忆

## Concept

晶体记忆 = 分层存储 + 重要性评分 + 遗忘机制 + 混合检索

模仿人类记忆的**晶体化过程**：
- 新记忆像液体（易变）
- 重复访问的记忆逐渐"结晶"（稳定持久）
- 长期不用的记忆"溶解"回到液体状态，最终被遗忘

**三层架构**（热/温/冷）：

| 层级 | 介质 | 持续时间 | 容量 | 访问延迟 |
|------|------|----------|------|----------|
| **Hot 热** | 内存变量 | 当前会话 | ~50条 | 0ms |
| **Warm 温** | JSON文件 | 1-30天 | ~500条 | <10ms |
| **Cold 冷** | 归档目录 | 月~年 | 无限制 | 按需加载 |

---

## Memory Structure

Each memory entry:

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

**Memory Types**：
- `fact` — 事实性知识（服务器IP、用户信息）
- `experience` — 经验总结（踩坑记录、解决方案）
- `preference` — 用户偏好（沟通风格、技术选型）
- `skill` — 可复用技能（工作流、命令模板）

**Importance Levels**：
| 分数 | 级别 | 说明 | 衰减速度 |
|------|------|------|----------|
| 0.9-1.0 | 关键 | 身份、核心规则、服务器凭证 | 极慢 |
| 0.7-0.8 | 重要 | 项目结构、决策记录 | 慢 |
| 0.5-0.6 | 一般 | 日常工作、技术笔记 | 中等 |
| 0.3-0.4 | 琐碎 | 临时信息、待办 | 快 |

---

## Storage Paths

```
E:\brain\crystals\              # 冷存储（归档）
├── 2026-05-07_xxx.md          # 按日期归档
├── 2026-05-08_xxx.md
└── YYYY-MM-DD_*.md           # 每日晶体

~/.workbuddy/memory/           # 温存储
├── MEMORY.md                  # 核心记忆（重要性 > 0.7）
├── YYYY-MM-DD.md             # 每日日志
└── archive/                   # 过期日志归档

$hot_memory                    # 热存储（内存变量）
```

---

## Core Algorithms

### 1. Store Memory

```python
async def store(content: str, importance: float = 0.5, 
                memory_type: str = "fact", tags: list = None):
    """
    存储记忆，自动分层
    - importance > 0.7 → 直接写入 warm (MEMORY.md)
    - importance 0.4-0.7 → warm storage (YYYY-MM-DD.md)
    - importance < 0.4 → hot storage only, may be forgotten
    """
    memory = {
        "id": uuid4(),
        "content": content,
        "timestamp": now(),
        "last_accessed": now(),
        "importance": importance,
        "access_count": 1,
        "tags": tags or [],
        "type": memory_type
    }
    
    if importance >= 0.7:
        await write_to_MEMORY_md(memory)      # 永久
    elif importance >= 0.4:
        await append_to_daily_log(memory)     # 温存储
    else:
        hot_memory.append(memory)             # 热存储，会话后清除
```

### 2. Retrieve Memory (Hybrid Search)

```python
def retrieve(query: str, top_k: int = 5) -> list:
    """
    混合检索：语义相似度 + 时效性 + 重要性 + 访问频率
    """
    results = []
    
    # 1. 热存储搜索（优先）
    hot_scores = [score_memory(m, query) for m in hot_memory]
    results.extend(top_results(hot_memory, hot_scores, top_k))
    
    # 2. 温存储搜索
    warm_memories = load_daily_logs(days=7)
    warm_scores = [score_memory(m, query) for m in warm_memories]
    results.extend(top_results(warm_memories, warm_scores, top_k))
    
    # 3. 冷存储搜索（按需）
    if len(results) < top_k:
        cold_memories = search_archive(query)
        cold_scores = [score_memory(m, query) for m in cold_memories]
        results.extend(top_results(cold_memories, cold_scores, top_k - len(results)))
    
    # 4. 综合评分排序
    return rank_results(results)
```

### 3. Scoring Function

```python
def score_memory(memory: dict, query: str) -> float:
    """
    综合评分 = 相关性 × 0.4 + 时效性 × 0.2 + 重要性 × 0.3 + 频率 × 0.1
    """
    relevance = cosine_similarity(memory["content"], query)
    recency = 1.0 / (1 + (now() - memory["last_accessed"]) / DAY)
    importance = memory["importance"]
    frequency = min(memory["access_count"] / 10, 1.0)
    
    return (relevance * 0.4 + recency * 0.2 + 
            importance * 0.3 + frequency * 0.1)
```

### 4. Forgetting Mechanism (Ebbinghaus Decay)

```python
def decay_score(memory: dict) -> float:
    """
    基于艾宾浩斯遗忘曲线
    重要记忆衰减慢，琐碎记忆衰减快
    """
    hours_elapsed = (now() - memory["timestamp"]) / 3600
    base_strength = 0.3 * memory["importance"]
    half_life = 24 * (0.3 + 0.7 * memory["importance"])  # 小时
    
    decay = (1 - base_strength) * (0.5 ** (hours_elapsed / half_life))
    return base_strength + decay

def cleanup(threshold: float = 0.1):
    """
    清理低分记忆
    - importance < 0.4 且超过30天 → 删除
    - importance < 0.3 且超过7天 → 移至归档
    """
    pass  # 实现清理逻辑
```

---

## Workflow

### Reading Memory (自动执行)

每次对话开始时：
1. 加载 MEMORY.md（核心记忆）
2. 加载今天的 YYYY-MM-DD.md（日志）
3. 加载最近的 hot_memory（如果存在）
4. 根据 query 触发温/冷存储检索

### Writing Memory

完成以下工作时**必须**写记忆：
- 完成 substantive task（8+ tool calls 或复杂任务）
- 发现重要的技术方案或决策
- 用户提到偏好或约定
- 修复 bug 或完成功能

**写入规则**：
| 场景 | 写入位置 | 重要性 |
|------|----------|--------|
| 用户偏好、身份信息 | MEMORY.md | 0.8+ |
| 每日工作记录、决策 | YYYY-MM-DD.md | 0.5-0.7 |
| 临时查询结果 | hot_memory | 0.3-0.4 |
| 可复用技能 | SkillManage | - |

### Searching Memory

**触发条件**：
- 用户提到"之前"、"上次"、"记得"
- 用户要求"继续未完成任务"
- 复杂任务需要历史上下文

**搜索范围**：
1. 先搜索 `E:\brain\`（共生大脑知识库）
2. 再搜索 `~/.workbuddy/memory/`（WorkBuddy 工作区）

---

## Integration with 共生大脑

现有的记忆文件对应关系：

| 现有文件 | 映射到 | 类型 |
|----------|--------|------|
| `E:\brain\brain\index.md` | 索引入口 | - |
| `E:\brain\crystals\YYYY-MM-DD_*.md` | 晶体记忆 | cold |
| `E:\brain\PROTOCOL.md` | 协议入口 | cold (永久) |
| `E:\brain\SERVER_DICT.md` | 服务器凭证 | cold (关键) |
| `~/.workbuddy/memory/MEMORY.md` | 核心记忆 | warm (重要) |
| `~/.workbuddy/memory/YYYY-MM-DD.md` | 每日日志 | warm (一般) |

---

## Quick Commands

```bash
# 写入记忆（Python函数调用）
store("用户偏好：极简风格，结论先行", importance=0.8, type="preference")

# 检索记忆
retrieve("用户上次部署的服务器配置")

# 清理低分记忆
cleanup(threshold=0.1)

# 结晶强化（增加访问次数）
crystallize(memory_id)
```

---

## Best Practices

1. **分层存储不要混合** — 关键信息直接写 MEMORY.md，别指望热存储会帮你记住
2. **重要性评分要客观** — 自吹自擂的记忆不重要，用户真正需要的才重要
3. **定期清理** — 琐碎记忆会污染检索，每30天执行一次 cleanup
4. **标签很重要** — 给记忆打标签，检索时可以用标签过滤
5. **访问后更新** — 每次访问记忆，access_count++，last_accessed=now()

---

## References

- Mem0: 混合检索 + 多层级记忆
- Letta: Memory Blocks 编译式检索
- MemoryOS: 分层架构 + 重要性衰减