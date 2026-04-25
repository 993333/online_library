<script setup>

import BookItem from "@/components/BookItem.vue";
import {computed} from "vue";
const props = defineProps({
  books: {
    type: Array,
    required: true,
    validator: (value) => {
      return value.every(book => book.id && book.title && book.author && book.category)
    }
  },
  selectedCategory: {
    type: String,
    default: ''
  }
})

const filteredBooks = computed(() => {
  if (!props.selectedCategory) {
    return props.books
  }
  return props.books.filter(book => book.category === props.selectedCategory)
})
</script>

<template>
  <div>
    <h2>Список книг</h2>
      <BookItem
          v-for="book in filteredBooks"
          :key="book.id"
          :book="book"
      />

  </div>
</template>

<style scoped>

</style>