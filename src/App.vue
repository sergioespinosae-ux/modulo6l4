<template>
  <div id="centro-eventos">
    <h1>Centro de Eventos en Vue</h1>

    <section class="module">
      <h2>1. Formulario de Búsqueda (Teclas y Submit Prevent)</h2>
      <form @submit.prevent="buscar">
        <input type="text" placeholder="Escribe y presiona Enter para buscar..." v-model="query" @keyup.enter="buscar"
          @keydown.esc="limpiar" @keydown.ctrl.k.prevent="focusInput" />
        <button type="submit">Buscar</button>
        <button type="button" @click="limpiar">Limpiar</button>
      </form>
      <p v-if="resultadoBusqueda">Resultado: {{ resultadoBusqueda }}</p>
      <p v-else-if="query === '' && busquedaRealizada">Escribe algo para buscar.</p>
    </section>

    <section class="module">
      <h2>2. Tarjetas Clicables (Stop, Capture, Bubbling)</h2>
      <div class="tarjetas-container" @click.capture="logCaptura">
        <TarjetaEventos v-for="tarjeta in tarjetas" :key="tarjeta.id" :tarjeta="tarjeta"
          @seleccionar="seleccionarTarjeta" @favorito="marcarFavorito" />
      </div>
    </section>

    <section class="module">
      <h2>3. Panel "Acción Única" (.once)</h2>
      <button v-if="!tipsMostrados" @click.once="mostrarTips">
        Mostrar Tips de Vue (¡Solo una vez!)
      </button>
      <button v-else disabled>Tips Mostrados</button>

      <div v-if="tipsMostrados" class="tips">
        <ul>
          <li>Tip 1: Usa `v-model` para enlace bidireccional.</li>
          <li>Tip 2: Usa la Composition API con <code>&lt;script setup&gt;</code>.</li>
        </ul>
      </div>
    </section>

    <section class="module">
      <h2>4. Caja Scrollable con Rendimiento (.passive)</h2>
      <p>Posición de Scroll: <strong>{{ scrollY }}px</strong> (Usando .passive)</p>
      <div class="scroll-box" @scroll.passive="onScroll">
        <div v-for="n in 50" :key="n" class="scroll-item">Elemento de Scroll {{ n }}</div>
      </div>
    </section>

    <section class="module">
      <h2>5. Enlace que No Navega (.prevent)</h2>
      <a href="https://example.com" @click.prevent="abrirModalInfo">
        Abrir Información (Click.prevent)
      </a>
      <ModalInformacion :abierto="modalAbierto" />
    </section>

    <section class="module audit-log">
      <h2>6. Registro de Eventos (Audit Log)</h2>
      <button @click="limpiarRegistro">Limpiar Registro</button>
      <div class="log-container">
        <p v-for="(log, index) in registroEventos" :key="index" :class="log.type">
          {{ log.timestamp }} - <strong>{{ log.type.toUpperCase() }}</strong>: {{ log.message }}
        </p>
      </div>
    </section>

  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue';
import TarjetaEventos from './components/TarjetaEventos.vue';
import ModalInformacion from './components/ModalInformacion.vue';

// --- Estado Reactivo ---
const query = ref('');
const resultadoBusqueda = ref('');
const busquedaRealizada = ref(false);
const tipsMostrados = ref(false);
const scrollY = ref(0);
const modalAbierto = ref(false);
const tarjetas = reactive([
  { id: 1, favorito: false, seleccionada: false },
  { id: 2, favorito: false, seleccionada: false },
  { id: 3, favorito: false, seleccionada: false },
]);
const registroEventos = reactive([]);

// --- 6. Funciones de Registro (Método Centralizado) ---
const registrarEvento = (type, message) => {
  const now = new Date();
  const timestamp = `${now.getHours()}:${now.getMinutes()}:${now.getSeconds()}.${now.getMilliseconds()}`;
  // Agregar al inicio para mostrar los más recientes primero
  registroEventos.unshift({
    timestamp,
    type: type,
    message: message,
  });
  // Mantener solo los últimos N eventos
  if (registroEventos.length > 10) {
    registroEventos.pop();
  }
};

const limpiarRegistro = () => {
  registroEventos.splice(0, registroEventos.length);
  registrarEvento('limpiar', 'Registro de eventos limpiado');
};

// --- 1. Formulario de Búsqueda (Manejadores en Línea y Métodos) ---
// Manejadores mediante métodos
const buscar = () => {
  if (query.value.trim() !== '') {
    resultadoBusqueda.value = `Buscando: "${query.value.trim()}"`;
    registrarEvento('buscar', `Búsqueda ejecutada: "${query.value.trim()}"`);
  } else {
    resultadoBusqueda.value = 'El campo de búsqueda está vacío.';
    registrarEvento('error', 'Intento de búsqueda con campo vacío');
  }
  busquedaRealizada.value = true;
};

// Manejadores mediante métodos
const limpiar = () => {
  query.value = '';
  resultadoBusqueda.value = '';
  busquedaRealizada.value = false;
  registrarEvento('limpiar', 'Campo de búsqueda limpiado');
};

// Modificador de Teclas: .ctrl.k
const focusInput = (event) => {
  // Para demostrar el uso de ctrl.k, enfocamos el input (aunque ya lo haga Vue por v-model)
  // El .prevent evita que el navegador ejecute su comportamiento predeterminado (si lo hubiera).
  const inputElement = event.target;
  inputElement.focus();
  registrarEvento('tecla', 'Atajo Ctrl+K usado para enfocar input');
};

// --- 2. Tarjetas Clicables (Stop, Capture y Bubbling) ---
// Manejadores mediante métodos
const seleccionarTarjeta = (id) => {
  const tarjeta = tarjetas.find(t => t.id === id);
  if (tarjeta) {
    tarjeta.seleccionada = !tarjeta.seleccionada;
    registrarEvento('click', `Tarjeta ${id} seleccionada (Bubbling)`);
  }
};

// Manejadores mediante métodos
const marcarFavorito = (id) => {
  const tarjeta = tarjetas.find(t => t.id === id);
  if (tarjeta) {
    tarjeta.favorito = !tarjeta.favorito;
    registrarEvento('favorito', `Tarjeta ${id} marcada como favorita. **(Propagación detenida)**`);
  }
};

// Manejador en línea (aunque está en el template, llama a un método)
const logCaptura = () => {
  registrarEvento('capture', 'Evento de click capturado en el contenedor (Fase de Captura)');
};

// --- 3. Panel "acción única" (.once) ---
// Manejador mediante método (Disparo único)
const mostrarTips = () => {
  tipsMostrados.value = true;
  registrarEvento('once', 'Tips mostrados. El botón está deshabilitado permanentemente.');
};

// --- 4. Caja scrollable (.passive) ---
// Manejador mediante método
const onScroll = (event) => {
  // event.target.scrollTop da la posición de scroll
  scrollY.value = Math.round(event.target.scrollTop);
  registrarEvento('scroll', `Posición: ${scrollY.value}px. (Usando .passive para rendimiento)`);
};

// --- 5. Enlace que no navega (.prevent) ---
// Manejador mediante método
const abrirModalInfo = () => {
  modalAbierto.value = true;
  registrarEvento('prevent', 'Enlace clickeado. Navegación predeterminada prevenida.');
  // Simular cierre de modal
  setTimeout(() => {
    modalAbierto.value = false;
  }, 2000);
};

// Para estilos mínimos
onMounted(() => {
  // Log inicial
  registrarEvento('inicializacion', 'Aplicación Centro de Eventos iniciada.');
});
</script>

<style scoped>
#centro-eventos {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: sans-serif;
}

.module {
  border: 1px solid #ccc;
  padding: 15px;
  margin-bottom: 20px;
  border-radius: 8px;
}

/* --- Estilos Formulario --- */
form input {
  padding: 8px;
  margin-right: 10px;
}

form button {
  padding: 8px 15px;
  cursor: pointer;
}

/* --- Estilos Tarjetas --- */
.tarjetas-container {
  display: flex;
  gap: 10px;
  padding: 10px;
  border: 2px dashed #90a4ae;
  background-color: #f5f5f5;
  cursor: pointer;
  /* Para notar el click en el contenedor */
}



/* --- Estilos Scroll --- */
.scroll-box {
  border: 1px solid #4caf50;
  height: 200px;
  overflow-y: scroll;
  padding: 5px;
}

.scroll-item {
  padding: 10px;
  margin-bottom: 5px;
  background-color: #e8f5e9;
  height: 40px;
}

/* --- Estilos Log --- */
.audit-log h2 {
  margin-top: 0;
}

.log-container {
  height: 250px;
  overflow-y: auto;
  border: 1px solid #000;
  padding: 10px;
  background-color: #1c1c1c;
  color: #fff;
  font-family: 'Courier New', Courier, monospace;
  font-size: 0.8em;
}

.log-container p {
  margin: 2px 0;
  padding-bottom: 2px;
  border-bottom: 1px dotted #333;
}

.log-container .buscar {
  color: #81c784;
}

.log-container .limpiar {
  color: #fff176;
}

.log-container .click {
  color: #64b5f6;
}

.log-container .favorito {
  color: #ff9800;
}

.log-container .capture {
  color: #f44336;
  font-weight: bold;
}

.log-container .scroll {
  color: #e57373;
}

.log-container .once {
  color: #ba68c8;
}

.log-container .prevent {
  color: #7986cb;
}

.log-container .tecla {
  color: #c4e473;
}

.log-container .inicializacion {
  color: #aaaaaa;
}

.log-container .error {
  color: #ff5252;
}
</style>
