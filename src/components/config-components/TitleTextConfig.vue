<template>
    <div class="title-text-config">
        <div class="title-text-config-content">
            <span>内容</span>
            <lc-content :inputValue="config.content" placeholder="请输入内容" @change="(value) => changeValue(value)" />
        </div>
        <div class="title-text-config-color">
            <span>颜色</span> <input type="text" v-model="config.style.color" placeholder="请输入颜色" />
        </div>
        <div class="title-text-config-font-size">
            <span>字体大小</span> <input type="text" v-model="config.style.fontSize" placeholder="请输入字体大小" />
        </div>
        <div class="title-text-config-font-weight">
            <span>字体粗细</span> <input type="text" v-model="config.style.fontWeight" placeholder="请输入字体粗细" />
        </div>
        <div class="title-text-config-align">
            <span>对齐</span> <input type="text" v-model="config.style.textAlign" placeholder="请输入对齐" />
        </div>
    </div>
</template>

<script setup>
import LcContent from "@/components/lc/Content.vue";

const props = defineProps({
    config: {
        type: Object,
        default: () => ({
            color: "#000",
            fontSize: 0,
            fontWeight: "",
            textAlign: ""
        })
    }
})
function changeValue(value) {
    console.log(33333, value)
    emit("update:config", value);
}


</script>