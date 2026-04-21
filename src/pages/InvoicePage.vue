<template>
  <q-page class="q-pa-md custom-bg">
    <div class="row items-center q-mb-lg q-pa-md shadow-2 rounded-borders glass-effect">
      <div class="text-h4 text-white text-weight-bold">Invoice & Orders</div>
      <q-space />
      <q-btn color="secondary" icon="arrow_back" label="Back to Orders" @click="$router.push('/orders')" push />
    </div>

    <q-card class="shadow-4 glass-effect">
      <q-tabs v-model="tab" class="text-white" align="left" indicator-color="yellow" active-bg-color="white" active-color="primary">
        <q-tab name="upcoming" icon="schedule" label="Upcoming Orders" />
        <q-tab name="previous" icon="history" label="Previous Orders" />
      </q-tabs>

      <q-separator />

      <q-tab-panels v-model="tab" animated class="bg-transparent">
        <q-tab-panel name="upcoming">
          <div v-if="upcomingOrders.length === 0" class="text-center q-pa-lg text-white">
            <q-icon name="info" size="50px" />
            <div class="text-h6">No upcoming orders right now!</div>
          </div>
          <div class="row q-col-gutter-md">
            <div v-for="(order, index) in upcomingOrders" :key="index" class="col-12 col-md-6 col-lg-4">
              <q-card class="shadow-3 glass-effect">
                <q-card-section class="bg-primary text-white">
                  <div class="text-subtitle1 text-weight-bold">Order #{{ index + 1 }}</div>
                  <div class="text-caption">Customer: {{ order.customerName }}</div>
                </q-card-section>
                <q-card-section class="text-white">
                  <div class="text-body1">Table: <span class="text-weight-bold">{{ order.tableNumber }}</span></div>
                  <div class="text-body1">Total: <span class="text-yellow text-weight-bold">৳{{ order.total }}</span></div>
                </q-card-section>
                <q-card-actions align="right">
                  <q-btn flat color="white" icon="visibility" label="View" @click="viewInvoice(order)" />
                  <q-btn flat color="white" icon="download" label="Download" @click="downloadInvoice(order)" />
                  <q-btn flat color="white" icon="print" label="Print" @click="printInvoice(order)" />
                </q-card-actions>
              </q-card>
            </div>
          </div>
        </q-tab-panel>

        <q-tab-panel name="previous">
          <div v-if="previousOrders.length === 0" class="text-center q-pa-lg text-white">
            <q-icon name="history" size="50px" />
            <div class="text-h6">No history found.</div>
          </div>
          <q-list bordered class="glass-effect rounded-borders">
            <q-item v-for="(order, index) in previousOrders" :key="index" class="q-py-md text-white">
              <q-item-section avatar>
                <q-icon color="white" name="receipt_long" size="md" />
              </q-item-section>
              <q-item-section>
                <q-item-label class="text-weight-bold">{{ order.customerName }}</q-item-label>
                <q-item-label caption class="text-grey-3">Table: {{ order.tableNumber }} | Total: ৳{{ order.total }}</q-item-label>
              </q-item-section>
              <q-item-section side>
                <q-btn flat round color="white" icon="visibility" @click="viewInvoice(order)" />
              </q-item-section>
            </q-item>
          </q-list>
        </q-tab-panel>
      </q-tab-panels>
    </q-card>
  </q-page>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';

const tab = ref('upcoming');
const allOrders = ref([]);

onMounted(() => {
  const currentOrder = localStorage.getItem('currentOrder');
  const existingOrders = JSON.parse(localStorage.getItem('allOrders') || '[]');

  if (currentOrder) {
    const parsedOrder = JSON.parse(currentOrder);
    parsedOrder.status = 'upcoming'; 
    existingOrders.push(parsedOrder);
    localStorage.setItem('allOrders', JSON.stringify(existingOrders));
    localStorage.removeItem('currentOrder');
  }
  
  allOrders.value = existingOrders;
});

const upcomingOrders = computed(() => allOrders.value.filter(o => o.status === 'upcoming'));
const previousOrders = computed(() => allOrders.value.filter(o => o.status === 'completed'));

const viewInvoice = (order) => alert('Viewing Invoice: ' + order.customerName);
const printInvoice = (order) => window.print();
const downloadInvoice = (order) => alert('Downloading PDF...');
</script>

<style scoped>
.custom-bg {
  background-image: url('~assets/bg1.jpg');
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
  background-repeat: no-repeat;
  min-height: 100vh;
  background-color: transparent !important;
}

.glass-effect {
  background: rgba(255, 255, 255, 0.2) !important; /* হালকা স্বচ্ছ সাদা */
  backdrop-filter: blur(12px); /* ব্যাকগ্রাউন্ড ব্লার করে */
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.3); /* বর্ডারে হালকা সাদা আভা */
  border-radius: 12px;
}
</style>