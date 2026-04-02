<script setup lang="ts">
import { Send, Download, CreditCard, LayoutGrid } from 'lucide-vue-next';

const actions = [
  { icon: Send, label: 'Enviar', color: '#10b981' },
  { icon: Download, label: 'Recibir', color: '#f8fafc' },
  { icon: CreditCard, label: 'Tarjetas', color: '#94a3b8' },
  { icon: LayoutGrid, label: 'Más', color: '#64748b' }
];
</script>

<template>
  <div class="actions-container animate-fade-in">
    <div v-for="action in actions" :key="action.label" class="action-item">
      <button class="action-btn" :style="{ '--glow-color': action.color }">
        <component :is="action.icon" :size="24" :color="action.color" />
      </button>
      <span class="action-label">{{ action.label }}</span>
    </div>
  </div>
</template>

<style scoped>
.actions-container {
  display: flex;
  justify-content: space-around;
  padding: 10px 20px;
  margin-bottom: 20px;
}

.action-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.action-btn {
  width: 56px;
  height: 56px;
  border-radius: 18px;
  background: var(--glass);
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid var(--border);
  position: relative;
  overflow: hidden;
}

.action-btn:hover {
  background: rgba(255, 255, 255, 0.08);
  box-shadow: 0 0 15px var(--glow-color);
  border-color: var(--glow-color);
}

.action-label {
  font-size: 13px;
  font-weight: 500;
  color: var(--text-muted);
}
</style>
