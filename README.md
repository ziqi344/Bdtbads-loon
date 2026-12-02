# 百度贴吧 Loon 插件

根据 iOS 百度贴吧抓包整理的初始 Loon 插件配置。

## 使用

在 Loon 中添加远程插件：

```text
https://raw.githubusercontent.com/ziqi344/Bdtbads-loon/main/plugin.conf
```

## 当前规则与限制

抓包中可确认的广告相关地址只有 `http://tiebac.baidu.com/c/s/adLog`。这是广告日志上报请求，不是广告内容或广告卡片接口；插件目前只用 `reject-200` 屏蔽该上报，不能据此保证贴吧页面去广告。

抓包中的 `union-httpdns.gslb.yy.com` 是 DNS 查询服务，不是广告请求；插件不拦截它，以免影响应用网络功能。头像图片、即时消息 WebSocket 和普通交互接口也不应按广告处理。

如需实现真正的广告隐藏，请补充广告出现时的 HAR，重点保留广告卡片对应的页面/API 请求与响应体，并先删除所有 Cookie、`BDUSS`、用户令牌、设备标识及签名参数。已经公开的 `BDUSS` 建议退出账号并重新登录以使旧会话失效。
