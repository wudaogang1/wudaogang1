# 老牌机场开了几年？秒秒云是 5 月 5 日还是 12 日开业？

如果要给秒秒云填一个开业日期，我会写 **2024 年 5 月 12 日**，旁边加上「按当日公告」。但如果只翻到 4 月底那条消息，我填的就会是 5 月 5 日。

2026 年 12 月 29 日，我把 [SellVPN 机场名录](https://sellvpn.net/airports/?utm_source=github&utm_medium=referral&utm_campaign=airport_history&utm_content=article_directory)里的 40 家机场列成一张表，专门留了一栏填「正式开业日」。这批资料里，只有秒秒云能按开业公告填到具体哪一天。其余 39 家，我暂时写了「未核实」。

## 5 月 5 日和 12 日，差在哪儿？

三条消息都来自秒秒云的同一个公开频道。点日期可以回看原帖。

| 2024 年发帖日期 | 帖子说了什么 | 我怎么记 |
| --- | --- | --- |
| [4 月 22 日](https://t.me/mmyun9/10) | 公测用户可以反馈问题 | 最迟这天已在公测 |
| [4 月 29 日](https://t.me/mmyun9/23) | 计划在 5 月 5 日早上 8 点结束公测并开业 | 预定开业日 |
| [5 月 12 日](https://t.me/mmyun9/32) | 公告写明当晚 9 点结束公测并开业，还提到已调整免费套餐的限速 | 开业日，按当日公告 |

两个日期差了 7 天。4 月 29 日的帖子说的是接下来的安排，5 月 12 日的帖子说的是当天的安排。我把前一个日期留在「预告」栏，后一个填进「正式开业日」。

5 月 12 日的帖子有编辑标记，读者现在看到的是修改后的文字。仅凭这三条公告，无法确定日期变动的原因，也无法证明此后服务一直没中断。

## 入口检测 36 次全过，怎么还有异常记录？

如果想知道这家机场最近用起来怎么样，我会先把开业日期放到一边，翻一下最近的检测记录。秒秒云的两行数据乍看有点矛盾。

- **官网入口**　截至 2026 年 12 月 30 日 08:51 UTC，[近 30 天统计](https://github.com/wudaogang1/sellvpn.net/blob/9b27ac345f0cf89da1d50c3046ce119242604851/data/airport-status/summary-30d.json#L149-L154)里，秒秒云的 36 次 HTTP 检测全部通过。
- **页面复查**　[12 月 26 日 18:34 UTC](https://github.com/wudaogang1/sellvpn.net/blob/9b27ac345f0cf89da1d50c3046ce119242604851/data/airport-status/changelog.json#L211-L218) 检测到了表单或配置异常。[12 月 27 日 07:58 UTC](https://github.com/wudaogang1/sellvpn.net/blob/9b27ac345f0cf89da1d50c3046ce119242604851/data/airport-status/changelog.json#L302-L309) 再次检查时，页面已恢复。

入口能返回响应，登录表单和页面配置仍可能加载失败。两次抽查之间隔了 13 小时 24 分钟，故障到底持续了多久，单凭这两条记录算不出来。至于节点能不能连，还得单独测。

你可以在 [SellVPN 的入口监测页](https://sellvpn.net/status/?utm_source=github&utm_medium=referral&utm_campaign=airport_history&utm_content=article_status#changes)查最近的变化，再往下看检测方法。页面会滚动更新，上面三处数据链接保留的是写这篇笔记时的版本。

## 自己查一家机场，可以复制这张记录单

```text
品牌和曾用名　____
找到的早期记录　日期 ____　当时发生了什么 ____
开业预告　计划日期 ____　原帖 ____
正式开业　公告日期 ____　原帖 ____　有无编辑标记 ____
近期记录　入口 ____　登录页面 ____　自己用的线路 ____
```

如果你只找到一条 2023 年的故障通知，写「2023 年已有服务记录」就够了。「哪天开业」那一格，等找到更直接的证据再填。

[上一篇 · Clash Verge 订阅更新失败，为什么旧节点还能用？](https://github.com/wudaogang1/wudaogang1/blob/main/notes/clash-verge-subscription-update.md) · [返回个人主页](https://github.com/wudaogang1)
