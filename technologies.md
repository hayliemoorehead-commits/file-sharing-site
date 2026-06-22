# 技术说明

## 后端技术

### Node.js
- **用途**：服务端运行时环境
- **版本**：14+
- **说明**：基于 Chrome V8 引擎的 JavaScript 运行时

### Express.js
- **用途**：Web 服务器框架
- **版本**：4.18.2
- **说明**：轻量级 Node.js Web 框架，提供路由、中间件、静态文件服务等功能
- **核心功能**：
  - 路由处理（GET/POST/DELETE）
  - 静态文件服务
  - JSON 请求解析
  - CORS 跨域支持

### Multer
- **用途**：文件上传中间件
- **版本**：1.4.5-lts.1
- **说明**：基于 busboy 的 multipart/form-data 解析中间件
- **配置**：
  - 自定义文件名（UUID 防重名）
  - 文件大小限制（100MB）
  - 文件类型过滤

### UUID
- **用途**：生成唯一标识符
- **版本**：9.0.0
- **说明**：用于生成文件唯一 ID 和重命名上传文件

### 文件系统模块 (fs)
- **用途**：文件读写操作
- **说明**：Node.js 内置模块，用于：
  - 创建上传目录
  - 删除已删除文件的物理存储
  - 读写元数据 JSON 文件

---

## 前端技术

### HTML5
- **用途**：页面结构
- **特性**：
  - 语义化标签
  - 拖放 API（Drag and Drop API）
  - 文件 API（File API）
  - 音视频标签（audio/video）

### CSS3
- **用途**：页面样式
- **特性**：
  - Flexbox 弹性布局
  - CSS Grid 网格布局
  - 渐变（linear-gradient）
  - 圆角（border-radius）
  - 过渡动画（transition）
  - 媒体查询（@media）
  - CSS 变量

### 原生 JavaScript
- **用途**：交互逻辑
- **API**：
  - Fetch API：HTTP 请求
  - FormData API：表单数据构造
  - XMLHttpRequest：文件上传（支持进度事件）
  - DOM API：页面元素操作
  - 事件监听：拖放、点击、悬停等

---

## 数据存储

### JSON 文件存储
- **文件**：metadata.json
- **说明**：将上传文件的元数据（文件名、大小、类型、时间等）存储为 JSON 文件
- **字段**：
  - id: 文件唯一 ID
  - originalName: 原始文件名
  - filename: 存储文件名
  - size: 文件大小（字节）
  - mimetype: MIME 类型
  - uploaderIP: 上传者 IP
  - uploadTime: 上传时间

### 本地文件存储
- **目录**：uploads/
- **说明**：存储上传的原始文件

---

## 项目结构

```
file-sharing-site/
├── server.js          # Express 服务器主文件
├── package.json       # 项目依赖配置
├── metadata.json      # 文件元数据存储
├── public/
│   └── index.html     # 前端单页应用
└── uploads/           # 上传文件存储目录
```

---

## 运行方式

```bash
# 安装依赖
npm install

# 启动服务
npm start

# 访问网站
# 浏览器打开 http://localhost:3000
```
