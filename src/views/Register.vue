<script setup lang="ts">
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import { 
  User, 
  Phone, 
  Mail, 
  CreditCard, 
  Lock, 
  ArrowRight, 
  ArrowLeft,
  ShieldCheck,
  Calendar
} from 'lucide-vue-next';

const router = useRouter();
const currentStep = ref(1);

const formData = ref({
  fullName: '',
  documentType: 'CC',
  documentNumber: '',
  birthDate: '',
  phone: '',
  email: '',
  password: '',
  confirmPassword: ''
});

const nextStep = () => {
  if (currentStep.value < 3) {
    currentStep.value++;
  } else {
    handleRegister();
  }
};

const prevStep = () => {
  if (currentStep.value > 1) {
    currentStep.value--;
  }
};

const handleRegister = () => {
  // Simulación de registro exitoso, va a verificación
  router.push('/verify');
};
</script>

<template>
  <div class="auth-container animate-fade-in">
    <!-- Progress Header -->
    <div class="registration-progress">
      <button v-if="currentStep > 1" @click="prevStep" class="back-btn">
        <ArrowLeft :size="20" />
      </button>
      <div class="steps-indicator">
        <div v-for="i in 3" :key="i" class="step-dot" :class="{ active: currentStep >= i }"></div>
      </div>
      <div class="step-label">Paso {{ currentStep }} de 3</div>
    </div>

    <div class="auth-header">
      <h1>{{ currentStep === 1 ? 'Datos Personales' : currentStep === 2 ? 'Contacto' : 'Seguridad' }}</h1>
      <p>{{ currentStep === 1 ? 'Necesitamos validar quién eres' : currentStep === 2 ? '¿Cómo nos comunicamos contigo?' : 'Crea tu clave de acceso' }}</p>
    </div>

    <form @submit.prevent="nextStep" class="auth-form">
      <!-- Step 1: Identidad -->
      <div v-if="currentStep === 1" class="step-content animate-slide-up">
        <div class="input-group glass-card">
          <User :size="20" class="input-icon" />
          <input type="text" v-model="formData.fullName" placeholder="Nombre completo" required />
        </div>
        
        <div class="input-row">
          <div class="input-group glass-card select-wrapper">
            <select v-model="formData.documentType" class="glass-select">
              <option value="CC">CC</option>
              <option value="CE">CE</option>
              <option value="PP">Pasaporte</option>
            </select>
          </div>
          <div class="input-group glass-card flex-2">
            <CreditCard :size="20" class="input-icon" />
            <input type="text" v-model="formData.documentNumber" placeholder="Número de documento" required />
          </div>
        </div>

        <div class="input-group glass-card">
          <Calendar :size="20" class="input-icon" />
          <input type="date" v-model="formData.birthDate" required />
        </div>
      </div>

      <!-- Step 2: Contacto -->
      <div v-if="currentStep === 2" class="step-content animate-slide-up">
        <div class="input-group glass-card">
          <Phone :size="20" class="input-icon" />
          <input type="tel" v-model="formData.phone" placeholder="Número de celular" required />
        </div>
        <div class="input-group glass-card">
          <Mail :size="20" class="input-icon" />
          <input type="email" v-model="formData.email" placeholder="Correo electrónico" required />
        </div>
      </div>

      <!-- Step 3: Seguridad -->
      <div v-if="currentStep === 3" class="step-content animate-slide-up">
        <div class="input-group glass-card">
          <Lock :size="20" class="input-icon" />
          <input type="password" v-model="formData.password" placeholder="Crea tu clave (4-6 dígitos)" required />
        </div>
        <div class="input-group glass-card">
          <ShieldCheck :size="20" class="input-icon" />
          <input type="password" v-model="formData.confirmPassword" placeholder="Confirma tu clave" required />
        </div>
        <p class="security-note">Esta clave será solicitada en cada inicio de sesión.</p>
      </div>

      <button type="submit" class="btn-primary auth-submit">
        {{ currentStep === 3 ? 'Finalizar Registro' : 'Continuar' }}
        <ArrowRight :size="20" />
      </button>
    </form>

    <div class="auth-footer" v-if="currentStep === 1">
      <span>¿Ya tienes cuenta?</span>
      <button @click="router.push('/login')" class="btn-link">Inicia sesión</button>
    </div>
  </div>
</template>

<style scoped>
.auth-container {
  padding: 20px 24px 40px;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.registration-progress {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 40px;
  padding-top: 20px;
}

.steps-indicator {
  display: flex;
  gap: 8px;
}

.step-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--border);
  transition: all 0.3s;
}

.step-dot.active {
  background: var(--primary);
  box-shadow: 0 0 10px var(--primary-glow);
  width: 20px;
  border-radius: 4px;
}

.step-label {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-muted);
}

.auth-header {
  margin-bottom: 32px;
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
  display: flex;
  flex-direction: column;
  gap: 20px;
  flex: 1;
}

.step-content {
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
  min-height: 56px;
}

.input-row {
  display: flex;
  gap: 12px;
}

.flex-2 { flex: 2; }

.glass-select {
  background: transparent;
  border: none;
  color: white;
  font-size: 16px;
  width: 100%;
  outline: none;
  cursor: pointer;
}

.glass-select option {
  background: #0f172a;
}

input {
  background: transparent;
  border: none;
  color: white;
  font-size: 16px;
  width: 100%;
  outline: none;
}

.security-note {
  font-size: 12px;
  color: var(--text-muted);
  text-align: center;
  margin-top: 8px;
}

.auth-submit {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  height: 56px;
  margin-top: auto;
}

.auth-footer {
  margin-top: 30px;
  display: flex;
  justify-content: center;
  gap: 8px;
  font-size: 14px;
}

.btn-link {
  color: var(--primary);
  font-weight: 600;
}
</style>
