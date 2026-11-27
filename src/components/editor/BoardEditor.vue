<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
    config: {
        type: Object,
        required: true
    }
})

const emit = defineEmits(['back', 'continue'])

const tiles = ref(
    props.config.tiles.map(tile => ({ ...tile }))
)

const draggedTile = ref(null)
const dragOverTile = ref(null)

const totalPairs = computed(() => props.config.rows * props.config.columns / 2)

const wordCounts = computed(() => {
    return tiles.value.reduce((counts, tile) => {
        const word = tile.word.trim().toUpperCase()

        if (word) {
            counts[word] = (counts[word] || 0) + 1
        }

        return counts
    }, {})
})

const isValidBoard = computed(() => {
    const words = tiles.value.map(tile => tile.word.trim())

    if (words.some(word => !word)) {
        return false
    }

    return Object.values(wordCounts.value).every(count => count === 2)
        && Object.keys(wordCounts.value).length === totalPairs.value
})

const completedTiles = computed(() => {
    return tiles.value.filter(tile => tile.word.trim()).length
})

function getWordCount(word) {
    const normalizedWord = word.trim().toUpperCase()

    return normalizedWord ? wordCounts.value[normalizedWord] || 0 : 0
}

function getWordStatus(word) {
    const count = getWordCount(word)

    if (!word.trim()) {
        return 'Empty'
    }

    if (count === 2) {
        return 'Matched'
    }

    if (count > 2) {
        return 'Too many'
    }

    return 'Needs pair'
}

function startDrag(event, tile) {
    event.dataTransfer.effectAllowed = 'move'
    event.dataTransfer.setData('text/plain', String(tile.id))
    draggedTile.value = tile.id
}

function handleDragOver(event, tile) {
    event.preventDefault()
    dragOverTile.value = tile.id
}

function endDrag() {
    draggedTile.value = null
    dragOverTile.value = null
}

function dropTile(event, targetTile) {
    event.preventDefault()

    const draggedId = Number(event.dataTransfer.getData('text/plain'))

    if (!draggedId || draggedId === targetTile.id) return

    const draggedIndex = tiles.value.findIndex(tile => tile.id === draggedId)
    const targetIndex = tiles.value.findIndex(tile => tile.id === targetTile.id)

    if (draggedIndex === -1 || targetIndex === -1) return

    const updatedTiles = [...tiles.value]

    const temp = updatedTiles[draggedIndex]
    updatedTiles[draggedIndex] = updatedTiles[targetIndex]
    updatedTiles[targetIndex] = temp

    tiles.value = updatedTiles.map((tile, index) => ({
        ...tile,
        position: index
    }))

    draggedTile.value = null
}

function continueToGame() {
    emit('continue', {
        ...props.config,
        tiles: tiles.value.map((tile, index) => ({
            ...tile,
            word: tile.word.trim().toUpperCase(),
            position: index
        }))
    })
}
</script>

<template>
    <div class="overflow-hidden rounded-3xl bg-white text-indigo-950 shadow-2xl shadow-black/20">
        <div class="bg-gradient-to-r from-indigo-50 via-violet-50 to-blue-50 px-8 py-10 md:px-12">
            <div class="flex flex-col justify-between gap-5 md:flex-row md:items-center">
                <div>
                    <div
                        class="mb-3 inline-flex rounded-full bg-indigo-100 px-4 py-2 text-xs font-bold uppercase tracking-wider text-indigo-700">
                        Step 2 · Board Editor
                    </div>

                    <h2 class="text-3xl font-extrabold">
                        Customize Your Tiles
                    </h2>

                    <p class="mt-3 text-sm font-medium text-indigo-900/70">
                        Give every tile a word and create matching pairs.
                    </p>
                </div>

                <div class="rounded-2xl border border-indigo-100 bg-white p-5 shadow-sm">
                    <p class="text-sm font-semibold text-indigo-500">
                        Game Configuration
                    </p>

                    <p class="mt-2 text-lg font-extrabold">
                        {{ config.rows }} × {{ config.columns }}
                    </p>

                    <p class="mt-1 text-sm text-indigo-500">
                        {{ config.duration }} seconds
                    </p>
                </div>
            </div>
        </div>

        <div class="space-y-8 p-6 md:p-10">
            <div class="flex flex-col justify-between gap-4 sm:flex-row sm:items-center">
                <div>
                    <h3 class="text-xl font-extrabold">
                        Word Assignment
                    </h3>

                    <p class="mt-1 text-sm text-slate-500">
                        Assign exactly two identical words to create a pair. Drag tiles to rearrange them.
                    </p>
                </div>

                <div class="rounded-xl bg-indigo-50 px-5 py-3">
                    <p class="text-sm font-semibold text-indigo-500">
                        Completed Tiles
                    </p>

                    <p class="text-xl font-extrabold text-indigo-950">
                        {{ completedTiles }} / {{ tiles.length }}
                    </p>
                </div>
            </div>

            <div class="grid gap-4" :style="{ gridTemplateColumns: `repeat(${config.columns}, minmax(0, 1fr))` }">
                <div v-for="(tile, index) in tiles" :key="tile.id" @dragover="handleDragOver($event, tile)"
                    @drop="dropTile($event, tile)" :class="{
                        'opacity-40 scale-95': draggedTile === tile.id,
                        'ring-4 ring-violet-400 ring-offset-2 ring-offset-indigo-950': dragOverTile === tile.id && draggedTile !== tile.id
                    }"
                    class="rounded-2xl border border-indigo-100 bg-white p-4 text-indigo-950 shadow-lg transition-all duration-200">
                    <div class="mb-3 flex items-center justify-between gap-1">
                        <span class="text-xs font-bold text-indigo-400">
                            TILE {{ index + 1 }}
                        </span>

                        <button type="button" draggable="true" @dragstart="startDrag($event, tile)" @dragend="endDrag"
                            class="cursor-grab select-none text-lg active:cursor-grabbing" title="Drag to rearrange">
                            ⠿
                        </button>
                    </div>

                    <input v-model="tile.word" type="text" maxlength="20" placeholder="Enter word"
                        class="w-full min-w-0 rounded-lg border-2 border-indigo-100 bg-white px-2 py-3 text-center text-sm font-bold uppercase text-indigo-950 outline-none transition placeholder:normal-case placeholder:font-normal placeholder:text-slate-400 focus:border-indigo-500 focus:ring-4 focus:ring-indigo-100 sm:px-3" />

                    <div class="mt-3 text-center">
                        <span class="text-xs font-bold" :class="{
                            'text-emerald-600': getWordCount(tile.word) === 2,
                            'text-red-500': getWordCount(tile.word) > 2,
                            'text-orange-500': getWordCount(tile.word) === 1,
                            'text-slate-400': !tile.word.trim()
                        }">
                            {{ getWordStatus(tile.word) }}
                        </span>
                    </div>
                </div>
            </div>

            <div class="rounded-2xl bg-gradient-to-r from-indigo-50 to-violet-50 p-6">
                <h3 class="font-extrabold text-indigo-950">
                    Board Validation
                </h3>

                <div class="mt-4 flex flex-wrap gap-3">
                    <span class="rounded-full px-4 py-2 text-xs font-bold"
                        :class="isValidBoard ? 'bg-emerald-100 text-emerald-700' : 'bg-orange-100 text-orange-700'">
                        {{ isValidBoard ? '✓ All pairs completed' : '⚠ Incomplete pairs' }}
                    </span>

                    <span class="rounded-full bg-white px-4 py-2 text-xs font-bold text-indigo-600">
                        {{ Object.keys(wordCounts).length }} / {{ totalPairs }} Unique Words
                    </span>
                </div>

                <p v-if="!isValidBoard" class="mt-4 text-sm font-medium text-orange-600">
                    Make sure every tile has a word and each unique word appears exactly twice.
                </p>

                <p v-else class="mt-4 text-sm font-medium text-emerald-700">
                    Your board is ready! Every word has a matching pair.
                </p>
            </div>

            <div class="flex flex-col-reverse justify-between gap-4 border-t border-slate-100 pt-6 sm:flex-row">
                <button @click="emit('back')"
                    class="rounded-xl border-2 border-indigo-100 px-8 py-4 font-bold text-indigo-700 transition hover:bg-indigo-50">
                    ← Back to Settings
                </button>

                <button :disabled="!isValidBoard" @click="continueToGame"
                    class="rounded-xl bg-gradient-to-r from-indigo-600 to-violet-600 px-8 py-4 font-bold text-white shadow-lg shadow-indigo-500/25 transition hover:-translate-y-1 disabled:cursor-not-allowed disabled:opacity-40">
                    Continue to Game →
                </button>
            </div>
        </div>
    </div>
</template>
