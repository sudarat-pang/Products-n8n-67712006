<template>
  <div class="container py-5">
    <div class="text-center mb-4">
      <h2 class="fw-bold text-primary">📋 ระบบแสดงรายการสินค้า</h2>
      <p class="text-muted">ข้อมูลจาก n8n Webhook API</p>
    </div>

    <div class="card shadow-lg border-0 rounded-4">
      <div class="card-body">
        <div class="d-flex justify-content-between align-items-center mb-3">
          <h5 class="mb-0">รายการข้อมูล</h5>
          <button class="btn btn-primary" @click="fetchData" :disabled="loading">
            <span v-if="loading" class="spinner-border spinner-border-sm me-1"></span>
            🔄 {{ loading ? 'กำลังโหลด...' : 'โหลดข้อมูล' }}
          </button>
        </div>

        <div v-if="loading" class="text-center my-4">
          <div class="spinner-border text-primary"></div>
          <p class="mt-2">กำลังโหลดข้อมูล...</p>
        </div>

        <div class="table-responsive" v-if="products.length > 0">
          <table class="table table-hover align-middle text-center">
            <thead class="table-primary">
              <tr>
                <th>รหัสสินค้า</th>
                <th>ชื่อสินค้า</th>
                <th>จำนวน</th>
                <th>ราคา</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(product, index) in products" :key="index">
                <td>{{ product.number }}</td>
                <td>{{ product.name }}</td>
                <td>{{ product.qty }}</td>
                <td>{{ product.p }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-else-if="!loading" class="text-center text-muted py-4">
          ❌ ไม่มีข้อมูล (โปรดตรวจสอบว่า n8n กำลังรันอยู่)
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// ใช้ตัวแปรชื่อเดียวกับที่เรียกใน Template
const products = ref([])
const loading = ref(false)

const fetchData = async () => {
  loading.value = true
  try {
    // อย่าลืมตรวจสอบว่าใช้ Production URL หรือ Test URL นะครับ
    const response = await fetch('http://localhost:5678/webhook/data')
    const data = await response.json()
    products.value = data
  } catch (error) {
    console.error('Error fetching data:', error)
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchData()
})
</script>

<style>
body {
  background-color: #f8f9fa;
}
</style>