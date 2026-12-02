# 前端创意工坊

[English](README.md) | 简体中文

把日常设计反馈变成可调的前端效果：确定设计方向、完成实现，再到浏览器验证。你只需要描述想要的效果，不必先知道技术名词。

## 快速开始

使用 [Skills CLI](https://github.com/vercel-labs/skills) 安装：

```bash
npx skills add GHOOOME/creative-frontend-workshop --skill creative-frontend-workshop
```

然后对编码 Agent 说：

```text
用 creative-frontend-workshop，让这些粒子有生命感，但不要闪烁。
交付一个可运行的原型，并验证它能响应减少动态偏好。
```

[呼吸粒子示例](examples/living-particles.html?lang=zh-CN)用周期 4.5 秒的正弦波驱动位移，振幅为 0.05 归一化设备坐标（画布高度的 2.5%），每个粒子带固定的相位偏移。可暂停，开启减少动态后保持静止，没有 WebGL 时显示静态图。可在浏览器离线打开。这些是示例的起调值，不是所有项目的默认参数。

适用于视觉滚动、SVG 动效、粒子和 WebGL 等创意前端实现，不绑定具体前端框架。

## Playground

在浏览器直接打开 [Playground](https://ghooome.github.io/creative-frontend-workshop/)，或运行[同一页面的本地版本](examples/playground/index.html)。它列出六件研究，各自独立成页：「千山暮雪 · 入林」用滚动驱动第一人称镜头，以实例化和顶点着色器表现竹林随风摆动、随人让开；[宇宙漫游](examples/playground/cosmic-drift/cosmic-drift.html)用 Canvas 2D 绘制星场、WebGL2 渲染行星，并在滚动时自动靠泊；[像素世界](examples/playground/pixel-guide/index.html)把整页做成游戏，宇航员跑跳飞、开伞缓降、落在文字平台上激活介绍；还有呼吸粒子、[MĒRIDIAN 液态玻璃](examples/playground/liquid-glass/index.html)和[观展证](examples/playground/field-pass/index.html)。观展证将编辑式排版和轻拟物结合，翻面即可进入五件作品。

宇宙漫游使用经缩放压缩的 [Solar System Scope 纹理](https://www.solarsystemscope.com/textures/)，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权，与工坊的 MIT 许可证分开。

## 目录

| 指南 | 用途 |
| --- | --- |
| [技能流程](references/workflow.zh-CN.md) | Agent 工作流程中文版 |
| [术语表](references/glossary.md) | 自然语言反馈 → 设计概念 → 实现起点 |
| [案例拆解](references/case-study.md) | Codrops、GSAP 案例的复用机制，以及图标选型 |
| [感觉到参数](references/motion-translation.md) | 参数单位、时序、位移和中断行为 |
| [滚动编排](references/scroll.md) | 原生滚动、固定区间、滚动绑定与清理 |
| [GPU 与着色器](references/gpu.md) | GLSL、粒子、字形、资源预算与降级 |
| [性能与可用性](references/verification.md) | 首帧、帧时间、内存、兼容性和可访问性 |
| [选库](references/libraries.md) | PixiJS、Phaser、KAPLAY、LittleJS、GSAP、Lenis——各自该用与不该用的时刻 |
| [液态玻璃](references/liquid-glass.md) | 六层厚玻璃材质：边缘镜头、自适应着色、文字混色、浏览器回退 |
| [创意形态](references/concepts.md) | 先定页面隐喻：世界即页面、靠泊、电影式滚动、监视台——再定样式 |
| [呼吸粒子](examples/living-particles.html?lang=zh-CN) | 无依赖的 WebGL2 示例，支持静态回退，可在浏览器离线打开 |

先选满足目标的最小技术。参数带单位和参考基准。关闭动效或 WebGL 后，内容及控件仍可用。验收时区分实际测量和未验证的假设。

## 来源与许可

[案例拆解](references/case-study.md)从 [Codrops](https://tympanus.net/codrops/) 提炼可复用的实现，并用 [GSAP Showcase](https://gsap.com/showcase/) 找视觉参考。工坊及原创示例采用 [MIT 许可证](LICENSE)。
