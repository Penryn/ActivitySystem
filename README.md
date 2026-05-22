# ActivitySystem

活动管理系统单体仓库，包含前端 Vue 应用和后端 Go 服务。

## 目录结构

```text
.
├── backend/   # 原 Penryn/ActivitySystem，Go + Gin 后端服务
└── frontend/  # 原 Penryn/ActivitySystem-Front，Vue 3 + TypeScript + Vite
```

## 前端

```bash
cd frontend
npm install
npm run dev
```

## 后端

```bash
cd backend
go mod download
go run main.go
```

后端示例配置在 `backend/conf/config.example.yaml`。运行前请按本地环境补齐 MySQL、JWT 和服务端口配置。
