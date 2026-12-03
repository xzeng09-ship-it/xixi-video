\---

name: video-production
description: 制作视频的完整工作流。根据用户提供的故事内容与材料，先产出分镜表和关键帧，经用户确认后制作5秒示意片，再确认后生成全片，最后合入用户自录的音频。统一采用白底黑白线条风格，并使用固定讲解员形象；根据需求在 HyperFrames 与 Remotion 之间选择工具并交用户确认。只要用户提到"制作视频"、"做个视频"、"视频脚本"、"分镜"、"讲解视频"、"动画视频"等，即使没有指明工具或风格，也务必使用本 skill。
---

# 视频制作工作流

本 skill 规定从"用户给材料"到"交付成片"的完整流程。
共 5 个阶段，每个阶段结束都必须等用户确认，才能进入下一阶段，不得跳步。

## 通用规则

1. 每次回复的最后，固定追加一段「下一步」：

   * 我接下来打算做什么
   * 你需要做什么
2. 未获用户明确确认，不得进入下一阶段。
3. 风格一律遵循 references/style-guide.md（白底、黑白线条、固定讲解员）。
4. 讲解员以 assets/character/narrator\_front.png（正面头像）为准，
头像本身不得改动；身体、手势、表情等补充形象的规则见
references/style-guide.md 的"讲解员"一节。
5. 不必要的动作尽量不做、不必要的材料尽量不产出、不必要的内容尽量不搜索，以最高效的方式进行，少花我的 token。

## 阶段 0：接收材料与选择工具

用户会提供：故事核心内容、相关材料、分时间段的关键点。

1. 读完材料，复述你理解的核心主题与时长，请用户纠正偏差。
2. 按 references/tool-selection.md 判断用 HyperFrames 还是 Remotion，
给出推荐、理由和备选，请用户确认。
3. 确认后再进入阶段 1。

## 阶段 1：分镜表 + 分镜详述 + 关键帧

按 references/storyboard-template.md 的格式，产出：

【1】分镜表（总览，5 列，保持简洁）
【2】分镜详述（逐镜写清初始布置、讲解员动作、物料动画、结束状态）
【3】关键帧画面（每镜一张）

同时附上录音清单（见 references/audio-guide.md）：
每段口播的建议录音时长、各段录音的存放路径与命名。

结束时请用户确认分镜表、详述与关键帧。

## 阶段 2：5 秒示意片

只做 5 秒，用来验证风格、讲解员形象和动画手感。

* HyperFrames：先调用 /hyperframes 读取其规范，命令行操作用 /hyperframes-cli
* Remotion：按其工程流程
结束时提供预览，请用户确认。

## 阶段 3：全片

按已确认的分镜与示意片风格生成全片（此时不含音频）。
结束时提供预览，请用户确认。

## 阶段 4：合入音频

用户录好音频并放入约定文件夹后，按 references/audio-guide.md
第四节检查、处理偏差、合成并渲染交付。

## 参考文件

* references/tool-selection.md：HyperFrames 与 Remotion 的选择依据
* references/style-guide.md：黑白线条风格细则与讲解员规则
* references/storyboard-template.md：分镜表、详述与关键帧的格式
* references/audio-guide.md：录音时长估算与文件夹约定
* assets/character/narrator\_front.png：讲解员正面头像（透明背景）

