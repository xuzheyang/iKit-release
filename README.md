# iKit

<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="iKit Icon">
</p>

<p align="center">
  <strong>macOS 右键菜单增强工具</strong>
</p>

<p align="center">
  <strong>简体中文</strong> •
  <a href="README.en.md">English</a>
</p>

> 🧪 这是一个用 AI 辅助开发的小项目，目前只对默认功能进行了测试。如果你在使用中遇到问题，欢迎提 [Issue](https://github.com/xuzheyang/iKit-release/issues) 告诉我～ 如果大家感兴趣，后续会考虑开源 😊

<p align="center">
  <a href="#功能特性">功能特性</a> •
  <a href="#安装">安装</a> •
  <a href="#截图预览">截图预览</a> •
  <a href="#使用说明">使用说明</a> •
  <a href="#更新日志">更新日志</a>
</p>

---

## 功能特性

### 文件操作
- [x] **复制路径**
  - [x] 复制文件名称
  - [x] 复制文件路径
  - [x] 复制目录路径
- [x] **复制到/移动到**
  - [x] 复制到常用目录
  - [x] 移动到常用目录
  - [x] 选择目标文件夹
- [x] **根据文件名新建文件夹**
- [x] **哈希计算**
  - [x] MD5
  - [x] SHA1
  - [x] SHA256
  - [x] SHA384
  - [x] SHA512
  - [x] 校验哈希文件
- [ ] **压缩/解压缩**
  - [ ] ZIP
  - [ ] ZIP (带密码)
  - [ ] 7z
  - [ ] tar.gz

### 快捷打开
- [x] **常用目录** - 自定义常用文件夹，一键跳转
- [x] **常用应用** - 自定义常用应用，快速打开文件

### 新建文件
- [x] **快速创建空白文件** - 支持自定义文件模板

### 自定义配置
- [x] 灵活配置各功能的启用/禁用
- [x] 自定义菜单项显示位置（主菜单/子菜单）

## 系统要求

- macOS 13.0 (Ventura) 或更高版本

## 安装

1. 从 [Releases](https://github.com/xuzheyang/iKit-release/releases) 下载最新版本
2. 打开 DMG，将 `iKit.app` 拖入「应用程序」文件夹

<p align="center">
  <img src="assets/install.png" width="500" alt="安装">
</p>

3. 首次打开后，前往：
   - **系统设置 → 隐私与安全性 → 扩展 → 已添加的扩展**
   - 勾选 **iKit Finder** 以启用右键菜单

## 截图预览

<details>
<summary>右键菜单</summary>
<p align="center">
  <img src="assets/context-menu.png" width="280" alt="右键菜单">
</p>
</details>

<details>
<summary>哈希计算</summary>
<p align="center">
  <img src="assets/hash-result.png" width="500" alt="哈希计算结果">
</p>
</details>

<details>
<summary>通用设置</summary>
<p align="center">
  <img src="assets/settings-general.png" width="600" alt="通用设置">
</p>
</details>

<details>
<summary>新建文件</summary>
<p align="center">
  <img src="assets/settings-newfile.png" width="600" alt="新建文件">
</p>
</details>

<details>
<summary>常用目录</summary>
<p align="center">
  <img src="assets/settings-directories.png" width="600" alt="常用目录">
</p>
</details>

<details>
<summary>常用应用</summary>
<p align="center">
  <img src="assets/settings-apps.png" width="600" alt="常用应用">
</p>
</details>

<details>
<summary>文件操作</summary>
<p align="center">
  <img src="assets/settings-fileops.png" width="600" alt="文件操作">
</p>
</details>

## 使用说明

### 基本使用

在 Finder 中右键点击文件或文件夹，即可看到 iKit 提供的菜单项。

### 偏好设置

点击菜单栏中的 iKit 图标，选择「偏好设置」可以：

- **通用** - 设置权限、外观、启动选项
- **新建文件** - 管理文件模板
- **常用目录** - 添加/管理常用文件夹
- **文件操作** - 配置复制、移动、哈希等功能
- **常用应用** - 设置快捷打开的应用

## 更新日志

查看 [CHANGELOG.md](CHANGELOG.md) 了解版本更新历史。

## 反馈与问题

如果你遇到问题或有功能建议，欢迎提交 [Issue](https://github.com/xuzheyang/iKit-release/issues)。

## 支持作者

> 🤖 本项目 99% 的代码由 [Claude Code](https://claude.ai/code) 生成，作者主要负责提需求和点头...
>
> 💸 开发过程中 Claude Pro 订阅费 + API 费用已经让钱包君阵亡了，如果这个小工具对你有帮助，请救救作者的钱包！

<p align="center">
  <img src="assets/donate.jpg" alt="微信/支付宝赞赏">
</p>

<p align="center">
  <sub>微信 / 支付宝 扫码支付</sub>
</p>

<p align="center">
  <sub>您的支持是作者继续用 AI 搬砖的动力 💪</sub>
</p>

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/xuzheyang">Xuzheyang</a>
</p>
