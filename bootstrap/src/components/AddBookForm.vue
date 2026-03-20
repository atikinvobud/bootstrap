<template>
  <form @submit.prevent="handleSubmit" class="mb-4">
    <div class="row g-2">
      <div class="col-md-4">
        <input
          v-model="formData.title"
          type="text"
          class="form-control"
          placeholder="Название книги"
          required
        />
      </div>
      <div class="col-md-4">
        <input
          v-model="formData.author"
          type="text"
          class="form-control"
          placeholder="Автор"
          required
        />
      </div>
      <div class="col-md-3">
        <select v-model="formData.genre" class="form-select" required>
          <option value="">Выберите жанр</option>
          <option value="Роман">Роман</option>
          <option value="Фантастика">Фантастика</option>
          <option value="Детектив">Детектив</option>
          <option value="Научная">Научная</option>
          <option value="Поэзия">Поэзия</option>
        </select>
      </div>
      <div class="col-md-1 d-grid">
        <button type="submit" class="btn btn-primary">Добавить</button>
      </div>
    </div>
  </form>
</template>

<script setup>
import { reactive } from 'vue'

const emit = defineEmits(['add-book'])

const formData = reactive({
  title: '',
  author: '',
  genre: ''
})

const handleSubmit = () => {
  emit('add-book', { ...formData })
  formData.title = ''
  formData.author = ''
  formData.genre = ''
}
</script>