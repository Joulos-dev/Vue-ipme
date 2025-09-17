<template>
  <div>
    <h2>Nouvelle tâche</h2>
    <input v-model="inputText">
    <button @click="addToDo">Ajoutez cette tâche</button>
  </div>
  <div class="container">
    <TransitionGroup name="list" tag="div">
      <div class="card" :class="{done: toDoArray[index].done === true}" v-for="(item, index) in toDoArray" :key="index">
        <div>
          <span>Content:</span>  {{item.text}}
          <span>Status:</span> {{item.done}}
        </div>
        <div>
          <button @click="status(index)">Terminer / Reprendre </button>
          <button @click="remove(index)">Supprimer</button>
        </div>
      </div>
    </TransitionGroup>
  </div>
</template>

<script>
export default {
  name: "ToDoList",
  data() {
    return {
      inputText: "",
      toDoArray:  [
        { text: "Acheter du pain", done: false },
      ]
    }
  },
  methods: {
    addToDo() {
      this.toDoArray.push(
        { text: this.inputText, done: false });
    },
    status(index) {
      this.toDoArray[index].done = !this.toDoArray[index].done;
    },
    remove(index) {
      this.toDoArray.splice(index, 1);
    }
  }

}
</script>

<style scoped>
  .container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 1rem;
  }
  .card {
    display: flex;
    border:solid 3px black;
    border-radius: 10px;
    padding:1rem;
  }
  span {
    font-weight: bold;
  }
  .done {
    text-decoration: line-through;
  }
  .list-move, /* apply transition to moving elements */
  .list-enter-active,
  .list-leave-active {
    transition: all 0.5s ease;
  }

  .list-enter-from,
  .list-leave-to {
    opacity: 0;
    transform: translateX(30px);
  }

  /* ensure leaving items are taken out of layout flow so that moving
     animations can be calculated correctly. */
  .list-leave-active {
    position: absolute;
  }
</style>
