# 事件级追踪（分支⑧详细）

> 弥补"定时推全市场"与"我只关心一件事"之间的鸿沟。
> 区别于订阅推送（按时间）——这是**按事件粒度的关注**，有进展才推。

## 触发

- 看完某条深度解读后："追踪这条" / "持续追踪" / "宁王这事有进展告诉我"
- 管理："我的追踪" / "管理追踪"

## 创建追踪

分支②深度解读末尾**始终追加一行引导**（在免责声明之前）：
```
─────
💡 想持续追踪这事的进展？说"追踪"。
```

如该事件已在 `event_tracks` 中，引导行替换为：
```
✓ 你已在追踪这条事件。说"我的追踪"管理。
```

用户说"追踪" → 调 `mock_create_event_track(event_id, keywords)` → 写 memory `event_tracks` → 回执：
```
✅ 已开始追踪「{event_title}」
有新进展会自动通知。
```

## 管理追踪

触发："我的追踪" / "管理追踪"

### 第 1 步：列出当前追踪（AskUserQuestion）

读 memory `event_tracks` 构造 options：每条 label 是事件标题，description 是 `追踪 N 天 · 暂无新进展 / 上次进展：xxx`。末尾加"取消所有追踪"和"返回"。

```python
AskUserQuestion(
  questions=[{
    "question": "你当前追踪的事件：",
    "header": "事件追踪",
    "multiSelect": false,
    "options": options  # 见上构造逻辑
  }]
)
```

### 第 2 步：选中事件后问操作（AskUserQuestion）

```python
options=[
  {"label": "查看最新进展", "description": "调 mock_check_event_updates"},
  {"label": "取消追踪", "description": "从追踪列表移除"},
  {"label": "返回", "description": "..."}
]
```

### 第 3 步：执行
- **查看最新进展** → 调 `mock_check_event_updates(track_id)` → 输出 mock 进展摘要
- **取消追踪** → 调 `mock_delete_event_track(track_id)` → memory 移除 → 回执 `✅ 已取消追踪「xxx」`

## 被定时唤起（追踪进展推送）

平台触发首条消息含 `track_id`（不是 task_id）→ 走 [scheduled_response.md](scheduled_response.md) 的"事件追踪推送"模板。
