<template>
    <div :class="`theme-${themes}`">
        <div class="background-overlay"></div>

        <!-- Loading -->
        <div v-if="loading" class="loader"></div>

        <!-- Unavailable Product -->
        <div v-else-if="productUnavailable">
          <UnavailableProductCard @next-product="nextProduct"/>
        </div>

        <!-- Available Product -->
        <ProductCard v-else :theme="themes" :product="product" @next-product="nextProduct"/>
    </div>
</template>

<script>
import ProductCard from "../components/product/ProductCard.vue";
import UnavailableProductCard from "../components/product/UnavailableProductCard.vue";
import { THEME } from "../constants/theme";

export default {
  components: {
    ProductCard,
    UnavailableProductCard
  },
  data() {
    return {
      productUnavailable: false,
      loading: false,
      product: null,
      currentIndex: 1,
    };
  },
  computed: {
    themes() {
      return THEME[this.product?.category] || "gray";
    },
  },
  mounted() {
    this.fetchProduct();
  },
  methods: {
    async fetchProduct() {
      this.loading = true;
      this.productUnavailable = false;
      
      try {
        const response = await fetch(`https://fakestoreapi.com/products/${this.currentIndex}`);
        const data = await response.json();
        
        // Check if category is men's clothing or women's clothing
        if (data.category === "men's clothing" || data.category === "women's clothing") {
          this.product = data;
        } else {
          this.productUnavailable = true;
          this.product = null;
        }
      } catch (error) {
        console.error("Failed to fetch product:", error);
        this.productUnavailable = true;
        this.product = null;
      } finally {
        this.loading = false;
      }
    },
    
    nextProduct() {
      // Increment index, reset to 1 if reaches 20
      this.currentIndex = this.currentIndex >= 20 ? 1 : this.currentIndex + 1;
      this.fetchProduct();
    },
  },
};
</script>