<template>
  <button class="btn" :class="`btn-${variant}`" @click="$emit('click')">
    <slot></slot>
  </button>
</template>

<script>
export default {
  name: "BaseButton",
  props: {
    variant: {
      type: String,
      default: "primary",
    },
  },
};
</script>
