<template>
    <div>
        <div id="page-wrap" v-if="porductItem">
            <div id="img-wrap">
                <img :src="porductItem.imageUrl" alt="">
            </div>
            <div id="product-details">
                <h1>{{ porductItem.name }}</h1>
                <h3 id="price">Rp.{{ porductItem.price }}</h3>
                <p>Rating: {{ porductItem.averageRating }}</p>
                <button id="add-to-cart">Add to Cart</button>
                <p>{{ porductItem.description }}</p>
            </div>
        </div>
        <NotFound v-else />
    </div>
</template>

<script setup>
import { products } from '@/data-seed';
import { computed, ref } from 'vue';
import { useRoute } from 'vue-router';
import NotFound from '@/views/errors/404.vue'

const productList = ref(products);
const route = useRoute();
const porductItem = computed(() => {
    return productList.value.find(item => item.id === route.params.id)
});
</script>

<style scoped>
#page-wrap {
    margin-top: 16px;
    padding: 16px;
    max-width: 600px;
}

#img-wrap {
    text-align: center;
}

img {
    width: 400px;
}

#product-details {
    padding: 16px;
    position: relative;
}

#add-to-cart {
    width: 100%;
}

#price {
    position: absolute;
    top: 24px;
    right: 16px;
}
</style>