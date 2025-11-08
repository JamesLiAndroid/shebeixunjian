# 6. NFC扫描组件 (原有)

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
