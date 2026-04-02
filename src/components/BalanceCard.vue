<script setup lang="ts">
import { Eye, EyeOff, TrendingUp } from 'lucide-vue-next';
import { ref } from 'vue';

const showBalance = ref(true);
const balance = ref(12450.75);
</script>

<template>
  <div class="balance-card glass-card animate-slide-up">
    <div class="card-header">
      <span class="label">Balance Total</span>
      <button @click="showBalance = !showBalance" class="toggle-visibility">
        <component :is="showBalance ? Eye : EyeOff" :size="20" />
      </button>
    </div>
    
    <div class="balance-amount">
      <span class="currency">$</span>
      <span class="value">{{ showBalance ? balance.toLocaleString('es-CO') : '••••••' }}</span>
    </div>

    <div class="card-footer">
      <div class="stat">
        <div class="stat-icon">
          <TrendingUp :size="16" />
        </div>
        <span class="stat-text">+2.5% este mes</span>
      </div>
      <div class="card-type">
        <span class="type-label">PLATINUM</span>
        <div class="card-chip">
          <div class="chip-inner"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.balance-card {
  padding: 24px;
  margin: 20px;
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.05), rgba(255, 255, 255, 0.01));
  border: 1px solid rgba(255, 255, 255, 0.08);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.label {
  color: var(--text-muted);
  font-size: 14px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.toggle-visibility {
  color: var(--text-muted);
  opacity: 0.7;
}

.balance-amount {
  display: flex;
  align-items: baseline;
  gap: 8px;
  margin-bottom: 24px;
}

.currency {
  font-size: 24px;
  font-weight: 400;
  color: var(--text-muted);
}

.value {
  font-size: 42px;
  font-weight: 700;
  letter-spacing: -1px;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
}

.stat {
  display: flex;
  align-items: center;
  gap: 8px;
  background: rgba(16, 185, 129, 0.1);
  padding: 6px 12px;
  border-radius: 20px;
  color: var(--success);
}

.stat-icon {
  display: flex;
  align-items: center;
}

.stat-text {
  font-size: 12px;
  font-weight: 600;
}

.card-type {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 4px;
}

.type-label {
  font-size: 8px;
  font-weight: 700;
  letter-spacing: 2px;
  color: var(--text-muted);
  opacity: 0.5;
}

.card-chip {
  width: 40px;
  height: 30px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 6px;
  position: relative;
}

.chip-inner {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 20px;
  height: 15px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 2px;
}
</style>
