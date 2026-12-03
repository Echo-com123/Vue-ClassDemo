<!-- src/App.vue (Tab 区域升级版) -->
<template>
  <div class="app-container" :style="{ fontSize: theme.fontSize }">
    <!-- ……课时2 全局主题系统保留…… -->

    <hr />

    <h2>迷你商品后台 · 多标签版（keep-alive 缓存）</h2>
    <div class="tab-btn-group">
      <button
        v-for="t in tabList"
        :key="t.value"
        :class="{ active: currentTab === t.value }"
        @click="currentTab = t.value"
      >
        {{ t.label }}
      </button>
    </div>
    <!--
      include: 只缓存商品列表与订单管理（name 匹配）
      exclude 认知备用: exclude="['TabUser']" 反向排除
      max: 最多缓存 2 个实例, 超限 LRU 淘汰最久未使用者
    -->
    <keep-alive :include="['TabHome', 'TabOrder']" :max="2">
      <component :is="tabMap[currentTab]" />
    </keep-alive>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';
import TabHome from './components/TabHome.vue';
import TabOrder from './components/TabOrder.vue';
import TabUser from './components/TabUser.vue';

// 课时2 全局主题系统（简化保留版）
const theme = reactive({ fontSize: '14px' });

const tabList = [
  { value: 'TabHome', label: '商品列表' },
  { value: 'TabOrder', label: '订单管理' },
  { value: 'TabUser', label: '用户设置' }
];

// tabList 里存的是组件名(用于 keep-alive 的 include 匹配),
// 动态组件需要组件对象, 所以再做一层名字 → 组件的映射
const tabMap = { TabHome, TabOrder, TabUser };

const currentTab = ref('TabHome');
</script>

<style scoped>
.app-container {
  max-width: 700px;
  margin: 30px auto;
  color: #303133;
}
.tab-btn-group button {
  padding: 6px 16px;
  margin-right: 8px;
  border: 1px solid #dcdfe6;
  background: #fff;
  border-radius: 4px;
  cursor: pointer;
  font-size: inherit;
}
.tab-btn-group button.active {
  background: #42b983;
  color: #fff;
  border: none;
}
</style>
