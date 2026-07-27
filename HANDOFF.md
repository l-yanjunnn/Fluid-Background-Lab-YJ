# HANDOFF — Fluid Background Lab

> 新窗口接手前先读完本文件。项目根目录:`~/Nutstore Files/Claude_YJ/Fluid-Background-Lab-YJ/`

## 项目定位

复刻 Apple Music 全屏流体背景的**创意编程实验室**,也是刘彦君个人品牌的第一个公开开源项目(定位:AI 时代的人文设计者)。单文件、零依赖、纯浏览器运行是本项目的哲学,不引入构建工具和外部库。

- **GitHub**:https://github.com/l-yanjunnn/Fluid-Background-Lab-YJ (公开,MIT)
- **在线版**:https://l-yanjunnn.github.io/Fluid-Background-Lab-YJ/ (GitHub Pages,push 即自动部署,约 1 分钟生效;大陆不挂梯子可达性不稳定,分享国内朋友可考虑 surge)
- **gh 身份**:`gh auth status` 显示旧标签 lyanjunnn-star,实际 token 是正主 l-yanjunnn(`gh api user` 可验证),直接用即可

## 当前版本:v3.1(2026-07-27)

| 文件 | 内容 |
|---|---|
| `index.html` | 主页:三种模式 + 音频联动,全部逻辑内联 |
| `gooey.html` | 粘液/Metaball 实验页(SVG feGaussianBlur + feColorMatrix alpha 阈值化) |
| `README.md` | 面向公众的原理讲解(中文) |
| `assets/` | README 用截图 |

### index.html 结构(全内联,约 600 行)

- **模式 A 旋转模糊层**:4 层封面 CSS rotate + `filter: blur() saturate()`,Apple Music 真实思路
- **模式 B 噪声着色器**:WebGL fragment shader,GLSL simplex fbm + domain warping;质感参数:3 层 octave、uv×0.8(层数/频率调高会变大理石纹)
- **模式 C 网格渐变**:4×4 控制点正弦漂移,JS 每帧细分插值(每格 14×14 + smoothstep),WebGL 顶点色;同 iOS 18 MeshGradient 思路
- **取色**:封面缩到 48×48 → k-means 聚 5 类 → 按"饱和度×√占比"排序 → 提饱和压亮度
- **音频联动**:AnalyserNode 取低频(bins 1-12)能量,快起慢落平滑(0.35/0.08),驱动 A 缩放呼吸 / B shader `u_audio` / C 摆幅

## 版本史

- v1 模式 A+B(scratchpad 时期) → v2 补模式 C、开源建仓 → v3 模式 C 提速修正 + 音频联动 + Gooey Lab → v3.1 修模式 C 音频黑边 → v3.2 品牌默认封面(Lovart 抽象油画 base64 内嵌;取色实测五色:#14215d 普鲁士蓝/#e0a55c 暖金/#bf560a 赭石/#273470 蓝紫/#926b83 雾紫——**这就是个人品牌色板 v1**;1024px 原图存 assets/brand-cover.jpg) → v3.3 内置封面切换(三皮肤:初代渐变=程序化canvas / 人文油画=默认 / 克莱因之手=Lovart像素光标,原图 assets/skin-pixel-cursor.png;上传自定义封面时皮肤选中态清除) → v3.4 皮肤纯缩略图(去文字命名)+ 悬停回弹动画(cubic-bezier 过冲曲线)+ 滑杆 Apple 齿轮声(Web Audio 1.9kHz 方波 18ms 衰减、30ms 节流,首次拖动才创建 AudioContext) → v3.5 换音乐入口(「选择音乐」恒开文件选择器、载入后变「换一首」,播放/暂停独立成钮) → v3.6 全屏沉浸按钮(stage.requestFullscreen + :fullscreen CSS)+ 空格暂停(input/button 聚焦时不劫持)+ localStorage 记住皮肤与模式(键 fluidlab-prefs;自定义上传封面 skin=-1 不持久化,恢复时回落默认油画)

## 已知坑(改动前必读)

1. **模式 C 网格边距**:控制点基础位置外扩 0.28,必须 > 最大摆幅(静息 0.11 + 音频 0.12 = 0.23)。改摆幅或加新的动态增强时,重新核算边距,否则边缘露黑底(v3.1 的教训)
2. **动效参数可感知性**:模式 C 初版漂移周期 36s,速度滑块调 3 倍肉眼无感,被当成"失灵"。动画基础速度必须落在可感知变化区间
3. **file:// 与 canvas 取色**:默认封面是程序化生成(toDataURL,不跨域)。若换成外部图片文件,file:// 打开会 canvas taint 报错——**必须转 base64 data URI 内嵌**
4. **Playwright 测试窗口对用户可见**:测试时窗口出现在用户屏幕上,用户点「换封面/选择音乐」会被 Playwright 拦截文件对话框(表现为点击无反应)。测试动作要快、测完立即 browser_close
5. **本地测试必须起服务器**:Playwright 拦 file:// 协议,`python3 -m http.server 8743`,curl 验证记得 `--noproxy '*'`

## 固定工作流(沿用沃林工具惯例)

改动 → 本地起服务器 Playwright 自测(含截图目检) → commit(中文信息,注明版本号) → push(Pages 自动部署) → curl 线上版本号确认生效 → 版本号写进页面 subtitle(v3.1 → v3.2 → …)

## 待办(下一代迭代)

1. **机械齿轮声重制**(用户点名,新窗口做):现版滑杆 tick 是 1.9kHz 方波,偏"电子清脆";目标是**旧钟表机械的极致齿轮声**——方向:降基频到几百 Hz、加带通滤波的短噪声脉冲(金属撞击质感)、可叠两层(齿咬合"咔"+ 簧片余振),甚至采样合成混合。参考 Apple Watch 数码表冠的触感音、老怀表上弦声。现有 tick() 函数在 index.html,单点替换即可
2. **内置生成式演示音轨**(方案已定,见下"演示音乐策略"):Web Audio 程序化合成一段循环 demo 音轨(合成器 pad + 鼓点),零文件零版权,加「试听演示音轨」按钮走 AnalyserNode 同一管线;长线升级为用户本人编曲的"签名音轨"
3. **gooey 页接音频联动**(用户确认):把主页 AnalyserNode 管线接进 gooey.html,每个圆的尺寸随低频能量脉冲——球一胀,液滴颈拉伸断裂再融合,"随音乐沸腾的粘液"。注意圆变大后的边界防溢出(参考模式 C 黑边教训)
4. **PWA 可安装**(用户确认):manifest.json(名称/图标/主题色,图标可用品牌油画裁切)+ Service Worker 缓存壳(技术同发圈工具 v12.2,注意 kill-switch 预案)→ 可安装到桌面/主屏、离线可用;是"demo → 播放器"成本最低的一站
5. **WebGPU 真流体模拟**:Navier-Stokes compute shader,与"假流体"三路线对比成本,做成第三个实验页
6. **封装成音乐播放器**(方向已讨论,2026-07-27;用户已确认歌单需求):**歌单导入 + 可视列表切换**(多选/File System Access API 读文件夹 → 队列 UI,点选切歌、上一首/下一首)+ 手写 ID3 解析读内嵌封面(APIC 帧)→ 每首歌自动用自己的封面驱动取色和视觉,切歌换氛围;形态优先 PWA,进阶 Tauri/原生壳。**限制**:浏览器读不了音频 CD(平台级,无解),用户须先抓轨成文件。**IP 红线**:绝不内置分发受版权保护的音乐,只播用户本地文件
7. **宣传推广**(讨论中,分工已定):录制演示视频分享工具与创作初衷,引流 GitHub。**混合工作流**——Claude 负责确定性环节(分镜脚本 / Playwright 自动驱动页面录素材 / ffmpeg 切片段 / 生成 SRT 字幕),用户在剪映(CapCut)可视化时间线做最终创意剪辑。Claude 驱动不了剪映 GUI,不承诺此项。IP 原则:配乐须无版权风险
8. **移动端适配**(用户确认入列):触屏拖封面、竖屏布局、控件加大。**触觉反馈调研结论(2026-07-27)**:齿轮声联动手机震动——Android 网页可用 `navigator.vibrate()`;**iOS Safari 无任何网页振动/触觉 API**(Apple 从未开放),iOS 触觉(UIImpactFeedbackGenerator/Core Haptics)只有原生 App 或 Capacitor 类原生壳能调——此需求天然指向播放器的原生壳形态(待办④进阶路线)
9. **键盘切模式快捷键**(空格暂停已在 v3.6 落地;模式切换键位用户尚未想好交互,待定)
10. **优化候选池**(未排期):prefers-reduced-motion 无障碍降级
11. 用户可能有新想法待讨论(其本人预告)
12. **全屏播放 UI 的 Apple Music 化**(用户点名,附参考截图 2026-07-27):对标 Apple Music 全屏播放页——
    - **封面放大一圈**:全屏时封面从固定 120px 改为视口比例(约 `min(45vmin, 520px)`,居中偏上),圆角+大投影;非全屏保持现状。`.stage:fullscreen .np img { ... }` 纯 CSS 可达
    - **真实进度条**:替换现在的假进度(固定 38%)——左端已播时间 `0:30`、右端剩余时间负数形式 `-3:15`(Apple 惯例),细条样式,**可点击/拖动 seek**(`audioEl.currentTime` 读写,timeupdate 事件驱动)
    - **曲目信息两行**:第一行歌名(粗),第二行「艺人 — 专辑」(次要色)。数据来源分两步:短期用**文件名**解析起步;完整解是 **ID3 标签**(TIT2 歌名/TPE1 艺人/TALB 专辑)——与待办⑥播放器的 ID3 解析是同一模块,先做谁都行,做了就共用
    - 未加载音乐时的占位态要设计(保留现在的 Sample Track 示意或改为"选择音乐开始")

### 建议批次(下个窗口参考)

- **v4「声音与质感」批**:待办①机械齿轮声 + ②生成式音轨 + ③gooey 音频联动——同主题,共用音频管线,一个窗口收掉
- **v4.5「播放体验」批**:⑫全屏播放 UI(封面放大/真进度条/曲目信息)——单独一个窗口正好,若做 ID3 解析则为⑥播放器铺路
- **v5「形态」批**:④PWA + ⑧移动端适配——通向播放器形态
- **大版本**:⑤WebGPU / ⑥播放器 / ⑦宣传视频,各自独立窗口

## 演示音乐策略(2026-07-27 讨论定调)

用户问"能否内置免版权音乐供随机试听"。结论:**不引第三方曲库,走自产路线**——
- 短期:**程序化生成**(待办②)。理由:第三方"免版权"有暗坑(古典乐作品无版权但录音有录音版权;CC-BY 要署名;CC0 曲库音质参差),且引入外部音频文件破坏单文件哲学;而 Web Audio 合成的生成式音轨零文件零风险,"连演示音乐都是代码写的"本身就是项目叙事的一部分
- 长期:**用户本人编曲的签名音轨**(用户有乐理背景+MuseScore 工具链)——"背景音乐也是我写的"是个人品牌的最强注脚

## 关联

- 知识沉淀:Vault-InfoTech `05_前端/流体渐变背景的三种实现.md` + `07_对话录/2026-07-27_Apple-Music流体背景三种实现复刻.md`(重大迭代后同步更新)
- 个人品牌讨论脉络与封面色板含义:见上述对话录当日记录
