<template>
    <div class="header">
        <Header />
    </div>
    <div class="body">
        <div class="tools">
            <Tools />
        </div>
        <div class="preview">
            <Preview />
        </div>
        <div class="config">
            <Config />
        </div>

    </div>
</template>

<script setup>
import Header from '@/components/page-edit-header/index.vue'
import Preview from '@/components/page-edit-preview/index.vue'
import Config from '@/components/page-edit-config/index.vue'
import Tools from '@/components/page-edit-tools/index.vue'

</script>

<style scoped>
.header {
    height: 60px;
    border-bottom: 1px solid #e5e7eb;
}

.body {
    display: flex;
    height: calc(100vh - 60px);
}

.tools, .preview, .config {
    height: 100%;
}

.tools {
    width: 300px;
    flex-shrink: 0;
    border-right: 1px solid #e5e7eb;
}

.config {
    width: 400px;
    flex-shrink: 0;
    border-left: 1px solid #e5e7eb;
}

.preview {
    flex: 1;
}
</style>
