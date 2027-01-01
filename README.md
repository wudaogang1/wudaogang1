![机场观察笔记 · 套餐对比、线路实测与工具指南](./header.svg)

我是 **wudaogang1**，在三个网站上记录网络服务的价格变化、线路表现和客户端用法。

**第一次选服务？** 先看 [机场和 VPN 的区别](https://sellvpn.net/blog/vpn-vs-airport/)。已经有订阅，可以直接查 [六款客户端的导入步骤](https://www.jc321.net/guides/import-subscription/)。

## 月付 10 元以内，三台设备同时用 Clash，能选哪几家？

2027 年元旦，我把手机、平板和电脑都算上，从 40 家机场的参考套餐里筛出了 **4 档**。如果平板和电脑轮流用，最多两台同时在线，就能多选 3 档。

[看 4 档对照和 14 档筛选明细](https://github.com/wudaogang1/wudaogang1/blob/main/notes/clash-three-devices.md) · [SellVPN · 月付 10 元以内的 Clash 套餐](https://sellvpn.net/posts/vpn-airport-ranking-2027/?budget=under10&client=clash&utm_source=github&utm_medium=referral&utm_campaign=three_devices&utm_content=profile#plans)

## 20 GB 流量包，为什么传了 8 GB 就用完了？

假设先用 1 倍线路传 5 GB，再用 5 倍线路传 3 GB。后一段只占传输量的 37.5%，却扣掉了整个流量包的 75%。

[看两笔用量怎么算，复制试算表](https://github.com/wudaogang1/wudaogang1/blob/main/notes/traffic-multiplier.md) · [SellVPN · 按用量选月付或流量包](https://sellvpn.net/posts/vpn-airport-ranking-2027/?utm_source=github&utm_medium=referral&utm_campaign=traffic_multiplier&utm_content=profile#choose)

## 老牌机场开了几年？秒秒云是 5 月 5 日还是 12 日开业？

核对 40 家机场的开业时间时，我在秒秒云的同一个频道里找到了两个日期，相差整整 7 天。填表时该选哪一个？

[看三条公告和两次页面复查](https://github.com/wudaogang1/wudaogang1/blob/main/notes/airport-opening-date.md) · [SellVPN · 购买前先核对这 8 项](https://sellvpn.net/posts/airport-risk-checklist-2026/?utm_source=github&utm_medium=referral&utm_campaign=airport_history&utm_content=profile#%E8%B4%AD%E4%B9%B0%E5%89%8D%E5%85%88%E7%9C%8B%E8%BF%99-8-%E9%A1%B9)

## Clash Verge 订阅更新失败，为什么旧节点还能用？

日志里写着「直接更新失败」，昨天的节点却还能连。先别删订阅卡片，往下看看同一次更新的重试结果。

[对照两段日志，复制反馈模板](https://github.com/wudaogang1/wudaogang1/blob/main/notes/clash-verge-subscription-update.md) · [SellVPN · 按报错排查订阅更新失败](https://sellvpn.net/blog/clash-verge/?utm_source=github&utm_medium=referral&utm_campaign=verge_update&utm_content=profile#subscription-update-failed)

## FlClash 的蓝勾已经移到 B，网页也跟着换线了吗？

在「节点选择」里选了 B，视频网站却可能还在用「流媒体」组里的 A。要确认刚打开的网页走了哪条线路，先找它新建的那条连接。

[看三张图，跟着查一次](https://github.com/wudaogang1/wudaogang1/blob/main/notes/flclash-connection-check.md) · [SellVPN 桌面版操作图解](https://sellvpn.net/blog/flclash/#verify)

## 免费订阅的日期变了，昨天的链接还能用吗？

[SellVPN 免费订阅](https://sellvpn.net/free/) 的链接每天北京时间零点换日期，节点却可能还是昨晚那一批。**用链接导入的，刷新原订阅就行。** 用本地文件导入的，需要重新下载才能拿到新版。

[阅读全文 · 在 FlClash 里怎么确认节点有没有更新](https://github.com/wudaogang1/wudaogang1/blob/main/notes/sellvpn-subscription-date.md)

## 免费节点实测 · 只测一次，能选对吗？

2026 年 12 月 24 日，我把 SellVPN 免费订阅里的前 6 条线路各测了 3 轮。18 次 HTTPS 请求中，有 10 次通过。

| 节点 | 第 1 轮 | 第 2 轮 | 第 3 轮 | 通过次数 |
| :--- | ---: | ---: | ---: | ---: |
| SS 152 | 1,437 ms | 未通过 | 未通过 | 1/3 |
| SS 015 | 1,804 ms | 3,325 ms | 3,141 ms | 3/3 |

首轮最快的 SS 152，后两轮都没通过。SS 015 首轮慢了 367 毫秒，却是**唯一三轮全过的线路**。

[查看 6 条线路的完整实测](https://github.com/wudaogang1/airport-benchmark/blob/main/reports/2026-12-24-free-nodes.md) · [逐次请求记录（CSV）](https://github.com/wudaogang1/airport-benchmark/blob/main/data/https_trials.csv) · [机场测速数据库](https://github.com/wudaogang1/airport-benchmark)

## 从你遇到的问题开始

| 想解决什么问题 | 去哪里查 |
| :--- | :--- |
| 月付和按量包，哪种更适合我？ | [SellVPN · 套餐、流量和设备限制](https://sellvpn.net/posts/vpn-airport-ranking-2026/) |
| 想把几家服务放在一起比较？ | [机场测试 · 价格、客户端和核验日期](https://jichangceshi.com/posts/airport-compare) |
| 官网突然打不开了？ | [SellVPN · 查看入口监测记录](https://sellvpn.net/status/) |
| 手机和电脑该装哪个客户端？ | [JC321 · 按设备和订阅格式选择](https://www.jc321.net/guides/choose-proxy-client/) |
| Telegram 极搜停运后怎么找频道？ | [机场测试 · 三款替代搜索机器人](https://jichangceshi.com/posts/telegram-jisou) |

## 读懂一次测速

测速图上的城市可能是**测速服务器所在地**。想判断一条线路是否适合视频会议，除了下载速度，还要看延迟和抖动。

- [Cloudflare 测速结果怎么看？](https://www.jc321.net/guides/cloudflare-speed-test-results/) · 逐项读懂指标
- [香港、日本、新加坡、美国四条线路实测](https://www.jc321.net/reviews/wangji-kuaiche/) · 查看原始截图和逐次记录

## 我维护的网站

[SellVPN](https://sellvpn.net/) · [机场测试](https://jichangceshi.com/) · [JC321 导航](https://www.jc321.net/)

欢迎通过 [Issues](https://github.com/wudaogang1/wudaogang1/issues) 反馈失效链接或资料变化。请附上页面地址和发现日期，避免公开账号、订阅链接或付款信息。

<sub>推广说明：部分文章含邀请链接。通过这些链接注册、使用或购买服务，我可能获得推广收益。</sub>
