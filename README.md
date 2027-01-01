# deepwhale-org

深鲸 DeepWhale 组织主页 **[deepwhale.org](https://deepwhale.org)** 的源码仓库。这里只放这个网站本身的文件，不放其他内容。

## 内容

- `index.html` —— 单页主页，中英双语；样式、脚本、数据都在这一个文件里，不加载任何第三方资源。
- `assets/` —— 页面用到的应用图标和二维码。
- `CNAME` —— GitHub Pages 的自定义域名 `deepwhale.org`。
- `yingshi-privacy.html` —— 保留的旧地址：映视投屏隐私政策，跳转到官网对应页面。

## 修改与发版

1. 改 `index.html`。发新版时只改文件顶部的版本常量（`DESKTOP_VERSION`、`SUITE_TAG`、`SUITE_VER`、`LAWYER_VER` 等）。变量名会被发版脚本按文本匹配，不要改名。下载地址全部走官网下载通道（`https://deepwhale.org.cn/dl/<key>`，按 key 跳转到最新安装包），地址不随版本变。
   发版前用桌面端私有仓里的脚本检查链接：`node scripts/check-homepage-links.js --pages <本仓的 index.html>`。
2. 推送到 `main`，GitHub Pages 自动部署，一两分钟后生效。

## 相关

- 官网（产品与下载的权威来源）：<https://deepwhale.org.cn>
- 旧开源仓（已归档；旧版本源码与 GitHub Releases 仍在这里）：<https://github.com/feely0208/deepwhale-desktop>
