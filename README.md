# fix-coreelec

修复 **CoreELEC 9.2.8**（`Amlogic.arm`，S912 / Kodi 18.9-Leia）中 `.strm` 文件无法显示续播选项或无法从断点直接起播的原生 Bug。

## 补丁说明 (`patches/kodi-99-fix-strm-resume.patch`)

针对 `CoreELEC/xbmc` 提交 `00ff7594e42e9539912c9bd12c5a6a9d1b9d8d78`：

1. `xbmc/FileItem.h`、`xbmc/FileItem.cpp`：新增 `CFileItem::IsResumable()`，将 `.strm` 纳入可续播类型（`(!IsNFO() && !IsPlayList()) || IsType(".strm")`）。
2. `xbmc/video/windows/GUIWindowVideoBase.cpp`：`GetResumeItemOffset()` 改为校验 `!item->m_bIsFolder && item->IsResumable()`，使文件模式与右键菜单都能查询 `.strm` 书签。
3. `xbmc/playlists/PlayList.cpp`：`CPlayList::Expand()` 对单条目播放列表保留原项的 `m_lStartOffset` 与 `StartPercent` 属性，解决 `.strm` 解包后丢失 `STARTOFFSET_RESUME` 只能从头播放的问题。
4. `xbmc/Application.cpp`：`CApplication::PlayMedia()` 对单条目 `.strm` 同步保留 `DynPath`、`Path`、`m_lStartOffset` 与 `StartPercent`（并透传 `player` 参数）。

## 云端编译

通过 `.github/workflows/build-kodi.yml` 在 Ubuntu 18.04 (`docker/Dockerfile`) 容器内执行：

```bash
PROJECT=Amlogic ARCH=arm ./scripts/build kodi
```

编译产物 `kodi.bin` 及其 SHA256/MD5 校验文件会自动上传至 GitHub Actions Artifact 与 Release (`kodi-9.2.8-strm-resume`)。

## 替换说明（CoreELEC 9.2.8 Amlogic）

CoreELEC 9.2.8 `Amlogic` 内核仅启用 `CONFIG_SQUASHFS_LZO=y`，重打包 `SYSTEM` 时必须使用 LZO 压缩参数：

```bash
mksquashfs squashfs-root SYSTEM.new -noappend -comp lzo -Xcompression-level 9 -b 524288
```
