<script setup lang="ts">
import type { IWeekDay } from '@/models/WeekDay'
const props = defineProps<{
  day: IWeekDay
}>()
</script>

<template>
  <div
    class="p-4 m-2 rounded-lg border text-center transition-colors"
    :class="day.selected
      ? 'bg-purple-600 text-white border-purple-800'
      : 'bg-gray-100 text-gray-700 border-gray-300'"
  >
    {{ day.name }}
  </div>
</template>
