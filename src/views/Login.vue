<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import { Phone, Lock, ArrowRight, Wallet, UserCircle } from 'lucide-vue-next';

const router = useRouter();
const phone = ref('');
const password = ref('');
const isReturningUser = ref(false);

onMounted(() => {
  // Verificamos si ya existe una sesión previa guardada localmente
  const savedSession = localStorage.getItem('bripi_user_session');
  if (savedSession) {
    isReturningUser.value = true;
    phone.value = savedSession; // Recuperamos el número del usuario
  }
});

const handleLogin = () => {
  // Al iniciar sesión, guardamos el número para que la próxima vez sea "Returning User"
  localStorage.setItem('bripi_user_session', phone.value);
  router.push('/');
};

const handleSwitchAccount = () => {
  isReturningUser.value = false;
  phone.value = '';
  localStorage.removeItem('bripi_user_session');
};
</script>

<template>
  <div class="auth-container animate-fade-in">
    <div class="auth-header">
      <div class="logo-container">
        <img src="/logo.png" alt="Bripi Logo" class="main-logo" />
        <span class="brand-name">Bripi</span>
      </div>
      <p v-if="isReturningUser">Ingresa tu clave para continuar con <b>{{ phone }}</b></p>
      <p v-else>Inicia sesión con tu número de celular</p>
    </div>

    <form @submit.prevent="handleLogin" class="auth-form">
      <div v-if="!isReturningUser" class="input-group glass-card">
        <Phone :size="20" class="input-icon" />
        <input 
          type="tel" 
          v-model="phone" 
          placeholder="Número de celular" 
          required
        />
      </div>

      <div class="input-group glass-card">
        <Lock :size="20" class="input-icon" />
        <input 
          type="password" 
          v-model="password" 
          placeholder="Clave de ingreso" 
          required
        />
      </div>

      <button type="submit" class="btn-primary auth-submit">
        Iniciar con Contraseña
        <ArrowRight :size="20" />
      </button>

      <div class="divider">
        <span>O también</span>
      </div>

      <button type="button" @click="router.push('/verify')" class="btn-secondary auth-otp">
        Recuperar con código SMS
      </button>
    </form>

    <div class="auth-footer">
      <template v-if="isReturningUser">
        <button @click="handleSwitchAccount" class="btn-link">Usar otra cuenta</button>
      </template>
      <template v-else>
        <span>¿No tienes una cuenta?</span>
        <button @click="router.push('/register')" class="btn-link">Regístrate</button>
      </template>
    </div>
  </div>
</template>

<style scoped>
.auth-container {
  padding: 40px 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
}

.auth-header {
  text-align: center;
  margin-bottom: 40px;
}

.logo-container {
  width: 140px;
  height: auto;
  margin: 0 auto 5px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.brand-name {
  font-family: 'Outfit', sans-serif;
  font-size: 42px;
  font-weight: 900;
  text-transform: uppercase;
  letter-spacing: -2px;
  margin-top: -10px;
  background: linear-gradient(to right, #6d28d9, #4f46e5, #0ea5e9);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  display: block;
  filter: drop-shadow(0 4px 10px rgba(79, 70, 229, 0.3));
}

.main-logo {
  width: 100px;
  height: 100px;
  object-fit: contain;
  filter: drop-shadow(0 0 15px rgba(16, 185, 129, 0.2));
}

.auth-header h1 {
  font-size: 28px;
  font-weight: 700;
  margin-bottom: 8px;
}

.auth-header p {
  color: var(--text-muted);
  font-size: 15px;
}

.auth-form {
  width: 100%;
  max-width: 400px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.input-group {
  display: flex;
  align-items: center;
  padding: 14px 20px;
  gap: 12px;
  border-radius: 16px;
}

.input-icon {
  color: var(--text-muted);
}

input {
  background: transparent;
  border: none;
  color: white;
  font-size: 16px;
  width: 100%;
  outline: none;
}

input::placeholder {
  color: var(--text-muted);
  opacity: 0.6;
}

.auth-submit {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  height: 56px;
  margin-top: 10px;
}

.divider {
  display: flex;
  align-items: center;
  text-align: center;
  margin: 10px 0;
  color: var(--text-muted);
  font-size: 12px;
}

.divider::before,
.divider::after {
  content: '';
  flex: 1;
  border-bottom: 1px solid var(--border);
}

.divider span {
  padding: 0 10px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.auth-otp {
  width: 100%;
  height: 56px;
  border-radius: 12px;
  background: var(--glass);
  border: 1px solid var(--border);
  color: white;
  font-weight: 500;
}

.auth-otp:hover {
  background: rgba(255, 255, 255, 0.05);
  border-color: var(--text-muted);
}

.auth-footer {
  margin-top: 30px;
  display: flex;
  gap: 8px;
  font-size: 14px;
}

.auth-footer span {
  color: var(--text-muted);
}

.btn-link {
  color: var(--primary);
  font-weight: 600;
}
</style>
