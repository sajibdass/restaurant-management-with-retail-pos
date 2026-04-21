<template>
  <q-page class="q-pa-md custom-bg">
    <div class="row q-col-gutter-md">
      <q-card v-for="item in store.items" :key="item.name" class="col-4">
        <q-card-section>
          <div class="text-h6">{{ item.name }}</div>
          <div>Price: ৳{{ item.price }}</div>
        </q-card-section>
      </q-card>
    </div>
  </q-page>
</template>

<script setup>
import { usePosStore } from 'stores/posStore';

const store = usePosStore();
</script>

<style scoped>
.custom-bg {
  background-image: url('~assets/bg3.jpg') !important;
  background-size: cover !important;
  background-position: center !important;
  background-attachment: fixed !important;
  min-height: 100vh !important;
}
</style>