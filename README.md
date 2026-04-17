# Short URL Web App

一个前后端分离的短链接 Web 应用：

- 输入原始链接，生成可分享的短链接
- 访问短链接后，自动跳转到原始链接

项目包含：

- 后端：Node.js + Express + PostgreSQL（负责生成短链、存储映射、查询原链接）
- 前端：React + Vite + TypeScript（负责创建短链与重定向页面）

## 功能特性

- 生成短链接（支持自定义短码）
- 短链接唯一性校验（避免冲突）
- 根据短码查询原始链接
- 前端自动跳转到原始链接
- 请求限流（Rate Limiting）
- API 文档（Swagger）
- 日志记录（Pino）

## 技术栈

### Backend

- Node.js (ESM)
- Express
- Sequelize
- PostgreSQL
- Swagger UI
- Pino / pino-http
- express-rate-limit

### Frontend

- React 19
- TypeScript
- Vite
- React Router
- TanStack Query
- React Hook Form
- Tailwind CSS + DaisyUI
- Jotai

## 项目结构

```text
short-url/
├─ backend-app/
│  ├─ src/
│  │  ├─ controllers/     # 业务逻辑（创建短链、查询原链接）
│  │  ├─ models/          # Sequelize 模型
│  │  ├─ routes/          # API 路由
│  │  ├─ scripts/         # 数据脚本（seed）
│  │  ├─ utils/           # DB、日志、限流、短链生成工具
│  │  ├─ app.js           # Express 应用配置
│  │  └─ server.js        # 服务启动入口
│  └─ package.json
├─ frontend-app/
│  ├─ src/
│  │  ├─ features/        # 页面级功能模块
│  │  ├─ hooks/           # 业务 hooks（创建短链 / 重定向）
│  │  ├─ pages/           # 路由页面
│  │  ├─ services/        # API 请求封装
│  │  └─ ui/              # 通用 UI 组件
│  └─ package.json
└─ README.md
```

## 工作流程

1. 用户在前端输入原始 URL（可选自定义短码）
2. 前端请求后端创建记录
3. 后端生成短码并保存映射：`urlCode -> originURL`
4. 前端展示短链接
5. 用户访问短链接路径（如 `/:urlCode`）
6. 前端调用后端查询原始链接，并在浏览器中跳转

## 快速开始

## 1) 环境要求

- Node.js 18+
- pnpm 10+
- PostgreSQL 14+

## 2) 克隆项目

```bash
git clone <your-repo-url>
cd short-url
```

## 3) 配置后端环境变量

在 `backend-app/.env` 中填写：

```env
# 允许跨域的前端地址，同时也会作为短链接前缀
PROJECT_URL=http://localhost:5173

# 生成短码长度
SHORT_URL_LENGTH=6

# PostgreSQL 连接配置
DB_HOST=127.0.0.1
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=short_url
```

> 注意：`PROJECT_URL` 在当前代码中既用于 CORS，也用于拼接短链接前缀。若前后端端口不同，请按你的实际访问域名调整。

## 4) 配置前端环境变量

在 `frontend-app/.env` 中填写：

```env
# 后端 API 前缀
VITE_LOCAL_API_URL=http://localhost:3000/v1
```

## 5) 安装依赖

分别安装前后端依赖：

```bash
cd backend-app
pnpm install

cd ../frontend-app
pnpm install
```

## 6) 启动项目

打开两个终端窗口。

启动后端：

```bash
cd backend-app
pnpm dev
```

启动前端：

```bash
cd frontend-app
pnpm dev
```

默认地址：

- 前端：http://localhost:5173
- 后端：http://localhost:3000
- API 文档：http://localhost:3000/api-docs

## 7) 可选：初始化数据

```bash
cd backend-app
pnpm seed
```

## API 概览

基础路径：`/v1`

### 创建短链接

- `POST /v1/urlRecord`

请求体：

```json
{
  "originURL": "https://example.com/very/long/path",
  "urlCode": "my-code"
}
```

字段说明：

- `originURL`：必填，原始链接
- `urlCode`：可选，自定义短码

返回（示例）：

```json
{
  "message": "URL record created successfully",
  "data": {
    "id": 1710000000000,
    "originURL": "https://example.com/very/long/path",
    "shortURL": "http://localhost:5173/my-code",
    "urlCode": "my-code"
  }
}
```

### 查询原始链接

- `GET /v1/:urlCode`

返回（示例）：

```json
{
  "message": "Success",
  "data": "https://example.com/very/long/path"
}
```

## 常见问题

### 1. 为什么访问短链接没有立即跳转？

当前实现是前端路由先接收 `/:urlCode`，再调用后端查询后执行跳转。这意味着访问者需要能加载前端页面。

### 2. CORS 报错怎么办？

请确保后端 `PROJECT_URL` 与你实际访问前端的地址完全一致（协议、域名、端口都要一致）。

### 3. 短码冲突怎么办？

后端会校验 `urlCode` 唯一性；若冲突会返回 `URL code already exists`。

## 后续可优化方向

- 增加访问统计（点击次数、来源、时间）
- 支持短链过期时间
- 增加用户体系与私有短链管理
- 新增服务端 302 重定向端点，避免依赖前端页面完成跳转
- 增加自动化测试（单元测试 / 集成测试）

## License

ISC
