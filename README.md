# Scarlet Strait

![Follow a red-sailed junk through a sea arch](preview.gif)

[Film with sound](demo.mp4) · [Still](example.png) · [中文](README.zh-CN.md) · [Art direction](prompts.md)

A scarlet junk leaves the shadow of a sea arch. Watch the white gull crossing the rigging. It returns from the water with something gold in its beak.

### Follow one instant through three views

The five-second film contains 120 frames at 768 × 448 and 24 fps. **Harbor** jumps to the opening and **Open sea** jumps to 4.50 seconds. Pause around 2.63 seconds and try the three buttons. Switching views holds the frame. Press Play to follow any view in motion.

| View | What to look for |
| --- | --- |
| Film | Light in the cabin, curved sail battens, the wake and a brief splash. |
| Distance | Brighter layers are closer. The near gull passes in front of the hull. The water uses a ramp. These are artistic depth bands, without units. |
| Regions | The vessel is red, birds and catch yellow, water teal, mountains violet, arch green and sky blue. Edges are antialiased. |

**Save PNG** pauses the film and writes the active view. The last two parts of the filename give the view number (0, 1 or 2) and zero-based frame index. Save all three without moving the time slider. Small lighting effects and reflections belong to Film. The other views describe the underlying objects.

### A separate model experiment

The [research implementation](https://github.com/KlingAIResearch/WorldFlow) describes generating a scene state from an English caption and reusing that state with different renderers. Start with the long caption in the notes. If you run that pipeline independently, reuse the same saved state for RGB, depth and segmentation. Find the instant of contact in your own video and compare the bow, bird and water across the outputs. Timing may differ.

The browser draws the scene and its layer maps directly from shared geometry and time. It neither runs WorldFlow nor estimates depth from a video. The research setup has separate GPU, dependency and [license](https://huggingface.co/TianxingWu/WorldFlow/blob/main/LICENSE) requirements. No model weights or third-party films are included.

### Play and compare

Save the raw [index.html](index.html) and open it in a modern desktop or mobile browser. No server or dependencies. Tap the picture to pause, scrub or focus the slider and step with the arrow keys. Sound is optional. Press Play if you prefer reduced motion. Save PNG captures the displayed frame.

Load the [opening](before.png) and [second view](after.png) into [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=scarletstrait&utm_campaign=before-after-studio&utm_content=before-after-studio). Choose **Side by side**, adjust the individual images to fit without cropping, then export the comparison as PNG. Only the comparison uses the website. The artwork, motion and music run locally.

Independent, hand-coded study for [WorldFlow](https://huggingface.co/TianxingWu/WorldFlow). All imagery here comes from this program. No model inference, accounts or API keys are needed. [MIT](LICENSE) covers the original files here. External models and services have their own terms.
