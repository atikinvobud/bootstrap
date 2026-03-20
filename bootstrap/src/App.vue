<template>
  <div class="container my-5">
    <header class="text-center mb-4">
      <h1 class="display-4">Менеджер книг</h1>
      <p class="text-muted">Управляй своей библиотекой</p>
    </header>

    <AddBookForm @add-book="addBook" />

    <BookFilters
      :search-query="searchQuery"
      :filter="currentFilter"
      :books="books"
      @update:search-query="searchQuery = $event"
      @update:filter="currentFilter = $event"
    />

    <div v-if="filteredBooks.length === 0" class="text-center py-5 text-muted">
      <h2 class="mb-3">📚 Книги не найдены</h2>
      <p>Добавьте первую книгу или измените параметры поиска</p>
    </div>

    <div class="row">
      <div
        v-for="book in filteredBooks"
        :key="book.id"
        class="col-md-4 mb-3"
      >
        <BookCard
          :book="book"
          @toggle="toggleBook(book.id)"
          @delete="deleteBook(book.id)"
          @rate="rateBook(book.id, $event)"
          @toggle-favorite="toggleFavorite(book.id)"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import AddBookForm from './components/AddBookForm.vue'
import BookFilters from './components/BookFilters.vue'
import BookCard from './components/BookCard.vue'

const books = ref([])

const savedBooks = localStorage.getItem('books')
if (savedBooks) books.value = JSON.parse(savedBooks)

const currentFilter = ref('all')
const searchQuery = ref('')

watch(books, (newBooks) => {
  localStorage.setItem('books', JSON.stringify(newBooks))
}, { deep: true })

const addBook = (bookData) => {
  books.value.push({
    id: Date.now(),
    ...bookData,
    completed: false,
    rating: 0,
    favorite: false
  })
}

const toggleBook = (id) => {
  const book = books.value.find(b => b.id === id)
  if (book) {
    book.completed = !book.completed
    if (!book.completed) book.rating = 0
  }
}

const rateBook = (id, rating) => {
  const book = books.value.find(b => b.id === id)
  if (book && book.completed) book.rating = rating
}

const deleteBook = (id) => {
  if (confirm('Удалить книгу?')) {
    books.value = books.value.filter(b => b.id !== id)
  }
}

const toggleFavorite = (id) => {
  const book = books.value.find(b => b.id === id)
  if (book) book.favorite = !book.favorite
}

const filteredBooks = computed(() => {
  return books.value
    .filter(book => {
      if (currentFilter.value === 'unread') return !book.completed
      if (currentFilter.value === 'read') return book.completed
      return true
    })
    .filter(book => {
      if (!searchQuery.value) return true
      const query = searchQuery.value.toLowerCase()
      return book.title.toLowerCase().includes(query) ||
             book.author.toLowerCase().includes(query)
    })
})
</script>