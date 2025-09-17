<template>
  <div class="carte">
    <h2>{{ titre }}</h2>
    <p>{{ description }}</p>
    <p v-if="connecte">Bienvenue, utilisateur !</p>
    <p v-else>Veuillez vous connecter.</p>
  </div>
</template>

<script>
export default {
  name: 'MonPremierComposant',
  data() {
    return {
      titre: 'Bonjour Vue !',
      description: 'Ceci est mon premier composant avec l’Options API.',
      connecte: true,
    }
  }
}
</script>

<style>
.carte {
  border: 1px solid #ccc;
  padding: 10px;
  border-radius: 8px;
  background: #f9f9f9;
}
</style>
