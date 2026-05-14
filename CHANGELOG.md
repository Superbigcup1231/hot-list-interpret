# Changelog

本文件记录「财跃·热榜解读」skill 的所有重要变更。

格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

---

## [1.0.0] - 2026-05-14

**初始版本**——完成 demo 全部六大能力，可独立运行（mock 数据）。

### Added · 新增

#### 核心能力
- **🔥 今日热榜**：调 `mock_get_hot_list`，按 memory 偏好（content_scope / top_n_preference）筛选。支持 `all / category / sector / watchlist` 四种筛选维度
- **🔍 事件深度解读**：4 段式渲染（事件概述 / 事件脉络 / 影响分析 / 关联标的），按 intent_type 自动选用宏观/行业/个股框架
- **🔎 资讯搜索**：调 `mock_search_events`，按关键词模糊匹配事件 title / 板块 / 关联股
- **⏰ 定时推送订阅**：5 个维度可定制（内容范围、时间、详度、风格、Top 数量），cron 自然语言解析
- **🎯 事件追踪**：单点关注事件，调 `mock_create/list/check/delete_event_track`，平台触发 `track_id` 时走推送模板
- **⚙️ 偏好/订阅管理**：列出当前偏好让用户选要改的项，逐项重走对应设置流程

#### 交互模式
- **AskUserQuestion 原生选择题 UI**：在 4 个高频流程强制启用（首次启动协议、订阅创建、订阅管理、改偏好），避免纯文本对话歧义
- **首次启动 5 步协议**：自我介绍 + 4 能力 → 问身份 → 问内容范围 → 问表述风格 → 收口
- **返回欢迎语**：非首次进入展示当前偏好快照和能力示例
- **被平台唤起模式**：识别 `task_id` / `track_id` 跳过启动协议直接推送内容
- **触发词路由消岐表**：明确"订阅 vs 追踪 vs 搜索 vs 切类"边界，模糊情况友好追问

#### 合规
- 列表型输出全面**移除 sentiment / 利多利空标签**
- 深度解读引入"中性化措辞清单"（替换映射表 + 表达原则）
- 每条解读自动追加免责声明
- 涉及机构名脱敏

#### 风格适配
- 专业严谨型 vs 通俗易懂型两套表述
- 通俗易懂型自动给术语加括号简注（如"估值锚（即市场给公司定价的基准）"）

#### Memory 字段
- `user_role`：投资新手 / 有几年经验 / 机构专业人士
- `content_scope` + `content_detail`：通用全市场 / 分类 / 板块 / 关注个股
- `style`：专业严谨型 / 通俗易懂型
- `top_n_preference`：5 / 10
- `already_saw_list_once`：bool，控制订阅引导强度
- `subscriptions`：订阅清单
- `event_tracks`：事件追踪清单

#### Mock 数据
- 10 条事件池子，覆盖 macro / sector / stock 三类，bullish / bearish / neutral 三种 sentiment
- 涵盖典型场景：降准、人形机器人、麒麟5.0、美联储、光伏过剩、800V 快充、AI 算力、消费政策、地产、创新药

### File Structure · 文件结构

```
hot-list-interpret/
├── SKILL.md                    主入口（17KB）
├── README.md                   对外说明
├── CHANGELOG.md                变更日志
└── references/
    ├── api_client.md           mock API 约定 + 数据池
    ├── subscription.md         定时订阅流程详细
    ├── event_track.md          事件追踪流程详细
    ├── info_search.md          资讯搜索流程详细
    ├── scheduled_response.md   被平台唤起时的响应模板
    ├── frameworks.md           解读框架 + 中性化措辞
    └── compliance.md           C 端合规要点
```

---

## 开发演进记录（v1.0.0 内部迭代）

下面记录 v1.0.0 发布前的关键设计演进，便于回溯设计决策。

### 第 1 轮 · 基础搭建
- 建立 6 大能力骨架
- 引入 mock API 客户端，初版 25 条事件池子
- 实现 5 步首次启动协议（纯文本对话版）

### 第 2 轮 · 内容方向修正
- 删除"4 分类 Top 3"结构 → 改为"单一大榜 Top N"（更贴近真实财经热榜形态）
- 默认 Top 10（最初是 Top 15，移动端阅读体验考虑下调）
- 移除"新手补丁""针对专业用户拉满"等内部话术

### 第 3 轮 · 合规整改
- 列表型输出全面移除情绪行（利多/利空/中性）
- 引入中性化措辞清单：替换"利多/看多/目标价/建议买入"等高风险用词
- 涉及具体机构脱敏

### 第 4 轮 · 跨 skill 引导原则
- 默认不主动推荐其他 skill（避免推销感）
- 仅在 fallback 场景（答不上来）下温和提及对口的其他 skill
- 移除"📦 同系列产品 / 矩阵 / 分工" 等推广话术

### 第 5 轮 · UI 升级（重要节点）
- 把首次启动 / 订阅创建 / 订阅管理 / 改偏好 4 个流程**全部改用 AskUserQuestion**
- 选择题 + 文本输入混合：开放值（板块名、自定义时间）走文本输入，限定选项走选择题

### 第 6 轮 · 拓展功能 brainstorm 与取舍
- brainstorm 6 段消费链路缺口（触达/激活/消费/留存/闭环/商业化）
- 初次纳入 4 个候选：A1 持仓自选、A2 双事件对比、B1 事件追踪、A4 历史回顾
- **最终决定**：仅保留 B1 事件追踪 + A4 历史回顾（A1 持仓更适合放到个股异动 skill，A2 双事件对比演示价值低）

### 第 7 轮 · 性能优化
- 主文件 SKILL.md 从 21KB 砍到 17KB
- 事件追踪、资讯搜索的详细流程拆到 references（按需加载）
- mock 池从 25 条精简到 10 条（demo 用 5-10 条足够）
- Top N 选项从 5/10/15/20/25 缩到 5/10（池子只有 10 条）

### 第 8 轮 · 最终精简（v1.0.0 发布版）
- **删除历史回顾功能**：与主业务（热榜资讯解读）相关度低
- **关键词搜索 → 资讯搜索**：命名更准确
- **定时推送和事件追踪分开表述**：避免在功能介绍里被合并为一项造成混淆
- 删除 `mock_get_history_hot_list` 接口和 `references/history_search.md`
- 新建 `references/info_search.md`

---

## [Unreleased] · 待办

待真实接入阶段或 v1.1+ 处理：

- [ ] 把 mock 函数替换为真实 HTTP 调用
- [ ] 接入龙虾广场 Token 透传
- [ ] 流式接口（detail / qa）改为 SSE 处理
- [ ] 错误码映射到 friendly 降级文案
- [ ] 调用日志埋点
- [ ] 推送失败的重试与告警机制
- [ ] cron 表达式与平台 cron 格式对齐（时区注意）
- [ ] memory 与平台存储双向同步（避免不一致）

如有功能拓展需求，可参考 v1.0.0 brainstorm 中未采纳的方向：
- B2 盘中突发实时推送
- B4 沉睡用户唤醒
- C1 解读质量反馈
- C3 用户关注画像
- D2 首次体验试用
- E1 付费分层体验

---

[1.0.0]: https://github.com/Superbigcup1231/hot-list-interpret/releases/tag/v1.0.0
