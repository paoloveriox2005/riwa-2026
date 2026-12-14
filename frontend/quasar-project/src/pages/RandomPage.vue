<template>
  <q-page padding>
    <q-card>
      <q-card-section>
        {{ joke }}
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios';

const joke = ref('');

//let books = ref([])
onMounted(() => {
  loadJoke()
  loadBored()
})
async function loadJoke() {
  await axios.get('https://dumbapis.com/joke')
    .then(result => {
      console.log(result.data.joke);
      joke.value = result.data.joke;
    })
    .catch(error => {
      console.error(error)
    })
}
async function loadBored() {
  await axios.get('https://catfact.ninja/fact')
    .then(result => {
      console.log(result);
      joke.value = result;
    })
    .catch(error => {
      console.error(error)
    })
}

</script>
