<template>
  <div class="app">
    <room-area :area-data="highscore"></room-area>
  </div>
</template>

<script setup>
import { ref } from "vue";
import RoomArea from "./components/RoomArea.vue";

// 模拟网络请求
const highscore = ref({});
setTimeout(() => {
  import("./data/high_score.json").then((res) => {
    highscore.value = res.default;
  });
}, 1000);
</script>

<style lang="less" scoped>
.app {
  width: 1032px;
  margin: 0 auto;
}
</style>
