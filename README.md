# 开源精选 OPEN SOURCE

基于 React + Vite 的讲台演讲页：展示四个精选开源项目，激发观众参与开源。

技术栈：

- **GSAP** — 动画引擎（进场动画、滚动视差、ScrollTrigger、手风琴）
- **Lenis** — 平滑滚动（与 ScrollTrigger 共享渲染循环）
- **React Bits 风格组件** — 源码内嵌于 `src/bits/`（ShinyText / BlurText / Magnetic）

## 作品卡片与招牌演示

每张作品卡的媒体区不是截图或视频，而是用 canvas 代码现场重演该项目招牌观感的"招牌演示"（选卡标准见 `docs/adr/0002`）：

| 项目 | 类型 | 演示 | 组件 |
| --- | --- | --- | --- |
| WebGL-Fluid-Simulation | 即玩 | 流场墨迹涌动 | `demos/FluidDemo.jsx` |
| Sandspiel | 即玩 | 落沙元胞自动机（沙/水/火/烟） | `demos/SandDemo.jsx` |
| Sherlock | 与我有关 | 终端扫描 400+ 平台滚动命中 | `demos/SherlockDemo.jsx` |
| teardown | AI 时代 | 发动机生成、运转、爆炸拆解循环 | `demos/TeardownDemo.jsx` |

备选演示组件（换 lineup 可复用）：`demos/VMDemo.jsx`（虚拟机）、`demos/CodeDemo.jsx`（代码画花）、`demos/MusicDemo.jsx`（音乐可视化）、`demos/SketchDemo.jsx`、`demos/MathDemo.jsx`、`demos/ChartDemo.jsx`——把 `data/projects.js` 的 `demo` 字段指过去即可。

演示遵循"播放窗口"策略（参照 Apple 产品页）：卡片进入视口自动播放，滚离视口自动挂起，不绑定任何指针交互。

## 命令

```bash
npm install     # 安装依赖（国内网络建议 --registry=https://registry.npmmirror.com）
npm run dev     # 开发服务器
npm run build   # 生产构建（产物在 dist/，可部署到任意静态托管）
```

字体已通过 `@fontsource/space-grotesk` 本地化，断网可正常显示（中文回退系统字体）。

## 换项目 / 改内容

- **换项目**：改 `src/data/projects.js`（`demo` 字段映射到 `components/demos/` 的组件；没有对应演示的 key 会导致媒体区空白）
- **联系方式**：`src/components/Footer.jsx`
- **各区块文案**：对应 `src/components/` 下的组件顶部常量
