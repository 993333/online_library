<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div id="app">
    <header>
      <h1>Онлайн-библиотека</h1>
      <nav>
        <RouterLink to="/">Главная</RouterLink>
        <RouterLink to="/books">Список книг</RouterLink>
      </nav>
    </header>

    <main>
      <RouterView />
    </main>
  </div>
</template>


