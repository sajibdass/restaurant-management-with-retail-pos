<template>
  <q-page class="q-pa-md custom-bg">
    <div class="row items-center q-mb-lg q-pa-md shadow-2 rounded-borders glass-effect">
      <div class="text-h4 text-white text-weight-bold">Menu Items</div>
      <q-space />
      <q-btn color="white" text-color="primary" icon="add" label="Add New Item" @click="openDialog()" push />
    </div>

    <div class="row q-col-gutter-md">
      <div v-for="(item, index) in items" :key="index" class="col-12 col-sm-6 col-md-4 col-lg-3">
        <q-card class="my-card shadow-3 glass-effect" bordered>
          <q-card-section class="bg-primary text-white">
            <div class="text-h6">{{ item.name }}</div>
            <div class="text-subtitle2 text-grey-2">{{ item.category }}</div>
          </q-card-section>

          <q-separator color="white" />

          <q-card-section class="flex flex-center q-pa-md">
            <div class="text-h4 text-weight-bold text-yellow">৳ {{ item.price }}</div>
          </q-card-section>

          <q-separator color="white" />

          <q-card-actions align="around">
            <q-btn icon="edit" label="Edit" flat color="white" @click="editItem(index)" />
            <q-btn icon="delete" label="Delete" flat color="red-3" @click="deleteItem(index)" />
          </q-card-actions>
        </q-card>
      </div>
    </div>

    <q-dialog v-model="showDialog" persistent>
      <q-card style="width: 400px" class="q-pa-sm glass-effect-dialog">
        <q-card-section class="bg-primary text-white">
          <div class="text-h6">{{ isEdit ? 'Edit Item' : 'Add New Item' }}</div>
        </q-card-section>

        <q-card-section class="q-pt-md">
          <q-input v-model="formData.name" label="Item Name" filled label-color="primary" class="q-mb-md" />
          <q-input v-model="formData.category" label="Category" filled label-color="primary" class="q-mb-md" />
          <q-input v-model="formData.price" label="Price" type="number" filled label-color="primary" prefix="৳ " />
        </q-card-section>

        <q-card-actions align="right" class="q-px-md">
          <q-btn label="Cancel" flat color="red-7" v-close-popup />
          <q-btn color="primary" :label="isEdit ? 'Update' : 'Save'" @click="saveItem" />
        </q-card-actions>
      </q-card>
    </q-dialog>
  </q-page>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { Notify } from 'quasar';

const items = ref([]);
const showDialog = ref(false);
const isEdit = ref(false);
const editIndex = ref(-1);
const formData = ref({ name: '', category: '', price: '' });

onMounted(() => {
  const saved = localStorage.getItem('restaurantItems');
  if (saved) items.value = JSON.parse(saved);
});

const openDialog = () => {
  formData.value = { name: '', category: '', price: '' };
  isEdit.value = false;
  showDialog.value = true;
};

const saveItem = () => {
  if (!formData.value.name || !formData.value.price) {
    Notify.create({ message: 'Name and Price are mandatory!', color: 'negative' });
    return;
  }
  if (isEdit.value) {
    items.value[editIndex.value] = { ...formData.value };
  } else {
    items.value.push({ ...formData.value });
  }
  localStorage.setItem('restaurantItems', JSON.stringify(items.value));
  showDialog.value = false;
  Notify.create({ message: 'Item saved successfully!', color: 'positive' });
};

const editItem = (index) => {
  editIndex.value = index;
  formData.value = { ...items.value[index] };
  isEdit.value = true;
  showDialog.value = true;
};

const deleteItem = (index) => {
  items.value.splice(index, 1);
  localStorage.setItem('restaurantItems', JSON.stringify(items.value));
  Notify.create({ message: 'Item deleted!', color: 'negative' });
};
</script>

<style scoped>
/* Background Image Setup */
.custom-bg {
  background-image: url('~assets/bg3.jpg') !important;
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

.glass-effect-dialog {
  background: rgba(255, 255, 255, 0.95) !important;
  backdrop-filter: blur(15px);
  border-radius: 15px;
}

.my-card:hover {
  transform: translateY(-5px);
  background: rgba(255, 255, 255, 0.3) !important;
}
</style>