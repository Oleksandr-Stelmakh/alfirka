<template>
    <section class="bg-rose-50/60 py-16 dark:bg-rose-950/20 sm:py-24">
        <Container>
            <SectionHeader
                badge="🌸 Наш підхід"
                title="Особливі деталі мають значення"
                description="Ми хочемо, щоб кожна композиція була не просто подарунком, а приємним спогадом."
            />

            <div class="mt-12 grid gap-5 sm:grid-cols-2 lg:grid-cols-4">
                <FeatureCard
                    v-for="feature in features"
                    :key="feature.title"
                    :title="feature.title"
                    :description="feature.description"
                >
                    <div
                        class="h-60 overflow-hidden bg-rose-50 dark:bg-rose-950/30"
                    >
                        <img
                            :src="feature.image"
                            :alt="feature.title"
                            class="h-full w-full object-cover object-[center_55%]"
                            loading="lazy"
                        />
                    </div>
                </FeatureCard>
            </div>
        </Container>
    </section>
</template>

<script setup>
import Container from "@/Components/Common/Container.vue";
import SectionHeader from "@/Components/UI/SectionHeader.vue";
import FeatureCard from "@/Components/UI/FeatureCard.vue";

import floralAesthetics from "@/Assets/images-optimized/about-features/floral-aesthetics-q80.webp";
import attentionToDetail from "@/Assets/images-optimized/about-features/attention to detail-q80.webp";
import giftWithEmotion from "@/Assets/images-optimized/about-features/gift with emotion-q80.webp";
import reasonsToVisit from "@/Assets/images-optimized/about-features/reasons to visit-q80.webp";

const features = [
    {
        image: floralAesthetics,
        title: "Квіткова естетика",
        description:
            "Композиції, натхненні красою квітів і ніжністю природних відтінків.",
    },
    {
        image: attentionToDetail,
        title: "Увага до деталей",
        description:
            "Важливі не лише загальний вигляд букета, а й охайність оформлення та подачі.",
    },
    {
        image: giftWithEmotion,
        title: "Подарунок з емоцією",
        description:
            "Незвичайний спосіб привітати близьку людину, подякувати або зробити приємний сюрприз.",
    },
    {
        image: reasonsToVisit,
        title: "Більше приводів завітати",
        description:
            "Окрім букетів, в Alfirka можна завітати на каву та провести приємний час.",
    },
];
</script>
