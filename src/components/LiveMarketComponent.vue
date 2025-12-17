<!--<script setup>-->

<!--import { useCoinsStore } from "../store/coinsStore";-->

<!--const coinStore = useCoinsStore();-->
<!--sara-->
<!--</script>-->
<!--<template>-->
<!--    <div class="bg-[#1B2028] w-full rounded-[10px] p-[20px] mt-[20px] mb-[15px] mx-auto max-w-7xl">-->
<!--        <h1 class="text-white font-bold text-3xl">Live Market</h1>-->
<!--        <div class="grid grid-cols-5 gap-4 mt-[20px] text-gray-400">-->
<!--            <p>Coin</p>-->
<!--            <p>Change</p>-->
<!--            <p>Market Cap</p>-->
<!--            <p>24h Volume</p>-->
<!--            <p>Price</p>-->
<!--        </div>-->
<!--        <div class="max-h-[400px] overflow-y-scroll">-->
<!--          <div v-for="coin in coinStore.coinDataTop50" class="grid grid-cols-5 gap-4 mt-[20px] text-gray-300">-->
<!--            <p>{{ coin.name }}</p>-->
<!--            <p  :class="(coin.changePercent24Hr) < 0 ? 'font-bold text-red-500' : 'font-bold text-[#1ECB4F]'">{{ Number(coin.changePercent24Hr).toFixed(2)}}%</p>-->
<!--            <p>${{ Number(coin.marketCapUsd).toFixed(0) }}M</p>-->
<!--            <p>${{ Number(coin.volumeUsd24Hr).toFixed(0)}}M</p>-->
<!--            <p>${{ Number(coin.priceUsd).toFixed(4) }}</p>-->
<!--        </div>-->
<!--        </div>-->

<!--        <div>-->

<!--        </div>-->
<!--    </div>-->
<!--</template>-->

<script setup>
import { ref, computed } from "vue";
import { useCoinsStore } from "../store/coinsStore";

const coinStore = useCoinsStore();

// Selected sorting criterion
const sortBy = ref(null);

// Computed sorted list
const sortedCoins = computed(() => {
  if (!sortBy.value) {
    return coinStore.coinDataTop50;
  }

  return [...coinStore.coinDataTop50].sort((a, b) => {
    if (sortBy.value === "change") {
      return Number(b.changePercent24Hr) - Number(a.changePercent24Hr);
    }
    if (sortBy.value === "volume") {
      return Number(b.volumeUsd24Hr) - Number(a.volumeUsd24Hr);
    }
    if (sortBy.value === "reset") {
      return [...coinStore.coinDataTop50];
    }
    return 0;
  });
});
</script>

<template>
  <div class="bg-[#1B2028] w-full rounded-[10px] p-[20px] mt-[20px] mb-[15px] mx-auto max-w-7xl">
    <h1 class="text-white font-bold text-3xl">Live Market</h1>

    <!-- Sort buttons -->
    <div class="flex gap-4 mt-4">
      <button
          class="bg-gray-700 text-white px-4 py-2 rounded hover:bg-gray-600"
          @click="sortBy = 'change'"
      >
        Sort by Change %
      </button>

      <button
          class="bg-gray-700 text-white px-4 py-2 rounded hover:bg-gray-600"
          @click="sortBy = 'volume'"
      >
        Sort by Volume 24h
      </button>

      <button
          class="bg-gray-700 text-white px-4 py-2 rounded hover:bg-gray-600"
          @click="sortBy = 'reset'"
      >
        Reset
      </button>
    </div>

    <div class="grid grid-cols-5 gap-4 mt-[20px] text-gray-400">
      <p>Coin</p>
      <p>Change</p>
      <p>Market Cap</p>
      <p>24h Volume</p>
      <p>Price</p>
    </div>

    <div class="max-h-[400px] overflow-y-scroll">
      <div
          v-for="coin in sortedCoins"
          :key="coin.id"
          class="grid grid-cols-5 gap-4 mt-[20px] text-gray-300"
      >
        <p>{{ coin.name }}</p>
        <p
            :class="Number(coin.changePercent24Hr) < 0
            ? 'font-bold text-red-500'
            : 'font-bold text-[#1ECB4F]'"
        >
          {{ Number(coin.changePercent24Hr).toFixed(2) }}%
        </p>
        <p>${{ Number(coin.marketCapUsd).toFixed(0) }}M</p>
        <p>${{ Number(coin.volumeUsd24Hr).toFixed(0) }}M</p>
        <p>${{ Number(coin.priceUsd).toFixed(4) }}</p>
      </div>
    </div>
  </div>
</template>
