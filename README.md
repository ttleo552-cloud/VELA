<p align="center"><img src="assets/banner.png" alt="VELA" width="100%"></p>

<h1 align="center">VELA</h1>
<p align="center">安卓 Emby / Jellyfin / Plex / WebDAV + TVBox 播放器 · 双引擎 · 高颜值海报主页</p>
<p align="center">
  <a href="https://github.com/ttleo552-cloud/VELA/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/ttleo552-cloud/VELA?style=for-the-badge&color=7c3aed"></a>
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Android-3ddc84?style=for-the-badge&logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7f52ff?style=for-the-badge&logo=kotlin&logoColor=white">
  <img alt="Engines" src="https://img.shields.io/badge/ExoPlayer%20%2B%20mpv-双引擎-ec4899?style=for-the-badge">
</p>
<p align="center"><a href="https://github.com/ttleo552-cloud/VELA/releases/latest"><b>⬇ 下载最新正式版 APK</b></a></p>

<p align="center"><img src="assets/features.png" alt="VELA 功能" width="100%"></p>

## 功能一览

| 板块 | 内容 |
|---|---|
| 媒体服务器 | Emby / Jellyfin / Plex / WebDAV 多服务器接入与切换，媒体库独立分类行、继续观看、接下来看 |
| TVBox 兼容 | 配置导入（URL / 粘贴 JSON），采集站（type 0/1）分类 / 搜索 / 详情 / 选集、直链与解析播放；jar 爬虫源（type 3）为实验支持，个别站点可能因缺宿主接口不可用；JS 爬虫与 type 4 如实标注暂不支持 |
| 双播放引擎 | 默认 ExoPlayer（FFmpeg 音频软解补齐），可切 mpv 全解码，硬解优先、软解兜底 |
| 主页与详情 | TMDB 轮播与分类横滑、详情海报取色融合、播放来源卡、单集卡片、媒体信息全字段 |
| 播放手势 | 左竖滑亮度、右竖滑音量、横滑 seek、双击快退快进、长按倍速，进度条与时长同排 |
| 个性化 | 服务器头像可换（离歌 Emby 图标集）、设置二级页、导航液态滑动 |
| 在线升级 | 启动自动检查最新 Release，下载校验后系统安装器覆盖升级 |

## 本版更新（0.6.7）
1. TVBox 已解析的无后缀直链直接播放：爬虫/解析接口返回的播放地址常是无 .m3u8/.mp4 后缀的 CDN 地址，此前点播后又被当作剧集页面地址二次解析、解析失败就播不了；现已解析地址带标记直接进播放器，未解析的无后缀地址仍走解析，上下集懒解析后同样直接播。
2. TVBox type 3 siteKey 注入补影子字段：个别爬虫类自己重声明 siteKey 字段遮蔽宿主基类字段，只调基类 setter 写不到它读的那个字段；现注入时 setter 与类层级上每一处 siteKey 字段都写，init 前完成。
3. TVBox type 3 宿主接口按真实 jar 静态核对补齐（未运行验证）：下载真实第三方 custom_spider.jar 做 dex 静态核对（53 个爬虫类），补上此前缺失的 SpiderDebug 日志类与 Spider.client()/safeDns()；依赖本地代理/脚本引擎/二维码等宿主接口的个别爬虫站点仍可能不可用，界面与说明统一标注 type 3 为实验支持。真实 jar 的浏览/搜索/详情/播放需真机验证，沙盒只做过接口静态核对、没有运行过该 jar。
4. 其余同 0.6.6：字幕搜索按所属服务器、站源菜单可滚动、搜索只留记录且不重置、搜索直达详情、标签纯文字与评分平台标签、资源库两列长按菜单、服务器主页轮播标签简介、详情单集卡片与剧名标题、导航真磨砂玻璃、双引擎纯图标控件与手势、PiP 继续播放、在线升级校验覆盖安装，签名不变。

## 构建
./build-apk.sh（正式包，签名不变）

## GitHub 在线升级
1. 仓库 https://github.com/ttleo552-cloud/VELA 已内置，正式 APK 传到 Releases，tag 用版本号如 `v0.6.7`，附件名如 `VELA-0.6.7.apk`，只附 APK 不附源码。
2. app 启动自动查最新 Release，有新版弹窗，设置→关于与更新可手动检查；下载后走系统安装器覆盖升级（签名必须不变），首次需允许 VELA 安装未知应用。
3. 每次发 Release 同步更新本 README 的版本与更新说明。
