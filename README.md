# cascadeur MMD toolkit

**最新正式版 / Latest stable release: [查看最新版 v1.2 · Latest Release](https://github.com/BrianFinch-1/cascadeur-mmd-toolkit/releases/latest)**

**[下载 v1.2 安装包 / Download Installer ZIP](https://github.com/BrianFinch-1/cascadeur-mmd-toolkit/releases/download/v1.2/cascadeur-MMD-toolkit-1.21.zip)** · **[中英使用教程 / User Guide PDF](https://github.com/BrianFinch-1/cascadeur-mmd-toolkit/releases/download/v1.2/User-Guide.zh-en.pdf)** · [历史版本 / All releases](https://github.com/BrianFinch-1/cascadeur-mmd-toolkit/releases)

![cascadeur MMD toolkit 1.21 release cover](docs/images/01-cover.png)

面向 Cascadeur 的 MMD 骨骼动画工具集，支持 VMD 导入、VMD 导出和生成 Rig 清理。

An MMD skeletal animation toolkit for Cascadeur, with VMD import, VMD export and generated-rig cleanup.

**兼容最新版 Cascadeur 2026.3（Windows x64），也支持 2026.1.3 和 2026.2 系列。** 安装器按宿主实际脚本接口选择路线。旧版所需的最小 Python/Qt 绑定已包含在安装包内，无需另装 Python、Blender、MMD 或桥接插件。

**Supports the latest Cascadeur 2026.3 on Windows x64, alongside 2026.1.3 and the 2026.2 series.** The installer selects the route using the host scripting interfaces. Required minimal legacy bindings are bundled; no separate Python, Blender, MMD or bridge plugin is needed.

请下载上方安装包；GitHub 自动生成的 Source code 压缩包只包含此发布仓库的说明和文档，不是插件安装包。

Use the installation ZIP above. GitHub's automatic Source code archives contain only this distribution repository's documentation, not the plugin installer.

## 功能 Features

- **Import VMD**：选择已识别的 MMD 人物或受支持道具，将 VMD 骨骼动作写入时间轴。一次选择多个模型时，它们共用同一份 VMD。Import skeletal motion into detected characters or supported props. Multiple models selected together share the same VMD.
- **Export VMD**：从场景实际骨骼运动导出，人物可根据骨架条件选择 FK 或 IK；多模型分别输出。Export evaluated skeletal animation, with FK/IK choices where supported and separate files for multiple models.
- **Scene Clean**：在当前帧复位检测模型的控制器，再移除生成 Rig，保留网格、骨架和 Armature。Reset controls at the current frame and remove generated rigs while retaining meshes, skeletons and armatures.

## 1.21 更新 Changes

- **新增最新版 Cascadeur 2026.3 兼容。** 使用宿主自带的脚本接口、Python 和 Qt，沿用原有菜单与操作流程。 **Adds support for the latest Cascadeur 2026.3.** Uses the host scripting APIs, Python and Qt with the existing menus and workflow.
- 修复 2026.3 因骨骼绑定接口迁移导致的 VMD 导入失败。 Fixes VMD import failures caused by relocated bone-binding APIs in 2026.3.
- 改善缺少匹配 PMX 时精简骨架的腿部动作还原，继续使用原有 Rig 和控制器。 Improves leg motion on simplified rigs when a matching PMX is unavailable and retains the existing rig and controllers.

### 1.2

人物 VMD 导入沿用已有 Rig 和控制器绑定，并保留选区外动画。人物骨骼导入和导出覆盖身体、必要变形辅助骨与眼球。

Character VMD import keeps the existing rig and controller bindings and preserves animation outside the selected range. Character skeletal import and export cover the body, required deformation helpers and eyeballs.

改善多角色和道具的处理。道具导入遇到未完成写入时会报告具体结果。

Improves multi-character and prop handling. Prop import reports when a write does not complete.

FK 导出保留独立承担蒙皮权重的普通脚尖，并为单侧腿模型写入已有脚部 IK 的关闭状态。导出入口和保存框的定位与关闭行为也已修复。

FK export preserves ordinary toe bones with independent skin weights and writes disabled foot IK states for single-sided rigs. This release also fixes where the export command appears and how the save dialog closes.

### 1.12

修复旧 Rig 首次迁移时要求从第 0 帧覆盖全部已有动画的问题。可从所选目标帧段导入，短片段导入保留后续原动画，重复分段及原动画尾部之后的导入也受支持。

Fixes the old-rig migration restriction that required replacing all existing animation from frame 0. Import into a selected target interval, keep the remaining animation after a short import, and import successive segments or beyond the original timeline end.

保留区间外整数帧的实际动作及原有 IK/FK、固定标记。原生控制通道转换时，区间外可能补入逐帧烘焙键并将稀疏曲线变为 Fixed/Step；原曲线形状、子帧插值与键数量不保证不变。请先使用工程副本。

Preserves original evaluated poses at integer frames outside the import interval and existing IK/FK and fixation settings. Native-channel conversion may insert baked keys outside the interval and replace sparse curves with Fixed/Step sampling; original curve shapes, subframe interpolation and key counts are not guaranteed. Use a project copy first.

### 1.11


保留导入时间轴原有 IK/FK 与固定状态；修复旧宿主可选接口缺失导致的导入失败，以及导入后验证额外触发求解、改变姿态并报告失败的问题。升级后请重新启动 Cascadeur，必要时在原工程副本重新导入。

Import preserves existing timeline IK/FK and fixation settings. This update fixes missing optional APIs on legacy hosts and an extra solve during verification that could alter baked poses and report failure. Restart Cascadeur after updating; re-import into an original project copy when needed.

已验证 Cascadeur 2026.1.3、2026.2 系列和 2026.3 的对应安装路线。安装与运行检查实际 API、所需符号和 ABI，必要能力不足会报告具体原因。

Installation routes have been verified for Cascadeur 2026.1.3, the 2026.2 series and 2026.3. Installation and runtime check actual APIs, required symbols and ABI, with specific errors for missing requirements.

## 安装 Install

1. **完整解压下载的 ZIP，再进入解压后的文件夹；不要在压缩包内直接双击 Install.cmd。** Extract the entire ZIP and open the extracted folder. Do not run Install.cmd from inside the archive.
2. 关闭准备安装插件的 Cascadeur。Close the Cascadeur installation you intend to update.
3. 双击 **Install.cmd**。Double-click **Install.cmd**.
4. 粘贴直接包含 **cascadeur.exe** 的安装根目录并按 Enter，例如 `C:\Program Files\Cascadeur`。Paste the installation root containing **cascadeur.exe** and press Enter.
5. 如有管理员权限提示，核对路径后允许。等待安装成功，保留备份目录，再重新启动 Cascadeur。Allow administrator access if requested after checking the path. Wait for success, keep the backup path and restart Cascadeur.

安装窗口在成功、失败、取消后均保持显示，按提示按键关闭。需要恢复安装前文件时，关闭对应 Cascadeur，双击 **Restore.cmd** 并输入原备份目录。

The console remains open after success, failure or cancellation. To restore previous installation files, close Cascadeur, run **Restore.cmd** and enter the original backup directory.

## 使用 Use

随安装包提供 Quick Rigging Tool 绑定预设和七张参考图，使用步骤见双语教程。

The installer ZIP includes the Quick Rigging Tool preset and seven reference images. Follow the bilingual guide for setup.

- 导入：**File → Import → Import VMD**，选择模型，再选择 VMD。Import: choose the model, then the VMD.
- 导出：**File → Export → Export VMD**，选择模型、可用的 FK/IK 策略及输出位置。Export: choose models, an available strategy and a destination.
- 清理：**Scripts / Commands → cascadeur MMD toolkit → Scene Clean**。执行前保留工程副本，确认窗口中列出的目标范围。Keep a project copy and review the confirmation before cleaning.

先准备好 MMD 模型、骨架和有效控制绑定，并打开具有已保存路径的 `.casc` 工程。此工具不会自动为任意网格制作人物 Rig。

Prepare the MMD model, skeleton and valid control bindings, then open a `.casc` project with a saved path. The toolkit does not automatically rig arbitrary meshes.

导入选区的起点对应 VMD 第0帧，不会变速拉伸。例：选中100–160帧，会导入源0–60帧。未选区时从目标0帧开始。导出将所选片段重新编号为0帧起，按30 fps约定处理。

The import range starts at source VMD frame 0 without time stretching. Selecting target frames 100–160 imports source frames 0–60. With no selection, import starts at target frame 0. Export renumbers the selected clip from 0 and follows a 30 fps convention.

## 界面预览 Interface previews

以下为插件界面示例，模型信息为示意数据。Interface examples below use illustrative model data.

模型选择与绑定信息 / Model selection and binding details

![Model picker](docs/images/02-model-picker.png)

人物FK/IK导出策略 / Character export strategy

![FK and IK export strategies](docs/images/03-export-strategy.png)

Scene Clean执行前确认 / Confirmation before removing generated rigs

![Scene Clean confirmation](docs/images/04-scene-clean.png)

## 注意 Notes

- 人物导入沿用已有 Cascadeur Rig 和控制器绑定。导入选区外保留原有关键帧、姿态和 FK/Free 等标记。建议在工程副本中检查选区边界。叠加动画、原生循环和混入无关对象的共享层有兼容限制。 Character import keeps the existing Cascadeur rig and controller bindings. Existing keys, poses and markers such as FK/Free outside the import range are preserved. Check the selection boundaries in a project copy. Additive animation, native cycles and layers shared with unrelated objects have compatibility limits.
- 人物导入和导出处理身体、必要变形辅助骨与眼球。头发、衣饰等独立次要运动不在人物处理范围内。导入保留工程中已有的这些次要轨道。道具使用独立的骨骼处理方式。 Character import and export cover the body, required deformation helpers and eyeballs. Independent secondary motion such as hair and clothing is outside the character scope. Import preserves those existing project tracks. Props use their own skeletal processing.

- 少数手腕辅助点与旋转轴近乎共线的角色可能在导入时触发控制器校验失败。收到「场景中可能保留部分动画」提示时，请保留报告，并从未修改的工程副本重新开始。 Some rigs with wrist helper points nearly collinear with the rotation axis can fail controller validation on import. If the result warns of partial animation, keep the report and reopen an unchanged project copy.
- 安装器检查宿主 Python、Qt、NumPy 及官方脚本接口。2026.3 使用宿主自带的运行环境。 The installer checks the host Python, Qt, NumPy and official scripting APIs. The 2026.3 integration uses the host runtime.
- 插件不会转换 Cascadeur 工程格式；旧版无法打开的新版场景仍需兼容版本保存的工程。The toolkit does not convert project formats. Use a project supported by your host version.
- 主要范围为骨骼动画和必要 IK 状态；不导出表情、相机或灯光。Export covers skeletal animation and necessary IK states, not morphs, cameras or lights.
- 不同模型的层级、比例、初始姿势和附加变换会影响动作效果。新模型先测试短片段，再检查手指、膝盖、脚踝及脚部接触。Model differences affect playback; test a short clip and inspect the result.
- 若提示“已按场景骨架导出”，说明候选 PMX 未能完整匹配；请在原目标模型上检查重放，尤其是辅助骨和自定义约束。If export reports that the scene skeleton was used, the candidate PMX could not be fully matched. Check playback on the destination model, especially helper bones and custom constraints.
- Scene Clean 会改变工程并移除生成控制器，不是每次导入/导出后的必做步骤。Scene Clean changes the project and is optional, not a routine post-export requirement.
- 操作期间不要切换工程、改绑骨架或编辑动画。出现部分成功/部分动画提示时，按报告逐模型检查。Avoid scene edits during processing and inspect partial-result reports.

## 异常反馈 Report a problem

请联系发布者，说明插件版本、Cascadeur版本和复现步骤，并附上：**出现报错的CASC工程、该模型原版PMX、对应VMD，以及完整报错截图、JSON报告和日志**。请保留原始故障文件，便于重现。

Contact the author with the toolkit version, Cascadeur version and reproduction steps. Include the **failing CASC project, original PMX model, relevant VMD, full error screenshots, JSON reports and logs**.

日志与报告位于 `%LOCALAPPDATA%\cascadeur MMD toolkit`：导入报告在 `bake_work`，导出报告在 `export_reports`；主要日志为 `toolkit.log`、`toolkit-native.log` 和 `toolkit-flow-trace.jsonl`。优先提供报错窗口显示的具体报告文件。

Logs and reports are under the directory above. Prefer the exact report identified by the error window.

运行依赖的第三方许可见 [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)。

See [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) for third-party dependency notices.
