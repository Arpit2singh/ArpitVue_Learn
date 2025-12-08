<!-- 
<script setup>

import { ref } from 'vue';

const product = ref('Lemon Rice') ; 
const description = ref( 'If you want, I can explain why (float)(a / b) behaves differently than (float)a / b with a step-by-step memory and type explanation.Do you want me to do that?' )
const image = ref('https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTLqBvMKo40KrHWnrfC4vU-l49kdF2gTMKXlw&s')
const flag = ref(false)
const num = ref(0)

const sizes = [1 , 2 , 3 , 4] ; 
const shoesSize = ref(sizes)
</script>

<template>
<div>
  {{product}}
  {{description}}
  <div>
    <img v-bind:src="image" />
  </div>
  <div>
    <p v-if="flag" >Lemon rice kahaoge</p>
    <p v-else-if="num >= 10 " >dekha kamal </p>
    <p v-else="flag" >kuch mat khao</p>
    <button @click="num++">click :: {{ num }}</button>
  </div>
  <div>
    <li>
      <ul>
        <div v-for="value in shoesSize" > {{value}}</div>

      </ul>
    </li>
  </div>
  <div style="display: flex; gap: 20px;" >
  <button style="height: 100px; width: 200px;" @mouseover="num++" >{{ num }}</button>
  <button style="height: 100px; width: 200px;" @mouseover="num--">{{ num }}</button>
  </div>
</div>
</template> -->

<script setup >
import Layout from './components/Layout/Layout.vue';
import Welcome from './components/Pages/Welcome.vue';
import Dashboard from './components/Pages/Dashboard.vue';
import Workout from './components/Pages/Workout.vue';
const selectedDisplay = 3 ; 
</script>

<template>
  <div style="background-color: #222; height: 100vh; width:100vw "  >
  <Layout>
    <Welcome v-if="selectedDisplay == 1"  />
    <Dashboard v-else-if="selectedDisplay == 2"  />
    <Workout v-else-if="selectedDisplay == 3"  />
  </Layout>
</div>
</template>

<style scoped ></style>