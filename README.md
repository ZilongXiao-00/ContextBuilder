# ContextBuilder

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

智能上下文构建框架，为 LLM Agent 提供动态、精准、结构化的上下文管理能力。

## 核心特性

- **多源信息汇集** - 整合记忆系统、RAG 知识库、对话历史等多源信息
- **智能信息选择** - 基于相关性和新近性的加权评分机制，自动筛选最相关信息
- **结构化输出** - 生成标准化的上下文模板，提升 LLM 理解和响应质量
- **兜底压缩** - 智能压缩策略，确保上下文始终在 token 限制内

## 架构概览

```
用户查询 + 对话历史
      │
      ▼
┌─────────────────────────────────────┐
│           1. 多源信息汇集             │
│  ┌──────────┐ ┌──────────┐ ┌───────┐│
│  │ 记忆系统  │ │ RAG知识库 │ │ 对话  ││
│  │ 检索     │ │ 检索     │ │ 历史  ││
│  └────┬─────┘ └────┬─────┘ └───┬───┘│
│       └────────────┼───────────┘     │
│                    ▼                 │
│           ContextPacket 列表          │
└─────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────┐
│           2. 智能信息选择             │
│  ┌──────────────────────────────┐   │
│  │  综合评分 = 相关性 × 权重      │   │
│  │          + 新近性 × 权重       │   │
│  │                              │   │
│  │  • 相关性: Jaccard 相似度      │   │
│  │  • 新近性: 指数衰减模型         │   │
│  └──────────────────────────────┘   │
│                    │                 │
│                    ▼                 │
│         按分数排序，贪心选择           │
└─────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────┐
│           3. 结构化输出               │
│                                     │
│  [Role & Policies]  角色与策略       │
│  [Task]             当前任务         │
│  [Evidence]         证据/知识        │
│  [Context]          上下文信息       │
│  [Output]           输出要求         │
│                                     │
└─────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────┐
│           4. 兜底压缩（如需要）        │
│                                     │
│  分区压缩，保持结构完整性              │
│  优先保留高优先级内容                 │
│                                     │
└─────────────────────────────────────┘
```

## 快速开始

### 安装依赖

```bash
pip install python-dotenv
```

### 基础用法

```python
from datetime import datetime
from ContextPacket import ContextConfig
from GSSC import ContextBuilder

# 1. 配置参数
config = ContextConfig(
    max_tokens=3000,      # 最大 token 数
    reserve_ratio=0.2,    # 为系统指令预留 20%
    min_relevance=0.2,    # 最低相关性阈值
    enable_compression=True,  # 启用压缩
    recency_weight=0.3,   # 新近性权重
    relevance_weight=0.7  # 相关性权重
)

# 2. 创建 ContextBuilder
builder = ContextBuilder(
    memory_tool=your_memory_tool,    # 可选：记忆系统工具
    rag_tool=your_rag_tool,          # 可选：RAG 工具
    config=config
)

# 3. 构建上下文
context = builder.build(
    user_query="用户当前问题",
    conversation_history=message_list,    # 对话历史
    system_instructions="系统指令"        # 系统提示词
)

print(context)
```

## 核心概念

### ContextPacket - 信息原子单元

```python
@dataclass
class ContextPacket:
    content: str          # 信息内容
    timestamp: datetime   # 时间戳
    token_count: int      # Token 数量
    relevance_score: float = 0.5  # 相关性分数 (0.0-1.0)
    metadata: Dict[str, Any]      # 元数据（类型、优先级等）
```

### ContextConfig - 配置参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `max_tokens` | int | 3000 | 最大 token 数量 |
| `reserve_ratio` | float | 0.2 | 为系统指令预留的比例 |
| `min_relevance` | float | 0.1 | 最低相关性阈值 |
| `enable_compression` | bool | True | 是否启用压缩 |
| `recency_weight` | float | 0.3 | 新近性权重 |
| `relevance_weight` | float | 0.7 | 相关性权重 |

### 评分算法

**相关性计算** - 使用 Jaccard 相似度：
```
relevance = |content_words ∩ query_words| / |content_words ∪ query_words|
```

**新近性计算** - 指数衰减模型：
```
recency = exp(-decay_factor × age_hours / 24)
```

**综合评分**：
```
score = relevance_weight × relevance + recency_weight × recency
```

## 输出格式示例

```
[Role & Policies]
你是一位资深的 Python 数据工程顾问...

[Task]
如何优化 Pandas 的内存占用?

[Evidence]
Pandas 的内存优化技巧包括...
---
使用 category 类型可以显著降低内存占用...

[Context]
user: 我正在开发一个数据分析工具
assistant: 很好!数据分析工具通常需要处理大量数据...

[Output]
请基于以上信息,提供准确、有据的回答。
```

## 项目结构

```
ContextBuilder/
├── GSSC.py              # 核心实现 (Gather-Select-Structure-Compress)
├── ContextPacket.py     # 数据结构和配置
├── demo.py              # 使用示例
├── knowledge_base/      # 知识库目录
├── memory_data/         # 记忆数据目录
└── qdrant_data/         # 向量数据库数据
```

## 扩展与集成

ContextBuilder 设计为可插拔架构，支持与以下系统集成：

- **记忆系统** - 长期记忆存储与检索
- **RAG 系统** - 向量数据库知识检索
- **对话历史** - 会话上下文管理

只需实现标准的 `run()` 接口即可集成自定义工具：

```python
class CustomTool:
    def run(self, params: dict) -> dict:
        # 实现检索逻辑
        return {"results": [...]}
```

## 应用场景

- **智能客服** - 动态整合用户历史记录和知识库
- **代码助手** - 结合项目文档和代码上下文
- **研究助手** - 整合多源文献和笔记
- **个人助理** - 管理长期记忆和近期事件

## 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

## 相关项目

- [LangChain](https://github.com/langchain-ai/langchain) - LLM 应用开发框架
- [LlamaIndex](https://github.com/run-llama/llama_index) - 数据增强 LLM 框架
