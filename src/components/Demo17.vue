<template>
  <h1>头</h1>
  {{ props.msg }} {{ props.aaa }} {{ props.b }}
</template>

<script setup>
const props = defineProps({
  msg: String,
  aaa: String,
  b: String
})
</script>

<style>
</style>