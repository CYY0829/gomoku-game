# 五子棋 (Gomoku)

一个基于 Web 的五子棋对战游戏，支持双人对弈。

## 功能特性

- 标准的 15×15 五子棋棋盘
- 双人轮流落子对战
- 胜负判定（五连、活四、冲四等）
- 悔棋与重新开始
- 响应式布局，适配桌面与移动端

## 技术栈

- **前端框架**：待定（React / Vue / 原生 JS）
- **构建工具**：待定（Vite / Webpack）
- **样式方案**：CSS3 / Tailwind CSS
- **部署**：GitHub Pages

## 快速开始

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build
```

## 项目结构

```
gomoku-game/
├── public/          # 静态资源
├── src/             # 源代码
│   ├── components/  # 组件
│   ├── logic/       # 游戏逻辑
│   └── styles/      # 样式文件
├── .gitignore       # Git 忽略规则
└── README.md        # 项目说明
```

## 游戏规则

1. 黑白双方轮流在棋盘交叉点落子
2. 先在横、竖、斜任一方向形成连续五子的一方获胜
3. 棋盘下满无人获胜则为平局

## License

MIT
