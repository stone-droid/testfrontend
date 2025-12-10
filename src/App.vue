<template>
  <div class="app">
    <header class="header">
      <h1>Vue + Node.js + MySQL 全栈演示</h1>
      <p>前端(Vercel) + 后端(Koyeb) + 数据库(Railway)</p>
    </header>

    <main class="main">
      <div class="card">
        <h2>获取数据库消息</h2>
        <div class="status" :class="{ connected: isConnected, disconnected: !isConnected }">
          {{ isConnected ? '✅ 后端服务已连接' : '❌ 后端服务未连接' }}
        </div>
        
        <div class="actions">
          <button 
            @click="fetchHello" 
            :disabled="loading"
            class="btn-primary"
          >
            {{ loading ? '请求中...' : '获取 Hello World' }}
          </button>
          
          <button 
            @click="testConnection" 
            :disabled="loading"
            class="btn-secondary"
          >
            测试数据库连接
          </button>
          
          <button 
            @click="checkHealth" 
            :disabled="loading"
            class="btn-outline"
          >
            健康检查
          </button>
        </div>

        <div v-if="message" class="result">
          <h3>数据库消息:</h3>
          <div class="message-box">
            {{ message }}
          </div>
          <p class="source">来源: {{ source }}</p>
        </div>

        <div v-if="error" class="error">
          <h3>错误信息:</h3>
          <p>{{ error }}</p>
        </div>

        <div class="info">
          <h3>部署架构:</h3>
          <ul>
            <li><strong>前端:</strong> Vue.js (部署在 Vercel)</li>
            <li><strong>后端:</strong> Node.js + Express (部署在 Koyeb)</li>
            <li><strong>数据库:</strong> MySQL (部署在 Railway)</li>
          </ul>
        </div>
      </div>

      <div class="card">
        <h3>API 响应详情:</h3>
        <pre class="response">{{ JSON.stringify(apiResponse, null, 2) }}</pre>
      </div>
    </main>

    <footer class="footer">
      <p>学习全栈开发与云部署 | 数据流: 前端 → 后端 API → MySQL 数据库</p>
    </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

// 根据环境配置 API 基础 URL
const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000'

const loading = ref(false)
const message = ref('')
const source = ref('')
const error = ref('')
const isConnected = ref(false)
const apiResponse = ref({})

// 创建 axios 实例
const api = axios.create({
  baseURL: API_BASE_URL,
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  }
})

// 获取 Hello World 消息
const fetchHello = async () => {
  loading.value = true
  error.value = ''
  message.value = ''
  source.value = ''
  
  try {
    const response = await api.get('/api/hello')
    apiResponse.value = response.data
    
    if (response.data.success) {
      message.value = response.data.message
      source.value = response.data.source
      isConnected.value = true
    } else {
      error.value = response.data.message
    }
  } catch (err) {
    error.value = `请求失败: ${err.message}`
    if (err.response) {
      error.value += ` (状态码: ${err.response.status})`
    }
    isConnected.value = false
  } finally {
    loading.value = false
  }
}

// 测试数据库连接
const testConnection = async () => {
  loading.value = true
  error.value = ''
  
  try {
    const response = await api.get('/api/test-db')
    apiResponse.value = response.data
    
    if (response.data.success) {
      alert(`✅ 数据库连接成功！测试结果: ${response.data.result}`)
      isConnected.value = true
    } else {
      error.value = response.data.message
    }
  } catch (err) {
    error.value = `测试失败: ${err.message}`
    isConnected.value = false
  } finally {
    loading.value = false
  }
}

// 健康检查
const checkHealth = async () => {
  loading.value = true
  error.value = ''
  
  try {
    const response = await api.get('/api/health')
    apiResponse.value = response.data
    
    if (response.data.status === 'ok') {
      alert(`✅ 服务健康！时间: ${new Date(response.data.timestamp).toLocaleString()}`)
      isConnected.value = true
    }
  } catch (err) {
    error.value = `健康检查失败: ${err.message}`
    isConnected.value = false
  } finally {
    loading.value = false
  }
}

// 页面加载时自动检查连接
checkHealth()
</script>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.header {
  text-align: center;
  padding: 2rem 1rem;
  background: rgba(0, 0, 0, 0.2);
}

.header h1 {
  margin: 0;
  font-size: 2.5rem;
  font-weight: 700;
}

.header p {
  margin: 0.5rem 0 0;
  opacity: 0.9;
  font-size: 1.1rem;
}

.main {
  flex: 1;
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
  width: 100%;
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
}

@media (min-width: 768px) {
  .main {
    grid-template-columns: 2fr 1fr;
  }
}

.card {
  background: rgba(255, 255, 255, 0.95);
  color: #333;
  border-radius: 16px;
  padding: 2rem;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(10px);
}

.card h2, .card h3 {
  margin-top: 0;
  color: #2d3748;
}

.status {
  padding: 0.75rem;
  border-radius: 8px;
  margin: 1rem 0;
  font-weight: 600;
  text-align: center;
}

.status.connected {
  background: #c6f6d5;
  color: #22543d;
  border: 2px solid #38a169;
}

.status.disconnected {
  background: #fed7d7;
  color: #742a2a;
  border: 2px solid #e53e3e;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin: 1.5rem 0;
}

button {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-primary {
  background: #4299e1;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background: #3182ce;
  transform: translateY(-2px);
}

.btn-secondary {
  background: #48bb78;
  color: white;
}

.btn-secondary:hover:not(:disabled) {
  background: #38a169;
  transform: translateY(-2px);
}

.btn-outline {
  background: transparent;
  color: #4299e1;
  border: 2px solid #4299e1;
}

.btn-outline:hover:not(:disabled) {
  background: #4299e1;
  color: white;
}

.result {
  margin-top: 2rem;
  padding: 1.5rem;
  background: #f7fafc;
  border-radius: 8px;
  border-left: 4px solid #4299e1;
}

.message-box {
  font-size: 1.5rem;
  font-weight: bold;
  color: #2d3748;
  padding: 1rem;
  background: white;
  border-radius: 8px;
  border: 2px solid #e2e8f0;
  margin: 1rem 0;
}

.source {
  color: #718096;
  font-style: italic;
  text-align: right;
  margin-top: 0.5rem;
}

.error {
  margin-top: 1rem;
  padding: 1rem;
  background: #fff5f5;
  border-radius: 8px;
  border-left: 4px solid #e53e3e;
  color: #c53030;
}

.info {
  margin-top: 2rem;
  padding-top: 1.5rem;
  border-top: 2px solid #e2e8f0;
}

.info ul {
  list-style: none;
  padding: 0;
}

.info li {
  padding: 0.5rem 0;
  border-bottom: 1px solid #e2e8f0;
}

.info li:last-child {
  border-bottom: none;
}

.response {
  background: #2d3748;
  color: #cbd5e0;
  padding: 1rem;
  border-radius: 8px;
  overflow-x: auto;
  font-size: 0.875rem;
  max-height: 300px;
}

.footer {
  text-align: center;
  padding: 1.5rem;
  background: rgba(0, 0, 0, 0.3);
  margin-top: 2rem;
  font-size: 0.9rem;
  opacity: 0.9;
}
</style>