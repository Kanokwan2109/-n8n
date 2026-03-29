<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

// 1. สร้างตัวแปร reactive สำหรับเก็บข้อมูลสินค้า
const products = ref([])
const loading = ref(true)
const error = ref(null)

// 2. ฟังก์ชันดึงข้อมูลจาก n8n Webhook
const fetchProducts = async () => {
  // *** สำคัญ: เปลี่ยน URL เป็น Webhook ของคุณจาก n8n ***
  const webhookUrl = 'https://devkong.app.n8n.cloud/webhook/8801c45f-2d6b-41f3-89ee-da5fc1fa2071'
  
  try {
    const response = await axios.get(webhookUrl)
    // ตรวจสอบว่าข้อมูลที่ได้มาเป็น Array หรือไม่
    products.value = Array.isArray(response.data) ? response.data : [response.data]
    loading.value = false
  } catch (err) {
    console.error('Fetch error:', err)
    error.value = 'ไม่สามารถดึงข้อมูลได้ กรุณาตรวจสอบการรัน n8n'
    loading.value = false
  }
}

// 3. รันฟังก์ชันดึงข้อมูลเมื่อหน้าเว็บโหลดเสร็จ
onMounted(() => {
  fetchProducts()
})
</script>

<template>
  <div class="app-container">
    <header>
      <h1>🛒 ระบบแสดงรายการสินค้า (Vue.js 3 + n8n)</h1>
      <p>ข้อมูลดึงมาจาก Google Sheets ผ่าน n8n API</p>
    </header>

    <main>
      <div v-if="loading" class="status">กำลังดึงข้อมูล...</div>
      
      <div v-else-if="error" class="status error">{{ error }}</div>

      <table v-else class="product-table">
        <thead>
          <tr>
            <th>รหัสสินค้า</th>
            <th>ชื่อสินค้า</th>
            <th>จำนวน</th>
            <th>ราคา (บาท)</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in products" :key="item.รหัสสินค้า">
            <td>{{ item.รหัสสินค้า }}</td>
            <td>{{ item.ชื่อสินค้า }}</td>
            <td>{{ item.จำนวน }}</td>
            <td>{{ item.ราคา }}</td>
          </tr>
        </tbody>
      </table>
    </main>
  </div>
</template>

<style scoped>
.app-container {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Inter', sans-serif;
}

header {
  text-align: center;
  margin-bottom: 30px;
}

.product-table {
  width: 100%;
  border-collapse: collapse;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.product-table th, .product-table td {
  border: 1px solid #ddd;
  padding: 12px;
  text-align: left;
}

.product-table th {
  background-color: #42b883; /* สีเขียว Vue */
  color: white;
}

.product-table tr:nth-child(even) {
  background-color: #f9f9f9;
}

.product-table tr:hover {
  background-color: #f1f1f1;
}

.status {
  text-align: center;
  padding: 20px;
  font-size: 1.2rem;
}

.error {
  color: red;
}
</style>