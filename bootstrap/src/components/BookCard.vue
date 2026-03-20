<template>
  <div :class="['card h-100', book.completed ? 'border-success' : '']">
    <div class="card-body d-flex flex-column">
      <h5 class="card-title d-flex justify-content-between align-items-center">
        {{ book.title }}
        <button
          class="btn btn-sm"
          :class="book.favorite ? 'btn-warning' : 'btn-outline-secondary'"
          @click="$emit('toggle-favorite')"
        >
          ★
        </button>
      </h5>
      <p class="card-text text-muted mb-2">{{ book.author }}</p>
      <span class="badge bg-info mb-2">{{ book.genre }}</span>

      <div v-if="book.completed" class="mb-2">
        <span
          v-for="star in 5"
          :key="star"
          @click="$emit('rate', star)"
          class="me-1"
          style="cursor:pointer; color:gold; font-size:1.2rem"
        >
          {{ star <= book.rating ? '★' : '☆' }}
        </span>
      </div>

      <div class="mt-auto d-flex justify-content-between">
        <button
          class="btn btn-sm"
          :class="book.completed ? 'btn-secondary' : 'btn-success'"
          @click="$emit('toggle')"
        >
          {{ book.completed ? 'Прочитано' : 'Отметить прочитанной' }}
        </button>
        <button class="btn btn-sm btn-danger" @click="$emit('delete')">Удалить</button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps(['book'])
defineEmits(['toggle', 'delete', 'rate', 'toggle-favorite'])
</script>