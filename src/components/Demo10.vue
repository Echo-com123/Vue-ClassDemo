<template>
  <div>
    <ol>
      <li v-for="item in Array" :key="item">
        {{ item }}
      </li>
    </ol>

    <ul>
      <li v-for="shop in shopings" :key="shop.shopname">
        <div>
          <img :src="shop.shopimg" alt="" />
          <h3>{{ shop.shopname }}</h3>
          <p>{{ shop.shoptags }}</p>
          <p>价格: {{ shop.price }} 元</p>
        </div>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'
import imgsrc from '../assets/hero.png'

const Array = ref([1, 2, 3, 4, 5])
const shopings = reactive([
  {
    shopimg: imgsrc,
    shopname: '瓜子',
    shoptags: '瓜子零食',
    price: 7,
  },
  {
    shopimg: imgsrc,
    shopname: '花生',
    shoptags: '花生零食',
    price: 7,
  },
  {
    shopimg: imgsrc,
    shopname: '矿泉水',
    shoptags: '矿泉水',
    price: 8,
  },
])
</script>

<style scoped>

</style>
