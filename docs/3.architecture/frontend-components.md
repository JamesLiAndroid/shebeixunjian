# 前端组件架构文档

**文档版本**: 1.0
**创建日期**: 2025-11-05
**所属项目**: 设备巡检管理系统
**技术栈**: Vue 3 + TypeScript + Element Plus + Pinia

---

## 概述

本文档定义了**设备巡检管理系统**前端的核心组件架构。前端采用 **ruoyiflex-elementplus-ts** 模板，基于 Vue 3 Composition API，使用 TypeScript 确保类型安全。

---

## 前端架构总览

```mermaid
graph TB
    subgraph "视图层 (Views)"
        A1[系统管理页面]
        A2[巡检配置页面]
        A3[任务管理页面]
        A4[记录查询页面]
    end

    subgraph "组件层 (Components)"
        B1[通用UI组件]
        B2[业务组件]
    end

    subgraph "状态管理层 (Pinia Stores)"
        C1[用户状态]
        C2[巡检配置状态]
        C3[任务状态]
    end

    subgraph "API层 (API Services)"
        D1[用户API]
        D2[巡检配置API]
        D3[任务API]
        D4[记录API]
    end

    subgraph "工具层 (Utils)"
        E1[HTTP请求封装]
        E2[日期工具]
        E3[表单验证]
    end

    A1 --> B1
    A2 --> B1
    A2 --> B2
    A3 --> B1

    A2 --> C2
    A3 --> C3

    A1 --> D1
    A2 --> D2
    A3 --> D3
    A4 --> D4

    D1 --> E1
    D2 --> E1

    style C2 fill:#fff4e6
    style D2 fill:#e1f5ff
```

---

## 1. 系统管理页面组件

### 1.1 用户管理页面

**文件路径**: `src/views/system/user/index.vue`

**功能描述**:
- 用户列表展示（分页、搜索、导出）
- 新增用户（弹窗表单）
- 编辑用户（弹窗表单）
- 删除用户（确认提示）
- 重置密码
- 用户状态启停
- 角色分配

**关键代码**:

```vue
<template>
  <div class="user-management">
    <!-- 搜索区域 -->
    <el-form :inline="true" :model="queryForm" class="search-form">
      <el-form-item label="用户名称">
        <el-input v-model="queryForm.username" placeholder="请输入用户名称" clearable />
      </el-form-item>
      <el-form-item label="所属部门">
        <dept-tree-select v-model="queryForm.deptId" placeholder="请选择部门" />
      </el-form-item>
      <el-form-item label="用户状态">
        <el-select v-model="queryForm.status" placeholder="请选择状态" clearable>
          <el-option label="正常" :value="0" />
          <el-option label="停用" :value="1" />
        </el-select>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="handleQuery">查询</el-button>
        <el-button @click="resetQuery">重置</el-button>
      </el-form-item>
    </el-form>

    <!-- 操作按钮 -->
    <el-row :gutter="10" class="mb-2">
      <el-col :span="1.5">
        <el-button type="primary" icon="Plus" @click="handleAdd">新增</el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button type="success" icon="Download" @click="handleExport">导出</el-button>
      </el-col>
    </el-row>

    <!-- 用户列表表格 -->
    <el-table v-loading="loading" :data="userList" border>
      <el-table-column label="用户ID" prop="userId" width="80" />
      <el-table-column label="用户名称" prop="username" width="120" />
      <el-table-column label="姓名" prop="realName" width="100" />
      <el-table-column label="所属部门" prop="deptName" width="150" />
      <el-table-column label="角色" prop="roleNames" width="200">
        <template #default="{ row }">
          <el-tag v-for="role in row.roleNames" :key="role" class="mr-1">
            {{ role }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column label="手机号" prop="phone" width="120" />
      <el-table-column label="状态" prop="status" width="80">
        <template #default="{ row }">
          <el-switch
            v-model="row.status"
            :active-value="0"
            :inactive-value="1"
            @change="handleStatusChange(row)"
          />
        </template>
      </el-table-column>
      <el-table-column label="创建时间" prop="createTime" width="160" />
      <el-table-column label="操作" fixed="right" width="200">
        <template #default="{ row }">
          <el-button link type="primary" @click="handleEdit(row)">编辑</el-button>
          <el-button link type="primary" @click="handleResetPassword(row)">重置密码</el-button>
          <el-button link type="danger" @click="handleDelete(row)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 分页 -->
    <pagination
      v-model:page="queryForm.pageNum"
      v-model:limit="queryForm.pageSize"
      :total="total"
      @pagination="getUserList"
    />

    <!-- 新增/编辑弹窗 -->
    <el-dialog v-model="dialogVisible" :title="dialogTitle" width="600px">
      <el-form ref="formRef" :model="formData" :rules="formRules" label-width="100px">
        <el-form-item label="用户名称" prop="username">
          <el-input v-model="formData.username" placeholder="请输入用户名称" />
        </el-form-item>
        <el-form-item label="姓名" prop="realName">
          <el-input v-model="formData.realName" placeholder="请输入姓名" />
        </el-form-item>
        <el-form-item label="所属部门" prop="deptId">
          <dept-tree-select v-model="formData.deptId" placeholder="请选择部门" />
        </el-form-item>
        <el-form-item label="角色" prop="roleIds">
          <el-select v-model="formData.roleIds" multiple placeholder="请选择角色">
            <el-option
              v-for="role in roleOptions"
              :key="role.roleId"
              :label="role.roleName"
              :value="role.roleId"
            />
          </el-select>
        </el-form-item>
        <el-form-item label="手机号" prop="phone">
          <el-input v-model="formData.phone" placeholder="请输入手机号" />
        </el-form-item>
        <el-form-item label="邮箱" prop="email">
          <el-input v-model="formData.email" placeholder="请输入邮箱" />
        </el-form-item>
        <el-form-item label="用户状态" prop="status">
          <el-radio-group v-model="formData.status">
            <el-radio :label="0">正常</el-radio>
            <el-radio :label="1">停用</el-radio>
          </el-radio-group>
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" @click="handleSubmit">确定</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';
import { userApi } from '@/api/system/user';
import { roleApi } from '@/api/system/role';
import type { User, Role, PageQuery, PageResult } from '@/types/models';
import DeptTreeSelect from '@/components/DeptTreeSelect/index.vue';
import Pagination from '@/components/Pagination/index.vue';

// 查询参数
const queryForm = reactive<PageQuery & { username?: string; deptId?: number; status?: number }>({
  pageNum: 1,
  pageSize: 10,
  username: '',
  deptId: undefined,
  status: undefined
});

// 列表数据
const loading = ref(false);
const userList = ref<User[]>([]);
const total = ref(0);

// 弹窗
const dialogVisible = ref(false);
const dialogTitle = ref('新增用户');
const formRef = ref();
const formData = reactive<Partial<User>>({
  username: '',
  realName: '',
  deptId: undefined,
  roleIds: [],
  phone: '',
  email: '',
  status: 0
});

// 角色选项
const roleOptions = ref<Role[]>([]);

// 表单验证规则
const formRules = {
  username: [{ required: true, message: '请输入用户名称', trigger: 'blur' }],
  realName: [{ required: true, message: '请输入姓名', trigger: 'blur' }],
  deptId: [{ required: true, message: '请选择部门', trigger: 'change' }],
  phone: [
    { required: true, message: '请输入手机号', trigger: 'blur' },
    { pattern: /^1[3-9]\d{9}$/, message: '手机号格式不正确', trigger: 'blur' }
  ]
};

// 获取用户列表
const getUserList = async () => {
  loading.value = true;
  try {
    const { data } = await userApi.list(queryForm);
    userList.value = data.rows;
    total.value = data.total;
  } finally {
    loading.value = false;
  }
};

// 获取角色列表
const getRoleList = async () => {
  const { data } = await roleApi.list({ pageNum: 1, pageSize: 100 });
  roleOptions.value = data.rows;
};

// 查询
const handleQuery = () => {
  queryForm.pageNum = 1;
  getUserList();
};

// 重置查询
const resetQuery = () => {
  Object.assign(queryForm, { pageNum: 1, pageSize: 10, username: '', deptId: undefined, status: undefined });
  getUserList();
};

// 新增
const handleAdd = () => {
  dialogTitle.value = '新增用户';
  Object.assign(formData, { username: '', realName: '', deptId: undefined, roleIds: [], phone: '', email: '', status: 0 });
  dialogVisible.value = true;
};

// 编辑
const handleEdit = (row: User) => {
  dialogTitle.value = '编辑用户';
  Object.assign(formData, row);
  dialogVisible.value = true;
};

// 提交表单
const handleSubmit = async () => {
  await formRef.value.validate();

  try {
    if (formData.userId) {
      await userApi.update(formData.userId, formData);
      ElMessage.success('修改成功');
    } else {
      await userApi.create(formData);
      ElMessage.success('新增成功');
    }
    dialogVisible.value = false;
    getUserList();
  } catch (error) {
    console.error(error);
  }
};

// 删除
const handleDelete = async (row: User) => {
  await ElMessageBox.confirm('确认删除该用户吗？', '提示', { type: 'warning' });

  try {
    await userApi.delete(row.userId);
    ElMessage.success('删除成功');
    getUserList();
  } catch (error) {
    console.error(error);
  }
};

// 状态切换
const handleStatusChange = async (row: User) => {
  try {
    await userApi.changeStatus(row.userId, row.status);
    ElMessage.success('状态修改成功');
  } catch (error) {
    row.status = row.status === 0 ? 1 : 0; // 恢复原状态
  }
};

// 重置密码
const handleResetPassword = async (row: User) => {
  await ElMessageBox.confirm('确认重置该用户密码为123456吗？', '提示', { type: 'warning' });

  try {
    await userApi.resetPassword(row.userId, '123456');
    ElMessage.success('密码重置成功');
  } catch (error) {
    console.error(error);
  }
};

// 导出
const handleExport = async () => {
  // 导出Excel逻辑
  ElMessage.success('导出成功');
};

onMounted(() => {
  getUserList();
  getRoleList();
});
</script>

<style scoped lang="scss">
.user-management {
  padding: 20px;
}

.search-form {
  background: #fff;
  padding: 20px;
  margin-bottom: 20px;
}

.mb-2 {
  margin-bottom: 20px;
}

.mr-1 {
  margin-right: 10px;
}
</style>
```

### 1.2 部门管理页面

**文件路径**: `src/views/system/dept/index.vue`

**功能描述**:
- 部门树形展示
- 新增部门（父子关系）
- 编辑部门
- 删除部门（检查是否有子部门和用户）
- 拖拽排序

**关键特性**:
- 使用 `el-tree` 组件展示部门树
- 支持拖拽调整部门层级
- 递归查询子部门

---

## 2. 巡检配置页面组件

### 2.1 巡检点位管理页面

**文件路径**: `src/views/inspection/config/point/index.vue`

**功能描述**:
- 点位列表展示（分页、搜索、导出）
- 新增点位（NFC 卡片绑定、巡查项目配置）
- 编辑点位（锁定状态提示）
- 删除点位（检查是否被路线引用）
- 批量导入点位（Excel）
- 巡查项目管理（动态表单）

**关键代码**:

```vue
<template>
  <div class="point-management">
    <!-- 点位列表 -->
    <el-table :data="pointList" border>
      <el-table-column label="点位编号" prop="pointCode" width="120" />
      <el-table-column label="点位名称" prop="pointName" width="150" />
      <el-table-column label="NFC卡片UID" prop="nfcUid" width="200" />
      <el-table-column label="位置描述" prop="location" width="200" />
      <el-table-column label="巡查项目数量" width="120">
        <template #default="{ row }">
          {{ row.inspectionItems?.length || 0 }} 项
        </template>
      </el-table-column>
      <el-table-column label="锁定状态" width="100">
        <template #default="{ row }">
          <el-tag v-if="row.lockCount > 0" type="danger">已锁定</el-tag>
          <el-tag v-else type="success">未锁定</el-tag>
        </template>
      </el-table-column>
      <el-table-column label="操作" fixed="right" width="200">
        <template #default="{ row }">
          <el-button link type="primary" @click="handleEdit(row)">编辑</el-button>
          <el-button
            link
            type="primary"
            @click="handleManageItems(row)"
          >
            巡查项目
          </el-button>
          <el-button
            link
            type="danger"
            :disabled="row.lockCount > 0"
            @click="handleDelete(row)"
          >
            删除
          </el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 编辑点位弹窗 -->
    <el-dialog v-model="dialogVisible" :title="dialogTitle" width="800px">
      <el-form ref="formRef" :model="formData" :rules="formRules" label-width="120px">
        <el-form-item label="点位名称" prop="pointName">
          <el-input v-model="formData.pointName" placeholder="请输入点位名称" />
        </el-form-item>
        <el-form-item label="点位编号" prop="pointCode">
          <el-input v-model="formData.pointCode" placeholder="请输入点位编号" />
        </el-form-item>
        <el-form-item label="所属部门" prop="deptId">
          <dept-tree-select v-model="formData.deptId" placeholder="请选择部门" />
        </el-form-item>
        <el-form-item label="NFC卡片UID" prop="nfcUid">
          <el-input v-model="formData.nfcUid" placeholder="请输入NFC卡片UID">
            <template #append>
              <el-button @click="handleScanNFC">扫描</el-button>
            </template>
          </el-input>
          <div class="form-tip">提示：可使用 NFC 读卡器扫描卡片获取 UID</div>
        </el-form-item>
        <el-form-item label="位置描述" prop="location">
          <el-input v-model="formData.location" type="textarea" placeholder="请输入位置描述" />
        </el-form-item>
        <el-form-item label="备注">
          <el-input v-model="formData.remark" type="textarea" placeholder="请输入备注" />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" @click="handleSubmit">确定</el-button>
      </template>
    </el-dialog>

    <!-- 巡查项目管理弹窗 -->
    <el-dialog v-model="itemDialogVisible" title="巡查项目管理" width="900px">
      <el-button type="primary" icon="Plus" @click="handleAddItem" class="mb-2">
        新增项目
      </el-button>

      <el-table :data="inspectionItems" border>
        <el-table-column label="排序" width="80">
          <template #default="{ row }">
            <el-input-number v-model="row.orderNum" :min="1" size="small" />
          </template>
        </el-table-column>
        <el-table-column label="项目名称" prop="itemName" width="150" />
        <el-table-column label="项目类型" width="100">
          <template #default="{ row }">
            <el-tag v-if="row.itemType === 'status'" type="success">状态型</el-tag>
            <el-tag v-else-if="row.itemType === 'numeric'" type="warning">数值型</el-tag>
            <el-tag v-else type="info">文本型</el-tag>
          </template>
        </el-table-column>
        <el-table-column label="配置信息" width="300">
          <template #default="{ row }">
            <!-- 状态型 -->
            <span v-if="row.itemType === 'status'">
              选项: {{ row.options }}
            </span>
            <!-- 数值型 -->
            <span v-else-if="row.itemType === 'numeric'">
              范围: {{ row.minValue }} ~ {{ row.maxValue }} {{ row.unit }}
            </span>
            <!-- 文本型 -->
            <span v-else>
              自由填写
            </span>
          </template>
        </el-table-column>
        <el-table-column label="是否必填" width="100">
          <template #default="{ row }">
            <el-tag v-if="row.required === 1" type="danger">必填</el-tag>
            <el-tag v-else>非必填</el-tag>
          </template>
        </el-table-column>
        <el-table-column label="操作" width="150">
          <template #default="{ row, $index }">
            <el-button link type="primary" @click="handleEditItem(row, $index)">编辑</el-button>
            <el-button link type="danger" @click="handleDeleteItem($index)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>

      <template #footer>
        <el-button @click="itemDialogVisible = false">取消</el-button>
        <el-button type="primary" @click="handleSaveItems">保存</el-button>
      </template>
    </el-dialog>

    <!-- 新增/编辑巡查项目弹窗 -->
    <el-dialog v-model="itemFormDialogVisible" :title="itemFormTitle" width="600px">
      <el-form ref="itemFormRef" :model="itemFormData" label-width="120px">
        <el-form-item label="项目名称" prop="itemName">
          <el-input v-model="itemFormData.itemName" placeholder="请输入项目名称" />
        </el-form-item>
        <el-form-item label="项目类型" prop="itemType">
          <el-radio-group v-model="itemFormData.itemType">
            <el-radio label="status">状态型（正常/异常）</el-radio>
            <el-radio label="numeric">数值型（带范围）</el-radio>
            <el-radio label="text">文本型（自由填写）</el-radio>
          </el-radio-group>
        </el-form-item>

        <!-- 状态型配置 -->
        <template v-if="itemFormData.itemType === 'status'">
          <el-form-item label="可选项" prop="options">
            <el-input
              v-model="itemFormData.options"
              placeholder="多个选项用逗号分隔，如：正常,异常"
            />
          </el-form-item>
        </template>

        <!-- 数值型配置 -->
        <template v-if="itemFormData.itemType === 'numeric'">
          <el-form-item label="最小值" prop="minValue">
            <el-input-number v-model="itemFormData.minValue" :precision="2" />
          </el-form-item>
          <el-form-item label="最大值" prop="maxValue">
            <el-input-number v-model="itemFormData.maxValue" :precision="2" />
          </el-form-item>
          <el-form-item label="单位" prop="unit">
            <el-input v-model="itemFormData.unit" placeholder="如：℃、kPa、V" />
          </el-form-item>
        </template>

        <el-form-item label="是否必填">
          <el-switch
            v-model="itemFormData.required"
            :active-value="1"
            :inactive-value="0"
          />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="itemFormDialogVisible = false">取消</el-button>
        <el-button type="primary" @click="handleSubmitItem">确定</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';
import { pointApi } from '@/api/inspection/point';
import type { InspectionPoint, InspectionItem } from '@/types/models';
import DeptTreeSelect from '@/components/DeptTreeSelect/index.vue';

// 点位列表
const pointList = ref<InspectionPoint[]>([]);

// 巡查项目列表
const inspectionItems = ref<InspectionItem[]>([]);
const currentPoint = ref<InspectionPoint>();

// 巡查项目表单
const itemFormDialogVisible = ref(false);
const itemFormTitle = ref('新增巡查项目');
const itemFormData = reactive<Partial<InspectionItem>>({
  itemName: '',
  itemType: 'status',
  options: '正常,异常',
  minValue: undefined,
  maxValue: undefined,
  unit: '',
  required: 1
});
const editingItemIndex = ref(-1);

// 管理巡查项目
const handleManageItems = (row: InspectionPoint) => {
  currentPoint.value = row;
  inspectionItems.value = row.inspectionItems || [];
  itemDialogVisible.value = true;
};

// 新增巡查项目
const handleAddItem = () => {
  itemFormTitle.value = '新增巡查项目';
  Object.assign(itemFormData, {
    itemName: '',
    itemType: 'status',
    options: '正常,异常',
    minValue: undefined,
    maxValue: undefined,
    unit: '',
    required: 1
  });
  editingItemIndex.value = -1;
  itemFormDialogVisible.value = true;
};

// 编辑巡查项目
const handleEditItem = (row: InspectionItem, index: number) => {
  itemFormTitle.value = '编辑巡查项目';
  Object.assign(itemFormData, row);
  editingItemIndex.value = index;
  itemFormDialogVisible.value = true;
};

// 提交巡查项目
const handleSubmitItem = () => {
  if (editingItemIndex.value >= 0) {
    // 编辑
    Object.assign(inspectionItems.value[editingItemIndex.value], itemFormData);
  } else {
    // 新增
    inspectionItems.value.push({
      ...itemFormData,
      orderNum: inspectionItems.value.length + 1
    } as InspectionItem);
  }
  itemFormDialogVisible.value = false;
};

// 删除巡查项目
const handleDeleteItem = (index: number) => {
  inspectionItems.value.splice(index, 1);
};

// 保存巡查项目
const handleSaveItems = async () => {
  try {
    await pointApi.updateItems(currentPoint.value!.pointId, inspectionItems.value);
    ElMessage.success('保存成功');
    itemDialogVisible.value = false;
    // 刷新列表
  } catch (error) {
    console.error(error);
  }
};
</script>
```

### 2.2 巡检路线管理页面

**文件路径**: `src/views/inspection/config/route/index.vue`

**功能描述**:
- 路线列表展示（显示绑定的时段和周期）
- 新增路线（点位拖拽排序、时段选择、周期选择）
- 编辑路线（锁定状态提示）
- 路线详情（显示完整点位列表、时段信息、周期信息）
- 路线预览（显示未来10次巡检日期及时段）

**关键代码**:

```vue
<template>
  <div class="route-management">
    <!-- 路线表格 -->
    <el-table :data="routeList" border>
      <el-table-column label="路线编号" prop="routeCode" width="120" />
      <el-table-column label="路线名称" prop="routeName" width="150" />
      <el-table-column label="点位数量" width="100">
        <template #default="{ row }">
          {{ row.points?.length || 0 }} 个
        </template>
      </el-table-column>
      <el-table-column label="时段定义" width="150">
        <template #default="{ row }">
          <el-tag v-if="row.period" type="success">
            {{ row.period.periodName }}
          </el-tag>
          <span v-else class="text-gray">未绑定</span>
        </template>
      </el-table-column>
      <el-table-column label="周期规则" width="150">
        <template #default="{ row }">
          <el-tag v-if="row.cycle" type="warning">
            {{ row.cycle.cycleName }}
          </el-tag>
          <span v-else class="text-gray">未绑定</span>
        </template>
      </el-table-column>
      <el-table-column label="锁定状态" width="100">
        <template #default="{ row }">
          <el-tag v-if="row.lockCount > 0" type="danger">
            已锁定 ({{ row.lockCount }})
          </el-tag>
          <el-tag v-else type="success">未锁定</el-tag>
        </template>
      </el-table-column>
      <el-table-column label="操作" fixed="right" width="300">
        <template #default="{ row }">
          <el-button link type="primary" @click="handleViewDetail(row)">详情</el-button>
          <el-button link type="primary" @click="handlePreview(row)">预览</el-button>
          <el-button link type="primary" @click="handleEdit(row)">编辑</el-button>
          <el-button
            link
            type="danger"
            :disabled="row.lockCount > 0"
            @click="handleDelete(row)"
          >
            删除
          </el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 新增/编辑路线弹窗 -->
    <el-dialog v-model="dialogVisible" :title="dialogTitle" width="900px">
      <el-form ref="formRef" :model="formData" label-width="120px">
        <el-form-item label="路线名称" prop="routeName">
          <el-input v-model="formData.routeName" placeholder="请输入路线名称" />
        </el-form-item>
        <el-form-item label="路线编号" prop="routeCode">
          <el-input v-model="formData.routeCode" placeholder="请输入路线编号" />
        </el-form-item>
        <el-form-item label="所属部门" prop="deptId">
          <dept-tree-select v-model="formData.deptId" placeholder="请选择部门" />
        </el-form-item>

        <el-form-item label="时段定义">
          <time-period-select
            v-model="formData.periodId"
            placeholder="请选择时段定义（可选）"
            clearable
          />
          <div class="form-tip">
            提示：绑定时段后，每次巡检会为每个时段生成一条任务
          </div>
        </el-form-item>

        <el-form-item label="周期规则">
          <cycle-select
            v-model="formData.cycleId"
            placeholder="请选择周期规则（可选）"
            clearable
          />
          <div class="form-tip">
            提示：绑定周期后，系统会根据周期规则自动生成巡检任务
          </div>
        </el-form-item>

        <el-form-item label="点位列表">
          <el-button type="primary" icon="Plus" @click="handleAddPoint" class="mb-2">
            添加点位
          </el-button>

          <!-- 点位拖拽列表 -->
          <draggable
            v-model="formData.points"
            item-key="pointId"
            handle=".drag-handle"
            class="point-list"
          >
            <template #item="{ element, index }">
              <div class="point-item">
                <el-icon class="drag-handle"><Rank /></el-icon>
                <span class="point-order">{{ index + 1 }}</span>
                <span class="point-name">{{ element.point?.pointName }}</span>
                <span class="point-code">{{ element.point?.pointCode }}</span>
                <el-button
                  link
                  type="danger"
                  icon="Delete"
                  @click="handleRemovePoint(index)"
                >
                  删除
                </el-button>
              </div>
            </template>
          </draggable>
        </el-form-item>
      </el-form>

      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" @click="handleSubmit">确定</el-button>
      </template>
    </el-dialog>

    <!-- 路线预览弹窗 -->
    <el-dialog v-model="previewDialogVisible" title="路线预览" width="800px">
      <div v-if="previewData">
        <el-descriptions :column="2" border class="mb-4">
          <el-descriptions-item label="路线名称">
            {{ previewData.route.routeName }}
          </el-descriptions-item>
          <el-descriptions-item label="路线编号">
            {{ previewData.route.routeCode }}
          </el-descriptions-item>
          <el-descriptions-item label="时段定义">
            {{ previewData.route.periodName || '未绑定' }}
          </el-descriptions-item>
          <el-descriptions-item label="周期规则">
            {{ previewData.route.cycleName || '未绑定' }}
          </el-descriptions-item>
        </el-descriptions>

        <h4>未来10次巡检预览：</h4>
        <el-timeline>
          <el-timeline-item
            v-for="(preview, index) in previewData.previewList"
            :key="index"
            :timestamp="preview.taskDate"
            placement="top"
          >
            <div class="preview-item">
              <div v-if="preview.timeSlots && preview.timeSlots.length > 0">
                <el-tag
                  v-for="slot in preview.timeSlots"
                  :key="slot.slotId"
                  class="mr-2"
                  type="success"
                >
                  {{ slot.displayTime }}
                </el-tag>
              </div>
              <div v-else>
                <el-tag type="info">不限时段</el-tag>
              </div>
            </div>
          </el-timeline-item>
        </el-timeline>
      </div>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import draggable from 'vuedraggable';
import { ElMessage } from 'element-plus';
import { routeApi } from '@/api/inspection/route';
import type { InspectionRoute, RoutePreviewDTO } from '@/types/models';
import TimePeriodSelect from '@/components/TimePeriodSelect/index.vue';
import CycleSelect from '@/components/CycleSelect/index.vue';

// 预览数据
const previewDialogVisible = ref(false);
const previewData = ref<RoutePreviewDTO>();

// 预览路线
const handlePreview = async (row: InspectionRoute) => {
  try {
    const { data } = await routeApi.preview(row.routeId);
    previewData.value = data;
    previewDialogVisible.value = true;
  } catch (error) {
    console.error(error);
  }
};
</script>

<style scoped lang="scss">
.point-list {
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  padding: 10px;
  min-height: 100px;
}

.point-item {
  display: flex;
  align-items: center;
  padding: 10px;
  margin-bottom: 10px;
  background: #f5f7fa;
  border-radius: 4px;
  cursor: move;

  .drag-handle {
    font-size: 18px;
    margin-right: 10px;
    cursor: grab;
  }

  .point-order {
    width: 30px;
    font-weight: bold;
    margin-right: 10px;
  }

  .point-name {
    flex: 1;
    margin-right: 10px;
  }

  .point-code {
    color: #909399;
    margin-right: 10px;
  }
}

.preview-item {
  .mr-2 {
    margin-right: 10px;
    margin-bottom: 10px;
  }
}

.mb-4 {
  margin-bottom: 20px;
}

.text-gray {
  color: #909399;
}

.form-tip {
  font-size: 12px;
  color: #909399;
  margin-top: 5px;
}
</style>
```

### 2.3 周期规则管理页面

**文件路径**: `src/views/inspection/config/cycle/index.vue`

**功能描述**:
- 周期列表展示（可复用配置）
- 新增周期（5种周期类型选择）
- 编辑周期
- 删除周期（检查是否被路线引用）
- 周期预览（需要选择路线，显示未来10次巡检）
- 引用统计（显示有哪些路线在使用该周期）

**关键代码**:

```vue
<template>
  <div class="cycle-management">
    <el-alert
      title="周期规则是可复用配置，一个周期可以被多条路线引用"
      type="info"
      :closable="false"
      class="mb-4"
    />

    <!-- 周期表格 -->
    <el-table :data="cycleList" border>
      <el-table-column label="周期名称" prop="cycleName" width="150" />
      <el-table-column label="周期类型" width="120">
        <template #default="{ row }">
          <el-tag v-if="row.cycleType === 'daily'" type="success">每几天</el-tag>
          <el-tag v-else-if="row.cycleType === 'weekly'" type="warning">每几周</el-tag>
          <el-tag v-else-if="row.cycleType === 'monthly'" type="primary">每几月</el-tag>
          <el-tag v-else-if="row.cycleType === 'temporary'" type="info">临时</el-tag>
          <el-tag v-else type="danger">定期</el-tag>
        </template>
      </el-table-column>
      <el-table-column label="配置信息" width="300">
        <template #default="{ row }">
          <span v-if="row.cycleType === 'daily'">
            每 {{ row.interval }} 天一次
          </span>
          <span v-else-if="row.cycleType === 'weekly'">
            每 {{ row.interval }} 周的 {{ formatWeekdays(row.weekdays) }}
          </span>
          <span v-else-if="row.cycleType === 'monthly'">
            每 {{ row.interval }} 月的 {{ row.monthDays }} 号
          </span>
          <span v-else-if="row.cycleType === 'temporary'">
            {{ row.startDate }} ~ {{ row.endDate }}
          </span>
          <span v-else>
            指定日期: {{ row.specificDates }}
          </span>
        </template>
      </el-table-column>
      <el-table-column label="生效日期范围" width="250">
        <template #default="{ row }">
          {{ row.effectiveStartDate }} ~ {{ row.effectiveEndDate || '长期' }}
        </template>
      </el-table-column>
      <el-table-column label="引用路线数" width="120">
        <template #default="{ row }">
          <el-button link type="primary" @click="handleViewRoutes(row)">
            {{ row.routeCount || 0 }} 条
          </el-button>
        </template>
      </el-table-column>
      <el-table-column label="操作" fixed="right" width="250">
        <template #default="{ row }">
          <el-button link type="primary" @click="handlePreview(row)">预览</el-button>
          <el-button link type="primary" @click="handleEdit(row)">编辑</el-button>
          <el-button
            link
            type="danger"
            :disabled="row.routeCount > 0"
            @click="handleDelete(row)"
          >
            删除
          </el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 新增/编辑周期弹窗 -->
    <el-dialog v-model="dialogVisible" :title="dialogTitle" width="700px">
      <el-form ref="formRef" :model="formData" label-width="140px">
        <el-form-item label="周期名称" prop="cycleName">
          <el-input v-model="formData.cycleName" placeholder="请输入周期名称" />
        </el-form-item>

        <el-form-item label="周期类型" prop="cycleType">
          <el-radio-group v-model="formData.cycleType" @change="handleCycleTypeChange">
            <el-radio label="daily">每几天</el-radio>
            <el-radio label="weekly">每几周</el-radio>
            <el-radio label="monthly">每几月</el-radio>
            <el-radio label="temporary">临时巡检</el-radio>
            <el-radio label="specific">定期巡检</el-radio>
          </el-radio-group>
        </el-form-item>

        <!-- 每几天 -->
        <template v-if="formData.cycleType === 'daily'">
          <el-form-item label="间隔天数" prop="interval">
            <el-input-number v-model="formData.interval" :min="1" :max="365" />
            <span class="ml-2">天</span>
          </el-form-item>
        </template>

        <!-- 每几周 -->
        <template v-if="formData.cycleType === 'weekly'">
          <el-form-item label="间隔周数" prop="interval">
            <el-input-number v-model="formData.interval" :min="1" :max="52" />
            <span class="ml-2">周</span>
          </el-form-item>
          <el-form-item label="星期几" prop="weekdays">
            <el-checkbox-group v-model="weekdaysArray">
              <el-checkbox label="1">周一</el-checkbox>
              <el-checkbox label="2">周二</el-checkbox>
              <el-checkbox label="3">周三</el-checkbox>
              <el-checkbox label="4">周四</el-checkbox>
              <el-checkbox label="5">周五</el-checkbox>
              <el-checkbox label="6">周六</el-checkbox>
              <el-checkbox label="7">周日</el-checkbox>
            </el-checkbox-group>
          </el-form-item>
        </template>

        <!-- 每几月 -->
        <template v-if="formData.cycleType === 'monthly'">
          <el-form-item label="间隔月数" prop="interval">
            <el-input-number v-model="formData.interval" :min="1" :max="12" />
            <span class="ml-2">月</span>
          </el-form-item>
          <el-form-item label="每月几号" prop="monthDays">
            <el-input
              v-model="formData.monthDays"
              placeholder="多个日期用逗号分隔，如：1,15,28"
            />
          </el-form-item>
        </template>

        <!-- 临时巡检 -->
        <template v-if="formData.cycleType === 'temporary'">
          <el-form-item label="开始日期" prop="startDate">
            <el-date-picker
              v-model="formData.startDate"
              type="date"
              placeholder="选择开始日期"
              value-format="YYYY-MM-DD"
            />
          </el-form-item>
          <el-form-item label="结束日期" prop="endDate">
            <el-date-picker
              v-model="formData.endDate"
              type="date"
              placeholder="选择结束日期"
              value-format="YYYY-MM-DD"
            />
          </el-form-item>
        </template>

        <!-- 定期巡检 -->
        <template v-if="formData.cycleType === 'specific'">
          <el-form-item label="指定日期列表" prop="specificDates">
            <el-date-picker
              v-model="specificDatesArray"
              type="dates"
              placeholder="选择多个日期"
              value-format="YYYY-MM-DD"
            />
          </el-form-item>
        </template>

        <el-form-item label="生效开始日期" prop="effectiveStartDate">
          <el-date-picker
            v-model="formData.effectiveStartDate"
            type="date"
            placeholder="选择生效开始日期"
            value-format="YYYY-MM-DD"
          />
        </el-form-item>

        <el-form-item label="生效结束日期">
          <el-date-picker
            v-model="formData.effectiveEndDate"
            type="date"
            placeholder="不选择表示长期有效"
            clearable
            value-format="YYYY-MM-DD"
          />
        </el-form-item>

        <el-form-item label="指定巡检员">
          <user-select
            v-model="formData.assignedInspectorId"
            role="inspector"
            placeholder="不选择则由部门管理员分配"
            clearable
          />
        </el-form-item>
      </el-form>

      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" @click="handleSubmit">确定</el-button>
      </template>
    </el-dialog>

    <!-- 周期预览弹窗 -->
    <el-dialog v-model="previewDialogVisible" title="周期预览" width="800px">
      <el-form :inline="true">
        <el-form-item label="选择路线">
          <route-select
            v-model="previewRouteId"
            placeholder="请选择路线（用于获取时段信息）"
          />
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="handleDoPreview">预览</el-button>
        </el-form-item>
      </el-form>

      <div v-if="previewData" class="mt-4">
        <el-timeline>
          <el-timeline-item
            v-for="(preview, index) in previewData.previewList"
            :key="index"
            :timestamp="preview.taskDate"
            placement="top"
          >
            <div v-if="preview.timeSlots && preview.timeSlots.length > 0">
              <el-tag
                v-for="slot in preview.timeSlots"
                :key="slot.slotId"
                class="mr-2"
                type="success"
              >
                {{ slot.displayTime }}
              </el-tag>
            </div>
            <div v-else>
              <el-tag type="info">不限时段</el-tag>
            </div>
          </el-timeline-item>
        </el-timeline>
      </div>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { ElMessage } from 'element-plus';
import { cycleApi } from '@/api/inspection/cycle';
import type { InspectionCycle } from '@/types/models';
import UserSelect from '@/components/UserSelect/index.vue';
import RouteSelect from '@/components/RouteSelect/index.vue';

// 周期列表
const cycleList = ref<InspectionCycle[]>([]);

// 星期几数组（用于多选框）
const weekdaysArray = computed({
  get: () => formData.weekdays?.split(',').filter(v => v) || [],
  set: (val) => { formData.weekdays = val.join(','); }
});

// 指定日期数组
const specificDatesArray = computed({
  get: () => formData.specificDates?.split(',').filter(v => v) || [],
  set: (val) => { formData.specificDates = val.join(','); }
});

// 格式化星期几显示
const formatWeekdays = (weekdays: string) => {
  const weekMap: Record<string, string> = {
    '1': '周一', '2': '周二', '3': '周三', '4': '周四',
    '5': '周五', '6': '周六', '7': '周日'
  };
  return weekdays.split(',').map(w => weekMap[w]).join('、');
};

// 周期类型改变
const handleCycleTypeChange = () => {
  // 清空不相关的字段
  formData.interval = undefined;
  formData.weekdays = '';
  formData.monthDays = '';
  formData.startDate = '';
  formData.endDate = '';
  formData.specificDates = '';
};

// 预览周期
const previewDialogVisible = ref(false);
const previewRouteId = ref<number>();
const previewData = ref();
const currentCycle = ref<InspectionCycle>();

const handlePreview = (row: InspectionCycle) => {
  currentCycle.value = row;
  previewRouteId.value = undefined;
  previewData.value = null;
  previewDialogVisible.value = true;
};

const handleDoPreview = async () => {
  if (!previewRouteId.value) {
    ElMessage.warning('请先选择路线');
    return;
  }

  try {
    const { data } = await cycleApi.preview({
      routeId: previewRouteId.value,
      cycleType: currentCycle.value!.cycleType,
      interval: currentCycle.value!.interval,
      weekdays: currentCycle.value!.weekdays,
      monthDays: currentCycle.value!.monthDays,
      startDate: currentCycle.value!.startDate,
      endDate: currentCycle.value!.endDate,
      specificDates: currentCycle.value!.specificDates,
      effectiveStartDate: currentCycle.value!.effectiveStartDate
    });
    previewData.value = data;
  } catch (error) {
    console.error(error);
  }
};

// 查看引用路线
const handleViewRoutes = async (row: InspectionCycle) => {
  // 显示引用该周期的路线列表
};
</script>

<style scoped lang="scss">
.mb-4 {
  margin-bottom: 20px;
}

.mt-4 {
  margin-top: 20px;
}

.ml-2 {
  margin-left: 10px;
}

.mr-2 {
  margin-right: 10px;
}
</style>
```

### 2.4 时段定义管理页面

**文件路径**: `src/views/inspection/config/time-period/index.vue`

**功能描述**:
- 时段列表展示
- 新增时段定义（批量生成时段信息）
- 编辑时段定义
- 删除时段定义（检查是否被路线引用）
- 时段详情（显示所有时段信息、跨天标记）

---

### 2.5 暂停管理页面 ⭐️ 新增

**文件路径**: `src/views/inspection/config/suspension/index.vue`

**功能描述**:
- 暂停记录列表展示（支持按类型、状态筛选）
- 新增暂停申请（点位暂停/路线暂停）
- 恢复暂停（手动恢复）
- 取消暂停
- 暂停状态标识（暂停中/已恢复/已取消）

**关键代码**:

```vue
<template>
  <div class="suspension-management">
    <!-- 搜索区域 -->
    <el-form :inline="true" :model="queryForm" class="search-form">
      <el-form-item label="暂停类型">
        <el-select v-model="queryForm.suspensionType" placeholder="请选择类型" clearable>
          <el-option label="点位暂停" value="point" />
          <el-option label="路线暂停" value="route" />
        </el-select>
      </el-form-item>
      <el-form-item label="状态">
        <el-select v-model="queryForm.status" placeholder="请选择状态" clearable>
          <el-option label="暂停中" :value="0" />
          <el-option label="已恢复" :value="1" />
          <el-option label="已取消" :value="2" />
        </el-select>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="handleQuery">查询</el-button>
        <el-button @click="resetQuery">重置</el-button>
      </el-form-item>
    </el-form>

    <!-- 操作按钮 -->
    <el-row :gutter="10" class="mb-2">
      <el-col :span="1.5">
        <el-button type="primary" icon="Plus" @click="handleAdd">新增暂停</el-button>
      </el-col>
    </el-row>

    <!-- 暂停列表表格 -->
    <el-table v-loading="loading" :data="suspensionList" border>
      <el-table-column label="暂停类型" width="100">
        <template #default="{ row }">
          <el-tag v-if="row.suspensionType === 'point'" type="success">点位暂停</el-tag>
          <el-tag v-else type="warning">路线暂停</el-tag>
        </template>
      </el-table-column>
      <el-table-column label="关联对象" width="200">
        <template #default="{ row }">
          <span v-if="row.suspensionType === 'point'">
            {{ row.pointName }} ({{ row.pointCode }})
          </span>
          <span v-else>
            {{ row.routeName }} ({{ row.routeCode }})
          </span>
        </template>
      </el-table-column>
      <el-table-column label="暂停理由" prop="suspensionReason" width="200" show-overflow-tooltip />
      <el-table-column label="开始时间" prop="startTime" width="160" />
      <el-table-column label="预计结束" prop="estimatedEndTime" width="160" />
      <el-table-column label="实际结束" prop="actualEndTime" width="160">
        <template #default="{ row }">
          {{ row.actualEndTime || '-' }}
        </template>
      </el-table-column>
      <el-table-column label="状态" width="100">
        <template #default="{ row }">
          <el-tag v-if="row.status === 0" type="danger">暂停中</el-tag>
          <el-tag v-else-if="row.status === 1" type="success">已恢复</el-tag>
          <el-tag v-else type="info">已取消</el-tag>
        </template>
      </el-table-column>
      <el-table-column label="创建人" prop="createByName" width="100" />
      <el-table-column label="操作" fixed="right" width="200">
        <template #default="{ row }">
          <el-button
            link
            type="primary"
            v-if="row.status === 0"
            @click="handleRecover(row)"
          >
            恢复
          </el-button>
          <el-button
            link
            type="danger"
            v-if="row.status === 0"
            @click="handleCancel(row)"
          >
            取消
          </el-button>
          <el-button link type="info" @click="handleViewDetail(row)">详情</el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 分页 -->
    <pagination
      v-model:page="queryForm.pageNum"
      v-model:limit="queryForm.pageSize"
      :total="total"
      @pagination="getSuspensionList"
    />

    <!-- 新增暂停弹窗 -->
    <el-dialog v-model="dialogVisible" title="新增暂停申请" width="600px">
      <el-form ref="formRef" :model="formData" :rules="formRules" label-width="120px">
        <el-form-item label="暂停类型" prop="suspensionType">
          <el-radio-group v-model="formData.suspensionType" @change="handleTypeChange">
            <el-radio label="point">点位暂停</el-radio>
            <el-radio label="route">路线暂停</el-radio>
          </el-radio-group>
        </el-form-item>

        <el-form-item
          v-if="formData.suspensionType === 'point'"
          label="选择点位"
          prop="pointId"
        >
          <el-select
            v-model="formData.pointId"
            placeholder="请选择点位"
            filterable
            remote
            :remote-method="searchPoints"
            :loading="pointSearchLoading"
            style="width: 100%"
          >
            <el-option
              v-for="point in pointOptions"
              :key="point.pointId"
              :label="`${point.pointName} (${point.pointCode})`"
              :value="point.pointId"
            />
          </el-select>
        </el-form-item>

        <el-form-item
          v-if="formData.suspensionType === 'route'"
          label="选择路线"
          prop="routeId"
        >
          <el-select
            v-model="formData.routeId"
            placeholder="请选择路线"
            filterable
            remote
            :remote-method="searchRoutes"
            :loading="routeSearchLoading"
            style="width: 100%"
          >
            <el-option
              v-for="route in routeOptions"
              :key="route.routeId"
              :label="`${route.routeName} (${route.routeCode})`"
              :value="route.routeId"
            />
          </el-select>
        </el-form-item>

        <el-form-item label="暂停理由" prop="suspensionReason">
          <el-input
            v-model="formData.suspensionReason"
            type="textarea"
            :rows="3"
            placeholder="请输入暂停理由"
          />
        </el-form-item>

        <el-form-item label="开始时间" prop="startTime">
          <el-date-picker
            v-model="formData.startTime"
            type="datetime"
            placeholder="选择开始时间"
            value-format="YYYY-MM-DDTHH:mm:ss"
            style="width: 100%"
          />
        </el-form-item>

        <el-form-item label="预计结束时间" prop="estimatedEndTime">
          <el-date-picker
            v-model="formData.estimatedEndTime"
            type="datetime"
            placeholder="选择预计结束时间（可为空）"
            value-format="YYYY-MM-DDTHH:mm:ss"
            clearable
            style="width: 100%"
          />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" @click="handleSubmit">确定</el-button>
      </template>
    </el-dialog>

    <!-- 恢复暂停弹窗 -->
    <el-dialog v-model="recoverDialogVisible" title="恢复暂停" width="500px">
      <el-form label-width="100px">
        <el-form-item label="恢复备注">
          <el-input
            v-model="recoveryNote"
            type="textarea"
            :rows="3"
            placeholder="请输入恢复备注（可选）"
          />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="recoverDialogVisible = false">取消</el-button>
        <el-button type="primary" @click="handleDoRecover">确定</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';
import { suspensionApi } from '@/api/inspection/suspension';
import { pointApi } from '@/api/inspection/point';
import { routeApi } from '@/api/inspection/route';
import type { InspectionSuspension, InspectionPoint, InspectionRoute } from '@/types/models';
import Pagination from '@/components/Pagination/index.vue';

// 查询参数
const queryForm = reactive({
  pageNum: 1,
  pageSize: 10,
  suspensionType: '',
  status: undefined
});

// 列表数据
const loading = ref(false);
const suspensionList = ref<InspectionSuspension[]>([]);
const total = ref(0);

// 新增弹窗
const dialogVisible = ref(false);
const formRef = ref();
const formData = reactive({
  suspensionType: 'point',
  pointId: undefined,
  routeId: undefined,
  suspensionReason: '',
  startTime: '',
  estimatedEndTime: ''
});

// 点位/路线选项
const pointOptions = ref<InspectionPoint[]>([]);
const routeOptions = ref<InspectionRoute[]>([]);
const pointSearchLoading = ref(false);
const routeSearchLoading = ref(false);

// 恢复弹窗
const recoverDialogVisible = ref(false);
const currentSuspension = ref<InspectionSuspension>();
const recoveryNote = ref('');

// 表单验证规则
const formRules = {
  suspensionType: [{ required: true, message: '请选择暂停类型', trigger: 'change' }],
  pointId: [{ required: true, message: '请选择点位', trigger: 'change' }],
  routeId: [{ required: true, message: '请选择路线', trigger: 'change' }],
  suspensionReason: [{ required: true, message: '请输入暂停理由', trigger: 'blur' }],
  startTime: [{ required: true, message: '请选择开始时间', trigger: 'change' }]
};

// 获取暂停列表
const getSuspensionList = async () => {
  loading.value = true;
  try {
    const { data } = await suspensionApi.list(queryForm);
    suspensionList.value = data.rows;
    total.value = data.total;
  } finally {
    loading.value = false;
  }
};

// 查询
const handleQuery = () => {
  queryForm.pageNum = 1;
  getSuspensionList();
};

// 重置查询
const resetQuery = () => {
  Object.assign(queryForm, { pageNum: 1, pageSize: 10, suspensionType: '', status: undefined });
  getSuspensionList();
};

// 新增
const handleAdd = () => {
  Object.assign(formData, {
    suspensionType: 'point',
    pointId: undefined,
    routeId: undefined,
    suspensionReason: '',
    startTime: '',
    estimatedEndTime: ''
  });
  dialogVisible.value = true;
};

// 暂停类型改变
const handleTypeChange = () => {
  formData.pointId = undefined;
  formData.routeId = undefined;
};

// 搜索点位
const searchPoints = async (query: string) => {
  if (query) {
    pointSearchLoading.value = true;
    try {
      const { data } = await pointApi.list({ pageNum: 1, pageSize: 20, pointName: query });
      pointOptions.value = data.rows;
    } finally {
      pointSearchLoading.value = false;
    }
  }
};

// 搜索路线
const searchRoutes = async (query: string) => {
  if (query) {
    routeSearchLoading.value = true;
    try {
      const { data } = await routeApi.list({ pageNum: 1, pageSize: 20, routeName: query });
      routeOptions.value = data.rows;
    } finally {
      routeSearchLoading.value = false;
    }
  }
};

// 提交表单
const handleSubmit = async () => {
  await formRef.value.validate();

  try {
    await suspensionApi.create(formData);
    ElMessage.success('暂停申请提交成功');
    dialogVisible.value = false;
    getSuspensionList();
  } catch (error) {
    console.error(error);
  }
};

// 恢复暂停
const handleRecover = (row: InspectionSuspension) => {
  currentSuspension.value = row;
  recoveryNote.value = '';
  recoverDialogVisible.value = true;
};

// 确认恢复
const handleDoRecover = async () => {
  try {
    await suspensionApi.recover(currentSuspension.value!.suspensionId, {
      recoveryNote: recoveryNote.value
    });
    ElMessage.success('恢复成功');
    recoverDialogVisible.value = false;
    getSuspensionList();
  } catch (error) {
    console.error(error);
  }
};

// 取消暂停
const handleCancel = async (row: InspectionSuspension) => {
  await ElMessageBox.confirm('确认取消该暂停申请吗？', '提示', { type: 'warning' });

  try {
    await suspensionApi.cancel(row.suspensionId);
    ElMessage.success('取消成功');
    getSuspensionList();
  } catch (error) {
    console.error(error);
  }
};

// 查看详情
const handleViewDetail = (row: InspectionSuspension) => {
  ElMessageBox.alert(
    `
    <p><strong>暂停理由:</strong> ${row.suspensionReason}</p>
    <p><strong>开始时间:</strong> ${row.startTime}</p>
    <p><strong>预计结束:</strong> ${row.estimatedEndTime || '未设置'}</p>
    <p><strong>实际结束:</strong> ${row.actualEndTime || '未结束'}</p>
    <p><strong>恢复备注:</strong> ${row.recoveryNote || '无'}</p>
    `,
    '暂停详情',
    {
      dangerouslyUseHTMLString: true
    }
  );
};

onMounted(() => {
  getSuspensionList();
});
</script>

<style scoped lang="scss">
.suspension-management {
  padding: 20px;
}

.search-form {
  background: #fff;
  padding: 20px;
  margin-bottom: 20px;
}

.mb-2 {
  margin-bottom: 20px;
}
</style>
```

### 2.6 点位二维码管理页面 ⭐️ 新增

**文件路径**: `src/views/inspection/config/point-qrcode/index.vue`

**功能描述**:
- 点位列表展示(支持筛选)
- 单个点位二维码预览
- 单个点位二维码下载(PNG)
- 批量生成二维码(PNG/PDF)
- 批量生成任务进度查询
- 批量结果下载

**关键代码**:

```vue
<template>
  <div class="point-qrcode-management">
    <!-- 搜索区域 -->
    <el-form :inline="true" :model="queryForm" class="search-form">
      <el-form-item label="点位名称">
        <el-input v-model="queryForm.pointName" placeholder="请输入点位名称" clearable />
      </el-form-item>
      <el-form-item label="所属部门">
        <dept-tree-select v-model="queryForm.deptId" placeholder="请选择部门" />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="handleQuery">查询</el-button>
        <el-button @click="resetQuery">重置</el-button>
      </el-form-item>
    </el-form>

    <!-- 操作按钮 -->
    <el-row :gutter="10" class="mb-2">
      <el-col :span="1.5">
        <el-button
          type="primary"
          icon="Document"
          :disabled="selectedPoints.length === 0"
          @click="handleBatchGenerate"
        >
          批量生成
        </el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button
          type="success"
          icon="Download"
          :disabled="selectedPoints.length === 0"
          @click="handleBatchDownload"
        >
          批量下载
        </el-button>
      </el-col>
    </el-row>

    <!-- 点位列表表格 -->
    <el-table
      v-loading="loading"
      :data="pointList"
      border
      @selection-change="handleSelectionChange"
    >
      <el-table-column type="selection" width="55" />
      <el-table-column label="点位编号" prop="pointCode" width="120" />
      <el-table-column label="点位名称" prop="pointName" width="150" />
      <el-table-column label="位置描述" prop="location" width="200" />
      <el-table-column label="所属部门" prop="deptName" width="150" />
      <el-table-column label="操作" fixed="right" width="250">
        <template #default="{ row }">
          <el-button link type="primary" @click="handlePreview(row)">预览</el-button>
          <el-button link type="primary" @click="handleDownload(row)">下载</el-button>
          <el-button link type="success" @click="handlePrint(row)">打印</el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 分页 -->
    <pagination
      v-model:page="queryForm.pageNum"
      v-model:limit="queryForm.pageSize"
      :total="total"
      @pagination="getPointList"
    />

    <!-- 二维码预览弹窗 -->
    <el-dialog v-model="previewDialogVisible" title="二维码预览" width="500px">
      <div v-if="currentQRCode" class="qrcode-preview">
        <el-image :src="currentQRCode" fit="contain" class="qrcode-image" />
        <div class="qrcode-info">
          <p><strong>点位名称:</strong> {{ currentPoint?.pointName }}</p>
          <p><strong>点位编号:</strong> {{ currentPoint?.pointCode }}</p>
          <p><strong>位置描述:</strong> {{ currentPoint?.location }}</p>
        </div>
      </div>
      <template #footer>
        <el-button @click="previewDialogVisible = false">关闭</el-button>
        <el-button type="primary" @click="handleDownload(currentPoint)">下载</el-button>
      </template>
    </el-dialog>

    <!-- 批量生成弹窗 -->
    <el-dialog v-model="batchDialogVisible" title="批量生成二维码" width="600px">
      <el-form :model="batchForm" label-width="120px">
        <el-form-item label="选择点位">
          <el-tag
            v-for="point in selectedPoints"
            :key="point.pointId"
            class="mr-2 mb-2"
            closable
            @close="handleRemovePoint(point)"
          >
            {{ point.pointName }} ({{ point.pointCode }})
          </el-tag>
        </el-form-item>

        <el-form-item label="输出格式">
          <el-radio-group v-model="batchForm.format">
            <el-radio label="PNG">PNG图片（ZIP压缩包）</el-radio>
            <el-radio label="PDF">PDF打印模板（A4纸,8个/页）</el-radio>
          </el-radio-group>
        </el-form-item>

        <el-form-item label="生成进度" v-if="batchGenerating">
          <el-progress
            :percentage="batchProgress"
            :status="batchStatus === 2 ? 'exception' : batchStatus === 1 ? 'success' : undefined"
          />
          <div class="progress-text" v-if="batchTaskStatus">
            {{ batchTaskStatus.processedCount }} / {{ batchTaskStatus.totalCount }}
          </div>
        </el-form-item>
      </el-form>

      <template #footer>
        <el-button @click="batchDialogVisible = false">取消</el-button>
        <el-button
          type="primary"
          :loading="batchGenerating"
          :disabled="batchGenerating"
          @click="handleDoBatchGenerate"
        >
          {{ batchGenerating ? '生成中...' : '开始生成' }}
        </el-button>
        <el-button
          type="success"
          v-if="batchStatus === 1"
          @click="handleDownloadBatchResult"
        >
          下载结果
        </el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, computed } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';
import { qrcodeApi } from '@/api/inspection/qrcode';
import { pointApi } from '@/api/inspection/point';
import type { InspectionPoint, BatchTaskStatusDTO } from '@/types/models';
import DeptTreeSelect from '@/components/DeptTreeSelect/index.vue';
import Pagination from '@/components/Pagination/index.vue';

// 查询参数
const queryForm = reactive({
  pageNum: 1,
  pageSize: 10,
  pointName: '',
  deptId: undefined
});

// 列表数据
const loading = ref(false);
const pointList = ref<InspectionPoint[]>([]);
const total = ref(0);
const selectedPoints = ref<InspectionPoint[]>([]);

// 预览弹窗
const previewDialogVisible = ref(false);
const currentPoint = ref<InspectionPoint>();
const currentQRCode = ref('');

// 批量生成弹窗
const batchDialogVisible = ref(false);
const batchGenerating = ref(false);
const batchTaskId = ref('');
const batchStatus = ref(0); // 0=处理中,1=已完成,2=失败
const batchTaskStatus = ref<BatchTaskStatusDTO>();
const batchForm = reactive({
  format: 'PNG'
});

// 批量生成进度
const batchProgress = computed(() => {
  if (!batchTaskStatus.value) return 0;
  const { processedCount, totalCount } = batchTaskStatus.value;
  return totalCount > 0 ? Math.round((processedCount / totalCount) * 100) : 0;
});

// 获取点位列表
const getPointList = async () => {
  loading.value = true;
  try {
    const { data } = await pointApi.list(queryForm);
    pointList.value = data.rows;
    total.value = data.total;
  } finally {
    loading.value = false;
  }
};

// 查询
const handleQuery = () => {
  queryForm.pageNum = 1;
  getPointList();
};

// 重置查询
const resetQuery = () => {
  Object.assign(queryForm, { pageNum: 1, pageSize: 10, pointName: '', deptId: undefined });
  getPointList();
};

// 选择改变
const handleSelectionChange = (selection: InspectionPoint[]) => {
  selectedPoints.value = selection;
};

// 预览二维码
const handlePreview = async (row: InspectionPoint) => {
  try {
    const { data } = await qrcodeApi.generate(row.pointId);
    currentQRCode.value = `data:image/png;base64,${data}`;
    currentPoint.value = row;
    previewDialogVisible.value = true;
  } catch (error) {
    console.error(error);
  }
};

// 下载二维码
const handleDownload = async (row: InspectionPoint) => {
  try {
    const { data } = await qrcodeApi.download(row.pointId);

    // 创建下载链接
    const blob = new Blob([data], { type: 'image/png' });
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = `${row.pointCode}_${row.pointName}.png`;
    link.click();
    URL.revokeObjectURL(url);

    ElMessage.success('下载成功');
  } catch (error) {
    console.error(error);
  }
};

// 打印二维码
const handlePrint = async (row: InspectionPoint) => {
  try {
    const { data } = await qrcodeApi.generate(row.pointId);

    // 打开新窗口打印
    const printWindow = window.open('', '_blank');
    if (printWindow) {
      printWindow.document.write(`
        <html>
          <head>
            <title>打印二维码 - ${row.pointName}</title>
            <style>
              body { text-align: center; padding: 20px; }
              img { width: 300px; height: 300px; }
              .info { margin-top: 20px; font-size: 16px; }
            </style>
          </head>
          <body>
            <img src="data:image/png;base64,${data}" />
            <div class="info">
              <p><strong>点位名称:</strong> ${row.pointName}</p>
              <p><strong>点位编号:</strong> ${row.pointCode}</p>
            </div>
            <script>
              window.onload = function() { window.print(); };
            </script>
          </body>
        </html>
      `);
      printWindow.document.close();
    }
  } catch (error) {
    console.error(error);
  }
};

// 批量生成
const handleBatchGenerate = () => {
  if (selectedPoints.value.length === 0) {
    ElMessage.warning('请先选择点位');
    return;
  }

  batchForm.format = 'PNG';
  batchGenerating.value = false;
  batchStatus.value = 0;
  batchTaskStatus.value = undefined;
  batchDialogVisible.value = true;
};

// 移除点位
const handleRemovePoint = (point: InspectionPoint) => {
  const index = selectedPoints.value.findIndex(p => p.pointId === point.pointId);
  if (index > -1) {
    selectedPoints.value.splice(index, 1);
  }
};

// 执行批量生成
const handleDoBatchGenerate = async () => {
  if (selectedPoints.value.length === 0) {
    ElMessage.warning('请先选择点位');
    return;
  }

  batchGenerating.value = true;

  try {
    // 调用批量生成API
    const { data } = await qrcodeApi.batchGenerate({
      pointIds: selectedPoints.value.map(p => p.pointId),
      format: batchForm.format
    });

    batchTaskId.value = data.taskId;

    // 轮询查询任务状态
    const intervalId = setInterval(async () => {
      try {
        const { data: taskStatus } = await qrcodeApi.queryBatchTask(batchTaskId.value);
        batchTaskStatus.value = taskStatus;
        batchStatus.value = taskStatus.status;

        if (taskStatus.status === 1) {
          // 任务完成
          clearInterval(intervalId);
          batchGenerating.value = false;
          ElMessage.success('批量生成完成');
        } else if (taskStatus.status === 2) {
          // 任务失败
          clearInterval(intervalId);
          batchGenerating.value = false;
          ElMessage.error('批量生成失败');
        }
      } catch (error) {
        clearInterval(intervalId);
        batchGenerating.value = false;
        console.error(error);
      }
    }, 1000);
  } catch (error) {
    batchGenerating.value = false;
    console.error(error);
  }
};

// 下载批量结果
const handleDownloadBatchResult = async () => {
  try {
    const { data } = await qrcodeApi.downloadBatchResult(batchTaskId.value);

    // 创建下载链接
    const ext = batchForm.format === 'PDF' ? 'pdf' : 'zip';
    const blob = new Blob([data], {
      type: batchForm.format === 'PDF' ? 'application/pdf' : 'application/zip'
    });
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = `批量二维码_${Date.now()}.${ext}`;
    link.click();
    URL.revokeObjectURL(url);

    ElMessage.success('下载成功');
    batchDialogVisible.value = false;
  } catch (error) {
    console.error(error);
  }
};

// 批量下载（逐个下载）
const handleBatchDownload = async () => {
  if (selectedPoints.value.length === 0) {
    ElMessage.warning('请先选择点位');
    return;
  }

  await ElMessageBox.confirm(
    `确认下载选中的 ${selectedPoints.value.length} 个点位的二维码吗？`,
    '提示',
    { type: 'warning' }
  );

  for (const point of selectedPoints.value) {
    await handleDownload(point);
  }
};

onMounted(() => {
  getPointList();
});
</script>

<style scoped lang="scss">
.point-qrcode-management {
  padding: 20px;
}

.search-form {
  background: #fff;
  padding: 20px;
  margin-bottom: 20px;
}

.mb-2 {
  margin-bottom: 20px;
}

.mr-2 {
  margin-right: 10px;
}

.qrcode-preview {
  text-align: center;

  .qrcode-image {
    width: 300px;
    height: 300px;
    margin-bottom: 20px;
  }

  .qrcode-info {
    text-align: left;
    padding: 0 20px;

    p {
      margin: 10px 0;
      font-size: 14px;
    }
  }
}

.progress-text {
  margin-top: 10px;
  font-size: 14px;
  color: #606266;
}
</style>
```

---

### 2.7 巡检点位管理页面（二维码集成）⭐️ 更新

在原有点位管理页面（`src/views/inspection/config/point/index.vue`）中添加二维码操作：

```vue
<template>
  <div class="point-management">
    <!-- 点位列表表格 -->
    <el-table :data="pointList" border>
      <!-- 原有列... -->

      <el-table-column label="操作" fixed="right" width="300">
        <template #default="{ row }">
          <el-button link type="primary" @click="handleEdit(row)">编辑</el-button>
          <el-button link type="primary" @click="handleManageItems(row)">巡查项目</el-button>
          <el-button link type="success" @click="handleViewQRCode(row)">二维码</el-button> ⭐ 新增
          <el-button
            link
            type="danger"
            :disabled="row.lockCount > 0"
            @click="handleDelete(row)"
          >
            删除
          </el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 二维码快捷查看弹窗 ⭐ 新增 -->
    <el-dialog v-model="qrcodeDialogVisible" title="点位二维码" width="500px">
      <div v-if="currentQRCode" class="qrcode-preview">
        <el-image :src="currentQRCode" fit="contain" class="qrcode-image" />
        <div class="qrcode-info">
          <p><strong>点位名称:</strong> {{ currentPoint?.pointName }}</p>
          <p><strong>点位编号:</strong> {{ currentPoint?.pointCode }}</p>
          <p><strong>NFC UID:</strong> {{ currentPoint?.nfcUid || '未绑定' }}</p>
          <el-alert
            title="说明"
            type="info"
            :closable="false"
            class="mt-2"
          >
            移动端可扫描此二维码进行巡检（NFC不可用时的替代方案）
          </el-alert>
        </div>
      </div>
      <template #footer>
        <el-button @click="qrcodeDialogVisible = false">关闭</el-button>
        <el-button type="primary" @click="handleDownloadQRCode">下载</el-button>
        <el-button type="success" @click="handlePrintQRCode">打印</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { qrcodeApi } from '@/api/inspection/qrcode';

// 二维码弹窗
const qrcodeDialogVisible = ref(false);
const currentQRCode = ref('');

// 查看二维码 ⭐ 新增
const handleViewQRCode = async (row: InspectionPoint) => {
  try {
    const { data } = await qrcodeApi.generate(row.pointId);
    currentQRCode.value = `data:image/png;base64,${data}`;
    currentPoint.value = row;
    qrcodeDialogVisible.value = true;
  } catch (error) {
    ElMessage.error('二维码生成失败');
    console.error(error);
  }
};

// 下载二维码 ⭐ 新增
const handleDownloadQRCode = async () => {
  if (!currentPoint.value) return;

  try {
    const { data } = await qrcodeApi.download(currentPoint.value.pointId);

    const blob = new Blob([data], { type: 'image/png' });
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = `${currentPoint.value.pointCode}_${currentPoint.value.pointName}.png`;
    link.click();
    URL.revokeObjectURL(url);

    ElMessage.success('下载成功');
  } catch (error) {
    console.error(error);
  }
};

// 打印二维码 ⭐ 新增
const handlePrintQRCode = async () => {
  // 同2.6的打印逻辑
};
</script>

<style scoped lang="scss">
.mt-2 {
  margin-top: 10px;
}

.qrcode-preview {
  text-align: center;

  .qrcode-image {
    width: 300px;
    height: 300px;
    margin-bottom: 20px;
  }

  .qrcode-info {
    text-align: left;
    padding: 0 20px;
  }
}
</style>
```

---

## 3. 任务管理页面组件

**功能描述**:
- 任务列表（待执行、执行中、已完成、已跳检、已过期）
- 状态Tab切换
- 任务搜索（按日期、路线、巡检员）
- 任务分配（批量分配巡检员）
- 任务详情跳转

**关键代码**:

```vue
<template>
  <div class="task-list">
    <!-- 状态Tab -->
    <el-tabs v-model="activeTab" @tab-click="handleTabClick">
      <el-tab-pane label="待执行" name="0">
        <template #label>
          <span>待执行 <el-badge :value="statusCounts[0]" /></span>
        </template>
      </el-tab-pane>
      <el-tab-pane label="执行中" name="1">
        <template #label>
          <span>执行中 <el-badge :value="statusCounts[1]" type="success" /></span>
        </template>
      </el-tab-pane>
      <el-tab-pane label="已完成" name="2">
        <template #label>
          <span>已完成 <el-badge :value="statusCounts[2]" type="info" /></span>
        </template>
      </el-tab-pane>
      <el-tab-pane label="已跳检" name="3">
        <template #label>
          <span>已跳检 <el-badge :value="statusCounts[3]" type="warning" /></span>
        </template>
      </el-tab-pane>
      <el-tab-pane label="已过期" name="4">
        <template #label>
          <span>已过期 <el-badge :value="statusCounts[4]" type="danger" /></span>
        </template>
      </el-tab-pane>
    </el-tabs>

    <!-- 搜索区域 -->
    <el-form :inline="true" :model="queryForm" class="search-form">
      <el-form-item label="任务日期">
        <el-date-picker
          v-model="dateRange"
          type="daterange"
          range-separator="至"
          start-placeholder="开始日期"
          end-placeholder="结束日期"
          value-format="YYYY-MM-DD"
        />
      </el-form-item>
      <el-form-item label="巡检路线">
        <route-select v-model="queryForm.routeId" clearable />
      </el-form-item>
      <el-form-item label="巡检员">
        <user-select v-model="queryForm.inspectorId" role="inspector" clearable />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="handleQuery">查询</el-button>
        <el-button @click="resetQuery">重置</el-button>
      </el-form-item>
    </el-form>

    <!-- 批量操作 -->
    <el-row :gutter="10" class="mb-2" v-if="activeTab === '0'">
      <el-col :span="1.5">
        <el-button
          type="primary"
          :disabled="selectedTasks.length === 0"
          @click="handleBatchAssign"
        >
          批量分配
        </el-button>
      </el-col>
    </el-row>

    <!-- 任务表格 -->
    <el-table
      :data="taskList"
      border
      @selection-change="handleSelectionChange"
    >
      <el-table-column type="selection" width="55" v-if="activeTab === '0'" />
      <el-table-column label="任务日期" prop="taskDate" width="120" />
      <el-table-column label="路线名称" width="150">
        <template #default="{ row }">
          {{ row.route?.routeName }}
        </template>
      </el-table-column>
      <el-table-column label="时段信息" width="200">
        <template #default="{ row }">
          <el-tag v-if="row.timeSlot" type="success">
            {{ row.timeSlot.startTime }} - {{ row.timeSlot.endTime }}
            <span v-if="row.timeSlot.isCrossDay === 1" class="cross-day">（跨天）</span>
          </el-tag>
          <span v-else class="text-gray">不限时段</span>
        </template>
      </el-table-column>
      <el-table-column label="巡检员" width="120">
        <template #default="{ row }">
          {{ row.assignedInspectorName || '未分配' }}
        </template>
      </el-table-column>
      <el-table-column label="点位数量" width="100">
        <template #default="{ row }">
          {{ row.route?.points?.length || 0 }} 个
        </template>
      </el-table-column>
      <el-table-column label="执行进度" width="150">
        <template #default="{ row }">
          <el-progress
            :percentage="calculateProgress(row)"
            :status="row.taskStatus === 2 ? 'success' : undefined"
          />
        </template>
      </el-table-column>
      <el-table-column label="创建时间" prop="createTime" width="160" />
      <el-table-column label="操作" fixed="right" width="150">
        <template #default="{ row }">
          <el-button link type="primary" @click="handleViewDetail(row)">详情</el-button>
          <el-button
            link
            type="primary"
            v-if="activeTab === '0'"
            @click="handleAssign(row)"
          >
            分配
          </el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 分页 -->
    <pagination
      v-model:page="queryForm.pageNum"
      v-model:limit="queryForm.pageSize"
      :total="total"
      @pagination="getTaskList"
    />

    <!-- 分配巡检员弹窗 -->
    <el-dialog v-model="assignDialogVisible" title="分配巡检员" width="500px">
      <el-form label-width="100px">
        <el-form-item label="选择巡检员">
          <user-select v-model="assignInspectorId" role="inspector" />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="assignDialogVisible = false">取消</el-button>
        <el-button type="primary" @click="handleDoAssign">确定</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, computed } from 'vue';
import { useRouter } from 'vue-router';
import { ElMessage } from 'element-plus';
import { taskApi } from '@/api/inspection/task';
import type { InspectionTask } from '@/types/models';
import RouteSelect from '@/components/RouteSelect/index.vue';
import UserSelect from '@/components/UserSelect/index.vue';

const router = useRouter();

// 当前Tab
const activeTab = ref('0');

// 状态统计
const statusCounts = ref<Record<number, number>>({ 0: 0, 1: 0, 2: 0, 3: 0, 4: 0 });

// 任务列表
const taskList = ref<InspectionTask[]>([]);
const selectedTasks = ref<InspectionTask[]>([]);

// 计算执行进度
const calculateProgress = (task: InspectionTask) => {
  // 根据已完成的巡检记录数量 / 总点位数量计算进度
  const totalPoints = task.route?.points?.length || 0;
  const completedPoints = task.completedPointCount || 0;
  return totalPoints > 0 ? Math.round((completedPoints / totalPoints) * 100) : 0;
};

// Tab切换
const handleTabClick = () => {
  queryForm.taskStatus = Number(activeTab.value);
  queryForm.pageNum = 1;
  getTaskList();
};

// 选择改变
const handleSelectionChange = (selection: InspectionTask[]) => {
  selectedTasks.value = selection;
};

// 查看详情
const handleViewDetail = (row: InspectionTask) => {
  router.push(`/inspection/task/detail/${row.taskId}`);
};

// 分配巡检员
const assignDialogVisible = ref(false);
const assignInspectorId = ref<number>();
const assigningTasks = ref<number[]>([]);

const handleAssign = (row: InspectionTask) => {
  assigningTasks.value = [row.taskId];
  assignInspectorId.value = row.assignedInspectorId;
  assignDialogVisible.value = true;
};

const handleBatchAssign = () => {
  assigningTasks.value = selectedTasks.value.map(t => t.taskId);
  assignInspectorId.value = undefined;
  assignDialogVisible.value = true;
};

const handleDoAssign = async () => {
  if (!assignInspectorId.value) {
    ElMessage.warning('请选择巡检员');
    return;
  }

  try {
    await taskApi.batchAssign({
      taskIds: assigningTasks.value,
      inspectorId: assignInspectorId.value
    });
    ElMessage.success('分配成功');
    assignDialogVisible.value = false;
    getTaskList();
  } catch (error) {
    console.error(error);
  }
};
</script>

<style scoped lang="scss">
.cross-day {
  color: #f56c6c;
  font-size: 12px;
}

.text-gray {
  color: #909399;
}
</style>
```

---

## 4. 记录查询页面组件

### 4.1 记录列表页面

**文件路径**: `src/views/inspection/record/list/index.vue`

**功能描述**:
- 记录列表（支持多维度筛选）
- 记录详情跳转
- 导出Excel

### 4.2 记录详情页面

**文件路径**: `src/views/inspection/record/detail/index.vue`

**功能描述**:
- 显示巡检基本信息
- 显示巡查项目结果（状态型、数值型、文本型）
- 图片预览（el-image 组件）
- 视频播放

**关键代码**:

```vue
<template>
  <div class="record-detail">
    <!-- 基本信息 -->
    <el-descriptions title="巡检基本信息" :column="2" border>
      <el-descriptions-item label="任务日期">{{ record.task?.taskDate }}</el-descriptions-item>
      <el-descriptions-item label="巡检路线">{{ record.task?.route?.routeName }}</el-descriptions-item>
      <el-descriptions-item label="巡检点位">{{ record.point?.pointName }}</el-descriptions-item>
      <el-descriptions-item label="巡检员">{{ record.inspectorName }}</el-descriptions-item>
      <el-descriptions-item label="巡检时间">{{ record.inspectionTime }}</el-descriptions-item>
      <el-descriptions-item label="NFC UID">{{ record.nfcUid }}</el-descriptions-item>
    </el-descriptions>

    <!-- 巡查项目结果 -->
    <el-card class="mt-4">
      <template #header>
        <span>巡查项目结果</span>
      </template>

      <el-table :data="record.itemResults" border>
        <el-table-column label="项目名称" prop="itemName" width="150" />
        <el-table-column label="项目类型" width="100">
          <template #default="{ row }">
            <el-tag v-if="row.itemType === 'status'" type="success">状态型</el-tag>
            <el-tag v-else-if="row.itemType === 'numeric'" type="warning">数值型</el-tag>
            <el-tag v-else type="info">文本型</el-tag>
          </template>
        </el-table-column>
        <el-table-column label="实际值" prop="actualValue" width="150" />
        <el-table-column label="是否异常" width="100">
          <template #default="{ row }">
            <el-tag v-if="row.isAbnormal === 1" type="danger">异常</el-tag>
            <el-tag v-else type="success">正常</el-tag>
          </template>
        </el-table-column>
        <el-table-column label="异常说明" prop="abnormalRemark" />
      </el-table>
    </el-card>

    <!-- 图片附件 -->
    <el-card class="mt-4" v-if="imageList.length > 0">
      <template #header>
        <span>图片附件</span>
      </template>

      <div class="image-list">
        <el-image
          v-for="(img, index) in imageList"
          :key="index"
          :src="img"
          :preview-src-list="imageList"
          :initial-index="index"
          class="image-item"
          fit="cover"
        />
      </div>
    </el-card>

    <!-- 视频附件 -->
    <el-card class="mt-4" v-if="videoList.length > 0">
      <template #header>
        <span>视频附件</span>
      </template>

      <div class="video-list">
        <video
          v-for="(video, index) in videoList"
          :key="index"
          :src="video"
          controls
          class="video-item"
        />
      </div>
    </el-card>

    <!-- 备注 -->
    <el-card class="mt-4" v-if="record.remark">
      <template #header>
        <span>备注信息</span>
      </template>
      <p>{{ record.remark }}</p>
    </el-card>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import { useRoute } from 'vue-router';
import { recordApi } from '@/api/inspection/record';
import type { InspectionRecord } from '@/types/models';

const route = useRoute();
const recordId = Number(route.params.id);

const record = ref<InspectionRecord>({} as InspectionRecord);

// 图片列表
const imageList = computed(() => {
  return record.value.imageUrls?.split(',').filter(v => v) || [];
});

// 视频列表
const videoList = computed(() => {
  return record.value.videoUrls?.split(',').filter(v => v) || [];
});

// 获取记录详情
const getRecordDetail = async () => {
  const { data } = await recordApi.detail(recordId);
  record.value = data;
};

onMounted(() => {
  getRecordDetail();
});
</script>

<style scoped lang="scss">
.mt-4 {
  margin-top: 20px;
}

.image-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 10px;

  .image-item {
    width: 100%;
    height: 200px;
    cursor: pointer;
  }
}

.video-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(400px, 1fr));
  gap: 20px;

  .video-item {
    width: 100%;
    max-height: 300px;
  }
}
</style>
```

### 4.3 统计分析页面

**文件路径**: `src/views/inspection/record/statistics/index.vue`

**功能描述**:
- 异常趋势图表（ECharts）
- 点位巡检频次统计
- 巡检员工作量统计

---

## 5. 通用UI组件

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

## 6. 状态管理（Pinia Stores）

### 6.1 用户状态

**文件路径**: `src/store/modules/user.ts`

```typescript
import { defineStore } from 'pinia';
import { ref } from 'vue';
import { login, logout, getUserInfo } from '@/api/system/auth';
import type { User } from '@/types/models';

export const useUserStore = defineStore('user', () => {
  const token = ref(localStorage.getItem('token') || '');
  const userInfo = ref<User | null>(null);
  const permissions = ref<string[]>([]);
  const roles = ref<string[]>([]);

  // 登录
  const doLogin = async (username: string, password: string) => {
    const { data } = await login({ username, password });
    token.value = data.token;
    localStorage.setItem('token', data.token);
  };

  // 获取用户信息
  const loadUserInfo = async () => {
    const { data } = await getUserInfo();
    userInfo.value = data.user;
    permissions.value = data.permissions;
    roles.value = data.roles;
  };

  // 登出
  const doLogout = async () => {
    await logout();
    token.value = '';
    userInfo.value = null;
    permissions.value = [];
    roles.value = [];
    localStorage.removeItem('token');
  };

  return {
    token,
    userInfo,
    permissions,
    roles,
    doLogin,
    loadUserInfo,
    doLogout
  };
});
```

### 6.2 路由状态

**文件路径**: `src/store/modules/permission.ts`

```typescript
import { defineStore } from 'pinia';
import { ref } from 'vue';
import { constantRoutes, asyncRoutes } from '@/router';
import type { RouteRecordRaw } from 'vue-router';

export const usePermissionStore = defineStore('permission', () => {
  const routes = ref<RouteRecordRaw[]>([]);
  const addRoutes = ref<RouteRecordRaw[]>([]);

  // 生成动态路由
  const generateRoutes = (permissions: string[]) => {
    const accessedRoutes = filterAsyncRoutes(asyncRoutes, permissions);
    routes.value = constantRoutes.concat(accessedRoutes);
    addRoutes.value = accessedRoutes;
    return accessedRoutes;
  };

  // 过滤异步路由
  const filterAsyncRoutes = (routes: RouteRecordRaw[], permissions: string[]) => {
    const res: RouteRecordRaw[] = [];
    routes.forEach(route => {
      const tmp = { ...route };
      if (hasPermission(permissions, tmp)) {
        if (tmp.children) {
          tmp.children = filterAsyncRoutes(tmp.children, permissions);
        }
        res.push(tmp);
      }
    });
    return res;
  };

  // 检查权限
  const hasPermission = (permissions: string[], route: RouteRecordRaw) => {
    if (route.meta?.permissions) {
      return permissions.some(perm => route.meta!.permissions!.includes(perm));
    }
    return true;
  };

  return {
    routes,
    addRoutes,
    generateRoutes
  };
});
```

---

## 7. API封装

### 7.1 HTTP请求封装

**文件路径**: `src/utils/request.ts`

```typescript
import axios from 'axios';
import type { AxiosInstance, AxiosRequestConfig, AxaxiosResponse } from 'axios';
import { ElMessage } from 'element-plus';
import { useUserStore } from '@/store/modules/user';

// 创建axios实例
const service: AxiosInstance = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 30000
});

// 请求拦截器
service.interceptors.request.use(
  (config) => {
    const userStore = useUserStore();
    if (userStore.token) {
      config.headers['Authorization'] = `Bearer ${userStore.token}`;
    }
    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);

// 响应拦截器
service.interceptors.response.use(
  (response: AxiosResponse) => {
    const res = response.data;

    // code !== 200 表示业务错误
    if (res.code !== 200) {
      ElMessage.error(res.msg || '请求失败');

      // 401: token过期
      if (res.code === 401) {
        const userStore = useUserStore();
        userStore.doLogout();
        window.location.href = '/login';
      }

      return Promise.reject(new Error(res.msg || 'Error'));
    } else {
      return res;
    }
  },
  (error) => {
    ElMessage.error(error.message || '网络请求失败');
    return Promise.reject(error);
  }
);

export default service;
```

### 7.2 巡检配置API

**文件路径**: `src/api/inspection/route.ts`

```typescript
import request from '@/utils/request';
import type { InspectionRoute, PageQuery, PageResult, RoutePreviewDTO } from '@/types/models';

export const routeApi = {
  // 查询路线列表
  list(query: PageQuery) {
    return request.get<PageResult<InspectionRoute>>('/api/v1/inspection/routes', { params: query });
  },

  // 查询路线详情
  detail(id: number) {
    return request.get<InspectionRoute>(`/api/v1/inspection/routes/${id}`);
  },

  // 新增路线
  create(data: Partial<InspectionRoute>) {
    return request.post('/api/v1/inspection/routes', data);
  },

  // 更新路线
  update(id: number, data: Partial<InspectionRoute>) {
    return request.put(`/api/v1/inspection/routes/${id}`, data);
  },

  // 删除路线
  delete(id: number) {
    return request.delete(`/api/v1/inspection/routes/${id}`);
  },

  // 预览路线
  preview(id: number) {
    return request.get<RoutePreviewDTO>(`/api/v1/inspection/routes/${id}/preview`);
  }
};
```

---

## 总结

本文档定义了设备巡检管理系统前端的核心组件架构，包括：

1. **系统管理页面组件**: 用户、部门、角色管理
2. **巡检配置页面组件**: 点位、路线、周期、时段管理（可复用配置设计）、**暂停管理** ⭐️
3. **任务管理页面组件**: 任务列表、任务分配、任务详情、**任务跳检** ⭐️、**手动生成任务** ⭐️
4. **记录查询页面组件**: 记录列表、记录详情、统计分析、**Excel 导出** ⭐️
5. **通用UI组件**: 部门树选择器、用户选择器、文件上传等、**存储配额显示** ⭐️
6. **状态管理**: Pinia stores（用户状态、路由状态）
7. **API封装**: HTTP请求拦截器、统一错误处理、**暂停管理API** ⭐️、**存储配额API** ⭐️、**任务快照API** ⭐️

**新增组件说明** ⭐️：

### 2.5 暂停管理页面
- **文件路径**: `src/views/inspection/config/suspension/index.vue`
- **功能**: 点位/路线暂停申请、恢复、取消、状态查询
- **特点**: 支持远程搜索点位/路线、状态标识、定时自动恢复

### 任务跳检功能（扩展 3.1 任务列表页面）
- **功能**: 任务列表中添加"跳检"按钮
- **实现**: 弹窗输入跳检理由，调用 `taskApi.skip(taskId, { skipReason })`
- **特点**: 跳检后任务状态变为"已跳检"，解锁路线和点位配置

### 手动生成任务功能（新增操作按钮）
- **功能**: 任务列表页添加"手动生成"按钮
- **实现**: 选择路线、日期、巡检员，调用 `taskApi.manualGenerate()`
- **特点**: 不受周期规则限制，临时增加任务

### Excel 导出功能（扩展 4.1 记录列表页面）
- **功能**: 记录列表页添加"导出 Excel"按钮
- **实现**: 调用 `recordApi.export(query)`，下载 Excel 文件
- **特点**: 支持按日期范围、部门、点位筛选导出

### 存储配额显示组件
- **文件路径**: `src/components/StorageQuotaCard/index.vue`
- **功能**: 页面右上角显示存储使用情况（进度条、百分比）
- **实现**:
  ```typescript
  // 查询存储配额
  const { data } = await tenantApi.getStorageQuota();
  // data.usagePercentage: 使用率（如 75.5%）
  // data.quotaFormatted: "10 GB"
  // data.usedFormatted: "7.5 GB"
  ```
- **特点**:
  - 使用 Element Plus Progress 组件显示进度条
  - 超过 90% 显示红色警告
  - 点击可查看详细统计（文件数量、类型分布）

### API 封装新增

**暂停管理 API** (`src/api/inspection/suspension.ts`):
```typescript
export const suspensionApi = {
  list: (query: PageQuery) => request.get('/api/v1/inspection/suspensions', { params: query }),
  create: (data: CreateSuspensionRequest) => request.post('/api/v1/inspection/suspensions', data),
  recover: (id: number, data: { recoveryNote: string }) =>
    request.put(`/api/v1/inspection/suspensions/${id}/recover`, data),
  cancel: (id: number) => request.put(`/api/v1/inspection/suspensions/${id}/cancel`)
};
```

**存储配额 API** (`src/api/tenant/storage.ts`):
```typescript
export const tenantApi = {
  getStorageQuota: () => request.get('/api/v1/tenant/storage-quota'),
  getStorageStats: () => request.get('/api/v1/tenant/storage-stats')
};
```

**任务 API 扩展** (`src/api/inspection/task.ts`):
```typescript
export const taskApi = {
  // 现有 API...

  // 新增 API ⭐️
  manualGenerate: (data: ManualGenerateRequest) =>
    request.post('/api/v1/inspection/tasks/manual', data),
  skip: (id: number, data: { skipReason: string }) =>
    request.put(`/api/v1/inspection/tasks/${id}/skip`, data),
  getSnapshot: (id: number) =>
    request.get(`/api/v1/inspection/tasks/${id}/snapshot`)
};
```

**记录 API 扩展** (`src/api/inspection/record.ts`):
```typescript
export const recordApi = {
  // 现有 API...

  // 新增 API ⭐️
  export: (query: RecordQueryRequest) =>
    request.get('/api/v1/inspection/records/export', {
      params: query,
      responseType: 'blob'  // 文件下载
    })
};
```

**点位/路线导出 API**:
```typescript
export const pointApi = {
  // 现有 API...

  // 新增 API ⭐️
  export: (query: PointQueryRequest) =>
    request.get('/api/v1/inspection/points/export', {
      params: query,
      responseType: 'blob'
    })
};

export const routeApi = {
  // 现有 API...

  // 新增 API ⭐️
  export: (query: RouteQueryRequest) =>
    request.get('/api/v1/inspection/routes/export', {
      params: query,
      responseType: 'blob'
    })
};
```

---

这些组件基于 **Vue 3 Composition API + TypeScript + Element Plus** 技术栈，确保类型安全和代码可维护性。

**MVP 阶段实现优先级**:
1. ✅ **必须实现**: 暂停管理、任务跳检、存储配额显示
2. ⭐️ **建议实现**: 手动生成任务、Excel 导出（记录）
3. ⚡ **可选实现**: Excel 导出（点位/路线）、存储配额详细统计

