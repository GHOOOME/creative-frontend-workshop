# GPU 与着色器

[English](gpu.en.md) | 简体中文

**先选计算在哪做。** 位置、粒子轨迹和网格变形优先顶点阶段；遮罩、像素扭曲、字形图集与着色在片元阶段。2D 全屏特效可从一个全屏三角形开始，不需要完整 3D 引擎；真实透视场景用项目已有 Three.js 等。单 pass 先跑通；透明叠加、全屏 blur、bloom、反馈纹理逐一加并测量。普通图标和静态装饰优先 SVG。

**参数约定。** WebGL2 的 shader 使用 `#version 300 es` 和与宿主匹配的输入/输出。时间 `uTime` 用秒；分辨率 `uResolution` 用绘制缓冲像素，不是 CSS 尺寸；`gl_FragCoord` 原点在左下，DOM 指针通常从左上计。用 `(2.0*gl_FragCoord.xy-uResolution)/uResolution.y` 处理宽高比。软边用顺序正确的 `smoothstep`，例如 `1.0 - smoothstep(0.7,1.0,r)`；需要像素稳定边缘时按 `fwidth` 估计边宽。按宿主确认色彩空间与 premultiplied alpha，避免重复 gamma。编译失败保留静态图。

**离线纹理与 `file://`。** Chromium 里 `<img src>` 指向本地文件时图片能加载，但上传进 WebGL 会抛 SecurityError（canvas 污染）。数据 URI 不受限，`<script src>` 标签也不受同一限制。双轨发布：HTTP 走小文件；再放一个 `fallback-data.js`（赋值数据 URI 纹理的脚本），只在 `location.protocol === 'file:'` 时动态加载——在线访客不会下载它。已在宇宙漫游展品实测。

**粒子、图集。** 用固定种子一次生成属性缓冲；只更新用到的 uniform，不逐帧重建数组和纹理。少量点用 `POINTS`，超出设备点尺寸范围或需旋转四边形时用实例化。字形变换：格内 UV 用 `fract`，按格中心的亮度选择图集字形，使用内缩采样或留白避免串格。TouchDesigner 的 `Text TOP`、`GLSL TOP` 思路可迁移，但内建 sampler、UV 与输出函数需要换成目标宿主 API。

**生命周期与降级。** CSS 显示大小和绘制缓冲分开；DPR cap 可先试 1.5，再按设备与画质调。重绘顺序：不可见先停；负载过高先降内部渲染比例，再降粒子数、减少 pass；最后切静帧。分档应有迟滞，避免来回跳。停止时取消 RAF 与 observer，释放自己持有的 program、纹理、FBO、缓冲和 VAO。监听 `webglcontextlost` 停帧并展示后备；若要恢复则重新创建所有 GPU 对象并测试。不要每帧调用 `readPixels`、`getError` 或同步查询当监控。

[MDN WebGL Best Practices](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices) · [Derivative GLSL TOP](https://docs.derivative.ca/Write_a_GLSL_TOP) · [呼吸粒子示例](../examples/living-particles.html?lang=zh-CN)
