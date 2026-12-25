# 壁境 WALLSPACE（Android MVP）

这是一个原生 Android Java 项目骨架，包含：
- 深色简洁壁纸浏览界面、9:16 / 4:3 筛选、动漫/生活/风景/建筑/豪车/美食/卡通分类
- 收藏（当前运行期间）
- 示例图片保存到系统相册 Pictures/WALLSPACE
- 背景板预览、随机/顺序切换、15/30/60 秒自动切换

## 重要说明
当前版本是可继续编译的 MVP 原型，不是最终商业版：
- 内置的是渐变演示素材，不是真实 4K 图片或视频壁纸。
- 收藏目前保存在内存中，关闭应用后不会持久保存。
- 背景板目前是应用内全屏展示页；尚未实现锁屏/桌面 Live Wallpaper 服务、息屏常亮控制和视频解码。
- 尚未配置线上壁纸 CDN、内容管理后台、版权审核与动态资源上传。

## 构建 APK
需要安装 JDK 17、Android SDK（API 35）和 Gradle 8.9+。
在本目录运行：
```bash
gradle assembleDebug
```
APK 输出位置：
`app/build/outputs/apk/debug/app-debug.apk`

建议下一阶段完成：Room 持久化收藏、真实 4K 图片/MP4/WebM 壁纸资源接口、沉浸式全屏背景板、前台服务与屏幕常亮选项、后台管理。
