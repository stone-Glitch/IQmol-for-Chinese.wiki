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
   - Windows 推荐 `scripts/build_windows.sh`（MSYS2 **UCRT64** 一键构建；默认 `MINGW_PREFIX=/ucrt64`，仍支持 `/mingw64` 回退），编译后务必运行 `scripts/deploy_windows.sh` 复制 Qt 插件 / 运行库 / 资源。
3. 编译中文手册：`scripts/build_docs.sh`

> **国内网络克隆子模块失败？** 仓库 `submodules-package/` 提供打包好的完整子模块源码（解压即用，无需联网），详见其 `使用说明.md`。
>
> **离线包完整性校验**：`submodules-package/SHA256SUMS.txt` 含各离线包 SHA256；
> `build_windows.sh` 解压离线包前会**自动校验**，不匹配即中止。手动核对：
> `cd submodules-package && sha256sum -c SHA256SUMS.txt`。

## CI 自动构建与出包（GitHub Actions）

| 工作流 | 触发 | 产物 |
|---|---|---|
| `windows-mingw.yml` | push main / tag `v*` / 手动（忽略纯文档改动：`**.md` / `docs/**`；重打旧 tag 且 diff 仅文档时用 workflow_dispatch 手动补跑） | **Windows x64 可分发包**（MSYS2 UCRT64 构建，`.7z` + `.zip` + `SHA256SUMS-windows.txt`），每次运行上传 artifact；打 `v*` tag 时自动附加到 Release。含子模块版本漂移校验（离线包 MANIFEST vs 仓库 gitlink，不一致即 fail） |
| `ubuntu-2404.yml` | push / PR（忽略纯文档改动：`**.md` / `docs/**`） | Ubuntu 24.04 x86_64 + arm64，Debug / Release 编译 + ctest |
| `i18n-tqa.yml` | push / PR / 手动 | 翻译质量硬门禁（未完成 0 / 空译文 0 / 漂移 ≤ 5% / 规则表覆盖 100%）+ **宣传数字核验门禁**（README / 展示主页 / 推广文案的 2110·158·34 口径与仓库实测不一致即红） |
| `release.yml` | push tag `v*-zh_CN*` / 手动 | 在 ubuntu-24.04 现场 Release 编译 → `scripts/package_linux.sh` + `package_linux_deb.sh` → 生成 `SHA256SUMS-linux.txt` → 幂等发布（Release 已存在则 `gh release edit --notes-file` + `gh release upload --clobber`，否则 `gh release create`）上传 `.deb` / `.tar.gz` / 校验和。用 runner 自带 `GITHUB_TOKEN`，开发者机器无需保存 token |
| `macos.yml` | push main / tag `v*` / 手动 | macOS 15 (arm64) 编译 + 解包子模块 + macdeployqt + zip，**2026-11-14 run #43547123194 起 16 步全绿**（`IQmol-macOS-zh_CN.zip`，r3 资产 35.2 MB）；未签名/公证，真机 GUI 启动未验证 |

> **子模块漂移校验（P2-8）**：Windows / macOS CI 都不跑 `git submodule`（`actions/checkout`
> 默认 `submodules: false`），改从仓库内
> `submodules-package/IQmol-submodules.tar.gz` 解包；`check_submodules_drift.sh`
> 逐个子模块比对离线包 MANIFEST 与 gitlink commit，防止"仓库 bump 了子模块但
> 离线包没重打"导致 CI 静默用旧源码出包。该脚本做过 Windows 跨平台加固
> （CRLF 剥离 + `LC_ALL=C` 固定排序，详见脚本头注释）。

Windows 工作流复用仓库既有 `scripts/package_windows.sh`，附带其完整五道发布前自检
（自包含性 / 系统 DLL 污染 / sqldrivers / 翻译文件齐备 / 目录嵌套），因此 CI 出的包与本地一致。

> **Windows 构建必须走 `scripts/build_windows.sh`，不能直接调 cmake。**
> 该脚本承载了 Windows 专属的全部修复，直接 cmake 会一并绕过：
> 应用 4 个 OpenBabel 补丁包（`deps` / `fix` / `formats-fix` / `data-headers`）、
> 修 `openbabel/data/CMakeLists.txt` 为预生成头方案、修 `openbabel/src/CMakeLists.txt`
> 静态分支漏加 `${format}_additional_sources`、拦截 OpenBabel external 三件套缺失、
> 补丁状态自检，以及 `-G "MinGW Makefiles"` + `CMAKE_PREFIX_PATH=/ucrt64` + 专用 CXX flags。
> 其中 `data-headers` 尤其关键：MinGW 无法执行 `bin2hex.pl`，
> 没有预生成头会报 `'BondTypeData' was not declared`。

> **MSYS2 UCRT64 迁移与包名坑（2026-12-26 已根治 Windows CI）**：MSYS2 已弃用 MINGW64
> 仓库，`mingw64.db` 仅余 425 个包，Qt5 / Boost / gcc-fortran / 7zip 等依赖全部移除；
> UCRT64 仓库 4020 个包且依赖齐全。因此 `windows-mingw.yml`、`build_windows.sh`、
> `deploy_windows.sh` 已统一迁至 UCRT64（`MINGW_PREFIX=/ucrt64`，包名前缀
> `mingw-w64-ucrt-x86_64-*`，`sqlite3` 改名 `sqlite`），并补装漂移校验脚本所需的 `python3`。
>
> 另外三处历史坑仍需留意：`mingw-w64-*-toolchain`、`-qt5`、`-openbabel`、`-openmesh`、
> `p7zip` 这 5 个包名在 MSYS2 仓库中**都不存在**（openbabel / openmesh 无需系统包，
> `CMakeLists.txt` 非 LINUX 分支会从 `modules/` 源码内嵌构建）；`msys2/setup-msys2@v2`
> 曾偶发 `pacman-key --populate msys2` 静默跳过开发密钥导入，导致 `unknown trust`
> （setup-msys2 issue #615），现改为 `release: false` + `install: ''` + 重试
> `pacman-key --populate msys2` 并校验 `Christoph Reiter` 密钥，**不降级签名校验**；
> `windeployqt.exe` 在 MSYS2 中仅 `qt5-static` 提供，`qt5-tools` 不含——
> `deploy_windows.sh` 已内置手工复制回退，故不影响出包。

> **`qt5-translations` 不可省**：它提供 `/ucrt64/share/qt5/translations/qt_zh_CN.qm`，
> 即 **Qt 自身**的中文翻译（标准对话框的 `Cancel` / `OK` / `Open` / `Save` 等按钮文案）。
> 缺它时 IQmol 自己的 `zh_CN.qm` 照常生效，但标准按钮仍是英文，中文界面变成「半中半英」，
> 而且 `package_windows.sh` 的发布前自检会**硬拦截**：
>
> ```
> ERROR: 分发包缺少 Qt 标准翻译 (bin/translations/qt*_zh_CN.qm)
> ```
>
> 注意它和 `qt5-tools` 是**两个不同的包**：`lrelease` 归 `qt5-tools`，
> 翻译资源归 `qt5-translations`。

### ⚠ 子模块解包：Windows 上必须排除符号链接

`IQmol-submodules.tar.gz` 内含 **3 个符号链接**，且全在 `test/` 目录
（`libxml2/test/relaxng/*.rng`、`HighFive/tests/test_project/*.cpp`），
与 IQmol 构建无关。但 Windows 创建 symlink 需管理员权限或开发者模式，
GitHub runner 两者皆无，于是 tar 会在**其余文件已全部正确解出**之后报：

```
tar: modules/libxml2/test/relaxng/ambig_name-class.rng:
     Cannot create symlink to 'tutorA.rng': No such file or directory
tar: Exiting with failure status due to previous errors
```

7-Zip 26 同样不行（`Dangerous link path was ignored` → exit 2）。
**这不是路径长度问题**（包内最长路径仅 101 字符）。

正确解法是**精确排除那 3 个符号链接文件本身**：

```bash
tar -xzf IQmol-submodules.tar.gz \
  --exclude='modules/libxml2/test/relaxng/ambig_name-class.rng' \
  --exclude='modules/libxml2/test/relaxng/ambig_name-class2.rng' \
  --exclude='modules/HighFive/tests/test_project/read_write_vector_dataset.cpp'
```

> ⚠ **不要用 `--exclude='*/test/*'` 之类的通配符。**
> 包内有 **18 个 `test/CMakeLists.txt` 是构建必需的**
> （hdf5 10 个、libarchive 5 个、openbabel / libssh2 / yaml-cpp 各 1 个），
> 一并排除会让 configure 直接失败：
>
> ```
> CMake Error at modules/libarchive/libarchive/CMakeLists.txt:285 (add_subdirectory):
>   The source directory .../modules/libarchive/libarchive/test
>   does not contain a CMakeLists.txt file.
> ```

若你在自己机器上解包，建议把仓库放在**短路径**下（如 `D:\IQmol`）——
虽然 260 字符限制在此不易触发，但 OpenBabel 源码树层级很深，留有余量更稳。

## 预编译安装包

Windows / Linux 安装包已上传 **GitHub Release**（单个 40–70MB，不进仓库）。下载解压即可运行，无需自行编译。

## 无显卡环境运行与录屏

无 GPU 的服务器可用 Xvfb + Mesa llvmpipe 软件渲染跑 IQmol 并录屏：

```bash
scripts/video/setup_virtual_display.sh      # 校验依赖（Xvfb/openbox/xdotool/ffmpeg）
scripts/video/record_virtual_display.sh     # 虚拟窗口录屏主脚本
scripts/video/shoot_real_ui.sh             # 截取真实运行态中文界面（替代 dialog_screenshots 的英文静态渲染）
```

详见 `docs/汉化工程/无显卡环境运行与录屏.md`（含技术栈原理、六个常见坑与 3.2.1 截取中文界面截图）。

> **公开素材红线**：分子演示主视觉统一用卟啉（`docs/assets/ui/view3d_porphyrin.png`）；
> 西地那非（viagra）素材禁作公开主视觉，已从仓库移除。

## 更新翻译

修改 `translations/zh_CN.ts` 后重新生成二进制翻译：

```bash
scripts/update_translations.sh              # lupdate + 防退化 + lrelease
```

> 注意 `lupdate` 已加 `-extensions C,ui`：IQmol 源码多为大写 `.C`，默认只认小写 `.c`，漏加会导致 292 个 `.C` 源文件的 `tr()` 零提取。

## 发布 GitHub Release

发布有两条路径，**优先用 tag 触发的 CI**（`.github/workflows/release.yml`）：

```bash
git tag -a v3.2.4.1-zh_CN-r4 -m "发布说明"
git push origin v3.2.4.1-zh_CN-r4
```

CI 会现场编译、打 Linux 双包、算校验和并创建 Release；`gh` 使用 runner 自带的
`GITHUB_TOKEN`，不需要在开发者机器上保存凭据。发布说明真源是
`docs/构建与打包/release_notes.md`。

旧路径 `scripts/publish_release.sh` 仍保留（本机已有附件 + `GITHUB_TOKEN` 时用），
**路径约定已统一**：

- 发布说明唯一真源：`docs/构建与打包/release_notes.md`（脚本会自动从仓库根解析，无需再手动拷到脚本目录）。
- 附件（`.zip` / `.tar.gz` / `SHA256SUMS.txt`）默认在脚本目录（向后兼容）；也可 `ASSETS_DIR=/path bash publish_release.sh` 指定，脚本依次在 `ASSETS_DIR → 仓库根 → 脚本目录` 查找首个命中。
- 运行前需 `GITHUB_TOKEN`（或同目录 `.token` 文件）。脚本生成的 tag 固定为
  `v<CMake 版本>-zh_CN`，若该 tag 已存在请改用上面的 CI 路径并换新 tag 名。

### 发布状态与校验和（2026-12-26 r4 复核）

- 远端 tags：`v3.2.3-zh_CN` / `v3.2.4-zh_CN` / `v3.2.4.1-zh_CN` /
  `v3.2.4.1-zh_CN-r2` / `v3.2.4.1-zh_CN-r3` / **`v3.2.4.1-zh_CN-r4`**（最新，
  指向 `a76b75d`）。
- **实际最新 Release 为 `v3.2.4.1-zh_CN-r4`**（2026-12-06 维护增强版：控制通道
  安全加固 + 迁移体系 + 翻译门禁 + `state` 能力探测；软件版本仍为 3.2.4.1，
  上游 IQmol3 基线 `af7ff60` 未变）。**7 项资产全部齐全，三平台 CI 全绿**：

  | 资产 | 大小 | 状态 |
  |---|---|---|
  | `iqmol_3.2.4.1_amd64.deb` | 43,231,824 B（41.2 MB） | ✅ r4 |
  | `IQmol-linux-x86_64.tar.gz` | 56,674,018 B（54.0 MB） | ✅ r4 |
  | `IQmol-macOS-zh_CN.zip` | 36,952,810 B（35.2 MB） | ✅ r4（arm64，未签名） |
  | `IQmol-win64-3.2.4.1-zh_CN.zip` | 57,610,914 B（54.9 MB） | ✅ r4 |
  | `SHA256SUMS-linux.txt` | 182 B | ✅ r4 |
  | `SHA256SUMS-macos.txt` | 88 B | ✅ r4 |
  | `SHA256SUMS-windows.txt` | 96 B | ✅ r4 |

  Windows CI 自 #37 至 #66 连续 30 次红灯，根因有两重：① `msys2/setup-msys2@v2`
  偶发 `pacman-key --populate msys2` 静默跳过开发密钥导入导致 `unknown trust`；
  ② MSYS2 已弃用 MINGW64 仓库，所需 Qt5 / Boost / gcc-fortran / 7zip 等包全部移除
  （#65 报 `target not found`）。迁移 UCRT64 + 密钥环重试 + 补装 `python3` 后，
  `windows-mingw.yml` **#67（push main）与 #68（tag r4）均全绿**；将 r4 tag
  重打至 `a76b75d` 后，tag 工作流凭 runner 自带 `GITHUB_TOKEN` 自动补齐了 Windows
  包与 `SHA256SUMS-windows.txt`。已 clone 的开发者需 `git fetch --tags -f` 更新本地 tag。

- CI 生成包与本地打包的字节不同，校验和**以 Release 页附件为准**。
  ✅ 2026-11-14 修复、2026-12-26 r4 复核：`release.yml` 与 `windows-mingw.yml`
  曾都上传名为 `SHA256SUMS.txt` 的附件，后完成的 Windows 工作流覆盖 Linux 版本，
  导致 `v3.2.4.1-zh_CN-r2` 的 Release 只剩 Windows zip 一行。现改为三份独立文件；
  `r4` 实测三份校验和均与对应 GitHub 资产摘要逐字节一致（Windows 包
  `sha256:b13de692f514615bbc5d1a200427e1baffbb798bd0c4043f73bb1fb6120b0cfc`）。
  `SHA256SUMS-windows.txt` 采用 `sha256sum` 二进制模式 `*文件名`，脚本核验时需
  `lstrip('*')` 去掉前缀。
- 仓库内 `docs/构建与打包/SHA256SUMS.txt` 为 r3 时期的**四资产汇总副本**
  （Linux deb / tar.gz + Windows zip + macOS zip），便于本地核对；权威性仍以
  Release 页三份独立校验和为准。
- 发布说明真源：`docs/构建与打包/release_notes.md`（`release.yml` 的 `--notes-file`，
  r4 由幂等逻辑 `gh release edit --notes-file` 写入正文）。
- 控制通道（13 个命令、32 项冒烟）见仓库 `docs/控制通道/控制通道集成说明.md`。

### 改动面度量（第三层 D 项）

```bash
bash scripts/i18n/change_surface.sh [<基准提交>]   # 默认基准 af7ff60，归档 docs/验证记录/改动面基线.md
```
输出修改/新增/删除文件数、改动文件分类、可脚本重放比例（tr() 类 / 全部修改）。
实测基线：修改 135 文件 / tr() 类 71 / 可重放 **52%**。

## 提交前同步 Wiki 提醒

仓库装了 pre-commit 钩子 `scripts/check_wiki_sync.sh`：提交时若改动了**已被 Wiki 镜像的文档**（`docs/` 各主题、`scripts/publish_release.sh`、`.github/workflows`、`narration.py` 等），会打印提醒，指引你去同步对应 Wiki 页后 `git push origin master`。

安装（已装则跳过）：

```bash
ln -sf ../../scripts/check_wiki_sync.sh .git/hooks/pre-commit
```

> 钩子只提醒、不阻断提交。Wiki 仓库（HTTPS，需带 Personal Access Token）：
> `https://github.com/stone-Glitch/IQmol-for-Chinese.wiki.git`
>
> 克隆示例（将 `<TOKEN>` 替换为有 `repo` 权限的 PAT）：
> ```bash
> git clone https://<TOKEN>@github.com/stone-Glitch/IQmol-for-Chinese.wiki.git
> cd IQmol-for-Chinese.wiki
> # 编辑对应 .md 页 → git add -A → git commit → git push origin master
> ```
