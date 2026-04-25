<script setup>
  defineProps({
    id: Number,
    title: String,
    author: String,
    category: String
  })
</script>

<template>
  <div class="bookDetail">
  <h3>{{ title }}</h3>
    <p>id: <strong>{{ id }}</strong></p>
  <p>Автор: {{ author }}</p>
  <p>Категория: {{ category }}</p>
  </div>
</template>

<style scope>

</style>