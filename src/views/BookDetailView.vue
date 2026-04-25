<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const book = ref(null)
const books = [
  { id: 1, title: '1984', author: 'Оруэлл', category: 'Художественная' },
  { id: 2, title: 'Чистый код', author: 'Роберт Мартин', category: 'Программирование' },
  { id: 3, title: 'Дискретная математика', author: 'Горбунов В.А.', category: 'Техническая' },
]
onMounted(() => {
  const bookId = parseInt(route.params.id)
  book.value = books.find(b => b.id === bookId)
})
</script>

<template>
<div v-if="book">
  <h2>{{ book.title }}</h2>
  <p>id: {{ book.id }}</p>
  <p>Автор: {{ book.author }}</p>
  <p>Категория: {{ book.category }}</p>
  <button @click="$router.back()">Назад</button>
</div>
  <div v-else>
    <p>Книга не найдена</p>
  </div>
</template>

<style scoped>

</style>