# Star Tracker 追星记录工具

追星记录工具 - 记录你的偶像行程、场馆打卡、追星日记

## 项目结构

```
star-tracker/
├── src/              # Vue 3 + Vite 前端源码
├── public/           # 前端静态资源
├── backend/          # Node.js + Express + SQLite 后端
│   ├── server.js     # 主服务入口
│   ├── db.js         # 数据库初始化与操作
│   └── uploads/      # 上传文件目录
├── index.html        # 前端入口
└── README.md
```

## 快速开始

### 后端

```bash
cd backend
npm install
cp .env.example .env   # 配置环境变量
node server.js
# 默认运行在 http://localhost:3000
```

### 前端

```bash
npm install
cp .env.example .env   # 配置 API 地址
npm run dev
# 默认运行在 http://localhost:5173
```

### 构建部署

```bash
npm run build
# 生成 dist/ 目录，后端会自动托管静态文件
```

## 功能特性

- 🎯 倒数日 - 重要日期倒计时
- 🌟 偶像管理 - 添加/编辑偶像信息
- 📅 行程事件 - 记录偶像行程
- 📷 图片展示 - 偶像照片墙
- 🗺️ 地图展示 - SVG 离线场馆地图 + 场馆打卡
- 📖 追星日记 - 记录追星日常
- 👤 用户系统 - 注册/登录/改密

## 技术栈

- **前端**: Vue 3 + Vite + Vue Router
- **后端**: Node.js + Express + SQLite (better-sqlite3)
- **认证**: JWT
- **部署**: 腾讯云轻量服务器
