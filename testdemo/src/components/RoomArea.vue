<template>
  <div class="room-area">
    <!-- 区域header -->
    <area-header
      :title="areaData.title"
      :subtitle="areaData.subtitle"
    ></area-header>
    <div class="room-list">
      <template v-for="item in areaData.list" :key="item.id">
        <room-list :itemData="item" />
      </template>
    </div>
  </div>
</template>

<script setup>
import AreaHeader from "./AreaHeader.vue";
import RoomList from "./RoomList.vue";
defineProps({
  areaData: {
    type: Object,
    default: () => ({}),
  },
});
</script>

<style lang="less" scoped>
.room-list {
  display: flex;
  flex-wrap: wrap;
  margin: 20px -8px;
}
</style>
