<script setup lang="ts">
import { computed, ref, watch } from 'vue'

interface Todo {
  id: string
  title: string
  completed: boolean
}

const STORAGE_KEY = 'daily-list-todos'

function readTodos(): Todo[] {
  try {
    const saved = localStorage.getItem(STORAGE_KEY)
    if (!saved) return []

    const parsed: unknown = JSON.parse(saved)
    if (
      !Array.isArray(parsed) ||
      !parsed.every(
        (item): item is Todo =>
          typeof item === 'object' &&
          item !== null &&
          typeof item.id === 'string' &&
          item.id.length > 0 &&
          typeof item.title === 'string' &&
          item.title.trim().length > 0 &&
          typeof item.completed === 'boolean',
      )
    ) {
      return []
    }

    return parsed
  } catch (error) {
    console.error('Не удалось прочитать список задач из localStorage.', error)
    return []
  }
}

const todos = ref<Todo[]>(readTodos())
const newTodo = ref('')
const remainingCount = computed(() => todos.value.filter((todo) => !todo.completed).length)

watch(
  todos,
  (value) => {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(value))
    } catch (error) {
      console.error('Не удалось сохранить список задач в localStorage.', error)
    }
  },
  { deep: true },
)

function addTodo() {
  const title = newTodo.value.trim()
  if (!title) return

  todos.value.unshift({
    id: crypto.randomUUID(),
    title,
    completed: false,
  })
  newTodo.value = ''
}

function toggleTodo(id: string) {
  const todo = todos.value.find((item) => item.id === id)
  if (todo) todo.completed = !todo.completed
}

function deleteTodo(id: string) {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}
</script>

<template>
  <main class="page-shell">
    <div class="ambient ambient-one" aria-hidden="true"></div>
    <div class="ambient ambient-two" aria-hidden="true"></div>

    <section class="todo-app" aria-labelledby="page-title">
      <header class="app-header">
        <div class="brand-mark" aria-hidden="true">
          <svg viewBox="0 0 32 32" fill="none">
            <path d="M9 16.5 13.5 21 24 10.5" />
            <path d="M16 3.5a12.5 12.5 0 1 0 12.5 12.5" />
          </svg>
        </div>
        <span class="eyebrow">ВАШЕ ЛИЧНОЕ ПРОСТРАНСТВО</span>
        <h1 id="page-title">Дела по <span>порядку.</span></h1>
        <p class="intro">Освободите мысли — запишите то, что важно сделать.</p>
      </header>

      <form class="add-form" @submit.prevent="addTodo">
        <label class="sr-only" for="new-todo">Новая задача</label>
        <input
          id="new-todo"
          v-model="newTodo"
          type="text"
          placeholder="Например, купить цветы"
          autocomplete="off"
          maxlength="200"
        />
        <button class="add-button" type="submit" aria-label="Добавить задачу">
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path d="M12 5v14M5 12h14" />
          </svg>
          <span>Добавить</span>
        </button>
      </form>

      <div class="list-heading">
        <h2>Мои задачи</h2>
        <span class="task-count" aria-live="polite">
          {{ remainingCount }} {{ remainingCount === 1 ? 'осталась' : remainingCount > 1 && remainingCount < 5 ? 'остались' : 'осталось' }}
        </span>
      </div>

      <ul v-if="todos.length" class="todo-list">
        <li
          v-for="todo in todos"
          :key="todo.id"
          class="todo-item"
          :class="{ 'is-completed': todo.completed }"
        >
          <button
            class="check-button"
            type="button"
            :aria-label="todo.completed ? `Вернуть задачу «${todo.title}» в активные` : `Отметить задачу «${todo.title}» выполненной`"
            :aria-pressed="todo.completed"
            @click="toggleTodo(todo.id)"
          >
            <svg v-if="todo.completed" viewBox="0 0 20 20" fill="none" aria-hidden="true">
              <path d="m5 10 3.2 3.2L15.5 6" />
            </svg>
          </button>
          <span class="todo-title">{{ todo.title }}</span>
          <button
            class="delete-button"
            type="button"
            :aria-label="`Удалить задачу «${todo.title}»`"
            @click="deleteTodo(todo.id)"
          >
            <svg viewBox="0 0 20 20" fill="none" aria-hidden="true">
              <path d="M4.5 6h11M8 6V4.5h4V6m2.5 0-.6 9h-7.8L5.5 6m3 3v3.5m3-3v3.5" />
            </svg>
          </button>
        </li>
      </ul>

      <div v-else class="empty-state">
        <div class="empty-icon" aria-hidden="true">
          <svg viewBox="0 0 48 48" fill="none">
            <path d="M15 12.5h18a3 3 0 0 1 3 3v20a3 3 0 0 1-3 3H15a3 3 0 0 1-3-3v-20a3 3 0 0 1 3-3Z" />
            <path d="M19 12.5v-2a5 5 0 0 1 10 0v2m-8 9h8m-8 7h8" />
            <path d="m14 7 2-2m18 2-2-2" />
          </svg>
        </div>
        <p class="empty-title">Пока всё спокойно</p>
        <p class="empty-copy">Добавьте первую задачу — и пусть день станет чуточку яснее.</p>
      </div>

      <footer class="app-footer">
        <span class="footer-dot" aria-hidden="true"></span>
        <span>Ваш список сохраняется автоматически</span>
      </footer>
    </section>

    <p class="page-note">ОДИН ШАГ ЗА РАЗ — И ВСЁ ПОЛУЧИТСЯ</p>
  </main>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap');

:root {
  font-family: 'DM Sans', sans-serif;
  color: #24223a;
  background: #f7f6fb;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-optical-sizing: auto;
  font-weight: 400;
}

* {
  box-sizing: border-box;
}

body {
  min-width: 320px;
  min-height: 100vh;
  margin: 0;
}

button,
input {
  font: inherit;
}

button {
  -webkit-tap-highlight-color: transparent;
}

.page-shell {
  position: relative;
  display: grid;
  min-height: 100vh;
  overflow: hidden;
  place-items: center;
  padding: 64px 24px 30px;
  background:
    radial-gradient(ellipse at 50% 42%, rgba(255, 255, 255, 0.96) 0%, rgba(250, 249, 253, 0.7) 40%, transparent 76%),
    #f7f6fb;
}

.ambient {
  position: absolute;
  z-index: 0;
  width: 360px;
  height: 360px;
  border-radius: 50%;
  filter: blur(1px);
  pointer-events: none;
}

.ambient-one {
  top: -245px;
  right: -120px;
  background: radial-gradient(circle, rgba(204, 194, 255, 0.42), transparent 70%);
}

.ambient-two {
  bottom: -240px;
  left: -150px;
  background: radial-gradient(circle, rgba(252, 211, 210, 0.44), transparent 70%);
}

.todo-app {
  position: relative;
  z-index: 1;
  width: min(100%, 590px);
  padding: 48px 52px 25px;
  border: 1px solid rgba(255, 255, 255, 0.92);
  border-radius: 24px;
  background: rgba(255, 255, 255, 0.88);
  box-shadow: 0 20px 70px rgba(48, 41, 88, 0.09), 0 3px 12px rgba(48, 41, 88, 0.035);
  backdrop-filter: blur(16px);
}

.app-header {
  text-align: center;
}

.brand-mark {
  display: grid;
  width: 48px;
  height: 48px;
  margin: 0 auto 18px;
  place-items: center;
  border-radius: 15px;
  background: #eeebff;
  color: #7363d7;
}

.brand-mark svg {
  width: 28px;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: 1.8;
}

.eyebrow,
.page-note {
  color: #9994ae;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.16em;
}

h1,
h2,
p {
  margin: 0;
}

h1 {
  margin-top: 11px;
  font-family: Manrope, sans-serif;
  font-size: clamp(29px, 6vw, 37px);
  font-weight: 800;
  letter-spacing: -0.055em;
  line-height: 1.2;
}

h1 span {
  color: #7768d8;
}

.intro {
  margin-top: 12px;
  color: #8e8a9e;
  font-size: 14px;
  line-height: 1.6;
}

.add-form {
  display: flex;
  gap: 10px;
  margin-top: 34px;
}

.add-form input {
  min-width: 0;
  height: 52px;
  flex: 1;
  padding: 0 16px;
  border: 1px solid #eae8f0;
  border-radius: 12px;
  outline: none;
  background: #fbfaff;
  color: #302d45;
  font-size: 14px;
  transition: border-color 160ms ease, box-shadow 160ms ease, background 160ms ease;
}

.add-form input::placeholder {
  color: #aaa6b7;
}

.add-form input:hover {
  border-color: #d7d2ef;
}

.add-form input:focus {
  border-color: #897bdf;
  background: #fff;
  box-shadow: 0 0 0 4px rgba(137, 123, 223, 0.14);
}

.add-button {
  display: inline-flex;
  min-width: 123px;
  height: 52px;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 0 16px;
  border: 0;
  border-radius: 12px;
  background: #7768d8;
  color: white;
  cursor: pointer;
  font-size: 13px;
  font-weight: 600;
  transition: background 160ms ease, transform 160ms ease, box-shadow 160ms ease;
}

.add-button:hover {
  transform: translateY(-1px);
  background: #6758c9;
  box-shadow: 0 6px 15px rgba(103, 88, 201, 0.23);
}

.add-button:focus-visible,
.check-button:focus-visible,
.delete-button:focus-visible {
  outline: 3px solid rgba(137, 123, 223, 0.45);
  outline-offset: 3px;
}

.add-button:active {
  transform: translateY(0);
}

.add-button svg {
  width: 17px;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-width: 2;
}

.list-heading {
  display: flex;
  min-height: 24px;
  align-items: center;
  justify-content: space-between;
  margin-top: 34px;
}

.list-heading h2 {
  font-family: Manrope, sans-serif;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.task-count {
  color: #928ea1;
  font-size: 12px;
}

.todo-list {
  display: grid;
  gap: 9px;
  margin: 14px 0 0;
  padding: 0;
  list-style: none;
}

.todo-item {
  display: flex;
  min-height: 58px;
  align-items: center;
  gap: 13px;
  padding: 10px 12px;
  border: 1px solid #efedf4;
  border-radius: 13px;
  background: #fff;
  transition: border-color 160ms ease, background 160ms ease;
}

.todo-item:hover {
  border-color: #ded9f4;
}

.check-button {
  display: grid;
  width: 21px;
  height: 21px;
  flex: 0 0 21px;
  place-items: center;
  padding: 0;
  border: 1.5px solid #d5d1e1;
  border-radius: 7px;
  background: #fff;
  color: #fff;
  cursor: pointer;
  transition: border-color 160ms ease, background 160ms ease, transform 160ms ease;
}

.check-button:hover {
  transform: scale(1.06);
  border-color: #897bdf;
}

.check-button svg {
  width: 15px;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: 2;
}

.is-completed .check-button {
  border-color: #8172dc;
  background: #8172dc;
}

.todo-title {
  min-width: 0;
  flex: 1;
  overflow-wrap: anywhere;
  color: #39364e;
  font-size: 13px;
  line-height: 1.5;
  transition: color 160ms ease;
}

.is-completed .todo-title {
  color: #aaa7b5;
  text-decoration: line-through;
  text-decoration-color: #c3bfce;
}

.delete-button {
  display: grid;
  width: 34px;
  height: 34px;
  flex: 0 0 34px;
  place-items: center;
  padding: 0;
  border: 0;
  border-radius: 9px;
  background: transparent;
  color: #aaa6b7;
  cursor: pointer;
  opacity: 0.62;
  transition: background 160ms ease, color 160ms ease, opacity 160ms ease;
}

.delete-button:hover {
  background: #fff0ef;
  color: #dc7773;
  opacity: 1;
}

.delete-button svg {
  width: 18px;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: 1.5;
}

.empty-state {
  display: flex;
  min-height: 193px;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 24px 12px 18px;
  text-align: center;
}

.empty-icon {
  display: grid;
  width: 58px;
  height: 58px;
  margin-bottom: 12px;
  place-items: center;
  border-radius: 18px;
  background: #f5f3fc;
  color: #9185db;
}

.empty-icon svg {
  width: 37px;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: 1.6;
}

.empty-title {
  color: #49455d;
  font-family: Manrope, sans-serif;
  font-size: 14px;
  font-weight: 700;
}

.empty-copy {
  max-width: 310px;
  margin-top: 6px;
  color: #9995a6;
  font-size: 12px;
  line-height: 1.6;
}

.app-footer {
  display: flex;
  min-height: 38px;
  align-items: center;
  justify-content: center;
  gap: 8px;
  border-top: 1px solid #f0eef5;
  color: #a19daf;
  font-size: 11px;
}

.footer-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #83b99c;
  box-shadow: 0 0 0 3px #edf7f0;
}

.page-note {
  position: absolute;
  right: 16px;
  bottom: 24px;
  left: 16px;
  text-align: center;
  font-size: 9px;
  letter-spacing: 0.17em;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  clip-path: inset(50%);
}

@media (max-width: 520px) {
  .page-shell {
    padding: 28px 16px 54px;
  }

  .todo-app {
    padding: 34px 22px 18px;
    border-radius: 20px;
  }

  .brand-mark {
    width: 44px;
    height: 44px;
    margin-bottom: 15px;
    border-radius: 14px;
  }

  .eyebrow {
    font-size: 9px;
  }

  .intro {
    max-width: 300px;
    margin-right: auto;
    margin-left: auto;
    font-size: 13px;
  }

  .add-form {
    gap: 8px;
    margin-top: 27px;
  }

  .add-form input {
    height: 49px;
    padding: 0 12px;
    font-size: 13px;
  }

  .add-button {
    min-width: 49px;
    width: 49px;
    height: 49px;
    padding: 0;
  }

  .add-button span {
    display: none;
  }

  .add-button svg {
    width: 20px;
  }

  .list-heading {
    margin-top: 28px;
  }

  .page-note {
    bottom: 17px;
    font-size: 8px;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
  }
}
</style>
