<script setup lang="ts">
import { useTripStore } from '@/stores/tripStore'
import TripTimeline from '@/components/TripTimeline.vue'
import BaseButton from '@/components/Button.vue'
import Globe from '@/components/Globe.vue'

const tripStore = useTripStore()
</script>

<template>
  <main class="trips-page">
    <Globe />

    <div class="overlay">
      <div class="timeline-container">
        <!-- <TripTimeline :trips="tripStore.trips" /> -->
      </div>

      <div class="add-trip-button">
        <BaseButton @click="$router.push('/trips/new')">
          Add trip
        </BaseButton>
      </div>
    </div>
  </main>
</template>

<style scoped>
.trips-page {
  position: relative;
  width: 100%;
  height: 100vh;
  overflow: hidden;
}

.overlay {
  position: absolute;
  inset: 0;
  z-index: 2;
  pointer-events: none;
}

/* .timeline-container {
  position: absolute;
  top: 24px;
  left: 24px;
  width: 350px;
  pointer-events: auto;
} */

.add-trip-button {
  position: absolute;
  top: 24px;
  right: 48px;
  pointer-events: auto;
}

</style>