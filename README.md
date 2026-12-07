# 实测可播播放列表

每周一北京时间 12:00 自动刷新：聚合 12 个上游源（全球/FAST/国内/港/台）→ URL 去重 → 逐条实测可播性 → 跨源频道合并与影响力排序 → 生成下列两份列表。

- 推荐精选(curated.m3u)：`https://raw.githubusercontent.com/quanquanluo0309-lang/epg/lists/curated.m3u`
- 全量可播(full.m3u)：`https://raw.githubusercontent.com/quanquanluo0309-lang/epg/lists/full.m3u`

最近一次探测结果：
```json
{
 "total": 18288,
 "stats": {
  "ok": 12343,
  "dead": 4238,
  "variant-fail": 432,
  "timeout": 1245,
  "skip": 30
 },
 "dead_details": {
  "http-403": 1278,
  "connect/transfer-timeout": 1245,
  "http-404": 941,
  "http-429": 453,
  "dns-fail": 403,
  "html/xml-body": 264,
  "conn-refused": 229,
  "variant-http-429": 187,
  "unrecognized-body": 172,
  "tls-fail": 133,
  "variant-http-000": 104,
  "variant-http-404": 92,
  "http-400": 76,
  "http-500": 56,
  "http-503": 51
 }
}```

更新时间：2026-12-07 15:04 UTC
