<template>
  <div class="card" :class="`theme-${theme}`">
    <div class="card-content">
      <img
        :src="product.image"
        alt="Product Image"
        loading="lazy"
        class="product-image"
      />
      <div class="card-details">
        <h2>{{ product.title }}</h2>
        <div class="flex-between">
          <p class="category">{{ product.category }}</p>
          <ProductRating :score="product.rating.rate" theme />
        </div>
        <div class="divider"></div>
        <p class="description">{{ product.description }}</p>
        <div class="divider"></div>
        <p class="price">${{ product.price }}</p>
        <div class="flex-gap">
          <BaseButton>Buy now</BaseButton>
          <BaseButton variant="outline" @click="$emit('next-product')">Next product</BaseButton>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import ProductRating from "../product/ProductRating.vue";
import BaseButton from "../base/BaseButton.vue";

export default {
  components: {
    ProductRating,
    BaseButton,
  },
  props: {
    theme: {
      type: String,
    },
    product: {
      type: Object,
      required: true,
    },
  },
};
</script>
