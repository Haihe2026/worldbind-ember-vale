# Ember Vale

![A teal balloon hides a red one over the valley. When the camera returns, a flame lights the star on the fabric.](preview.gif)

[Watch in HD](demo.mp4) · [中文](README.zh-CN.md) · [Camera and prompt notes](prompts.md)

**Can you still find the same star after it disappears?** The pilot fires the burner on the way home. Look for the two bags hanging outside the basket, then follow the windows cut into the rock.

### Take the flight

Download the ZIP from **Code**, extract it and open [index.html](index.html) in a browser. Everything runs locally. No build, account, model or network connection is needed.

1. Press **Play**. A teal balloon hides the pilot at 2.3 seconds. At five seconds the camera reaches the far end of its arc.
2. Pause and scrub. Compare **Departure** and **Return**. The birds have flown past and the red fabric glows. The rock windows should line up.
3. Choose **Split view**. Drag across the star or use the slider with the arrow keys. **Save PNG** exports the current view at 1280 × 720. **Reset** restores the opening.

| Departure | Return |
| --- | --- |
| ![Red envelope at dawn](before.png) | ![Burner illuminating the woven star](after.png) |

[Make a comparison in Teruns](https://teruns.com/before-after-studio?utm_source=github&utm_medium=ember_vale&utm_campaign=before-after-studio&utm_content=before-after-studio). Load the two PNGs in this order. Select **Side by side**, open **Adjust individual images**, and fit the full frames before saving. Try a second pair with the same camera angle but different light. The editor compares stills. The moving balloon and camera are in the offline example.

[Explore more runnable motion examples](https://github.com/Haihe2026/awesome-ai-motion-examples)

### Why WorldBind?

[Tencent ARC's WorldBind](https://github.com/TencentARC/WorldBind) uses surface geometry and earlier views to preserve detail on a return visit. [Base](https://huggingface.co/TencentARC/WorldBind-Base) and [Fast](https://huggingface.co/TencentARC/WorldBind-Fast) share this question. How can you distinguish a change in the scene from a misplaced landmark?

This hand-coded study gives you a known answer. A cylindrical lookup wraps an original textile around a curved profile. Rotation changes the visible panels, five ridge layers move at different speeds, and the burner has its own clock. Compare `draw(0)` with `draw(10)` in the source.

The silent film is a deterministic Canvas rendering. No model inference or benchmark was performed. The [MIT license](LICENSE) covers the original example and media. The upstream project and weights have their own terms.
