<template>
    <div v-if="movie" class="z-40 text-white w-[53%] pt-20">
        <h1 class="text-[55px] font-semibold font-raleway">{{ movie.name }}</h1>
        <div class="flex items-center text-lg pt-4">
            <div>{{ movie.year }}</div>
            <div class="relative">
                <span class="absolute left-[2px] -top-[12px] text-[40px]">.</span>
                <span class="pl-4">{{ movie.genre.one }}</span>
            </div>
            <div class="relative">
                <span class="absolute left-[2px] -top-[12px] text-[40px]">.</span>
                <span class="pl-4">{{ movie.genre.two }}</span>
            </div>
            <div class="relative">
                <span class="absolute left-[2px] -top-[12px] text-[40px]">.</span>
                <span class="pl-4">{{ movie.genre.three }}</span>
            </div>
        </div>
        <p class="text-2xl pt-6 pr-4 mr-10">{{ movie.description }}</p>
    </div>
</template>

<script setup>
import { defineProps } from 'vue';

const Props = defineProps ({
    movie:{
        type: Object,
        required: true
    }
})
</script>

<style scoped>
</style>