# GPT Image Parallax

A Codex skill for building scroll-driven 2.5D websites with GPT Image.

It helps plan layered compositions, generate image plates and transparent foreground elements, create reversible transitions, and check the result across screen sizes with Playwright.

## Install

Install the skill with the skills CLI:

```sh
npx skills add hqman/gpt-image-parallax --skill gpt-image-parallax
```

The image-generation workflow requires Codex with access to its built-in image generation tool. For the local image processing and browser checks, use Node.js 22 or later and install the dependencies in the installed skill's `scripts` directory:

```sh
npm ci
npx playwright install chromium
```

Ask Codex to use the skill to build a scroll-driven parallax site, and provide a brief or visual reference.

## Attribution and license

This skill is adapted from Google LLC's [DemoLab nano-banana-parallax skill](https://github.com/google-gemini/demolab/tree/482f4ef68d6faf4daca4443aca7a63d073f8f21d/skills/nano-banana-parallax), distributed under the [Apache License 2.0](LICENSE).

The adaptation replaces Gemini image generation with Codex's built-in GPT Image tool. The image-processing script removes the Gemini SDK and generation command and changes export and contrast handling. The Playwright script changes viewport and background contrast checks. The skill instructions and package files were adapted to the new workflow.

The original copyright notices are retained in the scripts. This project is independently maintained.
