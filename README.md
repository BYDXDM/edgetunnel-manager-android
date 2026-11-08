# EdgeTunnel 更新器（Android APK）

一个直接在 Android 手机上更新 [cmliu/edgetunnel](https://github.com/cmliu/edgetunnel) 的小工具。

## 功能

- 多镜像源下载最新 `_worker.js`（codeload → github archive → raw → jsdelivr 自动回退），并按内容特征校验
- 自动检测账户中的 EdgeTunnel 部署（Workers 内容指纹、Pages 部署来源与在线页面特征），自动回填目标
- 更新 Cloudflare Workers Script（沿用现有 `compatibility_date` / `compatibility_flags`，不覆盖兼容性配置）
- 更新 Cloudflare Pages 项目（Advanced Mode Worker）
- Pages / Workers 可单独选择，也可以同时更新
- 自动复用同名 KV Namespace，或按确认后创建新的 KV Namespace
- 自动配置 EdgeTunnel 所需的 `KV` 绑定和 `ADMIN` 密码
- Pages 部署完成后轮询部署状态
- Cloudflare API Token 使用 Android Keystore + AES-GCM 加密保存在本机，不经过本项目服务器

## 使用方法

1. 在 Cloudflare 创建 **API Token**，不要使用 Global API Key。
2. 至少授予目标账号以下权限：
   - Account: Read
   - Workers Scripts: Edit
   - Workers KV Storage: Edit
   - Pages: Edit
3. 打开 APK，只需两步：
   - 粘贴 **API Token**，填写 EdgeTunnel 的 `ADMIN` 管理密码
   - 点击 **检测并更新**，确认检测到的部署目标后执行

程序会自动读取账户、识别现有的 EdgeTunnel 部署（Pages / Workers）、复用或创建 `EDT-KV`，全程无需手动填写项目名。首次部署（账户里还没有 EdgeTunnel）时，展开 **高级设置** 填写 Pages 项目名 / Workers Script 名即可；部署目标、Account ID、KV ID 也都在高级设置中。

## 安全说明

- Token 只在手机端直接请求 `api.cloudflare.com`；上游源码通过 GitHub HTTPS 下载。
- 不要把 Token 截图、粘贴到 Issue、聊天群或 GitHub 仓库。
- 默认使用上游项目最新源码；上游项目按 GPL-2.0 发布。本项目只实现更新工具，不替代或重新发布上游项目。
- 本工具只应操作你本人有权限管理的 Cloudflare 账号、项目和脚本。请遵守 Cloudflare 条款、上游项目许可证及所在地法律法规。

## 编译 APK / CI 发版

CI 工作流：`.github/workflows/build-apk.yml`（ubuntu-latest，Temurin Java 17 + Android SDK 35，`assembleRelease`）。

- **触发**：push 到 `main` 自动构建；Actions 页面手动运行 `Build APK`（`workflow_dispatch`）。
- **版本号**：CI 自动注入——常规构建 `versionCode=<run_number>`、`versionName=1.0.<run_number>`（与 Release tag `v1.0.<run_number>` 一致，APK 可覆盖升级）；以 tag 触发时取 tag 名（去 `v` 前缀）。本地构建不传参时默认 `1.0.0 (1)`，也可用 `-PversionCode= -PversionName=` 手动指定（见 `app/build.gradle`）。
- **签名**：在仓库 Secrets 配置 `RELEASE_KEYSTORE_BASE64` / `RELEASE_KEYSTORE_PASSWORD` / `RELEASE_KEY_ALIAS` / `RELEASE_KEY_PASSWORD` 后，CI 解码 keystore 到 `app/release.keystore` 并生成 `keystore.properties`（`app/build.gradle` 读取后走 `ciRelease` signingConfig），Release APK 用**固定密钥**签名——这是覆盖安装的前提。生成 keystore：`keytool -genkeypair -v -keystore release.keystore -alias <别名> -keyalg RSA -keysize 2048 -validity 10000`，再 `base64 -w0 release.keystore` 填入 Secret。
- **未配置签名 Secrets 时**：回退 debug 签名并在构建日志打 `::warning::` 警告（CI 不会失败），但该 APK 每次签名都不同、无法覆盖升级。
- **产物**：`app/build/outputs/apk/release/app-release.apk`，同时上传 artifact（名称 `edgetunnel-updater-apk`）。
- **Release**：**每次构建**都会自动创建 GitHub Release，tag 为 `v1.0.<run_number>`（如 `v1.0.42`），并挂上 APK——无需手动打 tag。

应用信息：包名 `com.bydxdm.edgetunnelupdater`，minSdk 23 / targetSdk 35。网络层使用 OkHttp 处理 Cloudflare API 的 PATCH 和 multipart 请求；API Token 经 `SecureStore`（Android Keystore + AES-GCM）加密存储在本机。

本地编译：`./gradlew assembleRelease`（需 Android SDK）。

## API 实现依据

- [Cloudflare Workers Script Upload API](https://developers.cloudflare.com/api/resources/workers/subresources/scripts/methods/update)
- [Cloudflare Pages Direct Upload API](https://developers.cloudflare.com/api/resources/pages/subresources/projects/subresources/deployments/methods/create)
- [Cloudflare Pages REST API](https://developers.cloudflare.com/pages/configuration/api)
- [Cloudflare KV Namespace API](https://developers.cloudflare.com/api/resources/kv/subresources/namespaces/methods/create)
