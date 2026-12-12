<template>
  <v-app>
    <v-app-bar title="線上庫存管理系統">
      <v-btn to="/dashboard">總覽</v-btn>
      <v-btn to="/products">商品</v-btn>
      <v-btn to="/categories">分類</v-btn>
      <v-btn to="/about">關於</v-btn>
    </v-app-bar>
    <v-main>
      <router-view />
    </v-main>
  </v-app>
</template>

<script setup>
  //
</script>
