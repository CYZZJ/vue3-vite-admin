<script setup lang="ts">
import BpmnEditor from './components/BpmnEditor.vue'
</script>
<template>
  <div class="admin-page">
    <h2>Vue3 + TS + Element-Plus + Bpmn-js 流程编辑器</h2>
    <BpmnEditor />
  </div>
</template>
<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
.admin-page {
  padding: 20px;
}
</style>
