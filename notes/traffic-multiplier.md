# 20 GB 流量包，为什么传了 8 GB 就用完了？

假设你出差前买了一个 20 GB 的流量包。第一天用 1 倍线路传了 5 GB，第二天换到 5 倍线路，只传了 3 GB。两天加起来才 8 GB，额度却刚好归零。

**第二天传得少，扣得多。** 那 3 GB 按 5 倍计算，扣了 15 GB，占整个包的四分之三。

| 用了哪条线路 | 传输量 | 套餐扣量 | 剩余额度 |
| --- | ---: | ---: | ---: |
| 第一天 · 1 倍 | 5 GB | 5 × 1 = 5 GB | 15 GB |
| 第二天 · 5 倍 | 3 GB | 3 × 5 = 15 GB | 0 GB |
| **合计** | **8 GB** | **20 GB** | **0 GB** |

根据 [SellVPN 的网际快车套餐和线路记录](https://sellvpn.net/posts/wangjikuai-review-2026/?utm_source=github&utm_medium=referral&utm_campaign=traffic_multiplier&utm_content=article_rates#%E7%BA%BF%E8%B7%AF%E5%80%8D%E7%8E%87%E5%A6%82%E4%BD%95%E5%BD%B1%E5%93%8D%E5%AE%9E%E9%99%85%E6%B5%81%E9%87%8F)，2026 年 11 月 4 日，20 GB 总量包标价 ¥6.80，后台的 39 条线路里有 28 条标为 1 倍，2 条标为 5 倍。

**这两笔用量是算例。** 计算假设同一套餐能用这两类线路，按标签扣量，且没有其他设备或后台流量。公开资料未确认这档套餐能否使用两类线路，实际扣量以账户记录为准。

## 还剩 15 GB，够传一个 4 GB 的文件吗？

回到第一天晚上。先不计其他流量，只算这 4 GB。

- 走 **1 倍**线路，扣 4 GB，还剩 11 GB。
- 走 **3 倍**线路，扣 12 GB，还剩 3 GB。
- 走 **5 倍**线路，要扣 20 GB。剩下的 15 GB 额度只够传约 3 GB。

所以，换线前可以先算一遍 **剩余额度 ÷ 接下来这条线路的倍率**。如果有其他设备共用套餐，记得给它们留些余量。

## 同样花 ¥6.80，每 GB 差多少？

全程用 1 倍线路并用完 20 GB，平均每 GB 是 ¥0.34。按开头两天的用法，实际传了 8 GB，平均每 GB 就是 **¥0.85**。

比较月付和按量包时，还得看重置前能用掉多少。比如月付 100 GB，月底只用了 10 GB，算这一个月的成本就用月费除以 10。可以对照 [SellVPN 的每 GB 成本算例](https://sellvpn.net/posts/cheap-airport-ranking-2026/?utm_source=github&utm_medium=referral&utm_campaign=traffic_multiplier&utm_content=article_cost#cost-per-gb)，拿自己的用量再比一次。

## 复制到 Excel 或 WPS，换成自己的用量

把下面八行一起复制到空白工作表的 **A1**。在 B1 填套餐额度，在 B2 到 B5 分别填各倍率下的传输量，没用过的填 0。示例里 B6 到 B8 应该依次显示 **8、20、0**。

```text
套餐额度（GB）	20
1 倍传输（GB）	5
2 倍传输（GB）	0
3 倍传输（GB）	0
5 倍传输（GB）	3
合计传输（GB）	=SUM(B2:B5)
预计扣量（GB）	=B2+2*B3+3*B4+5*B5
预计剩余（GB）	=B1-B7
```

试着把 B2 从 5 改成 6，B5 从 3 改成 2。合计仍然传了 8 GB，额度却能剩下 **4 GB**。这就是把 1 GB 从 5 倍线路换到 1 倍线路省下来的量。

[上一篇 · 秒秒云是 5 月 5 日还是 12 日开业？](https://github.com/wudaogang1/wudaogang1/blob/main/notes/airport-opening-date.md) · [返回个人主页](https://github.com/wudaogang1)
