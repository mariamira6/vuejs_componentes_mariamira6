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
