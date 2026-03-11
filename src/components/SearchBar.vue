<script>
export default {
  data() {
    return {
      searchText: '',
    }
  },
}
</script>

<template>
  <input
    type="text"
    v-model="searchText"
    placeholder="Rechercher"
    @input="$emit('search', searchText)"
  />
</template>
