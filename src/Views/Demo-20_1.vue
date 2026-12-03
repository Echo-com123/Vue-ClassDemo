<template>
  <div class="goods-item">
    <span class="cell id-cell">{{ goods.id }}</span>
    <span class="separator">---</span>
    <span class="cell gname-cell">{{ goods.gname }}</span>
    <span class="separator">---</span>
    <span class="cell price-cell">{{ goods.price }}</span>
    <span class="separator">---</span>

    <div class="counter-box">
      <button class="step-btn" @click="$emit('updateNum', goods.id, -1)">-</button>
      <span class="num-box">{{ goods.num }}</span>
      <button class="step-btn" @click="$emit('updateNum', goods.id, 1)">+</button>
    </div>

    <button class="delete-btn" @click="$emit('deleteNum', goods.id)">删除</button>
  </div>
</template>

<script setup>
defineProps({
  goods: {
    type: Object,
    default: () => ({
      id: 0,
      gname: '',
      price: 0,
      num: 1,
    }),
  },
})

defineEmits(['updateNum', 'deleteNum'])
</script>

<style scoped>
.goods-item {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 12px;
  height: 40px;
  font-size: 21px;
  color: #111;
  white-space: nowrap;
}

.cell {
  display: inline-block;
  min-width: 92px;
  text-align: left;
}

.id-cell {
  width: 82px;
}

.gname-cell {
  width: 136px;
}

.price-cell {
  width: 90px;
  text-align: left;
}

.separator {
  color: #1b1b1b;
  opacity: 0.8;
}

.counter-box {
  display: flex;
  align-items: center;
  height: 32px;
  border: 1px solid #b8b8b8;
  background: #f4f4f4;
  border-radius: 4px;
  overflow: hidden;
}

.step-btn {
  width: 28px;
  height: 100%;
  border: none;
  background: transparent;
  cursor: pointer;
  font-size: 22px;
  line-height: 1;
  color: #222;
}

.num-box {
  min-width: 42px;
  text-align: center;
  font-size: 20px;
  line-height: 32px;
  background: #ececec;
  border-left: 1px solid #b8b8b8;
  border-right: 1px solid #b8b8b8;
}

.delete-btn {
  height: 32px;
  min-width: 64px;
  border: 1px solid #b8b8b8;
  background: #f2f2f2;
  border-radius: 4px;
  font-size: 16px;
  color: #333;
  cursor: pointer;
}
</style>


