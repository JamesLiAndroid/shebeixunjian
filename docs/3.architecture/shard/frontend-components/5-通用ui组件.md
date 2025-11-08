# 5. 通用UI组件

### 5.1 部门树选择器

**文件路径**: `src/components/DeptTreeSelect/index.vue`

**功能**: 部门树形选择，支持 v-model

```vue
<template>
  <el-tree-select
    v-model="selectedValue"
    :data="deptTree"
    :props="{ label: 'deptName', value: 'deptId' }"
    check-strictly
    :render-after-expand="false"
    placeholder="请选择部门"
    @change="handleChange"
  />
</template>

<script setup lang="ts">
import { ref, watch, onMounted } from 'vue';
import { deptApi } from '@/api/system/dept';
import type { Department } from '@/types/models';

const props = defineProps<{
  modelValue?: number;
}>();

const emit = defineEmits<{
  'update:modelValue': [value: number | undefined];
}>();

const selectedValue = ref(props.modelValue);
const deptTree = ref<Department[]>([]);

watch(() => props.modelValue, (val) => {
  selectedValue.value = val;
});

const handleChange = (val: number) => {
  emit('update:modelValue', val);
};

const getDeptTree = async () => {
  const { data } = await deptApi.tree();
  deptTree.value = data;
};

onMounted(() => {
  getDeptTree();
});
</script>
```

### 5.2 用户选择器

**文件路径**: `src/components/UserSelect/index.vue`

**功能**: 用户选择，支持远程搜索、角色过滤

### 5.3 路线选择器

**文件路径**: `src/components/RouteSelect/index.vue`

**功能**: 路线选择，支持远程搜索

### 5.4 周期选择器

**文件路径**: `src/components/CycleSelect/index.vue`

**功能**: 周期规则选择，支持远程搜索

### 5.5 时段选择器

**文件路径**: `src/components/TimePeriodSelect/index.vue`

**功能**: 时段定义选择，支持远程搜索

### 5.6 文件上传组件

**文件路径**: `src/components/FileUpload/index.vue`

**功能**: 图片/视频上传，支持压缩

### 5.7 Excel导入组件

**文件路径**: `src/components/ExcelImport/index.vue`

**功能**: Excel文件导入，模板下载

---
