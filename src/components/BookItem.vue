<script setup>
import { RouterLink } from 'vue-router'
defineProps({
  book: {
    type: Object,
    required: true,
    validator: (value) => {
      return value.id && value.title && value.author && value.category
    }
  }
})
</script>

<template>
  <div class="book-item">
    <div class="book-info">
      <h3>{{ book.title }}</h3>
      <p><strong>ID книги:</strong> {{ book.id }}</p>
      <p><strong>Автор:</strong> {{ book.author }}</p>
      <p><strong>Категория:</strong> {{ book.category }}</p>
    </div>

    <div class="book-actions">
      <RouterLink :to="`/book/${book.id}`" class="detail-link">
        <button>Подробнее</button>
      </RouterLink>
    </div>
  </div>
</template>

<style scoped>

</style>