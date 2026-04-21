<template>
  <q-page class="q-pa-md custom-bg">
    <div class="row items-center q-mb-lg q-pa-md shadow-2 rounded-borders glass-effect">
      <div class="text-h4 text-weight-bold">Place New Order</div>
      <q-space />
      <q-btn color="white" text-color="primary" icon="arrow_back" label="Back to Items" @click="$router.push('/items')" push />
    </div>

    <div class="row q-col-gutter-lg">
      <div class="col-12 col-md-7">
        <div class="text-h6 q-mb-md text-white">Select Menu Items</div>
        <div class="row q-col-gutter-sm">
          <div v-for="(item, index) in menuItems" :key="index" class="col-6 col-sm-4">
            <q-card class="menu-card cursor-pointer shadow-2 glass-effect" @click="addToOrder(item)" bordered>
              <q-card-section class="q-pa-sm text-white">
                <div class="text-subtitle1 text-weight-medium">{{ item.name }}</div>
                <div class="text-yellow text-weight-bold">৳ {{ item.price }}</div>
              </q-card-section>
            </q-card>
          </div>
        </div>
      </div>

      <div class="col-12 col-md-5">
        <q-card class="q-pa-lg shadow-4 glass-effect">
          <div class="text-h5 q-mb-md text-white">Order Summary</div>
          
          <q-list bordered separator class="rounded-borders q-mb-md glass-effect">
            <q-item v-for="(item, index) in selectedItems" :key="index" class="text-white">
              <q-item-section>
                <q-item-label>{{ item.name }}</q-item-label>
              </q-item-section>
              <q-item-section side>
                <q-item-label class="text-weight-bold text-white">৳ {{ item.price }}</q-item-label>
              </q-item-section>
            </q-item>
            <q-item v-if="selectedItems.length === 0">
              <q-item-section class="text-grey-3">No items selected</q-item-section>
            </q-item>
          </q-list>

          <div class="text-h5 text-right q-mb-md text-white">Total: <span class="text-yellow text-weight-bold">৳ {{ totalAmount }}</span></div>

          <q-separator class="q-my-md bg-white" />

          <div class="text-subtitle1 q-mb-sm text-weight-medium text-white">Customer Details</div>
          <q-input v-model="formData.customerName" label="Customer Name" filled dark class="q-mb-sm" />
          <q-input v-model="formData.phone" label="Phone Number" filled dark class="q-mb-sm" />
          <q-input v-model="formData.tableNumber" label="Table Number" filled dark class="q-mb-sm" />
          <q-input v-model="formData.seatNumber" label="Seat Number" filled dark class="q-mb-sm" />

          <q-btn color="primary" label="Submit Order" icon="check_circle" class="full-width q-mt-lg" size="lg" @click="submitOrder" />
        </q-card>
      </div>
    </div>
  </q-page>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import { Notify } from 'quasar';

const router = useRouter();
const menuItems = ref([]);
const selectedItems = ref([]);
const formData = ref({ customerName: '', phone: '', tableNumber: '', seatNumber: '' });

onMounted(() => {
  const saved = localStorage.getItem('restaurantItems');
  if (saved) menuItems.value = JSON.parse(saved);
});

const addToOrder = (item) => {
  selectedItems.value.push(item);
  Notify.create({ message: `${item.name} added!`, color: 'info', timeout: 500 });
};

const totalAmount = computed(() => {
  return selectedItems.value.reduce((sum, item) => sum + parseFloat(item.price || 0), 0);
});

const submitOrder = () => {
  if (selectedItems.value.length === 0) {
    Notify.create({ message: 'Select at least one item!', color: 'negative' });
    return;
  }
  if (!formData.value.customerName) {
    Notify.create({ message: 'Customer Name is required!', color: 'negative' });
    return;
  }

  const orderData = { ...formData.value, items: selectedItems.value, total: totalAmount.value, timestamp: new Date().getTime() };
  localStorage.setItem('currentOrder', JSON.stringify(orderData));
  
  Notify.create({ message: 'Order submitted successfully!', color: 'positive' });
  router.push('/invoice');
};
</script>

<style scoped>
.custom-bg {
  background-image: url('~assets/bg2.jpg');
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
  background-repeat: no-repeat;
  min-height: 100vh;
}

.glass-effect {
  background: rgba(255, 255, 255, 0.2) !important;
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 12px;
}

.menu-card:hover {
  background-color: rgba(255, 255, 255, 0.4) !important;
  transform: scale(1.02);
}
</style>