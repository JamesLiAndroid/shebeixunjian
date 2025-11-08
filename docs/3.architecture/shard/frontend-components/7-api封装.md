# 7. API封装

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
