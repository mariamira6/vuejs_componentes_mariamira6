<template>
  <div class="contenedor">
    <div class="busqueda">
      <input type="text" v-model="nombreUsuario" @keydown.enter="obtenerUsuario"
        placeholder="Introduce un usuario de GitHub" :disabled="buscando" />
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

<style scoped>
.contenedor {
  max-width: 90%;
  margin: 50px auto;
  padding: 25px;
  border-radius: 10px;
  text-align: center;
  background-color: white;
  box-shadow: 2px 6px 10px rgba(0, 0, 0, 0.2);
}

.busqueda {
  display: flex;
  flex-direction: row;
  gap: 10px;
}

input {
  width: 100%;
  padding: 10px;
  border: 1px solid #35495e;
  border-radius: 5px;
  font-size: 16px;
}

.error {
  width: auto;
  padding: 10px;
  border-radius: 5px;
  background-color: #ffcccc;
  color: rgb(71, 8, 13);
  border: 1px solid red;
  text-align: center;
}

.usuario-container {
  display: flex;
  gap: 50px;
  width: 100%;
  justify-content: center;
  align-items: space-between;
  margin-top: 20px;
}

.usuario {
  width: 20%;
  text-align: center;
  border: 1px solid gray;
  border-radius: 5px;
  padding: 50px;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

a {
  color: #35495e;
}

a:hover {
  color: #42b983;
}

button {
  padding: 10px;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 5px;
  font-size: 16px;
}

button:hover {
  background-color: #35495e;
}

.usuario img {
  width: 100%;
  border-radius: 50%;
}

.repos {
  width: 80%;
  border: 1px solid gray;
  padding: 50px;
  border-radius: 5px;
  height: auto;
}

.repos .repositorios {
  margin-bottom: 10px;
  border-bottom: 1px solid #ddd;
  padding-bottom: 10px;
}
</style>
