---
name: three-stage-academic-ppt
description: "Execute the user's three-stage academic PowerPoint workflow from uploaded papers, reports, text materials, and visual references: generate four image-based slide-overview concepts, turn the selected concept into an image-based PPTX, then reconstruct it as a visually faithful and substantially editable PPTX. Use when the user says '按照我的skill生成ppt', '使用我的PPT Skill', invokes $three-stage-academic-ppt, or requests this saved three-stage PPT workflow."
---

# 三阶段学术 PPT

严格执行用户保存的三阶段工作流。将 `references/` 中的阶段指令视为权威要求，不得用摘要替代原文要求。

## 调用依赖

- 第一、第二阶段必须调用 `image_gen`；不得用 Python、PowerPoint 默认图形或其他绘图方式冒充图像生成结果。
- `image_gen` 不提供具体模型名称选择参数。调用其最新可用模型，但不得声称已核验后台模型明确命名为 “Image 2”。
- 创建、组装、重建和验证 PPTX 时，同时使用已安装的 `presentations:Presentations` Skill，并遵守其实现和逐页 QA 要求。
- 只依据用户资料制作内容；除非用户明确要求检索，否则不要擅自联网补充研究内容。

## 判断当前阶段

1. 新任务默认从第一阶段开始。
2. 已有用户选定的第一阶段方案时，从第二阶段继续。
3. 已有通过检查的图片型 PPTX 时，从第三阶段继续。
4. 用户明确指定阶段时，直接执行该阶段，但先确认所需输入是否齐全。

## 第一阶段：内容规划与视觉方案预览

完整读取并执行 [stage-1-preview.md](references/stage-1-preview.md)。

- 根据资料体量、汇报逻辑和用户要求灵活确定页数。
- 输出四套视觉主题不同的幻灯片浏览视图式缩略预览。
- 每套方案覆盖该方案规划的全部页面；四套方案采用一致的内容结构和页数，以便比较视觉方向。
- 输出预览后停止，等待用户明确选择。选择前不得生成最终 PPTX。

## 第二阶段：生成图片型 PPTX

用户选择方案后，完整读取并执行 [stage-2-image-deck.md](references/stage-2-image-deck.md)。

- 使用选定方案作为视觉基准，逐页生成 16:9 幻灯片图像。
- 强制逐页检查文字、数字、图表、裁切、清晰度和风格一致性；不合格页面必须重新生成。
- 将每张图像铺满对应 PowerPoint 页面，按汇报顺序生成图片型 PPTX。
- 明确告知用户：此版本只能整体调整页面图片，内部元素不可拆分编辑。
- 图片型 PPTX 通过检查后继续第三阶段；用户明确只需要图片型版本时停止。

## 第三阶段：混合重建可编辑 PPTX

完整读取并执行 [stage-3-editable-deck.md](references/stage-3-editable-deck.md)。

- 禁止把整页图片直接作为最终可编辑版本。
- 采用“复杂视觉保真 + 主要文字可编辑”的混合还原策略。
- 逐页渲染重建结果，与第二阶段页面图像进行视觉对照并迭代。
- 视觉对照后，若复杂区域经原生重建仍明显不一致，允许从第二阶段页面局部截图或裁切，清晰化后按原位置回填；不得以此替代主要可编辑文字、关键数字和基础形状。
- 合并全部页面，输出一个完整的 16:9 可编辑 PPTX。
- 最终说明原生可编辑元素、图片素材、保留为图片的文字，以及视觉近似数据。

## 强制检查点

- 不得跳过第一阶段后的用户选稿确认。
- 不得把图像模型生成的文字、科研数字或图表视为天然正确。
- 不得承诺无法验证的绝对 100% 还原；将其作为最高质量目标，并如实说明字体、栅格图像和复杂视觉造成的限制。
- 发现错字、漏字、乱码、数字错误、溢出、重叠、明显位置漂移或视觉差异时，继续修正后再交付。
