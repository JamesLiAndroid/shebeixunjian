# 6. 状态管理（Pinia Stores）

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
