# 工具选择：HyperFrames 还是 Remotion

## 默认推荐：HyperFrames
本项目的风格（白底、SVG 线条、描边绘制动画）与 HyperFrames
（HTML + CSS + GSAP，渲染为 MP4）高度契合。
除非出现下列情况，否则默认推荐 HyperFrames。

## 改为推荐 Remotion 的情况
满足任一条，就应推荐 Remotion，并说明理由：
- 视频需要大量可复用的 React 组件或复杂的状态逻辑
- 视频由数据驱动，需要根据数据批量生成多个版本
- 用户已有 Remotion 工程，需要在其基础上修改
- 用户明确指定使用 Remotion

## 给用户的推荐格式
1. 推荐的工具
2. 理由（结合本次视频的具体内容，1–2 句）
3. 备选方案及其取舍
4. 请用户确认

## 注意
- 两个工具均已安装，可直接使用。
- 使用 HyperFrames 时，先调用 /hyperframes 读取其规范，再动手；
  命令行操作（init、preview、render）使用 /hyperframes-cli。
- 工具一经用户确认，后续阶段不得更换；确需更换时，先说明原因并重新确认。
