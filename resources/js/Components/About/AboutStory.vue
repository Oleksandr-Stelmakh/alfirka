<template>
    <section class="py-16 bg-cyan-50/40 dark:bg-cyan-950/50 sm:py-24">
        <!-- Верхний декоративний градієнт -->
        <div
            class="absolute inset-x-0 top-0 h-50 bg-linear-to-br from-indigo-900 via-cyan-50/5 to-cyan-50/5 dark:hidden"
        ></div>

        <!-- Верхний правий декоративний градієнт -->
        <div
            class="absolute right-0 top-0 h-50 w-full bg-linear-to-bl from-orange-300 via-cyan-50/5 to-cyan-50/5 dark:hidden"
        ></div>

        <SectionHeader
            class="pt-16 px-2 sm:px-2"
            badge="✨ Чому обирають Alfirka"
            title="про нас"
            description=" Ми створюємо авторські зефірні букети та готуємо ароматну каву, щоб кожен візит викликав незабутні емоції."
        />
        <Container>
            <div
                class="grid items-center gap-10 md:grid-cols-2 md:gap-16 border rounded-2xl border-gray-200 dark:border-gray-700 p-4 sm:p-8 lg:p-12"
            >
                <div>
                    <p
                        class="text-sm font-semibold uppercase tracking-[0.2em] text-emerald-700 dark:text-emerald-300"
                    >
                        Наша історія
                    </p>

                    <h2
                        class="mt-4 text-3xl font-semibold tracking-tight text-gray-900 dark:text-white sm:text-4xl"
                    >
                        Ідея, що перетворюється на квіти
                    </h2>

                    <div
                        class="mt-6 space-y-5 text-base leading-8 text-gray-600 dark:text-gray-300"
                    >
                        <!-- <p>
                            Alfirka — це історія про красу, турботу та бажання
                            дарувати приємні емоції. Ми створюємо зефірні
                            квіткові композиції, які можуть стати особливим
                            подарунком для близької людини.
                        </p>

                        <p>
                            Нам хочеться, щоб за кожним букетом стояла не лише
                            красива композиція, а й теплий момент — привід
                            привітати, подякувати або просто зробити чийсь день
                            приємнішим.
                        </p>

                        <p>
                            А ще Alfirka — це місце, де можна зробити паузу
                            серед щоденних справ, випити кави та приділити трохи
                            часу собі.
                        </p> -->

                        <p>
                            Історія студії зефірної флористики “Alfirka”
                            почалася зі створення авторських солодощів, а згодом
                            переросла в захоплення зефірною флористикою. Ми
                            закохалися в ідею створювати квіти, які не просто
                            милують око, а й дарують справжнє задоволення від
                            смаку.
                        </p>

                        <p>
                            За Alfirka стоїть Алла Федорів — засновниця та
                            майстриня зефірної флористики.
                        </p>

                        <p>
                            Кожен букет створюється вручну, пелюстка за
                            пелюсткою. Це кропітка робота, яка потребує
                            терпіння, фантазії та уваги до найменших деталей.
                        </p>

                        <p>
                            Для нас важливо, щоб кожна композиція була
                            особливою, адже за нею стоїть не просто солодкий
                            подарунок, а емоція людини, яка його дарує.
                        </p>

                        <p>У чому особливість нашого зефіру?</p>

                        <p>Наша головна особливість — баланс смаку та краси.</p>

                        <p>
                            Ніжний, повітряний, із приємним яблучним смаком і в
                            міру солодкий. Він не приторний, тому кожен шматочок
                            приносить справжнє задоволення.
                        </p>

                        <p>
                            Нам особливо приємно чути від людей: «Я взагалі не
                            люблю зефір, але ваш — неймовірний!» І таких історій
                            чимало.
                        </p>

                        <p>
                            Мабуть, саме за це ми й любимо свою справу —
                            знайомити вас із зефіром, який хочеться смакувати
                            знову і знову. ❤️
                        </p>

                        <p>
                            В основі наших солодощів — яблучний сік або пюре,
                            цукор, альбумін та агар-агар. Ми уважно ставимося до
                            кожного компонента
                        </p>
                    </div>
                </div>

                <div class="min-h-72 overflow-hidden rounded-3xl sm:min-h-96">
                    <img
                        :src="bouquetImage"
                        alt="Зефірний букет Alfirka"
                        class="h-full min-h-72 w-full rounded-3xl object-cover sm:min-h-96"
                        loading="lazy"
                    />
                </div>
            </div>
        </Container>
    </section>
</template>

<script setup>
import SectionHeader from "@/Components/UI/SectionHeader.vue";
import Container from "@/Components/Common/Container.vue";
import bouquetImage from "@/Assets/images-optimized/gallery-catalog/bouquets/img_19.webp";
</script>
