<template>
  <div class="min-h-screen" style="background: linear-gradient(135deg, #e0f2fe 0%, #ede9fe 100%);">
    <div class="container mx-auto py-10 px-4 md:px-8">

      <!-- Header -->
      <div class="flex flex-col md:flex-row md:items-center justify-between mb-8 gap-4">
        <div>
          <h1 class="text-3xl md:text-4xl font-extrabold text-gray-800 tracking-tight">🖥️ ระบบเบิกอุปกรณ์ IT</h1>
          <p class="text-gray-500 mt-1 text-sm">ข้อมูลดึงจาก n8n Webhook แบบ realtime</p>
        </div>
        <button
          @click="fetchData"
          :disabled="loading"
          class="inline-flex items-center gap-2 bg-indigo-600 hover:bg-indigo-700 disabled:opacity-50 text-white font-semibold py-2.5 px-6 rounded-xl shadow-lg transition hover:-translate-y-0.5 transform"
        >
          <span :class="{'animate-spin': loading}">🔄</span>
          {{ loading ? 'กำลังโหลด...' : 'รีเฟรชข้อมูล' }}
        </button>
      </div>

      <!-- Error Banner -->
      <div v-if="error" class="mb-6 flex items-start gap-3 bg-red-50 border border-red-200 text-red-700 px-5 py-4 rounded-2xl text-sm shadow-sm">
        <span class="text-lg">⚠️</span>
        <div>
          <p class="font-bold mb-1">เชื่อมต่อ Webhook ไม่ได้</p>
          <p class="text-red-500">{{ error }}</p>
          <p class="mt-2 text-red-400">💡 แก้ไข: เปิด n8n → ไปที่ workflow → กดปุ่ม <strong>"Execute workflow"</strong> ค้างไว้ แล้วกด รีเฟรชข้อมูล</p>
        </div>
        <button @click="error = null" class="ml-auto text-red-300 hover:text-red-600 font-bold text-lg">✕</button>
      </div>

      <!-- Summary Cards -->
      <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-8" v-if="rows.length > 0">
        <div class="bg-white/80 backdrop-blur rounded-2xl p-5 shadow-sm border border-white/60 flex flex-col items-center">
          <span class="text-3xl font-extrabold text-indigo-600">{{ rows.length }}</span>
          <span class="text-gray-400 text-sm mt-1">รายการทั้งหมด</span>
        </div>
        <div class="bg-white/80 backdrop-blur rounded-2xl p-5 shadow-sm border border-white/60 flex flex-col items-center">
          <span class="text-3xl font-extrabold text-emerald-500">{{ totalQty }}</span>
          <span class="text-gray-400 text-sm mt-1">จำนวนรวม</span>
        </div>
        <div class="bg-white/80 backdrop-blur rounded-2xl p-5 shadow-sm border border-white/60 flex flex-col items-center">
          <span class="text-3xl font-extrabold text-violet-500">{{ uniqueDepts }}</span>
          <span class="text-gray-400 text-sm mt-1">แผนก</span>
        </div>
        <div class="bg-white/80 backdrop-blur rounded-2xl p-5 shadow-sm border border-white/60 flex flex-col items-center">
          <span class="text-3xl font-extrabold text-amber-500">{{ uniqueItems }}</span>
          <span class="text-gray-400 text-sm mt-1">ประเภทอุปกรณ์</span>
        </div>
      </div>

      <!-- Table -->
      <div class="bg-white/70 backdrop-blur-xl rounded-3xl shadow-xl border border-white/50 overflow-hidden">
        <table class="min-w-full text-left">
          <thead class="bg-indigo-50/80 border-b border-indigo-100">
            <tr class="text-indigo-700 text-xs uppercase tracking-widest font-bold">
              <th class="py-4 px-6">#</th>
              <th class="py-4 px-6">ชื่อผู้เบิก</th>
              <th class="py-4 px-6">แผนก</th>
              <th class="py-4 px-6">อุปกรณ์</th>
              <th class="py-4 px-6 text-center">จำนวน</th>
              <th class="py-4 px-6">วันที่</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="loading">
              <td colspan="6" class="py-16 text-center">
                <div class="flex flex-col items-center gap-3 text-indigo-400">
                  <span class="text-4xl animate-pulse">⏳</span>
                  <span class="font-medium">กำลังดึงข้อมูลจาก n8n...</span>
                </div>
              </td>
            </tr>
            <tr v-else-if="rows.length === 0 && !error">
              <td colspan="6" class="py-16 text-center text-gray-400">
                <div class="flex flex-col items-center gap-2">
                  <span class="text-4xl">📭</span>
                  <span>ยังไม่มีข้อมูลการเบิก</span>
                </div>
              </td>
            </tr>
            <tr
              v-for="(row, i) in rows"
              :key="i"
              class="border-b border-gray-100/60 hover:bg-indigo-50/40 transition duration-150 group"
            >
              <td class="py-4 px-6 text-gray-300 font-mono text-sm">{{ i + 1 }}</td>
              <td class="py-4 px-6 font-semibold text-gray-800">{{ row.name }}</td>
              <td class="py-4 px-6">
                <span class="px-3 py-1 rounded-full text-xs font-bold"
                  :style="deptStyle(row.dept)">
                  {{ row.dept }}
                </span>
              </td>
              <td class="py-4 px-6 text-gray-700">{{ row.item }}</td>
              <td class="py-4 px-6 text-center">
                <span class="inline-block bg-indigo-100 text-indigo-700 font-bold text-sm px-3 py-1 rounded-full">{{ row.qty }}</span>
              </td>
              <td class="py-4 px-6 text-gray-400 text-sm font-mono">{{ row.date }}</td>
            </tr>
          </tbody>
        </table>
      </div>

      <p class="text-center text-gray-400 text-xs mt-6">🔗 Data source: n8n Webhook · localhost:5678/webhook-test/Equipmenp</p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const loading = ref(false)
const error = ref(null)
const rows = ref([])

const WEBHOOK_URL = 'http://localhost:5678/webhook-test/Equipmenp'

// Parse Thai message string into structured fields
// Format: "แจ้งเตือน: มีการเบิกอุปกรณ์ใหม่ ชื่อผู้เบิก: X แผนก: X อุปกรณ์: X จำนวน: X วันที่: X"
const parseMessage = (msg) => {
  const extract = (key, nextKeys) => {
    const pattern = new RegExp(`${key}:\\s*(.+?)(?:\\s+(?:${nextKeys.join('|')}):| *$)`)
    const m = msg.match(pattern)
    return m ? m[1].trim() : '-'
  }
  return {
    name: extract('ชื่อผู้เบิก', ['แผนก', 'อุปกรณ์', 'จำนวน', 'วันที่']),
    dept: extract('แผนก', ['อุปกรณ์', 'จำนวน', 'วันที่']),
    item: extract('อุปกรณ์', ['จำนวน', 'วันที่']),
    qty: extract('จำนวน', ['วันที่']),
    date: extract('วันที่', [])
  }
}

const fetchData = async () => {
  loading.value = true
  error.value = null
  try {
    const res = await fetch(WEBHOOK_URL)
    if (!res.ok) throw new Error(`HTTP ${res.status}: ${res.statusText}`)
    const data = await res.json()
    const arr = Array.isArray(data) ? data : [data]
    rows.value = arr.map(d => parseMessage(d.message || ''))
  } catch (e) {
    error.value = e.message
    rows.value = []
  } finally {
    loading.value = false
  }
}

const totalQty = computed(() => rows.value.reduce((s, r) => s + (parseInt(r.qty) || 0), 0))
const uniqueDepts = computed(() => new Set(rows.value.map(r => r.dept)).size)
const uniqueItems = computed(() => new Set(rows.value.map(r => r.item)).size)

const deptColors = {
  'ไอที': { bg: '#dbeafe', color: '#1d4ed8' },
  'บุคคล': { bg: '#fef9c3', color: '#92400e' },
  'การตลาด': { bg: '#dcfce7', color: '#166534' },
  'การเงิน': { bg: '#fce7f3', color: '#9d174d' },
}
const deptStyle = (dept) => {
  const c = deptColors[dept] || { bg: '#f3f4f6', color: '#374151' }
  return `background:${c.bg};color:${c.color}`
}

onMounted(fetchData)
</script>
