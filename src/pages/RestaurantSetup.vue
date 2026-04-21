<template>
  <q-page class="q-pa-md custom-bg flex flex-center column">
    
    <q-card style="width: 500px; max-width: 90vw;" class="glass-effect shadow-4 q-mb-md">
      <q-card-section>
        <div class="text-h6 text-center text-white">
          {{ editIndex === -1 ? 'Add Restaurant Info' : 'Edit Restaurant Info' }}
        </div>
      </q-card-section>

      <q-card-section>
        <q-input v-model="form.name" label="Restaurant Name" filled dark class="q-mb-sm" />
        <q-input v-model="form.address" label="Address" filled dark class="q-mb-sm" />
        <q-input v-model="form.phone" label="Phone Number" filled dark class="q-mb-sm" />
        <q-input v-model="form.branches" label="Branch Name(s)" filled dark class="q-mb-sm" />
        
        <q-file v-model="logoFile" label="Upload Logo (Optional)" filled dark class="q-mb-sm" accept="image/*" @update:model-value="handleLogoUpload" />
        
        <div v-if="form.logo" class="q-mt-sm flex flex-center">
          <q-avatar size="100px" class="shadow-2">
            <img :src="form.logo" />
          </q-avatar>
        </div>
      </q-card-section>

      <q-card-actions align="center" class="q-pb-md">
        <q-btn color="white" text-color="primary" :label="editIndex === -1 ? 'Save Info' : 'Update Info'" @click="saveData" push />
        <q-btn v-if="editIndex !== -1" label="Cancel" flat color="white" @click="resetForm" />
      </q-card-actions>
    </q-card>

    <div style="width: 500px; max-width: 90vw;" class="glass-effect q-pa-md rounded-borders">
      <div class="text-h6 q-mb-sm text-white">Saved Restaurants</div>
      <q-list separator class="rounded-borders">
        <q-item v-for="(item, index) in restaurants" :key="index" class="text-white">
          <q-item-section avatar v-if="item.logo">
            <q-avatar size="50px" class="shadow-1">
              <img :src="item.logo" />
            </q-avatar>
          </q-item-section>
          
          <q-item-section>
            <q-item-label class="text-bold">{{ item.name }}</q-item-label>
            <q-item-label caption class="text-grey-3">{{ item.address }} | {{ item.phone }}</q-item-label>
            <q-item-label caption class="text-grey-3">Branch: {{ item.branches }}</q-item-label>
          </q-item-section>

          <q-item-section side>
            <div class="row">
              <q-btn icon="edit" color="blue-2" flat round @click="editItem(index)" />
              <q-btn icon="delete" color="red-2" flat round @click="deleteItem(index)" />
            </div>
          </q-item-section>
        </q-item>
      </q-list>
    </div>

    <div class="text-h6 q-mt-lg text-white">Navigation</div>
    <div class="row q-gutter-sm q-mt-sm">
      <q-btn color="white" text-color="primary" label="All Items" @click="$router.push('/items')" push />
      <q-btn color="white" text-color="primary" label="Orders" @click="$router.push('/orders')" push />
      <q-btn color="white" text-color="primary" label="Invoice" @click="$router.push('/invoice')" push />
    </div>
  </q-page>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { Notify } from 'quasar';

const restaurants = ref([]);
const editIndex = ref(-1); 
const logoFile = ref(null);

const form = ref({ 
  name: '', 
  address: '', 
  phone: '', 
  branches: '', 
  logo: null 
});

onMounted(() => {
  const saved = localStorage.getItem('myRestaurants');
  if (saved) restaurants.value = JSON.parse(saved);
});

const handleLogoUpload = (file) => {
  if (!file) return;
  const reader = new FileReader();
  reader.onload = (e) => {
    form.value.logo = e.target.result;
  };
  reader.readAsDataURL(file);
};

const saveData = () => {
  if (!form.value.name) {
      Notify.create({ message: 'Restaurant name is required!', color: 'negative' });
      return;
  }
  if (editIndex.value === -1) {
    restaurants.value.push({ ...form.value });
  } else {
    restaurants.value[editIndex.value] = { ...form.value };
    editIndex.value = -1;
  }
  localStorage.setItem('myRestaurants', JSON.stringify(restaurants.value));
  resetForm();
  Notify.create({ message: 'Restaurant info saved successfully!', color: 'positive' });
};

const editItem = (index) => {
  editIndex.value = index;
  form.value = { ...restaurants.value[index] };
  logoFile.value = null;
};

const deleteItem = (index) => {
  restaurants.value.splice(index, 1);
  localStorage.setItem('myRestaurants', JSON.stringify(restaurants.value));
  Notify.create({ message: 'Deleted!', color: 'negative' });
};

const resetForm = () => {
  form.value = { name: '', address: '', phone: '', branches: '', logo: null };
  logoFile.value = null;
  editIndex.value = -1;
};
</script>

<style scoped>
/* Background Image Setup */
.custom-bg {
  background-image: url('~assets/bg4.jpg') !important;
  background-size: cover !important;
  background-position: center !important;
  background-attachment: fixed !important;
  min-height: 100vh !important;
}

/* Glassmorphism Effect */
.glass-effect {
  background: rgba(255, 255, 255, 0.2) !important;
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 12px;
}
</style>