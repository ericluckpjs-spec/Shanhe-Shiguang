# Changelog · 更新日志

Selected changes to the Friends Edition. The interface is in Simplified Chinese throughout.

以下列出亲友版的主要变化。各版本均使用简体中文界面。

## v0.14.0 · 2026-12-30

### Source review · 源码交流版

- Added English and Chinese guides and a bilingual changelog. Developer comments are in English, with both languages used for key decisions about selection, duplicates, location evidence and backups.
- 新增中英文项目说明和双语更新日志。普通注释改用英文，精选、去重、地点判断和备份等关键规则保留中英双语说明。
- Kept UI labels, place names, user messages and selection logic unchanged. Tests can reference separately supplied local resources.
- 保留中文界面、地名、用户提示和原有筛选逻辑。测试可单独指定本机资源目录。

### Photo management · 照片管理

- Added a 30-minute grace period after deselection. A managed copy can be removed only after verifying an independent source with identical content. Only copies affected by the new removal flow are eligible.
- 新增取消收录后的 30 分钟缓冲期。仅处理新流程产生的取消记录。清理图库副本前，须核实另有内容一致的独立源文件。
- Returning a previously deleted photo to the library requires explicit confirmation during manual import.
- 手动导入曾彻底删除的照片时，可逐张确认是否重新加入图库。

## v0.12.2

- Removed the limited neighborhood overlays. Province and city boundaries, terrain, rivers, lakes, zoom and photo locations remain available.
- 移除仅覆盖部分城区的街区详图，保留省市轮廓、地形、河湖、缩放及照片定位。

## v0.12.1

- Introduced an offline installer for the desktop edition. The installer and its bundled resources are excluded from this source snapshot.
- 桌面版增加离线安装包。本次源码交流未附安装程序及其内置资源。

## v0.12.0

- Introduced a separate empty library, local batch import, optional reference portraits and separate filters for solo and group photos.
- 亲友版启用独立空图库，支持批量导入本地照片、选择本人参考照、分别筛选单人照和合照。
- Full backups can carry reference photos. Ordinary and daily backups omit them.
- 全量备份可保存参考照，普通备份和每日备份不含参考照。
