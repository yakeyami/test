<template>
    <div :style="data.settings.style">
        <h1>{{ data.settings.content }}</h1>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
    data: {
        type: Object,
        default: () => ({})
    }
})

</script>
