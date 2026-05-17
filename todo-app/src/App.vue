<template>
  <div class="app">
    <h1>📝 Список задач</h1>
    
    <form @submit.prevent="handleSubmit" class="add-form">
      <input 
        v-model="newTodo" 
        type="text" 
        placeholder="Введите новую задачу..."
        class="todo-input"
      />
      <button type="submit" class="add-btn">Добавить</button>
    </form>

    <div class="stats">
      <span>Всего: {{ store.stats.total }}</span>
      <span>Активные: {{ store.stats.active }}</span>
      <span>Завершённые: {{ store.stats.completed }}</span>
    </div>

    <div class="filters">
      <button 
        v-for="f in filters" 
        :key="f.value"
        @click="store.setFilter(f.value)"
        :class="{ active: store.filter === f.value }"
        class="filter-btn"
      >
        {{ f.label }}
      </button>
      <button 
        v-if="store.stats.completed > 0"
        @click="store.clearCompleted"
        class="clear-btn"
      >
        Очистить завершённые
      </button>
    </div>

    <ul class="todo-list" v-if="store.filteredTodos.length > 0">
      <li 
        v-for="todo in store.filteredTodos" 
        :key="todo.id"
        :class="{ completed: todo.completed }"
        class="todo-item"
      >
        <input 
          type="checkbox" 
          :checked="todo.completed"
          @change="store.toggleTodo(todo.id)"
        />
        <span class="todo-text">{{ todo.text }}</span>
        <button @click="store.removeTodo(todo.id)" class="delete-btn">✕</button>
      </li>
    </ul>
    <p v-else class="empty">Нет задач</p>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useTodoStore } from './stores/todo'

const store = useTodoStore()
const newTodo = ref('')

const filters = [
  { label: 'Все', value: 'all' as const },
  { label: 'Активные', value: 'active' as const },
  { label: 'Завершённые', value: 'completed' as const }
]

const handleSubmit = () => {
  store.addTodo(newTodo.value)
  newTodo.value = ''
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #f5f5f5;
}

.app {
  max-width: 800px;
  margin: 30px auto;
  padding: 40px;
  background: white;
  border-radius: 15px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 40px;
  font-size: 36px;
}

.add-form {
  display: flex;
  gap: 15px;
  margin-bottom: 30px;
}

.todo-input {
  flex: 1;
  padding: 16px 20px;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 18px;
  outline: none;
  transition: border-color 0.3s;
}

.todo-input:focus {
  border-color: #4CAF50;
}

.add-btn {
  padding: 16px 35px;
  background: #4CAF50;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 18px;
  cursor: pointer;
  transition: background 0.3s;
}

.add-btn:hover {
  background: #45a049;
}

.stats {
  display: flex;
  justify-content: space-around;
  padding: 20px;
  background: #f9f9f9;
  border-radius: 8px;
  margin-bottom: 25px;
  font-size: 18px;
  color: #333;
  font-weight: bold;
}

.filters {
  display: flex;
  gap: 15px;
  margin-bottom: 25px;
  flex-wrap: wrap;
}

.filter-btn {
  padding: 12px 24px;
  border: 2px solid #ddd;
  background: white;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 16px;
}

.filter-btn:hover {
  background: #f0f0f0;
}

.filter-btn.active {
  background: #4CAF50;
  color: white;
  border-color: #4CAF50;
}

.clear-btn {
  padding: 12px 24px;
  border: 2px solid #ff4444;
  background: white;
  color: #ff4444;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 16px;
  margin-left: auto;
}

.clear-btn:hover {
  background: #ff4444;
  color: white;
}

.todo-list {
  list-style: none;
}

.todo-item {
  display: flex;
  align-items: center;
  padding: 20px;
  border-bottom: 2px solid #eee;
  gap: 15px;
  transition: background 0.3s;
}

.todo-item:hover {
  background: #f9f9f9;
}

.todo-text {
  flex: 1;
  font-size: 18px;
  color: #000;
  font-weight: 500;
}

.todo-item.completed .todo-text {
  text-decoration: line-through;
  color: #999;
  font-weight: normal;
}

.todo-item input[type="checkbox"] {
  width: 24px;
  height: 24px;
  cursor: pointer;
  accent-color: #4CAF50;
}

.delete-btn {
  background: none;
  border: none;
  color: #ff4444;
  font-size: 24px;
  cursor: pointer;
  padding: 8px 15px;
  border-radius: 5px;
  transition: background 0.3s;
}

.delete-btn:hover {
  background: #ffebee;
}

.empty {
  text-align: center;
  color: #999;
  padding: 40px;
  font-size: 20px;
}
</style>