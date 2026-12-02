# 百度贴吧去广告 · Loon

面向 iOS Loon 的百度贴吧去广告配置。

## 使用方法

将下面地址保存为远程插件：

```
https://raw.githubusercontent.com/ziqi344/Bdtbads-loon/main/plugin.conf
```

或在 Loon 中手动添加本仓库的 [插件配置](./plugin.conf)。

## 内容

- 屏蔽首页、信息流及部分推广常见广告域名
- 屏蔽百度贴吧广告埋点请求 `adLog` 和广告日志接口
- 提供贴吧广告响应重写脚本入口，后续可根据抓包数据持续完善

## 注意

抓包使用的是 HTTP 明文协议；请勿公开分享其中的 `BDUSS`、Cookie、用户令牌、设备标识或广告参数。
