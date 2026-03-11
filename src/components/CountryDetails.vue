<script>
export default {
  props: {
    countryCode: {
      type: String,
      required: true,
    },
  },
  data() {
    return {
      country: null,
    }
  },
  created() {
    fetch(
      `https://restcountries.com/v3.1/alpha/${this.countryCode}?fields=name,flags,capital,population,region,languages,currencies,borders`,
    )
      .then((res) => res.json())
      .then((data) => (this.country = data))
  },
}
</script>

<template>
  <p v-if="!country">Chargement...</p>
  <template v-else>
    <button @click="$emit('close')" style="margin-top: 24px">Revenir à la liste des pays</button>
    <div class="container">
      <div>
        <img :src="country.flags.svg" :alt="country.flags.alt" height="100px" />
      </div>
      <h2>{{ country.name.common }}</h2>
      <p>
        Capitale(s): <span v-for="capital in country.capital" :key="capital">{{ capital }}</span>
      </p>
      <p>Population: {{ country.population }}</p>
      <h4>Langues parlées:</h4>
      <span v-for="(language, index) in Object.values(country.languages)" :key="language"
        >{{ language }}{{ Object.values(country.languages).length !== index + 1 ? ', ' : '' }}
      </span>
      <h4>Devises:</h4>
      <span v-for="currency in country.currencies" :key="currency.name">{{ currency.name }}</span>

      <h4>Pays frontaliers:</h4>
      <span v-for="(border, index) in country.borders" :key="border"
        >{{ border }}{{ country.borders.length !== index + 1 ? ', ' : '' }}</span
      >
    </div>
  </template>
</template>

<style scoped>
.container {
  max-width: 600px;
  margin: auto;
  margin-top: 24px;
}
</style>
