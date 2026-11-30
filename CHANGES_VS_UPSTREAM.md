# 相对原仓库（Acrab-Agentic-Labs/AppSim）的改动与修复记录

本仓库基于上游 `Acrab-Agentic-Labs/AppSim`（`v1.0.0` / `278b431`）维护。本文档记录本团队相对原仓库新增的改动与修复，旨在消除执行框架和截图呈现引入的非模型失败，使评测结果真实反映 GUI Agent 的能力上限。

## 2026-11-30：M3A 执行器、SoM 标号与输入/滚动行为修复

### 修复背景
在 Bilibili 与 YouTube 12 族 96 题的人工失败复核中，发现多起并非模型能力受限、而是 M3A 执行层缺陷导致的失败：
1. **Linux 下 SoM 标号退化为 10px 点阵字体**：`m3a_utils.py` 原硬编码了 macOS 字体路径 `/System/Library/Fonts/Helvetica.ttc`，在 Linux 评测机上必然异常回退到 Pillow 10px 默认点阵字体；叠加默认 JPEG `quality=75`（4:2:0 色度子采样糊掉红字），模型在 1080×2400 截图上难以辨认标号（对照实验：Qwen4 Max 单步选框准确率 27/32 = 84.4% → 放大字体后 32/32 = 100.0%）。
2. **SystemUI 状态栏与三键导航栏污染元素列表**：`u2_env.py` 将 `com.android.systemui` 的无文本 `Home` 容器编入 `ui_elements`，导致其 JSON 属性与 Compose 搜索框几乎一致，模型在搜索页曾误选 `Home` 按钮直接退出 App。
3. **`scroll up` 误拉 Android 系统通知栏**：`action_executor.py` 滚动起点为 `top + 48`（当 `top=0` 时位于 `y=48`，处于系统状态栏内），向上滚动（手指向下滑）会反复拉下通知/快捷设置面板。
4. **`input_text` 二次输入拼接旧文本**：`action_executor.py` 先点击聚焦（取消已有文本选中状态）再调用默认 `clear=False` 的 `send_keys`，导致搜索框第二次输入时把新旧关键词拼在一起；且在无软键盘的 FastInputIME 下模型难以手动清空。

### 具体改动清单

| 文件 | 改动说明 |
|---|---|
| `src/appsim/agents/m3a_agent/m3a_utils.py` | 1. 新增 `_load_font()`，优先加载 Linux Bold TrueType 字体（LiberationSans / DejaVuSans / FreeSans，兼容 macOS 回退），字号提升至 28px；<br>2. 新增两阶段批量标记函数 `add_ui_element_marks()`：先绘制全部边界框，再在顶层绘制白字红底高对比数字标牌（并钳制在屏幕范围内），避免后画框线遮挡已有标号。 |
| `src/appsim/agents/m3a_agent/m3a_agent.py` | 调用 `add_ui_element_marks()` 替代逐元素循环重复转换 PIL 图像的单阶段绘制。 |
| `src/appsim/agents/m3a_agent/openai_wrapper.py` | `image_to_jpeg_bytes()` 改为 `quality=95, subsampling=0`（4:4:4 采样），消除红白标号色度模糊。 |
| `src/appsim/agents/m3a_agent/u2_env.py` | `_get_ui_elements()` 过滤顶部 8% 状态栏与底部 8% 三键导航栏范围内的 `com.android.systemui` 节点，保留屏幕中部可能出现的系统弹窗。 |
| `src/appsim/agents/m3a_agent/action_executor.py` | 1. `_execute_input_text()` 改为 `send_keys(text, clear=True)`，输入前自动清空原文本；<br>2. `_execute_scroll()` 对垂直滚动（`up`/`down`）施加安全边距钳制（顶部避开 `max(160px, 12% 屏高)`，底部避开 `min(屏高-180px, 88% 屏高)`），杜绝误拉通知栏或触碰底部导航栏。 |
| `src/appsim/agents/m3a_agent/prompt.py` | 同步更新 `input_text` 动作说明，明确其会自动清空原有文本后输入并回车，避免模型尝试手动删字或误触输入法工具栏。 |

### 验证记录
- **SoM 对照实验（Qwen4 Max，128 次调用）**：原基线 27/32（84.4%）→ 28px 字体 + 4:4:4 + 过滤 SystemUI 后 32/32（100.0%）。
- **确定性 GUI 验收**：验证 `scroll up`（全屏及 `index=0`）不再拉出通知栏，验证 YouTube/Bilibili 搜索框二次 `input_text` 完整替换旧文本。
- **端到端实机回归**：配合 `AppSim-Youtube` 与 `AppSim-BiliBili` 的 `fix/video-community-bugs` 修复版，原先失败的 24 道视频扩展题在 Qwen4 Max 上达到 **24/24（100%）** 首次通过。
