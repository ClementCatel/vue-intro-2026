<script>
export default {
  props: {
    country: {
      type: Object,
      required: true,
    },
  },
}
</script>

<template>
  <div class="card">
    <img :src="country.flags.svg" :alt="country.flags.alt" height="50px" />
    <p>{{ country.name.common }}</p>
    <p>{{ country.population }} habitants</p>
    <p>Région: {{ country.region }}</p>
  </div>
</template>

<style scoped>
.card {
  padding: 1rem;
  background-color: oklch(96.8% 0.007 247.896);
  width: 200px;
  cursor: pointer;
}
.card:hover {
  background-color: oklch(98.4% 0.003 247.858);
}
</style>
