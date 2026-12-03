<template>
  <ul>
    <!-- v-for 添加key，书名号改为英文< -->
    <li v-for="good in newGoods" :key="good.id">
      {{ good.id }} &nbsp;&nbsp; {{ good.gname }} &nbsp;&nbsp; {{ good.price }}&nbsp;&nbsp;
      <button @click="good.num++">+</button>
      {{ good.num }}
      <button @click="good.num > 0 && good.num--"> - </button>
    </li>
    <li>总价： {{ total }}</li> 
  </ul>
</template>

<script setup>
import { computed,reactive,ref } from 'vue'

//computed 计算属性
let a = ref(1)
let b = ref(1)
const d = computed(
  ()=>{
    alert(a.value+b.value) 
  }
)

//声明商品集合
const goods = reactive([
  {id:1,gname:'瓜子',price:100,num:10},
  {id:2,gname:'花生',price:150,num:10},
  {id:3,gname:'糖',price:50,num:2},
  {id:4,gname:'沙糖桔',price:150,num:2},
  {id:5,gname:'甘蔗',price:66,num:5},
  {id:6,gname:'饮料',price:100,num:6},
  {id:7,gname:'猪蹄',price:150,num:10}
])

//计算总价
const total = computed(()=>{
  let sum = 0;
  goods.forEach(item=>{
    sum += item.price * item.num
  })
  return sum
})
//总件
const totalCount = computed(()=>{
  let count = 0;
  goods.forEach(item=>{
    count += item.num
  })
  return count
})

//过滤：商品小计（单价*数量）大于500
const newGoods = computed(()=>{
  return goods.filter(item=>{
    return item.price*item.num > 500
  })
})
//过滤：新增单价大于100的商品
const expensiveGoods = computed(()=>{
  return goods.filter(item=>{
    return item.price > 100
  })
})
</script>
<style scoped>import Demo22 from './Views/Demo22.vue'
</style>