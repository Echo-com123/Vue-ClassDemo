<template>
  <div class="app">
    <h2>课时1：默认插槽与后备内容</h2>

    <MyCard>
      <template #title> 商品介绍</template>
      <p>这是第一张卡片，父组件传入了文字。</p>
      <button @click="sayHi">点我 (父组件的方法) </button>
    </MyCard>

    <MyCard></MyCard>
  </div>
</template>
<script setup>
import MyCard from '../components/MyCard.vue';

const sayHi = () => {
  alert('我是父组件 App.vue 里的方法，插槽内容可以使用父作用域的数据！');
};
</script>
<style scoped>
.app {
  max-width: 700px;
  margin: 30px auto;
}
</style>