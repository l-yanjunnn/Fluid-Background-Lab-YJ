# Fluid Background Lab

复刻 Apple Music 全屏播放页的动态流体背景，一个页面里对比三种实现路线，并支持 **音频联动**（背景随音乐脉动）。附带一个粘液效果实验页 `gooey.html`。

单文件、零依赖、纯浏览器运行 —— 打开 `index.html` 即可。

## 三种实现

### 模式 A · 旋转模糊层（Apple Music 的真实思路）

![模式 A](assets/mode-a.jpeg)

Apple Music 的背景没有粒子系统、没有流体模拟——**背景就是专辑封面本身**：

1. 封面图复制 4 层，放大到远超屏幕；
2. 每层以不同速度、不同方向慢速旋转（周期几十秒）；
3. 整体施加超大半径高斯模糊 + 提饱和。

图像细节被模糊抹掉后，只剩下缓慢流动的色彩分布。颜色天然来自封面，永远和封面和谐，且旋转 + 模糊都是 GPU 极便宜的操作。本页用纯 CSS 实现（`transform: rotate` 动画 + `filter: blur() saturate()`）。

> 把模糊滑块拉到 10px 可以"看穿魔术"：其实就是几张图在转。

### 模式 B · 噪声着色器（Stripe 渐变的路线）

![模式 B](assets/mode-b.jpeg)

通用图形学做法：WebGL fragment shader 逐像素运行，核心是 **domain warping（域扭曲）**——用分形噪声去扭曲噪声自己的采样坐标：

```glsl
q = fbm(uv)          // 第一层噪声
r = fbm(uv + k·q)    // 用 q 扭曲采样坐标
n = fbm(uv + k·r)    // 再扭曲一次 → 流体感
```

再按噪声值混合从封面提取的主色。色板提取用 **k-means 聚类**（封面缩到 48×48，聚 5 类，按"饱和度 × √占比"排序，然后提饱和、把亮度压到中段——这也是 Apple 处理封面色的思路）。

### 模式 C · 网格渐变（iOS 18 `MeshGradient` 的思路）

![模式 C](assets/mode-c.jpeg)

一个 4×4 的控制点网格，每个点绑定**位置 + 颜色**；位置沿正弦轨迹缓慢漂移，在扭曲后的网格上平滑插值颜色。SwiftUI 在 iOS 18 公开的 `MeshGradient` API 就是这个思路的官方实现。

本页实现：JS 每帧对控制网格做细分插值（每格 14×14 细分，`smoothstep` 缓动保证格间平滑），顶点颜色交给 WebGL 光栅化插值。

## 三条路线对比

| | 原理 | 成本 | 自由度 | 代表 |
|---|---|---|---|---|
| A 旋转模糊层 | 图层旋转 + 大模糊 | 最低（纯 CSS） | 低 | Apple Music |
| C 网格渐变 | 控制点网格插值 | 中 | 中 | iOS 18 MeshGradient |
| B 噪声着色器 | GLSL domain warping | 高（需写 shader） | 最高 | Stripe 官网 |

## 音频联动

点「选择音乐」载入本地音频，Web Audio API 的 `AnalyserNode` 每帧读取频谱、取低频段（鼓/贝斯）能量，快起慢落平滑后喂给三种模式：

- 模式 A：整体缩放"呼吸"
- 模式 B：shader 的 `u_audio` uniform → 扭曲加剧 + 提亮
- 模式 C：控制点摆幅变大

```js
analyser.getByteFrequencyData(freqData);          // 实时频谱
bass = avg(freqData[1..12]) / 255;                // 低频能量 0~1
audioLevel += (bass - audioLevel) * (上升?0.35:0.08); // 快起慢落
```

## Gooey Lab（`gooey.html`）

![Gooey](assets/gooey.jpeg)

粘液 / Metaball 效果：一组普通圆形 → `feGaussianBlur` 高斯模糊（让相邻圆的 alpha 在中间叠加）→ `feColorMatrix` 把 alpha 乘 22 减 11（硬阈值化）。"模糊的重叠区"变成"实心的连接颈"，圆就像液滴一样黏住、融合、分开。页面里可以调黏度，也可以关掉滤镜"看穿魔术"。

## 使用

- 直接双击打开 `index.html`（无需服务器）；
- 把任意专辑封面**拖进画面**或点「换封面」，三种模式的配色都会随封面变化；
- 「选择音乐」载入本地音频开启音频联动；
- 可调速度；模式 A 可调模糊半径；页面下方显示 k-means 取出的 5 个主色。

## License

MIT © 2026 l-yanjunnn
