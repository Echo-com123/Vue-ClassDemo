<!-- 通用表格组件: 课时4 作用域插槽核心 -->
<!-- columns: 列配置 [{ prop, label, slot }]  data: 行数据 -->
<template>
  <table class="goods-table">
    <thead>
      <tr>
        <th v-for="col in columns" :key="col.prop">{{ col.label }}</th>
      </tr>
    </thead>
    <tbody>
      <!-- 空数据: empty 插槽后备内容生效 -->
      <tr v-if="!data || data.length === 0">
        <td :colspan="columns.length" class="empty-cell">
          <slot name="empty">暂无数据</slot>
        </td>
      </tr>
      <!-- 数据行: 每列优先用父组件传入的作用域插槽, 否则回退为纯文本 -->
      <tr v-for="(row, index) in data" :key="row.id">
        <td v-for="col in columns" :key="col.prop">
          <!-- 列级兜底: 父组件没给该列插槽时, 显示 row[prop] 纯文本 -->
          <slot
            v-if="col.slot && hasSlot(col.slot)"
            :name="col.slot"
            :row="row"
            :index="index"
          />
          <template v-else>{{ row[col.prop] }}</template>
        </td>
      </tr>
    </tbody>
  </table>
</template>

<script setup>
import { useSlots } from 'vue';

defineProps({
  columns: {
    type: Array,
    required: true
  },
  data: {
    type: Array,
    required: true
  }
});

// 判断父组件是否传入了某个具名插槽, 用于列级兜底
const slots = useSlots();
const hasSlot = (name) => !!slots[name];
</script>

<style scoped>
.goods-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
  color: #303133;
}
.goods-table th,
.goods-table td {
  border: 1px solid #ebeef5;
  padding: 10px 12px;
  text-align: center;
}
.goods-table th {
  background: #f5f7fa;
  font-weight: bold;
}
.goods-table tbody tr:hover {
  background: #fafafa;
}
.empty-cell {
  color: #909399;
  padding: 30px 0;
}
</style>
