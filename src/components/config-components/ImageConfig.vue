<template>
    <div>
        <img :src="config.url" alt="">
    </div>
</template>

<script setup>
const props = defineProps({
    config: {
        type: Object,
        default: () => ({})
    }
})
</script>
