# TokenBuddy Data

TokenBuddy 公开数据——AI 模型 API 定价与套餐整理的公开快照（数据截至 **2026-12-30**）。

- 网站：https://jdnozpr0zs2k.app.qmuse.pub
- 数据版本：`6985a90fd7b33e62` · 更新时间：`2026-12-30T12:11:49+08:00`
- 更新频率：跟随站点数据更新（通常每日），每次同步打一个 tag。
- 在线静态接口（QMuse 静态域，开放 CORS）：`https://jdnozpr0zs2k.app.qmuse.pub/data/open/<表名>.json`、`https://jdnozpr0zs2k.app.qmuse.pub/data/open/meta.json`

## 数据文件

| 表 | 行数 | JSON | CSV |
|---|---:|---|---|
| 定价行情 | 1823 | [`data/定价行情.json`](data/定价行情.json) | [`data/定价行情.csv`](data/定价行情.csv) |
| 模型信息 | 220 | [`data/模型信息.json`](data/模型信息.json) | [`data/模型信息.csv`](data/模型信息.csv) |
| 多模态模型 | 11 | [`data/多模态模型.json`](data/多模态模型.json) | [`data/多模态模型.csv`](data/多模态模型.csv) |
| 多模态行情 | 210 | [`data/多模态行情.json`](data/多模态行情.json) | [`data/多模态行情.csv`](data/多模态行情.csv) |
| 口径 | 5 | [`data/口径.json`](data/口径.json) | [`data/口径.csv`](data/口径.csv) |
| 活动 | 28 | [`data/活动.json`](data/活动.json) | [`data/活动.csv`](data/活动.csv) |

字段清单与类型见 [`meta.json`](meta.json)。表 JSON 结构为 `{dataUpdated, releaseId, table, count, rows}`，`rows` 为对象数组（键即列名）；CSV 为 UTF-8 带 BOM，可直接用 Excel 打开。

## 口径与派生字段

全表统一口径：人民币 / 每百万 token 实付价；订阅制实付 = 月费 × 消耗率，按量付费实付 = 单价本身。

站点的「综合单价 / 倍率 / 每月实付 / 性价比 / 排名」等派生列按默认口径参数（缓存命中率 93%、输入占比 99.3%、汇率 6.71、基准编号等，见 `data/口径.json`）计算后导出；在站点上改参数会实时重算，本数据仓只保存默认口径下的值。

## 使用方式

```bash
# QMuse 站点静态数据接口（开放 CORS，任何网页/脚本可直接 fetch）
curl -s https://jdnozpr0zs2k.app.qmuse.pub/data/open/口径.json
curl -s https://jdnozpr0zs2k.app.qmuse.pub/data/open/定价行情.json
# GitHub 数据仓（固定版本用 tag，见 Releases）
curl -s https://raw.githubusercontent.com/agarena/tokenbuddy-data/main/data/定价行情.json
```

也可以直接拉取固定版本（tag 见 Tags/Releases）：
`https://raw.githubusercontent.com/agarena/tokenbuddy-data/<tag>/data/定价行情.json`
jsDelivr 加速当前使用 `@main`（非语义化 tag 在 jsDelivr 上可能解析失败）：
`https://cdn.jsdelivr.net/gh/agarena/tokenbuddy-data@main/data/定价行情.json`

## 字段说明

### 定价行情（1823 行）

统一计价口径：人民币 / 百万 tokens ｜ 数据更新 2026-12-30

- `供应商`（enum）
- `模型`（text）：站内统一展示名，唯一标准源＝模型信息.模型；AI 首次复述、报告、工具参数和跨供应商比价必须逐字使用本列。同一模型旧展示名由 canonical_model_display() 收敛，API ID 不随本列改写。
- `官方自营`（text）：✓=该行供应商即模型发布方自营渠道（官方，如智谱BigModel 售 GLM、Kimi 售 Kimi、火山售豆包、腾讯售混元）；✗=第三方托管/转售（OpenCode/OpenDesign/硅基流动/Ollama Cloud 等纯渠道，或火山售 Kimi、腾讯售 GLM 等跨品牌托管行）。用户说「官方套餐/官方」时按本列 ✓ 筛选
- `官网`（link）
- `热门`（formula）：热门模型标记（★＝在热门名单；名单维护于「模型信息」表，唯一维护者=用户，改名单本列即时联动）。（公式 `(SELECT CASE WHEN m."热门" = 1 THEN '★' END FROM "p_模型信息" m WHERE UPPER(m."模型") = UPPER(p."模型"))`）
- `套餐`（text）：订阅套餐档位；按量行记「按量付费」。
- `计费周期`（text）：订阅行的计费周期（包月/包季/包年）；按量/免费行为空。
- `每月实付`（formula）：单位：元/月；口径：订阅行＝月费（美元计价乘口径汇率），按量/免费行＝0。（公式 `(CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p."原币每月实付", 0)`）
- `综合单价`（formula）：单位：元/百万 token；口径：按口径参数加权的实付价，订阅行＝每月实付×加权率，按量行＝汇率×加权率。（公式 `((CASE WHEN p."模式" = '订阅' THEN (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p."原币每月实付", 0) ELSE (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * (IFNULL(p."原币输入单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币缓存单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币输出单价", 0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0)))`）
- `倍率`（formula）：倍；口径：该模型官方 API 综合单价 ÷ 本行综合单价（同口径参数实时算），同样价钱相当于官方 API 几倍用量；同条件档对比（峰对峰/谷对谷），渠道行无分档时按官方低价档保守计；「—」＝免费行或该模型暂无官方按量目录价；官方自营按量行恒为 1.0×。（公式 `(SELECT ((CASE WHEN p2."模式" = '订阅' THEN (CASE WHEN p2."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p2."原币每月实付", 0) ELSE (CASE WHEN p2."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * (IFNULL(p2."原币输入单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p2."原币缓存单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p2."原币输出单价", 0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0))) FROM "p_定价行情" p2 WHERE CAST(p2."编号" AS INTEGER) = CAST(p."官方锚编号" AS INTEGER)) / NULLIF(((CASE WHEN p."模式" = '订阅' THEN (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p."原币每月实付", 0) ELSE (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * (IFNULL(p."原币输入单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币缓存单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币输出单价", 0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0))), 0)`）
- `同模型排名`（formula）：同一模型跨供应商按综合单价升序排名；1＝全网最便宜（第 1 名绿字）。（公式 `(SELECT COUNT(*) FROM "p_定价行情" p2 WHERE UPPER(p2."模型") = UPPER(p."模型") AND ((CASE WHEN p2."模式" = '订阅' THEN (CASE WHEN p2."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p2."原币每月实付", 0) ELSE (CASE WHEN p2."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * (IFNULL(p2."原币输入单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p2."原币缓存单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p2."原币输出单价", 0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0))) < ((CASE WHEN p."模式" = '订阅' THEN (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p."原币每月实付", 0) ELSE (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * (IFNULL(p."原币输入单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币缓存单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币输出单价", 0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0)))) + 1`）
- `性价比`（formula）：单位：%；口径：评分对比 ÷ 价格对比，≥100 表示单位价格买到更多能力（绿字）。（公式 `(CASE WHEN (SELECT CASE (SELECT CAST("值" AS TEXT) FROM "u_口径" WHERE "键" = '评分基准') WHEN 'AIHOT评分' THEN m."AIHOT评分" WHEN 'LMArena' THEN m."LMArena" WHEN 'AA智能指数' THEN m."AA智能指数" WHEN 'SWEBench' THEN m."SWEBench" WHEN 'AIME2025' THEN m."AIME2025" WHEN 'GPQA_D' THEN m."GPQA_D" WHEN 'MMMU' THEN m."MMMU" ELSE NULL END FROM "p_模型信息" m WHERE m."模型" = p."模型") IS NULL OR (SELECT CASE (SELECT CAST("值" AS TEXT) FROM "u_口径" WHERE "键" = '评分基准') WHEN 'AIHOT评分' THEN m."AIHOT评分" WHEN 'LMArena' THEN m."LMArena" WHEN 'AA智能指数' THEN m."AA智能指数" WHEN 'SWEBench' THEN m."SWEBench" WHEN 'AIME2025' THEN m."AIME2025" WHEN 'GPQA_D' THEN m."GPQA_D" WHEN 'MMMU' THEN m."MMMU" ELSE NULL END FROM "p_模型信息" m WHERE m."模型" = p."模型") = 0 THEN NULL ELSE (SELECT CASE (SELECT CAST("值" AS TEXT) FROM "u_口径" WHERE "键" = '评分基准') WHEN 'AIHOT评分' THEN m."AIHOT评分" WHEN 'LMArena' THEN m."LMArena" WHEN 'AA智能指数' THEN m."AA智能指数" WHEN 'SWEBench' THEN m."SWEBench" WHEN 'AIME2025' THEN m."AIME2025" WHEN 'GPQA_D' THEN m."GPQA_D" WHEN 'MMMU' THEN m."MMMU" ELSE NULL END FROM "p_模型信息" m WHERE m."模型" = p."模型") * 1.0 / (SELECT CASE (SELECT CAST("值" AS TEXT) FROM "u_口径" WHERE "键" = '评分基准') WHEN 'AIHOT评分' THEN m."AIHOT评分" WHEN 'LMArena' THEN m."LMArena" WHEN 'AA智能指数' THEN m."AA智能指数" WHEN 'SWEBench' THEN m."SWEBench" WHEN 'AIME2025' THEN m."AIME2025" WHEN 'GPQA_D' THEN m."GPQA_D" WHEN 'MMMU' THEN m."MMMU" ELSE NULL END FROM "p_模型信息" m WHERE m."模型" = (SELECT p2."模型" FROM "p_定价行情" p2 WHERE CAST(p2."编号" AS INTEGER) = (SELECT CAST("值" AS INTEGER) FROM "u_口径" WHERE "键" = '基准编号'))) END) / NULLIF(((CASE WHEN p."模式" = '订阅' THEN (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p."原币每月实付", 0) ELSE (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * (IFNULL(p."原币输入单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币缓存单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币输出单价", 0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0))) / NULLIF((SELECT ((CASE WHEN p2."模式" = '订阅' THEN (CASE WHEN p2."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p2."原币每月实付", 0) ELSE (CASE WHEN p2."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * (IFNULL(p2."原币输入单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p2."原币缓存单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p2."原币输出单价", 0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0))) FROM "p_定价行情" p2 WHERE CAST(p2."编号" AS INTEGER) = (SELECT CAST("值" AS INTEGER) FROM "u_口径" WHERE "键" = '基准编号')), 0), 0) * 100.0`）
- `价格对比`（formula）：单位：%；口径：本行综合单价 ÷ 基准行综合单价 ×100，基准行=100，低于 100 比基准便宜。（公式 `((CASE WHEN p."模式" = '订阅' THEN (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p."原币每月实付", 0) ELSE (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * (IFNULL(p."原币输入单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币缓存单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币输出单价", 0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0))) / NULLIF((SELECT ((CASE WHEN p2."模式" = '订阅' THEN (CASE WHEN p2."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p2."原币每月实付", 0) ELSE (CASE WHEN p2."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * (IFNULL(p2."原币输入单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p2."原币缓存单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p2."原币输出单价", 0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0))) FROM "p_定价行情" p2 WHERE CAST(p2."编号" AS INTEGER) = (SELECT CAST("值" AS INTEGER) FROM "u_口径" WHERE "键" = '基准编号')), 0) * 100.0`）
- `最高可用额度`（formula）：单位：百万 token/月；口径：订阅行＝每月实付 ÷ 综合单价，月额度按当前口径能跑的 token 数。（公式 `(CASE WHEN p."模式" = '订阅' AND ((CASE WHEN p."模式" = '订阅' THEN (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p."原币每月实付", 0) ELSE (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * (IFNULL(p."原币输入单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币缓存单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币输出单价", 0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0))) > 0 THEN (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p."原币每月实付", 0) / ((CASE WHEN p."模式" = '订阅' THEN (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p."原币每月实付", 0) ELSE (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * (IFNULL(p."原币输入单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币缓存单价", 0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0) * ((SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '缓存命中率') / 100.0) + IFNULL(p."原币输出单价", 0) * (1.0 - (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '输入占比') / 100.0))) ELSE NULL END)`）
- `可用时段`（text）：目录价常态执行时段（北京时间，HH:MM-HH:MM 双端含端点、多时段分号分隔、互补区间±1分钟）；限时活动覆盖见活动卡
- `条件`（text）：计价条件：峰价/谷价（分时）、上下文分档、日间/夜间等。
- `输入长度`（text）：本行单价适用的输入长度分档（token 数区间）；「不限」= 官方对该模型不分区间、全上下文统一单价——不是「支持无限长输入」，上下文上限见模型信息表的上下文列（2026-11-17 明确）
- `常驻活动`（text）：长期有效的促销（无截止日，如 ZCode额外67折）；行价已含此折扣。
- `限时活动`（text）：带截止日的限时促销（如首两月2.5折、限时系数折扣、9月限时折扣）；到期自动下线。
- `评分对比`（formula）：单位：%；口径：本行所选评分基准分数 ÷ 基准模型分数 ×100。（公式 `(CASE WHEN (SELECT CASE (SELECT CAST("值" AS TEXT) FROM "u_口径" WHERE "键" = '评分基准') WHEN 'AIHOT评分' THEN m."AIHOT评分" WHEN 'LMArena' THEN m."LMArena" WHEN 'AA智能指数' THEN m."AA智能指数" WHEN 'SWEBench' THEN m."SWEBench" WHEN 'AIME2025' THEN m."AIME2025" WHEN 'GPQA_D' THEN m."GPQA_D" WHEN 'MMMU' THEN m."MMMU" ELSE NULL END FROM "p_模型信息" m WHERE m."模型" = p."模型") IS NULL OR (SELECT CASE (SELECT CAST("值" AS TEXT) FROM "u_口径" WHERE "键" = '评分基准') WHEN 'AIHOT评分' THEN m."AIHOT评分" WHEN 'LMArena' THEN m."LMArena" WHEN 'AA智能指数' THEN m."AA智能指数" WHEN 'SWEBench' THEN m."SWEBench" WHEN 'AIME2025' THEN m."AIME2025" WHEN 'GPQA_D' THEN m."GPQA_D" WHEN 'MMMU' THEN m."MMMU" ELSE NULL END FROM "p_模型信息" m WHERE m."模型" = p."模型") = 0 THEN NULL ELSE (SELECT CASE (SELECT CAST("值" AS TEXT) FROM "u_口径" WHERE "键" = '评分基准') WHEN 'AIHOT评分' THEN m."AIHOT评分" WHEN 'LMArena' THEN m."LMArena" WHEN 'AA智能指数' THEN m."AA智能指数" WHEN 'SWEBench' THEN m."SWEBench" WHEN 'AIME2025' THEN m."AIME2025" WHEN 'GPQA_D' THEN m."GPQA_D" WHEN 'MMMU' THEN m."MMMU" ELSE NULL END FROM "p_模型信息" m WHERE m."模型" = p."模型") * 100.0 / (SELECT CASE (SELECT CAST("值" AS TEXT) FROM "u_口径" WHERE "键" = '评分基准') WHEN 'AIHOT评分' THEN m."AIHOT评分" WHEN 'LMArena' THEN m."LMArena" WHEN 'AA智能指数' THEN m."AA智能指数" WHEN 'SWEBench' THEN m."SWEBench" WHEN 'AIME2025' THEN m."AIME2025" WHEN 'GPQA_D' THEN m."GPQA_D" WHEN 'MMMU' THEN m."MMMU" ELSE NULL END FROM "p_模型信息" m WHERE m."模型" = (SELECT p2."模型" FROM "p_定价行情" p2 WHERE CAST(p2."编号" AS INTEGER) = (SELECT CAST("值" AS INTEGER) FROM "u_口径" WHERE "键" = '基准编号'))) END)`）
- `当前项分数`（formula）：口径「评分基准」所选测评项的绝对分（LMArena 为 Elo 分，AIHOT评分 为共识分，其余为 %）。（公式 `(SELECT CASE (SELECT CAST("值" AS TEXT) FROM "u_口径" WHERE "键" = '评分基准') WHEN 'AIHOT评分' THEN m."AIHOT评分" WHEN 'LMArena' THEN m."LMArena" WHEN 'AA智能指数' THEN m."AA智能指数" WHEN 'SWEBench' THEN m."SWEBench" WHEN 'AIME2025' THEN m."AIME2025" WHEN 'GPQA_D' THEN m."GPQA_D" WHEN 'MMMU' THEN m."MMMU" ELSE NULL END FROM "p_模型信息" m WHERE m."模型" = p."模型")`）
- `输入单价`（formula）：单位：元/百万 token；订阅行＝每月实付×原币输入单价，按量行＝汇率×原币输入单价。（公式 `(CASE WHEN p."模式" = '订阅' THEN (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p."原币每月实付", 0) ELSE (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * IFNULL(p."原币输入单价", 0)`）
- `输出单价`（formula）：单位：元/百万 token；订阅行＝每月实付×原币输出单价，按量行＝汇率×原币输出单价。（公式 `(CASE WHEN p."模式" = '订阅' THEN (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p."原币每月实付", 0) ELSE (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * IFNULL(p."原币输出单价", 0)`）
- `缓存输入单价`（formula）：单位：元/百万 token；订阅行＝每月实付×原币缓存单价，按量行＝汇率×原币缓存单价。（公式 `(CASE WHEN p."模式" = '订阅' THEN (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p."原币每月实付", 0) ELSE (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * IFNULL(p."原币缓存单价", 0)`）
- `缓存写入单价`（formula）：单位：元/百万 token；订阅行＝每月实付×原币写入单价，按量行＝汇率×原币写入单价。（公式 `(CASE WHEN p."模式" = '订阅' THEN (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) * IFNULL(p."原币每月实付", 0) ELSE (CASE WHEN p."计价币种" = 'USD' THEN (SELECT CAST("值" AS REAL) FROM "u_口径" WHERE "键" = '汇率') ELSE 1 END) END) * IFNULL(p."原币写入单价", 0)`）
- `官方锚编号`（number）：内部列：倍率列所用的官方按量锚行编号（空=该模型无官方按量目录价）；官方自营按量行锚=自身。仅作追溯，不参与比价。
- `API ID`（text）：该供应商端点实际暴露的模型 ID（官方可查证值维护于产线 api_ids.json，未核证行为抓取原值）。**按供应商各自适配、不做统一**：同一模型在不同渠道的 ID 形态可不同（OpenAI 全小写 gpt-6.1-sol、OpenCode 写 Qwen4 Max、阿里写 qwen4-max）；统一的是「模型」列。调用接口时用本列，比价时用「模型」列（2026-11-17 用户裁定，本列已挪至最末）。
- `原币缓存单价`（number）：单位：原币/百万 token；口径：原币种计价的缓存命中消耗——订阅行＝月费比例，按量行＝原币单价；通常不用本列，看「缓存输入单价」。
- `原币输入单价`（number）：单位：原币/百万 token；口径：原币种计价的输入消耗——订阅行＝月费比例，按量行＝原币单价；通常不用本列，看「输入单价」。
- `原币输出单价`（number）：单位：原币/百万 token；口径：原币种计价的输出消耗——订阅行＝月费比例，按量行＝原币单价；通常不用本列，看「输出单价」。
- `原币写入单价`（number）：单位：原币/百万 token；口径：原币种计价的缓存写入消耗——订阅行＝月费比例，按量行＝原币单价；通常不用本列，看「缓存写入单价」。
- `原币每月实付`（number）：单位：原币/月；口径：订阅月费原币值（美元行×口径汇率＝每月实付）；通常不用本列，看「每月实付」。
- `计价币种`（text）：该行原币种：USD＝美元计价（价格×口径汇率折算），CNY＝人民币直接计价。
- `模式`（text）：订阅 / 按量 / 免费三分类；决定派生列的金额乘数。
- `链接`（formula）：官网列链接文字来源（派生常量列，值=「点击跳转」，默认隐藏）——引擎 linkLabel 暂需引用同表列，引擎支持字面量后退役。（公式 `(SELECT '点击跳转')`）
- `模型键`（formula）（公式 `LOWER(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(p."模型", '-', ''), ' ', ''), '.', ''), '_', ''), '/', ''), '(', ''), ')', ''), '+', '')) || (SELECT '')`）
- `编号`（text）

### 模型信息（220 行）

- `厂商`（enum）：厂商中文名（与定价行情同源维护）。
- `总参数量`（number）：单位：B（十亿参数）；口径：模型总参数规模。
- `激活参数量`（number）：单位：B；口径：MoE 每次推理激活的参数规模。
- `参数口径`（text）：参数量口径备注（官方未披露/估计等）。
- `最大上下文`（number）：单位：token（绝对值）；口径：上下文窗口大小。
- `最大输出`（number）：单位：token（绝对值）；口径：单次最大输出长度。
- `思考档位`（text）：官方思考档位参数原词，从小到大 / 连接（如 minimal/low/medium/high；官方枚举自带 off 如实带）；关=不支持思考；开=恒开不可关；关/开=可开关无档位；关闭靠独立开关的前置 关/；空=未核验。
- `发布日期`（text）：官方发布日期（月粒度如实记录）。
- `信息来源`（text）：规格与评分来源（分号分隔，超链指首源）。
- `输入模态`（enum）：支持的输入模态，受控词表：原子 文|图|音|视|文件，组合以 / 分隔且按此顺序排列（如 文/图/音/视）；空=未核验。
- `输出模态`（enum）：支持的输出模态，受控词表同输入模态（原子 文|图|音|视|文件，/ 分隔）；空=未核验。
- `工具调用`（enum）：是否支持工具调用：✓=支持、✗=不支持；空=未核验。
- `JSON模式`（enum）：是否支持 JSON 输出模式：✓=支持、✗=不支持；空=未核验。
- `LMArena`（number）：lmarena.ai 盲测 Elo（快照性质）。
- `AA智能指数`（number）：artificialanalysis.ai 智能指数 0-100。
- `SWEBench`（number）：单位：%；口径：软件工程基准，500 题真实 GitHub issue 修复通过率（优先 Vals.ai 独立测评）。
- `AIME2025`（number）：单位：%；口径：竞赛数学 pass@1，高难多步推理（官方已换代，新模型多留空）。
- `GPQA_D`（number）：单位：%；口径：研究生级科学选择题准确率（Diamond 子集）。
- `MMMU`（number）：单位：%；口径：多学科图文题准确率，仅视觉模型适用。
- `测评口径说明`（text）：评分口径与来源备注。
- `核验日`（text）：信息最后核验日期。
- `备注`（text）：其他备注。
- `热门`（bool）：重点模型标记（名单唯一维护者=用户；产线只报告不改动）。
- `AIHOT评分`（number）：aihot.news 共识评分（评分基准默认源）：53 项第三方实测×15 家机构加权，厂商自报不计；50 分=参照模型平均水平，每 15 分约一个标准差，非百分比；空=榜单未收录。
- `模型键`（formula）（公式 `LOWER(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(p."模型", '-', ''), ' ', ''), '.', ''), '_', ''), '/', ''), '(', ''), ')', ''), '+', '')) || (SELECT '')`）
- `模型`（text）

### 多模态模型（11 行）

StepFun 音频模型能力档案；价格见多模态定价。

- `API ID`（text）
- `厂商`（text）
- `能力类型`（enum）
- `输入`（text）
- `输出`（text）
- `官方链接`（link）
- `备注`（text）
- `链接`（formula）（公式 `(SELECT '点击跳转')`）
- `模型`（text）

### 多模态行情（210 行）

StepFun API 按量价 + Step Plan 套餐折算价，倍率对标官方 API 原价；模型信息随行情表展示。

- `供应商`（text）
- `套餐`（text）
- `计费周期`（text）
- `模型`（text）
- `API ID`（formula）（公式 `(SELECT "API ID" FROM "p_多模态模型" WHERE "模型" = p."模型")`）
- `能力类型`（formula）（公式 `(SELECT "能力类型" FROM "p_多模态模型" WHERE "模型" = p."模型")`）
- `输入`（formula）（公式 `(SELECT "输入" FROM "p_多模态模型" WHERE "模型" = p."模型")`）
- `输出`（formula）（公式 `(SELECT "输出" FROM "p_多模态模型" WHERE "模型" = p."模型")`）
- `计费项`（text）
- `计价方式`（enum）
- `计价单位`（enum）
- `单价`（number）
- `官方API原价`（formula）（公式 `(SELECT "单价" FROM "p_多模态行情" WHERE "供应商"='StepFun API' AND "模型"=p."模型" AND "计费项"=p."计费项" AND "计价方式"=p."计价方式" AND "计价单位"=p."计价单位")`）
- `每月实付`（number）
- `倍率`（formula）（公式 `CASE WHEN p."单价" > 0 THEN (SELECT "单价" FROM "p_多模态行情" WHERE "供应商"='StepFun API' AND "模型"=p."模型" AND "计费项"=p."计费项" AND "计价方式"=p."计价方式" AND "计价单位"=p."计价单位") / p."单价" ELSE NULL END`）
- `官方链接`（link）（公式 `(SELECT "官方链接" FROM "p_多模态模型" WHERE "模型" = p."模型")`）
- `备注`（text）
- `链接`（formula）（公式 `(SELECT '点击跳转')`）
- `编号`（text）

### 口径（5 行）

- `标签`（text）
- `控件`（text）
- `选项`（text）
- `值`（text）
- `范围`（text）
- `引用表`（text）
- `引用列`（text）
- `小数位`（text）
- `键`（text）

### 活动（28 行）

- `供应商`（text）
- `开始日期`（text）
- `结束日期`（text）
- `内容摘要`（text）
- `筛选表达式`（text）
- `备注`（text）
- `卡内文案`（text）
- `活动名`（text）

## 免责声明

- 数据为人工整理与程序抓取的快照，**不是供应商实时报价**；下单前请以供应商官网结账页为准。
- 数据按「现状」提供，不保证完整、准确或适合特定用途；因使用本数据产生的任何损失与本站无关。
- 欢迎纠错：请以来源官网为准并提交 issue。

## 许可

数据采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可；转载或二次分发请注明来源「TokenBuddy（https://jdnozpr0zs2k.app.qmuse.pub）」。
