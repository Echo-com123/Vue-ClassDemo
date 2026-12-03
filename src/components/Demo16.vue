<template>
{{show()}}
<button @click="num--">-</button>
{{ num }}
<button @click="num++">+</button>
<Demo02 />
</template>

<script setup>
import { onBeforeMount, onMounted, onBeforeUnmount, onUpdated, ref } from 'vue'

const num = ref(122)
  onBeforeMount(() => {
    console.log('onBeforeMount')
  })
  onMounted(() => {
    console.log('onMounted')
  })
  const show = () => {
    console.log('aaaaa')
  }


  onBeforeUnmount(() => {
    console.log('onBeforeUnmount')
  })
  onUpdated(() => {
    console.log('onUpdated')
  })



</script>



<style scoped>


</style>
