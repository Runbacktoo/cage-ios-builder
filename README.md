# Claude Cage iOS 无 Mac 云端构建与 Windows 侧载指南

本仓库用于在**纯 Windows 环境（无需 Mac）**下，通过 GitHub Actions 免费提供的 `macos-15` Runner 编译 [Lee-xeo/Claude-Cage](https://github.com/Lee-xeo/Claude-Cage) 的 iOS 移动端未签名 `.ipa`，再在 Windows 上使用免费侧载工具签名安装到 iPhone / iPad。

## 常见问题说明

### 1. 公开构建会泄露本机 Cage 信息吗？
**完全不会。**
- GitHub Actions 仅拉取上游开源仓库源码，构建产物是一个通用的空客户端（前端 UI + Go 加密通信库），不包含你电脑上的任何账号、代理、IP、工作台或配对信息。
- 手机的身份私钥在真机首次运行时由 iOS Secure Enclave / Keychain 生成，电脑配对信息在扫码连接后才写入手机本地。

### 2. 为什么官方不直接提供 `.ipa`？
- iOS 强制要求真机应用必须带有有效的苹果描述文件与签名，未签名 `.ipa` 无法直接安装。
- 个人开发者 Ad-Hoc 签名有 100 台设备限制，企业证书严禁公开发布，而上架 App Store 需通过严格审核；因此上游项目仅提供「Mac + Xcode 本地构建并自签」方案。
- 核查上游 `CageMobile.xcodeproj` 与 `Info.plist` 可知，该 App 不含推送、VPN（NetworkExtension）等付费账号专属权限，仅需相机（扫码）与局域网权限，**完全兼容免费 Apple ID 侧载签名**。

---

## 环境要求

- **手机端**：iPhone 或 iPad，系统 **iOS 17.0 及以上**。
- **电脑端**：Windows 10 / 11，已安装 Claude Cage 桌面端。
- **GitHub 仓库可见性**：必须保持 **Public**（公开仓库免费使用 GitHub Actions 的 `macos-15` Runner）。

---

## 第一步：云端一键编译未签名 `.ipa`

### 方式 A：通过 GitHub 网页触发（推荐）
1. 打开本仓库顶部的 **Actions** 标签页。
2. 左侧选择 **Build Claude Cage iOS IPA (Unsigned)**。
3. 点击右侧 **Run workflow**：
   - `ref`：填入与你电脑端 Cage 一致的版本标签或分支（如 `v0.2.2`、`v0.2.5` 或 `main`）。
   - `bundle_id`：可留空（侧载工具签名时会自动改写 Bundle ID）。
4. 点击绿色 **Run workflow** 按钮，等待约 **4~8 分钟**完成构建。
5. 点进构建记录，在底部 **Artifacts** 中下载 `CageMobile-iOS-IPA-<版本>.zip`，解压得到 `CageMobile-<版本>-unsigned.ipa`。

### 方式 B：通过 GitHub CLI (`gh`) 命令行触发
```powershell
# 触发构建（将 v0.2.2 替换为你的电脑端 Cage 版本）
gh workflow run build-ios-ipa.yml -f ref=v0.2.2

# 查看最近一次运行状态
gh run list --workflow=build-ios-ipa.yml --limit 3

# 构建完成后下载产物到当前目录
gh run download --name CageMobile-iOS-IPA-v0.2.2
```

---

## 第二步：在 Windows 上签名安装到 iPhone

### 前置准备（仅首次需要）
1. 在 Windows 上安装 **iTunes** 或 **Apple Devices**（**方式 1 的 `iloader` 直接兼容 Microsoft Store 商店版，且不再需要安装 iCloud**；仅方式 2 的 Sideloadly 需使用苹果官网独立 EXE 版 iTunes 与 iCloud）。
2. 准备一个 Apple ID（如果不希望使用主力账号，可免费注册一个专用小号 Apple ID，无需绑定银行卡）。

### 安装方式二选一

#### 方式 1：iloader + SideStore（推荐，免 iCloud，装完脱离电脑续签）
1. 从官方仓库 [nab138/iloader Releases](https://github.com/nab138/iloader/releases) 下载并安装 Windows 版 `iloader-windows-x64.msi`（支持 64 位 Windows 8+）。
2. 使用数据线将 iPhone 连接至电脑，在手机弹窗中点击「信任此电脑」。
3. 打开 **iloader**，登录你的 Apple ID，选中已连接的 iPhone，点击 **Install SideStore**（自动安装 SideStore 并写入配对文件；若仅需快速尝鲜，也可直接在 `iloader` 中侧载 `.ipa`）。
4. 在 iPhone 上打开 App Store，免费安装 **LocalDevVPN**（SideStore 脱机刷新签名必需，替代早期 WireGuard 方案）。
5. 按下方「第三步」在手机上信任开发者证书并开启开发者模式。
6. 将下载好的 `CageMobile-<版本>-unsigned.ipa` 传到 iPhone（通过微信文件传输助手、网盘或局域网共享）。
7. 在 iPhone 上开启 **LocalDevVPN** → 打开 **SideStore** 并登录同一 Apple ID → 点击 `+` 导入安装该 `.ipa`。
8. **脱机续签**：免费 Apple ID 签名有效期为 **7 天**。之后每 7 天内在手机开启 **LocalDevVPN**，打开 SideStore 点一下 **Refresh**（可配合 iOS 快捷指令定时自动刷新），全程不再需要连 Windows 电脑。

#### 方式 2：Sideloadly（备选，适合仅靠电脑 Wi-Fi 续签）
1. 在 Windows 上安装苹果官网**独立安装包（EXE）版**的 iTunes 与 iCloud（勿用微软商店版），并下载安装 **Sideloadly**。
2. 使用数据线将 iPhone 连接至电脑，在手机弹窗中点击「信任此电脑」。
3. 打开 Sideloadly，将 `CageMobile-<版本>-unsigned.ipa` 拖入窗口。
4. 输入 Apple ID，点击 **Start**（首次会提示输入密码及双重验证码）。
5. 约 30 秒提示 `Done` 后，iPhone 桌面即出现 **Cage** 图标；可在 Sideloadly 中勾选 Wi-Fi 自动续签。

---

## 第三步：iPhone 首次打开配置

安装完成后，首次点击图标会提示未受信任开发者，请按顺序开启两项系统开关：
1. 打开 **设置 → 通用 → VPN 与设备管理** → 点开你的 Apple ID 开发者条目 → 点击 **信任**。
2. 打开 **设置 → 隐私与安全性 → 开发者模式** → 开启开关并按提示重启 iPhone（仅首次启用需要）。

---

## 第四步：扫码连接电脑端 Claude Cage

1. 在 Windows 上打开并解锁 **Claude Cage**，进入 **设置 → 远程连接 → 手机连接**，点击 **生成配对二维码**。
2. 打开 iPhone 上的 **Cage**，点击首页中央 **连接电脑 → 扫码**，允许相机权限并扫描电脑上的二维码。
3. 配对成功后即可在手机上接续 Claude Code 会话、审批工具调用或操作远程桌面。

---

## 版本升级与排错

- **电脑端 Cage 升级后**：重新在 Actions 里运行工作流，将 `ref` 改为新版本标签（例如 `v0.2.5` 或 `main`），下载新 `.ipa` 覆盖安装即可（同 Apple ID + 同 Bundle ID 覆盖安装会保留配对记录）。
- **构建失败排查**：若上游更新了 Go 或 Node 版本，Workflow 中的 `go-version-file: mobile/bindings/go.mod` 与 `GOTOOLCHAIN=auto` 会自动匹配 Go 工具链；如遇 Node 主版本变更，修改 `.github/workflows/build-ios-ipa.yml` 中的 `node-version` 即可。
- **免费账号 3 个应用上限**：免费 Apple ID 同时最多激活 3 个侧载 App（SideStore 自身占 1 个名额）；如需免 7 天续签且无数量限制，可使用个人开发者账号或第三方定制签名证书。
