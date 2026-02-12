<template>
  <div class="card">
    <div v-if="stage === 'intro'" class="fade-block">
      <h1 class="card-title">Сашенька 💖</h1>
<!--  TODO: фотку сделать   -->
      <div class="photo-frame">
        <img src="/img.webp" alt="Мы">
      </div>
      <p class="card-text">
        Знаешь... я долго думал, как сказать это красиво.
      </p>
      <button class="love-button" @click="nextStage">
        Нажми сюда 💌
      </button>
    </div>
    <div v-if="stage === 'story'" class="fade-block">
      <h2 class="card-subtitle">Ты изменила мою жизнь ✨</h2>
      <p class="card-text long-text">
        С тобой даже обычные дни становятся особенными.
        С тобой уютно молчать.
        С тобой хочется смеяться громче.
        С тобой хочется становиться лучше.
        <br><br>
        Ты - тот человек, рядом с которым я чувствую себя настоящим.
      </p>
      <button class="love-button" @click="nextStage">
        Мне важно сказать ещё кое-что 💭
      </button>
    </div>
    <div v-if="stage === 'feelings'" class="fade-block">
      <h2 class="card-subtitle">Саша, ты для меня особенная 🥹</h2>

      <p class="card-text long-text">
        Мне нравится, как ты улыбаешься.
        Нравится, как ты смотришь на мир.
        Нравится, что рядом с тобой всё становится теплее.
      </p>
      <button class="love-button" @click="stage = 'question'">
        И вот мой вопрос... 💌
      </button>
    </div>
    <div v-if="stage === 'question'" class="question-block">
      <h2 class="question-title">
        Готова ли ты прожить ещё много тёплых моментов вместе со мной? 💕
      </h2>
      <div class="buttons">
        <button
            class="yes-button"
            :style="{ transform: 'scale(' + yesScale + ')' }"
            @click="sayYes"
        >
          Конечно да 💖
        </button>

        <button
            class="no-button"
            :style="noStyle"
            @mouseenter="moveNo"
            @click="moveNo"
        >
          Нет 🙈
        </button>
      </div>
    </div>
    <div v-if="stage === 'yes'" class="final-screen">
      <h2>Ты делаешь меня самым счастливым 🥰</h2>
      <p class="long-text">
        Спасибо, что ты есть.
        Спасибо за твоё тепло.
        Спасибо за нас.
        <br><br>
        Сашенька, я очень ценю тебя и то, что между нами 💘
      </p>
    </div>
    <audio ref="audio" loop>
      <source src="/TEMNEE_Границы.mp3" type="audio/mpeg" />
    </audio>

    <div class="floating-player" @click="toggleMusic">
      <div :class="['player-icon', { playing: isPlaying }]">
        🎵
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import confetti from 'canvas-confetti'

const stage = ref('intro')
const yesScale = ref(1)
const noStyle = ref({
  position: 'relative'
})
const isPlaying = ref(false)
const audio = ref(null)

const nextStage = () => {
  if (stage.value === 'intro') stage.value = 'story'
  else if (stage.value === 'story') stage.value = 'feelings'
}

const startMusic = () => {
  if (!audio.value) return
  audio.value.play()
  isPlaying.value = true
}

const stopMusic = () => {
  if (!audio.value) return
  audio.value.pause()
  isPlaying.value = false
}

const toggleMusic = () => {
  if (isPlaying.value) stopMusic()
  else startMusic()
}

const moveNo = () => {
  yesScale.value += 0.1

  noStyle.value = {
    position: 'absolute',
    top: Math.random() * 200 + 'px',
    left: Math.random() * 200 + 'px'
  }
}

const sayYes = () => {
  stage.value = 'yes'

  confetti({
    particleCount: 200,
    spread: 100,
    origin: { y: 0.6 }
  })
}
</script>

<style scoped>
.card {
  width: 100%;
  max-width: 520px;
  min-height: 500px;
  background: var(--glass);
  backdrop-filter: blur(25px);
  border-radius: 30px;
  padding: 40px;
  text-align: center;
  color: white;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  position: relative;
  overflow: hidden;
}

.card-title {
  font-size: 2rem;
  margin-bottom: 25px;
}

.photo-frame {
  width: 220px;
  height: 220px;
  margin: 0 auto 20px;
  border-radius: 25px;
  overflow: hidden;
  border: 4px solid rgba(255,255,255,0.6);
}

.photo-frame img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.card-text {
  margin-bottom: 25px;
  font-size: 1.1rem;
}

.love-button {
  padding: 12px 20px;
  border-radius: 30px;
  border: none;
  background: white;
  color: #ff4e8d;
  font-weight: 600;
  cursor: pointer;
  transition: 0.3s;
}

.love-button:hover {
  transform: scale(1.05);
}

.question-block {
  position: relative;
  height: 300px;
}

.question-title {
  margin-bottom: 40px;
  font-size: 1.5rem;
}

.buttons {
  position: relative;
  height: 200px;
}

.yes-button,
.no-button {
  padding: 12px 25px;
  border-radius: 30px;
  border: none;
  font-weight: 600;
  cursor: pointer;
  transition: 0.3s;
}

.yes-button {
  background: #ff4e8d;
  color: white;
  margin-right: 20px;
}

.no-button {
  background: rgba(255,255,255,0.3);
  color: white;
}

.final-screen h2 {
  font-size: 1.8rem;
  margin-bottom: 15px;
}

.floating-player {
  position: fixed;
  bottom: 20px;
  right: 20px;
  width: 55px;
  height: 55px;
  border-radius: 50%;
  background: rgba(255,255,255,0.25);
  backdrop-filter: blur(15px);
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  box-shadow: 0 8px 25px rgba(0,0,0,0.3);
  transition: 0.3s;
  z-index: 1000;
}

.floating-player:hover {
  transform: scale(1.1);
  background: rgba(255,255,255,0.4);
}

.player-icon {
  font-size: 22px;
  transition: 0.3s ease;
}

.player-icon.playing {
  animation: pulse 1.2s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.25); }
  100% { transform: scale(1); }
}

@media (max-width: 480px) {
  .card {
    padding: 25px;
  }

  .buttons {
    height: 250px;
  }
}
</style>
