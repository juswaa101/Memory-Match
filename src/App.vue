<script setup>
import { ref } from 'vue'
import GameSettings from './components/settings/GameSettings.vue'
import BoardEditor from './components/editor/BoardEditor.vue'
import GameBoard from './components/game/GameBoard.vue'

const currentStep = ref('settings')

const gameConfig = ref({
  rows: 3,
  columns: 4,
  duration: 60,
  tiles: []
})

function startBoardEditor(config) {
  gameConfig.value = {
    ...config,
    tiles: Array.from({ length: config.rows * config.columns }, (_, index) => ({
      id: index + 1,
      word: '',
      position: index
    }))
  }

  currentStep.value = 'editor'
}

function returnToSettings() {
  currentStep.value = 'settings'
}

function continueToGame(config) {
  gameConfig.value = config
  currentStep.value = 'game'
}
</script>

<template>
  <main
    class="relative min-h-screen overflow-hidden bg-gradient-to-br from-indigo-950 via-violet-950 to-blue-950 text-white">

    <header class="relative z-10 border-b border-white/10">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-6 py-6">
        <div class="flex items-center gap-3">
          <div
            class="flex h-12 w-12 items-center justify-center rounded-2xl bg-gradient-to-br from-blue-400 to-purple-500 text-2xl shadow-lg shadow-purple-500/30">
            🧩
          </div>

          <div>
            <h1 class="text-xl font-extrabold tracking-tight sm:text-2xl">
              Memory Match
            </h1>
            <p class="text-xs font-medium tracking-wider text-indigo-200">
              FLIP. MATCH. WIN!
            </p>
          </div>
        </div>

        <div class="rounded-full border border-white/10 bg-white/5 px-4 py-2 text-sm font-semibold text-indigo-100">
          {{ currentStep === 'settings' ? '⚙️ Game Settings' : '🧩 Board Editor' }}
        </div>
      </div>
    </header>

    <section class="relative z-10 mx-auto max-w-7xl px-6 py-12">
      <GameSettings v-if="currentStep === 'settings'" :initial-config="gameConfig" @next="startBoardEditor" />

      <BoardEditor v-else-if="currentStep === 'editor'" :config="gameConfig" @back="returnToSettings"
        @continue="continueToGame" />

      <GameBoard v-else :config="gameConfig" @back="currentStep = 'editor'" />
    </section>

    <footer class="relative z-10 pb-8 text-center text-sm text-indigo-200/60">
      Memory Match © 2026 · Challenge your memory!
    </footer>

  </main>
</template>
