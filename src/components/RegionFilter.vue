<script>
export default {
  data() {
    return {
      options: ['Toutes les régions', 'Africa', 'Americas', 'Asia', 'Europe', 'Oceania'],
      selectedOption: 'Toutes les régions',
    }
  },
}
</script>

<template>
  <select
    name="regions"
    id="regions"
    v-model="selectedOption"
    @change="$emit('select', selectedOption)"
  >
    <option v-for="option in options" :key="option" :value="option">{{ option }}</option>
  </select>
</template>
