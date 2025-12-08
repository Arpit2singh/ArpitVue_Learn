<style scoped>

</style>

<template>

<section id="workout-card" >
    <div>
        <div>
             <p>Day {{ selectedWorkout < 9 ? '0' + selectedWorkout : selectedWorkout}}</p>
             <i class="fa-solid fa-dumbell" ></i>
        </div>
        <h2>
                {{ 'Push' }} Workout
        </h2>
    </div>
    <div class="workout-grid">
        <h4 class="grid-name">Warmup</h4>
    </div> 
    <div style="display: flex; overflow-x: auto; " >
        <div>warmup</div>
        <div v-for="(w , widx) in workoutProgram" :key="widx" class="card" >
              <div v-for="(s , sidx) in w" :key="sidx">
                        <span v-for="(value , valueidx) in s" :key="valueidx">{{ value.name }}</span>
              </div>
        </div>
    </div>

</section>

</template>

<script setup>
import { workoutProgram } from '@/utils';
const selectedWorkout = 4 ; 
console.log(workoutProgram)
</script>
