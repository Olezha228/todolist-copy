<template>
  <q-page class="q-pa-lg flex flex-center">
    <div class="text-center rating-container">
      <h2 class="q-mb-lg">Your Rating</h2>

      <div class="q-mb-md stars-wrapper">
        <button
          v-for="star in 5"
          :key="star"
          @mouseenter="hoverRating = star"
          @mouseleave="hoverRating = 0"
          @click="setRating(star)"
          class="star-btn"
          :class="{ 'star-filled': star <= currentRating || star <= hoverRating }"
        >
          ★
        </button>
      </div>

      <div v-if="currentRating > 0" class="q-mt-md rating-info">
        <div class="rating-score">
          {{ currentRating }}/5
        </div>
        <div class="rating-text">
          {{ getRatingText(currentRating) }}
        </div>
      </div>
      <div v-else class="q-mt-md no-rating-text">
        Select a rating
      </div>

      <button
        v-if="currentRating > 0"
        @click="resetRating"
        class="reset-btn"
      >
        Reset rating
      </button>
    </div>
  </q-page>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const currentRating = ref(0);
const hoverRating = ref(0);

function setRating(rating: number) {
  currentRating.value = rating;
}

function resetRating() {
  currentRating.value = 0;
}

function getRatingText(rating: number): string {
  const ratingTexts: Record<number, string> = {
    1: 'Poor',
    2: 'Fair',
    3: 'Satisfactory',
    4: 'Good',
    5: 'Excellent'
  };
  return ratingTexts[rating] || '';
}
</script>

<style scoped>
.rating-container {
  background: white;
  border-radius: 20px;
  padding: 40px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  max-width: 500px;
  width: 100%;
  transition: all 0.3s ease;
}

h2 {
  color: #2c3e50;
  font-weight: 700;
  letter-spacing: 0.5px;
}

.stars-wrapper {
  display: flex;
  justify-content: center;
  gap: 10px;
}

.star-btn {
  font-size: 3rem;
  background: none;
  border: none;
  cursor: pointer;
  color: #e0e0e0;
  transition: color 0.3s ease, transform 0.3s ease, text-shadow 0.3s ease;
  position: relative;
}

.star-filled {
  color: #ffd700;
  text-shadow: 0 0 10px rgba(255, 215, 0, 0.5);
}

.star-btn:hover {
  transform: scale(1.2) rotate(10deg);
}

.star-btn:active {
  transform: scale(1.1);
}

.rating-info {
  animation: fadeIn 0.3s ease;
}

.rating-score {
  font-size: 2.5rem;
  font-weight: bold;
  color: #2c3e50;
  background: linear-gradient(45deg, #ffd700, #ffcc00);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.rating-text {
  font-size: 1.2rem;
  color: #7f8c8d;
  margin-top: 8px;
  font-style: italic;
}

.no-rating-text {
  color: #95a5a6;
  font-size: 1.2rem;
}

.reset-btn {
  margin-top: 30px;
  padding: 10px 25px;
  background: linear-gradient(45deg, #ecf0f1, #dfe6e9);
  border: none;
  border-radius: 30px;
  color: #34495e;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 600;
  transition: all 0.3s ease;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
}

.reset-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.1);
  background: linear-gradient(45deg, #dfe6e9, #ecf0f1);
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>