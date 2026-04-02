<template>
    <div v-if="currentComponent">
        {{ state.components[state.currentComponentId] }}
        <component :is="configComponents[currentComponent.configName]" :config="currentComponent.settings" />
    </div>
</template>

<script setup>
import state from '@/store.js'
import { watch, ref, toRaw } from 'vue'
import ImageConfig from '../config-components/ImageConfig.vue'
import TitleTextConfig from '../config-components/TitleTextConfig.vue'

const configComponents = {
    ImageConfig,
    TitleTextConfig
}

let currentComponent = ref(null)

const getCurrentComponent = (id) => {
    if (state.components.length > 0) {
        const stateRC = [].concat(toRaw(state.components))
        currentComponent.value = Object.assign({}, toRaw(stateRC.find(item => item._id == id)))
    }
}

watch(() => state.currentComponentId, (newId, oldId) => {
    if (oldId !== newId) {
        getCurrentComponent(newId)
    }
})
</script>
