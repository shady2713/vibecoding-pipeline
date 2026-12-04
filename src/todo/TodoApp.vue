<script setup lang="ts">
import { computed, ref } from 'vue';
import {
  addTodoItem,
  getTodoStats,
  loadTodoItems,
  toggleTodoItem,
} from './todoStore';

function readFixtureFromUrl(): string | null {
  if (typeof window === 'undefined') {
    return null;
  }
  return new URLSearchParams(window.location.search).get('fixture');
}

const activeFixture = readFixtureFromUrl();
const items = ref(loadTodoItems(activeFixture));
const draftTitle = ref('');

const stats = computed(() => getTodoStats(items.value));

function handleAdd(): void {
  const trimmed = draftTitle.value.trim();
  if (!trimmed) {
    return;
  }
  items.value = addTodoItem(items.value, trimmed);
  draftTitle.value = '';
}

function handleToggle(id: string): void {
  items.value = toggleTodoItem(items.value, id);
}
</script>

<template>
  <main class="shell">
    <section class="panel" aria-labelledby="todo-heading">
      <header class="panel-header">
        <div>
          <p class="eyebrow">Vibecoding Pipeline Pilot</p>
          <h1 id="todo-heading" class="title">待办清单</h1>
        </div>
        <div class="stats" data-testid="todo-stats" aria-live="polite">
          <span>总计 {{ stats.total }}</span>
          <span>未完成 {{ stats.pending }}</span>
          <span>已完成 {{ stats.done }}</span>
        </div>
      </header>

      <form class="composer" @submit.prevent="handleAdd">
        <label class="sr-only" for="new-todo-input">新增待办事项</label>
        <input
          id="new-todo-input"
          v-model="draftTitle"
          class="composer-input"
          type="text"
          placeholder="输入待办事项并回车添加..."
          data-testid="new-todo-input"
        >
        <button class="composer-submit" type="submit" data-testid="add-todo-button">
          添加
        </button>
      </form>

      <ul v-if="items.length > 0" class="todo-list" data-testid="todo-list">
        <li
          v-for="item in items"
          :key="item.id"
          class="todo-row"
          :class="{ 'is-done': item.completed }"
          data-testid="todo-item"
        >
          <label class="todo-label">
            <input
              type="checkbox"
              class="todo-checkbox"
              :checked="item.completed"
              :aria-label="`切换完成状态：${item.title}`"
              @change="handleToggle(item.id)"
            >
            <span class="todo-text">{{ item.title }}</span>
          </label>
          <span class="badge" :class="item.completed ? 'badge-done' : 'badge-pending'">
            {{ item.completed ? '已完成' : '未完成' }}
          </span>
        </li>
      </ul>

      <p v-else class="empty-state" data-testid="empty-state">暂无待办事项</p>
    </section>
  </main>
</template>
