# 概览

UCloud SES 提供通知、验证和营销邮件发送服务，支持控制台、API 和 SMTP 接入，并提供发送统计和投递结果查询。

## 开始使用

1. [配置发信](/ses/quickstart/5001)：完成[发信域名认证](/ses/domain/6003)，创建[发信地址](/ses/guide/config/7003)和[邮件模板](/ses/guide/config/7005)。
2. [发送测试邮件](/ses/quickstart/5003)：通过控制台、API 或 SMTP 发送第一封测试邮件。
3. [配置 Webhook 回调](/ses/webhook/8201)：接收投递事件，并结合[投递回应](/ses/guide/7203)确认最终状态。

## 选择接入方式

| 接入方式 | 适合场景 | 从这里开始 |
| --- | --- | --- |
| 控制台 | 手动发送、测试和小批量群发，无需编码 | [普通发送](/ses/guide/send/7101) / [批量发送](/ses/guide/send/7105) |
| API | 业务系统按事件自动触发发送 | [邮件推送 API 简介](https://docs.ucloud.cn/api/ses-api/README) |
| SMTP | 已有系统、CRM 或邮件客户端支持标准 SMTP 协议 | [SMTP 发信指南](/ses/smtp/8001) |
| Webhook | 业务系统接收投递、打开、点击、退订等事件 | [Webhook 回调](/ses/webhook/8201) |

## 发送结果与费用

- [数据统计](/ses/guide/7201)：查看请求量、成功量、失败量等指标趋势。
- [投递回应](/ses/guide/7203)：排查单封邮件的投递状态和失败原因。
- [计费规则](/ses/guide/billing/7301)：了解计费口径和发送要求。
- [计费与资源包](/ses/guide/billing/7309)：查看资源包、抵扣顺序和账单相关问答。

## 高频问题

- [DNS 已配置，为什么仍未验证通过？](/ses/faq/9001)
- [可以一开始就发送大量邮件吗？](/ses/faq/9001)
- [请求提交成功，是否等于投递成功？](/ses/faq/9003)
- [对方服务器已接收，为什么用户仍没看到邮件？](/ses/faq/9007)
- [资源包用尽或到期后，是否自动转为按量后付费？](/ses/guide/billing/7309)

其他问题请查看[常见问题](/ses/faq/9001)及[计费与资源包](/ses/guide/billing/7309)。
