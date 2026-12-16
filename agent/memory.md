# 记忆

记忆是智能体上下文里可留存、可检索的最小单位。它记一条内容，并标明这条内容在 DIKW 的哪一层、属于哪一类。

## 字段

- `id`：UUID。唯一标识，写入后不变；引用、更新、删除都按 id 定位。
- `content`：String。记忆正文。一条记忆只记一件事，正文是这件事的完整表述。
- `layer`：枚举，取值 `data`、`information`、`knowledge`、`wisdom` 四档，对应 DIKW 四层。
- `category`：String。分类标签，取值为 `data/context/` 下的领域文件夹名（如 `agent`、`infra`、`execute` 等）。

## DIKW 四层

- `data`：原始记录，未加工的符号与事实。
- `information`：有语境的数据，回答「谁、什么、何时、何地」。
- `knowledge`：经过组织的认识，回答「怎么」。
- `wisdom`：判断与取舍，回答「为什么」与「该不该」。

## 示例

```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440001",
    "content": "2026-12-15，用户要求 AI 未经许可不得修改 quanttide 领域仓库。",
    "layer": "data",
    "category": "agent"
  },
  {
    "id": "550e8400-e29b-41d4-a716-446655440002",
    "content": "quanttide-founder-private 是允许 AI 自由编辑的私有仓库。",
    "layer": "information",
    "category": "infra"
  },
  {
    "id": "550e8400-e29b-41d4-a716-446655440003",
    "content": "修改领域仓库前，必须先向用户提交修改方案并获得明确许可。",
    "layer": "knowledge",
    "category": "execute"
  },
  {
    "id": "550e8400-e29b-41d4-a716-446655440004",
    "content": "AI 可以承担专业判断和执行责任，但不得替用户取得决策权。",
    "layer": "wisdom",
    "category": "agent"
  }
]
```

## 边界

记忆模型只管单条记忆的形状，不管存储、检索与遗忘策略。层与分类的取值是否恰当由使用方判断，本规格只约束形状。
