# Scarlet Strait

![动画预览](preview.gif)

[有声短片](demo.mp4) · [大图](example.png) · [创作提示](prompts.md)

红帆船从海蚀拱门的阴影中驶出。留意掠过帆索的白鸥，等它再从水面抬头，喙中多了一点金色。

### 用同一帧看三种画面

短片长五秒，768 × 448，每秒 24 帧，共 120 帧。按 Harbor 回到开头，Open sea 定位到 4.50 秒。试着在 2.63 秒附近切换下排按钮。切换时画面暂停在同一帧，按 Play 可以播放当前视图。

- Film 是成片。可以看清舱灯、帆骨、尾流和入水的浪花。
- Distance 用灰度示意远近，越亮越近。近处白鸥掠过船身，水面有明暗过渡。这是手工设定的空间层次，没有物理单位。
- Regions 用颜色分区。红色为船，黄色为鸟与鱼，蓝绿色为水，紫色为山，绿色为岩拱，蓝色为天空。边缘做了抗锯齿。

按 Save PNG 暂停并保存当前视图。文件名最后两个数字分别表示视图编号（0、1、2）和从零开始的帧号。保持进度不动，依次导出三张图。光晕和倒影只在成片中表现，另两张按物体绘制。

### 单独试用研究模型

[研究代码](https://github.com/KlingAIResearch/WorldFlow)介绍了如何从英文描述生成场景状态，再用不同渲染器读取这份状态。另行试用时，可从创作提示里的英文长段开始，用同一份状态分别生成彩色画面、深度和分割结果。找到新视频里海鸥触水的时刻，检查三个结果中的船头、海鸥和水面是否对齐。具体时间可能不同。

离线页面根据同一套几何与时间参数直接绘制三种画面，未运行 WorldFlow，也没有从视频估算深度。研究环境另有显卡、依赖和[许可](https://huggingface.co/TianxingWu/WorldFlow/blob/main/LICENSE)要求。仓库不附带权重或第三方影片。

### 离线播放与对照

下载 [index.html](index.html) 原文件，用电脑或手机浏览器打开。点画面暂停，拖进度条或聚焦后用方向键逐帧看。开启减弱动态效果时点 Play 播放。Sound 开关配乐，Save PNG 保存当前画面。

要做一张并排图，把[开场](before.png)和[第二视角](after.png)放进 [Teruns 前后对比工具](https://teruns.com/before-after-studio?utm_source=github&utm_medium=scarletstrait&utm_campaign=before-after-studio&utm_content=before-after-studio)，选择 Side by side，分别调整两张图使其完整显示，再导出 PNG。在线工具只负责拼图，场景、动画和音乐都由本地代码生成。

这是针对 [WorldFlow](https://huggingface.co/TianxingWu/WorldFlow) 的独立创作练习。片中画面均为程序原创，未调用该模型。离线操作无需账号或密钥。[MIT 许可](LICENSE) 仅覆盖本仓库原创内容。外部模型与服务按各自条款使用。
