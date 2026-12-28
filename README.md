# 实测可播播放列表

每周一北京时间 12:00 自动刷新：聚合 12 个上游源（全球/FAST/国内/港/台）→ URL 去重 → 逐条实测可播性 → 跨源频道合并与影响力排序 → 生成下列两份列表。

- 推荐精选(curated.m3u)：`https://raw.githubusercontent.com/quanquanluo0309-lang/epg/lists/curated.m3u`
- 全量可播(full.m3u)：`https://raw.githubusercontent.com/quanquanluo0309-lang/epg/lists/full.m3u`

最近一次探测结果：
```json
{
 "total": 17944,
 "stats": {
  "ok": 12179,
  "dead": 4065,
  "variant-fail": 445,
  "timeout": 1224,
  "skip": 31
 },
 "dead_details": {
  "connect/transfer-timeout": 1224,
  "http-403": 1155,
  "http-404": 963,
  "http-429": 402,
  "dns-fail": 395,
  "html/xml-body": 258,
  "conn-refused": 202,
  "variant-http-429": 197,
  "unrecognized-body": 185,
  "tls-fail": 129,
  "variant-http-000": 99,
  "variant-http-404": 93,
  "http-502": 70,
  "http-400": 69,
  "http-500": 60
 }
}```

更新时间：2026-12-28 13:06 UTC
