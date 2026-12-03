<template>
  <div>
    <h2>
      {{ title }}
    </h2>
    <p>用户名：{{ userInfo.name }}</p>
    <p>用户id：{{ userInfo.id }}</p>
    <p>标签列表：{{ taglist }}</p>
  </div>
</template>


<script  setup>

defineProps({
  title: {
    type: String,
    default: '默认标题'
  },
  userInfo: {
    type: Object,
    default: () => ({
      name: '默认用户',
      id: 0
    })
  },
  taglist: {
    type: Array,
    default: () => ['标签1', '标签2', '标签3']
  }
})
</script>
