# 视频播放和 /api/history/record 接口修复计划

## 问题分析

### 问题 1: 课程首页视频无法播放

**现象**: 学习页面 (LearnPage.vue) 视频播放器无法播放视频

**根本原因**:
1. 后端 `LessonDetailSerializer` 返回的字段名是 `videoUrl` (camelCase)
2. 但前端 `types/models.ts` 中 `Lesson` 类型定义的字段也是 `videoUrl`
3. 问题可能在于：
   - 之前上传的视频没有正确保存 `video_url` 到 Lesson 表
   - 或者序列化器没有正确返回 `videoUrl`

**需要检查**:
- LessonDetailSerializer 是否正确映射了 `video_url` -> `videoUrl`
- 数据库中已有数据的 `video_url` 字段是否为空

### 问题 2: /api/history/record 接口 400 错误

**现象**: 访问 `/api/history/record` 返回 400 Bad Request

**根本原因**:
1. **URL 路径不匹配**：
   - 前端调用的是 `/history/record` (在 history.ts 第 50、58 行)
   - 但主路由配置中 history 的 URL 前缀是 `api/history/`
   - 所以实际端点应该是 `/api/history/record`

2. **前端请求路径错误**：
   - 前端使用了 `/history/record` 而不是 `/api/history/record`
   - 这可能是代理配置问题，或者是路径写错了

**验证**：
- 查看 `learn_platform/urls.py` 第 33 行：`path('api/history/', include('history.urls'))`
- 查看 `history/urls.py` 第 8 行：`path('record', views.RecordHistoryView.as_view(), name='record_history')`
- 所以完整路径应该是 `/api/history/record`

## 修复方案

### 修复 1: 视频播放问题

**方案 A**: 如果数据库中 `video_url` 为空，需要数据修复
- 编写数据迁移脚本，将 Resource 的 `file_url` 同步到关联 Lesson 的 `video_url`

**方案 B**: 检查序列化器
- 确认 `LessonDetailSerializer` 正确返回 `videoUrl` 字段

### 修复 2: history/record 接口路径

**修改前端 history.ts**：
- 将 `/history/record` 改为 `/api/history/record`
- 或者检查 http 客户端是否已配置 baseURL

## 实施步骤

1. **检查并修复前端请求路径**
   - 修改 `front/src/stores/history.ts` 中的请求路径

2. **验证视频播放**
   - 检查 LessonDetailSerializer 返回的数据
   - 如有必要，修复已有数据

3. **测试验证**
   - 测试 history/record 接口
   - 测试视频播放功能
