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
const joke = ref('')

onMounted(() => {
  randomJoke()
})
async function randomJoke() {
  await axios.get('https://dumbapis.com/joke')
    .then(response => {
      console.log(response.data.joke)
      joke.value = response.data.joke;
    })
    .catch(error => {
      console.error(error)
    })
}

</script>
