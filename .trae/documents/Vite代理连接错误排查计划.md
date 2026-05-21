# Vite 代理连接错误排查计划

## 问题描述

前端报错：
```
13:08:49 [vite] http proxy error: /api/notifications/
AggregateError [ECONNREFUSED]:
    at internalConnectMultiple (node:net:1134:18)
    at afterConnectMultiple (node:net:1715:7) (x2)
```

## 问题分析

### 错误含义

`ECONNREFUSED` 表示**连接被拒绝**，Vite 开发服务器的代理无法连接到后端服务器。

### 可能的原因

1. **后端服务器未启动** - Django 服务没有运行
2. **后端端口错误** - Django 没有运行在 8000 端口
3. **代理配置错误** - Vite 代理配置不正确
4. **防火墙/网络问题** - 本地网络连接被阻止

## 排查步骤

### 步骤 1: 检查后端服务器是否运行

在浏览器中直接访问：
```
http://localhost:8000/api/admin/users
```

如果无法访问，说明 Django 服务器没有启动。

### 步骤 2: 检查 Vite 代理配置

**文件**: `front/vite.config.ts`

确认代理配置：
```typescript
server: {
  proxy: {
    '/api': {
      target: 'http://localhost:8000',
      changeOrigin: true,
    },
  },
}
```

### 步骤 3: 启动后端服务器

如果 Django 没有运行，需要启动：
```bash
cd d:\GraduationProject\learn_platform
.venv\Scripts\python.exe manage.py runserver 8000
```

### 步骤 4: 检查后端端口

确认 Django 运行在 8000 端口，如果端口被占用，Django 可能会使用其他端口（如 8001）。

启动时会显示：
```
Starting development server at http://127.0.0.1:8000/
```

## 解决方案

### 方案 1: 启动 Django 服务器

确保 Django 服务器已启动并运行在 8000 端口。

### 方案 2: 修改代理配置（如果后端端口不同）

如果 Django 运行在其他端口（如 8001），修改 `vite.config.ts`：
```typescript
server: {
  proxy: {
    '/api': {
      target: 'http://localhost:8001',  // 修改为实际端口
      changeOrigin: true,
    },
  },
}
```

### 方案 3: 检查防火墙/杀毒软件

确保防火墙或杀毒软件没有阻止本地连接。

## 实施步骤

1. [ ] 检查 Django 服务器是否运行
2. [ ] 检查 Django 实际运行的端口
3. [ ] 确认 Vite 代理配置正确
4. [ ] 测试连接
