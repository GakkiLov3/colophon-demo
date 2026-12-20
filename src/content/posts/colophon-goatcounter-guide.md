---
title: "用 GoatCounter 看访问统计：站点代码、只读 key 与隐私"
published: 2026-12-20
description: "从注册 GoatCounter、找到站点代码，到创建只读 API key、在 Colophon 里显示阅读数；附代码与 key 的区别、隐私说明和常见问题。"
tags: ["指南"]
cover: ""
lang: "zh_CN"
---

这篇教程讲怎么给 Colophon 网站接入 GoatCounter 访问统计。访问数据保存在你自己的 GoatCounter 账号里，Colophon 不代持，也不经过我们的服务器；不接统计网站也能正常运行。

## 开始前：两个不同的东西

Colophon「站点」→「访问」里有两个容易混淆的输入：

- **GoatCounter 站点代码**：你在 GoatCounter 注册时选的短名字，也就是 `https://<代码>.goatcounter.com` 里的 `<代码>`，例如 `your-site`。它会保存到站点仓库设置中，用来决定统计脚本向哪个 GoatCounter 账号发送页面访问。
- **只读 API key**：用来让 Colophon 工作台读取统计数字的令牌。它**只保存在当前浏览器标签页的 sessionStorage**，不会写进 GitHub 仓库；刷新页面后仍会保留，关闭标签页后需要重新填写。

## 第一步：注册 GoatCounter 并拿到站点代码

1. 打开 [https://www.goatcounter.com/](https://www.goatcounter.com/)，注册账号并创建一个站点。
2. 注册时填写的站点代码（Site code / subdomain）就是你的统计子域名前缀。例如填 `your-site`，后台地址就是 `https://your-site.goatcounter.com`。
3. 登录后台，确认能看到统计面板。记下这个代码：不要带 `https://`，不要带 `.goatcounter.com`，只需要中间的短名字。

## 第二步：在 Colophon 填站点代码并发布

1. 打开 Colophon 工作台「站点」→「访问」。
2. 把代码填入「GoatCounter 站点代码」，例如 `your-site`。
3. 按需要打开或关闭「在文章页显示阅读数」。关闭时文章底部不显示阅读数，后台统计仍然可用。
4. 点页面底部「保存主题设置」，等待约一分钟构建完成并上线。
5. 打开你的线上网站首页或任意文章，确认页面已经加载 GoatCounter 统计脚本。主题会自动加上脚本，不需要你手写 `<script>`；可以打开浏览器开发者工具的 Network 面板，访问页面后查看是否向 `https://<代码>.goatcounter.com/count` 发送请求。
6. 回到 GoatCounter 后台刷新，应该能看到这次访问记录。刚接入时数字为 0 或很少是正常的。

## 第三步：生成只读 API key 并在工作台查看报表

1. 在 GoatCounter 后台打开「设置 → API」（Settings → API）。
2. 创建一个只读权限的 API token / key，复制生成的值。只读权限足够读取统计数字，不需要写权限。
3. 回到 Colophon「站点」→「访问」，把 key 粘贴到「只读 API key（只存在这台电脑的这个标签页）」。
4. 点「记住到本标签页」，看到「已记住」提示。需要清除时点「忘记」；刷新页面后 key 仍在，关闭标签页后会消失，需要重新粘贴。
5. 填好站点代码和 key 后，概览页的访问面板会读取并显示今天、7 天和总计数据；也可以点「打开完整报表 ↗」直接去 GoatCounter 后台看详细来源和页面排行。
6. 如果阅读数开关已打开，文章页底部会在构建上线后显示阅读次数；刚发布的文章数据可能还没回来。

## 隐私与数据边界

- 访客数据保存在你自己的 GoatCounter 账号；Colophon 不代理统计请求，也不保存任何访客数据。
- 只读 API key 只存在当前标签页的 sessionStorage，不会进入站点仓库或发布提交；不要把它贴到文章、截图或公开 issue 里。
- 不填 GoatCounter 站点代码或不填 key 都不影响网站访问与发布；统计只是可选增强。
- GoatCounter 的注册方式、套餐和界面文案可能调整，以你登录后看到的页面为准；官方帮助在 [https://www.goatcounter.com/help/](https://www.goatcounter.com/help/)，API 说明在 [https://www.goatcounter.com/help/api](https://www.goatcounter.com/help/api)。

## 常见问题

- **代码填了没数据？** 确认已经保存并完成构建，访问的是线上网站而不是本地预览，并且访问后刷新 GoatCounter 后台；同一访客短时间内的重复访问可能被去重或过滤。
- **key 填了概览还是提示空？** 确认 key 是只读权限、没有多余空格，并且站点代码与 GoatCounter 子域名完全一致；如果点过「忘记」或关闭过标签页，重新粘贴并点「记住到本标签页」。
- **换了浏览器或电脑？** 只读 key 不会跨设备同步，重新生成或粘贴即可；站点代码保存在仓库设置里，不受影响。
