# 前端与后端API对接计划

## 一、项目概述

将前端项目 `d:\GraduationProject\front\` 对接到后端项目 `d:\GraduationProject\learn_platform\` 的接口上。

### 技术栈
- **前端**: Vue 3 + TypeScript + Pinia + Axios + Element Plus
- **后端**: Django 5 + Django REST Framework + SimpleJWT + MySQL

### 核心配置
- 前端 baseURL: `/api`
- 后端 API 前缀: `/api`
- 认证方式: JWT Bearer Token
- 响应格式: `{ code: number, message: string, data: T }`
- 数据格式: 前端 camelCase ↔ 后端 snake_case (通过 DRF CamelCaseJSONParser 自动转换)

---

## 二、API 映射对照表

### 2.1 认证模块 (auth.ts)

| 前端调用 | 方法 | 后端路由 | 状态 |
|---------|------|---------|------|
| `/auth/login` | POST | `/api/auth/login` | ✅ 已配置 |
| `/auth/register` | POST | `/api/auth/register` | ✅ 已配置 |
| `/auth/me` | GET | `/api/auth/me` | ✅ 已配置 |
| `/auth/me` | PUT | `/api/auth/me` | ✅ 已配置 |
| `/auth/me/password` | PUT | `/api/auth/me/password` | ✅ 已配置 |
| `/auth/me/email` | PUT | `/api/auth/me/email` | ✅ 已配置 |
| `/auth/logout` | POST | `/api/auth/logout` | ✅ 已配置 |
| `/auth/send-verification-code` | POST | `/api/auth/send-verification-code` | ✅ 已配置 |
| `/auth/refresh` | POST | `/api/auth/refresh` | ✅ 已配置 (TokenRefreshView) |

### 2.2 课程模块 (course.ts)

| 前端调用 | 方法 | 后端路由 | 状态 |
|---------|------|---------|------|
| `/courses?q=` | GET | `/api/courses?q=` | ✅ 已配置 |
| `/courses/${courseId}` | GET | `/api/courses/<pk>` | ✅ 已配置 |
| `/courses/${courseId}/chapters` | GET | `/api/courses/<pk>/chapters` | ✅ 已配置 |
| `/courses/${courseId}/access` | GET | `/api/courses/<pk>/access` | ✅ 已配置 |
| `/courses/${courseId}/join` | POST | `/api/courses/<pk>/join` | ✅ 已配置 |
| `/courses/${courseId}/join-with-invite` | POST | `/api/courses/<pk>/join-with-invite` | ✅ 已配置 |
| `/lessons/${lessonId}` | GET | `/api/lessons/<pk>` | ✅ 已配置 |
| `/learning/progress` | POST | `/api/learning/progress` | ✅ 已配置 |

### 2.3 学生模块 (student.ts)

| 前端调用 | 方法 | 后端路由 | 状态 |
|---------|------|---------|------|
| `/student/courses` | GET | `/api/student/courses` | ✅ 已配置 |
| `/student/assignments` | GET | `/api/student/assignments` | ✅ 已配置 |
| `/student/assignments/${id}` | GET | `/api/student/assignments/<pk>` | ✅ 已配置 |
| `/student/assignments/${id}/submit` | POST | `/api/student/assignments/<pk>/submit` | ✅ 已配置 |
| `/student/assignments/${id}/comments` | GET | `/api/student/assignments/<pk>/comments` | ✅ 已配置 |
| `/student/assignments/${id}/comments` | POST | `/api/student/assignments/<pk>/comments` | ✅ 已配置 |

### 2.4 通知模块 (notification.ts)

| 前端调用 | 方法 | 后端路由 | 状态 |
|---------|------|---------|------|
| `/notifications` | GET | `/api/notifications` | ✅ 已配置 |
| `/notifications/${id}/read` | POST | `/api/notifications/<pk>/read` | ✅ 已配置 |
| `/notifications/read-all` | POST | `/api/notifications/read-all` | ✅ 已配置 |
| `/notifications/${id}` | DELETE | `/api/notifications/<pk>` | ✅ 已配置 |
| `/notifications/delete-batch` | POST | `/api/notifications/delete-batch` | ✅ 已配置 |

### 2.5 历史记录模块 (history.ts)

| 前端调用 | 方法 | 后端路由 | 状态 |
|---------|------|---------|------|
| `/history/settings` | GET | `/api/history/settings` | ✅ 已配置 |
| `/history/settings` | PUT | `/api/history/settings` | ✅ 已配置 |
| `/history` | GET | `/api/history` | ✅ 已配置 |
| `/history/${id}` | DELETE | `/api/history/<pk>` | ✅ 已配置 |
| `/history/clear` | POST | `/api/history/clear` | ✅ 已配置 |
| `/history/record` | POST | `/api/history/record` | ✅ 已配置 |

### 2.6 管理员模块 (admin.ts)

| 前端调用 | 方法 | 后端路由 | 状态 |
|---------|------|---------|------|
| `/admin/courses/${courseId}/resources` | GET | `/api/teacher/admin/courses/<course_id>/resources` | ⚠️ 路径不匹配 |
| `/admin/resources/${resourceId}/warn` | POST | `/api/teacher/admin/resources/<pk>/warn` | ✅ 已配置 |
| `/admin/resources/${resourceId}/offline` | POST | `/api/teacher/admin/resources/<pk>/offline` | ✅ 已配置 |
| `/admin/resources/offline-records` | GET | `/api/teacher/admin/resources/offline-records` | ✅ 已配置 |

**问题**: 前端调用 `/admin/courses/...` 但后端路由在 `/api/teacher/` 下，需要统一。

---

## 三、数据格式匹配检查

### 3.1 响应格式

**前端期望的统一响应格式**:
```typescript
interface ApiResponse<T> {
  code: number      // 0 表示成功
  message: string   // 提示信息
  data: T          // 实际数据
  traceId?: string // 追踪ID
}
```

**后端实现**: 所有视图已使用统一响应格式，通过 `utils/response.py` 中的 `success()` 和 `error()` 函数封装。

### 3.2 分页格式

**前端期望的分页格式**:
```typescript
interface PaginatedData<T> {
  list: T[]       // 数据列表
  page: number    // 当前页
  pageSize: number // 每页数量
  total: number   // 总数
}
```

**后端实现**: `utils/pagination.py` 中的 `CustomPagination` 已配置为返回扁平结构。

### 3.3 字段命名

- 前端使用 **camelCase** (如 `courseId`, `userName`)
- 后端使用 **snake_case** (如 `course_id`, `user_name`)
- 通过 DRF 的 `CamelCaseJSONParser` 和 `CamelCaseJSONRenderer` 自动转换

---

## 四、需要修复的问题

### 4.1 管理员资源管理路由前缀不一致

**问题描述**:
- 前端调用: `/api/admin/courses/${courseId}/resources`
- 后端路由: `/api/teacher/admin/courses/${courseId}/resources`

**解决方案**: 需要统一路由前缀，建议将管理员相关路由独立到 `/api/admin/` 前缀。

### 4.2 密码修改接口路径

**问题描述**:
- 前端调用: `/api/user/change-password`
- 后端配置: 已在 `learn_platform/urls.py` 中添加兼容路由

**状态**: ✅ 已添加兼容路由

---

## 五、前端配置

### 5.1 HTTP 客户端配置 (http.ts)

```typescript
export const http = axios.create({
  baseURL: '/api',
  timeout: 20_000,
})
```

**建议**: 如需在开发环境连接后端，需要配置代理或修改 baseURL。

### 5.2 开发环境代理配置

在前端 `vite.config.ts` 中添加代理:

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

---

## 六、实施步骤

### 步骤 1: 修复路由问题
1. 修复管理员资源管理路由前缀不一致问题
2. 确认所有路由正确配置

### 步骤 2: 配置前端代理
1. 修改前端 `vite.config.ts` 添加代理配置
2. 确保前端能够正确访问后端 API

### 步骤 3: 测试 API 连通性
1. 测试登录/注册接口
2. 测试需要认证的接口
3. 测试文件上传接口

### 步骤 4: 验证数据格式
1. 验证响应格式是否符合前端期望
2. 验证分页格式是否正确
3. 验证字段命名转换是否正常

---

## 七、测试清单

### 7.1 认证模块测试
- [ ] 用户注册 (含验证码)
- [ ] 用户登录
- [ ] 获取当前用户信息
- [ ] 更新用户信息
- [ ] 修改密码
- [ ] 更新邮箱
- [ ] Token 刷新
- [ ] 用户登出

### 7.2 课程模块测试
- [ ] 获取课程列表
- [ ] 获取课程详情
- [ ] 获取课程章节
- [ ] 检查课程访问权限
- [ ] 加入课程
- [ ] 使用邀请码加入课程
- [ ] 获取课时详情
- [ ] 更新学习进度

### 7.3 学生模块测试
- [ ] 获取我的课程列表
- [ ] 获取作业列表
- [ ] 获取作业详情
- [ ] 提交作业
- [ ] 获取作业评论
- [ ] 发表评论

### 7.4 通知模块测试
- [ ] 获取通知列表
- [ ] 标记通知已读
- [ ] 标记所有通知已读
- [ ] 删除通知
- [ ] 批量删除通知

### 7.5 历史记录模块测试
- [ ] 获取历史记录设置
- [ ] 更新历史记录设置
- [ ] 获取历史记录列表
- [ ] 删除历史记录
- [ ] 清空历史记录
- [ ] 记录课程访问
- [ ] 记录课时访问

### 7.6 管理员模块测试
- [ ] 获取课程资源列表
- [ ] 警告资源上传者
- [ ] 下架资源
- [ ] 获取下架记录

---

## 八、附录

### 8.1 后端项目结构

```
learn_platform/
├── learn_platform/      # 项目配置
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── userauth/           # 用户认证
├── courses/            # 课程管理
├── chapters/           # 章节管理
├── assignments/        # 作业管理
├── learning/           # 学习记录
├── notifications/      # 通知管理
├── history/            # 历史记录
├── resources/          # 资源管理
├── systemlogs/         # 系统日志
└── users/              # 用户管理
```

### 8.2 前端 Store 结构

```
front/src/stores/
├── auth.ts            # 认证状态
├── course.ts          # 课程状态
├── student.ts         # 学生状态
├── notification.ts    # 通知状态
├── history.ts         # 历史记录状态
├── admin.ts           # 管理员状态
└── ui.ts              # UI 状态
```

### 8.3 关键配置文件

- **后端**: `learn_platform/settings.py`, `learn_platform/urls.py`
- **前端**: `front/vite.config.ts`, `front/src/lib/http.ts`
