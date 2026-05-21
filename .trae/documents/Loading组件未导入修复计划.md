# Loading 组件未导入修复计划

## 问题描述

老师登录后，一直会有警告：
```
TeacherCoursesPage.vue:318 [Vue warn]: Failed to resolve component: Loading
If this is a native custom element, make sure to exclude it from component resolution via compilerOptions.isCustomElement.
```

## 问题分析

### 代码检查

**文件**: `front/src/pages/teacher/TeacherCoursesPage.vue`

第 287 行使用了 `<Loading />` 组件：
```vue
<div v-if="studentsDialog.loading" class="py-8 text-center">
  <ElIcon class="is-loading"><Loading /></ElIcon>
  <span class="ml-2">加载中...</span>
</div>
```

但没有导入 `Loading` 图标组件。

### 问题根源

Element Plus 的图标需要从 `@element-plus/icons-vue` 导入，但文件中没有导入 `Loading` 图标。

## 修复方案

### 方案：导入 Loading 图标

在 `<script setup>` 中添加导入：
```typescript
import { Loading } from '@element-plus/icons-vue'
```

或者使用 `lucide-vue-next` 的 `Loader2` 图标替代（如果项目主要使用 lucide 图标）。

## 实施步骤

1. [ ] 修改 `TeacherCoursesPage.vue` 导入 Loading 图标
2. [ ] 检查其他老师页面是否有同样问题
3. [ ] 测试修复效果

## 需要检查的文件

- TeacherCoursesPage.vue ✅
- TeacherNotificationPublishPage.vue
- TeacherInviteManagerPage.vue
- TeacherCourseEditPage.vue
- TeacherAssignmentEditPage.vue
