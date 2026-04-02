<template>
    <div>
        <template v-for="item of state.components" :key="item._id">
            <component :is="componentMap[item.componentName]" :data="item" @click="() => selectComponent(item)" />
        </template>
    </div>
</template>

<script setup>
import state from '@/store.js'
import { onMounted, toRaw } from 'vue';
import TitleText from '@/components/view-components/TitleText.vue'
import Image from '@/components/view-components/Image.vue'

const componentMap = {
    TitleText,
    Image
}

let parent = null

const syncataState = (data) => {
    state.components = data
}

const selectComponent = (item) => {
    parent.postMessage({ message: "selectComponent", data: toRaw(item) }, "*")
}

onMounted(() => {
    window.addEventListener('message', (event) => {
        console.log(2222, event.data)
        parent = event.source
        console.log("parent", parent)
        if (event.data) {
            switch (event.data.message) {
                case "onCreateComponet":
                    syncataState(event.data.data)
                    break;
            }
        }

    })
})
</script>
