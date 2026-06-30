<template>
  <div class="container">
    <h1>Todo List</h1>

    <div class="input-row">
      <input
        v-model="newTodo"
        @keyup.enter="addTodo"
        placeholder="Add a new task..."
        class="input"
      />
      <button @click="addTodo" class="btn-add">Add</button>
    </div>

    <div class="filters">
      <button
        v-for="f in filters"
        :key="f"
        @click="filter = f"
        :class="['btn-filter', { active: filter === f }]"
      >
        {{ f }}
      </button>
    </div>

    <ul class="todo-list">
      <li
        v-for="todo in filteredTodos"
        :key="todo.id"
        :class="['todo-item', { done: todo.done }]"
      >
        <input type="checkbox" v-model="todo.done" />
        <span class="todo-text">{{ todo.text }}</span>
        <button @click="removeTodo(todo.id)" class="btn-remove">✕</button>
      </li>
    </ul>

    <p v-if="todos.length === 0" class="empty">No tasks yet. Add one above!</p>

    <p class="summary" v-if="todos.length > 0">
      {{ todos.filter(t => t.done).length }} / {{ todos.length }} completed
    </p>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const todos = ref([])
const newTodo = ref('')
const filter = ref('All')
const filters = ['All', 'Active', 'Done']
let nextId = 1

function addTodo() {
  const text = newTodo.value.trim()
  if (!text) return
  todos.value.push({ id: nextId++, text, done: false })
  newTodo.value = ''
}

function removeTodo(id) {
  todos.value = todos.value.filter(t => t.id !== id)
}

const filteredTodos = computed(() => {
  if (filter.value === 'Active') return todos.value.filter(t => !t.done)
  if (filter.value === 'Done') return todos.value.filter(t => t.done)
  return todos.value
})
</script>

<style scoped>
.container {
  max-width: 500px;
  margin: 60px auto;
  padding: 0 16px;
  font-family: system-ui, sans-serif;
}

h1 {
  text-align: center;
  margin-bottom: 24px;
  font-size: 2rem;
}

.input-row {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}

.input {
  flex: 1;
  padding: 10px 14px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 1rem;
  outline: none;
}

.input:focus {
  border-color: #646cff;
}

.btn-add {
  padding: 10px 20px;
  background: #646cff;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
}

.btn-add:hover {
  background: #535bf2;
}

.filters {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}

.btn-filter {
  padding: 6px 14px;
  border: 1px solid #ccc;
  border-radius: 6px;
  background: white;
  cursor: pointer;
  font-size: 0.9rem;
}

.btn-filter.active {
  background: #646cff;
  color: white;
  border-color: #646cff;
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 14px;
  border: 1px solid #eee;
  border-radius: 8px;
  margin-bottom: 8px;
  background: #fafafa;
}

.todo-item.done .todo-text {
  text-decoration: line-through;
  color: #aaa;
}

.todo-text {
  flex: 1;
  font-size: 1rem;
}

.btn-remove {
  background: none;
  border: none;
  color: #ccc;
  cursor: pointer;
  font-size: 1rem;
  padding: 0 4px;
}

.btn-remove:hover {
  color: #f55;
}

.empty {
  text-align: center;
  color: #aaa;
  margin-top: 24px;
}

.summary {
  text-align: center;
  color: #888;
  margin-top: 16px;
  font-size: 0.9rem;
}
</style>
