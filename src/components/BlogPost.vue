<script setup>
    defineProps({
        title: String,
        id: String,
        body: {
            type: String,
            default: 'No hay contenido',
        },
        colorText: String,
    });


</script>

<template>
    <div class="card">
        <div class="card-body">
            <h5 class="card-title" :class="`text-${colorText}`"> {{ id }} - {{ title }}</h5>
            <p>{{ body }}</p>
            <button @click="$emit('cambiarfav', title)" 
            class="btn btn-outline-primary">
            Favorito</button>
        </div>
    </div>
</template>