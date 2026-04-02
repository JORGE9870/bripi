<script setup lang="ts">
// Professional Navbar Component
import { Home, PieChart, CreditCard, User, QrCode } from 'lucide-vue-next';
import { ref } from 'vue';
import PayModal from './PayModal.vue';

const activeTab = ref('home');
const isPayModalOpen = ref(false);

const navItems = [
  { id: 'home', icon: Home, label: 'Inicio' },
  { id: 'stats', icon: PieChart, label: 'Stats' },
  { id: 'scan', icon: QrCode, label: 'Pagar', special: true },
  { id: 'cards', icon: CreditCard, label: 'Tarjetas' },
  { id: 'profile', icon: User, label: 'Perfil' }
];

const handleNavClick = (item: any) => {
  if (item.special) {
    isPayModalOpen.value = true;
  } else {
    activeTab.value = item.id;
  }
};
</script>

<template>
  <nav class="bottom-nav glass-card">
    <button 
      v-for="item in navItems" 
      :key="item.id"
      class="nav-item"
      :class="{ active: activeTab === item.id, special: item.special }"
      @click="handleNavClick(item)"
    >
      <component :is="item.icon" :size="24" />
      <span v-if="!item.special">{{ item.label }}</span>
    </button>
  </nav>

  <PayModal :isOpen="isPayModalOpen" @close="isPayModalOpen = false" />
</template>

<style scoped>
.bottom-nav {
  position: fixed;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  width: calc(100% - 40px);
  max-width: 440px;
  height: 70px;
  display: flex;
  justify-content: space-around;
  align-items: center;
  padding: 0 10px;
  border-radius: 25px;
  z-index: 100;
}

.nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  color: var(--text-muted);
  font-size: 10px;
  font-weight: 500;
  transition: all 0.3s;
}

.nav-item.active {
  color: var(--primary);
}

.nav-item.special {
  background: var(--primary);
  color: white;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  justify-content: center;
  margin-top: -35px;
  box-shadow: 0 8px 20px rgba(16, 185, 129, 0.2);
  border: 4px solid var(--background);
}

.nav-item.special:active {
  transform: scale(0.9) translateY(-35px);
}
</style>
