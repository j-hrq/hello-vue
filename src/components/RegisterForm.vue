<template>
  <div class="min-h-screen bg-gray-100 flex items-center justify-center">
    <div class="bg-white p-8 rounded-2xl shadow-md w-full max-w-md">
      <h2 class="text-2xl font-bold text-gray-800 mb-6">Criar conta</h2>

      <div class="mb-4">
        <label class="block text-sm font-medium text-gray-700 mb-1">Nome</label>
        <input
          v-model="form.name"
          type="text"
          placeholder="Seu nome"
          class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
      </div>

      <div class="mb-6">
        <label class="block text-sm font-medium text-gray-700 mb-1">Email</label>
        <input
          v-model="form.email"
          type="email"
          placeholder="seu@email.com"
          class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
      </div>

      <button
        @click="register"
        :disabled="loading"
        class="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 transition disabled:opacity-50"
      >
        {{ loading ? 'Cadastrando...' : 'Cadastrar' }}
      </button>

      <p v-if="error" class="mt-4 text-red-500 text-sm">{{ error }}</p>
      <p v-if="success" class="mt-4 text-green-500 text-sm">Cadastro realizado com sucesso!</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({ name: '', email: '' })
const loading = ref(false)
const error = ref(null)
const success = ref(false)

async function register() {
  loading.value = true
  error.value = null
  success.value = false

  await new Promise(resolve => setTimeout(resolve, 2000))

  try {
    const response = await fetch(`${import.meta.env.VITE_API_URL}/users`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form.value),
    })

    if (!response.ok) {
      const data = await response.json()
      throw new Error(data.message || 'Erro ao cadastrar usuário')
    }

    success.value = true
    form.value = { name: '', email: '' }
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}
</script>