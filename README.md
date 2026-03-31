# 🎭 Centro de Eventos Vue - `ejercicio_m6_l4`

![Vue.js](https://img.shields.io/badge/Vue.js-3.0-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

Un proyecto educativo que implementa de forma práctica la **Gestión Avanzada de Eventos y Modificadores en Vue 3**, correspondiente al **Módulo 6 - Lección 4** del curso de Desarrollo Front-End.

## 🌟 Características Principales

Este proyecto es una demostración interactiva construida en Vue que explora y aplica los diferentes modificadores de eventos en el framework:

1. **Formularios Dinámicos**: Uso de modificadores de teclado (`@keyup.enter`, `@keydown.esc`, `@keydown.ctrl.k.prevent`) y `submit.prevent` para gestión de input sin recarga.
2. **Propagación de Eventos (Bubbling y Captura)**: Implementación de `.stop` para detener el burbujeo de clics anidados, y `.capture` para visualizar la fase de captura del DOM en la sección de Tarjetas.
3. **Acciones de un Solo Uso**: Elementos que disparan acciones una sola vez gracias al modificador `.once`.
4. **Rendimiento de Scroll**: Contenedores optimizados para un desplazamiento fluido en listas grandes usando `.passive`.
5. **Intercepción de Navegación**: Deshabilitar recarga o redirecciones de los enlaces web usando `.prevent` e invocando un componente `ModalEventos.vue`.
6. **Bitácora (Audit Log) Central**: Registro en vivo que captura y lista cronológicamente todos los eventos demostrados para visualizar claramente en qué momento se dispara la propagación de datos o el cambio de estado de los componentes dependientes.

## 🏗️ Estructura de Componentes

La arquitectura está dividida modularmente:

- `App.vue`: Contenedor maestro, gestión central reactiva y UI principal.
- `/components/TarjetaEventos.vue`: Componente iterado de uso dinámico. Usa props y maneja `$emits` localizados gestionando los stops dinámicamente.
- `/components/ModalInformacion.vue`: Presenta notificaciones efímeras, con propiedades recibidas desde el template superior.

---

## 🚀 Requisitos del Sistema y Ejecución

Asegúrate de tener instalado [Node.js](https://nodejs.org/) antes de continuar.

### 1. Instalar dependencias
```bash
npm install
```

### 2. Iniciar el Servidor de Desarrollo (con Hot-Reload)
```bash
npm run serve
```
_Abre [http://localhost:8080](http://localhost:8080) en tu navegador preferido._

### 3. Compilación Minificada para Producción
```bash
npm run build
```

### 4. Búsqueda y Corrección de Errores Vía ESLint
```bash
npm run lint
```

