<script setup>
import { computed } from 'vue';

    defineProps({
        inicio: Number,
        fin: Number,
        postsLenght: Number
    })
    
    const emit = defineEmits(["preview","next"])
</script>

<template>
    <div class="btn-group" role="group" aria-label="Basic example">
        <button 
            type="button" 
            class="btn btn-outline-primary"
            :disabled="!(inicio > 0)"
            @click="emit('preview')"
        >Previus</button>
        <button 
            type="button" 
            class="btn btn-outline-primary"
            :disabled="postsLenght <= fin"
            @click="emit('next')"
        >Next</button>
    </div>
</template>