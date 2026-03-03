<script setup>
import { ref, computed, onMounted } from 'vue'
import ListaUsuarios from './components/ListaUsuarios.vue'


const usuarios = ref([])
const filtroRol = ref('todos')

// Función para cargar los usuarios desde el archivo JSON
const cargarUsuarios = async () => {
  const response = await fetch('/src/assets/usuarios.json')
  const data = await response.json()
  usuarios.value = data
}
// Función para eliminar un usuario por su ID
const eliminarUsuario = (id) => {
  usuarios.value = usuarios.value.filter(u => u.id !== id)
}
// Computed para obtener los usuarios filtrados según el rol seleccionado
const usuariosFiltrados = computed(() => {
  if (filtroRol.value === 'todos') {
    return usuarios.value
  }

  return usuarios.value.filter(u => u.rol === filtroRol.value)
})

onMounted(() => {
  cargarUsuarios()
})
</script>

<template>
  <!-- Contenedor principal de la aplicación -->
  <div class="container">
    <h1>Lista de Usuarios</h1>

    <label>Filtrar por rol:</label>
    <select v-model="filtroRol">
      <option value="todos">Todos</option>
      <option value="admin">Admin</option>
      <option value="user">User</option>
    </select>

    <ListaUsuarios
      :usuarios="usuariosFiltrados"
      :eliminarUsuario="eliminarUsuario"
    />
  </div>
</template>

<style>
.container {
  max-width: 800px;
  margin: 40px auto;
  font-family: Arial;
}
</style>