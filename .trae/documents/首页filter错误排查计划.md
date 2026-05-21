# 首页 filter 错误排查计划

## 问题描述

学生登录后，进入首页报错：

```
main.ts:71 TypeError: state.list.filter is not a function 
     at Proxy.unreadCount (notification.ts:21:40)

main.ts:71 TypeError: course.courses.filter is not a function 
     at ComputedRefImpl.fn (HomePage.vue:15:51)
```

## 问题分析

### 错误 1: notification.ts - state.list.filter is not a function

**前端代码** (`front/src/stores/notification.ts`):
```typescript
state: () => ({
  list: [] as NotificationItem[],
}),
getters: {
  unreadCount: (state) => state.list.filter((n) => !n.read).length,
}
```

**后端代码** (`learn_platform/notifications/views.py`):
```python
class NotificationListView(APIView):
    def get(self, request):
        ...
        return paginator.get_paginated_response(serializer.data)
```

**问题**: 后端返回的是分页格式 `{ list: [...], page: 1, pageSize: 10, total: 100 }`，但前端期望直接是数组 `NotificationItem[]`。

前端第 34-35 行：
```typescript
const data = res.data as { code: number; message: string; data: NotificationItem[] }
this.list = data.data  // 这里 data.data 实际上是 { list, page, pageSize, total }
```

### 错误 2: HomePage.vue - course.courses.filter is not a function

**前端代码** (`front/src/pages/HomePage.vue`):
```typescript
const recommended = computed(() => course.courses.filter((c) => c.status === 'PUBLISHED').slice(0, 8))
```

**后端代码** (`learn_platform/courses/views.py`):
```python
class CourseListView(APIView):
    def get(self, request):
        ...
        return paginator.get_paginated_response(serializer.data)
```

**问题**: 同样的问题，后端返回分页格式，前端期望直接是数组。

前端 `course.ts` 第 48-49 行：
```typescript
const data = res.data as { code: number; message: string; data: CourseSummary[] }
this.courses = data.data  // 这里 data.data 实际上是 { list, page, pageSize, total }
```

## 根本原因

前端期望的响应格式：
```typescript
{ code: 0, message: 'success', data: CourseSummary[] }
```

后端实际返回的格式：
```typescript
{ code: 0, message: 'success', data: { list: CourseSummary[], page: 1, pageSize: 10, total: 100 } }
```

**问题**: 后端分页返回的数据结构是 `{ list, page, pageSize, total }`，但前端直接赋值给数组变量。

## 修复方案

### 方案 A: 修改前端 Store（推荐）

修改前端 store，正确处理分页响应：

**notification.ts**:
```typescript
const data = res.data as { 
  code: number; 
  message: string; 
  data: { list: NotificationItem[]; page: number; pageSize: number; total: number }
}
this.list = data.data.list  // 取 list 字段
```

**course.ts**:
```typescript
const data = res.data as { 
  code: number; 
  message: string; 
  data: { list: CourseSummary[]; page: number; pageSize: number; total: number }
}
this.courses = data.data.list  // 取 list 字段
```

### 方案 B: 修改后端视图

为不需要分页的接口（如通知列表、课程列表）添加 `pagination_class = None`，直接返回数组。

但这样可能会影响其他功能，不推荐。

## 实施步骤

1. [ ] 修改 `front/src/stores/notification.ts` - 正确处理分页响应
2. [ ] 修改 `front/src/stores/course.ts` - 正确处理分页响应
3. [ ] 检查其他 store 是否有同样问题
4. [ ] 测试首页加载

## 影响范围

需要检查以下 store 文件：
- `front/src/stores/notification.ts` - ✅ 已确认有问题
- `front/src/stores/course.ts` - ✅ 已确认有问题
- `front/src/stores/student.ts` - 需要检查
- `front/src/stores/history.ts` - 需要检查
- `front/src/stores/admin.ts` - 需要检查
