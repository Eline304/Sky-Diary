<script setup lang="ts">
import type { Trip } from '@/stores/trip'
import { computed } from 'vue'
import { usePhotoStore } from '@/stores/photoStore'
import { useTrashStore } from '@/stores/trashStore'

defineProps<{
    trips: Trip[]
}>()

const photoStore = usePhotoStore()
const trashStore = useTrashStore()

function firstPhoto(trip: Trip) {
    return trip.photoIds.find(id =>
        id in photoStore.photos &&
        !trashStore.inTrash(id)
    )
}

function formatDate(date: string) {
    return new Date(date).toLocaleDateString('en-GB', {
        day: 'numeric',
        month: 'short',
        year: 'numeric',
        timeZone: 'UTC'
    })
}
</script>

<template>
    <div class="list-container">
        <ul class="trip-list">
            <li v-for="trip in [...trips].sort(
                (a, b) => new Date(b.outbound.date).getTime() - new Date(a.outbound.date).getTime()
            )" :key="trip.id">
                <time class="trip-date" :datetime="trip.outbound.date">
                    {{ formatDate(trip.outbound.date) }}
                </time>

                <RouterLink :to="`/trips/${trip.id}`" class="trip-link">
                    <div class="image-container">
                        <img v-if="firstPhoto(trip)" :src="photoStore.photos[firstPhoto(trip)!]" :alt="trip.destination"
                            class="trip-cover" />
                    </div>

                    <span>{{ trip.destination }}</span>
                </RouterLink>
            </li>
        </ul>
    </div>
</template>

<style scoped>

.list-container {
    display: flex;
    max-height: 75vh;
    overflow-y: auto;
    scrollbar-width: none;
    -ms-overflow-style: none;
}

.list-container::-webkit-scrollbar {
    display: none;
}


.trip-list {
    --size: 200px;
    list-style: none;
    margin: 0;
    padding: 5em 24px 0 0;
    width: 100%;
    max-width: 700px;
    box-sizing: border-box;
    position: relative;

    display: flex;
    flex-direction: column;
    gap: 2em;
    position: relative;
    height: max-content;
}

.trip-list::before {
    content: '';
    position: absolute;
    top: 5em;
    left: 150px;
    width: 2px;
    height: calc(100% - 5em);
    background: #ddd;
}

.trip-list li {
    position: relative;
    padding-left: 180px;
    display: flex;
    align-items: center;
}

.trip-list li::before {
    content: '';
    position: absolute;
    top: 50%;
    left: 150px;
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background: #87dbff;
    transform: translate(-50%, -50%);
    z-index: 1;
}

.trip-date {
    position: absolute;
    top: 50%;
    left: 0;
    width: 125px;
    text-align: right;
    transform: translateY(-50%);
    white-space: nowrap;
    font-size: 0.9rem;
    color: rgb(211, 211, 211);
}

.trip-link {
    display: flex;
    align-items: center;
    gap: 20px;
    text-decoration: none;
    color: inherit;
}

.image-container {
    width: 50px;
    height: 50px;
    flex-shrink: 0;
}

.trip-cover {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 200px;
    display: block;
}

@media (max-width: 600px) {
    .trip-list {
        --size: 120px;
    }
}
</style>