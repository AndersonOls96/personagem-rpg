<script setup>
  import {ref} from 'vue'
  import CardPersonagem from './components/CardPersonagem.vue';
</script>

<template>
  <div class="min-h-screen bg-gray-900 p-8">
    <h1 class="text-4xl font-extrabold text-center text-white mb-10">
      Gerenciador de Personagens RPG
    </h1>
    <CardPersonagem 
      nome= "Anya, a Sábia"
      classe= "Maga"
      :nivel= "12"
      :hp= "85"
      :max-hp= "100"
      avatar-url="https://w7.pngwing.com/pngs/225/337/png-transparent-dungeons-dragons-magic-the-gathering-pathfinder-roleplaying-game-wizard-d20-system-wizard-game-time-cartoon.png"
    />

    <CardPersonagem 
      nome= "Kael, o Guerreiro"
      classe= "Guerreiro"
      :nivel= "15"
      :hp= "90"
      :max-hp= "120"
      avatar-url="https://i.scdn.co/image/ab67616d0000b273d93238f014d518dcc8624528"
    />
  </div>
</template>

<style scoped></style>
