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
| TVBox 兼容 | 配置导入（URL / 粘贴 JSON），采集站分类 / 搜索 / 详情 / 选集，直链与解析播放 |
| 双播放引擎 | 默认 ExoPlayer（FFmpeg 音频软解补齐），可切 mpv 全解码，硬解优先、软解兜底 |
| 主页与详情 | TMDB 轮播与分类横滑、详情海报取色融合、播放来源卡、单集卡片、媒体信息全字段 |
| 播放手势 | 左竖滑亮度、右竖滑音量、横滑 seek、双击快退快进、长按倍速，进度条与时长同排 |
| 个性化 | 服务器头像可换（离歌 Emby 图标集）、设置二级页、导航液态滑动 |
| 在线升级 | 启动自动检查最新 Release，下载校验后系统安装器覆盖升级 |

## 本版更新（0.5.1）
1. 播放进度条与时长同排在最底部（当前 | 进度条 | -剩余 / 总时长），Exo/mpv 双引擎一致；左竖滑亮度、右竖滑音量、横滑 seek、双击左右快退快进。
2. 服务器主页每个媒体库独立分类行（英文小标+大标题+海报横滑），专用查询只取电影/剧集/合集、按入库时间倒序，不再被单集占位挤空。
3. 资源库页不显示媒体库分类，关闭已打开的库后不残留海报网格。
4. TVBox/CatVod 兼容：配置导入、采集站（type 0/1）分类/搜索/详情/选集/直链与解析播放；海报与选集网格不再截断长列表；爬虫源（type 3/4）如实标注暂不支持。
5. 从播放返回 TVBox 保留站点/详情状态不重导入；TVBox 返回与播放退出都推进代际守卫，旧异步请求不再劫持播放或改状态。
6. TVBox 解析返回的多个请求头（Referer/User-Agent/Cookie 等）全部带上，Exo 与 mpv 都生效；mpv 跨源重定向只剥 Authorization，解析头保留到最终 CDN。
7. 主页 TMDB 轮播+分类横滑、详情取色融合、设置二级页、服务器头像可换（离歌图标集）。

## 构建
./build-apk.sh（正式包，签名不变）

## GitHub 在线升级
1. 仓库 https://github.com/ttleo552-cloud/VELA 已内置，正式 APK 传到 Releases，tag 用版本号如 `v0.5.1`，附件名如 `VELA-0.5.1.apk`，只附 APK 不附源码。
2. app 启动自动查最新 Release，有新版弹窗，设置→关于与更新可手动检查；下载后走系统安装器覆盖升级（签名必须不变），首次需允许 VELA 安装未知应用。
3. 每次发 Release 同步更新本 README 的版本与更新说明。
