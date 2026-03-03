<script setup>
defineProps({
  usuarios: Array,
  eliminarUsuario: Function
})
</script>

<template>
  <div>
    
    <!-- Si hay usuarios, mostrar la tabla. Si no, mostrar un mensaje -->
    <table v-if="usuarios.length > 0">
      <thead>
        <tr>
          <th>Nombre</th>
          <th>Email</th>
          <th>Rol</th>
          <th>Acción</th>
        </tr>
      </thead>

      <!-- Iterar sobre los usuarios y mostrar cada uno en una fila -->
      <tbody>

        <!-- Para cada usuario, mostrar su nombre, email, rol y un botón para eliminarlo -->
        <tr v-for="usuario in usuarios" :key="usuario.id">
          <td>{{ usuario.nombre }}</td>
          <td>{{ usuario.email }}</td>
          <td>{{ usuario.rol }}</td>
          <td>
            <button @click="eliminarUsuario(usuario.id)">
              Eliminar
            </button>
          </td>
        </tr>
      </tbody>
    </table>

    <!-- Si no hay usuarios, mostrar un mensaje indicando que no hay usuarios visibles -->
    <p v-else>No hay usuarios visibles.</p>
  </div>
</template>

<style scoped>
table {
  width: 100%;
  border-collapse: collapse;
}

th, td {
  padding: 8px;
  border-bottom: 1px solid #ddd;
}

button {
  background: red;
  color: white;
  border: none;
  padding: 5px 10px;
  cursor: pointer;
}
</style>