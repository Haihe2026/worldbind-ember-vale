# 余烬谷

![青色热气球遮住红气球，镜头折返，火光照透八角星](preview.gif)

[观看高清短片](demo.mp4) · [English](README.md) · [提示词和镜头说明](prompts.md)

从 **Code** 下载 ZIP，解压后在浏览器打开 [index.html](index.html)。无需安装、登录或联网。

1. 点 **Play**，先记住八角星、吊篮两边的沙袋和岩壁亮窗。约 2.3 秒，青色气球从近处挡住它们。5 秒时镜头到达弧线远端。
2. 拖动进度条，用 **Departure** 和 **Return** 回看起点与终点。鸟群已经飞走，燃烧器点亮了红布，远处的窗格依旧在原位。
3. 点 **Split view**，左右拖动画面或用方向键调节滑块。**Save PNG** 保存当前画面或分屏图，尺寸为 1280 × 720。**Reset** 回到开场。

| 出发 | 折返 |
| --- | --- |
| ![出发时的八角星与红色织物](before.png) | ![折返时火光从球囊内透出](after.png) |

在 [Teruns 试做双图对比](https://teruns.com/before-after-studio?utm_source=github&utm_medium=ember_vale&utm_campaign=before-after-studio&utm_content=before-after-studio)。依次放入上面两张原图，选 **Side by side**，展开 **Adjust individual images**，设置为完整显示后再导出。也可以换成同一机位、光线不同的两张照片。在线工具负责双图对比，完整运镜在离线示例中实现。

[更多可运行作品](https://github.com/Haihe2026/awesome-ai-motion-examples)

[腾讯 ARC 的 WorldBind](https://github.com/TencentARC/WorldBind) 结合表面几何和历史关键帧，研究镜头重访时如何维持细节。[Base](https://huggingface.co/TencentARC/WorldBind-Base) 和 [Fast](https://huggingface.co/TencentARC/WorldBind-Fast) 共用本练习。转动球囊看花纹侧面，折返后对照固定地标，就能把合理的光线变化和位置偏移分开看。

本片由原创 Canvas 代码绘制。球囊按曲面映射织物，五层山脊形成视差，火焰另计时间。可在源码里对照 `draw(0)` 和 `draw(10)`。没有调用模型或测评其输出。原创代码与素材使用 [MIT 许可](LICENSE)，模型与上游工程按各自条款使用。
