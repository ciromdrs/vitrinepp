<script setup>
    import { BIconCaretDownFill } from 'bootstrap-icons-vue';
    const props = defineProps({
        descricao: String,
        nomeMarca: String
    });
</script>
<template>
    <div class="description">
        <div class="desc-header">
            <p>Sobre {{ nomeMarca }}</p>
        </div>
        <div class="desc-content">
            <p class="descText"> {{ descricao }} </p>
        </div>
    </div>
</template>
<style scoped>
    .description {
        background-color: var(--rosewood);
        border-radius: .5em;
        color: var(--off-white);
        display: flex;
        flex-direction: column;
        max-width: 100%;
        box-sizing: border-box;
        height: auto;
        padding: 0 0 ;
    }
    .desc-header{
        display: flex;
        border-bottom: 1px solid var(--off-white);
        padding: 0 0 1rem 0;
    }
    .descText {
        white-space: normal;
        word-wrap: break-word;
        overflow-wrap: break-word;
        word-break: break-all;
    }
    .desc-header p {
        font-weight: 600;
        max-height: 0;
        padding: 1rem;
        letter-spacing: .5px;
        font-size: 1.2rem;
        white-space: normal;
        word-wrap: break-word;
        overflow-wrap: break-word;
    }
    .desc-content {
        height: auto;
        padding: 1em;
        max-height: 500px;
        padding: 1rem 2rem;
    }
</style>