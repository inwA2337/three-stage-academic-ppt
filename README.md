# Three-Stage Academic PPT

一个面向 Codex 的三阶段学术 PowerPoint 工作流：先生成四套视觉方案供用户选择，再生成图片型 PPTX，最后重建为主要内容可编辑的 PPTX。

## 工作流程

1. **视觉方案预览**：读取论文、报告、文字材料和参考风格图，使用 `image_gen` 生成四套完整幻灯片浏览视图；四套方案采用相同内容结构和页数。
2. **图片型 PPTX**：用户选定方案后，逐页生成 16:9 幻灯片图像，并将页面图像组装为 PowerPoint。
3. **可编辑 PPTX**：采用“复杂视觉保真 + 主要文字可编辑”的混合策略，重建文本、基础图形、箭头、表格和简单图表，并逐页渲染对照。

第一阶段结束后必须等待用户选稿，不能自动跳到最终 PPTX。

## 安装

### 让 Codex 安装

在 Codex 中发送：

```text
请安装 GitHub 仓库 inwA2337/three-stage-academic-ppt 中
skills/three-stage-academic-ppt 路径下的 skill。
```

### 使用内置 skill installer

Windows PowerShell：

```powershell
python "$env:USERPROFILE\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo inwA2337/three-stage-academic-ppt `
  --path skills/three-stage-academic-ppt
```

macOS / Linux：

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo inwA2337/three-stage-academic-ppt \
  --path skills/three-stage-academic-ppt
```

安装完成后，在下一轮对话中即可使用。

## 使用示例

```text
使用 $three-stage-academic-ppt，根据我上传的论文和参考图片制作学术汇报PPT。
先完成第一阶段，给我四套完整视觉方案预览。
```

用户选定方案后：

```text
我选 A，继续第二和第三阶段。
```

## 运行依赖

该 skill 依赖 Codex 环境提供：

- `image_gen`：第一、第二阶段的图像生成；
- `presentations:Presentations`：PPTX 创建、编辑、渲染与逐页质量检查。

仓库不包含模型、PowerPoint 模板、字体、论文或用户数据。

## 质量边界

- 图片型 PPTX 的页面内部元素不可拆分编辑；
- 图像模型生成的文字、科研数字和图表必须逐页核验；
- 可编辑版以视觉保真和主要文字可编辑为目标，但不承诺无法验证的绝对 100% 还原；
- 字体缺失、栅格化素材及复杂光影可能限制完全拆解。

## 仓库结构

```text
skills/three-stage-academic-ppt/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── stage-1-preview.md
    ├── stage-2-image-deck.md
    └── stage-3-editable-deck.md
```

## License

[MIT](LICENSE)
