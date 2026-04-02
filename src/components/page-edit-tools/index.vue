<template>
    <div class="tools">
        <div class="tool" v-for="item in toolsList" :key="item.componentName" @click="() => addComponent(item.componentSchema)">
            <img :src="item.icon" alt="item.title" />
            <p>{{ item.title }}</p>
            <p>{{ state.count[item.componentName] || 0 }}</p>
        </div>
    </div>
</template>

<script setup>
import state from '@/store.js'
import { getUuid } from '@/utils.js'
const toolsList = [
    {
        icon: "/images/title_text.svg",
        title: "标题文本",
        limit: 100,
        componentName: "TitleText",
        componentSchema: {
            name: "标题文本",
            componentName: "TitleText",
            configName: "TitleTextConfig",
            settings: {
                content: "这是一个标题文本",
                style: {
                    textAlign: "left",
                    fontSize: "14px",
                    fontWeight: "bold",
                    color: "red" // 完全符合style css属性驼峰书写
                }
            }
        }
    },
    {
        icon: "/images/image.svg",
        title: "图片",
        limit: 500,
        componentName: "Image",
        componentSchema: {
            name: "图片",
            componentName: "Image",
            configName: "ImageConfig",
            settings: {
                content: "",
                style: {
                    backgroundPosition: "" // 完全符合style css属性驼峰书写
                }
            }
        }
    },
];

const addComponent = (schema) => {
    const componentData = structuredClone(schema)
    componentData._id = getUuid()
    state.components.push(componentData)
    state.count[componentData.componentName] = (state.count[componentData.componentName] || 0) + 1
}
</script>

<style scoped>
.tools {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;

}

.tool {
    width: 100px;
    height: 100px;
    background-color: #f5f7eb;
}

.tool img {
    width: 40px;
    height: 40px;
}
</style>
