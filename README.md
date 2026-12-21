# 实测可播播放列表

每周一北京时间 12:00 自动刷新：聚合 12 个上游源（全球/FAST/国内/港/台）→ URL 去重 → 逐条实测可播性 → 跨源频道合并与影响力排序 → 生成下列两份列表。

- 推荐精选(curated.m3u)：`https://raw.githubusercontent.com/quanquanluo0309-lang/epg/lists/curated.m3u`
- 全量可播(full.m3u)：`https://raw.githubusercontent.com/quanquanluo0309-lang/epg/lists/full.m3u`

最近一次探测结果：
```json
{
 "total": 18407,
 "stats": {
  "ok": 12294,
  "dead": 4419,
  "variant-fail": 381,
  "timeout": 1282,
  "skip": 31
 },
 "dead_details": {
  "http-403": 1383,
  "connect/transfer-timeout": 1282,
  "http-404": 1038,
  "http-429": 460,
  "dns-fail": 398,
  "html/xml-body": 265,
  "conn-refused": 207,
  "unrecognized-body": 184,
  "variant-http-429": 134,
  "tls-fail": 127,
  "variant-http-000": 104,
  "variant-http-404": 92,
  "http-400": 81,
  "http-500": 58,
  "http-502": 48
 }
}```

更新时间：2026-12-21 11:50 UTC
