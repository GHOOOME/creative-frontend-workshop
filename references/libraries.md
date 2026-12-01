# 选库

工坊的默认立场是「最小可用技术」。只有当某个库能替掉你会写得慢或写得差的代码时，才引入它——不是因为它在流行。

引入前先确认：项目里是否已经装了同类东西；许可证；是否发 ESM 和类型；失败时能否优雅降级。文中的体积描述是定性的，必须用实际构建报告（bundlephobia 或打包器输出）核实后再对用户说，不要当成事实引用。

## 选择表

| 需要 | 选它 | 该用它的时刻 | 不该用它的时刻 |
| --- | --- | --- | --- |
| 普通网页里放一层像素角色或小游戏 | **PixiJS**（纯渲染器） | 精灵多、要 60fps，移动和相机自己写 | 页面以文字为主；一个 canvas + 一百行代码就够了 |
| 页面本身就是游戏：重力、碰撞、瓦片、场景、输入 | **Phaser 3**（完整框架） | 需要开箱即用的 Arcade/Matter 物理、瓦片碰撞、场景流 | 只是让一个精灵沿直线走 |
| 快速做出“有游戏感”的互动原型 | **KAPLAY**（Kaboom.js 的维护分支；Kaboom.js 已停止维护） | 要最快路径做出手感 | 要长期稳定，或要 React 式结构 |
| 想要引擎感但体积最小 | **LittleJS**（MIT、无依赖） | 要 WebGL2 精灵批处理但不想扛大依赖 | 需要大生态和现成插件 |
| 两个精灵、一套走步、一条滚动 | **手写 Canvas 2D** | 单文件离线交付；素材用代码生成 | 会有成百上千精灵或真实碰撞 |
| 真 3D | **Three.js**（工坊已有） | 真透视、光照、GLTF 模型 | 只是浅透视——CSS 3D 更便宜 |
| React 里做 3D | **react-three-fiber** | 宿主是 React 且要声明式场景图 | 一次性 hero；纯 Three.js 少一层 |
| 滚动编排要可逆、可 scrub、多层 | **GSAP + ScrollTrigger** | 多层同步、pin、时间线要能倒放 | 一个元素淡入——IntersectionObserver 或 CSS 滚动驱动动画即可 |
| 平滑滚动 | **Lenis** | 设计依赖有重量的连续滚动手感 | 产品 UI，原生滚动和可达性更重要 |
| 路径绘制、图标描边、形变 | **GSAP DrawSVG / MorphSVG**，或 CSS | 图标“画出来”、形状过渡 | 悬停态；CSS transition 就够了 |
| React 动效 | **Motion**（原 Framer Motion） | 布局动画、进出场、手势都在 React 里 | 纯静态页；为一点增益背大依赖 |
| 刚体物理 | **Rapier**（WASM）或 **matter.js** | 物体要真实碰撞堆叠 | 全是装饰；用关键帧演出来 |
| 音频 | **Howler.js** | 要跨浏览器可靠、精灵音效、手势解锁 | 一声短音效；`<audio>` 就够 |
| 图标 | 设计时用 [IconMCP](https://iconmcp.com/agents) | 项目图标库缺这个概念 | 运行时依赖——把审查过的 SVG 存进仓库 |

## 任何选择都适用的规矩

- **一页一个渲染器。** 两个 WebGL 上下文抢内存，Safari 还有数量限制；都走同一个 canvas。
- **量了再决定。** 加库前后各记一次体积和帧时间，在中端设备或 CPU 节流下测。没量过的依赖就是猜测。
- **留退路。** 效果要有静态回退；库挂了不能把内容挂白。
- **先看许可证。** MIT/Apache 安全；当心 GPL 和非商用分层，以及新大版本是否改过许可证。
- **锁版本、删没用的。** “以后可能用到”的库就是死重。
- **项目已有的优先。** 第二套动画库意味着另一套缓动语汇，是维护成本，不是能力。

写这张卡时核对过：[Phaser](https://phaser.io/)、[PixiJS](https://pixijs.com/)、[KAPLAY](https://kaplayjs.com/)、[LittleJS](https://github.com/KilledByAPixel/LittleJS)、[GSAP Showcase](https://gsap.com/showcase/)、[IconMCP](https://iconmcp.com/agents)。
