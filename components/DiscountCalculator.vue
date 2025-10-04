<template>
  <div class="bg-gray-900 p-3 rounded-lg border border-blue-400 max-w-xs mx-auto">
    <h3 class="text-base font-bold text-center mb-3 text-blue-400">🧮 Calculadora</h3>
    
    <div class="space-y-2">
      <!-- Precio Original -->
      <div>
        <label class="block text-xs font-medium text-gray-300 mb-1">💰 Precio Original</label>
        <input 
          v-model.number="originalPrice"
          type="number" 
          placeholder="100"
          class="w-full p-1 text-sm bg-gray-800 border border-gray-600 rounded text-white focus:border-blue-400 focus:outline-none"
        />
      </div>

      <!-- Porcentaje de Descuento -->
      <div>
        <label class="block text-xs font-medium text-gray-300 mb-1">🏷️ Descuento (%)</label>
        <input 
          v-model.number="discountPercent"
          type="number" 
          placeholder="30"
          class="w-full p-1 text-sm bg-gray-800 border border-gray-600 rounded text-white focus:border-blue-400 focus:outline-none"
        />
      </div>

      <!-- Resultados -->
      <div v-if="originalPrice > 0" class="mt-3 space-y-2 max-h-60 overflow-y-auto">
        <!-- Precio con Descuento -->
        <div class="bg-green-900/30 p-1.5 rounded border border-green-500">
          <div class="text-xs text-gray-400">Precio final:</div>
          <div class="text-base font-bold text-green-400">S/ {{ discountPrice.toFixed(2) }}</div>
        </div>

        <!-- Comparación 3x2 vs Descuento -->
        <div class="bg-purple-900/30 p-1.5 rounded border border-purple-400">
          <div class="text-xs text-gray-400 mb-1">🔥 Mejor oferta:</div>
          
          <div class="grid grid-cols-2 gap-1 text-xs">
            <div>
              <div class="text-purple-300">3x2</div>
              <div class="text-xs font-bold">S/ {{ threexTwoPrice.toFixed(2) }}</div>
            </div>
            <div>
              <div class="text-blue-300">{{ discountPercent }}%</div>
              <div class="text-xs font-bold">S/ {{ (discountPrice * 3).toFixed(2) }}</div>
            </div>
          </div>

          <div class="mt-1 p-1 rounded text-xs" :class="betterDealClass">
            <div class="font-bold text-center text-xs">{{ betterDealSimple }}</div>
          </div>
        </div>

        <!-- Ahorro -->
        <div class="bg-yellow-900/30 p-1.5 rounded border border-yellow-500">
          <div class="text-xs text-gray-400">💵 Ahorras:</div>
          <div class="text-xs font-bold text-yellow-400">S/ {{ savings.toFixed(2) }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

const originalPrice = ref<number>(100)
const discountPercent = ref<number>(30)

// Precio con descuento
const discountPrice = computed(() => {
  return originalPrice.value * (1 - discountPercent.value / 100)
})

// Precio total con oferta 3x2 (pagas solo 2 productos)
const threexTwoPrice = computed(() => {
  return originalPrice.value * 2
})

// Precio total con descuento del porcentaje para 3 productos
const discountThreePrice = computed(() => {
  return discountPrice.value * 3
})

// Ahorro
const savings = computed(() => {
  return originalPrice.value - discountPrice.value
})

// Mejor oferta
const betterDeal = computed(() => {
  return threexTwoPrice.value < discountThreePrice.value ? '3x2' : 'descuento'
})

const betterDealClass = computed(() => {
  return betterDeal.value === '3x2' 
    ? 'bg-purple-600 text-white' 
    : 'bg-blue-600 text-white'
})

const betterDealSimple = computed(() => {
  return betterDeal.value === '3x2' 
    ? `🏆 3x2 es mejor`
    : `🏆 ${discountPercent.value}% es mejor`
})
</script>