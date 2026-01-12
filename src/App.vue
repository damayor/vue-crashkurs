<template>
  <button v-on:click="increment">    Zählerstand: {{ count }}  </button>
</template>

<script>
  export default {
    data() {
      return {
        count: 0
      }
    },
    methods: {
      increment() {
        this.count++
      }
    }
  }
</script>

<style>

</style>