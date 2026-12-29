# One return, two questions · 同一趟折返，两个问题

### Prompt A · Hold the landmarks

At first light a red hot-air balloon hangs over a valley of carved stone chimneys. A gold eight-point compass star sits inside a dark circular patch on the envelope. Two small sandbags hang from the wicker basket. From a second balloon, glide in a shallow arc to the right. A teal canopy passes close across the lens. Reveal the side panels of the red balloon, then retrace the arc. End at the original framing. Keep the light steady. No cuts or titles.

黎明时分，红色热气球悬在石柱谷上方。深色圆章内是一颗金色八角星，藤篮两边各挂一个小沙袋。镜头从另一只气球向右划出浅弧。青色球囊贴近镜头遮挡视野，随后露出红气球的侧面。沿原路折返，回到起始构图。光照恒定，全程一镜，无文字。

### Prompt B · Change only the light

Keep the same valley, flight path, fabric and basket. On the return leg the pilot briefly fires the burner. Amber light shines through the red cloth from the throat upward. Keep the sun and the distant window pattern fixed when the camera returns.

沿用同一山谷、航线、织物和吊篮。回程时驾驶员点火，琥珀色的光从球囊下口向上透过红布。回到起始机位时，太阳和远处石窗的位置保持不变。

### How to compare · 对照方法

- Start with [before.png](before.png) as a visual reference. Compare opening and return at the same camera pose. Check the two bags and rock windows before judging the changing brightness. The supplied film illustrates B.
- The prompts describe the shot. For a separate WorldBind experiment, follow the [official inference instructions](https://github.com/TencentARC/WorldBind) and supply a compatible case, image, intrinsics and trajectory. Use [this official case manifest](https://github.com/TencentARC/WorldBind/blob/b8b3fe5e318fffbb277d21363e5cfe3761335dec/examples/orbia_case_0001/manifest.json) as a format reference. It uses 640 × 384. For that size, crop 40 pixels from either side of the 1280 × 720 still and scale the remaining 1200 × 720 to fit. Supply your own out-and-back path. A short loading check cannot verify a complete revisit.
- The authors target Linux and a BF16-capable NVIDIA GPU. For a controlled comparison keep the same reference, seed and trajectory for Base and Fast. Report any drift separately from the lighting cue. No weights or upstream case files are included here.

先用 [出发图](before.png) 做视觉参照。按相同机位检查两个沙袋和石窗，再看明暗。短片演示第二组。若自行试跑 WorldBind，需按上游说明准备兼容的案例、图像、相机内参和折返轨迹。官方样例为 640 × 384。可把原图左右各裁 40 像素再等比缩小。只输入文字不能替代轨迹。上游面向 Linux 和具备 BF16 能力的 NVIDIA 显卡。对照两个版本时固定参考图、随机种子和轨迹，完整跑完回程再判断。这里未附权重或上游案例。
