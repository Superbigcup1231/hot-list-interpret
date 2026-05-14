# API 客户端（Mock 版）

> demo 用 mock 数据。真实接入时替换为 HTTP 调用。

## mock_get_hot_list(page_size=10, filter_type="all", filter_value=None)

**真实 API**：`GET /api/ai/hot/list?page_size={page_size}&filter_type={filter_type}&filter_value={filter_value}`

**参数说明**：
- `page_size`：5 / 10，默认 10
- `filter_type`：
  - `all`（默认，综合大榜）
  - `category` —— 按热榜分类筛，filter_value 为 `宏观` / `行业` / `个股` 之一
  - `sector` —— 按板块/主题筛，filter_value 为板块名列表，如 `["人形机器人","AI算力"]`
  - `watchlist` —— 按关注个股筛，filter_value 为股票代码列表，如 `["sz300750","sh600519"]`

**Mock 行为**：
- `all`：返回下面 10 条池子按 page_size 截取
- `category=宏观`：只返回 intent_type=macro 的条目
- `category=行业`：只返回 intent_type=sector 的条目
- `category=个股`：只返回 intent_type=stock 的条目
- `sector=[人形机器人,AI算力]`：匹配 related_sectors 含任一关键词的条目
- `watchlist=[sz300750]`：匹配 related_stocks.code 含任一代码的条目

> 注意：mock 返回字段中仍保留 `sentiment` —— 这是后端给的原始字段，但 **skill 渲染列表时不展示该字段**（合规要求泛中性化）。

**Mock 返回（综合大榜 · 10 条池子，按 page_size 截取）**：

```json
{
  "updated_at": "2026-05-14T09:00:00+08:00",
  "items": [
    {"rank": 1,  "event_id": "evt_001", "title": "央行宣布下调存款准备金率0.5个百分点，释放流动性约1万亿", "intent_type": "macro",  "sentiment": "bullish",  "key_signal": "降准50bp，流动性宽松", "related_sectors": ["银行","券商","地产"], "related_stocks": [{"name":"招商银行","code":"sh600036"},{"name":"中信证券","code":"sh600030"}], "hot_score": 98.5},
    {"rank": 2,  "event_id": "evt_002", "title": "工信部：加快推进人形机器人产业化落地，2026年实现规模化应用", "intent_type": "sector", "sentiment": "bullish",  "key_signal": "政策催化+产业链规模化", "related_sectors": ["人形机器人","减速器","AI芯片"], "related_stocks": [{"name":"三花智控","code":"sz002050"},{"name":"拓普集团","code":"sh601689"}], "hot_score": 92.1},
    {"rank": 3,  "event_id": "evt_003", "title": "宁德时代发布新一代麒麟5.0电池，能量密度提升20%", "intent_type": "stock",  "sentiment": "bullish",  "key_signal": "技术迭代+估值锚抬升", "related_sectors": ["动力电池","新能源车"], "related_stocks": [{"name":"宁德时代","code":"sz300750"}], "hot_score": 88.7},
    {"rank": 4,  "event_id": "evt_004", "title": "美联储3月会议纪要公布，多数官员支持年内降息两次", "intent_type": "macro",  "sentiment": "bullish",  "key_signal": "海外流动性预期改善", "related_sectors": ["黄金","纳指ETF","港股科技"], "related_stocks": [], "hot_score": 85.3},
    {"rank": 5,  "event_id": "evt_005", "title": "光伏龙头企业Q1业绩预告大幅下修，行业产能过剩担忧加剧", "intent_type": "sector", "sentiment": "bearish",  "key_signal": "产能过剩+业绩压力", "related_sectors": ["光伏设备","硅料"], "related_stocks": [{"name":"隆基绿能","code":"sh601012"},{"name":"通威股份","code":"sh600438"}], "hot_score": 81.2},
    {"rank": 6,  "event_id": "evt_006", "title": "比亚迪发布超级e平台3.0，800V高压快充行业渗透加速", "intent_type": "sector", "sentiment": "bullish",  "key_signal": "技术迭代+渗透加速", "related_sectors": ["新能源车","800V快充","碳化硅"], "related_stocks": [{"name":"比亚迪","code":"sz002594"},{"name":"斯达半导","code":"sh603290"}], "hot_score": 78.9},
    {"rank": 7,  "event_id": "evt_007", "title": "工业富联Q1订单超预期，AI算力需求景气延续", "intent_type": "stock",  "sentiment": "bullish",  "key_signal": "订单超预期+景气延续", "related_sectors": ["AI算力","服务器","CPO"], "related_stocks": [{"name":"工业富联","code":"sh601138"}], "hot_score": 74.1},
    {"rank": 8,  "event_id": "evt_008", "title": "国务院常务会议：研究促进消费、扩内需的若干举措", "intent_type": "macro",  "sentiment": "bullish",  "key_signal": "消费政策预期", "related_sectors": ["白酒","家电","旅游"], "related_stocks": [{"name":"贵州茅台","code":"sh600519"}], "hot_score": 76.4},
    {"rank": 9,  "event_id": "evt_009", "title": "万科A：4月销售额同比下滑18%，地产基本面待观察", "intent_type": "stock",  "sentiment": "bearish",  "key_signal": "销售承压+基本面待观察", "related_sectors": ["地产","建材"], "related_stocks": [{"name":"万科A","code":"sz000002"}], "hot_score": 60.3},
    {"rank": 10, "event_id": "evt_010", "title": "国家医保局公布新一轮谈判结果，多款创新药降价进医保", "intent_type": "sector", "sentiment": "neutral", "key_signal": "以价换量+创新药放量", "related_sectors": ["创新药","CXO"], "related_stocks": [{"name":"恒瑞医药","code":"sh600276"},{"name":"信达生物","code":"hk01801"}], "hot_score": 53.5}
  ]
}
```

字段说明：
- `intent_type`：macro / sector / stock
- `sentiment`：bullish / bearish / neutral
- 渲染时把 intent_type → 中文标签：宏观 / 行业 / 个股
- 渲染时把 sentiment → 中文：利多 / 利空 / 中性

## mock_get_event_detail(event_id)

**真实 API**：`GET /api/ai/hot/detail?event_id={event_id}`

以 `evt_003`（宁德时代麒麟 5.0）为例：

```json
{
  "event_id": "evt_003",
  "title": "宁德时代发布新一代麒麟5.0电池，能量密度提升20%",
  "intent_type": "stock",
  "framework": "个股解读框架",
  "summary": "宁德时代发布麒麟5.0电池，单体能量密度从255Wh/kg提升至306Wh/kg，预计搭载于2026Q4新车型，是公司在动力电池技术路线的又一次代际跃迁。",
  "timeline": [
    {"date": "2026-05-10", "event": "公司预告新一代电池"},
    {"date": "2026-05-13", "event": "麒麟5.0正式发布"},
    {"date": "2026-05-14", "event": "市场反应：开盘涨停"}
  ],
  "impact_analysis": {
    "fundamental": "麒麟5.0预计搭载于2026Q4新车型，预计贡献2026年营收+8%、2027年+15%。",
    "valuation": "技术领先性进一步巩固，估值锚有望从25倍PE抬升至30倍PE区间。",
    "sentiment": "短期情绪极度利多，但需关注后续订单兑现节奏。"
  },
  "related_etfs": [
    {"name": "新能源车ETF", "code": "sz159806"},
    {"name": "动力电池ETF", "code": "sz159755"}
  ],
  "related_stocks": [
    {"name": "宁德时代", "code": "sz300750", "reason": "事件主体"},
    {"name": "亿纬锂能", "code": "sz300014", "reason": "二线电池厂跟随逻辑"}
  ]
}
```

## mock_qa(event_id, question)

**真实 API**：`POST /api/ai/hot/qa` (流式)

demo 阶段返回固定一段，例如：

> 麒麟5.0对比比亚迪刀片电池主要有3点优势：(1) 能量密度领先约15%；(2) 快充能力5C vs 3C；(3) 低温性能更优。但成本较刀片电池高约8%，差异化定位中高端车型。

## mock_create_scheduled_task(cron, action, params, detail_level)

**真实 API**：龙虾广场平台原生定时任务接口

```json
{
  "task_id": "task_xyz123",
  "status": "scheduled",
  "next_run": "2026-05-15T09:00:00+08:00"
}
```

## mock_update_scheduled_task(task_id, ...) / mock_delete_scheduled_task(task_id)

返回 `{ "status": "ok" }`

---

## mock_create_event_track(event_id, keywords)

**真实 API**：`POST /api/ai/hot/track/create`

**参数**：
- `event_id`：从 hot_list / detail 拿到的 event_id
- `keywords`：用于后续匹配进展的关键词列表（如 `["麒麟5.0","宁德时代"]`）

**返回**：
```json
{
  "track_id": "track_abc123",
  "status": "tracking",
  "created_at": "2026-05-14T10:30:00+08:00"
}
```

## mock_list_event_tracks()

**真实 API**：`GET /api/ai/hot/track/list`

**返回**：当前所有 tracks 列表（结构同 memory 中 `event_tracks`）

## mock_check_event_updates(track_id)

**真实 API**：`GET /api/ai/hot/track/updates?track_id={track_id}`

demo 阶段返回固定 mock：

```json
{
  "track_id": "track_abc123",
  "has_update": true,
  "updates": [
    {
      "date": "2026-05-17",
      "summary": "宁德时代公告：麒麟5.0已与某头部车企签订首批 10GWh 供货协议，2026Q4 开始批量交付。",
      "related_stocks": [{"name":"宁德时代","code":"sz300750"}]
    }
  ]
}
```

无进展时：
```json
{
  "track_id": "track_abc123",
  "has_update": false,
  "updates": []
}
```

## mock_delete_event_track(track_id)

**真实 API**：`DELETE /api/ai/hot/track/{track_id}`

返回 `{ "status": "ok" }`

---

## mock_search_events(keyword, date_range=None)

**真实 API**：`GET /api/ai/hot/search?keyword={keyword}&...`

**参数**：
- `keyword`：必需
- `date_range`：可选，默认过去 30 天

**Mock 行为**：在 10 条池子里按 `keyword` 模糊匹配 `title` / `related_sectors` / `related_stocks.name`，返回命中条目（最多 10 条）。

**返回**：
```json
{
  "keyword": "人形机器人",
  "date_range": "2026-04-14~2026-05-14",
  "total": 2,
  "items": [
    {"date": "2026-05-14", "event_id": "evt_002", "title": "...", "intent_type": "sector", "related_sectors": [...], "related_stocks": [...]},
    ...
  ]
}
```

无结果时 `total: 0, items: []`。

---

## 真实接入 Checklist（demo → 生产）

- [ ] 替换 mock 函数为真实 HTTP 调用
- [ ] 接入龙虾广场 Token 透传机制
- [ ] 流式接口（detail / qa）改为 SSE 处理
- [ ] 错误码映射到 friendly 降级文案
- [ ] 调用日志埋点
