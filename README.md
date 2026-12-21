# 论文降AI工具｜AIGC文本修改与论文表达优化辅助平台

面向论文写作场景的降 AI / 降 AIGC 表达优化会员平台。提供公开的表达辅助工具入口，提交任务后按 ThinkPHP 会员本地价格计费。实际改写服务需要先在 [智检学术上游平台](https://xueshu.51hots.com) 开通会员并创建 API Key；部署后加入 QQ 群领取体验额度。

本仓库只发布 ThinkPHP 会员门户、公开工具页、Admin 后台与网关代码，不包含其他服务端源码。上游 API Key 只配置在服务器端，不提交到 GitHub。

## 界面预览

| 首页 | 降 AIGC 工具 |
| --- | --- |
| ![首页](docs/screenshots/homepage.png) | ![降 AIGC 工具](docs/screenshots/service-reduce-aigc.png) |

## 主要功能

- 降 AI / 降 AIGC 表达辅助工具页公开可浏览，任务提交需会员登录
- 改写强度选择与论文正文提交
- 会员余额、调用账单、充值订单和钱包流水
- 邀请奖励、签到、余额卡兑换
- Admin 会员、订单、套餐、服务价格与上游服务配置
- `/install` 首次安装向导和空数据库保护

## 上游服务开通

1. 访问 [智检学术上游平台](https://xueshu.51hots.com) 开通会员。
2. 在上游平台个人中心创建 API Key。
3. 将 Key 配置为 ThinkPHP 服务器端 Secret。
4. 加入 QQ 群，按群公告领取体验额度。

本项目不承诺绕过任何第三方检测；使用改写辅助后请核对研究事实、数据、术语和引用。

## 安装

要求 PHP 8.2+、Composer 2、MySQL 8，并启用 `pdo_mysql`、`mbstring`、`openssl`、`bcmath`、`curl`、`fileinfo`。

```bash
composer install
php think run -H 127.0.0.1 -p 8092
```

生产部署请将 Web document root 指向 `public/`。首次访问 `/install`，配置 MySQL 与 Admin；安装器只接受空数据库，不会覆盖已有表。

## 关键词

论文降AI、论文降AIGC、降AI工具、降AIGC工具、AI率降低、论文AIGC修改、AIGC文本修改、论文表达优化、论文修改辅助、AI文本润色、ThinkPHP 8 会员平台、论文降重、知网AIGC检测。

## QQ 交流群

![智检学术 QQ 交流群二维码](docs/qrcode_1797817518913.jpg)

## 免责声明

本项目是独立第三方软件，不代表中国知网或任何检测机构。降 AI 结果不保证影响任何检测结果，使用者应遵守学校和机构的学术规范。

## License

Apache-2.0，详见 [LICENSE.txt](LICENSE.txt)。