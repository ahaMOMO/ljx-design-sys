<template>
  <div class="button">按钮</div>
</template>
<script setup lang="ts">
const props = defineProps({
  color: {
    type: String,
    default: 'red',
  },
  size: {
    type: Number,
    default: 32,
  },
  type: {
    type: String,
    default: 'default',
  },
});
</script>
<style>
.button {
  height: 32px;
  color: red;
}
</style>
