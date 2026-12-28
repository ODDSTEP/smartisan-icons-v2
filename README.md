# smartisan-icons-v2

Smartisan 图标自建目录（由 `Smartisan 图标.zip` 生成，图标文件名即包名，`_` 对应包名里的 `.`）。

## 目录结构

- `icons/drawable/<sourceId>.png` — 图标源文件（sourceId = 压缩包内文件名去掉 `.png`）
- `icons/index.json` — 图标清单（package / file / bytes / sha256）
- `icons/catalog.json` — 应用元数据（应用名、分类、多维索引）
- `icons/variants.json` — 变体映射
- `icons/search-index.json` — 搜索索引
- `icons/release.json` — 发布清单（四个索引文件的 sha256 / bytes / revision）

## 来源

图标来自用户提供的 `Smartisan 图标.zip`；应用名称/分类等元数据优先复用 `ODDSTEP/smartisan-icons` 旧目录中同包名的条目，缺失的以包名占位（`nameStatus: unresolved`）。
