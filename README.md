# vivo WATCH GT 2 自制表盘

四款原创 BlueOS 表盘工程源码，已在 vivo WATCH GT 2（BlueOS 3.0，432×514）真机验证。

爱发电主页：https://www.afdian.com/a/ty7scorpio

v1.0.0：真机验证版。
- 表盘可正常进入系统表盘切换列表，选择器显示预览图
- 息屏显示（AOD）：`onScreenAod/onScreenOn/onScreenOff` 生命周期 + `@system.event` 订阅 `usual.event.SCREEN_AOD/SCREEN_ON/SCREEN_OFF`，息屏时切黑底暗字简化层并停定时器
- 步数：`@blueos.health.health` 统计接口 + `@service.health` `getTodaySteps` 双路回退取较大值
- 电量三重回退（`@blueos.hardware.battery` 同步/异步 + `@system.battery`），兼容 0-1 与 0-100 刻度
- 心率：`getRecentSamples` + `subscribeSample` 实时订阅
- 宠物猫点按切猫、像素打工人点屏喝咖啡

v1.0.6（历史）：manifest 按官方表盘拆包结构重写（system.watchface 等 16 项 feature 声明、9 位表盘 id、watchface 目录结构），解决安装被识别为应用、不进表盘切换列表的问题。

## 真机踩坑记录（重要）

1. **签名**：`bot release` 的 release 签名包**不会进表盘切换列表**；`bot build` 的 debug 签名包可以。自用请用 `bot build`。
2. **选择器预览**：系统读取 rpk 根目录的 `preview.vug`（vugfactor 从 png 转换，`bot release` 触发转换但不打入 rpk），需要构建后手工把 `build/watch-square/assets/preview.vug` 注入 rpk 根目录，`preview.png` 不被识别。
3. **卸载/安装后表盘列表不刷新**：重启手表即可恢复。
4. **图片必须静态引用**：动态拼接 src 编译期无法静态分析，图片不显示。
