# Man Down（男人下百层）

向下跳跃挑战：操控角色不断下落躲避障碍、冲击高分。基于 [small-canvas-game-engine](https://github.com/listen80/small-canvas-game-engine) 自研 Canvas 2D 引擎。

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
# 1. 先在引擎仓库启动 dev 服务（localhost:5173）
cd ../small-canvas-game-engine && npm install && npm run dev

# 2. 另开终端启动本游戏
cd ../man_down && npm install && npm run dev
```

开发环境 `Engine` 经 importmap 指向 `http://localhost:5173/src/index.js`；线上由构建产物 importmap 指向引擎 Pages 单文件 `engine.js`。

## 构建部署

```bash
npm run build   # 产物输出到 docs/，图片/音频随构建脚本拷贝；Engine 保持外部化
```

仓库开启 GitHub Pages（master 分支 `/docs`），即 `https://listen80.github.io/<repo>/`。

## 操作

- 触屏虚拟方向键 / 键盘左右移动，借助平台不断下落，躲避碎裂、移动与刺砖平台。
