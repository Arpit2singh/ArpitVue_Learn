<script setup></script>

<template >
  <div style="display: flex; justify-content: center; flex-direction: column; align-items: center; height:100vh; width: 100vw; "  >
  <header class="app-header">
    <h2 class="text-gradient">hello buddy</h2>
  </header>

  <main class="app-main">
    <slot/>
  </main>

  <footer class="app-footer">

   
      <div style="display: flex; justify-content: center; align-items: center; flex-direction: column; "> 
        <h2 class="text-gradient">jhalak dhiklaja   </h2>
      <a href="https://github.com/Arpit2singh" target="_blank" class="glow-border">
  created by Arpit
</a>

      </div>
 
  </footer>
  </div>
</template>


<style scoped>
  .glow-border {
  height: 70px;
  width: 80px;
  border: 2px solid #00eaff;

  background: transparent;
  display: inline-flex;
  justify-content: center;
  align-items: center;
  transition: 0.3s ease;
  color: #00eaff;
  text-decoration: none;
  border-radius: 6px;
}

.glow-border:hover {
  box-shadow: 0 0 10px #00eaff, 0 0 20px #00eaff;
}

/* Layout: make sure blocks come one below another */
.app-header,
.app-main,
.app-footer {
  display: block;       /* 🔥 fix: block elements vertically stack */
  padding: 1rem;
  width: 100%;
 
  margin: 0 auto;
}

/* Header Styling */
.app-header {
  background: linear-gradient(135deg, #00d8ff, #0096ff);
  border-radius: 10px;
  text-align: center;
 
  color: #002533;
}

/* Footer */
.app-footer {
  text-align: center;
  padding: 2rem 0;
  color: #c3c7ce;
}

/* Gradient Text */
.text-gradient {
  background: linear-gradient(90deg, #ff00e0, #00eaff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  font-weight: 700;
}
</style>