<template>
  <div class="container mt-5">
    <h1 class="mb-4">About Me</h1>

    <p>My name is Oleg, backend developer.</p>

    <h2 class="mt-4">My Project</h2>
    <p>
      My application will help you successfully create notes and subtasks and never forget anything.
    </p>

    <h2 class="mt-4">Contacts</h2>
    <ul class="text-center">
      <li>
        <a href="tel:+79999991122">+7 (999) 999-11-22</a>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
</script>

<style scoped>
.avatar {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  margin-right: 10px;
}

ul {
  list-style-type: none;
  padding: 0;
}

ul li {
  display: inline-block;
  margin: 10px;
}

ul li a {
  display: flex;
  flex-direction: column;
  align-items: center;
}
</style>