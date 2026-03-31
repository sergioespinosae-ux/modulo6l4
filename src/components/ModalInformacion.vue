<template>
  <p v-if="abierto" class="modal-info">
    Modal de Información Abierto. (Cerrado automáticamente tras 2s)
  </p>
</template>

<script setup>
defineProps({
  abierto: {
    type: Boolean,
    default: false
  }
});
</script>

<style scoped>
.modal-info {
  margin-top: 10px;
  padding: 10px;
  background-color: #e3f2fd;
  border: 1px solid #90caf9;
  border-radius: 4px;
  color: #0d47a1;
}
</style>
