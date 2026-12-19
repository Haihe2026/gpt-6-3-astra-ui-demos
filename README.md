# GPT-6.3 Astra UI demos

**Can you recover a missing Export button without shrinking the text?** Three responsive CSS challenges, prompts for a coding assistant, and a working reference solution in one offline HTML file. [中文说明](#中文说明)

![Northline report at 390 pixels, before and after the button fix](preview.gif)

[Download the challenges](https://github.com/Haihe2026/gpt-6-3-astra-ui-demos/archive/refs/heads/main.zip) · [Watch the 8-second demo](demo.mp4) · [Make a demo with your screenshots](https://teruns.com/screenshot-launch?utm_source=github&utm_medium=astra_demo&utm_campaign=screenshot_launch&utm_content=screenshot-launch)

## Try the first challenge

Open [index.html](index.html) in a browser after unzipping. Select **Clipped action** and drag the width down to 390 px. Keep the **Before** view visible. If you want an independent answer, give Astra the [before screenshot](before.png) and the problem statement only. The full HTML already contains the solution.

> Repair a toolbar with a long title and a fixed-size export button. Keep the button fully readable at 320, 390 and 640 pixels. Shorten the visible title only when necessary. Keep the original text in the DOM. Give me a CSS patch, explain which element shrinks, and tell me how to check the result.

Select **Fixed** to compare. The key is to let the flex item shrink. An ellipsis alone will not help if its minimum width forces the button outside the panel.

```css
.row strong {
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
```

## Two more prompts

| Try | Ask the assistant | Check the result |
| --- | --- | --- |
| Card overflow | Reflow three metric cards using CSS Grid. Preserve readable type without media queries. | At 320 px the third card must remain visible. At 640 px all three fit in a row. |
| Unbroken link | Wrap the full report URL while preserving the exact text for copying. Avoid inserted spaces and clipping. | Compare the copied string at 240 px and 640 px. |

The width meter reports the rendered panel width, which is capped by available space. All three fixed states were checked in Chromium at 240, 320, 390 and 640 CSS pixels. The scenes, CSS and answer keys are original Teruns examples. The prompts have not been evaluated against Astra. This independent resource does not provide OpenAI access or require a model to run.

## Turn the fix into release notes

1. Save [before.png](before.png) and [after.png](after.png). The report and all figures are fictional.
2. For static review, [compare the two screenshots](https://teruns.com/before-after-studio?utm_source=github&utm_medium=astra_ui&utm_campaign=before-after-studio&utm_content=before-after-studio) using Side by side. Check Show whole image under Adjust individual images to keep the edges visible.
3. For a short launch clip, [open Screenshot Launch](https://teruns.com/screenshot-launch?utm_source=github&utm_medium=astra_demo&utm_campaign=screenshot_launch&utm_content=screenshot-launch). Choose both files in order. Keep Spotlight, move the focus right, add a title, and export the 8-second silent video. The included [MP4](demo.mp4) was made with this workflow.

[OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/) · [Astra model documentation](https://developers.openai.com/api/docs/models/gpt-6.3-astra) · [License](LICENSE)

## 中文说明

解压并打开 `index.html`。先选 **Before**，拖动宽度观察导出按钮、统计卡片和长网址的溢出问题。把修改前的截图和对应提示词交给你有权使用的编程助手，再点 **Fixed** 对照参考解法。示例由 Teruns 独立编写，没有调用 Astra 生成或测试答案。用仓库中的两张截图即可复现 8 秒发布视频。
