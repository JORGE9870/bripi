<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import { ShieldCheck, ArrowRight, RefreshCw } from 'lucide-vue-next';

const router = useRouter();
const otp = ref(['', '', '', '', '', '']);
const inputs = ref<HTMLInputElement[]>([]);

const handleInput = (index: number, event: Event) => {
  const target = event.target as HTMLInputElement;
  const val = target.value;
  
  if (val && index < 5) {
    inputs.value[index + 1].focus();
  }
  
  if (otp.value.every(digit => digit !== '')) {
    handleVerify();
  }
};

const handleBackspace = (index: number, event: KeyboardEvent) => {
  if (event.key === 'Backspace' && !otp.value[index] && index > 0) {
    inputs.value[index - 1].focus();
  }
};

const handleVerify = () => {
  // Simulación de verificación exitosa
  router.push('/');
};

onMounted(() => {
  inputs.value[0]?.focus();
});
</script>

<template>
  <div class="auth-container animate-fade-in">
    <div class="auth-header">
      <div class="logo-container">
        <img src="/logo.png" alt="Bripi Logo" class="main-logo" />
        <span class="brand-name">Bripi</span>
      </div>
      <h1>Verifica tu cuenta</h1>
      <p>Hemos enviado un código de 6 dígitos a tu celular</p>
    </div>

    <div class="otp-container">
      <input 
        v-for="(digit, index) in otp" 
        :key="index"
        ref="inputs"
        v-model="otp[index]"
        type="text"
        maxlength="1"
        pattern="\d*"
        class="otp-input glass-card"
        @input="handleInput(index, $event)"
        @keydown="handleBackspace(index, $event)"
      />
    </div>

    <button @click="handleVerify" class="btn-primary verify-submit" :disabled="otp.some(d => !d)">
      Verificar Código
      <ArrowRight :size="20" />
    </button>

    <div class="auth-footer">
      <span>¿No recibiste el código?</span>
      <button class="btn-link resend-btn">
        <RefreshCw :size="16" />
        Reenviar
      </button>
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
  width: 120px;
  height: auto;
  margin: 0 auto 10px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.brand-name {
  font-family: 'Outfit', sans-serif;
  font-size: 32px;
  font-weight: 900;
  text-transform: uppercase;
  letter-spacing: -2px;
  margin-top: -8px;
  background: linear-gradient(to right, #6d28d9, #4f46e5, #0ea5e9);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  display: block;
  filter: drop-shadow(0 4px 10px rgba(79, 70, 229, 0.2));
}

.main-logo {
  width: 80px;
  height: 80px;
  object-fit: contain;
  filter: drop-shadow(0 0 15px rgba(16, 185, 129, 0.2));
}

.otp-container {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
}

.otp-input {
  width: 48px;
  height: 60px;
  text-align: center;
  font-size: 24px;
  font-weight: 700;
  border-radius: 12px;
  background: var(--glass);
  border: 1px solid var(--border);
  color: white;
  outline: none;
  transition: all 0.3s;
}

.otp-input:focus {
  border-color: var(--primary);
  box-shadow: 0 0 15px var(--primary-glow);
  background: rgba(255, 255, 255, 0.05);
}

.verify-submit {
  width: 100%;
  max-width: 400px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  height: 56px;
}

.verify-submit:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.auth-footer {
  margin-top: 30px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  font-size: 14px;
}

.btn-link.resend-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  color: var(--primary);
  font-weight: 600;
}

.resend-btn:hover {
  opacity: 0.8;
}
</style>
