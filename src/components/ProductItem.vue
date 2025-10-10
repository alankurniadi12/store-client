<template>
    <div class="product-item">
        <img :src="props.dataProducts?.imageUrl" alt=""></img>
        <h3 class="product-name">{{ props.dataProducts?.name }}</h3>
        <p class="product-price">Rp.{{ props.dataProducts?.price }}</p>
        <RouterLink :to="{ name: 'product-detail', params: { id: props.dataProducts?.id } }">
            <button>Detail</button>
        </RouterLink>
    </div>
</template>

<script setup>
const props = defineProps(['dataProducts'])
</script>

<style scoped>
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