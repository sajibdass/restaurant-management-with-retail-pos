<template>
  <q-page class="flex flex-center custom-bg">
    <q-card style="width: 400px; max-width: 90vw;" class="glass-effect shadow-10 q-pa-sm">
      <q-card-section>
        <div class="text-h5 text-center text-white text-weight-bold">{{ isRegistering ? 'Register' : 'Login' }}</div>
      </q-card-section>

      <q-card-section>
        <q-input v-model="form.email" label="Email" type="email" filled dark class="q-mb-md" />
        <q-input v-model="form.password" label="Password" type="password" filled dark class="q-mb-md" />
        
        <div v-if="isRegistering">
          <q-input v-model="form.name" label="Name" filled dark class="q-mb-md" />
          <q-input v-model="form.confirmPassword" label="Confirm Password" type="password" filled dark class="q-mb-md" />
          <q-input v-model="form.phone" label="Phone Number" filled dark class="q-mb-md" />
        </div>
      </q-card-section>

      <q-card-actions align="center" class="q-pb-md">
        <q-btn color="white" text-color="primary" @click="handleSubmit" :label="isRegistering ? 'Register' : 'Login'" push />
        <q-btn flat color="white" @click="toggleMode" :label="isRegistering ? 'Back to Login' : 'Register'" />
      </q-card-actions>
    </q-card>
  </q-page>
</template>

<script setup>
import { ref, reactive } from 'vue';
import { useRouter } from 'vue-router';
import { Notify } from 'quasar';

const router = useRouter();
const isRegistering = ref(false);

const form = reactive({
  name: '',
  email: '',
  password: '',
  confirmPassword: '',
  phone: ''
});

const toggleMode = () => {
  isRegistering.value = !isRegistering.value;
};

const handleSubmit = () => {
  if (isRegistering.value) {
    if (form.password !== form.confirmPassword) {
      Notify.create({ message: 'Passwords do not match!', color: 'negative' });
      return;
    }
    
    const users = JSON.parse(localStorage.getItem('registeredUsers') || '[]');
    users.push({ 
      name: form.name, 
      email: form.email, 
      password: form.password, 
      phone: form.phone 
    });
    localStorage.setItem('registeredUsers', JSON.stringify(users));
    
    Notify.create({ message: 'Registration Successful! Please Login.', color: 'positive' });
    isRegistering.value = false;
  } else {
    const users = JSON.parse(localStorage.getItem('registeredUsers') || '[]');
    const user = users.find(u => u.email === form.email && u.password === form.password);
    
    if (user) {
      router.push('/setup');
    } else {
      Notify.create({ message: 'Invalid email or password!', color: 'negative' });
    }
  }
};
</script>

<style scoped>
/* Background Image Setup */
.custom-bg {
  background-image: url('~assets/bg5.jpg') !important;
  background-size: cover !important;
  background-position: center !important;
  background-attachment: fixed !important;
  min-height: 100vh !important;
}

/* Glassmorphism Effect */
.glass-effect {
  background: rgba(255, 255, 255, 0.2) !important;
  backdrop-filter: blur(15px);
  -webkit-backdrop-filter: blur(15px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 20px;
}
</style>