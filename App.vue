<template>
  <div id="app">
    <h1>ML Dashboard</h1>
    <input v-model.number="inputValue" placeholder="Enter a number" />
    <button @click="addValue">Add Value</button>
    <ul>
      <li v-for="(val, idx) in values" :key="idx">{{ val }}</li>
    </ul>
    <div v-if="values.length">
      <h2>Stats</h2>
      <p>Mean: {{ mean }}</p>
      <p>Min: {{ min }}</p>
      <p>Max: {{ max }}</p>
      <p>Std: {{ std }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      inputValue: 0,
      values: []
    }
  },
  computed: {
    mean() {
      if (!this.values.length) return 0;
      return (this.values.reduce((a, b) => a + b, 0) / this.values.length).toFixed(2);
    },
    min() {
      return this.values.length ? Math.min(...this.values) : 0;
    },
    max() {
      return this.values.length ? Math.max(...this.values) : 0;
    },
    std() {
      if (!this.values.length) return 0;
      const mean = this.values.reduce((a, b) => a + b, 0) / this.values.length;
      const variance = this.values.reduce((a, b) => a + Math.pow(b - mean, 2), 0) / this.values.length;
      return Math.sqrt(variance).toFixed(2);
    }
  },
  methods: {
    addValue() {
      if (!isNaN(this.inputValue)) {
        this.values.push(this.inputValue);
        this.inputValue = 0;
      }
    }
  }
}
</script>

<style>
#app { font-family: Arial, sans-serif; margin: 2em; }
input { margin-right: 1em; }
</style>
