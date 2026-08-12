<script setup>
import { computed, onMounted, ref } from 'vue'

const todos = ref([])
const newTodo = ref('')
const loading = ref(false)
const error = ref('')

const remainingCount = computed(() => todos.value.filter((todo) => !todo.completed).length)

async function loadTodos() {
  loading.value = true
  error.value = ''

  try {
    const response = await fetch('/api/todos')
    if (!response.ok) {
      throw new Error('Failed to load todos')
    }
    todos.value = await response.json()
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

async function addTodo() {
  const title = newTodo.value.trim()
  if (!title) {
    return
  }

  error.value = ''

  try {
    const response = await fetch('/api/todos', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ title, completed: false })
    })

    if (!response.ok) {
      throw new Error('Failed to add todo')
    }

    todos.value.push(await response.json())
    newTodo.value = ''
  } catch (err) {
    error.value = err.message
  }
}

async function toggleTodo(todo) {
  await updateTodo({ ...todo, completed: !todo.completed })
}

async function updateTodo(todo) {
  error.value = ''

  try {
    const response = await fetch(`/api/todos/${todo.id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(todo)
    })

    if (!response.ok) {
      throw new Error('Failed to update todo')
    }

    const savedTodo = await response.json()
    const index = todos.value.findIndex((item) => item.id === savedTodo.id)
    todos.value[index] = savedTodo
  } catch (err) {
    error.value = err.message
  }
}

async function deleteTodo(todoId) {
  error.value = ''

  try {
    const response = await fetch(`/api/todos/${todoId}`, { method: 'DELETE' })
    if (!response.ok) {
      throw new Error('Failed to delete todo')
    }

    todos.value = todos.value.filter((todo) => todo.id !== todoId)
  } catch (err) {
    error.value = err.message
  }
}

onMounted(loadTodos)
</script>

<template>
  <main class="app-shell">
    <section class="todo-card">
      <div class="hero">
        <p class="eyebrow">Java + Vue + H2</p>
        <h1>Todo App</h1>
        <p class="summary">
          {{ remainingCount }} item{{ remainingCount === 1 ? '' : 's' }} left
        </p>
      </div>

      <form class="todo-form" @submit.prevent="addTodo">
        <input
          v-model="newTodo"
          type="text"
          maxlength="200"
          placeholder="Add a new task..."
          aria-label="New todo title"
        />
        <button type="submit">Add</button>
      </form>

      <p v-if="error" class="error">{{ error }}</p>
      <p v-if="loading" class="empty">Loading todos...</p>

      <ul v-else-if="todos.length" class="todo-list">
        <li v-for="todo in todos" :key="todo.id" :class="{ completed: todo.completed }">
          <label>
            <input
              type="checkbox"
              :checked="todo.completed"
              @change="toggleTodo(todo)"
            />
            <span>{{ todo.title }}</span>
          </label>
          <button class="delete-button" type="button" @click="deleteTodo(todo.id)">
            Delete
          </button>
        </li>
      </ul>

      <p v-else class="empty">No todos yet. Add your first one.</p>
    </section>
  </main>
</template>
