<template>
  <div class="container">
    <h1>Форма регистрации</h1>

    <input v-model="name" placeholder="Ваше имя" />
    <input v-model="email" placeholder="Email" />

    <button @click="showData">Показать данные</button>

    <label>
      <input type="checkbox" v-model="showMessage" />
      Показать сообщение
    </label>

    <p v-if="showMessage">Добро пожаловать, {{ name || "гость" }}!</p>

    <h3>Любимый язык программирования:</h3>

    <label>
      <input type="radio" value="JavaScript" v-model="favoriteLang" />
      JavaScript
    </label>

    <label>
      <input type="radio" value="Python" v-model="favoriteLang" />
      Python
    </label>

    <label>
      <input type="radio" value="Java" v-model="favoriteLang" />
      Java
    </label>

    <p>Вы выбрали: {{ favoriteLang }}</p>
  </div>
</template>

<script setup>
import { ref } from "vue";

const name = ref("");
const email = ref("");
const showMessage = ref(false);
const favoriteLang = ref("JavaScript");

const showData = () => {
  console.log("Имя:", name.value);
  console.log("Email:", email.value);
};
</script>

<style scoped>
.container {
  max-width: 500px;
  margin: 40px auto;
  display: flex;
  flex-direction: column;
  gap: 12px;
  font-family: Arial, sans-serif;
}

input {
  padding: 8px;
}

button {
  padding: 10px;
  cursor: pointer;
}
</style>
