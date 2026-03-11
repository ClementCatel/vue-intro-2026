<script>
import CountryCard from './components/CountryCard.vue'
import SearchBar from './components/SearchBar.vue'
import RegionFilter from './components/RegionFilter.vue'
import CountryDetails from './components/CountryDetails.vue'

export default {
  components: {
    CountryCard,
    SearchBar,
    RegionFilter,
    CountryDetails,
  },
  data() {
    return {
      loadingCountries: false,
      countries: [],
      searchValue: '',
      selectedRegion: '',
      resetSearch: false,
      resetRegion: false,
      selectedCountry: null,
    }
  },
  computed: {
    filteredCountries() {
      return this.countries.filter((c) =>
        c.name.common.toLowerCase().includes(this.searchValue.toLowerCase()),
      )
    },
    filteredCountriesByRegion() {
      if (this.selectedRegion === 'Toutes les régions' || !this.selectedRegion)
        return this.filteredCountries
      return this.filteredCountries.filter(
        (c) => c.region.toLowerCase() === this.selectedRegion.toLowerCase(),
      )
    },
  },
  methods: {
    resetFilters() {
      this.searchValue = ''
      this.resetSearch = !this.resetSearch
      this.selectedRegion = ''
      this.resetRegion = !this.resetRegion
    },
    seeCountryDetails(code) {
      this.selectedCountry = code
    },
  },
  created() {
    this.loadingCountries = true
    fetch('https://restcountries.com/v3.1/all?fields=name,flags,population,region,cca3')
      .then((res) => res.json())
      .then((data) => (this.countries = data))
      .finally(() => (this.loadingCountries = false))
  },
}
</script>

<template>
  <h1>Explorateur de pays du monde</h1>

  <CountryDetails
    v-if="selectedCountry"
    :country-code="selectedCountry"
    @close="selectedCountry = null"
  />

  <template v-else>
    <div class="filters">
      <SearchBar @search="(val) => (searchValue = val)" :key="resetSearch" />
      <RegionFilter @select="(val) => (selectedRegion = val)" :key="resetRegion" />
      <button @click="resetFilters">Réinitialiser</button>
    </div>

    <p v-if="loadingCountries">Chargement de pays...</p>
    <p v-else>{{ filteredCountriesByRegion.length }} Pays</p>

    <div class="container">
      <CountryCard
        v-for="country in filteredCountriesByRegion"
        :key="country.name.common"
        :country="country"
        @click="seeCountryDetails(country.cca3)"
      >
      </CountryCard>
    </div>
  </template>
</template>

<style scoped>
.container {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.filters {
  display: inline-flex;
  gap: 8px;
}
</style>
