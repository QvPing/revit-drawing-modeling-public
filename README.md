# Revit 图纸建模 | Drawing to Revit

面向 Codex 的中文技能，适用于从工程图纸建立模型、续作和交付核验。涵盖混凝土、原生钢筋、钢构件和预埋件。

## 安装

把仓库克隆到 Codex 的技能目录下，文件夹名应与技能名一致。若目标目录已有同名技能，请先比较内容。

```sh
git clone https://github.com/QvPing/revit-drawing-modeling-public.git ~/.codex/skills/revit-drawing-modeling
```

重启 Codex 或重新加载技能。使用自定义 CODEX_HOME 时请调整目标路径。其他工具可直接阅读 [SKILL.md](SKILL.md)。

## 从只读核对开始

> 使用 $revit-drawing-modeling 核对我提供的结构图和剖面图，列出尺寸出处、冲突和未确定项。先不要修改模型。

实际读写需要兼容的 Revit 环境、已授权的连接方式及目标模型。技能只提供工作流程，不包含软件、连接器、工程文件或执行授权。先在可恢复副本上检查单位、坐标、宿主和事务回滚。

1. [图纸和几何](references/drawings-and-geometry.md) — 建立尺寸依据，判断哪些细节需要复核。
2. [Revit 与 Dynamo](references/revit-dynamo.md) — 检查连接和文档路径，分批写入及恢复。
3. [核验与交付](references/verification.md) — 比对原生模型和基线，记录检查覆盖范围。
4. [支座板练习](references/example.md) — 手算体积并模拟一次修订。

示例仅供学习。涉及设计、加工或施工的结论需由负责工程师复核。

