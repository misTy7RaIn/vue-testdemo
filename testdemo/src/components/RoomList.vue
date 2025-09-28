<template>
  <div class="room-item">
    <div class="item-inner">
      <div class="cover">
        <img :src="itemData.picture_url" />
      </div>
      <div class="info">
        <div class="info" :style="{ color: titleInfo.color }">
          {{ titleInfo.text }}
        </div>
        <div class="name">
          {{ itemData.name }}
        </div>
        <div class="price">
          {{ itemData.price_format + "/晚" }}
        </div>
        <div class="bottom_info" :style="bottomInfo.style">
          {{ itemData.bottom_info.content }}
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";
//定义props
const props = defineProps({
  itemData: {
    type: Object,
    default: () => ({}),
  },
});
//定义计算属性
const titleInfo = computed(() => {
  return {
    text: props.itemData.verify_info.messages.join(" "),
    color: props.itemData.verify_info.text_color,
  };
});
const bottomInfo = computed(() => {
  return {
    content: props.itemData.bottom_info.content,
    style: {
      color: props.itemData.bottom_info.content_color,
      fontSize: props.itemData.bottom_info.font_size + "px",
    },
  };
});
</script>

<style lang="less" scoped>
.room-item {
  width: 33.333333%;

  .item-inner {
    margin: 0 8px 12px;
    color: #484848;
    font-weight: 800;

    img {
      width: 100%;
      border-radius: 3px;
    }

    .info {
      .title {
        margin-top: 8px;
        font-size: 12px;
      }

      .name {
        margin-top: 3px;
        font-size: 16px;

        overflow: hidden;
        text-overflow: ellipsis;
        display: -webkit-box;
        -webkit-line-clamp: 2;
        -webkit-box-orient: vertical;
      }

      .price {
        margin: 3px 0;
        font-size: 14px;
        font-weight: 400;
      }
    }
  }
}
</style>
