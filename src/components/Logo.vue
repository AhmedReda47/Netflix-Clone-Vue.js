<template>
    <img :class="classes" :src="src" :alt="alt" />
</template>

<script setup>
import { defineProps } from "vue";

const props = defineProps({
    src: {
        type: String,
        default: () => "/images/netflix-logo.png"
    },
    alt: {
        type: String,
        default: () => "Netflix Logo"
    },
    classes: {
        type: String,
        default: () => "absolute top-0 w-[35px] mt-10 ml-10"
    }
});
</script>

<style scoped></style>
