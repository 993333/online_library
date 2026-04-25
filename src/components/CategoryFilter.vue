<script setup>
defineProps({
  modelValue:{
    type: String,
    default: ''
  }
})
defineEmits(['update:modelValue'])
</script>

<template>
  <div class="category-filter">
    <select :value="modelValue" @change="$emit('update:modelValue', $event.target.value)">
      <option disabled value="">Выберите категорию для фильтра</option>
      <option>Программирование</option>
      <option>Техническая</option>
      <option>Художественная</option>
      <option>Фантастика</option>
      <option>Документальная</option>
    </select>
  </div>
</template>

<style scoped>

</style>