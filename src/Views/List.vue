<template>
  <div>
    <h1>List</h1>
    <ul>
      <li v-for="item in items" :key="item.id">
        {{ item.name }}
      </li>
    </ul>
  </div>
</template>
<script setup>

</script>


<style scoped>



</style>