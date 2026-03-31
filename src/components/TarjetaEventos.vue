<template>
  <div 
    class="tarjeta" 
    :class="{ 'seleccionada': tarjeta.seleccionada }"
    @click="$emit('seleccionar', tarjeta.id)"
  >
    <h3>Tarjeta #{{ tarjeta.id }}</h3>
    <p>Click aquí activa <strong>seleccionarTarjeta</strong> (Bubbling).</p>
    <button @click.stop="$emit('favorito', tarjeta.id)">
      ⭐ Favorito ({{ tarjeta.favorito ? 'Sí' : 'No' }})
    </button>
  </div>
</template>

<script setup>
defineProps({
  tarjeta: {
    type: Object,
    required: true
  }
});

defineEmits(['seleccionar', 'favorito']);
</script>

<style scoped>
.tarjeta {
  flex: 1;
  border: 1px solid #3f51b5;
  padding: 10px;
  background-color: #e8eaf6;
  text-align: center;
  transition: all 0.3s ease;
}

.tarjeta.seleccionada {
  background-color: #3f51b5;
  color: white;
  transform: translateY(-5px);
  box-shadow: 0 4px 10px rgba(63, 81, 181, 0.4);
}

.tarjeta button {
  margin-top: 10px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.tarjeta.seleccionada button {
  color: #3f51b5;
}
</style>
