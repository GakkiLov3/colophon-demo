---
title: "让 Google 和 Bing 收录你的站：验证码、保存与提交"
published: 2026-12-20
description: "从 Google Search Console 与 Bing Webmaster Tools 拿到验证码，粘贴到 Colophon 站点设置，保存并验证。附验证码只复制 content 值、发布后验证等常见问题。"
tags: ["指南"]
cover: ""
lang: "zh_CN"
---

这篇教程讲怎么把 Colophon 做的网站提交给 Google 和 Bing。流程只有两步：先证明网站是你的（站长验证），再请搜索引擎收录。整个过程只用到两个站外工具：Google Search Console 和 Bing Webmaster Tools。不填验证码网站也能正常访问，搜索引擎也可能自行发现并收录；站长验证只是让你能在后台提交网址、查看抓取状态，并不是上线或收录的前提。

## 开始前

- 网站已经发布过，并且线上能打开（例如 `https://你的用户名.github.io/你的仓库/`）。
- 从站点概览或浏览器地址栏复制完整网址，包含开头的 `https://`。
- 验证码是公开的 `<meta>` 标签内容，不是密码，也不会泄露你的 GitHub 账号 token。
- 教程里的后台截图来自当前版本；Google 和 Bing 的界面可能更新，以你登录后看到的页面为准。

## Google：Search Console 验证

1. 打开 Google Search Console（[https://search.google.com/search-console/welcome](https://search.google.com/search-console/welcome)），用 Google 账号登录。
2. 选择「网址前缀」资源类型，把网站完整地址粘贴进去并继续。带仓库路径的 GitHub Pages 地址适合用「网址前缀」，不要选「网域」。
3. 在验证方式里选「HTML 标记」。Google 会显示一段类似下面的代码：

   ```html
   <meta name="google-site-verification" content="AbCdEf123..." />
   ```

4. **只复制 `content="…"` 引号里的那一串值**（例如 `AbCdEf123...`），不要复制整个 `<meta>` 标签，也不要把引号一起复制。
5. 回到 Colophon 工作台，打开「站点」→「搜索引擎」，把这段值粘贴到「Google 验证码」，点页面底部的「保存主题设置」。保存会触发一次构建，大约一分钟后生效。
6. 等构建成功后刷新线上网站，查看页面源代码，搜索 `google-site-verification`，确认标签里的值和你粘贴的一致。
7. 回到 Search Console 点「验证」。通过后可以在「网址检查」里输入首页或文章地址，点「请求编入索引」。搜索引擎需要时间抓取，不会立刻出现在搜索结果里。

![Google Search Console 的「验证所有权」窗口，展开「其他验证方法」里的 HTML 标记](/uploads/guide-search-console-html-tag-2026-12-20.png)

*Google Search Console 的「验证所有权」窗口：展开「其他验证方法」里的「HTML 标记」，只复制 meta 标签里 content 的值。*

## Bing：Webmaster Tools 验证

1. 打开 Bing Webmaster Tools（[https://www.bing.com/webmasters](https://www.bing.com/webmasters)），用 Microsoft 账号登录并添加网站。
2. 如果 Google 已经验证，Bing 通常提供从 Google Search Console 导入的快捷方式；也可以手动添加网址，在验证方式里选「HTML Meta 标记」。
3. Bing 会给出类似下面的一段代码：

   ```html
   <meta name="msvalidate.01" content="1234ABCD..." />
   ```

4. 同样**只复制 `content` 引号里的值**，填入 Colophon「站点」→「搜索引擎」→「Bing 验证码」，点「保存主题设置」，等待构建完成。
5. 回到 Bing Webmaster Tools 点验证。通过后可以继续提交站点地图或检查 URL。

![Bing Webmaster Tools 验证方式窗口，HTML Meta Tag 已展开并显示 msvalidate.01 meta 标签](/uploads/guide-bing-meta-tag-2026-12-20.png)

*Bing Webmaster Tools 的 HTML Meta Tag 验证方式：展开后只复制 msvalidate.01 的 meta 标签里 content 的值。*

## 为什么验证后还是搜不到？

- 先确认构建已经完成（概览里最近一次发布为成功），再打开线上网站检查 `<head>` 里是否已经有验证标签。
- 在 Colophon 保存设置不会自动通知 Search Console 或 Bing，需要回到对应后台点「验证」。
- 搜索引擎抓取和建立索引需要时间，几天到几周都正常；可以在 Search Console / Bing 里查看抓取状态。
- 如果关闭了「允许搜索引擎收录」，页面会输出 `noindex, nofollow`，搜索引擎不会收录；请确认开关保持开启。
- 把整个 `<meta>` 标签或引号一起粘进去会导致验证失败；只保留 `content` 里的值。

## 相关设置

Colophon 的「站点」→「搜索引擎」还提供：

- 「允许搜索引擎收录」：关闭后搜索引擎不再收录这个站，但已经收录的页面不会立刻消失。
- 内置的「让 Google 收录你的站」三步提示：页面里有 Search Console 的直达链接和简要步骤，可以配合本篇一起用。
