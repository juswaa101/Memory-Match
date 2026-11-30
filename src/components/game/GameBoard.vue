<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

const emit = defineEmits(['back'])

const props = defineProps({
    config: {
        type: Object,
        required: true
    }
})

const tiles = ref(
    [...props.config.tiles].sort((a, b) => a.position - b.position)
)

const flippedTiles = ref([])
const matchedTileIds = ref([])
const wrongTileIds = ref([])
const moves = ref(0)
const isChecking = ref(false)

const totalPairs = computed(() => tiles.value.length / 2)

const matchedPairs = computed(() => matchedTileIds.value.length / 2)

const isComplete = computed(() => {
    return matchedTileIds.value.length === tiles.value.length
})

const timeLeft = ref(props.config.duration)
const isTimeUp = ref(false)
let timerInterval = null
let mismatchTimeout = null

const formattedTime = computed(() => {
    const minutes = Math.floor(timeLeft.value / 60)
    const seconds = timeLeft.value % 60

    return `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`
})

function stopTimer() {
    clearInterval(timerInterval)
    timerInterval = null
}

function startTimer() {
    timerInterval = setInterval(() => {
        if (timeLeft.value <= 1) {
            timeLeft.value = 0
            isTimeUp.value = true
            flippedTiles.value = []
            wrongTileIds.value = []
            isChecking.value = false

            clearTimeout(mismatchTimeout)
            mismatchTimeout = null

            stopTimer()
            return
        }

        timeLeft.value--
    }, 1000)
}

function restartGame() {
    stopTimer()
    clearTimeout(mismatchTimeout)
    mismatchTimeout = null

    tiles.value = [...props.config.tiles].sort((a, b) => a.position - b.position)

    flippedTiles.value = []
    matchedTileIds.value = []
    wrongTileIds.value = []
    moves.value = 0
    isChecking.value = false
    timeLeft.value = props.config.duration
    isTimeUp.value = false

    startTimer()
}

function flipTile(tile) {
    if (
        isTimeUp.value ||
        isComplete.value ||
        matchedTileIds.value.includes(tile.id) ||
        flippedTiles.value.includes(tile.id) ||
        flippedTiles.value.length === 2 ||
        isChecking.value
    ) {
        return
    }

    flippedTiles.value.push(tile.id)

    if (flippedTiles.value.length === 2) {
        moves.value++
        checkMatch()
    }
}

function checkMatch() {
    const [firstId, secondId] = flippedTiles.value

    const firstTile = tiles.value.find(tile => tile.id === firstId)
    const secondTile = tiles.value.find(tile => tile.id === secondId)

    if (firstTile.word === secondTile.word) {
        matchedTileIds.value.push(firstId, secondId)
        flippedTiles.value = []

        if (isComplete.value) {
            stopTimer()
        }

        return
    }

    wrongTileIds.value = [firstId, secondId]
    isChecking.value = true

    mismatchTimeout = setTimeout(() => {
        flippedTiles.value = []
        wrongTileIds.value = []
        isChecking.value = false
        mismatchTimeout = null
    }, 1000)
}

onMounted(() => {
    startTimer()
})

onBeforeUnmount(() => {
    stopTimer()
    clearTimeout(mismatchTimeout)
})
</script>

<template>
    <section class="mx-auto max-w-5xl">
        <div class="mb-6 flex flex-wrap items-center justify-between gap-3">
            <button type="button" @click="emit('back')"
                class="rounded-xl border border-white/20 bg-white/10 px-5 py-3 font-semibold text-white transition hover:bg-white/20">
                ← Back to Board Editor
            </button>

            <button type="button" @click="restartGame"
                class="rounded-xl bg-white px-5 py-3 font-semibold text-indigo-950 transition hover:bg-indigo-100">
                ↻ Restart Game
            </button>
        </div>

        <div class="mb-8 flex flex-wrap items-center justify-between gap-4">
            <div>
                <h2 class="text-3xl font-extrabold">Memory Match</h2>
                <p class="mt-1 text-indigo-200">
                    Find all matching word pairs!
                </p>
            </div>

            <div class="flex flex-wrap gap-3">
                <div class="rounded-xl bg-white/10 px-5 py-3 text-center">
                    <p class="text-sm text-indigo-200">Moves</p>
                    <p class="text-2xl font-bold">{{ moves }}</p>
                </div>

                <div class="rounded-xl bg-white/10 px-5 py-3 text-center">
                    <p class="text-sm text-indigo-200">Pairs</p>
                    <p class="text-2xl font-bold">
                        {{ matchedPairs }} / {{ totalPairs }}
                    </p>
                </div>

                <div class="rounded-xl bg-white/10 px-5 py-3 text-center">
                    <p class="text-sm text-indigo-200">Time Left</p>
                    <p class="text-2xl font-bold tabular-nums" :class="{ 'text-red-400': timeLeft <= 10 }">
                        {{ formattedTime }}
                    </p>
                </div>
            </div>
        </div>

        <div class="mx-auto grid w-full max-w-5xl gap-2 sm:gap-3" :style="{
            gridTemplateColumns: `repeat(${config.columns}, minmax(0, 1fr))`
        }">
            <button v-for="tile in tiles" :key="tile.id" type="button" @click="flipTile(tile)" :disabled="isTimeUp ||
                isComplete ||
                matchedTileIds.includes(tile.id) ||
                flippedTiles.includes(tile.id) ||
                isChecking
                " class="flex aspect-square min-w-0 items-center justify-center overflow-hidden rounded-lg p-1 text-center text-xs font-extrabold shadow-lg transition-all duration-300 sm:rounded-xl sm:p-2 sm:text-sm md:text-base"
                :class="{
                    'bg-white text-indigo-950': flippedTiles.includes(tile.id) || matchedTileIds.includes(tile.id),
                    'bg-gradient-to-br from-violet-500 to-indigo-600 hover:scale-105': !flippedTiles.includes(tile.id) && !matchedTileIds.includes(tile.id),
                    'ring-2 ring-green-400 sm:ring-4': matchedTileIds.includes(tile.id),
                    'ring-2 ring-red-500 bg-red-100 text-red-700 sm:ring-4': wrongTileIds.includes(tile.id)
                }">
                <span v-if="flippedTiles.includes(tile.id) || matchedTileIds.includes(tile.id)" class="break-words">
                    {{ tile.word }}
                </span>

                <span v-else class="text-xl text-white sm:text-2xl md:text-3xl">
                    {{ tile.position + 1 }}
                </span>
            </button>
        </div>

        <div v-if="isComplete" class="mt-8 rounded-2xl bg-white p-8 text-center text-indigo-950">
            <h2 class="text-3xl font-extrabold">Congratulations!</h2>
            <p class="mt-2">
                You found all {{ totalPairs }} pairs in {{ moves }} moves.
            </p>
            <p class="mt-1">
                Remaining time: {{ formattedTime }}
            </p>
        </div>

        <div v-if="isTimeUp && !isComplete" class="mt-8 rounded-2xl bg-white p-8 text-center text-indigo-950">
            <h2 class="text-3xl font-extrabold text-red-600">
                Time's Up!
            </h2>
            <p class="mt-2">
                You matched {{ matchedPairs }} out of {{ totalPairs }} pairs.
            </p>
        </div>
    </section>
</template>
