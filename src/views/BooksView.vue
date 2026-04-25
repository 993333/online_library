<script setup>
import {ref,computed} from "vue";
import AddBook from "@/components/AddBook.vue";
import CategoryFilter from "@/components/CategoryFilter.vue";
import BookList from "@/components/BookList.vue";
const books = ref([
  { id: 1, title: '1984', author: 'Оруэлл', category: 'Художественная' },
  { id: 2, title: 'Чистый код', author: 'Роберт Мартин', category: 'Программирование' },
  { id: 3, title: 'Дискретная математика', author: 'Горбунов В.А.', category: 'Техническая' },
])

const selectedCategory = ref('')
const filteredBooks = computed(() => {
  if (!selectedCategory.value) return books.value
  return books.value.filter(book => book.category === selectedCategory.value)
})

const addNewBook = (bookWithoutId) => {
  const nextId = books.value.length === 0 ? 0 : Math.max(...books.value.map(b => b.id)) + 1

  const bookWithId = {
    id: nextId,
    title: bookWithoutId.title,
    author: bookWithoutId.author,
    category: bookWithoutId.category
  }
  books.value.push(bookWithId)
}
</script>

<template>
  <CategoryFilter v-model="selectedCategory" />
  <AddBook @addBook="addNewBook"/>
  <BookList :books="books" :selectedCategory="selectedCategory" />

</template>

<style scoped>

</style>