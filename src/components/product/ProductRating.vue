<template>
  <div>
    <span class="score">{{ score.toFixed(1) }}/{{ maxStars }} </span>
    <span v-for="index in maxStars" :key="index">
      <span v-if="index <= roundedScore" class="filled-circle"></span>
      <span v-else class="empty-circle" style="background-color: transparent"></span>
    </span>
  </div>
</template>

<script>
export default {
  name: "ProductRating",
  props: {
    score: {
      type: Number,
      required: true,
    },
    maxStars: {
      type: Number,
      default: 5,
    },
  },
  computed: {
    roundedScore() {
      return Math.round(this.score);
    },
  },
};
</script>

<style scoped>
.filled-circle {
  display: inline-block;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  margin: 0 2px;
}

.empty-circle {
  display: inline-block;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  border: 1px solid var(--primary);
  margin: 0 2px;
}
</style>
