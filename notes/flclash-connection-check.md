# FlClash 的蓝勾已经移到 B，网页也跟着换线了吗？

假设你在 FlClash 的「节点选择」里把 A 换成了 B，重新打开视频网站，连接记录里却还是 A。先看看记录里的**组名**。如果视频请求交给了「流媒体」组，而这个组单独选了 A，两处显示就都说得通。

**蓝勾只管一个组。** 要知道某个网页用了哪条线路，得看它刚建立的那条连接。

## 跟着一条请求看三张图

这组图来自 [SellVPN 的 FlClash 安卓版教程](https://sellvpn.net/blog/flclash-android/#verify)，使用 Android 15 模拟器和 FlClash v0.9.5。演示用的是 `example.com`，自己排查时请换成遇到问题的网站。

1. **记下组名。** 左图里，「示例线路 B」卡片右上角有个蓝勾。往上看，组名是「节点选择」。
2. **找到新连接。** 用浏览器打开目标网页，马上回到 FlClash 的「工具 → 请求 → 连接」。中图里同一个域名出现了两次，按访问时间找刚建立的那条。
3. **顺着时间线往下看。** 点开记录，选「时间线」。右图里，这条连接匹配了 `Match` 规则，交给「节点选择」组，最后选中了「示例线路 B」。

<p align="center">
  <a href="https://sellvpn.net/images/client-guides/flclash/android/check.webp"><img src="https://sellvpn.net/images/client-guides/flclash/android/check.webp" width="31%" alt="代理页显示节点选择组打勾的是示例线路 B"></a>
  <a href="https://sellvpn.net/images/client-guides/flclash/android/connections.webp"><img src="https://sellvpn.net/images/client-guides/flclash/android/connections.webp" width="31%" alt="连接列表里有两条 example.com 记录，按访问时间选择"></a>
  <a href="https://sellvpn.net/images/client-guides/flclash/android/route.webp"><img src="https://sellvpn.net/images/client-guides/flclash/android/route.webp" width="31%" alt="连接时间线显示 Match、节点选择和示例线路 B"></a>
</p>

**再看一眼左图的卡片底部。** A、B、C 都标着 `Direct`。这套演示配置用三条直连线路展示选路过程。右图能确认这次请求选中了 B，单凭它还无法判断公网出口 IP 有没有变化。

## 看到不同结果，下一步查哪里？

| 刚才那条连接显示什么 | 下一步 |
| --- | --- |
| `DIRECT` | 这次请求走了直连。核对当前模式，再看这个域名匹配了哪条规则。 |
| 「流媒体」→ A | 展开「流媒体」组，检查它选了哪条线路。只改「节点选择」可能影响不到这里。 |
| 「节点选择」→ B，网页仍报错 | 记下具体报错。在同一个浏览器里只换一条线路，再试同一网址，对照两条新记录。 |
| 找不到域名 | 关掉原标签页再打开，立即查看记录。仍然没有的话，安卓版可检查[分应用设置](https://sellvpn.net/blog/flclash-android/#apps)里是否排除了浏览器。 |

**电脑上怎么查？** [FlClash 桌面版](https://sellvpn.net/blog/flclash/#verify)从左侧「请求 → 连接」进去，同样先找目标域名，再看组名和最终线路。

下次换线，在切换前后各记一行 `域名 → 组名 → 线路`。如果两次都是「流媒体 → A」，就知道该回哪个组里检查了。

[上一篇 · 免费订阅的日期变了，昨天的链接还能用吗？](https://github.com/wudaogang1/wudaogang1/blob/main/notes/sellvpn-subscription-date.md) · [SellVPN](https://sellvpn.net/) · [返回个人主页](https://github.com/wudaogang1)
