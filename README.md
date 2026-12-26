# cascadeur MMD toolkit

**[下载 v1.22 安装包 / Download installer ZIP](https://github.com/BrianFinch-1/cascadeur-mmd-toolkit/releases/download/v1.22/cascadeur-MMD-toolkit-1.22.zip)** · **[中英双语教程 / User guide PDF](https://github.com/BrianFinch-1/cascadeur-mmd-toolkit/releases/download/v1.22/User-Guide.zh-en.pdf)** · [最新版 / Latest release](https://github.com/BrianFinch-1/cascadeur-mmd-toolkit/releases/latest) · [历史版本 / All releases](https://github.com/BrianFinch-1/cascadeur-mmd-toolkit/releases)

![cascadeur MMD toolkit 1.22](docs/images/01-cover.png)

在 Cascadeur 中为 MMD 角色和道具导入 VMD 骨骼动画，导出 FK 或 IK 动作，并按需清理生成的控制 Rig。

Import VMD skeletal motion for MMD characters and props in Cascadeur, export FK or IK animation, and remove generated control rigs when needed.

**支持 Windows x64 的 Cascadeur 2026.1.3、2026.2 系列和 2026.3 系列，包含 2026.3.2。**

**Supports Cascadeur 2026.1.3 and the 2026.2 and 2026.3 series on Windows x64, including 2026.3.2.**

请下载上方的 `cascadeur-MMD-toolkit-1.22.zip`。GitHub 自动生成的 Source code 压缩包只包含说明、教程和配图。可用 [SHA-256 校验值](SHA256SUMS.txt)核对下载文件。

Use `cascadeur-MMD-toolkit-1.22.zip` for installation. The automatic GitHub source archives contain documentation and images only. Check your files against [SHA256SUMS.txt](SHA256SUMS.txt).

## [1.22 更新 / Changes](https://github.com/BrianFinch-1/cascadeur-mmd-toolkit/releases/tag/v1.22)

- **修复 Cascadeur 2026.3.2 退出崩溃。** 关闭软件或快速切换场景时，工具集会合并重复的菜单刷新请求。
  **Fixes a crash when closing Cascadeur 2026.3.2.** Repeated menu refresh requests are grouped when scenes change.
- 改善多角色工程的绑定识别。Scene Clean 在开始复位前检查各角色的控制器绑定，遇到缺失或错误引用时会提示。
  Improves rig detection in multi-character projects. Scene Clean checks controller bindings across characters before resetting them and reports missing or incorrect references.
- 改善道具动画末尾的处理。导出保留道具骨名的 `.L` 和 `.R` 后缀，并提示无法准确写入 VMD 的骨名。
  Improves handling of the last interval of prop animation. Export preserves `.L` and `.R` suffixes on prop bones and reports names that VMD cannot store accurately.
- 改进安装和恢复时的文件冲突检查，保留安装后被其他程序修改的文件。
  Installation and recovery now check for file conflicts and protect files changed by other programs.

## 安装与恢复 / Install and restore

1. 下载并**完整解压**安装包。关闭要更新的 Cascadeur。
   Download and **extract the entire ZIP**, then close the target Cascadeur installation.
2. 双击 **Install.cmd**。粘贴直接包含 `cascadeur.exe` 的安装目录，例如 `C:\Program Files\Cascadeur26.3`，按 Enter。
   Run **Install.cmd**, enter the folder containing `cascadeur.exe`, and press Enter.
3. 若 Windows 请求管理员权限，核对路径后允许。安装成功后记下备份目录，重新启动 Cascadeur。
   Check the path before accepting any Windows administrator prompt. Keep the backup path shown after installation and restart Cascadeur.

需要恢复时，关闭对应的 Cascadeur，运行 **Restore.cmd**，输入安装时记录的备份目录。遇到文件冲突时，保留备份并确认文件来源。

To restore the previous files, close Cascadeur, run **Restore.cmd**, and enter the backup directory shown during installation. If a file conflict is reported, keep the backup and check what changed.

安装器会检查目标版本提供的脚本接口和运行环境。2026.3 系列使用 Cascadeur 自带的 Python 和 Qt。运行工具集无需单独安装 Python、Blender 或 MMD。

The installer checks the scripting interfaces and runtime provided by the selected host. The 2026.3 series uses the Python and Qt libraries included with Cascadeur. The toolkit runs without separate Python, Blender or MMD installations.

## 使用 / Using the toolkit

先打开已经保存的 `.casc` 工程，确认模型、骨架和控制器绑定正确。建议用工程副本试一小段动画。

Open a saved `.casc` project and check the model, skeleton and control bindings. Test a short clip on a working copy first.

安装包附带 Quick Rigging Tool 预设和七张参考图。用 Blender 的 MMD Tools 导入 PMX/PMD 时，取消 L/R 后缀重命名。进入 Cascadeur 的 Quick Rigging Tool，导入随包预设，核对 `pelvis` 对应「腰」、武器槽留空，再按教程检查手指、腿部与捩骨。

The ZIP includes the Quick Rigging Tool preset and seven reference images. Disable L/R suffix renaming when importing PMX/PMD with MMD Tools in Blender. Load the preset in Cascadeur, check that `pelvis` maps to 腰, leave the weapon slots empty, and verify the fingers, legs and twist bones against the guide.

- **File → Import → Import VMD**　选择模型和 VMD 文件。多选模型共用一份动作。
  Select the models and a VMD file. Selected models share the same motion.
- **File → Export → Export VMD**　选择模型、可用的 FK 或 IK 策略及保存位置。仅导出道具时直接使用道具骨骼轨道。
  Choose the models, an available FK or IK strategy and a destination. Props exported alone use their own bone tracks.
- **Scripts / Commands → cascadeur MMD toolkit → Scene Clean**　复位并移除生成的控制 Rig，保留骨架、网格和 Armature。此操作会修改工程，请先保留副本并核对确认窗口中的目标。
  Reset and remove generated control rigs while retaining skeletons, meshes and armatures. Save a copy and review the listed targets before confirming.

### 时间轴 / Timeline

导入时，目标选区的起点对应源 VMD 第 0 帧。选中第 100–160 帧将导入源第 0–60 帧。未选区时从目标第 0 帧开始。导出将选区重新编号，从第 0 帧开始，按 30 fps 处理。

The first frame of the selection receives VMD frame 0. Selecting frames 100–160 imports source frames 0–60. Without a selection, import starts at frame 0. Export renumbers the chosen range from frame 0 using a 30 fps timeline.

## 界面预览 / Interface previews

以下示例使用示意模型信息。The examples show sample model data.

### 模型选择与绑定 / Model selection and bindings

![Model picker](docs/images/02-model-picker.png)

### 人物导出策略 / Character export strategies

![FK and IK export strategies](docs/images/03-export-strategy.png)

### 场景清理确认 / Scene Clean confirmation

![Scene Clean confirmation](docs/images/04-scene-clean.png)

## 使用限制 / Limitations

- 人物动画覆盖身体、必要变形辅助骨、眼球和必要的 IK 状态。独立的头发、衣饰和表情轨道不参与人物导入导出。导出不包含相机和灯光。
  Character motion covers the body, required deformation helpers, eyeballs and necessary IK states. Separate hair, clothing and expression tracks are excluded. Export omits cameras and lights.
- 人物导入沿用已有 Rig。请检查选区边界。旧工程转换时，选区外的整数帧姿态可保留，键数量、稀疏曲线或子帧插值可能改变。叠加动画、原生循环和共享图层有兼容限制。
  Import keeps existing character rigs. Check the range boundaries. Older projects may retain poses at integer frames while key counts, sparse curves or subframe interpolation change. Additive animation, native cycles and shared layers have limitations.
- 导出提示使用场景骨架时，请用实际模型重放，检查手指、膝盖、脚踝和脚部接触。模型比例、绑定和自定义约束都会影响结果。
  If export uses the scene skeleton, replay the motion on the target model and check fingers, knees, ankles and foot contact. Proportions, bindings and custom constraints affect playback.
- 操作期间请保持当前工程和绑定不变。少数手腕辅助点接近旋转轴的模型仍可能触发校验提示。若导入提示可能保留部分动画，请保存报告并从未修改的副本重新开始。
  Keep the current project and bindings unchanged during processing. Some wrist rigs with helper points close to the rotation axis may fail validation. If import reports a partial write, keep the report and reopen an unchanged copy.
- 工具集不会转换工程格式。请使用当前 Cascadeur 版本可打开的工程。
  The toolkit does not convert project formats. Use a project supported by your Cascadeur version.

## 异常反馈 / Report a problem

如遇异常，请保留出错时的原始文件。反馈时提供工具集和 Cascadeur 版本、复现步骤、完整截图和结果窗口所列的 JSON 报告。如可分享，请一并提供复现问题所需的 CASC、PMX 和 VMD。

If an error occurs, keep the original files. Include the toolkit and Cascadeur versions, steps to reproduce, a screenshot and the JSON report shown in the result window. Where permitted, include the CASC, PMX and VMD files needed to reproduce it.

在 `%LOCALAPPDATA%\cascadeur MMD toolkit` 下查看导入报告（`bake_work`）、导出报告（`export_reports`）及日志（`toolkit.log`、`toolkit-native.log`、`toolkit-flow-trace.jsonl`）。分享前请检查文件中是否包含个人信息。

Find import reports in `bake_work`, export reports in `export_reports`, and logs under the folder above. Check for personal information before sharing files.

[第三方许可 / Third-party notices](THIRD_PARTY_LICENSES.txt)
