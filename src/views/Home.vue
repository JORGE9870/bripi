<script setup lang="ts">
import BalanceCard from '../components/BalanceCard.vue'
import ActionButtons from '../components/ActionButtons.vue'
import TransactionList from '../components/TransactionList.vue'
import NavBar from '../components/NavBar.vue'
import { Bell, LogOut } from 'lucide-vue-next'
import { useRouter } from 'vue-router'

const router = useRouter()

const handleLogout = () => {
  router.push('/login')
}
</script>

<template>
  <div class="app-layout">
    <!-- Header -->
    <header class="app-header animate-fade-in">
      <div class="user-profile">
        <div class="avatar">
          <img src="https://api.dicebear.com/7.x/avataaars/svg?seed=Jorge&backgroundColor=020617" alt="Avatar" />
        </div>
        <div class="user-info">
          <span class="greeting">Bienvenido,</span>
          <span class="user-name">Jorge</span>
        </div>
      </div>
      <div class="header-actions">
        <button class="btn-icon" @click="handleLogout" title="Cerrar Sesión">
          <LogOut :size="20" />
        </button>
        <button class="btn-icon">
          <Bell :size="20" />
          <div class="notification-dot"></div>
        </button>
      </div>
    </header>

    <!-- Main Content -->
    <main class="app-main">
      <BalanceCard />
      <ActionButtons />
      <TransactionList />
    </main>

    <!-- Bottom Nav -->
    <NavBar />

    <!-- Extra padding for nav -->
    <div style="height: 100px;"></div>
  </div>
</template>

<style scoped>
.app-layout {
  padding-bottom: 20px;
}

.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  margin-top: 10px;
}

.header-actions {
  display: flex;
  gap: 12px;
}

.user-profile {
  display: flex;
  align-items: center;
  gap: 12px;
}

.avatar {
  width: 48px;
  height: 48px;
  border-radius: 16px;
  overflow: hidden;
  background: var(--glass);
  border: 1px solid var(--border);
}

.avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.user-info {
  display: flex;
  flex-direction: column;
}

.greeting {
  font-size: 14px;
  color: var(--text-muted);
}

.user-name {
  font-size: 18px;
  font-weight: 700;
}

.notification-dot {
  position: absolute;
  top: 12px;
  right: 12px;
  width: 8px;
  height: 8px;
  background: var(--danger);
  border-radius: 50%;
  border: 2px solid var(--background);
}

.app-main {
  flex: 1;
  display: flex;
  flex-direction: column;
}
</style>
