# IQmol 中文版

IQmol 是一款开源的量子化学分子编辑与可视化软件（基于 Qt5，上游 [nutjunkie/IQmol3](https://github.com/nutjunkie/IQmol3)，GPLv3）。
本仓库是它的 **简体中文本地化版本**——界面、对话框、提示与用户手册全部中文化，并保留全部计算化学功能。

## 核心特性

- **全界面中文化**：`zh_CN.ts` 已完成 **2110 条**界面字符串翻译（158 个 context，**0 未译**），覆盖菜单、对话框、按钮、提示等全部界面元素。
- **术语专业规范**：遵循全国科学技术名词审定委员会译法，如「弛豫密度」「冻结核近似」；保留全部快捷键。
- **完整计算能力**：Q-Chem 作业提交、分子轨道/密度可视化、文件格式转换等原功能不变。
- **中文用户手册**：34 页中文手册（PDF / LaTeX），见 `doc/`。

> **汉化成果速览**：仓库内提供了两个入口 ——
> - 🖥️ [**网页面板**](https://github.com/stone-Glitch/IQmol-for-Chinese/blob/main/docs/%E6%B1%89%E5%8C%96%E6%88%90%E6%9E%9C%E9%80%9F%E8%A7%88.html)：整页模拟 IQmol 应用界面（中文菜单可展开、工具栏、模型视图树、3D 视图），下方接数据卡与实机截图 —— 下载后本地打开即可交互；
> - 📄 [文字版](https://github.com/stone-Glitch/IQmol-for-Chinese/blob/main/docs/汉化展示主页.md)：数据卡（2110 / 158 / 34）、实机截图索引、可核验命令。
>
> 两个入口的界面素材均取自**编译完成版本的实机运行画面**（运行日志确认 `[i18n] Loaded translation: "zh_CN"`），非静态渲染的 `.ui` 文件。

## 获取方式

| 途径 | 说明 |
|---|---|
| **GitHub Release** | 预编译安装包（Linux / Windows / macOS），解压即用；最新为 **[v3.2.4.1-zh_CN-r4](https://github.com/stone-Glitch/IQmol-for-Chinese/releases/tag/v3.2.4.1-zh_CN-r4)**（2026-12-06 维护增强版：控制通道安全加固 + 迁移体系 + 门禁升级 + state 能力探测） |
| 从源码构建 | 见 [构建与运行](Build) |
| 汉化详情 | 见 [汉化特性与术语](Localization) |

## 推广视频

B站推广视频演示了中文界面与核心操作（建分子、Q-Chem 计算、三维可视化）：见 [推广视频](Video)。

## 文档导航

仓库内完整文档在 `docs/` 目录，按主题分类：构建与打包、控制通道、汉化工程、审校与排查、验证记录、推广视频制作等，入口见 `docs/README.md`。

- **外部程序集成**：`docs/控制通道/控制通道集成说明.md` —— 本地 socket + token + 13 个控制命令（新增 `clear` / `render` / `movie`，支持清场、批量 PNG 序列与 mp4 合成），冒烟 32/32 通过。
- **最新发布说明与校验和**：`docs/构建与打包/release_notes.md`、`docs/构建与打包/SHA256SUMS.txt`。

- 大体量 / 需决策的工程待办集中登记在 `docs/汉化工程/工程待办与现状登记.md`（Windows 真机链接验证、上游迁移 B/C 项、帮助文档配图汉化、外部评审待补轮次等）。
- 源码侧未 `tr()` 残留跟踪在 `docs/汉化工程/源码侧未tr字符串清单.md`（P2-10，2026-10-17 已清零）。
