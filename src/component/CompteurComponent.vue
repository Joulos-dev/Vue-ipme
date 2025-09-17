<template>


  <p :class="{blackText: myNumber === 0, greenText: myNumber > 0, redText: myNumber < 0}"> Mon nombre: {{myNumber}} </p>
  <p v-if="myNumber >= 0"> Le compteur est en positif !</p>
  <p v-else>Le compteur est en négatif</p>


  <button @click="addOne">Ajouter 1 !</button>
  <button @click="minusOne">Retirez 1 !</button>
  <button @click="addFive">Ajouter 5 !</button>
  <button @click="minusFive">Retirez 5 !</button>





</template>

<script>
export default {
  name: "CompteurComponent",
  data() {
    return {
      myNumber: 0,
    }
  },
  methods: {
    addOne() {
      this.myNumber += 1;
    },
    minusOne() {
      this.myNumber -= 1;
    },
    addFive() {
      this.myNumber += 5;
    },
    minusFive() {
      this.myNumber -= 5;
    }

  }
}
</script>


<style scoped>
    .blackText {
        color:black;
    }
    .greenText {
        color:green;
    }
    .redText {
        color:red;
    }
</style>
