# 液态玻璃 · 材质研究

一件按 `creative-frontend-workshop` 流程、对照 `references/liquid-glass.md` 参数卡落地的离线单文件作品。主题为一个虚构的航海天文钟工房 **MĒRIDIAN · No. 07**，用「六层复合玻璃」承载产品信息，避免通用的毛玻璃贴膜感。

- `index.html` — 双击即可离线打开（无任何外部请求、无依赖、无 WebGL）。
- `screenshot.png` — Chromium 1440×1407 整页截图。
- 主题/构图：首屏「标题 + 主玻璃表盘卡 + 三张规格卡 + 检索条」；底部「夜航」暗色段演示深色玻璃。背景为确定性多层径向渐变 + 细网格 + 轮廓圆，为边缘折射提供可见结构。

## 参数卡（六层结构，由底向上）

| 层 | 实现 | 基准参数（浅 / 深） |
| --- | --- | --- |
| 1 投影 | `box-shadow` 三层 | `0 1px 2px / .05` · `0 8px 24px / .16` · `0 28px 64px / .22`（深色加深） |
| 2 模糊提亮 | `backdrop-filter` 链 | 浅 `blur(2px) saturate(180%) brightness(1.06)`；深 `saturate(160%) brightness(0.8)` |
| 3 边缘折射（核心） | SVG `feImage`(位移贴图) + `feDisplacementMap`，仅 Chromium 走 `backdrop-filter:url()` | rim 44px（`min(44px, 短边/3.5)`，≥4px）；偏移 `1.1·rim·(1−d/rim)^2.6`；scale 14 |
| 4 动态着色遮罩 | `::before` + JS 5×3 网格采样设 `--tint-alpha` | 浅 白 6%–22%；深 `rgb(20 20 24)` 16%–38% |
| 5 边缘高光 | `::after` 内阴影 | 内白线 1.5px `95%/55%` + `0.5px` 描边；深色约 1/3 强度 |
| 6 文字混合着色 | `mix-blend-mode` | 浅 黑 `86%`/`rgb(60 60 67) 70%` `multiply`；深 白 `94%`/`rgb(235 235 245) 64%` `plus-lighter` |

**自适应**：5×3 采样 → 去掉最亮最暗各 2 点取均值；亮度 `(0.299R+0.587G+0.114B)/255`、纹理 = 最亮−最暗、色度 = 通道极差均值；密度 = `0.55·接近度 + 0.7·纹理 + 0.3·色度`。浅色亮度 < 0.5 切浅字，±0.05 迟滞防抖；深色恒浅字。滚动重采样 150ms 节流，位移图按边宽只建一次、resize 只移动。

**已知修正**：卡中的检测 `CSS.supports('backdrop-filter','url(#a)')` 在 Firefox 与 WebKit 也返回 `true`（它们解析但**不绘制** url() 玻璃），不足以判定。本作在特性检测上补充引擎排除（Gecko/WebKit 回退纯 CSS 玻璃），否则 Firefox/Safari 会整体失去玻璃。

## 验证结果（Playwright 1.56.1 · headless · 1440×900）

**已实测**（Chromium / Firefox / WebKit 三引擎）：
- ✅ Chromium 六层全开：`backdrop-filter = url(#lens-light)`；折射贴图渲染——面板 rim 带像素差 **2.97** vs 中心 **0.87**（边缘弯曲确认非空）。
- ✅ Firefox / WebKit 回退纯 CSS 玻璃：`blur(2px) saturate(1.8) brightness(1.06)`，文字可读，无 console error。
- ✅ 不闪：连续 resize+scroll 重采样 `maxDelta = 0`（ink ±0.05 内）。
- ✅ 小表面跳过镜头：`chip` 高 20px（<32px）`lensOk=false`；合成层表面（`will-change:transform`）`lensOk=false`。
- ✅ 减少透明度回退实底（Chromium/CDP）：`backdrop-filter:none`、`bg=rgba(255,255,255,.92)`。
- ✅ 强制配色回退实底（三引擎）：`backdrop-filter:none`、`bg=Canvas`。
- ✅ 减少动态：表针 `animation-name = none`。
- ✅ 位移图复用：两滤镜共用同一 data URI，非空。

**未测**：
- 色散 ±15% 的**三通道分离**（现以极淡红/蓝棱边近似，未做逐通道 `feDisplacementMap`）。
- 精确 WCAG 对比度数值（需真机/色度计；仅保证 rgba 色值与着色密度）。
- Firefox/WebKit 的 `prefers-reduced-transparency`（CDP 仅 Chromium 可模拟）。
- iOS Safari / Android 真机、触屏、DPR、旋转、后台恢复。
- 滚动帧间隔 p50/p95 与长任务分布（仅确认 150ms 节流 + 无报错）。

> 复现：`node verify.mjs`（脚本已在交付后移除；Playwright 路径 `/Users/mac/Documents/ww_front_backend/frontend/node_modules/playwright`）。

## 修订（root 复验后）

初版玻璃「看不出来」：背景是低对比的淡色圆斑 + 5.5% 透明度的 48px 网格，`backdrop-filter` 没有可模糊的结构。已加强背板：32px 主网格（10% 墨）+ 4px 微网格、四个高饱和不透明色斑、轮廓线描边 1.5px / 不透明度 .95、暗色区网格同步加强。复验证据（Chromium 截图灰度统计）：玻璃内部标准差 26.6 vs 背景 40.7（模糊生效），均值 180→234（白色着色提亮）。三引擎零报错。
