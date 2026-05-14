# 订阅推送流程

> 「订阅推送」是热榜 skill 的核心差异化卖点。本文档规定完整流程。
>
> 订阅有 5 个可定制维度：**内容范围、时间、详度、风格、Top 数量**。
> 创建订阅时默认沿用全局偏好，用户可在该订阅上单独覆盖。

## 一、入口

### 用户主动触发
关键词：订阅 / 推送 / 定时 / 每天 X 点 / 自动推 / 帮我设...

### Skill 主动引导触发
- 报完 Top N 大榜后（首次强、非首次轻），详见 SKILL.md 分支①的结尾追加文案。

---

## 二、订阅创建流程（用 AskUserQuestion 实现）

### 第 1 步：选预设套餐或自定义

```python
AskUserQuestion(
  questions=[{
    "question": "要订阅热榜推送吗？",
    "header": "订阅推送",
    "multiSelect": false,
    "options": [
      {"label": "每日 09:00 盘前热榜", "description": "赶在开盘前看完今日重点"},
      {"label": "每日 19:00 收盘总结", "description": "收盘后梳理一天行情"},
      {"label": "每周五 19:00 周报复盘", "description": "一周一次的深度梳理"},
      {"label": "自定义", "description": "按你的需求来"},
      {"label": "取消", "description": "不订阅了"}
    ]
  }]
)
```

### 第 2 步：确认/调整时间

**路径 A · 选了预设套餐**：

```python
AskUserQuestion(
  questions=[{
    "question": f"选了「{套餐名}」，默认时间是 {默认时间}，要改吗？",
    "header": "时间确认",
    "multiSelect": false,
    "options": [
      {"label": f"不用，就 {默认时间} OK", "description": "使用默认时间"},
      {"label": "改时间", "description": "我想换个时间"}
    ]
  }]
)
```

如选"改时间" → 纯文本输入："请告诉我你想要的时间，比如：每天 8:30 / 工作日中午 12:00 / 每周一早上 7 点"

**路径 B · 自定义**：

纯文本输入："你想几点收到？可以这样说：每天 9 点 / 每个交易日 8:30 / 工作日中午 12:30 / 每周一早上 7 点"

→ 用自然语言转 cron。解析不出来时友好询问。

### 第 3 步：选内容范围

```python
AskUserQuestion(
  questions=[{
    "question": "这个推送你想看什么内容？",
    "header": "内容范围",
    "multiSelect": false,
    "options": [
      {"label": "沿用我的全局偏好", "description": f"当前：{content_scope_label}（推荐）"},
      {"label": "通用全市场热榜", "description": "覆盖宏观/行业/个股各类大事"},
      {"label": "按分类筛", "description": "只看宏观 / 只看行业 / 只看个股"},
      {"label": "按板块主题筛", "description": "告诉我具体板块"},
      {"label": "按关注个股筛", "description": "告诉我关注股清单"}
    ]
  }]
)
```

如选"按分类筛" / "按板块主题筛" / "按关注个股筛"：再追问具体值（同首次启动协议第 3 步逻辑）。

### 第 4 步：选详度

```python
AskUserQuestion(
  questions=[{
    "question": "要多详细？",
    "header": "详度",
    "multiSelect": false,
    "options": [
      {"label": "标题版", "description": "只看 N 条标题、最快、适合刷一眼"},
      {"label": "简解版", "description": "每条带类别+核心信号+关联标的，3 分钟看完（推荐）"},
      {"label": "全详版", "description": "含 Top 5 深度解读，10 分钟看完，适合慢读"}
    ]
  }]
)
```

### 第 5 步：风格沿用提示（可选）

纯文本输出：
```
（风格沿用你的全局偏好：{style_label}。想单独为这个订阅改风格？说"改风格"）
```

如用户说"改风格" → AskUserQuestion 问 "专业严谨型 / 通俗易懂型？"

### 第 6 步：写入与回执

调 `mock_create_scheduled_task(cron, content_scope, content_detail, detail_level, style, top_n)`

回执文案（**包含所有维度**）：

```
✅ 已设置成功

  📋 名称：{自动生成或用户给名，如"每日盘前-人形机器人专属"}
  ⏰ 时间：每天 09:00（仅工作日）
  📊 内容：板块主题——人形机器人、AI 算力（自定义）
  📝 详度：简解版
  🎨 风格：专业严谨型（沿用你的全局偏好）
  🔢 条数：Top 10

  下次推送：明日 09:00
  送达方式：龙虾广场会定时打开新会话推送给你

如要调整或退订，随时说"管理订阅"。
```

### memory 写入

`subscriptions` 列表每条结构：
```json
{
  "task_id": "task_xyz123",
  "name": "每日盘前-人形机器人专属",
  "cron": "0 9 * * 1-5",
  "content_scope": "sector",
  "content_detail": ["人形机器人", "AI算力"],
  "detail_level": "简解版",
  "style": "专业严谨型",
  "top_n": 10,
  "created_at": "2026-05-14T10:30:00+08:00"
}
```

---

## 三、自然语言时间解析

| 用户表达 | 解析为 cron |
|---|---|
| "每天 9 点" / "每日 09:00" | `0 9 * * *` |
| "每个交易日 8:30" / "工作日早上 8:30" | `30 8 * * 1-5` |
| "工作日中午 12:30" | `30 12 * * 1-5` |
| "每周一早上 7 点" | `0 7 * * 1` |
| "每周五下午 6 点" | `0 18 * * 5` |
| "盘前" | 默认 `0 9 * * 1-5` |
| "收盘后" / "盘后" | 默认 `0 19 * * 1-5` |
| "周报" | 默认 `0 19 * * 5` |

无法解析时友好追问，**禁止瞎猜**。

---

## 四、订阅修改 / 取消（用 AskUserQuestion 实现）

### 列出订阅

触发：用户说 "我的订阅" / "管理订阅" / "看看我设了哪些推送"

**第 1 步：列出所有订阅**

```python
# 从 memory 读 subscriptions 列表，构造 options
options = []
for i, sub in enumerate(subscriptions):
    label = sub["name"]
    description = f"时间：{sub['cron_label']} · 内容：{sub['content_scope_label']} · {sub['detail_level']} · {sub['style']} · Top {sub['top_n']}"
    options.append({"label": label, "description": description})

options.append({"label": "取消所有订阅", "description": "删除所有推送"})
options.append({"label": "返回", "description": "不做修改"})

AskUserQuestion(
  questions=[{
    "question": "你当前的订阅：",
    "header": "订阅管理",
    "multiSelect": false,
    "options": options
  }]
)
```

**第 2 步：用户选中某个订阅后，问操作**

```python
AskUserQuestion(
  questions=[{
    "question": f"对「{订阅名}」要做什么？",
    "header": "操作",
    "multiSelect": false,
    "options": [
      {"label": "取消此订阅", "description": "删除这个推送"},
      {"label": "改时间", "description": "修改推送时间"},
      {"label": "改内容", "description": "修改内容范围"},
      {"label": "改详度", "description": "修改详细程度"},
      {"label": "改风格", "description": "修改表述风格"},
      {"label": "改条数", "description": "修改 Top N"},
      {"label": "返回", "description": "不改了"}
    ]
  }]
)
```

**第 3 步：根据操作执行**

- **取消此订阅**：调 `mock_delete_scheduled_task(task_id)`，从 memory 删除，回执：
  ```
  ✅ 已取消「{订阅名}」推送。其他订阅不受影响。
  ```

- **改时间**：纯文本输入 "请告诉我新时间，比如：每天 8:30"，解析后调 `mock_update_scheduled_task`，更新 memory，回执：
  ```
  ✅ 已更新：{订阅名}，新时间 {新时间}，下次推送：{下次时间}。
  ```

- **改内容**：重走订阅创建第 3 步（AskUserQuestion 问内容范围），更新 memory

- **改详度**：重走订阅创建第 4 步（AskUserQuestion 问详度），更新 memory

- **改风格**：AskUserQuestion 问 "专业严谨型 / 通俗易懂型？"，更新 memory

- **改条数**：AskUserQuestion 问 "5 / 10？"，更新 memory

- **返回**：回到第 1 步列出订阅

### 取消所有订阅

如用户在第 1 步选"取消所有订阅"：

```python
AskUserQuestion(
  questions=[{
    "question": f"确定要取消全部 {len(subscriptions)} 个订阅吗？",
    "header": "确认",
    "multiSelect": false,
    "options": [
      {"label": "确定取消", "description": "删除所有推送"},
      {"label": "算了", "description": "保留订阅"}
    ]
  }]
)
```

如确认 → 批量调 `mock_delete_scheduled_task`，清空 memory `subscriptions`，回执：
```
✅ 已取消全部订阅。
```

---

## 五、订阅引导文案变体

为避免对老用户造成审美疲劳，**根据 memory 的 `already_saw_list_once` 动态切换**：

### 首次（强引导）—— SKILL.md 已写
强调差异化、提到"时间/详度/内容/风格全可定制"、列 3 套餐 + 自定义入口。

### 非首次（轻引导）—— SKILL.md 已写
"💡 想每天自动收到吗？说'订阅'。"

### 已订阅用户（彩蛋）

如 memory 里 subscriptions 已非空、且用户又查询了热榜：
```
💡 你已订阅 [N] 个推送，下次推送时间：[最近一个时间]。
   想看看？说"我的订阅"。
```

---

## 真实接入 Checklist

- [ ] `mock_create_scheduled_task` → 真实平台定时任务 API
- [ ] cron 表达式与平台 cron 格式对齐（注意时区）
- [ ] memory 写入与平台存储同步（避免双写不一致）
- [ ] 推送失败时的重试与告警机制
- [ ] 内容范围筛选条件如何传递给后端（如 watchlist 是传股票代码还是名称）
