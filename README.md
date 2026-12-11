# 表格图片批量下载器 (SheetImg Downloader)

一款轻量、开箱即用的 Windows 桌面工具，用于一键批量下载 **Excel (`.xls` / `.xlsx` / `.xlsm`)** 和 **CSV / TXT** 表格中的所有图片链接。

## 核心特性

- **多格式全兼容**：原生解析 `.xls`（旧版 Excel）、`.xlsx`、`.xlsm`、`.csv`、`.txt`，支持单元格纯文本链接、Excel 超链接以及 `=HYPERLINK(...)` 公式链接。
- **拖拽即用 & 多表格并发**：支持一次拖入单个或多个表格，多表格汇总并发下载，下载中拖入新表格自动排队续下。
- **自动按日期归档**：默认在程序所在目录自动创建当天日期文件夹（`YYYY-MM-DD`）保存图片，也支持手动指定目录。
- **防重名 & 断点续传**：自动带序号与首列 ID 命名（多表格自动加表名前缀），重复运行自动跳过已下载图片；失败链接支持一键重试并导出 `failed_urls.txt`。
- **绿色免安装**：打包为单个 Windows `.exe` 文件，无需安装 Node.js 或 Python，双击即可使用。

## 快速使用（普通用户）

1. 前往本仓库右侧的 **Releases** 页面，下载最新版的 `表格图片批量下载器-v1.0.0-Windows-x64.exe`。
2. 双击运行，把一个或多个 `.xls` / `.xlsx` / `.csv` 表格直接拖进窗口即可自动开始下载。
3. 图片默认保存在 `.exe` 同目录下的 `YYYY-MM-DD` 文件夹中，下完自动打开文件夹。

## 本地开发与自行打包

环境要求：Node.js 20+

```bash
# 1. 安装依赖
npm install

# 2. 本地启动桌面程序
npm start

# 3. 打包 Windows 免安装单文件 .exe（输出到 dist/ 目录）
npm run build
```

## 自动发布到 GitHub Releases

本项目内置了 GitHub Actions 工作流（`.github/workflows/release.yml`）。当你将代码推送到 GitHub 后，只需打一个版本标签并推送，GitHub 就会自动云端编译 `.exe` 并发布到 Releases 页面：

```bash
git tag v1.0.0
git push origin v1.0.0
```

## 开源协议

[MIT License](./LICENSE)
