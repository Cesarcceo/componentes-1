<script setup>

defineProps({
    title: String,
    id: String,
    body: String,
    colorText: String
});

</script>

<template>
    <div class="card">
        <div class="card-body">
            <h5 class="card-title" :class="`text-${colorText}`"> {{ id }} - {{ title }}</h5>
            <p>{{ body }}</p>
        </div>
    </div>
</template>