<script setup>
import { reactive } from "vue";
const emit = defineEmits(['addBook'])
const newBook = reactive({
  title: '',
  author: '',
  category: 'Программирование'
})
const submitForm = () => {
  if (!newBook.title || !newBook.author) return
  emit('addBook', {
    title: newBook.title,
    author: newBook.author,
    category: newBook.category
  })
}
</script>

<template>
<form @submit.prevent="submitForm">
  <input v-model="newBook.title" placeholder="Название">
  <input v-model="newBook.author" placeholder="Автор">
  <select v-model="newBook.category">
    <option disabled value="">Выберите категорию</option>
    <option>Программирование</option>
    <option>Техническая</option>
    <option>Художественная</option>
    <option>Фантастика</option>
    <option>Документальная</option>
  </select>  <button type="submit">Добавить книгу</button>
</form>
</template>

<style scoped>

</style>