---
title: "WordPress 插件一行代码没改，站点照样被接管：12 月这波「通知源投毒」，每个站长都该自查一次"
pubDate: 2027-01-01
description: "ExtendThemes 八个插件、Popup Maker 接连被投毒：攻击者不动 WordPress.org 上的任何文件，只改厂商服务器上的后台通知内容，管理员一打开 wp-admin 就建出隐藏管理员。扫描确认 1676 个站点中招。这篇文章讲清楚攻击链，并给出一份能今天就做完的自查清单。"
category: "博客"
image: ""
draft: false
slugId: "momo/blog-wordpress-notice-feed-supply-chain"
---

先说结论：如果你跑过 Kubio、Colibri、Mesmerize、Materialis、One Page Express 这几款主题伴侣插件，或者用过 Popup Maker，今天就去数据库里看一眼管理员表。不要只看后台。

12 月 6 日，Wordfence 披露了一起供应链攻击：插件厂商 ExtendThemes 的通知源被拿下。八个插件（Kubio AI Page Builder、Colibri、Mesmerize Companion、One Page Express Companion、Materialis Companion、SiteLeads、iConvert Email Marketer、iConvert Promoter）合计约 22.5 万安装量，Kubio 一款就 8 万以上。

一周后，12 月 13 日，Wordfence 又披露 Popup Maker 中招，手法一模一样：Core 1.17.1 到 1.24.0 受影响，1.25.0 修。攻击者 12 月 12 日注册了仿冒域名 wpopupmakerr.com，27 小时后第一个后门就被上传了。

有研究团队在 12 月 14、15 日扫了一遍公共索引，确认 1676 个 WordPress 站点被植了后门：Popup Maker 相关 1542 个，Kubio 相关 134 个。名单里有法院、市政厅、医院，23 个政府域名、36 个教育域名。

**攻击是怎么绕过所有检查的**

关键只有一句：插件在 WordPress.org 上的文件，一个字节都没被改。

这些商业插件会在后台显示促销横幅、"新功能上线"之类的通知，内容不是写在插件里，而是运行时从厂商自己的服务器拉下来的。拉下来之后直接打印进 wp-admin，没有做转义。所以攻击者只要控制那个源，就能在通知里塞任意 HTML 和 JS，让它在登录的管理员浏览器里、带着管理员权限执行。

落地后的链路是这样的：先在 30 秒内建出四个可见管理员（6 到 9 位小写随机用户名，配免费邮箱），再上传一个叫"WP Object Cache Extension"的假插件（作者署名 CachePress Team），由它建出第二个管理员——注册日期倒填到比站里所有人还早，用户名长得像 `support`、`backup`、`handler`，最后再用一个 mu-plugin 把账号从用户列表里抹掉，连用户计数都减一。密码明文存在 wp_options 里，键名像 `_wp_` 加六位十六进制加 `_hd`。

于是三道防线同时失效：文件完整性监控看不到（文件没动）；WordPress.org 新版本上线前的短暂 hold 只审 zip 里的代码；服务器日志看着也正常——所有请求都来自管理员自己的浏览器和 IP。

而且这不是孤例，是一套在复用的打法。8 月是 BdThemes（Element Pack、Prime Slider 那批 Elementor 插件），11 月是 WP Connect 后门，6 月是 ShapedPlugin。四个月里三个不同厂商，同一个入口。

**站长现在能做的四件事**

第一，别信后台。mu-plugin 会在 WordPress 内部过滤用户查询，所以 `wp user list` 也可能骗你，直接查库：

```sql
SELECT u.ID, u.user_login, u.user_email, u.user_registered
FROM wp_users u JOIN wp_usermeta m ON m.user_id = u.ID
WHERE m.meta_key = 'wp_capabilities' AND m.meta_value LIKE '%administrator%'
ORDER BY u.user_registered;
```

如果有人的注册时间早得不像话，那就是它。

第二，翻两个目录：`wp-content/plugins/wp-object-cache-ext`、`wp-content/mu-plugins/`。mu-plugins 里任何你不认识的文件都值得打开看一眼，尤其是修改时间正好等于 wp-config.php 的那个。

第三，翻访问日志找 `/wp-admin/x` 的 404 记录。注入的通知靠一张故意加载失败的图片触发，那个坏图片的请求路径就是它，而且请求来自你自己的 IP。

第四，看 wp_options 里有没有 `_wp_` 加六位十六进制加 `_hd` 这种选项名。

中招了就别只删账号：换掉所有管理员密码、终止全部会话、重新生成 wp-config.php 里的密钥与盐值，然后回滚到干净备份。只删假插件不够，后门会自己重建。

补丁状态按 2027 年 1 月 1 日 WordPress.org 目录看：Popup Maker 是 1.25.1，Kubio 3.0.1，Colibri 1.0.432，One Page Express Companion 1.6.64，SiteLeads 1.3.2，iConvert Email Marketer 1.2.2；Mesmerize Companion、Materialis Companion、iConvert Promoter 当时还处于关闭待审状态。如果某款插件还没重新开放，正确动作是停用它或屏蔽它的通知源，不是等更新。

**我的判断**

我们习惯把"从官方仓库装"当成安全背书。这次事件把这块背书的边界画得很清楚：官方审核的对象是 zip 里的代码，不是插件装好之后从厂商服务器拉回来的内容。两者之间那条缝，正好是一个管理员打开后台的瞬间。

我不觉得答案是"别用商业插件"——这话在独立博客圈说了十年也没用，谁都需要页面构建器和弹窗。更现实的路径是承认后台横幅属于不可信输入，然后接受一个不愉快的事实：装了十几个插件的小站，没有任何人替你盯这些。主机商的扫描器看文件，文件没动；厂商的营销服务器哪天被拿下，你只能指望自己不是那 1676 个数字里的一个。

所以这篇最有用的内容，大概是现在花五分钟查一遍 wp_users 和 mu-plugins。查完没东西，睡个好觉；查出东西，越早发现越省事。
