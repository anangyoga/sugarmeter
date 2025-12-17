<script setup>
import { ref, computed, onMounted } from "vue";
const sugarLevel = ref(Number(localStorage.getItem("sugar") || 0));
const sugarIntake = ref(0);
const MAX_SUGAR = 24;
const today = new Date().toLocaleDateString("en-GB");
const lastSugarDate = ref(localStorage.getItem("lastSugarDate") || null);

onMounted(() => {
  if (!lastSugarDate.value) {
    lastSugarDate.value = today;
    localStorage.setItem("lastSugarDate", lastSugarDate.value);
  } else if (lastSugarDate.value !== today) {
    sugarLevel.value = 0;
    localStorage.setItem("sugar", 0);
    localStorage.setItem("lastSugarDate", today);
  }
});

const calculateSugarIntake = () => {
  sugarLevel.value += Number(sugarIntake.value);
  localStorage.setItem("sugar", sugarLevel.value);
  sugarIntake.value = 0;
  localStorage.setItem("lastSugarDate", today);
};

const progressPercent = computed(() => {
  if (sugarLevel.value <= 0) return 0;
  return Math.min((sugarLevel.value / MAX_SUGAR) * 100, 100);
});

const progressColor = computed(() => {
  if (sugarLevel.value === 0) return "transparent";
  if (sugarLevel.value >= 24) return "bg-red-500";
  if (sugarLevel.value >= 15) return "bg-yellow-400";
  return "bg-green-500";
});
</script>

<template>
  <div class="min-h-screen bg-neutral-100 flex justify-center">
    <!-- Mobile container -->
    <div class="w-full max-w-sm px-4 py-10">
      <h1 class="text-xl font-medium text-neutral-900">Sugar Tracker</h1>
      <p class="text-xs text-neutral-400 mt-1 leading-snug mb-8">
        The 25gr daily cap is based on American Heart Association guidelines for
        children.
      </p>

      <!-- Card -->
      <div class="bg-white border border-neutral-200 rounded-lg p-5 space-y-5">
        <div>
          <p class="text-sm text-neutral-500 mb-1">Sugar level*</p>
          <p class="text-3xl font-medium text-neutral-900">
            {{ sugarLevel }}
            <span class="text-base font-normal text-neutral-400">gr</span>
          </p>
        </div>

        <!-- Progress -->
        <div>
          <div class="w-full h-2 bg-neutral-200 rounded-full overflow-hidden">
            <div
              class="h-full transition-all duration-300"
              :class="progressColor"
              :style="{ width: progressPercent + '%' }"
            />
          </div>

          <p
            :class="[
              sugarLevel >= 24 ? 'text-red-400' : 'text-neutral-500',
              'text-xs mt-2',
            ]"
          >
            {{ sugarLevel >= 24 ? "Daily limit exceeded 💀" : "Daily intake" }}
          </p>
        </div>

        <!-- Input -->
        <form @submit.prevent="calculateSugarIntake" class="flex gap-2">
          <input
            type="number"
            v-model="sugarIntake"
            placeholder="Add intake"
            class="flex-1 rounded-md border border-neutral-300 px-3 py-2 text-sm text-neutral-900 placeholder:text-neutral-400 focus:outline-none focus:border-neutral-400"
          />

          <button
            type="submit"
            :disabled="!sugarIntake"
            class="rounded-md border border-neutral-300 px-4 py-2 text-sm font-medium text-neutral-900 hover:bg-neutral-100 disabled:opacity-40 disabled:cursor-not-allowed transition"
          >
            Add
          </button>
        </form>
      </div>
      <p class="text-xs text-neutral-400 mt-1 leading-snug mb-8 italic">
        *Sugar level will be auto-reset after the Date changed.
      </p>
    </div>
  </div>
</template>
