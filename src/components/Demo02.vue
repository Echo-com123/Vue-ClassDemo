<template>
  <img v-bind:src="img" alt="Hero Image">

<p v-bind:class="a">这是一个英雄图片</p>

<!-- v-on @ -->
 
 <button v-on:click="onclick">点击我</button>
</template>


<script setup>
import { onBeforeMount, onMounted, onBeforeUnmount, onUpdated, ref } from 'vue'
import Demo02 from './Demo02.vue'   // ✅ 按实际路径修改

const num = ref(122)

onBeforeMount(() => console.log('onBeforeMount'))
onMounted(() => {
  console.log('onMounted')
  show()
})
onUpdated(() => console.log('onUpdated'))
onBeforeUnmount(() => console.log('onBeforeUnmount'))

const show = () => console.log('aaaaa')
</script>

<style scoped>
img{
  width: 200px;
  height: 200px;
}

.a{
  color: rgb(151, 29, 29);
}

</style>
