<template>
    <Head title="Про нас | Alfirka" />

    <MainLayout fullScreen>
        <AboutStory />
        <AboutFeatures />
        <AboutProcess />
        <AboutCoffee />
        <AboutCTA />
    </MainLayout>
</template>

<script setup>
import { Head } from "@inertiajs/vue3";

import MainLayout from "@/Layouts/MainLayout.vue";

import AboutStory from "@/Components/About/AboutStory.vue";
import AboutFeatures from "@/Components/About/AboutFeatures.vue";
import AboutProcess from "@/Components/About/AboutProcess.vue";
import AboutCoffee from "@/Components/About/AboutCoffee.vue";
import AboutCTA from "@/Components/About/AboutCTA.vue";
</script>
