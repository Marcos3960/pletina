<template>
    <div class="contenedor">
        <div class="btn" id="btn-subir" @click="subir"></div>
        <div class="slider">
            <div class="bolita" id="bolita"></div>
        </div>
        <div class="btn" id="btn-bajar" @click="bajar"></div>
        <p>{{ msg }}</p>
    </div>
</template>
<style scoped>

* {
    box-sizing: border-box;
}
.slider {
    display: flex;
    flex-direction: column;
    align-items: center;
    width: 10px;
    height: 500px;
    background-color: black;
    border-radius: 16px;
}

.btn {
    background-color: grey;
    border-radius: 50%;
    width: 10px;
    height: 10px;
}

.contenedor {
    display: flex;
    flex-direction: column;
    align-items: center;
}

.bolita {
    background-color: red;
    width: 15px;
    height: 15px;
    border-radius: 50%;
    position: relative;
    top: 97%;
}
</style>
<script setup>
    import {ref} from 'vue'

    defineProps({
    msg: {
        type: String,
        required: true,
     },
    })
    const posicion = ref(97)
    const bolita = document.querySelector("#bolita")

    const subir = () => {
        if (posicion.value==0){

        } else {
            posicion.value -= 7
            bolita.style.top = posicion.value + '%'
        }
    }
    const bajar = () => {
        if (posicion.value==97){

        } else {
            posicion.value += 7
            bolita.style.top -= posicion.value + '%'
        }
    }
</script>