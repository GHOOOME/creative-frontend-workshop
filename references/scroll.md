# 滚动编排

[English](scroll.en.md) | 简体中文

1. 先写内容阶段和关键画面。普通区块出现用 IntersectionObserver；单一进度绑定可用 CSS 滚动驱动动画（`@supports (animation-timeline: scroll())` 加目标浏览器实测），更复杂才用 GSAP ScrollTrigger。初始 HTML 可读、可聚焦；增强层不会拦截 Tab、PageDown、触控和跳锚。
2. 每段标记开始、结束、主运动对象与可逆状态。试验起点：以 `top 75%` 引入视觉层，图片位移 `12–28px`；沉浸段落先试 `1.0–1.5` 屏的滚动距离。硬跟随 `scrub:true`；需要缓冲时从 `0.2–0.4s` 起步。过度滞后降低可控性。`pin` 用在叙事确实需要定住时，默认不用强制吸附或替换原生滚动。
3. 同一时间线拥有各层 transform；固定容器本身不做位移，把动画加在其子层。用 `gsap.matchMedia()` 按断点和减少动态偏好建立和回收时间线；React 用项目现有的 `useGSAP` 或 `gsap.context()`，卸载时清除监听、观察器与 RAF。尺寸、图片和字体改变后做一次合并的 refresh，避免在每帧重测几何。读布局集中到一处，写入放到之后。
4. 窄屏优先取消 pin、降低景深、测试真实触屏回弹。Safari/移动端重点实测 `sticky` 与 `overflow`、固定层与 transform 祖先、地址栏收展及旋转；给首屏保留稳定尺寸，按需求用 `svh`/`dvh` 并保留回退。验收深链接、刷新、退回、快速逆滚与键盘导航；禁用脚本或增强失败时正文仍在。

[GSAP ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) · [GSAP React](https://gsap.com/resources/React/) · [MDN CSS Scroll-driven Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations)
