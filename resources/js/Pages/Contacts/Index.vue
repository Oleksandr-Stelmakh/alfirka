<template>
    <Head title="Контакти | Alfirka" />

    <MainLayout fullScreen>
        <ContactInfo />
    </MainLayout>
</template>

<script setup>
import { Head } from "@inertiajs/vue3";

import MainLayout from "@/Layouts/MainLayout.vue";

import ContactInfo from "@/Components/Contacts/ContactInfo.vue";
</script>
