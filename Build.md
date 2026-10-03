# 构建与运行

## 从源码构建（三平台）

1. 克隆（必须带子模块）：
   ```bash
   git clone --recursive https://github.com/stone-Glitch/IQmol-for-Chinese.git
   ```
2. 构建：
   ```bash
   ./configure          # 三平台构建入口（Linux / macOS / Windows）
   ```
   - Windows 推荐 `scripts/build_windows.sh`（MINGW64 一键构建），编译后务必运行 `scripts/deploy_windows.sh` 复制 Qt 插件 / 运行库 / 资源。
3. 编译中文手册：`scripts/build_docs.sh`

> **国内网络克隆子模块失败？** 仓库 `submodules-package/` 提供打包好的完整子模块源码（解压即用，无需联网），详见其 `使用说明.md`。

## 预编译安装包

Windows / Linux 安装包已上传 **GitHub Release**（单个 40–70MB，不进仓库）。下载解压即可运行，无需自行编译。

## 无显卡环境运行与录屏

无 GPU 的服务器可用 Xvfb + Mesa llvmpipe 软件渲染跑 IQmol 并录屏：

```bash
scripts/video/setup_virtual_display.sh      # 校验依赖（Xvfb/openbox/xdotool/ffmpeg）
scripts/video/record_virtual_display.sh     # 虚拟窗口录屏主脚本
```

详见 `docs/汉化工程/无显卡环境运行与录屏.md`（含技术栈原理与六个常见坑）。

## 更新翻译

修改 `translations/zh_CN.ts` 后重新生成二进制翻译：

```bash
scripts/update_translations.sh              # lupdate + 防退化 + lrelease
```

> 注意 `lupdate` 已加 `-extensions C,ui`：IQmol 源码多为大写 `.C`，默认只认小写 `.c`，漏加会导致 292 个 `.C` 源文件的 `tr()` 零提取。

## 发布 GitHub Release

`scripts/publish_release.sh` 一键发布（创建 Release + 上传附件）。**路径约定已统一**：

- 发布说明唯一真源：`docs/构建与打包/release_notes.md`（脚本会自动从仓库根解析，无需再手动拷到脚本目录）。
- 附件（`.zip` / `.tar.gz` / `SHA256SUMS.txt`）默认在脚本目录（向后兼容）；也可 `ASSETS_DIR=/path bash publish_release.sh` 指定，脚本依次在 `ASSETS_DIR → 仓库根 → 脚本目录` 查找首个命中。
- 运行前需 `GITHUB_TOKEN`（或同目录 `.token` 文件）。

## 提交前同步 Wiki 提醒

仓库装了 pre-commit 钩子 `scripts/check_wiki_sync.sh`：提交时若改动了**已被 Wiki 镜像的文档**（`docs/` 各主题、`scripts/publish_release.sh`、`narration.py` 等），会打印提醒，指引你去 `/root/iqmol_wiki` 同步对应 Wiki 页后 `git push origin master`。

安装（已装则跳过）：

```bash
ln -sf ../../scripts/check_wiki_sync.sh .git/hooks/pre-commit
```

> 钩子只提醒、不阻断提交。Wiki 仓库：`git@github.com:stone-Glitch/IQmol-for-Chinese.wiki.git`。
