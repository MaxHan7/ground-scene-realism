# 游戏场景材质与灯光

给一张目标参考，再给当前实渲。这个 Skill 帮助 AI 找出两幅画面之间可以验证的材质与光照差异，例如湿地为何读成白漆、釉面和油木为什么像同一种塑料，或同样是暖灯，室内为何失去暗部层次。只有成图时，也能先做视觉诊断。

[阅读 Skill](SKILL.md) · [近景材质试验](references/close-surface-tests.md) · [方法与出处](references/method-and-sources.md)

## 安装

克隆或下载本仓库，把含有 `SKILL.md` 的目录命名为 `ground-scene-realism`，放进项目的 `.agents/skills/` 或个人 Codex 技能目录。

## 使用示例

> 用 $ground-scene-realism 对照这张概念图与实渲。铜仍显得像塑料，湿处也看不出底纹。先指出图里哪两处能区分材质问题和反射环境问题，再在已给的工程里改一版，用同机位回看。

已确认的灰模若存在穿插、缺少厚度或支撑悬空，可以单独用建模 Skill 还原对应截面。[Blender 参考图特征还原](https://github.com/MaxHan7/rebuild-blender-features)
