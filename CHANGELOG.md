## [1.0.0]
- First public release. initial commit 


## [1.0.2]
- 更新iOS对接方式

## [1.0.3]
- 更新banner和信息流调用，增加高度入参(iOS需要传)

## [1.0.5]
- 更新iOS原生SDK版本号

## [1.0.6]
- 修改适配器代码

## [1.0.7]
- 适配banner、原生信息流广告
- 对接文档优化

## [1.0.8]
- 延迟测量安卓信息流高度，避免高度测量错误

## [1.1.0]
- 修复安卓信息流概率白屏问题

## [1.1.1]
- 更新Android原生SDK版本

## [1.1.2]
- 更新iOS原生SDK版本

## [1.1.3]
- 更新安卓原生SDK版本
## [1.1.31]
- 移除gromoresdk

## [1.1.32]
- 移除oaid

## [1.1.33]
- 移除oaid、gromore


## [1.1.35]
- 更新广告SDK正常版本

## [1.1.36]
- 支持快手短视频

## [1.1.38]
- 安卓广告SDK更新6555版本
- iOS广告类型增加adType

## [1.1.39]
- 更新安卓原生SDK及全部第三方ADN适配器版本（ad-openset-sdk 6.5.9.2，取自官方文档）
- 新增华为广告适配器（ad-huawei-adapter），移除京东适配器
- 新增 Android 原生隐私合规配置支持（OSETPrivacyConfig / OSETCustomController）
- 初始化支持传入 userId
- initAd 返回 InitAdResult（success / code / msg）
- 移除短视频内容模块（SDK 6.5.9.x 基础包已不再包含 com.kc.openset.video）
- 文档补充隐私合规、资源压缩 keep.xml、华为渠道说明
- 修复：补充华为 Maven 仓库，否则 ad-huawei-adapter 的 ads-lite 依赖无法解析
- 修复：显式声明插件 ndkVersion，避免回落到 AGP 默认 NDK 版本而强制接入方升级 NDK
- 修复：移除与 SDK manifest 重复声明的 OSETWebViewActivity，解决 manifest 合并冲突
- 修复：example 的 Dart SDK 约束放宽为 ^3.5.0，可用 Flutter 3.24.x 正常运行

## [1.1.40]
- 安卓原生SDK升级至 6.6.0.0（取自官方对接文档），第三方 ADN 适配器同步升级：
  - 百度 9.460.1、GroMore 7.8.1.4.1、SigMob 4.25.84.1、快手 5.9.10.1.1、广点通 4.710.1580.1、海量 3.482.14.448.2
  - 倍孜 5.5.0.2.6、Tanx 3.7.37.4、章鱼 2.6.8.11.1、华为 13.4.90.300.1 版本不变
- 移除 Android 端全屏视频实现（6.6.0.0 基础包已不再包含 com.kc.openset.ad.full）：
  `showFullscreenVideoAd` 调用后回调 `onAdFailed`，Dart 侧 `OSETFullVideoAdLoader` 保留，iOS 全屏视频不受影响

## [1.1.44]
- 安卓基础包升级至定制包 `com.shenshi:ad-openset-sdk:6.6.1.3-abcnlmw`（内核 6.6.1.3），内置渠道：
  泛为、旺脉、章鱼、趣盟(海量)、倍业、推易
- 新增 `com.squareup.okhttp3:okhttp:4.12.0` 依赖：内置旺脉渠道依赖 okhttp，
  缺失会报 `NoClassDefFoundError: okhttp3/OkHttpClient$Builder` 导致旺脉广告加载失败
- 渠道范围调整：移除 倍孜、Tanx、华为 三个适配器；海量、章鱼改由基础包内置提供，不再单独引入适配器
- 有道适配器保持 `com.shenshi:ad-youdao-adapter:4.4.9.3`

## [1.1.43]
- 安卓基础包改为 `com.shenshi:ad-openset-sdk:6.6.1.0-mw`：内置渠道仅保留 推易(ty)，不再内置 倍业(by)
  - 章鱼仍由 `ad-zhangyu-adapter` 提供、有道由 `ad-youdao-adapter:4.4.9.3` 提供，不受影响
  - 基础包内 `BuildConfig` 版本名仍为 `6.6.1.0`，后缀只体现在 maven 坐标与内置包组合上

## [1.1.42]
- 安卓基础包改为定制包 `com.shenshi:ad-openset-sdk:6.6.1.0-nmw`：内置渠道为 倍业(by) + 推易(ty)（原通用包内置的是泛为+章鱼）
  - 章鱼渠道仍由 `ad-zhangyu-adapter` 提供，不受影响；泛为内置渠道在定制包中不再包含
  - 基础包内的 `BuildConfig` 版本名仍为 `6.6.1.0`，后缀只体现在 maven 坐标与内置包组合上

## [1.1.41]
- 安卓原生SDK升级至 6.6.1.0（maven 已发布版本），适配器同步：
  - 新增有道渠道 `com.shenshi:ad-youdao-adapter:4.4.9.3`
  - 海量升级至 3.483.10.449.1
  - 百度 9.460.1、GroMore 7.8.1.4.1、SigMob 4.25.84.1、快手 5.9.10.1.1、广点通 4.710.1580.1、
    倍孜 5.5.0.2.6、Tanx 3.7.37.4、章鱼 2.6.8.11.1、华为 13.4.90.300.1 不变
- 隐私合规配置补充 GAID 独立开关 `canUseGaid`（原生 SDK 6.6.0.0 起 GAID 从 OAID 开关中拆出，单独控制）
- `debug: true` 时输出原生 SDK 对隐私开关的每次查询（TAG：`adset_plugin`），便于接入方自检配置是否真正生效
- 6.6.1.0 已修复 6.6.0.x 发布包缺少 `com.kc.openset.util.OSETHttpBounds` 导致的 `NoClassDefFoundError`
