# video-production skill

白底黑白线条风格的视频制作工作流 skill：
分镜 → 关键帧 → 5 秒示意片 → 全片 → 合入自录音频，每个阶段都需用户确认。
工具：HyperFrames / Remotion（按需求推荐，用户确认）。

## 结构

    video-production/
    ├── SKILL.md
    ├── references/
    │   ├── tool-selection.md
    │   ├── style-guide.md
    │   ├── storyboard-template.md
    │   └── audio-guide.md
    └── assets/character/narrator_front.png

## 使用

将 `video-production/` 文件夹放入 Claude Code 的 skills 目录
（项目级：`.claude/skills/`，用户级：`~/.claude/skills/`），
对 Claude 说"制作视频"即可触发。
