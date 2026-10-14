<template>
<button @click="a">点击我</button>
<!-- {{ a().name }}，今年{{ a().age }}岁，来自{{ a().address }},{{ a().msg  + 'world'}}
{{ b(2,3 ) }} -->

 {{ c }}

</template>



<script setup>
// //function
// let a = function setup() {
//   const name = alert('张三')
//   const age = alert('18')
//   const address = alert('中国')
//   const msg = alert('hello') 
// } 
// let b = (m,n) => {
//   return m+n
// }



//computed
import { computed } from 'vue'


const c = computed(
  (a,b) => {
   alert(a+b) 
  
})


</script>




<style scoped>


</style>
