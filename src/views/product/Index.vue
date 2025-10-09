<template>
    <div>
        <div class="page-wrap">
            <div class="grid-wrap">
                <div class="product-item" v-for="product in productsList" :key="product.id">
                    <img :src="product.imageUrl" alt=""></img>
                    <h3 class="product-name">{{ product.name }}</h3>
                    <p class="product-price">Rp.{{ product.price }}</p>
                    <RouterLink :to="{ name: 'product-detail', params: { id: product.id } }">
                        <button>Detail</button>
                    </RouterLink>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { products } from '@/data-seed'
import { RouterLink, RouterView } from 'vue-router';

const productsList = ref(products)
</script>

<style scoped>
.grid-wrap {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    margin-top: 16px;
}

.product-item {
    align-items: center;
    border-radius: 8px;
    box-shadow: 0px 2px 5px #888;
    display: flex;
    flex-direction: column;
    margin-bottom: 2%;
    padding: 20px;
    position: relative;
    width: 32%;
}

.product-name {
    margin-bottom: 0;
}

img {
    height: 200px;
    width: 200px;
    border-radius: 5%;
}

a {
    width: 100%;
}

button {
    width: 100%;
}
</style>