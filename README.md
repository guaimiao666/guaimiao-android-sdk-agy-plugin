# guaimiao-android-sdk-agy-plugin

SmartEye Android SDK 开发全局规范插件（Antigravity Plugin），用于在多台设备之间通过 Git 同步规范。

## 目录结构

```text
guaimiao-android-sdk-agy-plugin/
├── plugin.json
├── README.md
├── LICENSE
└── rules/
    └── AGENTS.md
```

## 在新设备安装

### 方式 A：直接 clone 到全局插件目录（推荐，免配置）

**Windows (PowerShell)：**
```powershell
git clone https://github.com/guaimiao666/guaimiao-android-sdk-agy-plugin.git "$env:USERPROFILE\.gemini\config\plugins\guaimiao-android-sdk-agy-plugin"
```

**macOS / Linux：**
```bash
git clone https://github.com/guaimiao666/guaimiao-android-sdk-agy-plugin.git ~/.gemini/config/plugins/guaimiao-android-sdk-agy-plugin
```

### 方式 B：clone 到自定义目录 + `plugins.json` 登记

例如 clone 到 `E:\guaimiao-agy-plugin\guaimiao-android-sdk-agy-plugin` 后，在 `~/.gemini/config/plugins.json` 中写入（`path` 填父目录）：

```json
{
  "entries": [
    { "path": "E:/guaimiao-agy-plugin" }
  ]
}
```

安装完成后新开对话即自动生效，可在插件管理界面一键启用/禁用。

## 日常更新与同步

- **修改规范后推送（Windows PowerShell 5.1）：**
  ```powershell
  cd "E:\guaimiao-agy-plugin\guaimiao-android-sdk-agy-plugin"
  git add .; git commit -m "update rules"; git push
  ```
- **其他设备拉取更新：**
  ```powershell
  git -C "<插件目录路径>" pull
  ```
  拉取后新开对话即生效。
