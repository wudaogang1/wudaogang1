# Clash Verge 订阅更新失败，为什么旧节点还能用？

昨晚导入的订阅，今天点「更新」，日志里冒出一句「直接更新失败」。再用昨天选的节点试了一次，还是能连上。那这次更新到底成功了吗？

**连接节点用的是电脑里已有的配置，更新订阅则要去订阅地址取回新配置。** 即使这次没下载成功，Clash Verge Rev 也能沿用上次保存的配置。只要旧节点还接受连接，你就可能继续用它。

先保留原来的订阅卡片。要确认这次更新的结果，得看客户端最后一次尝试。

## 同一句「直接更新失败」，两种结果

在电脑上打开「订阅」，右键出错的卡片，点一次「更新」，记下时间。如果弹窗没说清原因，从「设置 → Verge 高级设置 → 日志目录」打开应用日志，按时间找同一次操作里带有 `[订阅更新]` 的记录。

下面两段是根据 [Clash Verge Rev v2.5.10 的更新代码](https://github.com/clash-verge-rev/clash-verge-rev/blob/v2.5.10/src-tauri/src/feat/profile.rs#L129-L199)简写的示例。

**第一种，重试成功**

```text
[订阅更新] 直接更新失败，尝试使用 Clash 代理更新
[订阅更新] 使用 Clash 代理更新订阅配置成功
```

只截第一行，就漏掉了第二次尝试的结果。客户端已经取到配置，再回到卡片确认是否更新成功。即使更新成功，节点数量也可能和昨天一样。

**第二种，最后一次尝试返回 403**

```text
[订阅更新] 直接更新失败，尝试使用 Clash 代理更新
[订阅更新] Clash 代理更新失败，尝试使用系统代理更新
[订阅更新] 系统代理更新失败，403 Forbidden，所有重试均已失败
```

这次没有拿到新配置。服务器拒绝了最后一次请求，**单凭 403 判断不了套餐是否到期。**

## 最后一条错误该怎么查？

| 最后看到的提示 | 先做一次核对 |
| --- | --- |
| `401` 或 `403` | 打开原卡片的「编辑信息」，私下对照后台当前订单的订阅链接，确认没有复制成登录页地址。 |
| `timeout` 或「超时」 | 保持同一张卡片和同一个更新选项，只把电脑从 Wi-Fi 切到手机热点，记下两次结果。 |
| `invalid yaml` | 客户端收到了内容，但没能按配置文件解析。回后台核对选的是 Clash 或 Mihomo 格式。 |

如果弹窗只写了 `failed to fetch remote profile`，回到同一时间的日志里找具体报错。按上表核对后仍然失败，可以跟着 [SellVPN 的 Clash Verge 订阅排错教程](https://sellvpn.net/blog/clash-verge/?utm_source=github&utm_medium=referral&utm_campaign=verge_update&utm_content=article#subscription-update-failed)继续查账户权限、网络超时或配置格式。

## 发给客服的六行记录

复制下面这段，没测过的项目填「未测」。**只摘录状态码或错误关键词，别把订阅链接、二维码、完整日志或配置文件贴出来。**

```text
系统和客户端版本　____
操作时间和时区　____
执行的操作　原订阅卡片 → 更新
最终报错　____
旧节点能否建立新连接　____
同一张卡片的更新结果　Wi-Fi ____ ／ 手机热点 ____
```

比如「家里 Wi-Fi 更新超时，换手机热点后同一张卡更新成功，旧节点两边都能连」。有了这句话，接下来就可以先查家里这条网络访问订阅地址时遇到了什么问题。

[上一篇 · FlClash 换线后，网页走了哪条线路？](https://github.com/wudaogang1/wudaogang1/blob/main/notes/flclash-connection-check.md) · [SellVPN](https://sellvpn.net/?utm_source=github&utm_medium=referral&utm_campaign=verge_update&utm_content=article_footer) · [返回个人主页](https://github.com/wudaogang1)
