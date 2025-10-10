<template>
    <div class="product-container">
        <img class="product-image" :src="props.dataCart.imageUrl" alt="">
        <div class="detail-wrap">
            <h3>{{ props.dataCart.name }}</h3>
            <p>Rp.{{ props.dataCart.price }}</p>
        </div>
        <button class="remove-button">Remove</button>
    </div>
</template>

<script setup>
const props = defineProps(['dataCart'])
</script>

<style scoped>
.product-container {
    align-content: 'center';
    border-bottom: 1px solid #ddd;
    display: flex;
    padding: 16px;
    width: 100%;
}

.product-image {
    flex: 1;
    height: 100px;
    max-width: 100px;
}

.detail-wrap {
    padding: 0 16px;
    flex: 3;
}

.remove-button {
    flex: 1;
    margin: auto;
}
</style>