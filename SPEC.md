# 明星地球追踪器实施 SPEC

版本 1.0 · 2026-12-06 · 供开发 Agent 和抓取 Agent 交接

> 原始需求「正式版就用高德图加mapbox标注图加Esri，默认界面是mapbox」「每个艺人、团体或作品有一个固定 ID、一个正式显示名，以及一组已核实的别名」「以后给作品补一个简称，已有活动也能被搜到」「后期做成向量数据库」。

## 1. 范围与完成条件

| 编号 | 本期要求 |
|---|---|
| REQ-01 | 默认打开 Mapbox 3D 全球活动地图，可旋转、缩放、回到全球。右上角按名字搜索艺人、团体或作品。 |
| REQ-02 | 正式版提供 Mapbox 标注地图、高德标准图＋楼块、Esri 卫星影像三种模式。全球活动数据共用。 |
| REQ-03 | 每座有匹配活动的城市只显示一个脉冲点，点旁无重复城市名。鼠标悬停显示活动大图和短介绍，点击显示完整城市轮廓，轮廓卡再进入按场馆分组的活动详情。触屏轻点与键盘激活进入同一轮廓流程。 |
| REQ-04 | 只发布可核实的公开活动及其相关动态，前台标明实际来源名称和原文链接。 |
| REQ-05 | 正式名与已核实别名都能搜到同一个稳定 ID。选择结果后，按 ID 查询活动并更新地图及活动列表。 |
| REQ-06 | Supabase 托管 PostgreSQL 保存清洗后的事实、关联和历史，导入可重跑、可追溯。 |
| REQ-07 | 后续在同一数据库引入 pgvector，提供按描述找活动的语义搜索。此项进入后续阶段，首版交付不依赖向量生成。 |

以当前目录的 `明星地球追踪器 演示.html`、`mapbox-preview.js`、`city-selection.js`、`city-outlines.js`、`天地图底图测试.html`、`高德楼块对照.html` 和 `amap-preview.js` 为交互参考。已有演示活动为虚构数据。首版默认游客可浏览，无登录、关注提醒或前台管理台要求。真实数据来源名单、生产域名、凭据、容量与刷新配额待确认。

## 2. 地图与交互

“三图”按可切换的地图模式实现。这里把“Mapbox 标注图”落实为 **Mapbox Standard 地球＋官方道路和地名标注＋站内城市脉冲**。三家各自渲染，切换共享业务状态，使用各自的标注和署名。

| 模式 | 底图、覆盖和交互 |
|---|---|
| Mapbox（默认） | GL JS Globe + Standard 矢量底图。保留底图原生地名，中英切换，中文优先、缺译名时按服务回退。全球浏览、城市轮廓和街区视角都可用。 |
| 高德 | 官方 Web JS API 2.0 标准图＋可开关楼块图层，国内场馆近景使用，17–20 级对比楼块。支持拖放浏览其他街区。无国内对照位置时提供国内城市入口。 |
| Esri | ArcGIS 全球 SceneView + World Imagery，使用独立的官方中文／英文参考标注图层，可关闭地名。影像作为查看区域地貌及场馆周边的另一路径，清晰度按实际地点验收。 |

- Mapbox Standard Satellite 保留在既有对比原型中。正式版三图选择器使用上表三项。
- 共享状态包括所选主体 ID、时间窗口、状态筛选、选中城市和最近中心点。切图时尽量保留中心和地面比例，倾角、旋转及缩放按各 SDK 能力约束。Mapbox、Esri 和数据库业务坐标统一 WGS84，GeoJSON 为 `[经度, 纬度]`。高德端只在渲染边界做适用的 WGS84 → GCJ-02 转换，点和轮廓都按同一规则转换，避免重复转换，切回时由高德坐标与业务坐标之间的明确适配恢复定位。
- 先按已发布、主体、活动日期和状态筛选，再按城市聚合。每条点位为 GeoJSON Point，ID 为城市 ID，返回 `city_id`、`event_count`、`preview_event_id`。预览优先最近一场可参加的活动，随后取最近已结束的活动。按活动 ID 缓存预览。快速切换筛选或搜索时，丢弃已过期响应。
- 点击城市脉冲读取该城市 Polygon 或 MultiPolygon、拟合完整范围、高亮边界，显示「查看活动」。浏览器缩放、移动端遮挡和地图换样式后都要验证。范围必须有来源和说明，例如大伦敦、纽约五区、东京 23 区。边界缺失或加载失败时定位城市点，提示暂缺轮廓，提供详情入口。
- 城市详情可通过稳定 URL 进入，按场馆 ID 分组，未知场馆放「场馆待公布」。展示标题、类别、当地日期时间、状态、简介、参与主体、来源和可用图片。回地图恢复筛选与视角。用可信授权图，否则使用占位图。
- SDK、鉴权、影像、边界加载失败须有各自提示及可用的地图切换入口。地图加载失败时，活动可从列表打开。保留供应商要求的署名。具体场馆是否有楼块或清晰影像以实测为准。

[Mapbox Standard](https://docs.mapbox.com/map-styles/reference/standard/) · [Mapbox 语言切换](https://docs.mapbox.com/mapbox-gl-js/example/language-switch/) · [高德官方楼块](https://lbs.amap.com/api/javascript-api-v2/guide/layers/official-layers) · [Esri World Imagery](https://www.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9)

## 3. 抓取 Agent 的交付契约

每批交一个填好的 UTF-8 JSON，文件结构见 `抓取数据空白模板.json`。模板中的 null 和空数组用于占位。旧版仅有 `records` 的交付可作为原始证据导入暂存。新版由抓取 Agent 保留原文并提交已核实的字典和活动候选，导入端仍需复验才能发布。批次为增量，允许引用已登记的 ID。首次导入时，所有引用必须能在该批找到。新增主体或别名可以独立交付，其他数组可为空。

| 路径 | 必填及格式 |
|---|---|
| `schema_version / batch_id / generated_at` | 版本为 2。批次 ID 稳定，同一提交重试沿用。生成时间用 ISO 8601 带时区。 |
| `records[]` | 原始证据。必填 `id, source_name, source_url`，`title` 与 `body_or_excerpt` 至少有一项有效内容。可填原平台内容 ID、带偏移的发帖时间、抓取时间和图片候选。 |
| `subjects[]` | 必填稳定 `id`、`type`（`person/group/work`）、正式 `name`、`source_record_ids`。可填 `disambiguation` 区分同名主体。别名可为空，每项含 `name`、`source_record_ids`，可填类型 `stage_name/translation/original_name/abbreviation/romanization/other`。未核实名称放待核实证据，禁止进入公开搜索。 |
| `cities[]` | 必填 `id, name, country_code, time_zone, coordinates`。国家码 ISO 3166-1 alpha-2，时区 IANA，坐标 WGS84。区域名可空。选填官方或可授权的 GeoJSON 边界，提供范围说明及来源。单独管理大体积边界数据，可在规范化入库时按城市 ID 补齐。 |
| `venues[]` | 已核实场馆填稳定 `id, city_id, name, source_record_ids`，地址、WGS84 坐标可空。场馆未知时活动的 `venue_id` 为空。 |
| `events[]` | 必填 `id, title, type, city_id, schedule, status, subject_ids, summary, source_record_ids`。类型 `concert/premiere/screening/meetup/appearance/other_public`。一个活动可关联多位艺人、团体和作品。个人参与必须有证据，作品演职员名单不足以证明出席。 |
| `schedule` | `local_date` 为当地日期，`local_time` 为 HH:mm 或 null。可填 `utc_offset` 和带偏移的 `end_at`。城市提供默认时区。发帖时间独立保存。夏令时歧义未解时保留当地时刻及证据，仅在可唯一确定时写 UTC。取消、延期未定可用 null 排期，旧排期存历史。 |
| `events[].status` | `scheduled/completed/rescheduled/postponed/cancelled`。改期沿用事件 ID，保存新排期、旧排期、变更说明和证据。已取消、延期未定在原城市详情里提供有历史意义的状态，不做即将发生的活动脉冲。 |
| `events[].image` | `url, kind, rights, source_record_id`。图片无可验证使用权时整项填 null。原始候选链接可保留在内部。 |
| `quarantine[]` | 未确认身份、冲突事实、来源不准入或缺乏地点/活动日期的候选。保留原始证据 ID、候选表示和原因，独立核查。 |

可选对象默认用 null。填写 `boundary` 时使用 `{geometry, scope, source_name, source_url}`，其中 `geometry` 为 WGS84 GeoJSON Polygon 或 MultiPolygon，环闭合。填写 `image` 时，`kind` 为 `event` 或 `promo`，`rights` 记录使用授权依据。填写 `previous_schedule` 时用相同的排期字段。三个对象的字段名也列在模板中，交付时可以把整项换成 null。证据引用数组中的每个元素都是 `records[].id`。只允许 http/https 原文或素材链接。

源记录可支持多个活动。导入端优先根据主办方或票务场次 ID 判断是否同一场，缺失时核对主体、场馆、活动名和场次时间。同名活动跨城或同城多场不能仅凭标题合并。一个事件有城市和日期但没有时刻仍可发布；正文缺少日期时不得用发帖日期代替。活动可进入地图的前提是面向公众或由可信来源公开确认的活动。排除私人行程、非公开场所、即时个人位置及推测行踪。

**ID 规则。** 抓取 Agent 应先查询已共享的 ID 登记表，再提交可识别的外部权威 ID 或新内部 ID。建议 `sub_<uuid>`、`evt_<uuid>` 等不含语义的字符串。使用已登记的 ID；改显示名、增别名、网址变更或活动改期不重新发号。禁止按名称、单个来源 URL 或活动日期生成主体/活动主键。不同作品、同名艺人可拥有相同别名，不能据此自动合并。发现两条主体记录可能是同一对象时先人工确认，合并应迁移活动关联并保留旧 ID 重定向或映射。

**搜索规则。** 对输入、正式名和别名使用同一规范化流程（Unicode NFKC、大小写归一、首尾空白去除及连续空白归一）。正式名和已核实名的精确匹配先返回，再返回前缀匹配。结果按主体 ID 去重，显示正式名与类型，必要时显示身份区分信息。两位主体同名时让用户选择。选中后请求以 `subject_id` 为条件，关联表查所有活动。例如为已入库作品补「海岸」这个经核实的简称，只写入一条别名，原有活动关系和旧数据无需补写。

## 4. Supabase PostgreSQL 与读写契约

| 表 | 主键、关联与职责 |
|---|---|
| `subjects` 和 `subject_aliases` | 主体 ID 为 PK。别名引用主体，按 `(subject_id, normalized_name)` 去重，同一规范化名字可属于多个主体。正式名与别名的规范化列建搜索索引。别名证据关联原始记录。 |
| `cities` 和 `venues` | ID 为 PK，场馆引用城市。坐标范围检查。边界可用 JSONB 存精简 GeoJSON，包含来源、范围和版本。校验场馆与活动属于同城。 |
| `events` 和 `event_subjects` | 事件 ID 为 PK，使用城市和可空场馆外键。记录本地日期、时刻、时区、可确定的 `start_at/end_at`（timestamptz）、状态及发布状态。连接表 `(event_id, subject_id)` 为复合主键，另建以主体开头的索引。按发布状态、日期和城市的查询建立索引，实测后调整。 |
| `sources / source_records / event_sources` | 可信来源登记、原始抓取证据与活动证据关联。原始记录按平台内容 ID 或规范化原文 URL 去重。公开接口只投影来源名、链接与可公开时间。 |
| `ingest_batches / event_revisions / quarantine` | 批次 ID、内容摘要、导入统计与状态。追加旧排期、状态、修改来源及时间。保留待核实材料与原因，不出现在公开接口。 |

建议应用后端提供以下接口，具体框架由执行 Agent 结合仓库选定。客户端只读取业务 API。没有既有后端时，优先用单一 Web 应用同时承载前端和这组接口，不需要为各地图单建服务。

| 接口 | 约定 |
|---|---|
| `GET /api/subjects/search?q=...` | 返回有界数量的 `id/type/name/disambiguation`。空查询返回空数组，注入防御使用参数化 SQL。 |
| `GET /api/map/cities?subject_id=...&window=...&status=...` | GeoJSON，参数可选，默认过去 7 天／未来 30 天，按活动举办地当地日历包含边界日期。无匹配返回空集合。 |
| `GET /api/cities/{id}/boundary` | 完整边界与来源、范围说明。无边界返回明确的缺失状态，界面可降级到城市点。 |
| `GET /api/cities/{id}/events` | 接受同一过滤参数，返回场馆分组及分页活动。城市、筛选与地图的时间逻辑共用。 |
| `GET /api/events/{id}` | 活动预览和详情所需字段、来源和可显示图。未发布或不存在时返回 404。 |

发布过滤补充规则。仅有日期的活动按举办地日期比较，当天显示「时间待公布」；结束时间未知时，以可信结束状态或已过举办地日期判定，可保留「当天」提示。取消与延期未定可在原城市详情的变更记录查看。保留旧状态的原始证据。API 返回明确的参数校验错误，时间窗口与分页设上限。

**导入流程。** 文件 → 结构与引用校验 → 写入批次和暂存证据 → 信源、名称、地名、日期复核 → 合并和发布 → 地图查询生效。事务内写入主记录、关联、变更记录。非法结构或冲突批次应失败且不半写；结构合法但事实不足的单条记录可隔离，同批合格项可发布。相同批次和摘要重跑无重复；同批次不同内容显式拒绝，改用新批次。旧抓取和缺字段不能覆盖更可靠的事实或手动更正。缺席某一批不等于取消。6 小时刷新作为目标，待抓取源及配额验证，可先从手工导入开始。导入输出新增、更新、无变化、隔离和失败计数及批次 ID。

**权限与配置。** 数据迁移及种子样本随代码交付，先在隔离的开发库验证。导入与公开读使用不同角色或明确的权限边界。原文与暂存、审阅、导入表放在不暴露的 schema；后端读角色只获得已发布字段和行的访问权。使用 Data API 时按需要显式授予权限并启用 RLS，验证匿名写入、读取未发布活动或内部证据均被拒绝。数据库连接串、Supabase secret/service_role、高德安全密钥只在服务端。Mapbox 使用可公开、按站点配置的令牌。高德生产使用官方推荐的服务端安全代理，部署后在正式域名验证鉴权；本机 Edge 通过仅作为开发验收。记录三家加载错误和导入结果，日志省略密钥。

[Supabase Data API 权限](https://supabase.com/docs/guides/api/securing-your-api) · [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security) · [高德安全密钥](https://lbs.amap.com/api/javascript-api-v2/guide/abc/jscode)

## 5. 后续向量检索

在同一个 Supabase PostgreSQL 启用 pgvector，为已发布活动的正式名、标题、简介、活动类别及可公开内容生成 embedding。建议独立 `event_embeddings` 表，关联 `event_id`，记录模型、维度、内容摘要、生成时间和向量。由后台任务异步补算，文本变化、活动下架、模型升级均应有重建或移除策略。查询先保证发布权限，再结合城市、时间及状态过滤和向量排序。明确测试中文和英文召回后再选模型、维度、相似度与索引。精确名字及别名查找继续由关系表完成，向量结果只为按描述找活动服务。

[Supabase pgvector 向量列](https://supabase.com/docs/guides/ai/vector-columns)

## 6. 执行顺序与验收

1. 用本模板准备一批标为虚构的测试数据及真实样本（收到后），完成迁移、暂存、验证与导入。验证重复批次、同名不同 ID、无场馆、仅发帖时间、同城多场、同一活动多来源及改期／取消。
2. 落地 API 和搜索。对已存在活动的作品新增简称，搜简称返回正式名，选中后仍返回原活动。不同同名主体仅返回各自的活动。检查取消的活动不增加脉冲数。
3. 迁移演示交互并接入三图。空状态、加载失败、地图切换、同城一个脉冲、桌面悬停、手机点击、城市完整轮廓和按场馆查看均需实际验证。对同一个真实国内场馆实测高德楼块、Mapbox 标注及 Esri 影像，记录覆盖差异。
4. 在本地与获准的部署环境验证地图鉴权、坐标偏移、移动端和后端权限。交付代码、迁移、导入命令、环境变量示例、无敏感值的测试数据、启动说明和实际测试结果。没有正式凭据、域名或真实数据时，把对应项标为待验证。
