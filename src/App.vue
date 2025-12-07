<template>
  <div class="app">
    <UsersDataTable />
  </div>
</template>

<script setup>
import UsersDataTable from '@/components/UsersDataTable.vue';
</script>

<style lang="scss">
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', sans-serif;
  color: #616161;
}

.app  {
  padding: 16px;
}
</style>
