# 性能与可用性验收

[English](verification.en.md) | 简体中文

先用可读静态基线跑一遍，再开特效重跑。记录设备、浏览器版本、视口/DPR、质量档、场景和采样时长。用实际内容、普通和高负载交互，不以空页面或仅桌面通过替代真机结论。

| 查什么 | 怎么测 | 怎么解读 |
| --- | --- | --- |
| 冷开、第一次交互 | 冷启动独立采集：装载与 shader 编译、首次有效绘制、开合过程分别记录；截中间帧与终态 | 不把缓存后的第二次当首次；避免为装饰阻塞首屏。 |
| 稳态、滚动卡顿 | 约 10 s 的相同操作，记录 frame interval 的 p50/p95、长帧或丢帧占比；用 Performance trace 定位主线程 layout/paint、合成与 GPU。浏览器支持时加 GPU timer query，丢弃 disjoint 数据 | 60 Hz 每次刷新约 16.67 ms、120 Hz 约 8.33 ms，这不是 JS 独享预算。RAF 采样不等于 GPU 用时。先比基线，再定项目阈值。 |
| 资源与泄漏 | 分开记录压缩传输体积、JS 堆、可估算的缓冲与纹理；重复打开/关闭或路由来回，检查 RAF、监听和资源是否回落 | 单份 RGBA8 约 `w*h*4` 字节，尺寸取实际绘制像素；另计深度、MSAA、mipmaps、双缓冲、合成等，不能把估算报成 GPU 总内存。 |
| 兼容性 | Chromium、Firefox、Safari/WebKit 走实际目标路径；高风险动效用真实 iPhone/Android 复核。测 DPR、旋转、后台恢复、上下文丢失、禁用 WebGL | Playwright WebKit 与 iOS Safari 真机证据分开记录。支持检测比 UA 猜测优先。 |
| 可用性 | 减少动态偏好、键盘、触屏、快速中断、关闭后焦点恢复；关闭渲染增强后仍能完整阅读和操作 | 持续自动动效按适用标准提供暂停/停止/隐藏；纯装饰画布不进焦点顺序。交互不依赖 hover。 |

交付前用适当方式证明非空有效帧，检查暂停与恢复不会从休眠时间跳播。浏览器实测、实验室数据和目标环境的假设分别报告。

## 来自真实构建的教训（实测，不是推测）

1. **降帧不等于减少 rAF 回调。** 正确的空转降帧是「循环保持 60Hz 以便输入秒回，只跳过绘制」，所以数 `requestAnimationFrame` 回调证明不了任何东西。要测绘制工作量：包装 `CanvasRenderingContext2D.fillRect`（或数 `renderer.render` 调用），对比活跃与空转。实测（像素世界）：fillRect 每 2 秒 26,880 → 13,664，而 rAF 一直是 60Hz。
2. **无头 Chromium 用软件渲染 WebGL。** 没有 GPU 时 SwiftShader 会把真实帧率压得很低（重场景实测约 15 rAF/2s），所以无头帧率数字不代表真实 GPU 负载。无头帧率只用于断言暂停/恢复（隐藏时归零），实机测量仍需声明未做。
3. **验收子 agent 的交付时，检查它的测试有没有测对量。** 报告写「空转 60→30fps」可能数的是 rAF 回调；报告写「纹理已验证」可能是带着 `--allow-file-access-from-files` 跑的，把真实的离线损坏藏了起来。先想清楚改动本该减少什么，再据此选探针。

[MDN prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) · [Chrome DevTools Performance](https://developer.chrome.com/docs/devtools/performance/) · [WCAG 2.2.2](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html)
