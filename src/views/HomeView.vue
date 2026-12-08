<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from "vue";
import FoodCard from "../components/FoodCard.vue";
import RouletteButton from "../components/RouletteButton.vue";
import ChoiceButtons from "../components/ChoiceButtons.vue";
import ResultCard from "../components/ResultCard.vue";
import AiRecommendInput from "../components/AiRecommendInput.vue";
import { useFoodStore } from "../stores/foodStore";

const store = useFoodStore();
const showCategoryOptions = ref(false);
const categorySelectRef = ref(null);
const aiRecommendRef = ref(null);
const isPicking = ref(false);
const isAiPicking = ref(false);
const loadingText = ref("");
const pickTimeoutId = ref(null);
const activeAiRequestId = ref(null);

const isCardLoading = computed(() => isPicking.value || isAiPicking.value);

const boundSelectedCategories = computed({
  get() {
    return [...store.selectedCategories];
  },
  set(nextCategories) {
    store.setSelectedCategories(nextCategories);
  },
});
const isAllCategoriesSelected = computed(
  () =>
    store.categories.length > 0 &&
    boundSelectedCategories.value.length === store.categories.length,
);
const isCategorySelectionIndeterminate = computed(
  () =>
    boundSelectedCategories.value.length > 0 &&
    boundSelectedCategories.value.length < store.categories.length,
);
const hasSelectedCategories = computed(() => boundSelectedCategories.value.length > 0);
const displayFood = computed(() => (isCardLoading.value ? null : store.currentFood));
const displayEmptyMessage = computed(() => store.emptyMessage);
const selectedCategoryCount = computed(() => boundSelectedCategories.value.length);
const availableMenuCount = computed(() => store.filteredFoods.length);
const categorySummary = computed(() => {
  if (isAllCategoriesSelected.value) {
    return `전체 카테고리에서 추천받기`;
  }

  if (boundSelectedCategories.value.length === 0) {
    return `선택된 카테고리 없음`;
  }

  return `선택한 카테고리 ${boundSelectedCategories.value.length}개에서 추천받기`;
});

onMounted(() => {
  store.loadState();
  document.addEventListener("pointerdown", onOutsidePointerDown);
  document.addEventListener("keydown", onEscapeKeyDown);
});

onBeforeUnmount(() => {
  document.removeEventListener("pointerdown", onOutsidePointerDown);
  document.removeEventListener("keydown", onEscapeKeyDown);
  if (pickTimeoutId.value) {
    clearTimeout(pickTimeoutId.value);
    pickTimeoutId.value = null;
  }
  aiRecommendRef.value?.cancelRecommendation();
});

function onPick() {
  if (isPicking.value || !hasSelectedCategories.value) return;

  aiRecommendRef.value?.cancelRecommendation();
  activeAiRequestId.value = null;
  isAiPicking.value = false;
  loadingText.value = "";
  isPicking.value = true;

  const delay = 1500 + Math.floor(Math.random() * 1000);
  pickTimeoutId.value = window.setTimeout(() => {
    store.pickRandomFood();
    isPicking.value = false;
    pickTimeoutId.value = null;
  }, delay);
}

function onStartAiPick(data) {
  if (pickTimeoutId.value) {
    clearTimeout(pickTimeoutId.value);
    pickTimeoutId.value = null;
  }
  isPicking.value = false;
  activeAiRequestId.value = data.requestId;
  loadingText.value = data.loadingText || "AI가 메뉴를 분석 중이에요... ✨";
  isAiPicking.value = true;
}

function onFinishAiPick({ requestId, success, food }) {
  if (requestId !== activeAiRequestId.value) return;

  activeAiRequestId.value = null;
  isAiPicking.value = false;
  loadingText.value = "";
  if (success && food) {
    store.setAiFood(food);
  }
}

function onConfirm() {
  store.confirmCurrentFood();
}

function onReject() {
  store.rejectCurrentFood();
}

function onRestart() {
  store.resetRound();
}

function onToggleSelectAll(checked) {
  boundSelectedCategories.value = checked ? [...store.categories] : [];
}

function onOutsidePointerDown(event) {
  if (!showCategoryOptions.value) return;
  if (categorySelectRef.value?.contains(event.target)) return;
  showCategoryOptions.value = false;
}

function onEscapeKeyDown(event) {
  if (event.key !== "Escape") return;
  showCategoryOptions.value = false;
}
</script>

<template>
  <main class="layout">
    <header class="hero">
      <div class="hero-copy">
        <span class="hero-kicker">Lunch Recommendation</span>
        <div class="hero-title-wrap">
          <span class="hero-icon" aria-hidden="true">🍱</span>
          <h1>오늘의 한끼픽</h1>
        </div>
        <p>
          고민은 짧게, 점심은 맛있게.<br />
          원하는 카테고리를 고르고 오늘의 메뉴를 뽑아보세요.
        </p>
      </div>
      <!-- <div class="hero-stats" aria-label="추천 현황">
        <span>
          <strong>{{ selectedCategoryCount }}</strong>
          카테고리
        </span>
        <span>
          <strong>{{ availableMenuCount }}</strong>
          메뉴 후보
        </span>
      </div> -->
    </header>

    <AiRecommendInput
      ref="aiRecommendRef"
      :isLoading="isAiPicking"
      @start-ai-pick="onStartAiPick"
      @finish-ai-pick="onFinishAiPick"
    />

    <section class="toolbar">
      <div class="toolbar-heading">
        <!-- <span class="section-label">카테고리 필터</span> -->
        <!-- <span class="toolbar-hint">입맛에 맞는 후보만 남겨요</span> -->
      </div>
      <div ref="categorySelectRef" class="category-select-wrap">
        <!--<button
          id="category-select-trigger"
          class="category-select-trigger"
          type="button"
          @click="showCategoryOptions = !showCategoryOptions"
        >
          {{ categorySummary }}
        </button>-->

        <div v-if="showCategoryOptions" class="category-options">
          <label class="category-option category-option-all">
            <input
              type="checkbox"
              :checked="isAllCategoriesSelected"
              :indeterminate.prop="isCategorySelectionIndeterminate"
              @change="onToggleSelectAll($event.target.checked)"
            />
            <span>전체선택</span>
          </label>
          <label v-for="category in store.categories" :key="category" class="category-option">
            <input
              v-model="boundSelectedCategories"
              type="checkbox"
              :value="category"
            />
            <span>{{ category }}</span>
          </label>
        </div>
      </div>

      <!-- <button class="ghost-btn reset-btn" @click="store.resetAllStats">🗑️ 초기화</button> -->
    </section>

    <FoodCard
      :food="displayFood"
      :emptyMessage="displayEmptyMessage"
      :isLoading="isCardLoading"
      :loadingText="loadingText"
    />

    <RouletteButton :disabled="isPicking || !hasSelectedCategories" @pick="onPick" />

    <button
      class="ghost-btn reset-btn"
      type="button"
      :disabled="!hasSelectedCategories"
      @click="store.resetAllStats"
    >
      선택과 기록 초기화
    </button>

    <ChoiceButtons :disabled="!store.currentFood || !!store.confirmedFood" @confirm="onConfirm" @reject="onReject" />

    <ResultCard :confirmedFood="store.confirmedFood" @restart="onRestart" />

    <!-- <details class="stats stats-accordion">
      <summary>통계 보기</summary>
      <div class="stats-content">
        <p>오늘 확정 횟수: {{ store.picksToday }}회</p>
        <h4>최근 확정 메뉴</h4>
        <ul>
          <li v-for="food in store.recentConfirmedFoods" :key="food.id">{{ food.name }}</li>
        </ul>
        <p v-if="store.recentConfirmedFoods.length === 0" class="placeholder">아직 확정된 메뉴가 없어요.</p>
      </div>
    </details> -->
    <!-- <p class="placeholder layout-note">메뉴 종류는 계속 업데이트 될 예정입니다.</p> -->

    <footer class="app-footer">
      <!-- <p class="creator-text">기획/개발: 김지영, 윤혜준</p> -->
      <!-- <p class="copyright-text">Copyright &copy; 2026 브릿지듀오  All rights reserved.</p> -->
    </footer>
  </main>
</template>
