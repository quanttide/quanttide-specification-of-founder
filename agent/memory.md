# 记忆

## 定义

记忆是智能体上下文里可留存、可检索的最小单位。它记一条内容，并标明这条内容在 DIKW 的哪一层、属于哪一类。

## 字段

- `id`：UUID。唯一标识，写入后不变；引用、更新、删除都按 id 定位。
- `content`：String。记忆正文。一条记忆只记一件事，正文是这件事的完整表述。
- `layer`：枚举，取值 `data`、`information`、`knowledge`、`wisdom` 四档，对应 DIKW 四层。
- `category`：String。分类标签，取值由使用方约定，本规格不枚举。

### 分层

- `data`：未经解释的原始事实或观察结果。核心问题：记录到了什么？
- `information`：经过组织、关联或处理，能够回答具体问题的数据。核心问题：发生了什么？具体情况是什么？
- `knowledge`：从信息中归纳出的规律、关系、机制或可复用的方法。核心问题：为什么会这样？有什么规律？
- `wisdom`：结合目标、价值与情境，判断应该采取什么行动，以及为什么这样行动。核心问题：应该怎么做？为什么？

四层是认知加工的递进，不是内容分类：事实不等于信息，信息不等于知识，知识不等于智慧。层按内容的认知性质定，不按长短定；`category` 与 `layer` 是两个独立维度，同一领域可以同时存在四层记忆。

## 示例

```json
[
  {
    "id": "a1b2c3d4-e5f6-4789-8123-456789abcdef",
    "content": "构建 build-2026-001 的自动化测试记录中，测试用例 TC-001、TC-002 通过，TC-003 未通过。",
    "layer": "data",
    "category": "software_testing"
  },
  {
    "id": "b2c3d4e5-f6a7-4890-9234-56789abcdef1",
    "content": "构建 build-2026-001 共执行 12 项自动化测试，其中 9 项通过、3 项未通过，通过率为 75%。",
    "layer": "information",
    "category": "software_testing"
  },
  {
    "id": "c3d4e5f6-a7b8-4901-a345-6789abcdef12",
    "content": "在多个历史版本中，未经回归测试的代码变更更容易引入已有功能缺陷，因此回归测试是控制版本质量的重要手段。",
    "layer": "knowledge",
    "category": "software_testing"
  },
  {
    "id": "d4e5f6a7-b8c9-4012-b456-789abcdef123",
    "content": "当前版本仍有 3 项自动化测试未通过，且计划本次发布不允许存在已知功能缺陷，因此应暂停发布，先修复缺陷并重新执行测试。",
    "layer": "wisdom",
    "category": "release_management"
  }
]
```
