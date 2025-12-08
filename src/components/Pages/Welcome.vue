
<script setup>
import Layout from '../Layout/Layout.vue';
</script>

<template>
      
<section id="welcome" >
    <div class="benefits" >
      <h2>Complete the Program<br/>if you want---</h2>
      <div>
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Excepturi, ab.</p>
        <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit. Perferendis, magni.</p>
        <p>Lorem, ipsum dolor sit amet consectetur adipisicing elit.</p>
      </div>
    </div>
    <div>
           <h2>the Training Plan</h2>
           <p>the Training plan follows a structure know as the <strong>Bro Splits</strong> </p>
           <h5><i>Push &rarr; Pull &rarr; Legs &rarr; Repeat </i></h5>
    </div>
    <div class="card" >
        <h3>
         <h3>Your Challenge</h3>
         <p>Complete all the workout and track your progress along the way!</p>
         <p>Do you wanna Accept!!</p>
         <button>Begin &rarr;</button>
        </h3>
    </div>

</section>

</template>

<style scoped>
#welcome,.card,.benefits{

    display: flex;
    flex-direction: column;
}
#welcome{
  
    gap : 1.5rem , 

}
.benefits{
color: green;
    gap: 1rem;
}
</style>