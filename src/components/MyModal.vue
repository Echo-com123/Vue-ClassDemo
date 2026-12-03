<!-- 通用弹窗组件: 课时2 具名插槽产物 -->
<!-- 显示/隐藏由父组件用 v-if 控制, 组件内部只负责结构与插槽 -->
<template>
  <div class="modal-mask">
    <div class="modal-box">
      <div class="modal-header">
        <slot name="header">提示</slot>
      </div>
      <div class="modal-body">
        <slot>暂无内容</slot>
      </div>
      <div class="modal-footer">
        <slot name="footer"></slot>
      </div>
    </div>
  </div>
</template>

<script setup>
// 弹窗组件不接收 props: 结构固定, 内容完全交给具名插槽
</script>

<style scoped>
.modal-mask {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.45);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 999;
}
.modal-box {
  width: 420px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.2);
  overflow: hidden;
}
.modal-header {
  padding: 14px 20px;
  border-bottom: 1px solid #ebeef5;
  font-weight: bold;
  color: #303133;
}
.modal-body {
  padding: 20px;
  color: #606266;
  line-height: 1.6;
}
.modal-footer {
  padding: 12px 20px;
  border-top: 1px solid #ebeef5;
  text-align: right;
  background: #fafafa;
}
.modal-footer button {
  margin-left: 10px;
  padding: 6px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  background: #f0f0f0;
  color: #333;
}
</style>
