# ship

[English](README.md) | [简体中文](README.zh-CN.md)

基于 [`asc`](https://github.com/rorkai/App-Store-Connect-CLI)（App Store Connect CLI）构建的 iOS / macOS 上架与公证命令行工具，由 **DouwanTech** 开源。

`ship` 把常见的构建、校验、TestFlight 上传、App Store 发布和 macOS 公证步骤封装为确定、非交互的子命令与安全护栏，编译为单一静态 Go 二进制，无 Ruby 运行时依赖，既适合个人开发者，也适合 AI Coding Agent 直接调用。

## 特性

- **默认安全护栏**：`ship beta` 默认带 `--upload-only`（只上传不误发测试通知）；`ship release` 默认只挂构建不送审，需显式加 `--submit --confirm` 才提交审核。
- **全命令支持 Dry-run**：加 `--dry`（或设 `SHIP_DRY=1`）只打印底层 `asc` 命令，不产生副作用。
- **零密钥配置**：项目配置写入 `ship.yaml`，API Key 与签名凭据只通过环境变量注入，绝不打印或写日志。
- **内置完整自检与手册**：`ship doctor` 只读排查环境并给出修复命令；`ship help all` 输出完整手册。
- **内置 macOS 公证**：`ship notarize` 自动提交 `.dmg`/`.pkg` 公证、等待结果并在通过后 `staple`。

## 依赖

`ship` 底层调用 [`asc`](https://asccli.sh)：

```sh
brew install asc
```

## 安装

### Homebrew（推荐）

```sh
brew install douwantech/tap/ship
ship doctor
```

### Shell 安装脚本（macOS / Linux）

安装到 `~/.local/bin/ship`：

```sh
curl -fsSL https://raw.githubusercontent.com/douwantech/ship/main/install.sh | sh
ship doctor
```

### 源码安装（Go 1.24+）

```sh
go install github.com/douwantech/ship/cmd/ship@latest
```

## 快速开始

1. 在 App 仓库根目录创建 `ship.yaml`（模板见 [`templates/ios/ship.yaml`](templates/ios/ship.yaml)）：

```yaml
app:
  name: "Example App"
  identifier: "com.example.app"
asc_app_id: "123456789"
```

2. 注入 App Store Connect API 凭据环境变量：

```sh
export ASC_KEY_ID="YOUR_KEY_ID"
export ASC_ISSUER_ID="YOUR_ISSUER_ID"
export ASC_PRIVATE_KEY_PATH="/path/to/AuthKey_YOUR_KEY_ID.p8"
```

3. 自检、自动递增构建号、归档导出、上传前校验并上传 TestFlight：

```sh
ship doctor
ship bump --next
ship build --workspace App.xcworkspace --scheme App --configuration Release
ship check build/App.ipa
ship beta build/App.ipa
```

## 子命令一览

| 命令 | 说明 |
|---|---|
| `ship doctor` | 只读检查 `asc`、Xcode 工具链、ASC 鉴权与 `ship.yaml` |
| `ship bump <ver> <build>` / `--next` | 修改版本号/构建号（`--next` 按 ASC 后台最大构建号自动 +1） |
| `ship build --scheme <name> [-- ...]` | 执行 `asc xcode archive` + `export`，输出 `build/<scheme>.ipa` |
| `ship certs [args...]` | 管理签名证书与描述文件（`asc signing`） |
| `ship notarize <artifact>` | 对已签名的 `.dmg`/`.pkg` 提交苹果公证并在通过后 staple |
| `ship shots [args...]` | 本地截图、套壳与上传（`asc screenshots`） |
| `ship check <ipa>` | 上传前让苹果校验 `.ipa`（不上传、不占构建号） |
| `ship beta <ipa> [--group ...]` | 上传 TestFlight（默认 `--upload-only`，传 `--group` 才分发） |
| `ship release <ipa> <version>` | 上传并挂载到指定 App Store 版本（加 `--submit --confirm` 才送审） |
| `ship help [命令\|all\|config]` | 查看命令索引、单条说明或完整手册 |
| `ship version` | 查看当前版本 |

## 更多 DouwanTech 工具

所有工具共用同一个 Homebrew Tap（`douwantech/tap`）：

- **[BoltDisplay](https://boltdisplay.com/)** — 让闲置 Mac 秒变 5K 有线副屏与工作室外设（`brew install --cask douwantech/tap/boltdisplay`）
- **[BoltClip](https://github.com/douwantech/boltclip)** — 极速离线 macOS 菜单栏剪贴板历史，支持 Vision 图片文字搜索（`brew install --cask douwantech/tap/boltclip`）

## 参与贡献与发版

开发规范、安全准则与维护者发版流程见 [CONTRIBUTING.md](CONTRIBUTING.md) 和 [CONVENTIONS.md](CONVENTIONS.md)。

## 许可证

[MIT](LICENSE) © 2026 DouwanTech
