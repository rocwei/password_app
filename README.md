<p align="center">
  <img src="assets/icon/my_app_icon.png" alt="密盾安存应用图标" width="88" height="88">
</p>

# 密盾安存

基于 Flutter 开发的本地密码管理应用，支持密码分类、随机密码生成、两步验证码、加密备份，以及 iOS 本机视频加密。

无需注册在线账号，设置主密码即可创建本地密码库。日常密码管理和验证码生成可离线使用，数据由你自行保管与备份。

[安卓下载](https://github.com/rocwei/password_app/releases/latest) · [iOS App Store（美区）](https://apps.apple.com/us/app/id6758928556) · [问题反馈](https://github.com/rocwei/password_app/issues) · [MIT License](LICENSE)

## 下载与安装

| 平台 | 获取方式 | 说明 |
| --- | --- | --- |
| Android | [GitHub Releases](https://github.com/rocwei/password_app/releases/latest) | 下载 APK 后安装；当前安装包支持 Android 7.0 及以上 |
| iOS | [App Store（美区）](https://apps.apple.com/us/app/id6758928556) | 应用名称为「密盾安存」，系统要求以商店页面为准 |

当前 Android 版本为 **1.0.5（构建号 6）**，通用安装包约 **75.3 MB**，包含 `arm64-v8a`、`armeabi-v7a` 和 `x86_64` 架构。

**[直接下载 Android 1.0.5 APK](https://github.com/rocwei/password_app/releases/download/v1.0.5/password-android-1.0.5-build6.apk)**

> 当前 GitHub APK 沿用项目的 Android Debug 密钥签名，用于直接安装测试，不是应用商店正式签名。覆盖安装要求新旧安装包签名一致；如系统提示签名不一致，请先备份密码库，再决定是否更换安装来源。

## 主要功能

| 功能 | 当前支持 |
| --- | --- |
| 密码库 | 新建、查看、编辑、删除密码条目，记录标题、用户名、密码、网址和备注 |
| 分类与搜索 | 自定义分类，在分类内搜索密码条目 |
| 密码生成器 | 生成 4–32 位随机密码，选择大小写字母、数字和特殊字符，可排除相似字符，复制或保存到密码库 |
| OTP 验证 | 手动输入密钥或扫描二维码添加 TOTP，显示倒计时并复制验证码 |
| 解锁与设置 | 主密码解锁，设备支持时可启用 Face ID 或指纹解锁，支持修改主密码 |
| 备份与恢复 | 导出、分享和导入加密的 `.passbackup` 文件，包含密码条目、分类及 OTP 令牌 |
| 文件加密 | 仅 iOS：从照片或文件导入视频，加密保存，在应用内解密播放及删除 |
| 语言与主题 | 中文、English、跟随系统语言，以及浅色和深色主题 |
| 删除本地密码库 | 在设置中发起永久删除，包含密码、分类、OTP、加密视频和相关安全存储 |

当前 OTP 使用 **6 位、30 秒周期、SHA-1 的 TOTP**。不提供云端同步、网页端或浏览器扩展。

## 开始使用

1. **创建密码库**：首次启动设置主密码，并妥善记住它。应用没有在线找回密码服务。
2. **保存密码**：在「密码库」添加分类和条目；也可以先在「生成密码」中生成随机密码，再保存到密码库。
3. **添加验证码**：进入「OTP 验证」，通过扫码或手动输入服务提供的两步验证密钥添加令牌。验证码不正确时，先检查设备时间是否准确。
4. **启用快捷解锁**：在「设置 → 安全设置」启用设备生物识别。生物识别不可用时可使用主密码解锁。
5. **创建备份**：进入「设置 → 数据管理 → 备份与恢复」，生成 `.passbackup` 文件，并通过系统分享面板保存到应用之外的位置。

跟随系统语言时，中文系统显示中文，其他系统语言显示英文；也可以在设置中手动指定语言。

## iOS 文件加密

入口位于 **设置 → 数据管理 → 文件加密**，进入时需要再次完成生物识别或主密码验证。

- 支持导入设备可播放的 `MP4`、`MOV` 和 `M4V` 视频，每次处理一个文件。
- 通过右上角「＋」选择从照片或文件导入，列表显示文件名、大小和导入时间。
- 点击文件播放；左滑或长按可发起删除，删除前需要确认。
- 导入和播放准备阶段显示进度，并支持取消。
- 视频及其名称等元数据使用独立的设备密钥加密，修改主密码不需要重新加密视频。
- 应用进入后台时停止播放，取消文件任务并使文件库验证失效，返回后需要重新验证。

> 导入只创建加密副本，**原视频仍保留在来源位置**。视频库不包含在 `.passbackup` 中，也不参与系统备份；卸载应用或丢失设备后，本功能不提供恢复或迁移能力，请保留原文件。

播放时会先解密到具有系统文件保护的临时目录，完整校验后交给系统播放器。关闭播放器或进入后台时清理临时副本，异常退出的残留文件在下次启动时清理。解密播放需要额外磁盘空间。

## 数据、隐私与备份

### 本地存储边界

| 数据 | 当前实现 |
| --- | --- |
| 密码条目的密码字段 | 使用 AES-256-CBC 加密后写入本地 SQLite 数据库 |
| 标题、用户名、网址、备注、分类等信息 | 当前以普通字段保存在本地数据库中，并非整个数据库加密 |
| OTP 令牌 | 使用 `flutter_secure_storage` 保存，由平台安全存储保护 |
| `.passbackup` 备份 | 整体加密，恢复时需要输入创建备份时使用的主密码 |
| iOS 视频及元数据 | 使用 CryptoKit AES-256-GCM 分块加密，随机密钥保存在仅限本机的 Keychain 中 |

密码库密钥由主密码和随机盐经迭代 SHA-256 计算得到，具体实现见 [encryption_helper.dart](lib/helpers/encryption_helper.dart)。启用生物识别后，解锁所需的密钥通过平台安全存储保存。请设置可靠的设备锁屏密码，并避免在越狱、Root 或不可信设备上保存重要凭据。

应用没有开发者运营的云端密码库，不会自动上传密码或视频。选择 iCloud 等云端来源文件、打开外部网站，或主动分享备份时，可能使用系统或第三方服务；这些操作与其数据保存方式由对应服务处理。

### 备份与恢复提醒

- 定期把 `.passbackup` 文件保存到设备之外。仅保留在应用缓存或临时目录中的副本，不能替代外部备份。
- 备份文件与创建备份时使用的主密码需要分别妥善保管；修改主密码后，已有备份仍使用原来的备份密码。
- 恢复会替换当前密码条目和分类；备份含 OTP 时也会替换 OTP 令牌，请先备份当前数据并核对确认界面。
- 密码备份恢复不包含或迁移加密视频，也不覆盖本机现有视频库。
- 「删除本地密码库」会永久清除本机相应数据；应用无法代替你删除已分享出去的备份或来源视频。

仓库内另有 [隐私政策](docs/privacy_policy.html) 和 [支持说明](docs/support.html)，可用于查看详细说明；HTML 文件需要在浏览器中打开以查看排版。

## 本地开发

### 环境

- Flutter SDK：项目当前使用 **3.44.0**，Xcode Cloud 脚本也固定到该版本；Dart 版本约束见 [pubspec.yaml](pubspec.yaml)。
- Android：安装 Android SDK、Android Studio 及兼容的 JDK，并通过 `flutter doctor` 检查工具链。
- iOS：需要 macOS、Xcode、CocoaPods，以及真机调试所需的 Apple 开发签名。当前 Runner 目标最低版本为 iOS 15.6。

仓库保留了 `windows/` 工程，但当前下载交付与说明以 Android、iOS 为主，不能直接视为 Windows 功能已验证。

### 获取并运行

```bash
git clone https://github.com/rocwei/password_app.git
cd password_app
flutter pub get
flutter gen-l10n
flutter run
```

首次运行 iOS 时，获取 Flutter 依赖后执行：

```bash
cd ios
pod install
cd ..
flutter run
```

### 构建安装包

```bash
# Android APK
flutter build apk --release

# Android App Bundle
flutter build appbundle --release

# iOS 真机 Release 构建，需要 macOS 与有效签名
flutter build ios --release
```

Android APK 默认输出到 `build/app/outputs/flutter-apk/app-release.apk`。正式分发前，请在 [Android 构建配置](android/app/build.gradle.kts) 中配置自己的发布签名。默认沿用 `pubspec.yaml` 中的版本号和构建号。

iOS 构建成功不代表已生成可上传 App Store 的归档，归档和分发还需在 Xcode 或对应 CI 流程中完成。Xcode Cloud 初始化脚本位于 [ci_post_clone.sh](ios/ci_scripts/ci_post_clone.sh)。

### 检查与测试

```bash
flutter analyze
flutter test
```

涉及 iOS 原生视频功能时，还需要运行 `ios/RunnerTests/` 中的原生测试，并在真机验证照片与文件导入、扬声器与蓝牙音频、后台中断、视频删除及大文件播放。编译或自动化测试通过不能代替这些设备验证。

## 项目结构

```text
lib/
  main.dart                   应用入口与初始化
  helpers/                    认证、加密、存储、备份、语言及主题
  models/                     用户、分类和密码条目模型
  pages/                      密码库、生成器、OTP、设置及文件加密页面
  l10n/                       中英文资源与本地化代码
ios/
  Runner/                     iOS 原生加密存储、选择器和播放器
  RunnerTests/                原生回归测试
  ci_scripts/                 Xcode Cloud 初始化脚本
android/                      Android 平台工程
assets/icon/                  应用图标
test/                         Flutter、存储及原生加密检查
docs/                         隐私、支持与功能验证说明
```

## 反馈与贡献

欢迎通过 [Issues](https://github.com/rocwei/password_app/issues) 反馈问题，或提交 Pull Request。

反馈时请说明系统版本、应用版本、复现步骤及预期结果。请勿上传真实密码、主密码、OTP 密钥、私人视频或包含这些内容的日志与截图。修改功能时，请补充与改动相关的测试和说明。

## 开源协议

本项目采用 [MIT License](LICENSE)。允许使用、复制、修改、分发和商业使用，分发时须保留版权声明及许可文本；软件按原样提供，不附带担保。完整条款以 `LICENSE` 文件为准。

第三方依赖及素材仍须遵守各自的许可。本项目的 MIT 许可不替代这些许可要求。

Copyright (c) 2026 rocwei

