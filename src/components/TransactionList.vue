<script setup lang="ts">
import { ArrowUpRight, ArrowDownLeft, ShoppingBag, Coffee, Smartphone } from 'lucide-vue-next';

interface Transaction {
  id: number;
  title: string;
  category: string;
  amount: number;
  type: 'up' | 'down';
  icon: any;
  date: string;
}

const transactions: Transaction[] = [
  { id: 1, title: 'Starbucks Coffee', category: 'Comida', amount: -15400, type: 'down', icon: Coffee, date: 'Hoy, 10:30 AM' },
  { id: 2, title: 'Transferencia recibida', category: 'Ingreso', amount: 450000, type: 'up', icon: ArrowDownLeft, date: 'Ayer, 4:20 PM' },
  { id: 3, title: 'Netflix Suscripción', category: 'Entretenimiento', amount: -38900, type: 'down', icon: Smartphone, date: '18 Feb' },
  { id: 4, title: 'Zara Store', category: 'Compras', amount: -125000, type: 'down', icon: ShoppingBag, date: '15 Feb' },
];
</script>

<template>
  <div class="transactions-section animate-slide-up">
    <div class="section-header">
      <h3>Actividad Reciente</h3>
      <button class="view-all">Ver todo</button>
    </div>

    <div class="transaction-list">
      <div v-for="tx in transactions" :key="tx.id" class="transaction-item">
        <div class="tx-icon" :class="tx.type">
          <component :is="tx.icon" :size="20" />
        </div>
        <div class="tx-info">
          <span class="tx-title">{{ tx.title }}</span>
          <span class="tx-date">{{ tx.date }}</span>
        </div>
        <div class="tx-amount" :class="tx.type">
          {{ tx.type === 'up' ? '+' : '' }}{{ tx.amount.toLocaleString('es-CO') }}
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.transactions-section {
  padding: 0 20px;
  margin-top: 10px;
  flex: 1;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.section-header h3 {
  font-size: 18px;
  font-weight: 600;
}

.view-all {
  color: var(--primary);
  font-size: 14px;
  font-weight: 600;
}

.transaction-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.transaction-item {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 12px;
  border-radius: 20px;
  background: var(--glass);
  border: 1px solid var(--border);
  transition: transform 0.2s;
}

.transaction-item:hover {
  transform: translateX(5px);
  background: rgba(255, 255, 255, 0.05);
}

.tx-icon {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.tx-icon.up {
  background: rgba(16, 185, 129, 0.1);
  color: var(--success);
}

.tx-icon.down {
  background: rgba(255, 255, 255, 0.05);
  color: var(--text-main);
}

.tx-info {
  display: flex;
  flex-direction: column;
  flex: 1;
}

.tx-title {
  font-size: 15px;
  font-weight: 600;
}

.tx-date {
  font-size: 12px;
  color: var(--text-muted);
}

.tx-amount {
  font-weight: 700;
  font-size: 15px;
}

.tx-amount.up {
  color: var(--success);
}

.tx-amount.down {
  color: var(--text-main);
}
</style>
