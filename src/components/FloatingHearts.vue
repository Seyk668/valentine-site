<template>
  <div class="hearts">
    <div
        v-for="heart in hearts"
        :key="heart.id"
        class="heart"
        :style="heart.style"
    >
      💖
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const hearts = ref([])

onMounted(() => {
  setInterval(() => {
    hearts.value.push({
      id: Date.now() + Math.random(),
      style: {
        left: Math.random() * window.innerWidth + 'px',
        animationDuration: 4 + Math.random() * 4 + 's',
        fontSize: 15 + Math.random() * 20 + 'px'
      }
    })

    if (hearts.value.length > 40) {
      hearts.value.shift()
    }
  }, 500)
})
</script>

<style scoped>
.hearts {
  position: fixed;
  inset: 0;
  pointer-events: none;
}

.heart {
  position: absolute;
  bottom: -20px;
  animation: floatUp linear forwards;
}

@keyframes floatUp {
  from {
    transform: translateY(0);
    opacity: 0;
  }
  30% { opacity: 1; }
  to {
    transform: translateY(-110vh);
    opacity: 0;
  }
}
</style>
