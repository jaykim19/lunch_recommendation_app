<script setup>
import { ref } from "vue";
import HomeView from "./views/HomeView.vue";
import SplashView from "./views/SplashView.vue";

const showSplash = ref(true);

function enterApp() {
  showSplash.value = false;
}

function focusHome() {
  if (showSplash.value) return;
  document.querySelector(".layout")?.focus({ preventScroll: true });
}
</script>

<template>
  <Transition name="page-fade" mode="out-in" @after-enter="focusHome">
    <SplashView v-if="showSplash" key="splash" @start="enterApp" />
    <HomeView v-else key="home" />
  </Transition>
</template>

<style>
.page-fade-enter-active,
.page-fade-leave-active {
  transition: opacity 0.28s ease, transform 0.28s ease;
}

.page-fade-enter-from {
  opacity: 0;
  transform: translateY(8px);
}

.page-fade-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}

@media (prefers-reduced-motion: reduce) {
  .page-fade-enter-active,
  .page-fade-leave-active {
    transition: none;
  }
}
</style>
