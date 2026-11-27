<script setup>

import { ref, onMounted, onBeforeUnmount } from 'vue';
import { Map } from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css'

const mapContainer = ref(null)
let map

onMounted(() => {
    map = new Map({
        container: mapContainer.value,
        center: [0, 0],
        zoom: 2.5,
        style: {
            'version': 8,
            'projection': {
                'type': 'globe'
            },
            'sources': {
                'satellite': {
                    'tiles': ['https://tiles.maps.eox.at/wmts/1.0.0/s2cloudless-2020_3857/default/g/{z}/{y}/{x}.jpg'],
                    'type': 'raster'
                },
            },
            'layers': [
                {
                    'id': 'Satellite',
                    'type': 'raster',
                    'source': 'satellite',
                },
            ],
            'sky': {
                'atmosphere-blend': [
                    'interpolate',
                    ['linear'],
                    ['zoom'],
                    0, 1,
                    5, 1,
                    7, 0
                ]
            },
            'light': {
                'anchor': 'map',
                'position': [1.5, 90, 80]
            }
        }
    })
})

onBeforeUnmount(() => {
    map?.remove()
})


</script>

<template>
    <div ref="mapContainer" class="map"></div>
</template>

<style scoped>
.map {
    width: 100%;
    height: 100%;
    min-height: 400px;
}
</style>