<template>
  <div class="repositorios">
    <a :href="repo.html_url" target="_blank" :title="repo.description">
      {{ repo.full_name }}
    </a>
    <span class="forks">{{ repo.forks_count }}</span>
  </div>
</template>

<script>
export default {
  props: {
    repo: Object
  }
};
</script>

<style scoped>
.repositorios {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  color: white;
}

.repositorios a {
  color: #35495e;
}

.repositorios a:hover {
  color: #42b983;
}

.forks {
  background-color: #42b983;
  border-radius: 40%;
  padding: 5px;
}
</style>
