# 手机快传 0.2.2.2（Bata版）

当前测试版本，非稳定版。Windows 与 Android 安装包在 GitHub Releases 的 `v0.2.2.2`。

## 本版重点

- 电脑端设置页重排：「存储与删除」移到右栏，版本更新记录独立为全宽双栏卡片，左右两列高度接近。
- 手机端历史记录页：50px 全宽 iOS 18 液态玻璃导航，半透白基底 + 20px 背景模糊 + 1px 底边高光，左右 16px 安全边距。
- 手机端「前往 GitHub」「下载并安装 APK」不再初始置灰；无检查结果时自动先检查，再打开链接或下载。
- 四段版本比较，适配 0.2.2.2；服务端用 `latest_display` 给新客户端显示 0.2 编号，给旧 2.x 客户端返回兼容的 `2.2.2`。
- 所有历史版本统一标记（Bata版），旧 1.x → 0.1.x.x，旧 2.x → 0.2.x.x。

## 下载

- `ShouJiKuaiChuan_v0.2.2.2_win64.zip`
- `ShouJiKuaiChuan_Android_v0.2.2.2.apk`（versionName 0.2.2.2 / versionCode 17）

## SHA-256

- Windows zip：`BBB37A95470A3104EEF6F0F8FF67032B396BD0927BAA595B322223C4CF6ECD47`
- Android APK：`20487085F97570F6C0FD90679F34D3792853880F2A0AC6054795EB0DC12C018E`

## 升级

Windows 解压覆盖，保留 `config.json`、`.auth_secret`、`cert/`、`logs/` 和备份目录。Android 覆盖安装即可，versionCode 17 可直接覆盖 2.2.1（versionCode 16）。


