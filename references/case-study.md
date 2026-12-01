# 案例拆解：把参考变成可迁移的设计

[English](case-study.en.md) | 简体中文

从 [GSAP Showcase](https://gsap.com/showcase/) 找相同用户任务和视觉节奏的作品，从 [Codrops](https://tympanus.net/codrops/) 找技术拆解。商业作品里看到的机制不等于确认用了某 API。先看正常速度，再看慢放、逆滚、快速跳转、窄屏和静帧；分清哪些是来自视觉观察、作者源码和本项目实测。不要把参考里的品牌、图片、字体或代码授权当作同一件事。

**复用卡模板**：来源与授权｜用户为什么需要这个效果｜首帧、关键帧、停下来时的构图｜方向、节奏、前后景关系｜输入与映射参数｜代码机制与资源开销｜何时不该迁移｜降级与验收。只抽一个可独立验证的机制；保留原页面的视觉层级。比如奢侈品页的慢揭幕可以迁移到详情介绍，但不适用于每次打开的业务菜单。

## 灵感库

定方向之前先扫一遍。从一个来源取一个机制，不要每个来源都搬一套布局。

| 来源 | 取什么 | 不要取什么 |
| --- | --- | --- |
| [Codrops](https://tympanus.net/codrops/)（hub、标签、play） | 具体效果的实现拆解和可运行 demo，比如 glitch、滚动、字形 | demo 的整套构图；机制要按宿主页面改造 |
| [GSAP Showcase](https://gsap.com/showcase/) | 成品网站的节奏、首帧构图和段落呼吸 | 品牌素材、字体、照抄的标记 |
| [UI Skills](https://www.ui-skills.com/skills) | 同类技能怎么划定范围：什么放 SKILL.md、什么拆成参考卡 | 别人的措辞和分类体系 |
| [IconMCP](https://iconmcp.com/agents) | 项目图标库缺概念时，按语义找图标 | 运行时依赖；审查过的 SVG 存本地 |

## 已拆解的两张卡

- [Bruno Simon：Three.js Scroll](https://tympanus.net/codrops/2022/01/05/crafting-scroll-based-animations-in-three-js/)：HTML 保持原生滚动，背景相机跟随滚动，指针视差叠加在独立相机组上，段落切换另触发动作。移植时先做图文静态基线；滚动进度驱动相机，指针只加小偏移。可先用 CSS 验证同样的前后景速度差；不要照搬文章里的旧版库接口。
- [ToyFight：INK Games](https://tympanus.net/codrops/2025/11/21/one-canvas-to-rule-them-all-how-ink-games-new-site-handles-complex-3d/)：浅透视用 CSS 模拟，真 3D 使用共享画布和 scissor 区域，仅在需要时跑帧。迁移前先查是否真的需要多个 3D 区域；测共享画布覆盖面积、滚动同步与裁剪。静态卡片不需要画布。

## 图标

已有组件库优先。缺少复杂语义时，可用 [IconMCP](https://iconmcp.com/agents) 搜索语义、取 SVG；接入时仅用已配置的读取工具 `search_icons`、`get_icon`，无需用提交或修订工具。查所选资产的 [许可](https://iconmcp.com/licence)，保留适用声明；把安全审查过的 SVG 放本地，禁止把未经审查的远程 SVG 当 HTML 注入。检查 `viewBox`、光学居中、线宽、暗色可见性、按钮的可访问名。图标库是设计时工具，不做运行时依赖。
