<template>
    <iframe id="previewIframe" src="/edit/preview/:pageId" frameborder="0">
    </iframe>
</template>

<script setup>
import state from '@/store.js'
import { onMounted, toRaw, watch } from 'vue'
let previewIframe = null
watch(state.components, (newVal) => {
    const data = toRaw(newVal)
    previewIframe.contentWindow.postMessage({ message: "onCreateComponet", data: data }, '*')
})

function onSelectComponent(_id) {
    state.currentComponentId = _id
}


onMounted(() => {
    previewIframe = document.getElementById('previewIframe')
    window.addEventListener('message', (event) => {
        // 过滤掉 React DevTools 的消息
        if (event.data && event.data.source === 'react-devtools-content-script') {
            return
        }

        if (event.data) {
            switch (event.data.message) {
                case "selectComponent":
                    onSelectComponent(event.data.data._id)
                    break;
            }
        }
    })
})

</script>

<style scoped>
    iframe {
        display: block;
        width: 375px;
        height: 100%;
        border:1px solid #e5e7eb;
        margin: 0 auto;
    }
</style>
