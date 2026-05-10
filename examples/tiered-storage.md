# 分层存储实现示例

## 完整 Python 实现

```python
import json
import hashlib
from datetime import datetime, timedelta
from uuid import uuid4
from typing import List, Dict, Optional
import os

# ============== 配置 ==============
HOT_MAX = 50           # 热存储最大容量
WARM_DAYS = 30         # 温存储保留天数
BACKUP_DIR = "E:\\brain\\backup\\"
MEMORY_DIR = os.path.expanduser("~/.workbuddy/memory/")
CRYSTALS_DIR = "E:\\brain\\crystals\\"

# ============== 数据结构 ==============
class Memory:
    def __init__(self, content: str, importance: float = 0.5,
                 memory_type: str = "fact", tags: List[str] = None):
        self.id = str(uuid4())
        self.content = content
        self.timestamp = datetime.now().timestamp()
        self.last_accessed = self.timestamp
        self.importance = importance
        self.access_count = 1
        self.type = memory_type
        self.tags = tags or []
    
    def to_dict(self) -> dict:
        return {
            "id": self.id,
            "content": self.content,
            "timestamp": self.timestamp,
            "last_accessed": self.last_accessed,
            "importance": self.importance,
            "access_count": self.access_count,
            "type": self.type,
            "tags": self.tags
        }
    
    @classmethod
    def from_dict(cls, d: dict) -> 'Memory':
        m = cls(d["content"], d["importance"], d["type"], d.get("tags"))
        m.id = d["id"]
        m.timestamp = d["timestamp"]
        m.last_accessed = d.get("last_accessed", d["timestamp"])
        m.access_count = d.get("access_count", 1)
        return m

# ============== 热存储 ==============
hot_memory: List[Memory] = []

def add_hot(memory: Memory):
    """添加到热存储，超容量时淘汰最低分"""
    if len(hot_memory) >= HOT_MAX:
        # 淘汰：重要性 × 访问次数 最低的
        worst = min(hot_memory, 
                   key=lambda m: m.importance * m.access_count)
        hot_memory.remove(worst)
    hot_memory.append(memory)

def evict_hot_memory():
    """热存储满时淘汰"""
    if len(hot_memory) >= HOT_MAX:
        worst = min(hot_memory, 
                   key=lambda m: m.importance * m.access_count)
        hot_memory.remove(worst)

# ============== 温存储 ==============
def write_to_warm(memory: Memory):
    """写入温存储（每日日志）"""
    today = datetime.now().strftime("%Y-%m-%d")
    filepath = os.path.join(MEMORY_DIR, f"{today}.md")
    
    with open(filepath, "a", encoding="utf-8") as f:
        f.write(f"\n## {memory.timestamp}\n")
        json.dump(memory.to_dict(), f, ensure_ascii=False)
        f.write("\n")

def load_warm_memories(days: int = 7) -> List[Memory]:
    """加载最近 N 天的温存储"""
    memories = []
    for i in range(days):
        date = (datetime.now() - timedelta(days=i)).strftime("%Y-%m-%d")
        filepath = os.path.join(MEMORY_DIR, f"{date}.md")
        if os.path.exists(filepath):
            with open(filepath, "r", encoding="utf-8") as f:
                content = f.read()
                # 解析 JSON 条目
                for line in content.split("\n"):
                    if line.startswith("{"):
                        try:
                            d = json.loads(line)
                            memories.append(Memory.from_dict(d))
                        except:
                            pass
    return memories

# ============== 冷存储 ==============
def archive_to_cold(memory: Memory):
    """归档到冷存储（晶体）"""
    today = datetime.now().strftime("%Y-%m-%d")
    filename = f"{today}_{memory.id[:8]}.md"
    filepath = os.path.join(CRYSTALS_DIR, filename)
    
    with open(filepath, "w", encoding="utf-8") as f:
        json.dump(memory.to_dict(), f, ensure_ascii=False, indent=2)

# ============== 核心算法 ==============
def score_memory(memory: Memory, query: str = "") -> float:
    """
    综合评分 = 相关性×0.4 + 时效性×0.2 + 重要性×0.3 + 频率×0.1
    """
    now = datetime.now().timestamp()
    hours_elapsed = (now - memory.last_accessed) / 3600
    
    # 简化：假设 query 与 content 相关性为 0.5（实际用 embedding）
    relevance = 0.5
    
    # 时效性：24小时衰减到 0.5
    recency = 1.0 / (1 + hours_elapsed / 24)
    
    # 重要性：直接使用
    importance = memory.importance
    
    # 频率：访问次数越多分数越高，上限 10 次
    frequency = min(memory.access_count / 10, 1.0)
    
    return (relevance * 0.4 + recency * 0.2 + 
            importance * 0.3 + frequency * 0.1)

def decay_score(memory: Memory) -> float:
    """
    基于艾宾浩斯遗忘曲线的重要性衰减
    """
    hours_elapsed = (datetime.now().timestamp() - memory.timestamp) / 3600
    base_strength = 0.3 * memory.importance
    half_life = 24 * (0.3 + 0.7 * memory.importance)
    
    decay = (1 - base_strength) * (0.5 ** (hours_elapsed / half_life))
    return base_strength + decay

# ============== 存储接口 ==============
def store(content: str, importance: float = 0.5,
          memory_type: str = "fact", tags: List[str] = None):
    """
    主存储函数，根据重要性自动分层
    """
    memory = Memory(content, importance, memory_type, tags)
    
    if importance >= 0.7:
        # 重要记忆写入永久存储
        write_to_permanent(memory)
    elif importance >= 0.4:
        # 一般记忆写入温存储
        write_to_warm(memory)
    else:
        # 琐碎记忆只保留在热存储
        add_hot(memory)

def write_to_permanent(memory: Memory):
    """写入 MEMORY.md"""
    filepath = os.path.join(MEMORY_DIR, "MEMORY.md")
    with open(filepath, "a", encoding="utf-8") as f:
        f.write(f"\n## {memory.id} [{memory.type}]\n")
        f.write(f"- 内容: {memory.content}\n")
        f.write(f"- 重要性: {memory.importance}\n")
        f.write(f"- 标签: {', '.join(memory.tags)}\n")
        f.write(f"- 创建: {datetime.fromtimestamp(memory.timestamp)}\n")

# ============== 检索接口 ==============
def retrieve(query: str, top_k: int = 5) -> List[Memory]:
    """
    混合检索
    """
    results = []
    
    # 1. 热存储搜索
    hot_scores = [(m, score_memory(m, query)) for m in hot_memory]
    hot_scores.sort(key=lambda x: x[1], reverse=True)
    results.extend([m for m, s in hot_scores[:top_k]])
    
    # 2. 温存储搜索
    warm_memories = load_warm_memories(7)
    warm_scores = [(m, score_memory(m, query)) for m in warm_memories]
    warm_scores.sort(key=lambda x: x[1], reverse=True)
    results.extend([m for m, s in warm_scores[:top_k - len(results)]])
    
    return results[:top_k]

# ============== 清理 ==============
def cleanup(threshold: float = 0.1):
    """
    清理低分记忆
    """
    all_memories = load_warm_memories(WARM_DAYS)
    to_archive = []
    to_delete = []
    
    for m in all_memories:
        score = decay_score(m)
        if score < threshold:
            if m.importance < 0.4:
                to_delete.append(m.id)
            else:
                to_archive.append(m)
    
    # 归档重要但低分的记忆到冷存储
    for m in to_archive:
        archive_to_cold(m)
    
    # 删除无价值记忆
    print(f"清理完成: 归档 {len(to_archive)} 条，删除 {len(to_delete)} 条")
```

## 使用示例

```python
# 存储记忆
store(
    "用户偏好：极简风格，结论先行",
    importance=0.8,
    memory_type="preference",
    tags=["用户偏好", "沟通"]
)

store(
    "今天部署了 frpc 到 3060 节点",
    importance=0.5,
    memory_type="experience",
    tags=["部署", "3060"]
)

store(
    "临时查询 Python 语法",
    importance=0.2,
    memory_type="fact"
)

# 检索记忆
results = retrieve("用户的沟通风格")
for m in results:
    print(f"[{m.importance}] {m.content}")

# 清理低分记忆
cleanup()
```

## 定时任务配置

```bash
# 每天凌晨 3 点执行清理
0 3 * * * python cleanup_memories.py
```