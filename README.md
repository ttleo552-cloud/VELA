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

## 界面预览

<p align="center">
  <img src="assets/preview-home.png" alt="主页轮播" width="19%">
  <img src="assets/preview-detail.png" alt="详情与播放来源" width="19%">
  <img src="assets/preview-player.png" alt="播放加载光盘" width="19%">
  <img src="assets/preview-library.png" alt="资源库" width="19%">
  <img src="assets/preview-settings.png" alt="外观设置" width="19%">
</p>
<p align="center">主页轮播每次换批 · 详情来源卡带码率与呼吸灯 · 播放加载光盘与 logo 飞角常驻 · 资源库站源切换 · 外观里播放按钮 4 种样式</p>

## 功能一览

| 板块 | 内容 |
|---|---|
| 媒体服务器 | Emby / Jellyfin / Plex / WebDAV 多服务器接入与切换，媒体库独立分类行、继续观看、接下来看 |
| TVBox 兼容 | 配置导入（URL / 粘贴 JSON），采集站（type 0/1）分类 / 搜索 / 详情 / 选集、直链与解析播放；jar / Python 爬虫源与 drpy 类 JS 爬虫源（type 3）为实验支持，个别站点可能因缺宿主接口不可用；直播多仓解析竞速、播放器内切台；class/async 的 CatVod JS 与 Node 猫包如实标注暂不支持 |
| 双播放引擎 | 默认 ExoPlayer（FFmpeg 音频软解补齐），可切 mpv 全解码，硬解优先、软解兜底 |
| 主页与详情 | TMDB 轮播每次换批与分类横滑、骨架屏加载占位、详情海报取色融合、播放来源 A / B / C 三版卡片带码率、单集卡片、媒体信息全字段 |
| 播放手势 | 左竖滑亮度、右竖滑音量、横滑 seek、双击快退快进、长按倍速，进度条与时长同排 |
| 字幕 | 播放面板内字幕搜索，迅雷 / 射手 / 服务器三源可选，外挂字幕下载后立即加载 |
| 个性化 | 主页左上角只留服务器头像，长按服务器菜单换头像直达与编辑服务器（离歌 Emby 图标集）、播放按钮 4 种样式、设置二级页、导航液态滑动 |
| 在线升级 | 多通道检查与下载，启动与回前台自动检查，点「稍后」只延 24 小时，手动检查失败显示原因，下载校验后系统安装器覆盖升级 |

## 本版更新（0.6.18）
1. TVBox 兼容扩围：采集站（type 0/1）照常，jar 爬虫源、Python 爬虫源、drpy 类 JS 爬虫源（type 3）为实验支持，分类 / 搜索 / 详情 / 选集 / 播放走各自的脚本接口，个别站点可能因缺宿主接口不可用。
2. 直播多仓解析竞速：多个直播仓与解析线路并行竞速，先通先播，不再一条线卡住全等。
3. 切集方向修正，Python / JS 源上下集走脚本自己的播放接口，jar 源走 jar，采集站走解析，不再串路或方向反。
4. 直播切台：播放器内可上一台 / 下一台，也可开选台面板选台；直播不保存续播进度，不会自动切台。
5. 如实标注：class/async 的 CatVod JS 与 Node 猫包暂不支持，站点列表与导入时会明确标注，不再误当可用源加载报错。
6. 签名不变，可直接覆盖升级；重点试 py/js/jar 源导入与播放、py/js 上下集方向、直播多仓打开速度与切台、class/async 与 Node 源的暂不支持提示。

## 构建
./build-apk.sh（正式包，签名不变）

## GitHub 在线升级
1. 仓库 https://github.com/ttleo552-cloud/VELA 已内置，正式 APK 传到 Releases，tag 用版本号如 `v0.6.18`，附件名如 `VELA-0.6.18.apk`，只附 APK 不附源码。
2. app 启动与回前台自动多通道查最新 Release，有新版弹窗，点「稍后」只延 24 小时，设置→关于与更新可手动检查、失败显示原因；下载后走系统安装器覆盖升级（签名必须不变），首次需允许 VELA 安装未知应用。
3. 每次发 Release 同步更新本 README 的版本与更新说明。
