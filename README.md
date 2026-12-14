# 实测可播播放列表

每周一北京时间 12:00 自动刷新：聚合 12 个上游源（全球/FAST/国内/港/台）→ URL 去重 → 逐条实测可播性 → 跨源频道合并与影响力排序 → 生成下列两份列表。

- 推荐精选(curated.m3u)：`https://raw.githubusercontent.com/quanquanluo0309-lang/epg/lists/curated.m3u`
- 全量可播(full.m3u)：`https://raw.githubusercontent.com/quanquanluo0309-lang/epg/lists/full.m3u`

最近一次探测结果：
```json
{
 "total": 18161,
 "stats": {
  "ok": 12220,
  "dead": 4218,
  "variant-fail": 452,
  "timeout": 1240,
  "skip": 31
 },
 "dead_details": {
  "http-403": 1265,
  "connect/transfer-timeout": 1240,
  "http-404": 942,
  "http-429": 462,
  "dns-fail": 424,
  "html/xml-body": 256,
  "conn-refused": 224,
  "variant-http-429": 201,
  "unrecognized-body": 154,
  "tls-fail": 131,
  "variant-http-000": 97,
  "variant-http-404": 83,
  "http-400": 77,
  "http-500": 59,
  "http-502": 36
 }
}```

更新时间：2026-12-14 20:45 UTC
