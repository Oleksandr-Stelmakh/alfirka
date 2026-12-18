<template>
    <section class="bg-cyan-50/40 py-16 dark:bg-cyan-950/30 sm:py-24">
        <Container>
            <div class="grid items-center gap-10 md:grid-cols-2 md:gap-16">
                <div class="grid grid-cols-2 gap-3">
                    <img
                        :src="coffeeOne"
                        alt="Атмосфера кав'ярні Alfirka"
                        class="h-64 w-full rounded-2xl object-cover sm:h-90"
                        loading="lazy"
                    />

                    <img
                        :src="coffeeTwo"
                        alt="Кава та затишок в Alfirka"
                        class="mt-8 h-64 w-full rounded-2xl object-cover sm:h-90"
                        loading="lazy"
                    />
                </div>

                <div>
                    <p
                        class="text-sm font-semibold uppercase tracking-[0.2em] text-emerald-700 dark:text-emerald-300"
                    >
                        ☕ Alfirka Coffee
                    </p>

                    <h2
                        class="mt-4 text-3xl font-semibold tracking-tight text-gray-900 dark:text-white sm:text-4xl"
                    >
                        Місце для маленької паузи
                    </h2>

                    <div
                        class="mt-6 space-y-4 text-base leading-8 text-gray-600 dark:text-gray-300"
                    >
                        <p>
                            Alfirka — це не лише зефірні букети. Це також
                            можливість зупинитися на хвилинку, замовити каву та
                            насолодитися приємною атмосферою.
                        </p>

                        <p>
                            Завітайте самі, зустріньтеся з друзями або поєднайте
                            вибір подарунка з маленьким кавовим відпочинком.
                        </p>
                        
                        <div>
                            <p class="mb-1 font-medium">
                                Завітайте до нас за адресою:
                            </p>

                            <ul class="list-disc space-y-1 pl-6">
                                <li>
                                    <a
                                        href="https://www.google.com/maps/place/Alfirka/@48.9291468,24.7355377,17z/data=!3m1!4b1!4m6!3m5!1s0x4730c1d73dac6591:0xea6ab26222555f05!8m2!3d48.9291468!4d24.7355377!16s%2Fg%2F11zbgjzr_w?entry=ttu"
                                        target="_blank"
                                        rel="noopener noreferrer"
                                        class="text-teal-700 underline decoration-teal-400 underline-offset-4 transition hover:text-teal-500 dark:text-teal-300 dark:hover:text-teal-400"
                                    >
                                        м. Івано-Франківськ, вул. Молодіжна, 52
                                        <lucide-map-pin
                                            class="ml-1 inline-block h-4 w-4"
                                        />
                                    </a>
                                </li>

                                <li>Кав'ярня Alfirka</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </Container>
    </section>
</template>

<script setup>
import Container from "@/Components/Common/Container.vue";

import coffeeOne from "@/Assets/images-optimized/coffee-shop-preview/coffee-11.webp";
import coffeeTwo from "@/Assets/images-optimized/coffee-shop-preview/coffee-2.webp";
</script>
