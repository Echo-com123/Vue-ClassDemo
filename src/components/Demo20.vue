<template>
  <h1>商品</h1>
  {{ goods.name }}
  {{ tag[0] }}
</template>

<script setup>
// defineProps({
//     goods:{
//       type: String,
//       required: true
//     },
//     tag: {
//       type: String,
//       default: 123
//     }
// })

defineProps({
  goods:{
    type: String,
    default: ()=> ({
      id:1, name:'商品1',price:100
    })
  },
  tag: {
    type: Array,
    default: ()=> ['a','b']
  }
})
</script>






