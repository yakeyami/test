<template>
    <input type="text" v-bind="inputValue" :placeholder="placeholder" @input="handleInput" />
</template>

<script setup>

const props = defineProps(["inputValue", "placeholder"])
const emit = defineEmits(["update:inputValue"])

function handleInput(event) {
    emit("update:inputValue", event.target.value);
}
</script>
