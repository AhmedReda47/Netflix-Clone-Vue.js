<template>
  <div>
    <Logo />
    <div>
        <div v-for="(icon, index) in icons" :key="index" class="py-2 mx-10 my-6" :class="{ 'border-b-4 border-b-red-500': icon.active }">
            <component :is="icon.name" fillColor="#FFFFFF" :size="40" class="cursor-pointer" />
        </div>
    </div>
  </div>
</template>

<script setup>
import Magnify from "vue-material-design-icons/Magnify.vue";
import HomeOutline from "vue-material-design-icons/HomeOutline.vue";
import TrendingUp from "vue-material-design-icons/TrendingUp.vue";
import Television from "vue-material-design-icons/Television.vue";
import MovieOutline from "vue-material-design-icons/MovieOutline.vue";
import Plus from "vue-material-design-icons/Plus.vue";
import ChevronLeft from "vue-material-design-icons/ChevronLeft.vue";

import Logo from "./Logo.vue";

const icons = [
    {name: Magnify, active: false},
    {name: HomeOutline, active: true},
    {name: TrendingUp, active: false},
    {name: Television, active: false},
    {name: MovieOutline, active: false},
    {name: Plus, active: false},
]
</script>

<style scoped></style>
