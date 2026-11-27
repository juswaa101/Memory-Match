<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
    initialConfig: {
        type: Object,
        required: true
    }
})

const emit = defineEmits(['next'])

const rows = ref(props.initialConfig.rows)
const columns = ref(props.initialConfig.columns)
const duration = ref(props.initialConfig.duration)

const totalTiles = computed(() => rows.value * columns.value)
const totalPairs = computed(() => totalTiles.value / 2)

const isValidBoard = computed(() => totalTiles.value % 2 === 0)

function updateRows(event) {
    const value = Number(event.target.value)

    if (!Number.isInteger(value) || value < 2) {
        rows.value = 2
    } else if (value > 8) {
        rows.value = 8
    } else {
        rows.value = value
    }

    event.target.value = rows.value
}

function updateColumns(event) {
    const value = Number(event.target.value)

    if (!Number.isInteger(value) || value < 2) {
        columns.value = 2
    } else if (value > 8) {
        columns.value = 8
    } else {
        columns.value = value
    }

    event.target.value = columns.value
}

function updateDuration(event) {
    const value = Number(event.target.value)

    if (!Number.isSafeInteger(value) || value < 1) {
        duration.value = 1
    } else {
        duration.value = value
    }

    event.target.value = duration.value
}

function proceedToEditor() {
    emit('next', {
        rows: rows.value,
        columns: columns.value,
        duration: duration.value
    })
}

</script>

<template>
    <div class="overflow-hidden rounded-3xl border border-white/60 bg-white shadow-2xl shadow-black/20">

        <div
            class="flex flex-col items-center gap-6 bg-gradient-to-r from-indigo-50 via-violet-50 to-blue-50 px-8 py-10 md:flex-row md:px-12">

            <div class="flex shrink-0 items-center gap-2">
                <div
                    class="flex h-28 w-24 -rotate-12 items-center justify-center rounded-3xl bg-gradient-to-br from-blue-400 to-blue-600 text-5xl shadow-xl shadow-blue-500/30">
                    🧩
                </div>

                <div
                    class="flex h-24 w-20 rotate-12 items-center justify-center rounded-3xl bg-gradient-to-br from-purple-400 to-purple-600 text-4xl shadow-xl shadow-purple-500/30">
                    ⭐
                </div>
            </div>

            <div class="text-center md:text-left">
                <h2 class="text-3xl font-extrabold tracking-tight text-indigo-950">
                    Game Configuration
                </h2>

                <p class="mt-3 text-base font-medium text-indigo-900/70">
                    Customize your memory match game before you play.
                </p>
            </div>

        </div>

        <div class="space-y-8 p-6 md:p-10">

            <div class="grid grid-cols-1 gap-5 md:grid-cols-3">

                <div
                    class="rounded-2xl border border-indigo-100 bg-indigo-50/50 p-5 transition hover:border-indigo-300 hover:shadow-lg hover:shadow-indigo-100/50">
                    <div class="mb-4 flex items-center gap-3">
                        <div
                            class="flex h-10 w-10 items-center justify-center rounded-xl bg-indigo-500 text-xl text-white">
                            ▦
                        </div>

                        <label for="rows" class="font-bold text-indigo-950">
                            Board Rows
                        </label>
                    </div>

                    <input id="rows" :value="rows" type="number" min="2" max="8" step="1" @change="updateRows"
                        class="w-full rounded-xl border-2 border-indigo-100 bg-white px-4 py-3 text-lg font-bold text-indigo-950 outline-none transition focus:border-indigo-500 focus:ring-4 focus:ring-indigo-100" />

                    <p class="mt-2 text-xs font-medium text-indigo-400">
                        Choose 2–8 rows
                    </p>
                </div>

                <div
                    class="rounded-2xl border border-emerald-100 bg-emerald-50/50 p-5 transition hover:border-emerald-300 hover:shadow-lg hover:shadow-emerald-100/50">
                    <div class="mb-4 flex items-center gap-3">
                        <div
                            class="flex h-10 w-10 items-center justify-center rounded-xl bg-emerald-500 text-xl text-white">
                            ▦
                        </div>

                        <label for="columns" class="font-bold text-indigo-950">
                            Board Columns
                        </label>
                    </div>

                    <input id="columns" :value="columns" type="number" min="2" max="8" step="1" @change="updateColumns"
                        class="w-full rounded-xl border-2 border-emerald-100 bg-white px-4 py-3 text-lg font-bold text-indigo-950 outline-none transition focus:border-emerald-500 focus:ring-4 focus:ring-emerald-100" />

                    <p class="mt-2 text-xs font-medium text-emerald-500">
                        Choose 2–8 columns
                    </p>
                </div>

                <div
                    class="rounded-2xl border border-orange-100 bg-orange-50/50 p-5 transition hover:border-orange-300 hover:shadow-lg hover:shadow-orange-100/50">
                    <div class="mb-4 flex items-center gap-3">
                        <div
                            class="flex h-10 w-10 items-center justify-center rounded-xl bg-orange-500 text-xl text-white">
                            ◷
                        </div>

                        <label for="duration" class="font-bold text-indigo-950">
                            Game Duration
                        </label>
                    </div>

                    <div class="relative">
                        <input id="duration" :value="duration" type="number" min="1" step="1" @change="updateDuration"
                            class="w-full rounded-xl border-2 border-orange-100 bg-white px-4 py-3 pr-16 text-lg font-bold text-indigo-950 outline-none transition focus:border-orange-500 focus:ring-4 focus:ring-orange-100" />

                        <span class="absolute right-4 top-1/2 -translate-y-1/2 text-sm font-semibold text-orange-400">
                            SEC
                        </span>
                    </div>

                    <p class="mt-2 text-xs font-medium text-orange-500">
                        Default duration: 60 seconds
                    </p>
                </div>

            </div>

            <div class="rounded-2xl bg-gradient-to-r from-indigo-100 via-violet-100 to-purple-100 p-6 md:p-8">

                <div class="mb-6 flex items-center gap-3">
                    <div
                        class="flex h-10 w-10 items-center justify-center rounded-full bg-indigo-600 text-xl text-white">
                        ✦
                    </div>

                    <h3 class="text-xl font-extrabold text-indigo-950">
                        Board Information
                    </h3>
                </div>

                <div class="flex flex-col items-center justify-between gap-8 sm:flex-row">

                    <div class="flex w-full gap-10 sm:w-auto">
                        <div>
                            <p class="text-sm font-semibold text-indigo-700/70">
                                Total Tiles
                            </p>

                            <p class="mt-1 text-4xl font-black text-indigo-950">
                                {{ totalTiles }}
                            </p>
                        </div>

                        <div class="border-l-2 border-indigo-300 pl-10">
                            <p class="text-sm font-semibold text-indigo-700/70">
                                Matching Pairs
                            </p>

                            <p class="mt-1 text-4xl font-black text-indigo-950">
                                {{ isValidBoard ? totalPairs : '—' }}
                            </p>
                        </div>
                    </div>

                    <div class="grid w-fit gap-2"
                        :style="{ gridTemplateColumns: `repeat(${columns}, minmax(0, 1fr))` }">
                        <div v-for="tile in totalTiles" :key="tile"
                            class="h-7 w-7 rounded-lg bg-gradient-to-br from-indigo-400 to-violet-500 shadow-md shadow-indigo-300/40 transition hover:-translate-y-1">
                        </div>
                    </div>

                </div>

                <p v-if="!isValidBoard" class="mt-5 rounded-xl bg-red-100 px-4 py-3 text-sm font-semibold text-red-600">
                    Please select an even number of tiles to create matching pairs.
                </p>

            </div>

            <div class="flex justify-end border-t border-slate-100 pt-6">
                <button @click="proceedToEditor" :disabled="!isValidBoard"
                    class="rounded-xl bg-gradient-to-r from-indigo-600 to-violet-600 px-8 py-4 font-bold text-white shadow-lg shadow-indigo-500/25 transition hover:-translate-y-1 hover:shadow-xl hover:shadow-indigo-500/30 active:translate-y-0 disabled:cursor-not-allowed disabled:opacity-40">
                    Next: Edit Board →
                </button>
            </div>
        </div>
    </div>
</template>
