<template>
    <div>
        <div class="page-wrap">
            <div class="grid-wrap">
                <ProductItem v-for="data in productsList" :key="data.id" :dataProducts="data" />
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { products } from '@/data-seed';
import ProductItem from '@/components/ProductItem.vue';
import { RouterLink, RouterView } from 'vue-router';

const productsList = ref(products);
</script>

<style scoped>
.grid-wrap {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    margin-top: 16px;
}
</style>