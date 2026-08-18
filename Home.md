# 装修配色与材料设计 Wiki

> 一个基于 WorkBuddy 的装修配色 Skill，输入户型图+风格偏好，输出全屋统一配色方案、材料清单和立面示意图。

## 这个 Skill 解决什么问题

装修配色是新手最容易踩坑的环节。常见错误：

- 每个房间用不同墙漆色，导致全屋割裂
- 选色靠想象，到店看到色卡才发现色差
- 不知道地面、柜门、墙面怎么配才协调
- 选完才发现某处用光面砖沾水会滑、某处用麻面岩板会渗油

本 Skill 把"墙浅→地中→家具深"+60/30/10 配色法则+光面/麻面决策矩阵固化成可复用的工作流，配合可视化输出（色卡图、立面图、采购清单），让你拿到的方案能直接去建材店对照采购。

## 核心原则（5 条）

1. **墙浅→地中→家具深**：竖向空间的色彩层次，逆向使用会头重脚轻
2. **60-30-10**：主色 60% 全屋统一，辅色 30% 同色系不同深浅，点缀色 10% 微调
3. **全屋统一基底**：墙漆、地板、柜门三大面各只用一款，不分房间
4. **功能优先定质感**：沾水→麻面，沾油→光面，被刮→麻面，要反光→光面
5. **灯光分层**：每间房至少三回路（主灯 4000K + 氛围灯 3000K + 阅读灯 3000K）

## 目录

- [快速开始](Quick-Start) — 3 步上手
- [色号速查](Color-Codes) — 立邦/多乐士常用色号库
- [表面质感决策](Surface-Texture) — 光面 vs 麻面，怎么选
- [风格模板](Style-Templates) — 5 种主流风格完整配色
- [图纸类型识别](Drawing-Types) — 3D/效果图/CAD 怎么读
- [常见避坑](Common-Mistakes) — 10 条最常犯的错误
- [地区适配](Regional-Tips) — 华南/华东/华北材料选择
- [实战案例](Real-Example) — 真实户型改造方案

## 仓库文件对照

| 文件 | 内容 |
|------|------|
| [SKILL.md](https://github.com/RichardWinters/renovation-color-design/blob/main/SKILL.md) | Skill 工作流（AI 视角） |
| [color_database.md](https://github.com/RichardWinters/renovation-color-design/blob/main/references/color_database.md) | 完整色号库（50+） |
| [design_principles.md](https://github.com/RichardWinters/renovation-color-design/blob/main/references/design_principles.md) | 设计原则与避坑（AI 视角） |

## 适用人群

- 拿到户型图、想出装修配色方案的业主
- 装修公司设计师需要快速给客户出方案
- 二次装修想换风格、不确定怎么改的人

## 版本

- v1.0（2026-08）：核心配色法则 + 5 种风格模板 + 表面质感决策