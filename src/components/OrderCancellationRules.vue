<template>
  <view class="cancel-rules">
    <text class="cancel-rules__intro">待支付订单可在订单详情直接取消。</text>
    <template v-if="policy.version">
      <text class="cancel-rules__section">已支付订单的取消费用</text>
      <view v-for="stage in stages" :key="stage.title" class="cancel-rules__item">
        <text class="cancel-rules__title">{{ stage.title }}</text>
        <text class="cancel-rules__text">{{ stage.text }}</text>
      </view>
      <view v-if="notes.length" class="cancel-rules__notes">
        <text class="cancel-rules__section">扣费、退款与售后</text>
        <text v-for="line in notes" :key="line" class="cancel-rules__text">{{ line }}</text>
      </view>
      <text class="cancel-rules__version">规则版本 {{ policy.version }}</text>
    </template>
    <template v-else>
      <text class="cancel-rules__section">已支付订单</text>
      <text class="cancel-rules__text">如需取消或退款，请通过订单详情联系客服。涉及达人责任、服务质量或安全问题，可在订单详情申请售后。</text>
    </template>
  </view>
</template>
<script setup lang="ts">
import { computed } from 'vue'
import type { CancellationPolicy } from '@/types/cancellation'

const props = defineProps<{ policy: CancellationPolicy }>()
const clauses = computed(() => props.policy.clauses || [])
const stages = computed(() => clauses.value.flatMap((line) => {
  const separator = line.indexOf('：')
  return separator < 0 ? [] : [{ title: line.slice(0, separator), text: line.slice(separator + 1) }]
}))
const notes = computed(() => clauses.value.filter((line) => !line.includes('：')))
</script>
<style lang="scss" scoped>
@use '../styles/tokens.scss' as *;

.cancel-rules { padding: 12rpx 0 8rpx; }
.cancel-rules__intro {
  display: block;
  margin-bottom: 22rpx;
  padding: 16rpx 20rpx;
  border-radius: $dz-radius-sm;
  color: $dz-brand-deep;
  background: $dz-brand-soft;
  font-size: $dz-fs-caption;
  line-height: 1.6;
}
.cancel-rules__section, .cancel-rules__title {
  display: block;
  margin-bottom: 6rpx;
  color: $dz-text-primary;
  font-weight: $dz-fw-bold;
  line-height: 1.45;
}
.cancel-rules__section { font-size: $dz-fs-body; }
.cancel-rules__title { font-size: $dz-fs-caption; }
.cancel-rules__item { padding: 16rpx 0; border-bottom: 1rpx solid $dz-border-subtle; }
.cancel-rules__text { display: block; color: $dz-text-secondary; font-size: $dz-fs-caption; line-height: 1.65; }
.cancel-rules__notes { margin-top: 20rpx; }
.cancel-rules__notes .cancel-rules__text { margin-top: 10rpx; }
.cancel-rules__version { display: block; margin-top: 16rpx; color: $dz-text-secondary; font-size: $dz-fs-micro; overflow-wrap: anywhere; }
</style>
