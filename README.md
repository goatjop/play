# 🐾 爪爪游乐场

[打开三款游戏合集](https://goatjop.github.io/play/)

[下载二维码](https://goatjop.github.io/play/qr.png) · [下载分享海报](https://goatjop.github.io/play/poster.jpg)

点击一张封面进入游戏。每次只下载选中的游戏。手机建议横屏，电脑可以用键鼠。点左上角「返回合集」可结束本局并换游戏。

| 游戏 | 玩法 | 首次下载 |
| --- | --- | --- |
| 木头人 | 绿灯按住跑，黄灯松手，红灯停 | 约 27 MB |
| 山野邮路 | 开邮车，蓄力飞过跳台，把橡果送达 | 约 36.5 MB |
| 飞漆联赛 | 参加 5V5 彩弹赛，冲到对面按铃 | 约 2.7 MB |

三款游戏均可独立游玩。请用支持 WebGL 2 和 DecompressionStream 的新版 Chrome、Edge 或 Safari。若聊天软件内置浏览器加载异常，可复制链接到系统浏览器打开。

## 托管与校验

本仓库是完整静态站点。将根目录通过 HTTPS 提供访问即可。首页内嵌封面、样式、二维码和加载程序。GitHub Pages 直接从本仓库加载选中的游戏。

资源以 stop、post、paint 开头，分别对应木头人、山野邮路、飞漆联赛。每组按文件名排序后拼接并解压 gzip 即为对应的单文件 HTML。首页在支持 Web Crypto 的环境按 SHA-256 核对各分包，下载失败时只补缺失部分。

[Three.js 许可](THREE-LICENSE.txt)
