# 月付 10 元以内，三台设备同时用 Clash，能选哪几家？

手机一直连着，电脑正在开视频会议，平板这时打开网课。**第三台设备能不能一起连？** 买套餐前，我会先数一下最忙的时候有几台设备同时在线。

2027 年 1 月 1 日，我在 SellVPN 收录的 40 家机场里试了两次筛选。月付原价不超过 10 元，客户端选 Clash / Mihomo。要求三台同时在线，剩 **4 档**。放宽到两台，剩 **7 档**。

## 三台一起用，先看这 4 档

| 参考套餐 | 月付原价 | 标称流量 | 同时在线 | 下单前再确认 |
| --- | ---: | ---: | --- | --- |
| 小明Cloud · 200 GB 月付 | ¥5 | 200 GB | 不限台数 | 旧商品卡写 3 台，2026 年 12 月 8 日站长答复不限。下单时再核对。 |
| 九云 · 招财 | ¥6 | 150 GB | 3 台 | 记录里的 2 倍线路，150 GB 额度约能传 75 GB。 |
| 熊猫Cloud · 300 GB 月付 | ¥6 | 300 GB | 3 台 | 按订单日重置，当月余量不结转。 |
| 稳连云 · 100 GB 月付 | ¥8 | 100 GB | 3 台 | 按购买日重置。上次填码后确认页仍显示 ¥8。 |

这四档的报价记录来自 2026 年 11 月 15 日至 20 日。元旦我复查了公开表格和筛选结果，未逐家购买或实测三台设备同时连接。每家只看表里列出的参考档，其他套餐可能有不同限制。

## 从 40 家筛到 4 档

1. 打开 [SellVPN 月付 10 元以内的套餐表](https://sellvpn.net/posts/vpn-airport-ranking-2027/?budget=under10&utm_source=github&utm_medium=referral&utm_campaign=three_devices&utm_content=article_budget#plans)。这一步有 **14 档**，按月付原价算，不把首单折扣或年付折算价算进去。
2. 把「客户端」改成「Clash / Mihomo」，还剩 **9 档**。筛选器要求同时有通用订阅记录和对应的客户端资料。
3. 把「同时在线」改成「至少 3 台」，还剩 **4 档**。少掉的 5 档里，3 档标明限两台，另 2 档的设备上限待核。

**如果家里有三台设备，但最多只开两台**，把最后一个选项换成「至少 2 台」。多出来的是宝云福宝（¥4）、安迪 100 GB 月付（¥5）和鲤云小鲤（¥5）。轮流使用前，还得问清楚有没有绑定设备总数的限制。

[查看 14 档原价、核价日期与筛选结果（CSV）](./data/clash-under-10-2027-01-01.csv) · [查看当天的筛选规则](https://github.com/wudaogang1/sellvpn.net/blob/1c93df2a8ff0933dd670b8183999e4c16bba917e/docs/.vuepress/theme/components/PlanExplorer.vue#L115-L140)

## 没筛出来的套餐，差在哪一项？

**秒秒云和一号 One** 的参考档都写了 3 台，为什么没进上面的表？在 [SellVPN 的客户端记录](https://sellvpn.net/posts/airport-subscription-clients-regions/?utm_source=github&utm_medium=referral&utm_campaign=three_devices&utm_content=article_clients#provider-miaomiao)里，两家都提到了 Clash Verge，但这次对照表没有把它们列入 Clash / Mihomo 的筛选结果。单凭这一点，无法判断你手上的订阅能不能导入。

**SSONE 和冲上云霄** 则能通过客户端这一关，选了台数就消失了。原因是这两档缺少明确的设备上限记录。冲上云霄列的还是 30 天试用档，续费价格要另问。

如果已经看中一档，可以把套餐名和客户端填进去，发给客服确认。

```text
我想买【套餐名】，手机、平板、电脑都要用，客户端是【名称和版本】。
这个月付档能导出对应的订阅吗？三台能同时在线吗？
如果最多只能同时连两台，三台设备轮流用需要先解绑吗？
```

[上一篇 · 20 GB 流量包，为什么传了 8 GB 就用完了？](https://github.com/wudaogang1/wudaogang1/blob/main/notes/traffic-multiplier.md) · [返回个人主页](https://github.com/wudaogang1)
