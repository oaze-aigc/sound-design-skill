<div align="center">

# 🎵 音效设计 Skill

**给画面配上对的声音：先列声音清单，再逐个找/做/调，最后混到一起。**

![触发词](https://img.shields.io/badge/触发词-帮我设计音效-1f6feb?style=for-the-badge)
![Muse](https://img.shields.io/badge/Muse-Skill-8957e5?style=for-the-badge)
![License](https://img.shields.io/github/license/oaze-aigc/sound-design-skill?style=for-the-badge&color=07c160)
![Stars](https://img.shields.io/github/stars/oaze-aigc/sound-design-skill?style=for-the-badge&color=f0b429)

</div>

---

## 这是什么

一个给 Muse 用的**音效设计标准 Skill**（百个 Skill 计划 · 音频音乐类）。触发词：**「帮我设计音效」**。

它把流程写死成可复现的工作流：先讲边界、一次问清需求、按步骤执行、交付前逐项验收——不靠临场发挥，不硬承诺做不到的事。

## 安装

把仓库链接发给你的 Muse，说一句：

> 学这个 skill：https://github.com/oaze-aigc/sound-design-skill

或手动安装：

```bash
git clone https://github.com/oaze-aigc/sound-design-skill.git
cp -r sound-design-skill ~/workspace/custom-skills/sound_design
```

## 使用

装好后直接说触发词，例如：

- 「帮我设计音效：30 秒动画短片，列声音清单并给素材方案。」
- 「帮我设计音效：App 需要一套 UI 点击和成功提示音，科技感。」
- 「帮我设计音效：恐怖短视频，要氛围底噪和惊吓点，但别太吵。」

## 工作流一览

- **第一步：列声音清单（Cue Sheet）**：按时间点逐条列：画面事件、需要的声音、情绪功能、时长、优先级。
- **第二步：获取素材三条路**：①免版税音效库（查授权）②自己录（手机+安静环境，拟音 Foley：脚步、翻书、敲击都可自制）③AI 生成（写清声源、材质、距离、情绪）。
- **第三步：加工调制**：裁剪到事件长度、淡入淡出、变调/变速改变大小感、加混响匹配空间（小房间短混响、大厅长混响）、EQ 去掉刺耳频段。
- **第四步：混音摆放**：人声/对白永远第一；环境底噪铺底不抢戏；动作音效对齐画面帧；强调音效留出呼吸感不要连环轰炸。
- **第五步：交付与归档**：交付分轨音效包（命名规范：场景_事件_版本）+ 混音成片（如需）+ 素材来源/授权表，方便复用与查版权。

## 适合谁

- 给短视频/动画/游戏配音效的创作者
- 需要 UI/提示音/转场音的产品与剪辑
- 想系统学音效思路的新手

## 边界（实话版）

- **素材版权**：音效库素材看清授权（商用/署名/禁止转售原始文件）；影视游戏原声音效不能直接扒来商用。
- **AI 生成音效的边界**：生成音效可能不像、带杂音、时长不对，要逐个试听筛选，不承诺一次到位。
- **响度与听感安全**：突发大音量音效（爆炸/尖叫）要控制峰值，别吓观众也别爆音；耳机党友好是基本礼貌。
- **不做误导性音效**：不制作冒充警报、系统提示、他人语音的欺骗性声音用于误导用户。

## 文件说明

- `SKILL.md`：Skill 本体（name: `sound_design`）
- `skills/sound-design/SKILL.md`：镜像，兼容按目录发现 Skill 的工具
- `skill.yaml`：元数据（版本 0.1.0）
- `CHANGELOG.md`：版本记录

## License

MIT © 2026 oaze-aigc（小羊）
