<template>
<div class="container" v-for="(item, index) in database" :key="index">
  <CardComponent :item="item"></CardComponent>
</div>
</template>

<script>
import CardComponent from '@/component/CardComponent.vue'

export default {
   name: "YoutubeComponent",
  components: { CardComponent },
  data(){
    return {
      database: [

          {
            "title": "Unboxing the Future: The Cyberspace-X v2.0",
            "desc": "Join me as I unbox and review the brand new Cyberspace-X v2.0! Is it the next big thing in tech, or a total flop? We'll find out together.",
            "thumbnail": "https://i.ytimg.com/vi/a1b2c3d4e5f/hqdefault.jpg",
            "views": 1289456,
            "publishedAt": "2025-08-20T10:00:00Z"
          },
          {
            "title": "10 Mind-Bending Facts About Quantum Kittens",
            "desc": "Prepare to have your mind blown. We're diving deep into the strange and wonderful world of quantum kittens. You won't believe number 7!",
            "thumbnail": "https://i.ytimg.com/vi/g6h7i8j9k0l/hqdefault.jpg",
            "views": 56789,
            "publishedAt": "2025-09-15T18:30:00Z"
          },
          {
            "title": "ASMR Galactic Voyage: Whispers of the Cosmos",
            "desc": "Close your eyes and let the sounds of the universe wash over you. This ASMR video features gentle whispers, stellar soundscapes, and cosmic tingles.",
            "thumbnail": "https://i.ytimg.com/vi/m2n3o4p5q6r/hqdefault.jpg",
            "views": 254123,
            "publishedAt": "2025-09-05T22:00:00Z"
          },
          {
            "title": "DIY Teleportation Device (Safety Not Guaranteed)",
            "desc": "Ever wanted to build your own teleportation device? This video gives you a step-by-step guide on how to create a basic prototype in your garage. *Disclaimer: Please do not try this at home.*",
            "thumbnail": "https://i.ytimg.com/vi/s7t8u9v0w1x/hqdefault.jpg",
            "views": 9876543,
            "publishedAt": "2025-07-01T14:00:00Z"
          },
          {
            "title": "The Ultimate Ramen Challenge: 50 Bowls in 50 Minutes",
            "desc": "Can I eat 50 bowls of spicy ramen in under an hour? My stomach is churning just thinking about it. Watch to see if I succeed or fail spectacularly!",
            "thumbnail": "https://i.ytimg.com/vi/y3z4a5b6c7d/hqdefault.jpg",
            "views": 765432,
            "publishedAt": "2025-08-10T19:45:00Z"
          }
        ]

    }

  }

}
</script>

<style scoped>
.container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  margin: 1rem;
}

</style>
