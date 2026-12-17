# 抓取细则

照这份写，不要自己发明扫法。每站单独报抓取、保留、新增、最新条目日期和状态

## LINUX DO

直连网页和 RSS 在服务器出口都可能被拦，不要把直连当主路。分五车道用平台网页搜索蒸馏，每车道一组查询，查最近 48 小时：

- 热门：`site:linux.do 免费 OR 白嫖 OR 限时`
- 资源荟萃：`site:linux.do 资源荟萃 免费`
- 前沿快讯：`site:linux.do 前沿快讯 AI 免费`
- 福利羊毛：`site:linux.do 福利羊毛 领取 OR 额度 OR 订阅`
- 便宜激活：`site:linux.do 便宜激活 OR 低价开通 OR 学生优惠`

每车道取回后先按帖子链接去重，再进规则层。状态标 search-ok，最新日期拿不到就写待确认，不许标直连

## NodeSeek

先走公开 RSS `https://rss.nodeseek.com/`，带正常浏览器 User-Agent，失败隔几秒重试一次。还不行就分三车道搜索蒸馏，不要只搜一词：
- `site:nodeseek.com 免费 OR 白嫖 OR 限时`
- `site:nodeseek.com VPS 免费 OR 优惠`
- `site:nodeseek.com AI 订阅 OR 额度`
搜索兜底标 search-ok 并记漏扫，RSS 成功标 RSS

## V2EX

走官方 API 最新主题，保留节点信息。只收能领、能省、工具类，提问帖在规则层拦

## 小众软件

走站点 RSS，最新条目日期如实报，更新慢是常态，不算漏扫

## Product Hunt

走 Atom feed，AI 加免费信号双门，每天最多进 3 条，防止工具帖淹没羊毛

## Hacker News

走 Algolia API 查 Show HN 和 free 相关，热度低的不进板

## 通用

- 每轮刷新后报每站抓、留、新和漏扫，漏了就说漏了
- 同一活动跨站只剩一条，链接和标题都参与去重
- 待二审不推，AI 二审每天 30 次、每轮 10 次，失败也计数
- 条目保留 7 天，常驻大鱼单独成板
