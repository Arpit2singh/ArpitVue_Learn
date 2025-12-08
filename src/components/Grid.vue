<style scoped>

</style>

<template>
<section id="grid" >
    <button v-for="(workout, workoutIdx) in Object.keys(workoutProgram)" key="workoutIdx"  class="card-button plan-card" >
        <div>
            <p>Day {{ workoutIdx < 9 ? '0' + (workoutIdx + 1)   :workoutIdx + 1 }} </p>
            <p>
                <i class="fa-solid fa-dumbell" ></i>
                <i class="fa-solid fa-weight-hanging" ></i>
                <i class="fa-solid fa-bolt" ></i>
            </p>
        </div>
        <h3>{{ workoutTypes[workoutIdx % 3] }}</h3>
    </button>
</section>
</template>

<script setup> 
import { workoutProgram } from '@/utils';
console.log(workoutProgram)
const workoutTypes = ['Push' , 'Pull' , 'Legs']
</script>
