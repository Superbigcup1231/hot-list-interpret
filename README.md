# 财跃·热榜解读 Skill

> 财跃星辰旗下的资深财经分析师助手。基于 Claude Code Skill 机制运行，调性走专业顶级路线。

[![version](https://img.shields.io/badge/version-1.0.0-blue.svg)](./CHANGELOG.md)
[![status](https://img.shields.io/badge/status-demo-orange.svg)](#)
[![platform](https://img.shields.io/badge/platform-Claude%20Code-purple.svg)](#)

---

## 这是什么

**财跃·热榜解读** 是一款专注于"财经资讯解读"的 AI 助手 Skill，覆盖从信息获取、深度解读，到主动推送、定向追踪的完整链路。

不同于"把新闻标题堆给你"的普通资讯产品，本 skill 的核心差异化是：

- **多因子热榜排序** —— 不只是热度，结合宏观/行业/个股事件权重
- **专业解读框架** —— 宏观、行业、个股各有一套分析框架，符合机构投研逻辑
- **AskUserQuestion 原生 UI** —— 用 Claude Code 选择题组件代替"猜用户意图"
- **C 端合规中性化措辞** —— 自动规避"利多/利空/目标价/建议买入"等合规雷区
- **跨会话偏好记忆** —— 用户身份、内容偏好、表述风格、订阅与追踪持久化

---

## 六大能力

| # | 能力 | 触发示例 | 价值 |
|---|---|---|---|
| 1 | 🔥 今日热榜 | "今天有什么大事" / "热榜" | Top N 全市场重要事件，附分类、关联标的 |
| 2 | 🔍 事件深度解读 | "讲讲降准" / "麒麟5.0是啥" | 4 段式专业分析，按宏观/行业/个股切换框架 |
| 3 | 🔎 资讯搜索 | "搜索人形机器人" / "搜一下美联储" | 按关键词模糊匹配历史事件 |
| 4 | ⏰ 定时推送订阅 | "每天 9 点给我推" / "订阅盘前" | 按时间周期推全市场热榜，5 维度可定制 |
| 5 | 🎯 事件追踪 | "追踪宁王麒麟5.0" / "我的追踪" | 单点关注某事件，有进展自动推送 |
| 6 | ⚙️ 偏好/订阅管理 | "改偏好" / "管理订阅" | 修改身份、内容范围、风格、Top N、推送、追踪 |

### 定时推送 vs 事件追踪

这是两个不同的功能，不要混淆：

| | 定时推送订阅 | 事件追踪 |
|---|---|---|
| **触发方式** | 按 cron 时间到点 | 后端检测到该事件有新进展 |
| **推送内容** | 全市场 Top N 热榜 | 单一事件的进展摘要 |
| **典型场景** | 每天 09:00 看全市场盘前重点 | 盯住 "宁王麒麟5.0"，有进展再告诉我 |

---

## 典型使用场景

### 场景 1 · 早盘前看重点

> 用户："今天有什么大事"

→ skill 报 Top 10 热榜（按用户偏好的内容范围筛选），末尾轻引导订阅。

### 场景 2 · 看完榜单想深挖某条

> 用户："3" 或 "讲讲麒麟5.0"

→ skill 走 4 段式深度解读：事件概述 → 事件脉络 → 影响分析（按宏观/行业/个股自动选择框架）→ 关联标的。末尾追加追踪引导。

### 场景 3 · 想盯住某件事

> 用户：（看完麒麟5.0解读后说）"追踪"

→ skill 创建事件追踪，后续该事件有进展时自动新会话推送。

### 场景 4 · 设置定时推送

> 用户："每天 9 点给我推"

→ skill 用 AskUserQuestion 选择题引导：套餐 → 时间确认 → 内容范围 → 详度（标题版/简解版/全详版）→ 风格确认 → 回执。

### 场景 5 · 翻历史

> 用户："搜索人形机器人"

→ skill 在历史事件池中模糊匹配 title / 板块 / 关联股，返回命中列表。

### 场景 6 · 改偏好

> 用户："改偏好"

→ skill 列出当前偏好让用户选要改哪一项，逐项重走对应设置流程。

---

## 技术架构

```
hot-list-interpret/
├── SKILL.md                          # 主入口（17KB）
└── references/                        # 按需加载的细节文档
    ├── api_client.md                  # mock API 接口约定 + 数据池
    ├── subscription.md                # 定时订阅流程详细
    ├── event_track.md                 # 事件追踪流程详细
    ├── info_search.md                 # 资讯搜索流程详细
    ├── scheduled_response.md          # 被平台唤起时的响应模板
    ├── frameworks.md                  # 宏观/行业/个股解读框架 + 中性化措辞
    └── compliance.md                  # C 端合规要点
```

### 设计原则

- **SKILL.md 是入口，不堆细节**：详细流程拆到 references，按需加载，避免每次触发都把全部上下文塞进去
- **AskUserQuestion 优先**：在 4 个高频流程（首次启动 / 订阅创建 / 订阅管理 / 改偏好）强制用选择题 UI，避免对话歧义
- **memory 持久化**：身份、内容范围、风格、Top N、订阅清单、追踪清单等跨会话保留，避免反复问
- **Mock 优先**：所有 API 走 mock，方便 demo 独立运行；真实接入只需替换 mock 函数体

### Mock 数据

`references/api_client.md` 提供 10 条覆盖 macro/sector/stock 三类的事件池，包含降准、人形机器人、麒麟5.0、美联储、光伏、800V快充、AI算力、消费政策、地产、创新药等典型场景，覆盖 bullish / bearish / neutral 三种 sentiment（但渲染时不展示 sentiment 标签，合规）。

---

## 安装与使用

### 前置条件

- 已安装 [Claude Code](https://claude.com/claude-code)
- 操作系统：Windows / Mac / Linux

### 安装步骤

1. 把整个 `hot-list-interpret/` 目录放到 Claude Code skill 目录：
   - Windows: `C:\Users\<你的用户名>\.claude\skills\`
   - Mac/Linux: `~/.claude/skills/`

2. 启动 Claude Code，在任意会话里说：
   - "热榜"
   - "今天有什么大事"
   - "财经热点"

skill 会自动触发并走首次启动协议。

### 卸载

删除 `~/.claude/skills/hot-list-interpret/` 目录即可。skill 写入的 memory 在 `~/.claude/projects/<project-id>/memory/` 中，如需彻底清理可手动删除相关 `hot_list_*.md` 文件。

---

## 合规说明

本 skill 严格遵循 C 端财经资讯产品合规要求：

- ✅ 所有列表型输出**不带利多/利空/中性标签**
- ✅ 深度解读语言遵循"中性化措辞清单"（不用"利多/看多/目标价/建议买入"等）
- ✅ 涉及具体机构脱敏为"机构""卖方"
- ✅ 每条深度解读末尾自动追加："以上内容由 AI 生成，仅供参考，不构成投资建议。"

完整合规规则见 `references/compliance.md` 和 `references/frameworks.md` 中性化措辞清单。

---

## 真实接入路线图

当前版本为 **demo 阶段**，所有数据走 mock。生产接入需替换：

- [ ] `mock_get_hot_list` → 真实热榜 API
- [ ] `mock_get_event_detail` → 真实详情 API（流式 SSE）
- [ ] `mock_qa` → 真实追问 API（流式 SSE）
- [ ] `mock_create/update/delete_scheduled_task` → 龙虾广场平台原生定时任务接口
- [ ] `mock_create/list/check/delete_event_track` → 真实事件追踪 API
- [ ] `mock_search_events` → 真实搜索 API
- [ ] 接入龙虾广场 Token 透传机制
- [ ] 错误码映射到 friendly 降级文案
- [ ] 调用日志埋点

详细 checklist 见 `references/api_client.md` 末尾。

---

## 版本与更新

当前版本：**v1.0.0**（初始版本，demo 可用）

完整修改日志见 [CHANGELOG.md](./CHANGELOG.md)。

---

## License

内部使用，未授权请勿外传。
