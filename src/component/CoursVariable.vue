<template>

  <p>{{myString}}</p>
  <p :class="{greenText: myNumber >= 50}"> mon nombre :{{myNumber}}</p>
  <button @click="addTwenty">Ajouter 20 !</button>

  <p v-if="age >= 18"> Je suis majeur</p>
  <p v-else> je suis mineur </p>

  <ul>
    <li v-for="(item, index) in arrayNames" :key="index">{{item}}</li>
  </ul>

<!--  <div>-->
<!--    <input v-model="inputText">-->
<!--    <p>{{inputText}}</p>-->
<!--  </div>-->

</template>

<script>
export default {
  name: "CoursVariable",
  data(){
    return {
      myString: "Bonjourrr",
      myNumber: 10,
      age: 17,
      arrayNames: [
        "Jules",
        "Victor",
        "Radia",
        "Nicolas"
      ],
      // inputText: "",
    }
  },
  methods:{
    addTwenty(){
      this.myNumber += 20;
    }
  }
}
</script>

<style scoped>
  .greenText {
    color: green;
  }
</style>
