<template>
  <div class="app-container">
    <Header title="我的第一个商城" username="张三" />
    <div class="main-content">页面主体</div>
    <Header title="底部备用导航" username="李四" />
  </div>
</template>

<script setup>
import Header from '../components/Header.vue'
</script>

<style scoped>
.app-container {
  max-width: 800px;
  margin: 0 auto;
}
.main-content {
  padding: 20px;
  text-align: center;
}
</style>