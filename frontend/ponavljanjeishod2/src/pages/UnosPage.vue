<template>
  <div class="q-pa-md">
    <div class="q-gutter-md" style="max-width: 300px">

        <q-input filled v-model="ime" label="Ime" />
        <q-input filled v-model="prezime" label="Prezime" />
        <q-btn @click="onSubmit" color="white" text-color="black" label="Spremi" />
    
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const ime = ref(null)
const prezime = ref(null)

function onSubmit() {
  console.log('Submitted information:')
  console.log('Ime:', ime.value)
  console.log('Prezime:', prezime.value)
}
</script>