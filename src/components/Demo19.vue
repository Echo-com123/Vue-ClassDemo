<template>
  <div class="demo19-wrap">
    <h1 class="search-title">搜索框</h1>
    <div class="category">电脑</div>

    <div class="goods-list">
      <Demo20Item
        v-for="good in goods"
        :key="good.id"
        :goods="good"
        @updateNum="handleChange"
        @deleteNum="handleDeleteNum"
      />
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue';
import Demo20Item from '../Views/Demo-20_1.vue';

const goods = reactive([
  { id: 101, gname: '挑战者', price: 8000, num: 2 },
  { id: 102, gname: '小船', price: 3000, num: 7 },
  { id: 103, gname: '火箭', price: 5000, num: 5 },
  { id: 104, gname: '机械革命', price: 6000, num: 11 },
  { id: 105, gname: '外星人', price: 10000, num: 1 },
])

const handleChange = (id, num) => {
  const item = goods.find((item) => item.id === id)
  if (!item) return
  item.num = Math.max(1, item.num + num)
}

const handleDeleteNum = (id) => {
  const index = goods.findIndex((item) => item.id === id)
  if (index !== -1) {
    goods.splice(index, 1)
  }
}
</script>

<style scoped>
.demo19-wrap {
  width: 100%;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  background: #f5f2f0;
  padding-top: 26px;
  box-sizing: border-box;
  font-family: 'Microsoft YaHei', sans-serif;
}

.search-title {
  margin: 0;
  font-size: 74px;
  font-weight: 500;
  line-height: 1;
  letter-spacing: 8px;
  color: #000;
}

.category {
  margin-top: 18px;
  margin-bottom: 20px;
  font-size: 28px;
  color: #333;
  text-align: center;
}

.goods-list {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}
</style>
