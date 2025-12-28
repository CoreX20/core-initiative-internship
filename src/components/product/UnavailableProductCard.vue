<template>
    <div class="card" :class="`theme-${theme}`">
        <div class="unavailable-content">
            <img src="@/assets/product/sad-face.png" alt="Unavailable Product">
            <div class="unavailable-card-details">
                <p style="font-size: 20px;">This product is unavailable to show</p>
                <BaseButton variant="outline" @click="$emit('next-product')">
                    Next Product
                </BaseButton>
            </div>
        </div>
    </div>
</template>

<script>
import BaseButton from '../base/BaseButton.vue';

export default {
    components: {
        BaseButton
    }
}
</script>