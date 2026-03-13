<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4 display-4 fw-bold text-primary">Моя коллекция</h1>
    
    <!-- Форма добавления элемента -->
    <div class="row justify-content-center mb-5">
      <div class="col-md-8">
        <div class="card shadow-sm">
          <div class="card-header bg-primary text-white">
            <h5 class="mb-0">Добавить новый предмет</h5>
          </div>
          <div class="card-body">
            <form @submit.prevent="addItem" class="row g-3">
              <div class="col-md-6">
                <label for="itemName" class="form-label">Название</label>
                <input
                  v-model="newItem.name"
                  type="text"
                  class="form-control"
                  id="itemName"
                  required
                  placeholder="Введите название"
                >
              </div>
              
              <div class="col-md-6">
                <label for="itemCategory" class="form-label">Категория</label>
                <select v-model="newItem.category" class="form-select" id="itemCategory" required>
                  <option value="">Выберите категорию</option>
                  <option value="Книги">Книги</option>
                  <option value="Фильмы">Фильмы</option>
                  <option value="Музыка">Музыка</option>
                  <option value="Игры">Игры</option>
                  <option value="Другое">Другое</option>
                </select>
              </div>
              
              <div class="col-12">
                <label for="itemDescription" class="form-label">Описание</label>
                <textarea
                  v-model="newItem.description"
                  class="form-control"
                  id="itemDescription"
                  rows="2"
                  placeholder="Краткое описание"
                ></textarea>
              </div>
              
              <div class="col-12">
                <label for="itemImage" class="form-label">URL изображения (необязательно)</label>
                <input
                  v-model="newItem.imageUrl"
                  type="url"
                  class="form-control"
                  id="itemImage"
                  placeholder="https://example.com/image.jpg"
                >
              </div>
              
              <div class="col-12">
                <button type="submit" class="btn btn-primary">
                  <i class="bi bi-plus-circle me-2"></i>Добавить в коллекцию
                </button>
              </div>
            </form>
          </div>
        </div>
      </div>
    </div>

    <!-- Управление коллекцией -->
    <div class="row mb-4 align-items-center">
      <div class="col-md-6">
        <h3 class="text-secondary">Мои предметы ({{ filteredItems.length }})</h3>
      </div>
      <div class="col-md-6">
        <div class="d-flex gap-2 justify-content-md-end">
          <!-- Поиск -->
          <div class="input-group" style="max-width: 250px;">
            <span class="input-group-text bg-light">
              <i class="bi bi-search"></i>
            </span>
            <input
              v-model="searchQuery"
              type="text"
              class="form-control"
              placeholder="Поиск..."
            >
          </div>
          
          <!-- Сортировка -->
          <select v-model="sortBy" class="form-select" style="max-width: 180px;">
            <option value="name">По названию</option>
            <option value="category">По категории</option>
            <option value="newest">Сначала новые</option>
            <option value="oldest">Сначала старые</option>
          </select>
        </div>
      </div>
    </div>

    <!-- Сетка карточек -->
    <div class="row g-4">
      <div
        v-for="item in filteredAndSortedItems"
        :key="item.id"
        class="col-sm-6 col-lg-4 col-xl-3"
      >
        <div class="card h-100 shadow-sm hover-card">
          <!-- Изображение -->
          <div v-if="item.imageUrl" class="card-img-top-wrapper" style="height: 200px; overflow: hidden;">
            <img 
              :src="item.imageUrl" 
              class="card-img-top h-100 w-100" 
              :alt="item.name"
              style="object-fit: cover;"
              @error="handleImageError"
            >
          </div>
          <div v-else class="card-img-top bg-light d-flex align-items-center justify-content-center" style="height: 200px;">
            <i class="bi bi-image text-secondary" style="font-size: 3rem;"></i>
          </div>
          
          <!-- Тело карточки -->
          <div class="card-body d-flex flex-column">
            <div class="d-flex justify-content-between align-items-start mb-2">
              <h5 class="card-title mb-0">{{ item.name }}</h5>
              <span class="badge bg-primary">{{ item.category }}</span>
            </div>
            
            <p class="card-text text-muted small mb-3">
              {{ item.description || 'Нет описания' }}
            </p>
            
            <div class="mt-auto d-flex justify-content-between align-items-center">
              <small class="text-secondary">
                <i class="bi bi-clock me-1"></i>
                {{ formatDate(item.dateAdded) }}
              </small>
              <button
                @click="removeItem(item.id)"
                class="btn btn-outline-danger btn-sm"
                title="Удалить"
              >
                <i class="bi bi-trash"></i>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Сообщение, если коллекция пуста -->
    <div v-if="filteredItems.length === 0" class="text-center py-5">
      <i class="bi bi-collection text-secondary" style="font-size: 4rem;"></i>
      <p class="lead text-secondary mt-3">Коллекция пуста. Добавьте первый предмет!</p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Состояние приложения
const items = ref([])
const searchQuery = ref('')
const sortBy = ref('newest')

const newItem = ref({
  name: '',
  category: '',
  description: '',
  imageUrl: ''
})

// Добавление нового элемента
const addItem = () => {
  items.value.push({
    id: Date.now(),
    ...newItem.value,
    dateAdded: new Date().toISOString()
  })
  
  // Сброс формы
  newItem.value = {
    name: '',
    category: '',
    description: '',
    imageUrl: ''
  }
}

// Удаление элемента
const removeItem = (id) => {
  items.value = items.value.filter(item => item.id !== id)
}

// Фильтрация по поиску
const filteredItems = computed(() => {
  if (!searchQuery.value) return items.value
  
  const query = searchQuery.value.toLowerCase()
  return items.value.filter(item => 
    item.name.toLowerCase().includes(query) ||
    item.description?.toLowerCase().includes(query) ||
    item.category.toLowerCase().includes(query)
  )
})

// Сортировка элементов
const filteredAndSortedItems = computed(() => {
  const filtered = filteredItems.value
  
  switch (sortBy.value) {
    case 'name':
      return [...filtered].sort((a, b) => a.name.localeCompare(b.name))
    case 'category':
      return [...filtered].sort((a, b) => a.category.localeCompare(b.category))
    case 'oldest':
      return [...filtered].sort((a, b) => new Date(a.dateAdded) - new Date(b.dateAdded))
    case 'newest':
    default:
      return [...filtered].sort((a, b) => new Date(b.dateAdded) - new Date(a.dateAdded))
  }
})

// Форматирование даты
const formatDate = (dateString) => {
  const date = new Date(dateString)
  return new Intl.DateTimeFormat('ru-RU', {
    day: '2-digit',
    month: '2-digit',
    year: 'numeric'
  }).format(date)
}

// Обработка ошибок загрузки изображений
const handleImageError = (event) => {
  event.target.style.display = 'none'
  event.target.parentElement.innerHTML = '<i class="bi bi-image text-secondary" style="font-size: 3rem;"></i>'
}
</script>

<style>
/* Дополнительные стили поверх Bootstrap */
.hover-card {
  transition: transform 0.2s, box-shadow 0.2s;
  cursor: pointer;
}

.hover-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.15) !important;
}

.card-img-top-wrapper {
  background-color: #f8f9fa;
  border-bottom: 1px solid rgba(0, 0, 0, 0.125);
}

@import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
</style>