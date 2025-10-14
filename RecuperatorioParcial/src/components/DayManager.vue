<script setup lang="ts">
import { ref } from 'vue'
import DayCard from './DayCard.vue'
import type { IWeekDay } from '@/models/WeekDay'

const days = ref<IWeekDay[]>([
  { id: 1, name: 'Lunes', selected: false },
  { id: 2, name: 'Martes', selected: false },
  { id: 3, name: 'Miércoles', selected: false },
  { id: 4, name: 'Jueves', selected: false },
  { id: 5, name: 'Viernes', selected: false },
  { id: 6, name: 'Sábado', selected: false },
  { id: 7, name: 'Domingo', selected: false },
])

function selectDay(id: number) {
  days.value = days.value.map((day) => ({
    ...day,
    selected: day.id === id,
  }))
}
</script>

<template>
  <div class="bg-white min-h-screen text-center p-6">
    <h1 class="text-2xl font-bold mb-2 text-purple-700">Gestor de Días de la Semana</h1>
    <h2 class="text-lg mb-6 text-gray-600">Seleccionador de Días</h2>

    <div class="flex flex-wrap justify-center mb-6">
      <button
        v-for="day in days"
        :key="day.id"
        @click="selectDay(day.id)"
        class="m-1 px-4 py-2 rounded border transition-colors"
        :class="
          day.selected
            ? 'bg-purple-600 text-white border-purple-800'
            : 'bg-gray-100 text-gray-700 border-gray-300 hover:bg-purple-100'
        "
      >
        {{ day.name }}
      </button>
    </div>
    <div class="flex flex-wrap justify-center">
      <DayCard v-for="day in days" :key="day.id" :day="day" />
    </div>
  </div>
</template>
