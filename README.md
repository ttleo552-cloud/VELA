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

## 本版更新（0.5.9）
1. 导航恢复磨砂不透明：各 tab 统一全不透明磨砂胶囊（深紫 / 浅紫粉磨砂底 + 顶部柔光），不再是半透明 tint 看着像透明；去掉「磨砂导航透一点」开关，首页 / 搜索 / 资源库 / 统计 / 设置完全一致，选中胶囊液态滑动与宽高不变。
2. 详情页 meta 合并为一排：来源标签、评分标签（只出现一次）、年份 / 剧集或电影 / 时长 / 类型一排显示，去掉集数与文字里重复的评分。导航改统一磨砂后，整页 backdrop 录制与液态玻璃折射代码一并去掉，不再白耗性能，各 tab 导航观感不变。
3. 主页轮播 logo 与片名二选一：有 TMDB logo 只显示 logo，没有才显示片名，不再叠加；去掉第几集，年份、剧集 / 电影、TMDB 类型标签合并为一排胶囊，详情页 meta 同口径。各 tab 导航统一磨砂材质，不再随页面背景变灰/变样。
4. 主页「部分服务器连接失败」提示彻底去掉：任一服务器某个行拉取失败只保留旧数据、静默跳过，原始服务器报错不再上屏；「接下来看」对要求 SeriesId 的服务器自动改逐剧查询，仍失败则该行不出，不影响主页其他内容。Emby 主页轮播恢复 TMDB logo（按条目 TMDB 编号或片名年份精确匹配拉取，不拿服务器本地编号乱查，匹配不到显示剧名文字）。导航更高更窄；玻璃修复：导航去掉双重染色、折射更透，设置等页卡片改真半透磨砂，不再实色。启动直接进上次站源主页（TMDB / 服务器 / TVBox 记住），首帧骨架屏加载，不闪空、不闪错主页。
5. 导航窄一点、去掉白色描边、玻璃更透；主页轮播 logo 下类型胶囊、简介引文、TMDB 评分 · 类型 · 年份与指示点。
6. 资源库只保留已保存服务器与添加资源协议（Emby / Jellyfin / Plex / WebDAV / TVBox），不再放收藏等入口；主页左上显示当前站源信息，右上切换站源 / 搜索 / 设置，TVBox 切换后自动加载到主页。
7. 播放来源横排卡片、选中绿勾真选中，主播放钮与收藏 / 已看都跟所选来源；详情上滑海报逐渐高斯模糊，海报卡片底部只显片名与年份居中。
8. 查看全部直接进分类全部内容页，文件夹 / 合集原地进出，不跳资源库；SeriesId 原始报错去掉并修根源。
9. PiP 浮窗继续播放不暂停，不支持画中画时如实提示且后台暂停不被卡死。
10. 下载功能去掉，旧下载记录与文件首启清理且不再复活。
11. 详情与选集明确请求用户状态：Emby / Jellyfin 详情与选集接口（含回退查询）都带 EnableUserData=true，收藏、已看与观看进度以服务器真值为准。
12. 其余同上版：TVBox / CatVod 兼容、每媒体库独立分类行、双引擎手势、进度条与时长同排、设置二级页、服务器头像可换。

## 构建
./build-apk.sh（正式包，签名不变）

## GitHub 在线升级
1. 仓库 https://github.com/ttleo552-cloud/VELA 已内置，正式 APK 传到 Releases，tag 用版本号如 `v0.5.9`，附件名如 `VELA-0.5.9.apk`，只附 APK 不附源码。
2. app 启动自动查最新 Release，有新版弹窗，设置→关于与更新可手动检查；下载后走系统安装器覆盖升级（签名必须不变），首次需允许 VELA 安装未知应用。
3. 每次发 Release 同步更新本 README 的版本与更新说明。
