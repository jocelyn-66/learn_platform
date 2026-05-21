# 全面修复 CamelCaseJSONParser 字段名转换问题

## 问题分析

### 根本原因
`CamelCaseJSONParser` 会将前端发送的 camelCase 字段名（如 `resourceId`）转换为 snake_case（如 `resource_id`）。

但后端视图代码中大量使用 `request.data.get('camelCase')` 获取字段，导致获取不到值。

### 影响范围
通过搜索发现以下文件受影响：
- `chapters/views.py` - 多处使用 camelCase 字段名
- `resources/views.py` - 部分使用 camelCase 字段名
- `assignments/views.py` - 多处使用 camelCase 字段名
- `learning/views.py` - 使用 camelCase 字段名
- `history/views.py` - 已部分修复

## 修复方案

### 方案：统一修复所有视图的字段名获取

对于每个使用 `request.data.get('camelCase')` 的地方，改为：
```python
value = request.data.get('snake_case') or request.data.get('camelCase', default)
```

## 需要修复的文件和位置

### 1. chapters/views.py
- 第 87 行: `coverUrl` -> `cover_url`
- 第 142 行: `coverUrl` -> `cover_url`
- 第 239 行: `chapterIds` -> `chapter_ids`
- 第 296 行: `durationSec` -> `duration_sec`
- 第 297 行: `videoUrl` -> `video_url`
- 第 298 行: `docMarkdown` -> `doc_markdown`
- 第 299 行: `resourceId` -> `resource_id`
- 第 325 行: `lessonIds` -> `lesson_ids`
- 第 346 行: `durationSec` -> `duration_sec`
- 第 347 行: `videoUrl` -> `video_url`
- 第 348 行: `docMarkdown` -> `doc_markdown`
- 第 550 行: `inviteCode` -> `invite_code`
- 第 605 行: `courseIds` -> `course_ids`

### 2. resources/views.py
- 第 94 行: `docSubType` -> `doc_sub_type`
- 第 95 行: `fileExt` -> `file_ext`

### 3. assignments/views.py
- 第 49 行: `courseId` -> `course_id`
- 第 60 行: `totalScore` -> `total_score`
- 第 62 行: `assignedTo` -> `assigned_to`
- 第 162 行: `scheduledPublishAt` -> `scheduled_publish_at`
- 第 212 行: `totalScore` -> `total_score`
- 第 328 行: `courseId` -> `course_id`
- 第 331 行: `targetUsers` -> `target_users`
- 第 628 行: `parentId` -> `parent_id`

### 4. learning/views.py
- 第 21 行: `courseId` -> `course_id`
- 第 22 行: `lessonId` -> `lesson_id`
- 第 23 行: `progressPct` -> `progress_pct`

## 实施步骤

1. 修复 chapters/views.py 中的所有字段名
2. 修复 resources/views.py 中的字段名
3. 修复 assignments/views.py 中的字段名
4. 修复 learning/views.py 中的字段名
5. 测试验证

## 注意事项

- 每个字段都要同时支持 snake_case 和 camelCase，确保兼容性
- 重启 Django 服务使更改生效
- 需要重新上传视频测试
