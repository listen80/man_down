# Man Down（男人下百层）

向下跳跃挑战：操控角色不断下落躲避障碍、冲击高分。基于 [small-game-engine](https://github.com/listen80/small-game-engine) 自研 Canvas 2D 引擎。

## 预览

<https://listen80.github.io/man_down/>

## 目录结构

```
man_down/
├── index.html          # 入口页面（importmap 指向引擎）
├── main.js             # 游戏入口
├── js/
│   ├── config.js       # 画布尺寸/关卡曲线/资源清单
│   ├── Com/            # 角色、平台组件
│   └── Scene/          # 标题/加载/关卡/游戏/通关/失败场景
├── images/             # 角色与平台贴图
├── audio/              # 音效
├── package.json
├── vite.config.js      # Engine 外部化 + 构建期替换 importmap
└── tools/copy-assets.mjs
```

## 本地开发

```bash
cd ../man_down && npm install && npm run dev
```

入口 `index.html` 经 importmap 指向引擎 Pages 单文件 `engine.js`；如需联调引擎源码热更新，把 importmap 中的 `Engine` 临时改为 `http://localhost:5173/src/index.js`（先在引擎仓库 `npm run dev`）。

## 构建部署

```bash
npm run build   # 产物输出到 dist/（本地构建，不入库），图片/音频随构建脚本拷贝
```

游戏为纯 ESM 零构建运行，仓库开启 GitHub Pages（master 分支根目录），直接由根目录 `index.html` 发布，即 `https://listen80.github.io/<repo>/`。

## 操作

- 触屏虚拟方向键 / 键盘左右移动，借助平台不断下落，躲避碎裂、移动与刺砖平台。
