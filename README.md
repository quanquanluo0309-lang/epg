# 实测可播播放列表

每周一北京时间 12:00 自动刷新：聚合 12 个上游源（全球/FAST/国内/港/台）→ URL 去重 → 逐条实测可播性 → 跨源频道合并与影响力排序 → 生成下列两份列表。

- 推荐精选(curated.m3u)：`https://raw.githubusercontent.com/quanquanluo0309-lang/epg/lists/curated.m3u`
- 全量可播(full.m3u)：`https://raw.githubusercontent.com/quanquanluo0309-lang/epg/lists/full.m3u`

最近一次探测结果：
```json
{
 "total": 18266,
 "stats": {
  "ok": 12220,
  "dead": 4359,
  "variant-fail": 480,
  "timeout": 1177,
  "skip": 30
 },
 "dead_details": {
  "http-403": 1201,
  "connect/transfer-timeout": 1177,
  "http-404": 1001,
  "http-429": 522,
  "dns-fail": 457,
  "conn-refused": 270,
  "html/xml-body": 268,
  "variant-http-429": 233,
  "unrecognized-body": 160,
  "tls-fail": 118,
  "variant-http-404": 97,
  "variant-http-000": 97,
  "http-400": 85,
  "http-500": 53,
  "http-502": 42
 }
}```

更新时间：2026-11-30 15:13 UTC
