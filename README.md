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

## 本版更新（0.6.1）
1. 导航真磨砂玻璃：页面层（流光背景 + 各 tab）录制后在导航下模糊绘制（API 31+ RenderEffect backdrop-blur），再压半透磨砂 tint 与顶部柔光，无白描边；五 tab 同一材质，背后内容模糊透出。导航在记录层之外（兄弟节点），不会把记录层画进自身；旧设备（API 29/30）近不透明磨砂兜底。选中胶囊液态滑动、贴边、宽高不变。
2. 主页轮播：logo 与片名二选一（有 TMDB logo 只显示 logo，没有才显示片名）；标签只显示类型（最多 3 个）并居中，简介显示三行；右上角只保留切换站源，搜索 / 设置在导航里。
3. 详情页：meta 一排居中，只显示类型标签（最多 3 个）与年份 / 剧集或电影 / 时长，不显示来源标签、评分标签与已匹配标签；上滑海报逐渐高斯模糊，播放来源横排卡片、绿勾为当前所选，主播放钮与收藏 / 已看跟所选来源。
4. 详情 Emby 剧集列表：选集与详情并发先行、按条目所属服务器拉取（聚合多服务器打开也不空选集），季 / 单集详情也加载整剧选集；详情与选集请求用户状态，收藏、已看与进度以服务器真值为准。
5. 主页：每媒体库独立分类行，查看全部直接进分类内容页（文件夹原地进出，不跳资源库）；启动直达上次站源主页，首帧骨架不闪空；服务器行拉取失败静默保留旧数据，主页不显示原始报错。
6. 资源库只保留已保存服务器与添加资源协议（Emby / Jellyfin / Plex / WebDAV / TVBox）；TVBox 切换后自动加载到主页。下载功能已去掉，旧记录与文件首启清理。
7. 播放：双引擎纯图标控件，进度条与时长同排；左竖滑亮度、右竖滑音量、横滑 seek、双击快退快进、长按倍速；PiP 浮窗继续播放不暂停。
8. 其余：设置二级页、服务器头像可换（离歌 Emby 图标集）、在线升级校验后覆盖安装，签名不变。

## 构建
./build-apk.sh（正式包，签名不变）

## GitHub 在线升级
1. 仓库 https://github.com/ttleo552-cloud/VELA 已内置，正式 APK 传到 Releases，tag 用版本号如 `v0.6.1`，附件名如 `VELA-0.6.1.apk`，只附 APK 不附源码。
2. app 启动自动查最新 Release，有新版弹窗，设置→关于与更新可手动检查；下载后走系统安装器覆盖升级（签名必须不变），首次需允许 VELA 安装未知应用。
3. 每次发 Release 同步更新本 README 的版本与更新说明。
