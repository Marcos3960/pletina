<script setup>
    import Slider from "./Slider.vue"
</script>

<template>
    <div class="ecualizador">
        <div class="contenedor">
            <Slider msg="32" />  
            <Slider msg="64" />  
            <Slider msg="125" />
            <Slider msg="250" />  
            <Slider msg="500" />    
            <Slider msg="1k" />  
            <Slider msg="2k"/>  
            <Slider msg="4k" />  
            <Slider msg="8k" />  
            <Slider msg="16k" />    
        </div>
    </div>
</template>

<style scoped>
    * {
        box-sizing: border-box;
    }
    .contenedor {
        display: flex;
        margin: 0 auto;
        gap: 35px;
    }
    .ecualizador {
        display: grid;
        width: 50%;
        margin: 0 auto;
        align-items: center;
        background-color: lightgray;
        padding: 20px;
        margin-top: 10%;
    }
</style>

