<template>
  <div class="contenedor">
    <div class="busqueda">
      <input type="text" v-model="nombreUsuario" @keydown.enter="obtenerUsuario"
        placeholder="Introduce un usuario de GitHub" :disabled="buscando" />
      <button @click="obtenerUsuario" :disabled="buscando">Buscar</button>
    </div>

    <p v-if="error" class="error">{{ error }}</p>

    <div v-if="usuario" class="usuario-container">
      <div class="usuario">
        <img :src="usuario.avatar_url" alt="Avatar" />
        <h2>{{ usuario.login }}</h2>
        <a :href="usuario.html_url" target="_blank">Ver perfil en GitHub</a>
        <button @click="obtenerRepos">Repositorios</button>
      </div>

      <div v-if="repos.length > 0" class="repos">
        <h3>Repositorios</h3>
        <div v-for="repo in repos" :key="repo.full_name">
          <GitHubRepo :repo="repo" />
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import GitHubRepo from './GitHubRepo.vue';

export default {
  components: {
    GitHubRepo
  },
  data() {
    return {
      nombreUsuario: '',
      usuario: null,
      repos: [],
      error: '',
      buscando: false
    };
  },
  methods: {
    async obtenerUsuario() {
      if (!this.nombreUsuario) return;
      this.error = '';
      this.usuario = null;
      this.repos = [];
      this.buscando = true;

      try {
        let respuesta = await fetch(`https://api.github.com/users/${this.nombreUsuario}`);

        if (!respuesta.ok) {
          throw new Error('No se ha encontrado el usuario.');
        }

        let datos = await respuesta.json();
        this.usuario = {
          login: datos.login,
          avatar_url: datos.avatar_url,
          html_url: datos.html_url,
          repos_url: datos.repos_url
        };
      } catch (e) {
        this.error = 'Error: ' + e.message;
      } finally {
        this.buscando = false;
      }
    },
    async obtenerRepos() {
      if (!this.usuario) return;
      this.repos = [];

      try {
        let respuesta = await fetch(this.usuario.repos_url);

        if (!respuesta.ok) {
          throw new Error('No se han podido cargar los repositorios.');
        }

        let datos = await respuesta.json();
        this.repos = datos.map(repo => ({
          full_name: repo.full_name,
          html_url: repo.html_url,
          description: repo.description,
          forks_count: repo.forks_count
        }));
      } catch (e) {
        this.error = 'Error: ' + e.message;
      }
    }
  }
};
</script>

<style scoped></style>
