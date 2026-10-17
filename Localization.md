# 汉化特性与术语

## 覆盖范围

| 指标 | 数值 |
|---|---|
| 翻译字符串总数 | 2110 条（`translations/zh_CN.ts`，2026-10-17 P2-10 源码侧漏翻清零后） |
| 上下文 context | 158 个 |
| 未翻译条目 | 0 条 |
| 术语词典 | `scripts/i18n/known_translations.json`，303 条 |
| 源码 `tr()` 包裹文件 | 68 个（`src/**/*.C`、`*.h`、`*.ui`，含上游自带 tr()） |

翻译通过 Qt 翻译体系实现：在源码中 `tr()` 包裹运行期字符串，构建时由 `lrelease` 从 `zh_CN.ts` 编译为 `zh_CN.qm`，运行时加载。

## 界面语言切换

程序启动默认加载中文。可在 **偏好设置 → 界面语言** 切换：

| 选项 | 行为 |
|---|---|
| 中文 | 强制加载 `zh_CN`（默认） |
| English | 不加载翻译，界面为英文（便于比对上游 / 排查误译） |
| 跟随系统 | 按系统区域设置自动选择 |

切换为 **静态生效**（重启程序后应用）。

## 术语规范

- 遵循全国科学技术名词审定委员会官方译法。
- 统一译法示例：Job → 任务、Surface → 表面、弛豫密度（非"松弛密度"）、冻结核近似。
- 专业术语经计算化学审校，存于术语词典并标注存疑项待审。

## 翻译质量评估（TQA）

六维加权量化评估（漂移 / 资产 / QM / 术语 / 界面 / 语义），实测：

- 翻译加载率 `L_qm = 1.00`
- 界面命中率 `H_qm = 100%`
- 英文残留率 `E_r = 0%`

评估工具：`scripts/i18n/tqa.py`、`scripts/i18n/sampler.py`。
详细方案见 `docs/汉化工程/翻译质量量化评估方案.md`。

## 已知待办

> 说明：`zh_CN.ts` **翻译资产本身完整度为 0 未译**（2110 条全有译文）；TQA 硬门禁（未完成 = 0 / 空译文 = 0）已在 CI 常年把关。

- ✅ **「历史记录」面板 / 撤销栈命令名未翻译（F1 缺陷）—— 已修复并已进入发行包**：
  9 处硬编码英文操作名（`Reperceive bonds`、`Remove atoms/bonds`、`Translate to center`、
  `Add EFP fragment`、`Add molecule`、`Move items`、`Add Charges`、`Minimize energy`、`Symmetrize structure`）
  已修复源码并并入迁移补丁集；**Linux 发行包已重新编译打包，8/8 条译文经运行时逐条验证通过**
  （在解包后的 `bin/translations/zh_CN.qm` 上以真实 context 断言）。
  该修复同时修复了伴随 lupdate 重跑引入的 5 条 Qt 样式表空译文条目，TQA 门禁恢复绿灯。
- ✅ **约 71 处硬编码英文残留 —— 已修复**：A–F 组 `tr()` 包裹 2026-09-24 落地并重跑
  `update_translations.sh` 收敛进 `.ts`；G 组 13 个电荷模型术语**已定案**
  （`Gasteiger`/`Mulliken`/`Hirshfeld`/`CHELPG`/`Merz-Kollman` 保留西文原名，
  `Lowdin`→`Löwdin`，`Multipole Derived`→`多极展开`）。实测 `zh_CN.ts` 2110 条 / 0 unfinished。
- ✅ **源码侧漏翻 49 处清零（P2-10）—— 已修复并收紧门禁**：`lupdate` 只能提取被 `tr()`/`translate()`
  包裹的字面量，写死的裸字符串扫不到、界面残留英文。本轮在 25 个源码文件中补 45 处单行包裹 + 7 块多行重构
  （拼接消息改 `%1` 句式），非 QObject 类改用 `QCoreApplication::translate("<上下文>", ...)`。
  残留从 49 归零，CI 源码侧门禁 `check_tr_coverage` 由 `--baseline 49` 收紧为**硬门禁 `--baseline 0`（目标 5）**，
  并顺带修掉 0de3fb9 遗留的 3 处中文源码串 `tr()` 与一处编译断裂。运行时实测 14/14 翻译命中。
- ✅ **Q-Chem tooltip 数据库（`share/qchem_option.db`）—— 已实质汉化**：504 个关键词中
  477 个有说明文本的全部汉化（94.6%），余 27 条为上游空描述（无内容可译）。
  工具链 `scripts/i18n/qchem_db_translate.py`（export/import/verify/table）。
- 🔶 **改动面度量（第三层 D 项）—— 已完成**：`scripts/i18n/change_surface.sh`
  量化改动面，实测基线 修改 135 文件 / tr() 类 71 / 可脚本重放 52%，
  归档 `docs/验证记录/改动面基线.md`。
- ⬜ **帮助文档部分配图仍为英文**（`doc/figures/`），需重编译+重截图+重编 LaTeX 手册，待立项。
- 跟踪与修复路径见 `docs/汉化工程/工程待办与现状登记.md` 与 `docs/汉化工程/用户反馈待办清单.md`。
