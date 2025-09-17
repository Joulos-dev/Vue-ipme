<template>
  <div class="card">
    <div>
      {{item.title}}
    </div>
    <div>
      {{item.desc}}
    </div>
    <div>
      {{item.thumbnail}}
    </div>
    <div>
      {{item.views}},
      {{item.publishedAt}}
    </div>
  </div>
</template>

<script>
export default {
  props: ["item"],
  name: "CardComponent",
}
</script>

<style scoped>
  .card {
    display: flex;
    flex-direction: column;
    border:solid 1px black;
    border-radius: 10px;
    gap:1rem;
    padding: 5px;

}
</style>
