<template>
  <div id="app">
    <h1>🎪 Centro de Eventos</h1>

    <!-- MÓDULO 1: Formulario de búsqueda -->
    <section class="search-section">
      <h2>Buscar Eventos</h2>
      <form @submit.prevent="buscar">
        <input
          v-model="searchQuery"
          type="text"
          placeholder="Escribe y presiona Enter o ESC..."
          @keyup.enter="buscar"
          @keydown.esc="limpiar"
          class="search-input"
        />
        <button type="submit" class="btn-primary">Buscar</button>
      </form>
      <p v-if="searchResult" class="result">
        {{ searchResult }}
      </p>
      <p v-else class="empty-message">
        No hay resultados. Prueba a buscar algo.
      </p>
    </section>

    <!-- MÓDULO 2: Tarjetas clicables -->
    <section
      class="cards-section"
      @click.capture="logCaptura"
    >
      <h2>Eventos Disponibles</h2>
      <div class="cards-container">
        <div
          v-for="evento in eventos"
          :key="evento.id"
          class="card"
          :class="{ 'selected': evento.id === selectedCard }"
          @click="seleccionarTarjeta(evento.id)"
        >
          <h3>{{ evento.nombre }}</h3>
          <p>{{ evento.descripcion }}</p>
          <button
            class="btn-favorito"
            :class="{ 'is-favorito': evento.favorito }"
            @click.stop="marcarFavorito(evento.id)"
          >
            {{ evento.favorito ? '⭐ Favorito' : '☆ Marcar favorito' }}
          </button>
        </div>
      </div>
    </section>

    <!-- MÓDULO 3: Panel "acción única" -->
    <section class="tips-section">
      <h2>Tips del día</h2>
      <button
        class="btn-tips"
        :disabled="tipsShown"
        @click.once="mostrarTips"
      >
        {{ tipsShown ? '✓ Tips mostrados' : 'Mostrar tips' }}
      </button>
      <div v-if="tipsShown" class="tips-content">
        <p>💡 Tip: Usa modificadores de eventos para mejorar el rendimiento</p>
        <p>💡 Tip: .stop previene la propagación del evento</p>
        <p>💡 Tip: .prevent evita el comportamiento por defecto</p>
      </div>
    </section>

    <!-- MÓDULO 4: Caja scrollable -->
    <section class="scroll-section">
      <h2>Lista de Participantes</h2>
      <div
        class="scroll-container"
        @scroll.passive="onScroll"
      >
        <div
          v-for="n in 30"
          :key="n"
          class="scroll-item"
        >
          Participante #{{ n }}
        </div>
      </div>
      <p class="scroll-indicator">
        📍 Posición del scroll: {{ scrollPosition }}px
      </p>
    </section>

    <!-- MÓDULO 5: Enlace que no navega -->
    <section class="link-section">
      <h2>Más información</h2>
      <a
        href="https://example.com"
        class="info-link"
        @click.prevent="abrirModalInfo"
      >
        Ver información detallada (no navega)
      </a>
      <div v-if="modalVisible" class="modal">
        <div class="modal-content">
          <h3>ℹ️ Información del Centro de Eventos</h3>
          <p>Este es un modal de información sin navegar a otra página.</p>
          <button @click="cerrarModal" class="btn-primary">Cerrar</button>
        </div>
      </div>
    </section>

    <!-- MÓDULO 6: Registro de eventos (audit log) -->
    <section class="log-section">
      <h2>Registro de Eventos (Últimos {{ maxLogs }})</h2>
      <button @click="limpiarLog" class="btn-secondary">
        🗑️ Limpiar registro
      </button>
      <ul class="event-log">
        <li
          v-for="(log, index) in eventLog"
          :key="index"
          class="log-item"
        >
          <span class="log-time">{{ log.time }}</span>
          <span class="log-message">{{ log.message }}</span>
        </li>
        <li v-if="eventLog.length === 0" class="log-empty">
          Sin eventos registrados
        </li>
      </ul>
    </section>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

// MÓDULO 1: Búsqueda
const searchQuery = ref('')
const searchResult = ref('')

const buscar = () => {
  if (searchQuery.value.trim()) {
    searchResult.value = `Buscando: "${searchQuery.value}"`
    agregarLog(`Búsqueda: "${searchQuery.value}"`)
  } else {
    searchResult.value = ''
    agregarLog('Búsqueda vacía')
  }
}

const limpiar = () => {
  searchQuery.value = ''
  searchResult.value = ''
  agregarLog('Campo de búsqueda limpiado (ESC)')
}

// MÓDULO 2: Tarjetas
const selectedCard = ref(null)
const eventos = reactive([
  { id: 1, nombre: 'Concierto de Rock', descripcion: 'Banda local en vivo', favorito: false },
  { id: 2, nombre: 'Festival Gastronómico', descripcion: 'Comida internacional', favorito: false },
  { id: 3, nombre: 'Conferencia Tech', descripcion: 'Últimas tendencias', favorito: false },
  { id: 4, nombre: 'Exposición de Arte', descripcion: 'Artistas emergentes', favorito: false },
])

const logCaptura = () => {
  agregarLog('🔵 Fase de CAPTURA detectada en contenedor')
}

const seleccionarTarjeta = (id) => {
  selectedCard.value = id
  agregarLog(`Click en tarjeta #${id}`)
}

const marcarFavorito = (id) => {
  const evento = eventos.find(e => e.id === id)
  if (evento) {
    evento.favorito = !evento.favorito
    agregarLog(`⭐ Favorito ${evento.favorito ? 'marcado' : 'desmarcado'} #${id}`)
  }
}

// MÓDULO 3: Tips (acción única)
const tipsShown = ref(false)

const mostrarTips = () => {
  tipsShown.value = true
  agregarLog('💡 Tips mostrados (evento .once)')
}

// MÓDULO 4: Scroll
const scrollPosition = ref(0)

const onScroll = (event) => {
  scrollPosition.value = Math.round(event.target.scrollTop)
  // Con .passive no podemos usar preventDefault()
  agregarLog(`Scroll: ${scrollPosition.value}px`)
}

// MÓDULO 5: Modal
const modalVisible = ref(false)

const abrirModalInfo = () => {
  modalVisible.value = true
  agregarLog('Modal abierto (navegación prevenida)')
}

const cerrarModal = () => {
  modalVisible.value = false
  agregarLog('Modal cerrado')
}

// MÓDULO 6: Registro de eventos
const maxLogs = 15
const eventLog = reactive([])

const agregarLog = (message) => {
  const now = new Date()
  const time = now.toLocaleTimeString('es-ES')

  eventLog.unshift({ time, message })

  // Mantener solo los últimos N logs
  if (eventLog.length > maxLogs) {
    eventLog.pop()
  }
}

const limpiarLog = () => {
  eventLog.length = 0
  agregarLog('Registro limpiado')
}
</script>

<style scoped>
#app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

h1 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 30px;
}

h2 {
  color: #42b983;
  border-bottom: 2px solid #42b983;
  padding-bottom: 10px;
  margin-top: 30px;
}

section {
  margin-bottom: 40px;
  padding: 20px;
  background: #f9f9f9;
  border-radius: 8px;
}

/* MÓDULO 1: Búsqueda */
.search-section form {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}

.search-input {
  flex: 1;
  padding: 12px;
  font-size: 16px;
  border: 2px solid #ddd;
  border-radius: 4px;
  transition: border-color 0.3s;
}

.search-input:focus {
  outline: none;
  border-color: #42b983;
}

.result {
  padding: 10px;
  background: #e7f7ef;
  border-left: 4px solid #42b983;
  color: #2c3e50;
}

.empty-message {
  color: #999;
  font-style: italic;
}

/* MÓDULO 2: Tarjetas */
.cards-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.card {
  padding: 20px;
  background: white;
  border: 2px solid #ddd;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
}

.card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transform: translateY(-2px);
}

.card.selected {
  border-color: #42b983;
  background: #e7f7ef;
}

.card h3 {
  margin-top: 0;
  color: #2c3e50;
}

.btn-favorito {
  margin-top: 10px;
  padding: 8px 16px;
  border: 2px solid #ffd700;
  background: white;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-favorito:hover {
  background: #fffacd;
}

.btn-favorito.is-favorito {
  background: #ffd700;
  color: white;
}

/* MÓDULO 3: Tips */
.tips-section {
  text-align: center;
}

.btn-tips {
  padding: 12px 24px;
  font-size: 16px;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-tips:not(:disabled):hover {
  background: #35a372;
}

.btn-tips:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.tips-content {
  margin-top: 20px;
  padding: 20px;
  background: #fff;
  border-radius: 8px;
  text-align: left;
}

.tips-content p {
  margin: 10px 0;
  padding: 10px;
  background: #e7f7ef;
  border-radius: 4px;
}

/* MÓDULO 4: Scroll */
.scroll-container {
  height: 200px;
  overflow: auto;
  border: 2px solid #ddd;
  border-radius: 4px;
  background: white;
  margin-bottom: 10px;
}

.scroll-item {
  padding: 15px;
  border-bottom: 1px solid #eee;
}

.scroll-item:nth-child(odd) {
  background: #f9f9f9;
}

.scroll-indicator {
  font-weight: bold;
  color: #42b983;
}

/* MÓDULO 5: Modal */
.info-link {
  display: inline-block;
  padding: 12px 24px;
  background: #3498db;
  color: white;
  text-decoration: none;
  border-radius: 4px;
  transition: all 0.3s;
}

.info-link:hover {
  background: #2980b9;
}

.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  padding: 30px;
  border-radius: 8px;
  max-width: 500px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
}

/* MÓDULO 6: Log */
.event-log {
  list-style: none;
  padding: 0;
  margin-top: 15px;
  max-height: 300px;
  overflow-y: auto;
  background: white;
  border-radius: 4px;
}

.log-item {
  padding: 10px;
  border-bottom: 1px solid #eee;
  display: flex;
  gap: 10px;
}

.log-time {
  color: #999;
  font-size: 0.9em;
  min-width: 80px;
}

.log-message {
  flex: 1;
  color: #2c3e50;
}

.log-empty {
  padding: 20px;
  text-align: center;
  color: #999;
  font-style: italic;
}

/* Botones comunes */
.btn-primary {
  padding: 10px 20px;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s;
}

.btn-primary:hover {
  background: #35a372;
}

.btn-secondary {
  padding: 10px 20px;
  background: #e74c3c;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s;
  margin-bottom: 15px;
}

.btn-secondary:hover {
  background: #c0392b;
}
</style>

