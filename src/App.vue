<template>
  <div id="app">
    <nav>
      <router-link to="/">首页</router-link>
    </nav>
    <router-view />
  </div>
</template>

<script setup>
</script>

<style>
#app {
  font-family: Avenir, sans-serif;
  text-align: center;
  margin-top: 40px;
}
nav a {
  margin: 0 10px;
  text-decoration: none;
  color: #42b983;
}
</style>
