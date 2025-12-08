<style scoped>

</style>

<template>
<section id="dashboard" >
    <div class="card tip-container" >
    <h2>Welcome yo yo Arpit</h2>
     <div style="font-weight: 900; font-size: 30px ; ">Daily Tip</div>
    <div>Inject the Tip</div>
    <div class="text-gradient" >{{ gymHealthFacts[num] }}</div>
    <div> <Grid/> </div>
    </div>
   

</section>
</template>

<script setup>
import { gymHealthFacts } from '@/utils';
import Grid from '../Grid.vue';
console.log(gymHealthFacts)
const num = Math.floor(Math.random() * gymHealthFacts.length) ; 
console.log(num)
</script>
