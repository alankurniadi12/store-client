<template>
    <div>
        <div id="page-wrap">
            <h1>Shopping Cart</h1>
            <item-cart v-for="data in productCart" :key="data.id" :dataCart="data" />
            <h3 id="total-price">Total:{{ totalCart }}</h3>
            <button class="checkout-button">Checkout</button>
        </div>
    </div>
</template>

<script setup>
import { cartItems } from '@/data-seed';
import { computed, ref } from 'vue';
import { useRoute } from 'vue-router';
import ItemCart from '@/components/ItemCart.vue';

const productCart = ref(cartItems);
const route = useRoute();
const totalCart = computed(() => {
    return productCart.value.reduce((total, item) => total + Number(item.price), 0)
});
</script>

<style scoped>
h1 {
    border-bottom: 1px solid #41B883;
    margin: 0;
    margin-top: 16px;
    padding: 16px;
}

#total-price {
    padding: 16px;
    text-align: right;
}

.checkout-button {
    width: 100%;
}
</style>