<script setup>
import { ref } from 'vue'

const valor = ref(0)
const resultado = ref(0)
const moeda = ref('USD')
const carregando = ref(false)
const erro = ref('')

const converter = async () => {
  erro.value = ''
  carregando.value = true

  try {
    const resposta = await fetch('https://api.exchangerate-api.com/v4/latest/BRL')
    const dados = await resposta.json()

    const taxa = dados.rates[moeda.value]
    resultado.value = (valor.value * taxa).toFixed(2)
  } catch (e) {
    erro.value = 'Erro ao buscar cotação 😢'
  } finally {
    carregando.value = false
  }
}
</script>

<template>
  <div class="container">
    <h1>💰 Conversor de Moeda</h1>

    <input
      v-model="valor"
      type="number"
      placeholder="Digite o valor em BRL"
    />

    <select v-model="moeda">
      <option value="USD">Dólar (USD)</option>
      <option value="EUR">Euro (EUR)</option>
    </select>

    <button @click="converter">
      Converter
    </button>

    <p v-if="carregando">Carregando...</p>
    <p v-if="erro">{{ erro }}</p>

    <p v-if="resultado">
      Resultado: {{ resultado }} {{ moeda }}
    </p>
  </div>
</template>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f4f4;
}

.container {
  max-width: 400px;
  margin: 60px auto;
  padding: 20px;
  background: white;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

input, select, button {
  display: block;
  width: 90%;
  margin: 10px auto;
  padding: 10px;
  font-size: 16px;
}

button {
  background: #42b883;
  color: white;
  border: none;
  cursor: pointer;
  border-radius: 6px;
}

button:hover {
  background: #369870;
}
</style>