<script setup>
import { onBeforeUnmount, ref } from "vue";

const emit = defineEmits(["start"]);

const SLIDE_DURATION_MS = 1100;
const slideDuration = `${SLIDE_DURATION_MS}ms`;
const isLoading = ref(false);
let startTimer;

function handleStart() {
  if (isLoading.value) return;

  isLoading.value = true;
  startTimer = setTimeout(() => emit("start"), SLIDE_DURATION_MS);
}

onBeforeUnmount(() => clearTimeout(startTimer));
</script>

<template>
  <main class="splash-page">
    <div class="splash-glow splash-glow-left" aria-hidden="true"></div>
    <div class="splash-glow splash-glow-right" aria-hidden="true"></div>

    <section class="splash-content" aria-labelledby="splash-title">
      <p class="splash-eyebrow">
        <span class="eyebrow-dot" aria-hidden="true"></span>
        오늘 점심도 맛있게
      </p>

      <div class="splash-visual" aria-hidden="true">
        <span class="food-chip food-chip-kimbap">🍙</span>
        <span class="food-chip food-chip-noodle">🍜</span>
        <span class="food-chip food-chip-salad">🥗</span>
        <span class="food-chip food-chip-burger">🍔</span>

        <div class="plate-shadow"></div>
        <div class="lunch-box">
          <div class="lunch-box-lid"></div>
          <span class="lunch-box-emoji">🍱</span>
          <span class="sparkle sparkle-one">✦</span>
          <span class="sparkle sparkle-two">✦</span>
        </div>
      </div>

      <div class="splash-copy">
        <p class="splash-kicker">LUNCH RECOMMENDATION</p>
        <h1 id="splash-title">오늘의 <span>한끼픽</span></h1>
        <p class="splash-description">
          매일 반복되는 메뉴 고민은 여기까지.<br />
          지금 기분에 딱 맞는 한 끼를 추천해 드려요.
        </p>
      </div>

      <button
        class="splash-start-button"
        :class="{ 'is-loading': isLoading }"
        type="button"
        :aria-disabled="isLoading"
        @click="handleStart"
      >
        <span class="button-fill" aria-hidden="true"></span>
        <span class="button-label" aria-live="polite">
          {{ isLoading ? "메뉴판 여는 중..." : "메뉴 고르러 가기" }}
        </span>
        <span class="button-arrow" aria-hidden="true">←</span>
      </button>

      <!-- <p class="splash-footnote">AI 맞춤 추천</p> -->
    </section>
  </main>
</template>

<style scoped>
.splash-page {
  position: relative;
  isolation: isolate;
  display: grid;
  place-items: center;
  min-width: 300px;
  min-height: 100vh;
  min-height: 100svh;
  overflow: hidden;
  padding: calc(34px + env(safe-area-inset-top, 0px)) 22px
    calc(28px + env(safe-area-inset-bottom, 0px));
  background:
    radial-gradient(circle at 50% 35%, rgba(255, 255, 255, 0.95), transparent 34%),
    linear-gradient(150deg, #fffdf7 0%, #fbf7ec 50%, #f5eddd 100%);
}

.splash-page::before {
  position: absolute;
  inset: 0;
  z-index: -2;
  background-image: radial-gradient(rgba(31, 122, 85, 0.12) 1px, transparent 1px);
  background-size: 24px 24px;
  content: "";
  mask-image: linear-gradient(to bottom, rgba(0, 0, 0, 0.62), transparent 78%);
}

.splash-glow {
  position: absolute;
  z-index: -1;
  width: min(58vw, 520px);
  aspect-ratio: 1;
  border-radius: 50%;
  filter: blur(2px);
  opacity: 0.55;
}

.splash-glow-left {
  top: -22%;
  left: -25%;
  background: radial-gradient(circle, rgba(44, 111, 145, 0.2), transparent 68%);
}

.splash-glow-right {
  right: -27%;
  bottom: -24%;
  background: radial-gradient(circle, rgba(232, 93, 63, 0.2), transparent 68%);
}

.splash-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: min(100%, 540px);
  text-align: center;
  animation: splash-enter 0.7s cubic-bezier(0.22, 1, 0.36, 1) both;
}

.splash-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  margin: 0 0 clamp(24px, 5vh, 44px);
  border: 1px solid rgba(31, 122, 85, 0.18);
  border-radius: 999px;
  padding: 7px 13px;
  background: rgba(255, 255, 255, 0.66);
  color: #536159;
  font-size: 0.78rem;
  font-weight: 800;
  backdrop-filter: blur(8px);
}

.eyebrow-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #1f7a55;
  box-shadow: 0 0 0 4px rgba(31, 122, 85, 0.11);
}

.splash-visual {
  position: relative;
  width: clamp(220px, 62vw, 290px);
  aspect-ratio: 1.25;
  margin-bottom: clamp(22px, 4vh, 34px);
}

.lunch-box {
  position: absolute;
  top: 18%;
  left: 50%;
  display: grid;
  place-items: center;
  width: 54%;
  aspect-ratio: 1.05;
  border: 2px solid rgba(21, 91, 64, 0.14);
  border-radius: 28px;
  background: linear-gradient(145deg, #fffdf8, #fff4dc);
  box-shadow:
    inset 0 -10px 20px rgba(242, 185, 75, 0.18),
    0 24px 38px rgba(80, 57, 31, 0.18);
  transform: translateX(-50%) rotate(-3deg);
  animation: box-float 3.2s ease-in-out infinite;
}

.lunch-box-lid {
  position: absolute;
  top: -8px;
  width: 72%;
  height: 14px;
  border-radius: 999px;
  background: #1f7a55;
  box-shadow: 0 4px 0 #155b40;
}

.lunch-box-emoji {
  font-size: clamp(4.3rem, 17vw, 6.2rem);
  filter: drop-shadow(0 8px 8px rgba(60, 45, 28, 0.12));
  transform: translateY(3px);
}

.plate-shadow {
  position: absolute;
  bottom: 7%;
  left: 50%;
  width: 50%;
  height: 13%;
  border-radius: 50%;
  background: rgba(64, 48, 31, 0.13);
  filter: blur(9px);
  transform: translateX(-50%);
  animation: shadow-pulse 3.2s ease-in-out infinite;
}

.food-chip {
  position: absolute;
  display: grid;
  place-items: center;
  width: 48px;
  height: 48px;
  border: 1px solid rgba(232, 223, 208, 0.9);
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.86);
  box-shadow: 0 10px 24px rgba(60, 45, 28, 0.12);
  font-size: 1.55rem;
  backdrop-filter: blur(8px);
}

.food-chip-kimbap {
  top: 1%;
  left: 5%;
  transform: rotate(-10deg);
  animation: chip-float 3.7s ease-in-out infinite;
}

.food-chip-noodle {
  top: 5%;
  right: 2%;
  transform: rotate(9deg);
  animation: chip-float 3.3s 0.35s ease-in-out infinite;
}

.food-chip-salad {
  bottom: 5%;
  left: 0;
  transform: rotate(7deg);
  animation: chip-float 3.5s 0.7s ease-in-out infinite;
}

.food-chip-burger {
  right: 4%;
  bottom: 2%;
  transform: rotate(-8deg);
  animation: chip-float 3.9s 0.15s ease-in-out infinite;
}

.sparkle {
  position: absolute;
  color: #e85d3f;
  font-size: 1.05rem;
  animation: sparkle 1.9s ease-in-out infinite;
}

.sparkle-one {
  top: 18%;
  right: 10%;
}

.sparkle-two {
  bottom: 16%;
  left: 8%;
  color: #f2b94b;
  animation-delay: 0.6s;
}

.splash-kicker {
  margin: 0 0 8px;
  color: #1f7a55;
  font-size: 0.74rem;
  font-weight: 900;
  letter-spacing: 0.14em;
}

.splash-copy h1 {
  margin: 0;
  color: #17201b;
  font-size: clamp(2.4rem, 10vw, 4rem);
  font-weight: 900;
  letter-spacing: -0.07em;
  line-height: 1.08;
}

.splash-copy h1 span {
  position: relative;
  color: #1f7a55;
}

.splash-copy h1 span::after {
  position: absolute;
  right: 0;
  bottom: -5px;
  left: 0;
  height: 7px;
  border-radius: 50%;
  background: rgba(242, 185, 75, 0.5);
  content: "";
  transform: rotate(-1deg);
}

.splash-description {
  margin: 18px 0 0;
  color: #667067;
  font-size: clamp(0.95rem, 3.5vw, 1.08rem);
  font-weight: 600;
  line-height: 1.75;
}

.splash-start-button {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  width: min(100%, 360px);
  min-height: 58px;
  margin-top: clamp(28px, 5vh, 42px);
  border: 0;
  border-radius: 16px;
  padding: 0 58px;
  background: linear-gradient(135deg, #155b40, #1f7a55 62%, #27936b);
  color: #fff;
  box-shadow: 0 16px 32px rgba(31, 122, 85, 0.28);
  font-size: 1rem;
  font-weight: 900;
  cursor: pointer;
  transition: transform 0.18s ease, box-shadow 0.18s ease;
}

.button-fill {
  position: absolute;
  inset: 0 0 0 auto;
  width: 0;
  background: linear-gradient(270deg, #1a6b4a, #1f7a55);
}

.button-label {
  position: relative;
}

.button-arrow {
  position: absolute;
  top: calc(50% - 20px);
  right: 9px;
  display: grid;
  place-items: center;
  width: 40px;
  height: 40px;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.16);
  font-size: 1.25rem;
  transition: transform 0.18s ease;
}

.splash-start-button.is-loading {
  background: #0f4531;
  cursor: progress;
}

.is-loading .button-fill {
  animation: button-fill v-bind(slideDuration) cubic-bezier(0.65, 0, 0.35, 1) both;
}

.is-loading .button-arrow {
  animation: button-slide v-bind(slideDuration) cubic-bezier(0.65, 0, 0.35, 1) both;
}

.splash-start-button:not(.is-loading):hover {
  box-shadow: 0 20px 38px rgba(31, 122, 85, 0.34);
  transform: translateY(-2px);
}

.splash-start-button:not(.is-loading):hover .button-arrow {
  transform: translateX(-3px);
}

.splash-start-button:active {
  transform: translateY(0);
}

.splash-start-button:focus-visible {
  outline: 3px solid rgba(44, 111, 145, 0.3);
  outline-offset: 4px;
}

.splash-footnote {
  margin: 14px 0 0;
  color: #8a8378;
  font-size: 0.76rem;
  font-weight: 700;
}

/* 채움 영역의 끝이 화살표를 따라가도록 두 애니메이션의 시작·끝 위치를 맞춘다. */
@keyframes button-fill {
  from {
    width: 58px;
  }
  to {
    width: 100%;
  }
}

@keyframes button-slide {
  from {
    right: 9px;
  }
  to {
    right: calc(100% - 49px);
  }
}

@keyframes splash-enter {
  from {
    opacity: 0;
    transform: translateY(18px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes box-float {
  0%,
  100% {
    transform: translateX(-50%) translateY(0) rotate(-3deg);
  }
  50% {
    transform: translateX(-50%) translateY(-8px) rotate(0deg);
  }
}

@keyframes shadow-pulse {
  0%,
  100% {
    opacity: 0.9;
    transform: translateX(-50%) scale(1);
  }
  50% {
    opacity: 0.55;
    transform: translateX(-50%) scale(0.88);
  }
}

@keyframes chip-float {
  0%,
  100% {
    translate: 0 0;
  }
  50% {
    translate: 0 -7px;
  }
}

@keyframes sparkle {
  0%,
  100% {
    opacity: 0.35;
    transform: scale(0.72) rotate(0);
  }
  50% {
    opacity: 1;
    transform: scale(1.18) rotate(16deg);
  }
}

@media (max-height: 700px) {
  .splash-page {
    padding-top: 22px;
    padding-bottom: 18px;
  }

  .splash-eyebrow {
    margin-bottom: 16px;
  }

  .splash-visual {
    width: 205px;
    margin-bottom: 14px;
  }

  .splash-description {
    margin-top: 12px;
  }

  .splash-start-button {
    min-height: 54px;
    margin-top: 20px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .splash-content,
  .lunch-box,
  .plate-shadow,
  .food-chip,
  .sparkle,
  .is-loading .button-fill,
  .is-loading .button-arrow {
    animation: none;
  }

  .is-loading .button-fill {
    width: 100%;
  }

  .is-loading .button-arrow {
    right: calc(100% - 49px);
  }

  .splash-start-button,
  .button-arrow {
    transition: none;
  }
}
</style>
