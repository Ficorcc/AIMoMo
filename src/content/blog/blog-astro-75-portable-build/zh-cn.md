---
title: "Astro 7.5 把构建产物变成能搬的东西：CI 在哪台机器上跑，不该决定你的网站能不能起来"
pubDate: 2026-12-18
description: "12 月 10 日 Astro 7.5 发布，这次没有新语法，改的全是运维侧的老毛病：dist/ 终于可以搬到别的目录和机器上直接跑，新增 Rust 版图片服务 @astrojs/image-napi，server islands 的路径前缀可以自定义，还给了大站两个实验性 content collection 能力。"
category: "博客"
image: ""
draft: false
slugId: "momo/blog-astro-75-portable-build"
---

12 月 10 日，Astro 7.5 发布。第二天 7.5.1 就跟上，修了 `--root` 用相对路径时 `astro dev --background` / `preview --background` 起不来的问题，另外还顺手处理了 `astro add` 拉 Cloudflare 新 beta 集成的脚手架问题。

这次更新没有一条能发朋友圈的功能。但我认为它比很多"大版本"更值得写，因为它解决的是那种会让你凌晨两点抓着头发的问题。

## 一、构建产物终于可以搬了

先说最实在的这条：Portable Build Output。

以前 Astro 生成的 server 代码里，找预渲染页面和静态资源用的是**构建机上的绝对路径**。所以 `dist/` 一旦挪到别的目录、别的机器，服务器就会跑到老路径去找文件，找不到，页面 404 或者资源挂掉。

7.5 改成相对 server entrypoint 解析路径。带来的直接好处有两层：

- 你可以在 CI 里构建，把 `dist/` 拷到任意目录或另一台机器上直接部署，不用重建；
- CI 的 checkout 路径变化时，缓存的构建结果可以继续复用。

如果你用的是 Node adapter 的 standalone 模式，部署时把 `dist/` 和运行依赖的 `node_modules/` 放在一起，然后 `node dist/server/entry.mjs` 起服务就行。

我认为这条的价值不在"省一次构建"，在**回滚**。以前你想把线上退回到上周那个版本，如果源码或依赖已经变了，就得重新构建一次"上周的代码"，还未必构建得一样。现在构建产物本身可以存档，回滚就是换一个目录的事。独立博客没有 SRE 团队，这种"能被搬走、能被存住"的东西，比多一个动画 API 重要得多。

## 二、Rust 版图片服务：@astrojs/image-napi

7.5 新增了 `@astrojs/image-napi`，底层是 `@napi-rs/image`，一个用 Rust 写的图片处理库。装好之后把它传给配置里的 `image.service` 就能替换掉原来的 Sharp 方案。

官方措辞很克制，说"在某些场景下性能更好"，并附了和 Sharp 的差异与限制说明。我的建议是：图片量大、构建常常卡在图片处理上的站可以试，普通博客换不换收益不明显，先别为了追新把构建链改乱。

## 三、server islands 的路径前缀可以改了

server islands 默认挂在 `/_server-islands/` 下。如果你的路由或者反向代理要求请求走某个固定路径，以前只能忍着；现在可以用 `serverIslands.routePrefix` 自定义，值必须首尾带 `/`，配置了 `base` 的话 Astro 会自动前置。

这条看着小，其实是给"静态站 + 边缘函数/自建反代"这种混搭架构成熟让路。至少你不用为了让缓存规则匹配得上，去改代理层的一堆 rewrite。

## 四、两个实验性能力，500 篇以上的博客会关心

**collectionStorageDrivers。** 默认情况下，构建期 content collections 是打包进站点、并且第一次读取时把每个集合的所有条目全塞进内存的。小站无感，但上千条目的站就是内存和体积双杀。7.5 允许把某个集合放进存储驱动，比如官方提供的 SQLite 驱动（基于 `@libsql/client`，本地 SQLite 文件和 Turso 这类远程 libSQL 都行），用到哪条读哪条。

同时，开着这个 flag 时 `getCollection()` / `getEntry()` / `getEntries()` 支持 `content: false`，只取 id 和 frontmatter，跳过 body 和渲染结果。放在 `getStaticPaths()` 里再合适不过——列路由本来只需要个 id。

**collectionMetadata。** 让运行时代码、集成和 Markdown 插件能列出项目里有哪些集合，并按 `descriptors` 这种 JSON 可序列化的描述符来识别它们，不用再硬编码集合名。配套还给了 `astro:collections:resolved` 钩子，以及 `astro:build:done` 里能拿到 `collections.metadata` 和 `collections.entries(name, { content })`。

这两条都是给主题、插件作者省事的。我自己的站已经有几百篇，看到 `content: false` 的第一反应就是"这个值得开"，但实验 flag 我会先在测试分支跑一遍再说——省下来的构建时间，不值得用一次诡异的缓存问题去换。

## 最后

把这三件事放一起看，方向很清楚：Astro 在补**运维侧**的洞。

框架之间的竞争早就过了"能不能做出来"的阶段。现在决定你三年后还愿不愿意用它的是：构建能不能搬到别的机器、产物能不能存档回滚、大站的构建会不会失控、代理和 CDN 的规则能不能对得上。7.5 全在回答这些问题。

所以我不觉得这次更新"平淡"。一个静态站框架最好的表演方式，本来就不是每年给你一个新概念，而是让你某天突然发现，那些曾经让你加班的东西，已经悄悄不痛了。

升级时记得一起升 `@astrojs/node` 和 `@astrojs/mdx`；用 standalone 模式的，部署别漏了 `node_modules`。
