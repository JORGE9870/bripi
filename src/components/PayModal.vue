<script setup lang="ts">
import { QrCode, Send, X } from 'lucide-vue-next';

defineProps<{
  isOpen: boolean;
}>();

const emit = defineEmits(['close']);

const options = [
  { id: 'pay', title: 'Escanear QR', subtitle: 'Paga en comercios o a amigos', icon: QrCode, color: '#10b981' },
  { id: 'transfer', title: 'Transferir Dinero', subtitle: 'Envía a bancos o contactos', icon: Send, color: '#334155' }
];
</script>

<template>
  <Transition name="fade">
    <div v-if="isOpen" class="modal-backdrop" @click="emit('close')">
      <Transition name="slide-up">
        <div v-if="isOpen" class="modal-content glass-card" @click.stop>
          <div class="modal-header">
            <h3>Acciones Rápidas</h3>
            <button class="close-btn" @click="emit('close')">
              <X :size="24" />
            </button>
          </div>

          <div class="options-container">
            <button v-for="opt in options" :key="opt.id" class="pay-option">
              <div class="option-icon" :style="{ color: opt.color, background: opt.color + '10' }">
                <component :is="opt.icon" :size="24" />
              </div>
              <div class="option-text">
                <span class="option-title">{{ opt.title }}</span>
                <span class="option-subtitle">{{ opt.subtitle }}</span>
              </div>
            </button>
          </div>
        </div>
      </Transition>
    </div>
  </Transition>
</template>

<style scoped>
.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.8);
  backdrop-filter: blur(8px);
  z-index: 1000;
  display: flex;
  align-items: flex-end;
  justify-content: center;
}

.modal-content {
  width: 100%;
  max-width: 480px;
  background: #0f172a;
  padding: 30px 24px 40px;
  border-radius: 32px 32px 0 0;
  border-bottom: none;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}

.modal-header h3 {
  font-size: 20px;
  font-weight: 700;
  color: var(--text-main);
}

.close-btn {
  color: var(--text-muted);
}

.options-container {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.pay-option {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 20px;
  border-radius: 20px;
  background: var(--glass);
  border: 1px solid var(--border);
  text-align: left;
  transition: all 0.3s;
}

.pay-option:active {
  background: rgba(255, 255, 255, 0.05);
  transform: scale(0.98);
}

.option-icon {
  width: 52px;
  height: 52px;
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.option-text {
  display: flex;
  flex-direction: column;
}

.option-title {
  font-size: 16px;
  font-weight: 600;
  color: var(--text-main);
}

.option-subtitle {
  font-size: 13px;
  color: var(--text-muted);
}

/* Animations */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

.slide-up-enter-active, .slide-up-leave-active {
  transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}
.slide-up-enter-from, .slide-up-leave-to {
  transform: translateY(100%);
}
</style>
