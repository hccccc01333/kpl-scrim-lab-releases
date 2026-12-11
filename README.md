# KPL 赛训数据平台 · 发行版下载

本仓库**只提供安装包**，不包含源代码。

## 下载

见右侧 **Releases**，选最新版本。两个渠道任选：

- **GitHub**：本仓库 Releases，完整包为单个 zip。
- **Gitee**：<https://gitee.com/Rainfun42/kpl-scrim-lab-releases>，完整包受单附件 100 MB 限制，会拆成 `.001` / `.002` 分片，配 `合并并解压-N片.bat`，双击即可合并并解压。

## 安装

1. 运行 `停止工作台.bat`，确认已退出。
2. 备份整个 `data/` 目录。
3. **删除安装目录里除 `data/` 以外的所有文件**（旧版 `.py` 留着会被优先加载，等于没升级）。
4. 解压完整包到同一目录。
5. 运行 `启动工作台.bat`。

## 授权

闭源发行版。商业授权与定制开发见 [LICENSING](https://github.com/hccccc01333/kpl-scrim-lab-app/blob/main/LICENSING.md)。

> 3.5.16 及之前版本以 AGPL-3.0 授权，对应源码已归档；3.6.0 起不再提供源码。
