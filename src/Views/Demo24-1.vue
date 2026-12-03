<template>
  <Demo24 title="标题" :userInfo="userInfo" :taglist="taglist" />
</template>

<script setup>
import Demo24 from '../components/Demo24.vue';

const userInfo = {
  name: '张三',
  id: 123
};

const taglist = ['标签1', '标签2', '标签3'];
</script>
