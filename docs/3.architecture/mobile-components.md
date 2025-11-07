# 移动端组件架构文档

**文档版本**: 1.0
**创建日期**: 2025-11-05
**所属项目**: 设备巡检管理系统
**技术栈**: uni-app Vue 3 + TypeScript + uView UI 3.x

---

## 概述

本文档定义了**设备巡检管理系统**移动端（Android APP）的核心组件架构。移动端采用 **uni-app Vue 3** 框架，基于**离线优先（Offline-First）**设计模式，支持完全离线巡检和自动数据同步。

---

## 移动端架构总览

```mermaid
graph TB
    subgraph "页面层 (Pages)"
        A1[登录页面]
        A2[首页]
        A3[任务列表]
        A4[巡检执行]
        A5[历史记录]
        A6[设置页面]
    end

    subgraph "组件层 (Components)"
        B1[NFC扫描组件]
        B2[离线同步组件]
        B3[巡查项目表单]
        B4[文件上传组件]
    end

    subgraph "本地存储层 (SQLite)"
        C1[用户信息]
        C2[任务数据]
        C3[路线配置]
        C4[巡检记录]
        C5[同步队列]
    end

    subgraph "API层 (API Services)"
        D1[认证API]
        D2[任务API]
        D3[记录API]
        D4[配置下载API]
    end

    subgraph "工具层 (Utils)"
        E1[NFC工具]
        E2[SQLite工具]
        E3[同步工具]
        E4[文件压缩工具]
    end

    A4 --> B1
    A4 --> B3
    A4 --> B4
    A3 --> B2
    A5 --> B2

    A2 --> C2
    A3 --> C2
    A4 --> C3
    A4 --> C4

    A1 --> D1
    A3 --> D2
    B2 --> D3

    B1 --> E1
    A4 --> E2
    B2 --> E3
    B4 --> E4

    style A4 fill:#fff4e6
    style B2 fill:#e1f5ff
    style E3 fill:#f0f9ff
```

---

## 1. 登录页面

**文件路径**: `pages/login/login.vue`

**功能描述**:
- 用户名密码登录
- Token 存储（uni-storage）
- 记住密码（本地加密存储）
- 自动登录

**关键代码**:

```vue
<template>
  <view class="login-container">
    <view class="login-box">
      <view class="logo">
        <image src="/static/images/logo.png" mode="aspectFit" />
      </view>

      <view class="title">设备巡检管理系统</view>

      <u-form ref="formRef" :model="formData" :rules="rules">
        <u-form-item prop="username">
          <u-input
            v-model="formData.username"
            placeholder="请输入用户名"
            prefix-icon="account"
            :border="true"
          />
        </u-form-item>

        <u-form-item prop="password">
          <u-input
            v-model="formData.password"
            type="password"
            placeholder="请输入密码"
            prefix-icon="lock"
            :border="true"
          />
        </u-form-item>

        <u-form-item>
          <u-checkbox v-model="rememberPassword" shape="circle">
            记住密码
          </u-checkbox>
        </u-form-item>
      </u-form>

      <u-button
        type="primary"
        :loading="loading"
        @click="handleLogin"
        class="login-btn"
      >
        登录
      </u-button>

      <view class="version">版本号: v1.0.0</view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue';
import { authApi } from '@/api/auth';
import { storage } from '@/utils/storage';

const formRef = ref();
const loading = ref(false);
const rememberPassword = ref(false);

const formData = reactive({
  username: '',
  password: ''
});

const rules = {
  username: [{ required: true, message: '请输入用户名', trigger: 'blur' }],
  password: [{ required: true, message: '请输入密码', trigger: 'blur' }]
};

// 登录
const handleLogin = async () => {
  try {
    await formRef.value.validate();
    loading.value = true;

    // 调用登录API
    const { data } = await authApi.login({
      username: formData.username,
      password: formData.password
    });

    // 保存Token
    storage.setToken(data.token);

    // 保存用户信息
    storage.setUserInfo(data.user);

    // 记住密码
    if (rememberPassword.value) {
      storage.setRememberedPassword(formData.username, formData.password);
    } else {
      storage.clearRememberedPassword();
    }

    uni.showToast({ title: '登录成功', icon: 'success' });

    // 跳转到首页
    setTimeout(() => {
      uni.switchTab({ url: '/pages/index/index' });
    }, 1000);
  } catch (error: any) {
    uni.showToast({ title: error.message || '登录失败', icon: 'none' });
  } finally {
    loading.value = false;
  }
};

// 加载记住的密码
onMounted(() => {
  const remembered = storage.getRememberedPassword();
  if (remembered) {
    formData.username = remembered.username;
    formData.password = remembered.password;
    rememberPassword.value = true;
  }
});
</script>

<style scoped lang="scss">
.login-container {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.login-box {
  width: 600rpx;
  padding: 60rpx;
  background: #fff;
  border-radius: 20rpx;
  box-shadow: 0 20rpx 60rpx rgba(0, 0, 0, 0.1);
}

.logo {
  text-align: center;
  margin-bottom: 40rpx;

  image {
    width: 120rpx;
    height: 120rpx;
  }
}

.title {
  font-size: 36rpx;
  font-weight: bold;
  text-align: center;
  margin-bottom: 60rpx;
  color: #333;
}

.login-btn {
  margin-top: 40rpx;
  width: 100%;
}

.version {
  text-align: center;
  margin-top: 40rpx;
  font-size: 24rpx;
  color: #999;
}
</style>
```

---

## 2. 首页

**文件路径**: `pages/index/index.vue`

**功能描述**:
- 显示当天任务统计（待执行、执行中、已完成）
- 快速入口（扫码巡检、任务列表、历史记录）
- 离线数据同步状态提示
- 待上传记录数量显示

**关键代码**:

```vue
<template>
  <view class="index-container">
    <!-- 用户信息 -->
    <view class="user-info">
      <view class="avatar">
        <u-avatar :src="userInfo.avatar" size="80" />
      </view>
      <view class="info">
        <view class="name">{{ userInfo.realName }}</view>
        <view class="dept">{{ userInfo.deptName }}</view>
      </view>
      <view class="sync-status">
        <u-badge :count="pendingSyncCount" max="99" />
        <text class="sync-text" @click="handleSync">待上传</text>
      </view>
    </view>

    <!-- 今日任务统计 -->
    <view class="task-stats">
      <view class="stat-item" @click="goToTaskList(0)">
        <view class="stat-value">{{ taskStats.pending }}</view>
        <view class="stat-label">待执行</view>
      </view>
      <view class="stat-item" @click="goToTaskList(1)">
        <view class="stat-value">{{ taskStats.inProgress }}</view>
        <view class="stat-label">执行中</view>
      </view>
      <view class="stat-item" @click="goToTaskList(2)">
        <view class="stat-value">{{ taskStats.completed }}</view>
        <view class="stat-label">已完成</view>
      </view>
    </view>

    <!-- 快速入口 -->
    <view class="quick-actions">
      <view class="action-item" @click="handleScanNFC">
        <u-icon name="scan" size="60" color="#1989fa" />
        <text>扫码巡检</text>
      </view>
      <view class="action-item" @click="goToTaskList()">
        <u-icon name="list" size="60" color="#19be6b" />
        <text>任务列表</text>
      </view>
      <view class="action-item" @click="goToRecordList()">
        <u-icon name="order" size="60" color="#ff9900" />
        <text>历史记录</text>
      </view>
      <view class="action-item" @click="downloadConfig()">
        <u-icon name="download" size="60" color="#909399" />
        <text>下载配置</text>
      </view>
    </view>

    <!-- 离线提示 -->
    <view class="offline-tip" v-if="!isOnline">
      <u-icon name="wifi-off" size="30" color="#f56c6c" />
      <text>当前处于离线状态</text>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted, onShow } from 'vue';
import { storage } from '@/utils/storage';
import { sqliteHelper } from '@/utils/sqlite';
import { nfcHelper } from '@/utils/nfc';
import { syncHelper } from '@/utils/sync';
import type { User } from '@/types/models';

const userInfo = ref<User>({} as User);
const isOnline = ref(true);
const pendingSyncCount = ref(0);

const taskStats = reactive({
  pending: 0,
  inProgress: 0,
  completed: 0
});

// 加载任务统计
const loadTaskStats = async () => {
  const today = new Date().toISOString().split('T')[0];

  const pending = await sqliteHelper.count('inspection_task', {
    task_date: today,
    task_status: 0
  });

  const inProgress = await sqliteHelper.count('inspection_task', {
    task_date: today,
    task_status: 1
  });

  const completed = await sqliteHelper.count('inspection_task', {
    task_date: today,
    task_status: 2
  });

  taskStats.pending = pending;
  taskStats.inProgress = inProgress;
  taskStats.completed = completed;
};

// 加载待同步数量
const loadPendingSyncCount = async () => {
  const count = await sqliteHelper.count('inspection_record', {
    sync_status: 0
  });
  pendingSyncCount.value = count;
};

// 检查网络状态
const checkNetworkStatus = () => {
  uni.getNetworkType({
    success: (res) => {
      isOnline.value = res.networkType !== 'none';
    }
  });
};

// 扫码巡检
const handleScanNFC = async () => {
  try {
    const uid = await nfcHelper.scan();

    // 查询该UID对应的点位
    const point = await sqliteHelper.findOne('inspection_point', { nfc_uid: uid });

    if (!point) {
      uni.showToast({ title: 'NFC卡片未绑定点位', icon: 'none' });
      return;
    }

    // 跳转到巡检执行页面
    uni.navigateTo({
      url: `/pages/inspection/execute?pointId=${point.point_id}&nfcUid=${uid}`
    });
  } catch (error: any) {
    uni.showToast({ title: error.message || 'NFC扫描失败', icon: 'none' });
  }
};

// 跳转到任务列表
const goToTaskList = (status?: number) => {
  const url = status !== undefined
    ? `/pages/task/list?status=${status}`
    : '/pages/task/list';
  uni.navigateTo({ url });
};

// 跳转到记录列表
const goToRecordList = () => {
  uni.navigateTo({ url: '/pages/record/list' });
};

// 下载配置
const downloadConfig = async () => {
  uni.showLoading({ title: '下载中...' });

  try {
    await syncHelper.downloadConfig();
    uni.showToast({ title: '配置下载成功', icon: 'success' });
    loadTaskStats();
  } catch (error: any) {
    uni.showToast({ title: error.message || '下载失败', icon: 'none' });
  } finally {
    uni.hideLoading();
  }
};

// 同步数据
const handleSync = async () => {
  if (!isOnline.value) {
    uni.showToast({ title: '请连接网络后再同步', icon: 'none' });
    return;
  }

  uni.showLoading({ title: '同步中...' });

  try {
    const result = await syncHelper.syncRecords();
    uni.showToast({
      title: `成功上传 ${result.successCount} 条记录`,
      icon: 'success'
    });
    loadPendingSyncCount();
  } catch (error: any) {
    uni.showToast({ title: error.message || '同步失败', icon: 'none' });
  } finally {
    uni.hideLoading();
  }
};

onMounted(() => {
  userInfo.value = storage.getUserInfo();
  checkNetworkStatus();
  loadTaskStats();
  loadPendingSyncCount();
});

onShow(() => {
  loadTaskStats();
  loadPendingSyncCount();
});
</script>

<style scoped lang="scss">
.index-container {
  min-height: 100vh;
  background: #f5f7fa;
  padding: 20rpx;
}

.user-info {
  display: flex;
  align-items: center;
  padding: 30rpx;
  background: #fff;
  border-radius: 20rpx;
  margin-bottom: 20rpx;

  .avatar {
    margin-right: 20rpx;
  }

  .info {
    flex: 1;

    .name {
      font-size: 32rpx;
      font-weight: bold;
      margin-bottom: 10rpx;
    }

    .dept {
      font-size: 24rpx;
      color: #909399;
    }
  }

  .sync-status {
    display: flex;
    flex-direction: column;
    align-items: center;

    .sync-text {
      font-size: 24rpx;
      color: #1989fa;
      margin-top: 10rpx;
    }
  }
}

.task-stats {
  display: flex;
  background: #fff;
  border-radius: 20rpx;
  padding: 30rpx;
  margin-bottom: 20rpx;

  .stat-item {
    flex: 1;
    text-align: center;

    &:not(:last-child) {
      border-right: 1rpx solid #ebeef5;
    }

    .stat-value {
      font-size: 48rpx;
      font-weight: bold;
      color: #1989fa;
      margin-bottom: 10rpx;
    }

    .stat-label {
      font-size: 24rpx;
      color: #909399;
    }
  }
}

.quick-actions {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20rpx;
  background: #fff;
  border-radius: 20rpx;
  padding: 30rpx;
  margin-bottom: 20rpx;

  .action-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;

    text {
      font-size: 24rpx;
      margin-top: 10rpx;
      color: #606266;
    }
  }
}

.offline-tip {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20rpx;
  background: #fef0f0;
  border-radius: 10rpx;
  color: #f56c6c;

  text {
    margin-left: 10rpx;
    font-size: 24rpx;
  }
}
</style>
```

---

## 3. 任务列表页面

**文件路径**: `pages/task/list.vue`

**功能描述**:
- 任务列表展示（从本地SQLite读取）
- 状态筛选（待执行、执行中、已完成）
- 下拉刷新（从服务器同步最新任务）
- 上拉加载更多
- 任务详情跳转

**关键代码**:

```vue
<template>
  <view class="task-list-container">
    <!-- 状态筛选 -->
    <u-tabs :list="statusTabs" :current="currentTab" @change="handleTabChange" />

    <!-- 任务列表 -->
    <scroll-view
      scroll-y
      class="task-list"
      @scrolltolower="loadMore"
      refresher-enabled
      :refresher-triggered="refreshing"
      @refresherrefresh="handleRefresh"
    >
      <view
        v-for="task in taskList"
        :key="task.task_id"
        class="task-item"
        @click="goToDetail(task)"
      >
        <view class="task-header">
          <view class="task-date">{{ task.task_date }}</view>
          <u-tag
            :text="getStatusText(task.task_status)"
            :type="getStatusType(task.task_status)"
          />
        </view>

        <view class="task-body">
          <view class="route-name">{{ task.route_name }}</view>
          <view class="time-slot" v-if="task.time_slot">
            {{ task.time_slot.start_time }} - {{ task.time_slot.end_time }}
            <text v-if="task.time_slot.is_cross_day" class="cross-day">（跨天）</text>
          </view>
        </view>

        <view class="task-footer">
          <view class="point-count">
            <u-icon name="map" size="24" />
            <text>{{ task.point_count }} 个点位</text>
          </view>
          <view class="progress" v-if="task.task_status === 1">
            <u-line-progress
              :percentage="calculateProgress(task)"
              :show-percent="false"
              height="6"
            />
            <text class="progress-text">
              {{ task.completed_count || 0 }} / {{ task.point_count }}
            </text>
          </view>
        </view>
      </view>

      <!-- 空状态 -->
      <u-empty
        v-if="taskList.length === 0"
        mode="list"
        text="暂无任务"
      />

      <!-- 加载更多 -->
      <u-loadmore
        v-if="taskList.length > 0"
        :status="loadMoreStatus"
        :loading-text="'加载中...'"
        :loadmore-text="'上拉加载更多'"
        :nomore-text="'没有更多了'"
      />
    </scroll-view>
  </view>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue';
import { onLoad } from '@dcloudio/uni-app';
import { sqliteHelper } from '@/utils/sqlite';
import { syncHelper } from '@/utils/sync';
import type { InspectionTask } from '@/types/models';

const statusTabs = [
  { name: '待执行' },
  { name: '执行中' },
  { name: '已完成' },
  { name: '已跳检' }
];

const currentTab = ref(0);
const taskList = ref<InspectionTask[]>([]);
const refreshing = ref(false);
const loadMoreStatus = ref<'loadmore' | 'loading' | 'nomore'>('loadmore');

const pageNum = ref(1);
const pageSize = 20;
const hasMore = ref(true);

// 加载任务列表
const loadTaskList = async (reset = false) => {
  if (reset) {
    pageNum.value = 1;
    hasMore.value = true;
  }

  if (!hasMore.value) {
    loadMoreStatus.value = 'nomore';
    return;
  }

  loadMoreStatus.value = 'loading';

  try {
    const offset = (pageNum.value - 1) * pageSize;
    const tasks = await sqliteHelper.query<InspectionTask>(
      'inspection_task',
      { task_status: currentTab.value },
      { limit: pageSize, offset, orderBy: 'task_date DESC, create_time DESC' }
    );

    if (reset) {
      taskList.value = tasks;
    } else {
      taskList.value.push(...tasks);
    }

    hasMore.value = tasks.length >= pageSize;
    loadMoreStatus.value = hasMore.value ? 'loadmore' : 'nomore';
  } catch (error) {
    console.error('加载任务列表失败:', error);
    loadMoreStatus.value = 'loadmore';
  }
};

// Tab切换
const handleTabChange = (index: number) => {
  currentTab.value = index;
  loadTaskList(true);
};

// 下拉刷新
const handleRefresh = async () => {
  refreshing.value = true;

  try {
    // 从服务器同步最新任务
    await syncHelper.downloadTasks();

    // 重新加载列表
    await loadTaskList(true);

    uni.showToast({ title: '刷新成功', icon: 'success' });
  } catch (error: any) {
    uni.showToast({ title: error.message || '刷新失败', icon: 'none' });
  } finally {
    refreshing.value = false;
  }
};

// 上拉加载更多
const loadMore = () => {
  if (loadMoreStatus.value === 'loadmore' && hasMore.value) {
    pageNum.value++;
    loadTaskList();
  }
};

// 计算进度
const calculateProgress = (task: InspectionTask) => {
  const completed = task.completed_count || 0;
  const total = task.point_count || 0;
  return total > 0 ? Math.round((completed / total) * 100) : 0;
};

// 获取状态文本
const getStatusText = (status: number) => {
  const statusMap: Record<number, string> = {
    0: '待执行',
    1: '执行中',
    2: '已完成',
    3: '已跳检',
    4: '已过期'
  };
  return statusMap[status] || '未知';
};

// 获取状态类型
const getStatusType = (status: number) => {
  const typeMap: Record<number, string> = {
    0: 'warning',
    1: 'primary',
    2: 'success',
    3: 'info',
    4: 'error'
  };
  return typeMap[status] || 'info';
};

// 跳转到详情
const goToDetail = (task: InspectionTask) => {
  uni.navigateTo({
    url: `/pages/task/detail?taskId=${task.task_id}`
  });
};

onLoad((options: any) => {
  if (options.status) {
    currentTab.value = Number(options.status);
  }
});

onMounted(() => {
  loadTaskList(true);
});
</script>

<style scoped lang="scss">
.task-list-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  background: #f5f7fa;
}

.task-list {
  flex: 1;
  padding: 20rpx;
}

.task-item {
  background: #fff;
  border-radius: 20rpx;
  padding: 30rpx;
  margin-bottom: 20rpx;

  .task-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20rpx;

    .task-date {
      font-size: 28rpx;
      font-weight: bold;
    }
  }

  .task-body {
    margin-bottom: 20rpx;

    .route-name {
      font-size: 32rpx;
      margin-bottom: 10rpx;
    }

    .time-slot {
      font-size: 24rpx;
      color: #909399;

      .cross-day {
        color: #f56c6c;
      }
    }
  }

  .task-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;

    .point-count {
      display: flex;
      align-items: center;
      font-size: 24rpx;
      color: #606266;

      text {
        margin-left: 10rpx;
      }
    }

    .progress {
      flex: 1;
      margin-left: 40rpx;
      display: flex;
      align-items: center;

      .progress-text {
        font-size: 24rpx;
        color: #909399;
        margin-left: 10rpx;
      }
    }
  }
}
</style>
```

---

## 4. 巡检执行页面（核心）

**文件路径**: `pages/inspection/execute.vue`

**功能描述**:
- NFC 扫描点位（验证UID）
- 显示点位信息和巡查项目列表
- 动态表单（状态型、数值型、文本型）
- 拍照上传、视频上传（本地压缩）
- 提交巡检记录（本地SQLite存储）
- 离线优先设计

**关键代码**:

```vue
<template>
  <view class="execute-container">
    <!-- 点位信息 -->
    <view class="point-info">
      <view class="point-header">
        <view class="point-name">{{ currentPoint.point_name }}</view>
        <u-tag :text="nfcVerified ? 'NFC已验证' : '未验证'" :type="nfcVerified ? 'success' : 'error'" />
      </view>
      <view class="point-location">{{ currentPoint.location }}</view>
    </view>

    <!-- NFC扫描 -->
    <view class="nfc-scan" v-if="!nfcVerified">
      <u-button type="primary" size="large" @click="handleScanNFC">
        <u-icon name="scan" size="40" />
        <text>扫描NFC卡片</text>
      </u-button>
      <view class="tip">请将手机靠近NFC卡片进行扫描</view>
    </view>

    <!-- 巡查项目表单 -->
    <view class="inspection-form" v-if="nfcVerified">
      <view class="form-title">巡查项目</view>

      <u-form ref="formRef" :model="formData" :rules="formRules">
        <view
          v-for="(item, index) in inspectionItems"
          :key="item.item_id"
          class="form-item-wrapper"
        >
          <view class="item-header">
            <text class="item-name">{{ item.item_name }}</text>
            <u-tag v-if="item.required === 1" text="必填" type="error" size="mini" />
          </view>

          <!-- 状态型 -->
          <u-form-item v-if="item.item_type === 'status'" :prop="`items.${index}.actual_value`">
            <u-radio-group v-model="formData.items[index].actual_value">
              <u-radio
                v-for="option in getOptions(item.options)"
                :key="option"
                :name="option"
                :label="option"
              />
            </u-radio-group>
          </u-form-item>

          <!-- 数值型 -->
          <u-form-item v-else-if="item.item_type === 'numeric'" :prop="`items.${index}.actual_value`">
            <u-input
              v-model="formData.items[index].actual_value"
              type="number"
              :placeholder="`请输入数值 (${item.min_value} ~ ${item.max_value} ${item.unit})`"
              :border="true"
            />
            <view class="input-tip">
              正常范围: {{ item.min_value }} ~ {{ item.max_value }} {{ item.unit }}
            </view>
          </u-form-item>

          <!-- 文本型 -->
          <u-form-item v-else :prop="`items.${index}.actual_value`">
            <u-input
              v-model="formData.items[index].actual_value"
              type="textarea"
              placeholder="请输入内容"
              :border="true"
              maxlength="200"
              :show-word-limit="true"
            />
          </u-form-item>

          <!-- 异常说明 -->
          <view class="abnormal-remark" v-if="isAbnormal(item, index)">
            <u-input
              v-model="formData.items[index].abnormal_remark"
              type="textarea"
              placeholder="请填写异常说明"
              :border="true"
              maxlength="200"
            />
          </view>
        </view>
      </u-form>

      <!-- 图片上传 -->
      <view class="upload-section">
        <view class="section-title">图片附件（可选）</view>
        <u-upload
          :fileList="imageList"
          @afterRead="handleImageUpload"
          @delete="handleImageDelete"
          :maxCount="9"
          multiple
          :previewFullImage="true"
        />
      </view>

      <!-- 视频上传 -->
      <view class="upload-section">
        <view class="section-title">视频附件（可选）</view>
        <u-upload
          :fileList="videoList"
          @afterRead="handleVideoUpload"
          @delete="handleVideoDelete"
          :maxCount="3"
          accept="video"
        />
      </view>

      <!-- 备注 -->
      <view class="remark-section">
        <view class="section-title">备注</view>
        <u-input
          v-model="formData.remark"
          type="textarea"
          placeholder="请输入备注（可选）"
          :border="true"
          maxlength="500"
          :show-word-limit="true"
        />
      </view>

      <!-- 提交按钮 -->
      <view class="submit-section">
        <u-button type="primary" size="large" @click="handleSubmit" :loading="submitting">
          提交巡检记录
        </u-button>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref, reactive, computed, onMounted } from 'vue';
import { onLoad } from '@dcloudio/uni-app';
import { nfcHelper } from '@/utils/nfc';
import { sqliteHelper } from '@/utils/sqlite';
import { fileHelper } from '@/utils/file';
import type { InspectionPoint, InspectionItem } from '@/types/models';

const formRef = ref();
const submitting = ref(false);
const nfcVerified = ref(false);

const currentPoint = ref<InspectionPoint>({} as InspectionPoint);
const inspectionItems = ref<InspectionItem[]>([]);
const scannedNfcUid = ref('');

const imageList = ref<any[]>([]);
const videoList = ref<any[]>([]);

const formData = reactive({
  items: [] as any[],
  remark: ''
});

const formRules = {};

// 解析选项
const getOptions = (options: string) => {
  return options.split(',').filter(v => v.trim());
};

// 判断是否异常
const isAbnormal = (item: InspectionItem, index: number) => {
  const actualValue = formData.items[index]?.actual_value;

  if (!actualValue) return false;

  if (item.item_type === 'status') {
    // 状态型：包含"异常"关键字
    return actualValue.includes('异常');
  } else if (item.item_type === 'numeric') {
    // 数值型：超出范围
    const value = Number(actualValue);
    return value < item.min_value! || value > item.max_value!;
  }

  return false;
};

// NFC扫描
const handleScanNFC = async () => {
  try {
    const uid = await nfcHelper.scan();

    // 验证UID
    if (uid !== currentPoint.value.nfc_uid) {
      uni.showToast({ title: 'NFC卡片不匹配，请确认点位', icon: 'none' });
      return;
    }

    scannedNfcUid.value = uid;
    nfcVerified.value = true;
    uni.showToast({ title: 'NFC验证成功', icon: 'success' });
  } catch (error: any) {
    uni.showToast({ title: error.message || 'NFC扫描失败', icon: 'none' });
  }
};

// 图片上传
const handleImageUpload = async (file: any) => {
  try {
    // 压缩图片
    const compressedPath = await fileHelper.compressImage(file.file.path);

    imageList.value.push({
      url: compressedPath,
      path: compressedPath
    });
  } catch (error: any) {
    uni.showToast({ title: '图片上传失败', icon: 'none' });
  }
};

// 图片删除
const handleImageDelete = (event: any) => {
  imageList.value.splice(event.index, 1);
};

// 视频上传
const handleVideoUpload = async (file: any) => {
  try {
    // 压缩视频（可选）
    const compressedPath = await fileHelper.compressVideo(file.file.path);

    videoList.value.push({
      url: compressedPath,
      path: compressedPath
    });
  } catch (error: any) {
    uni.showToast({ title: '视频上传失败', icon: 'none' });
  }
};

// 视频删除
const handleVideoDelete = (event: any) => {
  videoList.value.splice(event.index, 1);
};

// 提交巡检记录
const handleSubmit = async () => {
  try {
    await formRef.value.validate();

    submitting.value = true;

    // 构建巡检记录
    const record = {
      task_id: currentTaskId.value,
      point_id: currentPoint.value.point_id,
      inspector_id: userInfo.user_id,
      nfc_uid: scannedNfcUid.value,
      inspection_time: new Date().toISOString(),
      image_urls: imageList.value.map(img => img.path).join(','),
      video_urls: videoList.value.map(video => video.path).join(','),
      remark: formData.remark,
      sync_status: 0, // 未同步
      create_time: new Date().toISOString()
    };

    // 保存巡检记录到本地SQLite
    const recordId = await sqliteHelper.insert('inspection_record', record);

    // 保存巡查项目结果
    for (let i = 0; i < inspectionItems.value.length; i++) {
      const item = inspectionItems.value[i];
      const itemData = formData.items[i];

      const result = {
        record_id: recordId,
        item_id: item.item_id,
        item_name: item.item_name,
        item_type: item.item_type,
        actual_value: itemData.actual_value || '',
        is_abnormal: isAbnormal(item, i) ? 1 : 0,
        abnormal_remark: itemData.abnormal_remark || '',
        create_time: new Date().toISOString()
      };

      await sqliteHelper.insert('inspection_item_result', result);
    }

    // 更新任务状态为执行中
    await sqliteHelper.update(
      'inspection_task',
      { task_status: 1 },
      { task_id: currentTaskId.value }
    );

    uni.showToast({ title: '提交成功', icon: 'success' });

    // 返回上一页
    setTimeout(() => {
      uni.navigateBack();
    }, 1000);
  } catch (error: any) {
    uni.showToast({ title: error.message || '提交失败', icon: 'none' });
  } finally {
    submitting.value = false;
  }
};

const currentTaskId = ref<number>();
const currentPointId = ref<number>();
const userInfo = reactive({ user_id: 0 });

onLoad(async (options: any) => {
  currentPointId.value = Number(options.pointId);
  scannedNfcUid.value = options.nfcUid || '';

  // 如果已经扫描了NFC，直接验证
  if (scannedNfcUid.value) {
    nfcVerified.value = true;
  }

  // 加载点位信息
  const point = await sqliteHelper.findOne<InspectionPoint>(
    'inspection_point',
    { point_id: currentPointId.value }
  );
  currentPoint.value = point;

  // 加载巡查项目
  const items = await sqliteHelper.query<InspectionItem>(
    'inspection_item',
    { point_id: currentPointId.value },
    { orderBy: 'order_num ASC' }
  );
  inspectionItems.value = items;

  // 初始化表单数据
  formData.items = items.map(() => ({
    actual_value: '',
    abnormal_remark: ''
  }));

  // 获取用户信息
  const user = storage.getUserInfo();
  Object.assign(userInfo, user);
});
</script>

<style scoped lang="scss">
.execute-container {
  min-height: 100vh;
  background: #f5f7fa;
  padding: 20rpx;
}

.point-info {
  background: #fff;
  border-radius: 20rpx;
  padding: 30rpx;
  margin-bottom: 20rpx;

  .point-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20rpx;

    .point-name {
      font-size: 32rpx;
      font-weight: bold;
    }
  }

  .point-location {
    font-size: 24rpx;
    color: #909399;
  }
}

.nfc-scan {
  background: #fff;
  border-radius: 20rpx;
  padding: 60rpx 30rpx;
  text-align: center;

  .tip {
    margin-top: 20rpx;
    font-size: 24rpx;
    color: #909399;
  }
}

.inspection-form {
  background: #fff;
  border-radius: 20rpx;
  padding: 30rpx;
  margin-bottom: 20rpx;

  .form-title {
    font-size: 32rpx;
    font-weight: bold;
    margin-bottom: 30rpx;
  }

  .form-item-wrapper {
    margin-bottom: 30rpx;
    padding-bottom: 30rpx;
    border-bottom: 1rpx solid #ebeef5;

    &:last-child {
      border-bottom: none;
    }

    .item-header {
      display: flex;
      align-items: center;
      margin-bottom: 20rpx;

      .item-name {
        font-size: 28rpx;
        font-weight: 500;
        margin-right: 10rpx;
      }
    }

    .input-tip {
      font-size: 24rpx;
      color: #909399;
      margin-top: 10rpx;
    }

    .abnormal-remark {
      margin-top: 20rpx;
      padding: 20rpx;
      background: #fef0f0;
      border-radius: 10rpx;
    }
  }
}

.upload-section,
.remark-section {
  background: #fff;
  border-radius: 20rpx;
  padding: 30rpx;
  margin-bottom: 20rpx;

  .section-title {
    font-size: 28rpx;
    font-weight: 500;
    margin-bottom: 20rpx;
  }
}

.submit-section {
  padding: 20rpx;
}
</style>
```

---

## 4. 巡检执行页面（核心）⭐️ 更新

**文件路径**: `pages/inspection/execute.vue`

**功能描述**:
- **双模式验证**: NFC扫描 + 二维码扫描 ⭐️ 新增
- NFC功能检测和模式切换
- 显示点位信息和巡查项目列表
- 动态表单（状态型、数值型、文本型）
- 拍照上传、视频上传（本地压缩）
- 提交巡检记录（本地SQLite存储）
- 离线优先设计

**关键代码**:

```vue
<template>
  <view class="execute-container">
    <!-- 点位信息 -->
    <view class="point-info">
      <view class="point-header">
        <view class="point-name">{{ currentPoint.point_name }}</view>
        <u-tag
          :text="verificationMode === 'NFC' ? (nfcVerified ? 'NFC已验证' : '未验证') : (qrCodeVerified ? '二维码已验证' : '未验证')"
          :type="(verificationMode === 'NFC' ? nfcVerified : qrCodeVerified) ? 'success' : 'error'"
        />
      </view>
      <view class="point-location">{{ currentPoint.location }}</view>
      <view class="verification-mode">
        <text>当前验证方式: </text>
        <u-tag :text="verificationMode === 'NFC' ? 'NFC扫描' : '二维码扫描'" type="primary" size="mini" />
        <u-button
          v-if="nfcAvailable && verificationMode === 'QRCODE'"
          size="mini"
          type="warning"
          @click="switchVerificationMode('NFC')"
          class="ml-2"
        >
          切换到NFC
        </u-button>
        <u-button
          v-if="verificationMode === 'NFC'"
          size="mini"
          type="warning"
          @click="switchVerificationMode('QRCODE')"
          class="ml-2"
        >
          切换到二维码
        </u-button>
      </view>
    </view>

    <!-- NFC扫描 ⭐️ 原有功能 -->
    <view class="nfc-scan" v-if="verificationMode === 'NFC' && !nfcVerified">
      <u-button type="primary" size="large" @click="handleScanNFC">
        <u-icon name="scan" size="40" />
        <text>扫描NFC卡片</text>
      </u-button>
      <view class="tip">请将手机靠近NFC卡片进行扫描</view>
    </view>

    <!-- 二维码扫描 ⭐️ 新增功能 -->
    <view class="qrcode-scan" v-if="verificationMode === 'QRCODE' && !qrCodeVerified">
      <u-button type="primary" size="large" @click="handleScanQRCode">
        <u-icon name="scan" size="40" />
        <text>扫描点位二维码</text>
      </u-button>
      <view class="tip">请使用相机扫描点位上的二维码</view>
    </view>

    <!-- 巡查项目表单 -->
    <view class="inspection-form" v-if="nfcVerified || qrCodeVerified">
      <!-- 原有表单内容保持不变... -->
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref, reactive, computed, onMounted } from 'vue';
import { onLoad } from '@dcloudio/uni-app';
import { nfcHelper } from '@/utils/nfc';
import { qrcodeHelper } from '@/utils/qrcode'; // ⭐️ 新增
import { sqliteHelper } from '@/utils/sqlite';
import { fileHelper } from '@/utils/file';
import { storage } from '@/utils/storage';
import type { InspectionPoint, InspectionItem } from '@/types/models';

const formRef = ref();
const submitting = ref(false);

// ⭐️ 新增:验证模式相关
const verificationMode = ref<'NFC' | 'QRCODE'>('NFC'); // 默认NFC模式
const nfcVerified = ref(false);
const qrCodeVerified = ref(false);
const nfcAvailable = ref(true); // NFC是否可用

const currentPoint = ref<InspectionPoint>({} as InspectionPoint);
const inspectionItems = ref<InspectionItem[]>([]);
const scannedNfcUid = ref('');
const scannedQRCodeContent = ref(''); // ⭐️ 新增:二维码扫描内容

const imageList = ref<any[]>([]);
const videoList = ref<any[]>([]);

const formData = reactive({
  items: [] as any[],
  remark: ''
});

const formRules = {};

// ⭐️ 新增:检查NFC功能
const checkNFCAvailability = async () => {
  try {
    await nfcHelper.init();
    nfcAvailable.value = true;

    // 从SharedPreferences读取上次使用的模式
    const savedMode = storage.getScanMode();
    if (savedMode) {
      verificationMode.value = savedMode;
    }
  } catch (error: any) {
    nfcAvailable.value = false;

    // 如果NFC不可用,自动切换到二维码模式
    if (error.message.includes('不支持NFC') || error.message.includes('请先开启NFC')) {
      uni.showModal({
        title: 'NFC功能提示',
        content: error.message + '\n\n将使用二维码扫描方式进行点位验证。',
        showCancel: false,
        success: () => {
          switchVerificationMode('QRCODE');
        }
      });
    }
  }
};

// ⭐️ 新增:切换验证模式
const switchVerificationMode = (mode: 'NFC' | 'QRCODE') => {
  verificationMode.value = mode;

  // 保存到SharedPreferences
  storage.setScanMode(mode);

  // 重置验证状态
  nfcVerified.value = false;
  qrCodeVerified.value = false;
  scannedNfcUid.value = '';
  scannedQRCodeContent.value = '';

  uni.showToast({
    title: `已切换到${mode === 'NFC' ? 'NFC' : '二维码'}扫描模式`,
    icon: 'success'
  });
};

// NFC扫描 (原有逻辑)
const handleScanNFC = async () => {
  try {
    const uid = await nfcHelper.scan();

    // 验证UID
    if (uid !== currentPoint.value.nfc_uid) {
      uni.showToast({ title: 'NFC卡片不匹配,请确认点位', icon: 'none' });
      return;
    }

    scannedNfcUid.value = uid;
    nfcVerified.value = true;
    uni.showToast({ title: 'NFC验证成功', icon: 'success' });
  } catch (error: any) {
    uni.showToast({ title: error.message || 'NFC扫描失败', icon: 'none' });
  }
};

// ⭐️ 新增:二维码扫描
const handleScanQRCode = async () => {
  try {
    // 调用二维码扫描
    const qrcodeContent = await qrcodeHelper.scan();

    // 解析二维码内容
    const qrData = JSON.parse(qrcodeContent);

    // 验证二维码类型
    if (qrData.type !== 'inspection_point') {
      uni.showToast({ title: '二维码类型错误,请扫描点位二维码', icon: 'none' });
      return;
    }

    // 验证点位ID
    if (qrData.pointId !== currentPoint.value.point_id) {
      uni.showToast({ title: '二维码点位不匹配,请确认点位', icon: 'none' });
      return;
    }

    // 验证校验和
    const isValid = await qrcodeHelper.verifyChecksum(
      qrData.pointId,
      qrData.pointCode,
      qrData.checksum
    );

    if (!isValid) {
      uni.showToast({ title: '二维码已被篡改或无效', icon: 'none' });
      return;
    }

    scannedQRCodeContent.value = qrcodeContent;
    qrCodeVerified.value = true;
    uni.showToast({ title: '二维码验证成功', icon: 'success' });

  } catch (error: any) {
    uni.showToast({ title: error.message || '二维码扫描失败', icon: 'none' });
  }
};

// 提交巡检记录 (更新)
const handleSubmit = async () => {
  try {
    await formRef.value.validate();

    submitting.value = true;

    // ⭐️ 更新:构建巡检记录,包含验证方式
    const record = {
      task_id: currentTaskId.value,
      point_id: currentPoint.value.point_id,
      inspector_id: userInfo.user_id,
      verification_method: verificationMode.value, // ⭐️ 新增字段
      nfc_uid: verificationMode.value === 'NFC' ? scannedNfcUid.value : null, // ⭐️ 可选
      qrcode_content: verificationMode.value === 'QRCODE' ? scannedQRCodeContent.value : null, // ⭐️ 新增字段
      inspection_time: new Date().toISOString(),
      image_urls: imageList.value.map(img => img.path).join(','),
      video_urls: videoList.value.map(video => video.path).join(','),
      remark: formData.remark,
      sync_status: 0, // 未同步
      create_time: new Date().toISOString()
    };

    // 保存巡检记录到本地SQLite
    const recordId = await sqliteHelper.insert('inspection_record', record);

    // 保存巡查项目结果
    for (let i = 0; i < inspectionItems.value.length; i++) {
      const item = inspectionItems.value[i];
      const itemData = formData.items[i];

      const result = {
        record_id: recordId,
        item_id: item.item_id,
        item_name: item.item_name,
        item_type: item.item_type,
        actual_value: itemData.actual_value || '',
        is_abnormal: isAbnormal(item, i) ? 1 : 0,
        abnormal_remark: itemData.abnormal_remark || '',
        create_time: new Date().toISOString()
      };

      await sqliteHelper.insert('inspection_item_result', result);
    }

    // 更新任务状态为执行中
    await sqliteHelper.update(
      'inspection_task',
      { task_status: 1 },
      { task_id: currentTaskId.value }
    );

    uni.showToast({ title: '提交成功', icon: 'success' });

    // 返回上一页
    setTimeout(() => {
      uni.navigateBack();
    }, 1000);
  } catch (error: any) {
    uni.showToast({ title: error.message || '提交失败', icon: 'none' });
  } finally {
    submitting.value = false;
  }
};

const currentTaskId = ref<number>();
const currentPointId = ref<number>();
const userInfo = reactive({ user_id: 0 });

onLoad(async (options: any) => {
  currentPointId.value = Number(options.pointId);
  scannedNfcUid.value = options.nfcUid || '';

  // 如果已经扫描了NFC,直接验证
  if (scannedNfcUid.value) {
    verificationMode.value = 'NFC';
    nfcVerified.value = true;
  }

  // 加载点位信息
  const point = await sqliteHelper.findOne<InspectionPoint>(
    'inspection_point',
    { point_id: currentPointId.value }
  );
  currentPoint.value = point;

  // 加载巡查项目
  const items = await sqliteHelper.query<InspectionItem>(
    'inspection_item',
    { point_id: currentPointId.value },
    { orderBy: 'order_num ASC' }
  );
  inspectionItems.value = items;

  // 初始化表单数据
  formData.items = items.map(() => ({
    actual_value: '',
    abnormal_remark: ''
  }));

  // 获取用户信息
  const user = storage.getUserInfo();
  Object.assign(userInfo, user);

  // ⭐️ 检查NFC可用性
  await checkNFCAvailability();
});
</script>

<style scoped lang="scss">
.execute-container {
  min-height: 100vh;
  background: #f5f7fa;
  padding: 20rpx;
}

.point-info {
  background: #fff;
  border-radius: 20rpx;
  padding: 30rpx;
  margin-bottom: 20rpx;

  .point-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20rpx;

    .point-name {
      font-size: 32rpx;
      font-weight: bold;
    }
  }

  .point-location {
    font-size: 24rpx;
    color: #909399;
    margin-bottom: 20rpx;
  }

  .verification-mode {
    display: flex;
    align-items: center;
    font-size: 24rpx;
    color: #606266;
    padding-top: 20rpx;
    border-top: 1rpx solid #ebeef5;

    .ml-2 {
      margin-left: 20rpx;
    }
  }
}

.nfc-scan,
.qrcode-scan {
  background: #fff;
  border-radius: 20rpx;
  padding: 60rpx 30rpx;
  text-align: center;

  .tip {
    margin-top: 20rpx;
    font-size: 24rpx;
    color: #909399;
  }
}

.inspection-form {
  background: #fff;
  border-radius: 20rpx;
  padding: 30rpx;
  margin-bottom: 20rpx;

  .form-title {
    font-size: 32rpx;
    font-weight: bold;
    margin-bottom: 30rpx;
  }

  .form-item-wrapper {
    margin-bottom: 30rpx;
    padding-bottom: 30rpx;
    border-bottom: 1rpx solid #ebeef5;

    &:last-child {
      border-bottom: none;
    }

    .item-header {
      display: flex;
      align-items: center;
      margin-bottom: 20rpx;

      .item-name {
        font-size: 28rpx;
        font-weight: 500;
        margin-right: 10rpx;
      }
    }

    .input-tip {
      font-size: 24rpx;
      color: #909399;
      margin-top: 10rpx;
    }

    .abnormal-remark {
      margin-top: 20rpx;
      padding: 20rpx;
      background: #fef0f0;
      border-radius: 10rpx;
    }
  }
}

.upload-section,
.remark-section {
  background: #fff;
  border-radius: 20rpx;
  padding: 30rpx;
  margin-bottom: 20rpx;

  .section-title {
    font-size: 28rpx;
    font-weight: 500;
    margin-bottom: 20rpx;
  }
}

.submit-section {
  padding: 20rpx;
}
</style>
```

---

## 5. 二维码扫描组件 ⭐️ 新增

**文件路径**: `components/QRCodeScanner/index.vue`

**功能描述**:
- 封装二维码扫描逻辑
- 错误处理（权限问题、扫描失败）
- 提供扫描事件

**关键代码**:

```vue
<template>
  <view class="qrcode-scanner">
    <u-button
      type="primary"
      :loading="scanning"
      @click="handleScan"
      :custom-style="customStyle"
    >
      <u-icon name="scan" size="40" v-if="!scanning" />
      <text>{{ scanning ? '扫描中...' : buttonText }}</text>
    </u-button>
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { qrcodeHelper } from '@/utils/qrcode';

interface Props {
  buttonText?: string;
  customStyle?: Record<string, string>;
}

const props = withDefaults(defineProps<Props>(), {
  buttonText: '扫描二维码',
  customStyle: () => ({})
});

const emit = defineEmits<{
  scan: [content: string];
  error: [error: Error];
}>();

const scanning = ref(false);

const handleScan = async () => {
  scanning.value = true;

  try {
    const content = await qrcodeHelper.scan();
    emit('scan', content);
  } catch (error: any) {
    emit('error', error);
    uni.showToast({ title: error.message || '二维码扫描失败', icon: 'none' });
  } finally {
    scanning.value = false;
  }
};
</script>
```

---

## 6. NFC扫描组件 (原有)

**文件路径**: `components/NfcScanner/index.vue`

**功能描述**:
- 封装NFC扫描逻辑
- 错误处理（设备不支持、未开启NFC）
- 提供扫描事件

**关键代码**:

```vue
<template>
  <view class="nfc-scanner">
    <u-button
      type="primary"
      :loading="scanning"
      @click="handleScan"
      :custom-style="customStyle"
    >
      <u-icon name="scan" size="40" v-if="!scanning" />
      <text>{{ scanning ? '扫描中...' : buttonText }}</text>
    </u-button>
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { nfcHelper } from '@/utils/nfc';

interface Props {
  buttonText?: string;
  customStyle?: Record<string, string>;
}

const props = withDefaults(defineProps<Props>(), {
  buttonText: '扫描NFC',
  customStyle: () => ({})
});

const emit = defineEmits<{
  scan: [uid: string];
  error: [error: Error];
}>();

const scanning = ref(false);

const handleScan = async () => {
  scanning.value = true;

  try {
    const uid = await nfcHelper.scan();
    emit('scan', uid);
  } catch (error: any) {
    emit('error', error);
    uni.showToast({ title: error.message || 'NFC扫描失败', icon: 'none' });
  } finally {
    scanning.value = false;
  }
};
</script>
```

---

## 6. 离线同步组件

**文件路径**: `components/OfflineSync/index.vue`

**功能描述**:
- 显示待同步记录数量
- 手动触发同步
- 自动同步（网络恢复后）
- 同步进度显示

**关键代码**:

```vue
<template>
  <view class="offline-sync">
    <view class="sync-header" @click="toggleExpanded">
      <view class="sync-info">
        <u-icon name="cloud-upload" size="36" color="#1989fa" />
        <text class="sync-text">待上传记录: {{ pendingCount }}</text>
      </view>
      <u-icon :name="expanded ? 'arrow-up' : 'arrow-down'" size="30" />
    </view>

    <view class="sync-body" v-if="expanded">
      <view class="sync-status">
        <text>网络状态: </text>
        <u-tag :text="isOnline ? '在线' : '离线'" :type="isOnline ? 'success' : 'error'" />
      </view>

      <view class="sync-progress" v-if="syncing">
        <u-line-progress :percentage="syncProgress" :show-percent="true" />
        <text class="progress-text">
          {{ syncedCount }} / {{ totalCount }}
        </text>
      </view>

      <u-button
        type="primary"
        size="small"
        :loading="syncing"
        :disabled="!isOnline || pendingCount === 0"
        @click="handleSync"
      >
        {{ syncing ? '同步中...' : '立即同步' }}
      </u-button>

      <view class="last-sync-time" v-if="lastSyncTime">
        上次同步: {{ formatTime(lastSyncTime) }}
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { syncHelper } from '@/utils/sync';
import { sqliteHelper } from '@/utils/sqlite';
import { storage } from '@/utils/storage';

const expanded = ref(false);
const syncing = ref(false);
const isOnline = ref(true);
const pendingCount = ref(0);
const syncedCount = ref(0);
const totalCount = ref(0);
const lastSyncTime = ref('');

const syncProgress = computed(() => {
  return totalCount.value > 0
    ? Math.round((syncedCount.value / totalCount.value) * 100)
    : 0;
});

let networkListener: any = null;

// 加载待同步数量
const loadPendingCount = async () => {
  const count = await sqliteHelper.count('inspection_record', { sync_status: 0 });
  pendingCount.value = count;
};

// 检查网络状态
const checkNetworkStatus = () => {
  uni.getNetworkType({
    success: (res) => {
      isOnline.value = res.networkType !== 'none';
    }
  });
};

// 监听网络状态变化
const listenNetworkChange = () => {
  networkListener = uni.onNetworkStatusChange((res) => {
    const wasOffline = !isOnline.value;
    isOnline.value = res.isConnected;

    // 网络恢复后自动同步
    if (wasOffline && isOnline.value && pendingCount.value > 0) {
      handleAutoSync();
    }
  });
};

// 自动同步
const handleAutoSync = async () => {
  if (syncing.value) return;

  uni.showToast({ title: '网络已恢复，开始自动同步...', icon: 'none', duration: 1500 });

  setTimeout(() => {
    handleSync();
  }, 1500);
};

// 手动同步
const handleSync = async () => {
  if (!isOnline.value) {
    uni.showToast({ title: '请连接网络后再同步', icon: 'none' });
    return;
  }

  if (pendingCount.value === 0) {
    uni.showToast({ title: '暂无待同步数据', icon: 'none' });
    return;
  }

  syncing.value = true;
  syncedCount.value = 0;
  totalCount.value = pendingCount.value;

  try {
    // 查询所有待同步记录
    const records = await sqliteHelper.query('inspection_record', { sync_status: 0 });

    for (let i = 0; i < records.length; i++) {
      const record = records[i];

      try {
        // 上传单条记录
        await syncHelper.uploadRecord(record);

        // 更新同步状态
        await sqliteHelper.update(
          'inspection_record',
          { sync_status: 1 },
          { record_id: record.record_id }
        );

        syncedCount.value++;
      } catch (error) {
        console.error('记录上传失败:', record.record_id, error);
      }
    }

    lastSyncTime.value = new Date().toISOString();
    storage.setLastSyncTime(lastSyncTime.value);

    uni.showToast({
      title: `成功上传 ${syncedCount.value} 条记录`,
      icon: 'success'
    });

    // 重新加载待同步数量
    await loadPendingCount();
  } catch (error: any) {
    uni.showToast({ title: error.message || '同步失败', icon: 'none' });
  } finally {
    syncing.value = false;
  }
};

// 格式化时间
const formatTime = (isoString: string) => {
  const date = new Date(isoString);
  return `${date.getMonth() + 1}月${date.getDate()}日 ${date.getHours()}:${String(date.getMinutes()).padStart(2, '0')}`;
};

// 展开/收起
const toggleExpanded = () => {
  expanded.value = !expanded.value;
};

onMounted(() => {
  loadPendingCount();
  checkNetworkStatus();
  listenNetworkChange();
  lastSyncTime.value = storage.getLastSyncTime() || '';
});

onUnmounted(() => {
  if (networkListener) {
    uni.offNetworkStatusChange(networkListener);
  }
});
</script>

<style scoped lang="scss">
.offline-sync {
  background: #fff;
  border-radius: 20rpx;
  padding: 30rpx;
  margin-bottom: 20rpx;
}

.sync-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;

  .sync-info {
    display: flex;
    align-items: center;

    .sync-text {
      margin-left: 10rpx;
      font-size: 28rpx;
    }
  }
}

.sync-body {
  margin-top: 30rpx;

  .sync-status {
    display: flex;
    align-items: center;
    margin-bottom: 20rpx;
    font-size: 24rpx;
  }

  .sync-progress {
    margin-bottom: 20rpx;

    .progress-text {
      font-size: 24rpx;
      color: #909399;
      margin-top: 10rpx;
      display: block;
    }
  }

  .last-sync-time {
    margin-top: 20rpx;
    font-size: 24rpx;
    color: #909399;
    text-align: center;
  }
}
</style>
```

---

## 7. 工具类

### 7.1 二维码工具 ⭐️ 新增

**文件路径**: `utils/qrcode.ts`

```typescript
import CryptoJS from 'crypto-js';

/**
 * 二维码工具类
 */
class QRCodeHelper {
  private static readonly SECRET_KEY = 'YOUR_SECRET_KEY_HERE'; // 与后端保持一致

  /**
   * 扫描二维码
   * @returns 二维码内容(JSON字符串)
   */
  async scan(): Promise<string> {
    return new Promise((resolve, reject) => {
      // #ifdef APP-PLUS
      // uni-app原生二维码扫描
      uni.scanCode({
        scanType: ['qrCode'], // 只扫描二维码
        success: (res) => {
          if (res.scanType === 'QR_CODE') {
            resolve(res.result);
          } else {
            reject(new Error('请扫描二维码'));
          }
        },
        fail: (error) => {
          reject(new Error('二维码扫描失败'));
        }
      });
      // #endif

      // #ifdef H5
      // H5环境可以使用第三方插件(如ZXing)
      reject(new Error('H5环境暂不支持二维码扫描'));
      // #endif
    });
  }

  /**
   * 解析二维码内容
   * @param content 二维码JSON字符串
   * @returns 解析后的对象
   */
  parse(content: string): QRCodeData {
    try {
      const data = JSON.parse(content);
      return data as QRCodeData;
    } catch (error) {
      throw new Error('二维码格式错误');
    }
  }

  /**
   * 生成校验和
   * @param pointId 点位ID
   * @param pointCode 点位编号
   * @returns 校验和(MD5前8位)
   */
  generateChecksum(pointId: number, pointCode: string): string {
    const raw = `${pointId}_${pointCode}_${QRCodeHelper.SECRET_KEY}`;
    const md5 = CryptoJS.MD5(raw).toString();
    return md5.substring(0, 8);
  }

  /**
   * 验证校验和
   * @param pointId 点位ID
   * @param pointCode 点位编号
   * @param checksum 二维码中的校验和
   * @returns 验证结果(true=有效,false=无效)
   */
  verifyChecksum(pointId: number, pointCode: string, checksum: string): boolean {
    const expectedChecksum = this.generateChecksum(pointId, pointCode);
    return expectedChecksum === checksum;
  }

  /**
   * 验证二维码完整性
   * @param content 二维码JSON字符串
   * @returns 验证结果(true=有效,false=无效)
   */
  verify(content: string): boolean {
    try {
      const data = this.parse(content);

      // 验证类型
      if (data.type !== 'inspection_point') {
        return false;
      }

      // 验证必填字段
      if (!data.pointId || !data.pointCode || !data.checksum) {
        return false;
      }

      // 验证校验和
      return this.verifyChecksum(data.pointId, data.pointCode, data.checksum);

    } catch (error) {
      return false;
    }
  }
}

/**
 * 二维码数据格式
 */
interface QRCodeData {
  type: 'inspection_point';
  pointId: number;
  pointCode: string;
  checksum: string;
}

export const qrcodeHelper = new QRCodeHelper();
export type { QRCodeData };
```

---

### 7.2 NFC工具 (原有)

**文件路径**: `utils/nfc.ts`

```typescript
/**
 * NFC工具类
 */
class NfcHelper {
  private nfcAdapter: any = null;

  /**
   * 初始化NFC适配器
   */
  async init() {
    // #ifdef APP-PLUS
    const nfc = (uni as any).requireNativePlugin('NFC-Plugin');

    if (!nfc) {
      throw new Error('设备不支持NFC功能');
    }

    // 检查NFC是否开启
    const isEnabled = await nfc.isEnabled();
    if (!isEnabled) {
      throw new Error('请先开启NFC功能');
    }

    this.nfcAdapter = nfc;
    // #endif

    // #ifdef H5
    if (!('NDEFReader' in window)) {
      throw new Error('浏览器不支持NFC功能');
    }
    // #endif
  }

  /**
   * 扫描NFC卡片
   * @returns NFC UID
   */
  async scan(): Promise<string> {
    await this.init();

    return new Promise((resolve, reject) => {
      // #ifdef APP-PLUS
      this.nfcAdapter.scan({
        success: (res: any) => {
          const uid = res.uid || res.id;
          resolve(uid);
        },
        fail: (error: any) => {
          reject(new Error(error.message || 'NFC扫描失败'));
        }
      });
      // #endif

      // #ifdef H5
      const reader = new (window as any).NDEFReader();

      reader.scan().then(() => {
        reader.addEventListener('reading', ({ serialNumber }: any) => {
          resolve(serialNumber);
        });
      }).catch((error: any) => {
        reject(new Error('NFC扫描失败'));
      });
      // #endif
    });
  }

  /**
   * 写入NFC卡片（可选功能）
   */
  async write(data: string): Promise<void> {
    await this.init();

    return new Promise((resolve, reject) => {
      // #ifdef APP-PLUS
      this.nfcAdapter.write({
        data,
        success: () => {
          resolve();
        },
        fail: (error: any) => {
          reject(new Error(error.message || 'NFC写入失败'));
        }
      });
      // #endif
    });
  }
}

export const nfcHelper = new NfcHelper();
```

### 7.2 SQLite工具

**文件路径**: `utils/sqlite.ts`

```typescript
/**
 * SQLite工具类
 */
class SqliteHelper {
  private db: any = null;

  /**
   * 初始化数据库
   */
  async init() {
    if (this.db) return;

    // #ifdef APP-PLUS
    this.db = (plus as any).sqlite.openDatabase({
      name: 'inspection.db',
      path: '_doc/inspection.db'
    });

    // 创建表
    await this.createTables();
    // #endif
  }

  /**
   * 创建数据库表
   */
  private async createTables() {
    const tables = [
      // 用户表
      `CREATE TABLE IF NOT EXISTS user (
        user_id INTEGER PRIMARY KEY,
        username TEXT,
        real_name TEXT,
        dept_id INTEGER,
        dept_name TEXT,
        phone TEXT
      )`,

      // 任务表
      `CREATE TABLE IF NOT EXISTS inspection_task (
        task_id INTEGER PRIMARY KEY,
        cycle_id INTEGER,
        route_id INTEGER,
        route_name TEXT,
        task_date TEXT,
        slot_id INTEGER,
        time_slot TEXT,
        assigned_inspector_id INTEGER,
        assigned_inspector_name TEXT,
        task_status INTEGER,
        point_count INTEGER,
        completed_count INTEGER DEFAULT 0,
        create_time TEXT
      )`,

      // 路线表
      `CREATE TABLE IF NOT EXISTS inspection_route (
        route_id INTEGER PRIMARY KEY,
        route_name TEXT,
        route_code TEXT,
        dept_id INTEGER,
        period_id INTEGER,
        cycle_id INTEGER,
        points TEXT
      )`,

      // 点位表
      `CREATE TABLE IF NOT EXISTS inspection_point (
        point_id INTEGER PRIMARY KEY,
        point_name TEXT,
        point_code TEXT,
        nfc_uid TEXT,
        location TEXT,
        dept_id INTEGER
      )`,

      // 巡查项目表
      `CREATE TABLE IF NOT EXISTS inspection_item (
        item_id INTEGER PRIMARY KEY,
        point_id INTEGER,
        item_name TEXT,
        item_type TEXT,
        min_value REAL,
        max_value REAL,
        unit TEXT,
        options TEXT,
        required INTEGER,
        order_num INTEGER
      )`,

      // 巡检记录表
      `CREATE TABLE IF NOT EXISTS inspection_record (
        record_id INTEGER PRIMARY KEY AUTOINCREMENT,
        task_id INTEGER,
        point_id INTEGER,
        inspector_id INTEGER,
        nfc_uid TEXT,
        inspection_time TEXT,
        image_urls TEXT,
        video_urls TEXT,
        remark TEXT,
        sync_status INTEGER DEFAULT 0,
        create_time TEXT
      )`,

      // 巡查项目结果表
      `CREATE TABLE IF NOT EXISTS inspection_item_result (
        result_id INTEGER PRIMARY KEY AUTOINCREMENT,
        record_id INTEGER,
        item_id INTEGER,
        item_name TEXT,
        item_type TEXT,
        actual_value TEXT,
        is_abnormal INTEGER,
        abnormal_remark TEXT,
        create_time TEXT
      )`
    ];

    for (const sql of tables) {
      await this.executeSql(sql);
    }
  }

  /**
   * 执行SQL语句
   */
  async executeSql(sql: string, params: any[] = []): Promise<any> {
    await this.init();

    return new Promise((resolve, reject) => {
      this.db.executeSql({
        sql,
        args: params,
        success: (res: any) => {
          resolve(res);
        },
        fail: (error: any) => {
          reject(new Error(error.message || 'SQL执行失败'));
        }
      });
    });
  }

  /**
   * 查询数据
   */
  async query<T = any>(
    table: string,
    where: Record<string, any> = {},
    options: { limit?: number; offset?: number; orderBy?: string } = {}
  ): Promise<T[]> {
    const whereClauses: string[] = [];
    const params: any[] = [];

    Object.keys(where).forEach(key => {
      whereClauses.push(`${key} = ?`);
      params.push(where[key]);
    });

    let sql = `SELECT * FROM ${table}`;

    if (whereClauses.length > 0) {
      sql += ` WHERE ${whereClauses.join(' AND ')}`;
    }

    if (options.orderBy) {
      sql += ` ORDER BY ${options.orderBy}`;
    }

    if (options.limit) {
      sql += ` LIMIT ${options.limit}`;
    }

    if (options.offset) {
      sql += ` OFFSET ${options.offset}`;
    }

    const result = await this.executeSql(sql, params);
    return result.rows || [];
  }

  /**
   * 查询单条数据
   */
  async findOne<T = any>(table: string, where: Record<string, any>): Promise<T> {
    const results = await this.query<T>(table, where, { limit: 1 });
    return results[0];
  }

  /**
   * 插入数据
   */
  async insert(table: string, data: Record<string, any>): Promise<number> {
    const keys = Object.keys(data);
    const values = keys.map(k => data[k]);
    const placeholders = keys.map(() => '?').join(',');

    const sql = `INSERT INTO ${table} (${keys.join(',')}) VALUES (${placeholders})`;
    const result = await this.executeSql(sql, values);

    return result.insertId;
  }

  /**
   * 更新数据
   */
  async update(
    table: string,
    data: Record<string, any>,
    where: Record<string, any>
  ): Promise<void> {
    const setClauses: string[] = [];
    const params: any[] = [];

    Object.keys(data).forEach(key => {
      setClauses.push(`${key} = ?`);
      params.push(data[key]);
    });

    const whereClauses: string[] = [];
    Object.keys(where).forEach(key => {
      whereClauses.push(`${key} = ?`);
      params.push(where[key]);
    });

    const sql = `UPDATE ${table} SET ${setClauses.join(',')} WHERE ${whereClauses.join(' AND ')}`;
    await this.executeSql(sql, params);
  }

  /**
   * 删除数据
   */
  async delete(table: string, where: Record<string, any>): Promise<void> {
    const whereClauses: string[] = [];
    const params: any[] = [];

    Object.keys(where).forEach(key => {
      whereClauses.push(`${key} = ?`);
      params.push(where[key]);
    });

    const sql = `DELETE FROM ${table} WHERE ${whereClauses.join(' AND ')}`;
    await this.executeSql(sql, params);
  }

  /**
   * 统计数量
   */
  async count(table: string, where: Record<string, any> = {}): Promise<number> {
    const whereClauses: string[] = [];
    const params: any[] = [];

    Object.keys(where).forEach(key => {
      whereClauses.join(`${key} = ?`);
      params.push(where[key]);
    });

    let sql = `SELECT COUNT(*) as count FROM ${table}`;

    if (whereClauses.length > 0) {
      sql += ` WHERE ${whereClauses.join(' AND ')}`;
    }

    const result = await this.executeSql(sql, params);
    return result.rows[0]?.count || 0;
  }

  /**
   * 清空表
   */
  async truncate(table: string): Promise<void> {
    await this.executeSql(`DELETE FROM ${table}`);
  }
}

export const sqliteHelper = new SqliteHelper();
```

### 7.3 同步工具

**文件路径**: `utils/sync.ts`

```typescript
import { sqliteHelper } from './sqlite';
import { taskApi, recordApi, configApi } from '@/api';

/**
 * 数据同步工具类
 */
class SyncHelper {
  /**
   * 下载配置数据（路线、点位、巡查项目）
   */
  async downloadConfig(): Promise<void> {
    // 下载路线配置
    const { data: routes } = await configApi.downloadRoutes();

    // 清空旧数据
    await sqliteHelper.truncate('inspection_route');
    await sqliteHelper.truncate('inspection_point');
    await sqliteHelper.truncate('inspection_item');

    // 保存路线
    for (const route of routes) {
      await sqliteHelper.insert('inspection_route', {
        route_id: route.routeId,
        route_name: route.routeName,
        route_code: route.routeCode,
        dept_id: route.deptId,
        period_id: route.periodId,
        cycle_id: route.cycleId,
        points: JSON.stringify(route.points)
      });

      // 保存点位和巡查项目
      for (const point of route.points) {
        await sqliteHelper.insert('inspection_point', {
          point_id: point.point.pointId,
          point_name: point.point.pointName,
          point_code: point.point.pointCode,
          nfc_uid: point.point.nfcUid,
          location: point.point.location,
          dept_id: point.point.deptId
        });

        // 保存巡查项目
        if (point.point.inspectionItems) {
          for (const item of point.point.inspectionItems) {
            await sqliteHelper.insert('inspection_item', {
              item_id: item.itemId,
              point_id: point.point.pointId,
              item_name: item.itemName,
              item_type: item.itemType,
              min_value: item.minValue,
              max_value: item.maxValue,
              unit: item.unit,
              options: item.options,
              required: item.required,
              order_num: item.orderNum
            });
          }
        }
      }
    }
  }

  /**
   * 下载任务数据
   */
  async downloadTasks(): Promise<void> {
    const today = new Date().toISOString().split('T')[0];

    // 下载今天和明天的任务
    const { data: tasks } = await taskApi.downloadTasks({
      startDate: today,
      endDate: new Date(Date.now() + 24 * 60 * 60 * 1000).toISOString().split('T')[0]
    });

    // 清空旧任务
    await sqliteHelper.delete('inspection_task', { task_date: today });

    // 保存任务
    for (const task of tasks) {
      await sqliteHelper.insert('inspection_task', {
        task_id: task.taskId,
        cycle_id: task.cycleId,
        route_id: task.routeId,
        route_name: task.route?.routeName,
        task_date: task.taskDate,
        slot_id: task.slotId,
        time_slot: task.timeSlot ? JSON.stringify(task.timeSlot) : null,
        assigned_inspector_id: task.assignedInspectorId,
        assigned_inspector_name: task.assignedInspectorName,
        task_status: task.taskStatus,
        point_count: task.route?.points?.length || 0,
        completed_count: 0,
        create_time: task.createTime
      });
    }
  }

  /**
   * 上传单条巡检记录
   */
  async uploadRecord(record: any): Promise<void> {
    // 查询巡查项目结果
    const itemResults = await sqliteHelper.query('inspection_item_result', {
      record_id: record.record_id
    });

    // 构建上传数据
    const uploadData = {
      taskId: record.task_id,
      pointId: record.point_id,
      inspectorId: record.inspector_id,
      nfcUid: record.nfc_uid,
      inspectionTime: record.inspection_time,
      itemResults: itemResults.map((item: any) => ({
        itemId: item.item_id,
        itemName: item.item_name,
        itemType: item.item_type,
        actualValue: item.actual_value,
        isAbnormal: item.is_abnormal,
        abnormalRemark: item.abnormal_remark
      })),
      imageUrls: record.image_urls,
      videoUrls: record.video_urls,
      remark: record.remark,
      syncStatus: 1
    };

    // 上传到服务器
    await recordApi.create(uploadData);
  }

  /**
   * 同步所有待上传记录
   */
  async syncRecords(): Promise<{ successCount: number; failedCount: number }> {
    const records = await sqliteHelper.query('inspection_record', { sync_status: 0 });

    let successCount = 0;
    let failedCount = 0;

    for (const record of records) {
      try {
        await this.uploadRecord(record);

        // 更新同步状态
        await sqliteHelper.update(
          'inspection_record',
          { sync_status: 1 },
          { record_id: record.record_id }
        );

        successCount++;
      } catch (error) {
        console.error('记录上传失败:', record.record_id, error);
        failedCount++;
      }
    }

    return { successCount, failedCount };
  }
}

export const syncHelper = new SyncHelper();
```

### 7.4 文件压缩工具

**文件路径**: `utils/file.ts`

```typescript
/**
 * 文件压缩工具类
 */
class FileHelper {
  /**
   * 压缩图片
   */
  async compressImage(filePath: string, quality = 0.7): Promise<string> {
    return new Promise((resolve, reject) => {
      uni.compressImage({
        src: filePath,
        quality,
        success: (res) => {
          resolve(res.tempFilePath);
        },
        fail: (error) => {
          reject(new Error('图片压缩失败'));
        }
      });
    });
  }

  /**
   * 压缩视频
   */
  async compressVideo(filePath: string): Promise<string> {
    return new Promise((resolve, reject) => {
      // #ifdef APP-PLUS
      uni.compressVideo({
        src: filePath,
        quality: 'medium',
        success: (res) => {
          resolve(res.tempFilePath);
        },
        fail: (error) => {
          reject(new Error('视频压缩失败'));
        }
      });
      // #endif

      // #ifndef APP-PLUS
      // H5环境不压缩
      resolve(filePath);
      // #endif
    });
  }
}

export const fileHelper = new FileHelper();
```

---

## 总结

本文档定义了设备巡检管理系统移动端的核心组件架构，包括：

1. **登录页面**: Token存储、记住密码
2. **首页**: 任务统计、快速入口、离线状态提示
3. **任务列表**: SQLite读取、下拉刷新、上拉加载
4. **巡检执行页面**: **双模式验证（NFC + 二维码）** ⭐️、动态表单、文件上传、离线存储 ⭐️ 核心组件
5. **二维码扫描组件** ⭐️ 新增: 封装二维码扫描逻辑、错误处理
6. **NFC扫描组件**: 封装NFC逻辑、错误处理
7. **离线同步组件**: 待同步数量、自动同步、同步进度
8. **工具类**:
   - **二维码工具** ⭐️ 新增: 扫描、解析、校验和验证
   - **NFC工具**: NFC扫描、读写
   - **SQLite工具**: 本地数据库操作
   - **数据同步工具**: 配置下载、记录上传
   - **文件压缩工具**: 图片/视频压缩

**核心设计模式**:
- **离线优先（Offline-First）**: 所有数据优先存储到本地SQLite，网络恢复后自动同步
- **双模式验证** ⭐️ 新增: NFC扫描（主要方式）+ 二维码扫描（替代方式），自动检测NFC可用性
- **NFC硬件集成**: 验证巡检真实性，防止作弊
- **二维码防伪验证** ⭐️ 新增: MD5校验和验证，防止二维码篡改
- **模式切换与记忆**: 支持手动切换验证模式，记忆用户偏好设置
- **文件压缩**: 图片/视频本地压缩，减少流量消耗

**二维码验证方案** ⭐️ 新增:
- **触发条件**: 设备不支持NFC或NFC未开启时自动启用
- **手动切换**: 支持用户在NFC和二维码之间手动切换
- **防伪机制**: 使用MD5校验和(pointId + pointCode + SECRET_KEY)，防止二维码伪造
- **数据记录**: 记录验证方式和二维码原始内容，用于追溯和审计
- **向后兼容**: nfc_uid字段改为可选，支持仅使用二维码的巡检记录

这些组件基于 **uni-app Vue 3 + TypeScript + uView UI** 技术栈，确保跨平台兼容性和代码可维护性。
