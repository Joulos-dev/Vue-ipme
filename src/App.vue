<template>
  <h1>Application principale</h1>

  <h2>Exercice 1</h2>
  <CoursVariable></CoursVariable>

  <h2>Exercice 2</h2>
  <CompteurComponent></CompteurComponent>

  <h2>Exercice 3</h2>
  <ToDoList></ToDoList>

  <h2>Exercice 4</h2>
  <YoutubeComponent></YoutubeComponent>

</template>

<script>
import CoursVariable from '@/component/CoursVariable.vue'
import CompteurComponent from '@/component/CompteurComponent.vue'
import ToDoList from '@/component/toDoList.vue'
import YoutubeComponent from '@/component/YoutubeComponent.vue'

export default {
  name: "App",
  components: { YoutubeComponent, ToDoList, CompteurComponent, CoursVariable }
}
</script>

<style scoped></style>
