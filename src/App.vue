<script setup>
import { computed, ref } from 'vue'
import categorias from './data/categories.json'
import estados from './data/estados.json'
import videos from './data/videos.json'
import herramientas from './data/herramientas.json'
import certificacionMcp from './data/certificacion-mcp.json'
import cursosAi from './data/cursos-ai.json'
import comfyui from './data/comfyui.json'
import prompts from './data/prompts.json'
import AppSidebar from './components/AppSidebar.vue'
import Carrusel from './components/Carrusel.vue'
import CalendarPanel from './components/CalendarPanel.vue'
import PipelineCard from './components/PipelineCard.vue'
import VideoDetalle from './components/VideoDetalle.vue'
import { formatearFecha, normalizar } from './utils.js'

const categoriaActiva = ref('todos')
const plataformaActiva = ref('todas')
const busqueda = ref('')
const detalle = ref(null)

// Sección visible: videos (por defecto), herramientas, certificación, cursos, comfyui o prompts.
const seccionActiva = ref('videos')

function setSeccion(id) {
  seccionActiva.value = id
  document.getElementById('vt-secciones')?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

const catById = Object.fromEntries(categorias.map((c) => [c.id, c]))
const total = videos.length
const fechaActualizacion = formatearFecha(videos.map((v) => v.guardado).sort().at(-1))
const termino = computed(() => normalizar(busqueda.value.trim()))
const catActiva = computed(() => (categoriaActiva.value === 'todos' ? null : catById[categoriaActiva.value]))

// Conteos calculados desde los datos: se actualizan solos al agregar videos.
const conteo = computed(() => {
  const m = { todos: total }
  for (const c of categorias) m[c.id] = videos.filter((v) => v.categoria === c.id).length
  return m
})
const categoriasConDatos = computed(() => categorias.map((c) => ({ ...c, n: conteo.value[c.id] })))

// La búsqueda filtra todas las secciones y perdona errores de una o dos letras
// (ej. "artec" encuentra ARTEX-CC), porque muchos nombres se dictan por voz.
const distancia = (a, b) => {
  const fila = Array.from({ length: b.length + 1 }, (_, i) => i)
  for (let i = 1; i <= a.length; i++) {
    let anterior = fila[0]
    fila[0] = i
    for (let j = 1; j <= b.length; j++) {
      const tmp = fila[j]
      fila[j] = Math.min(fila[j] + 1, fila[j - 1] + 1, anterior + (a[i - 1] === b[j - 1] ? 0 : 1))
      anterior = tmp
    }
  }
  return fila[b.length]
}
const coincide = (campos) => {
  if (!termino.value) return true
  const texto = normalizar(campos.filter(Boolean).join(' '))
  if (texto.includes(termino.value)) return true
  const palabras = texto.split(/[^a-z0-9]+/).filter(Boolean)
  return termino.value
    .split(/[^a-z0-9]+/)
    .filter(Boolean)
    .every((buscada) => {
      if (texto.includes(buscada)) return true
      const margen = buscada.length >= 7 ? 2 : buscada.length >= 4 ? 1 : 0
      return margen > 0 && palabras.some((p) => Math.abs(p.length - buscada.length) <= margen && distancia(p, buscada) <= margen)
    })
}

const filtrados = computed(() =>
  videos.filter((v) => {
    if (categoriaActiva.value !== 'todos' && v.categoria !== categoriaActiva.value) return false
    if (plataformaActiva.value !== 'todas' && v.plataforma !== plataformaActiva.value) return false
    return coincide([v.titulo, v.autor, v.usuario, v.descripcion, v.plataforma, catById[v.categoria]?.nombre, ...(v.herramientas || [])])
  }),
)

// Grupos del pipeline: solo las categorías que tienen videos en la vista actual.
const columnas = computed(() =>
  categorias
    .map((c) => ({ ...c, items: filtrados.value.filter((v) => v.categoria === c.id) }))
    .filter((g) => g.items.length > 0),
)

// Herramientas de Claude Code: separadas por tipo (skills, plugins, MCP) y dentro de cada tipo por lo que hacen.
const herramientaById = Object.fromEntries(herramientas.map((h) => [h.id, h]))
const categoriasHerramientas = [
  { id: 'video', nombre: 'Video' },
  { id: 'imagenes', nombre: 'Imágenes' },
  { id: 'diseno', nombre: 'Diseño' },
  { id: 'programacion', nombre: 'Programación' },
  { id: 'memoria', nombre: 'Memoria' },
  { id: 'datos', nombre: 'Datos' },
  { id: 'seguridad', nombre: 'Seguridad' },
  { id: 'productividad', nombre: 'Productividad' },
]
// La búsqueda de arriba filtra todas las secciones (coincide, definido arriba).
const herramientasFiltradas = computed(() =>
  herramientas.filter((h) => coincide([h.nombre, h.autor, h.descripcion, h.tipo, h.categoria, h.ejemplo_uso, ...(h.tags || [])])),
)
const gruposHerramientas = computed(() =>
  [
    { id: 'skill', nombre: 'Skills', items: herramientasFiltradas.value.filter((h) => h.tipo === 'skill') },
    { id: 'plugin', nombre: 'Plugins', items: herramientasFiltradas.value.filter((h) => h.tipo === 'plugin') },
    { id: 'mcp', nombre: 'Servidores MCP', items: herramientasFiltradas.value.filter((h) => h.tipo === 'mcp') },
  ]
    .map((g) => ({
      ...g,
      subgrupos: [
        ...categoriasHerramientas.map((c) => ({ ...c, items: g.items.filter((h) => h.categoria === c.id) })),
        { id: 'sin-clasificar', nombre: 'Sin clasificar', items: g.items.filter((h) => !h.categoria) },
      ].filter((s) => s.items.length > 0),
    }))
    .filter((g) => g.subgrupos.length > 0),
)
const nombreHerramienta = (id) => herramientaById[id]?.nombre ?? id
// Tocar un tag busca por ese tag en Skills y plugins.
const buscarTag = (tag) => { busqueda.value = tag; seccionActiva.value = 'herramientas' }
const tipoHerramienta = (tipo) => (tipo === 'skill' ? 'Skill' : tipo === 'plugin' ? 'Plugin' : 'MCP')

// ComfyUI: workflows gratis y dónde bajarlos, separados por tipo.
const comfyuiFiltrados = computed(() =>
  comfyui.filter((c) => coincide([c.nombre, c.autor, c.descripcion, c.modelos, c.nodos, c.logra, c.tipo])),
)
const gruposComfyui = computed(() =>
  [
    { id: 'mcp', nombre: 'MCP y workflows', items: comfyuiFiltrados.value.filter((c) => c.tipo === 'mcp') },
    { id: 'sitio', nombre: 'Sitios con workflows gratis', items: comfyuiFiltrados.value.filter((c) => c.tipo === 'sitio') },
    { id: 'workflow', nombre: 'Workflows destacados', items: comfyuiFiltrados.value.filter((c) => c.tipo === 'workflow') },
  ].filter((g) => g.items.length > 0),
)

// Cursos de AI filtrados por la misma búsqueda.
const cursosFiltrados = computed(() =>
  cursosAi.filter((c) => coincide([c.nombre, c.autor, c.descripcion, c.idioma, c.duracion, c.modulos])),
)
const tipoComfyui = (tipo) => (tipo === 'mcp' ? 'MCP' : tipo === 'sitio' ? 'Sitio' : 'Workflow')

// Prompts guardados por Wil, filtrados por la misma búsqueda.
const promptsFiltrados = computed(() =>
  prompts.filter((p) => coincide([p.nombre, p.autor, p.descripcion, p.categoria, p.uso, p.prompt, ...(p.pasos || [])])),
)
const promptCopiado = ref('')
async function copiarPrompt(p) {
  try { await navigator.clipboard.writeText(p.prompt); promptCopiado.value = p.id } catch { promptCopiado.value = '' }
}
const enlaceComfyui = (tipo) => (tipo === 'workflow' ? 'Ver el workflow' : 'Ir al sitio')

const publicados = computed(() => videos.filter((v) => v.estado === 'publicado').length)
const pendientes = total - publicados.value
const porcentajePublicado = computed(() => (total ? Math.round((publicados.value / total) * 100) : 0))

const estadoDe = (v) => estados.find((e) => e.id === v.estado)

const mensajeVacio = computed(() => {
  if (filtrados.value.length > 0) return ''
  if (termino.value) {
    return 'Sin resultados para esa búsqueda. Prueba con el título, el autor o la herramienta que usa el video, como “After Effects”.'
  }
  if (catActiva.value) return `Todavía no hay videos en ${catActiva.value.nombre}.`
  if (plataformaActiva.value !== 'todas') return `Todavía no hay videos de ${plataformaActiva.value}.`
  return 'Todavía no hay videos aquí.'
})

// Datos para la vista de detalle.
const infoDetalle = computed(() => {
  if (!detalle.value) return null
  return {
    video: detalle.value,
    categoria: catById[detalle.value.categoria] ?? null,
    estado: estadoDe(detalle.value) ?? null,
  }
})

function abrirDetalle(video) {
  detalle.value = video
}

// Tocar la misma categoría otra vez quita el filtro. "Todas" quita también el de plataforma.
function setCat(id) {
  categoriaActiva.value = categoriaActiva.value === id ? 'todos' : id
  if (id === 'todos') plataformaActiva.value = 'todas'
}

// Tocar la misma plataforma otra vez quita el filtro.
function setPlataforma(nombre) {
  plataformaActiva.value = plataformaActiva.value === nombre ? 'todas' : nombre
}
</script>

<template>
  <div class="vt-shell">
    <AppSidebar
      :categorias="categoriasConDatos"
      :activa="categoriaActiva"
      :plataforma-activa="plataformaActiva"
      :total="total"
      @seleccionar="setCat"
      @seleccionar-plataforma="setPlataforma"
    />

    <main class="vt-main">
      <div class="vt-topbar">
        <span class="vt-top-title" aria-hidden="true">Tu videoteca</span>
        <form class="vt-search" role="search" @submit.prevent>
          <i class="ti ti-search" aria-hidden="true"></i>
          <input
            v-model="busqueda"
            type="search"
            placeholder="Busca por título, autor o tema…"
            aria-label="Buscar en la videoteca"
          />
        </form>
        <select v-model="categoriaActiva" class="vt-select" aria-label="Filtrar por categoría">
          <option value="todos">Todas las categorías</option>
          <option v-for="c in categorias" :key="c.id" :value="c.id">{{ c.nombre }}</option>
        </select>
        <span class="vt-me" aria-hidden="true">W</span>
      </div>

      <header class="vt-hero">
        <div class="vt-hero-text">
          <h1 class="vt-title">Tu videoteca</h1>
          <p class="vt-sub">
            {{ publicados }} {{ publicados === 1 ? 'video publicado' : 'videos publicados' }} de {{ total }} ·
            {{ pendientes }} {{ pendientes === 1 ? 'pendiente' : 'pendientes' }}
          </p>
          <div class="vt-progress vt-progress-big" aria-hidden="true">
            <span :style="{ width: porcentajePublicado + '%' }"></span>
          </div>
        </div>
      </header>

      <nav id="vt-secciones" class="vt-secciones" aria-label="Secciones de la videoteca">
        <div class="vt-tabs" role="tablist" aria-label="Elegir sección">
          <button type="button" class="vt-tab" role="tab" :aria-selected="seccionActiva === 'videos' ? 'true' : 'false'" @click="setSeccion('videos')">Videos <small>{{ termino ? filtrados.length : total }}</small></button>
          <button type="button" class="vt-tab" role="tab" :aria-selected="seccionActiva === 'herramientas' ? 'true' : 'false'" @click="setSeccion('herramientas')">Skills y plugins <small>{{ termino ? herramientasFiltradas.length : herramientas.length }}</small></button>
          <button type="button" class="vt-tab" role="tab" :aria-selected="seccionActiva === 'certificacion' ? 'true' : 'false'" @click="setSeccion('certificacion')">Certificación MCP</button>
          <button type="button" class="vt-tab" role="tab" :aria-selected="seccionActiva === 'cursos' ? 'true' : 'false'" @click="setSeccion('cursos')">Cursos de AI <small>{{ termino ? cursosFiltrados.length : cursosAi.length }}</small></button>
          <button type="button" class="vt-tab" role="tab" :aria-selected="seccionActiva === 'comfyui' ? 'true' : 'false'" @click="setSeccion('comfyui')">ComfyUI <small>{{ termino ? comfyuiFiltrados.length : comfyui.length }}</small></button>
          <button type="button" class="vt-tab" role="tab" :aria-selected="seccionActiva === 'prompts' ? 'true' : 'false'" @click="setSeccion('prompts')">Prompts <small>{{ termino ? promptsFiltrados.length : prompts.length }}</small></button>
        </div>
      </nav>

      <div v-show="seccionActiva === 'videos'">
      <section id="categorias" class="vt-section" aria-labelledby="cats-title">
        <div class="vt-sec-head">
          <h2 id="cats-title" class="vt-sec-title">Categorías</h2>
        </div>
        <Carrusel label="Categorías">
          <button
            type="button"
            class="vt-catchip"
            :aria-pressed="categoriaActiva === 'todos' ? 'true' : 'false'"
            @click="setCat('todos')"
          >Todas <small>{{ total }}</small></button>
          <button
            v-for="c in categoriasConDatos"
            :key="c.id"
            type="button"
            class="vt-catchip"
            :aria-pressed="categoriaActiva === c.id ? 'true' : 'false'"
            @click="setCat(c.id)"
          >
            <span class="vt-tree-dot" :style="{ background: c.color }" aria-hidden="true"></span>
            {{ c.nombre }} <small>{{ c.n }}</small>
          </button>
        </Carrusel>
      </section>

      <section id="pipeline" class="vt-section" aria-labelledby="pipeline-title">
        <div class="vt-sec-head">
          <div>
            <h2 id="pipeline-title" class="vt-sec-title">Pipeline de videos</h2>
            <p class="vt-result-line" aria-live="polite">
              Mostrando <b>{{ filtrados.length }} de {{ total }}</b>
              {{ total === 1 ? 'video' : 'videos' }}
              <template v-if="catActiva"> en <b>{{ catActiva.nombre }}</b></template>
              <template v-if="plataformaActiva !== 'todas'"> · <b>{{ plataformaActiva }}</b></template>
              <template v-if="termino"> para “{{ busqueda.trim() }}”</template>
            </p>
          </div>
        </div>
        <p v-if="mensajeVacio" class="vt-empty-banner" role="status">{{ mensajeVacio }}</p>

        <div class="vt-groups">
          <div v-for="col in columnas" :key="col.id" class="vt-group">
            <div class="vt-col-head">
              <span class="vt-dot" :style="{ background: col.color }" aria-hidden="true"></span>
              <b>{{ col.nombre }}</b>
              <span class="vt-col-count">{{ col.items.length }}</span>
            </div>
            <PipelineCard v-for="v in col.items" :key="v.url" :video="v" :categoria="catById[v.categoria]" :estado="estadoDe(v)" @abrir="abrirDetalle" />
          </div>
        </div>
      </section>
      </div>

      <section v-show="seccionActiva === 'herramientas'" id="herramientas" class="vt-section" aria-labelledby="tools-title">
        <div class="vt-sec-head">
          <div>
            <h2 id="tools-title" class="vt-sec-title">Skills y plugins de Claude Code</h2>
            <p class="vt-result-line">Herramientas descubiertas en GitHub, separadas por tipo y por lo que hacen: video, imágenes, diseño, programación y más. Si una está ligada a otra, lo ves debajo de su tarjeta. Los tags de color dicen en qué agente corre cada una: verde corre completo, amarillo parcial, rojo no corre. Debajo de cada tarjeta van sus tags de búsqueda según lo que hace: toca uno o escríbelo en el buscador (ej. «edicion de video», «seguridad», «opencode»).</p>
          </div>
        </div>
        <div class="vt-groups">
          <div v-for="grupo in gruposHerramientas" :key="grupo.id" class="vt-group">
            <div class="vt-col-head">
              <b>{{ grupo.nombre }}</b>
              <span class="vt-col-count">{{ grupo.items.length }}</span>
            </div>
            <template v-for="sub in grupo.subgrupos" :key="sub.id">
              <div class="vt-sub-head">
                <b>{{ sub.nombre }}</b>
                <span class="vt-col-count">{{ sub.items.length }}</span>
              </div>
              <article v-for="h in sub.items" :key="h.id" class="vt-tool">
              <div class="vt-tool-top">
                <b>{{ h.nombre }}</b>
                <span class="vt-tool-badge" :class="'vt-tool-badge--' + h.tipo">{{ tipoHerramienta(h.tipo) }}</span>
                <span class="vt-tool-stars">★ {{ h.estrellas.toLocaleString('en-US') }}</span>
              </div>
              <p class="vt-tool-desc">{{ h.descripcion }}</p>
              <p v-if="h.tags?.length" class="vt-tags">
                <button v-for="tag in h.tags" :key="tag" type="button" class="vt-tag-chip" @click="buscarTag(tag)">#{{ tag }}</button>
              </p>
              <p v-if="h.compatibilidad" class="vt-compat">
                <span :class="['vt-tag', 'vt-tag--' + h.compatibilidad.claude]">Claude Code</span>
                <span :class="['vt-tag', 'vt-tag--' + h.compatibilidad.opencode]">OpenCode</span>
                <span :class="['vt-tag', 'vt-tag--' + h.compatibilidad.hermes]">Hermes</span>
              </p>
              <p class="vt-tool-meta">por {{ h.autor }} · agregada {{ h.agregado }}</p>
              <pre class="vt-tool-code"><code>{{ h.instalacion }}</code></pre>
              <p class="vt-tool-ejemplo"><b>Para usarla:</b> {{ h.ejemplo_uso }}</p>
              <p v-if="h.relacionada_con && h.relacionada_con.length" class="vt-tool-links">
                <b>Ligada a:</b> {{ h.relacionada_con.map(nombreHerramienta).join(', ') }}
              </p>
              <a class="vt-btn vt-btn-line vt-tool-link" :href="h.url" target="_blank" rel="noopener">Ver en GitHub <i class="ti ti-arrow-up-right" aria-hidden="true"></i></a>
            </article>
            </template>
          </div>
        </div>
      </section>

      <section v-show="seccionActiva === 'certificacion'" id="certificacion-mcp" class="vt-section" aria-labelledby="cert-title">
        <div class="vt-sec-head">
          <div>
            <h2 id="cert-title" class="vt-sec-title">{{ certificacionMcp.titulo }}</h2>
            <p class="vt-result-line">{{ certificacionMcp.subtitulo }}</p>
          </div>
        </div>

        <div class="vt-sec-head">
          <h3 class="vt-cert-h">{{ certificacionMcp.ruta.titulo }}</h3>
        </div>
        <ol class="vt-steps">
          <li v-for="(paso, i) in certificacionMcp.ruta.pasos" :key="i">
            <span class="n">{{ i + 1 }}</span>
            <div><b>{{ paso.titulo }}</b><span>{{ paso.texto }}</span></div>
          </li>
        </ol>

        <div class="vt-groups">
          <div class="vt-group">
            <div class="vt-col-head">
              <b>Credenciales</b>
              <span class="vt-col-count">{{ certificacionMcp.credenciales.length }}</span>
            </div>
            <article v-for="c in certificacionMcp.credenciales" :key="c.id" class="vt-tool">
              <div class="vt-tool-top">
                <b>{{ c.nombre }}</b>
                <span class="vt-tool-badge">{{ c.badge }}</span>
              </div>
              <p class="vt-tool-desc">{{ c.subtitulo }}</p>
              <p class="vt-tool-desc">{{ c.descripcion }}</p>
              <p v-if="c.datos && c.datos.length" class="vt-tool-meta">{{ c.datos.join(' · ') }}</p>
              <ul v-if="c.puntos && c.puntos.length" class="vt-cert-points">
                <li v-for="p in c.puntos" :key="p">{{ p }}</li>
              </ul>
              <p v-if="c.nota" class="vt-tool-ejemplo"><b>Nota:</b> {{ c.nota }}</p>
              <a v-if="c.url" class="vt-btn vt-btn-line vt-tool-link" :href="c.url" target="_blank" rel="noopener">{{ c.enlace_texto }} <i class="ti ti-arrow-up-right" aria-hidden="true"></i></a>
            </article>
          </div>
        </div>

        <div class="vt-alert">
          <b>{{ certificacionMcp.alerta_temario.titulo }}</b>
          <p>{{ certificacionMcp.alerta_temario.texto }}</p>
          <dl class="vt-dl">
            <div v-for="peso in certificacionMcp.alerta_temario.pesos" :key="peso.dominio">
              <dt>{{ peso.dominio }}</dt>
              <dd>{{ peso.nuevo }} <small>(antes {{ peso.anterior }})</small></dd>
            </div>
          </dl>
          <p><b>Se eliminan:</b> {{ certificacionMcp.alerta_temario.eliminados.join(', ') }}</p>
          <p><b>Se agregan:</b> {{ certificacionMcp.alerta_temario.agregados.join(', ') }}</p>
          <p>{{ certificacionMcp.alerta_temario.nota }}</p>
        </div>

        <div class="vt-groups">
          <div class="vt-group">
            <div class="vt-col-head">
              <b>{{ certificacionMcp.crear_server.titulo }}</b>
            </div>
            <article class="vt-tool">
              <p class="vt-tool-desc">{{ certificacionMcp.crear_server.texto }}</p>
              <pre class="vt-tool-code"><code>{{ certificacionMcp.crear_server.comando }}</code></pre>
              <ul class="vt-cert-points">
                <li v-for="p in certificacionMcp.crear_server.puntos" :key="p">{{ p }}</li>
              </ul>
            </article>
          </div>
        </div>

        <div class="vt-alert">
          <b>{{ certificacionMcp.advertencia.titulo }}</b>
          <p>{{ certificacionMcp.advertencia.texto }}</p>
          <ul class="vt-cert-points">
            <li v-for="p in certificacionMcp.advertencia.puntos" :key="p">{{ p }}</li>
          </ul>
        </div>

        <div class="vt-sec-head">
          <h3 class="vt-cert-h">{{ certificacionMcp.material.titulo }}</h3>
        </div>
        <div class="vt-cert-links">
          <a v-for="e in certificacionMcp.material.enlaces" :key="e.url" class="vt-btn vt-btn-line" :href="e.url" target="_blank" rel="noopener">{{ e.nombre }} <i class="ti ti-arrow-up-right" aria-hidden="true"></i></a>
        </div>

        <div class="vt-sec-head">
          <h3 class="vt-cert-h">{{ certificacionMcp.negocio.titulo }}</h3>
        </div>
        <p class="vt-cert-note">{{ certificacionMcp.negocio.texto }}</p>

        <div class="vt-sec-head">
          <h3 class="vt-cert-h">{{ certificacionMcp.arranque.titulo }}</h3>
        </div>
        <ol class="vt-steps vt-flow">
          <li v-for="(paso, i) in certificacionMcp.arranque.pasos" :key="i">
            <span class="n">{{ i + 1 }}</span>
            <div><b>{{ paso.titulo }}</b><span>{{ paso.texto }}</span></div>
          </li>
        </ol>
      </section>

      <section v-show="seccionActiva === 'cursos'" id="cursos-ai" class="vt-section" aria-labelledby="cursos-title">
        <div class="vt-sec-head">
          <div>
            <h2 id="cursos-title" class="vt-sec-title">Cursos de AI</h2>
            <p class="vt-result-line">Cursos gratis para aprender ingeniería de AI construyendo, no solo leyendo.</p>
          </div>
        </div>
        <div class="vt-groups">
          <div class="vt-group">
            <div class="vt-col-head">
              <b>Cursos</b>
              <span class="vt-col-count">{{ cursosAi.length }}</span>
            </div>
            <article v-for="c in cursosFiltrados" :key="c.id" class="vt-tool">
              <div class="vt-tool-top">
                <b>{{ c.nombre }}</b>
                <span class="vt-tool-badge">Curso</span>
                <span v-if="c.estrellas" class="vt-tool-stars">★ {{ c.estrellas.toLocaleString('en-US') }}</span>
              </div>
              <p class="vt-tool-desc">{{ c.descripcion }}</p>
              <p class="vt-tool-meta">por {{ c.autor }} · {{ c.duracion }} · {{ c.modulos }} · {{ c.idioma }} · agregado {{ c.agregado }}</p>
              <pre class="vt-tool-code"><code>{{ c.instalacion }}</code></pre>
              <p class="vt-tool-ejemplo"><b>Para empezar:</b> {{ c.ejemplo_uso }}</p>
              <a class="vt-btn vt-btn-line vt-tool-link" :href="c.url" target="_blank" rel="noopener">Ver el curso <i class="ti ti-arrow-up-right" aria-hidden="true"></i></a>
            </article>
          </div>
        </div>
      </section>

      <section v-show="seccionActiva === 'comfyui'" id="comfyui" class="vt-section" aria-labelledby="comfyui-title">
        <div class="vt-sec-head">
          <div>
            <h2 id="comfyui-title" class="vt-sec-title">ComfyUI</h2>
            <p class="vt-result-line">Workflows gratis de ComfyUI y dónde bajarlos: qué modelos y nodos usa cada uno para correrlo y qué puedes lograr con él.</p>
          </div>
        </div>
        <div class="vt-groups">
          <div v-for="grupo in gruposComfyui" :key="grupo.id" class="vt-group">
            <div class="vt-col-head">
              <b>{{ grupo.nombre }}</b>
              <span class="vt-col-count">{{ grupo.items.length }}</span>
            </div>
            <article v-for="c in grupo.items" :key="c.id" class="vt-tool">
              <div class="vt-tool-top">
                <b>{{ c.nombre }}</b>
                <span class="vt-tool-badge">{{ tipoComfyui(c.tipo) }}</span>
              </div>
              <p class="vt-tool-desc">{{ c.descripcion }}</p>
              <p class="vt-tool-meta">por {{ c.autor }} · agregado {{ c.agregado }}</p>
              <p class="vt-tool-ejemplo"><b>Modelos que usa:</b> {{ c.modelos }}</p>
              <p class="vt-tool-ejemplo"><b>Nodos que necesita:</b> {{ c.nodos }}</p>
              <p class="vt-tool-ejemplo"><b>Qué logras:</b> {{ c.logra }}</p>
              <a class="vt-btn vt-btn-line vt-tool-link" :href="c.url" target="_blank" rel="noopener">{{ enlaceComfyui(c.tipo) }} <i class="ti ti-arrow-up-right" aria-hidden="true"></i></a>
            </article>
          </div>
        </div>
      </section>

      <section v-show="seccionActiva === 'prompts'" id="prompts" class="vt-section" aria-labelledby="prompts-title">
        <div class="vt-sec-head">
          <div>
            <h2 id="prompts-title" class="vt-sec-title">Prompts</h2>
            <p class="vt-result-line">Prompts y series de prompts guardados para reutilizar, con el enlace a la fuente para copiarlos.</p>
          </div>
        </div>
        <div class="vt-groups">
          <div class="vt-group">
            <div class="vt-col-head">
              <b>Prompts guardados</b>
              <span class="vt-col-count">{{ promptsFiltrados.length }}</span>
            </div>
            <article v-for="p in promptsFiltrados" :key="p.id" class="vt-tool">
              <div class="vt-tool-top">
                <b>{{ p.nombre }}</b>
                <span class="vt-tool-badge">{{ p.categoria }}</span>
              </div>
              <p class="vt-tool-desc">{{ p.descripcion }}</p>
              <p class="vt-tool-meta">por {{ p.autor }} · agregado {{ p.agregado }}</p>
              <ol v-if="p.pasos?.length" class="vt-prompt-pasos">
                <li v-for="paso in p.pasos" :key="paso">{{ paso }}</li>
              </ol>
              <p class="vt-tool-ejemplo"><b>Cómo usarlo:</b> {{ p.uso }}</p>
              <details v-if="p.prompt" class="vt-prompt-texto">
                <summary>Ver el prompt para copiar</summary>
                <button type="button" class="vt-tag-chip" @click="copiarPrompt(p)">{{ promptCopiado === p.id ? 'Copiado' : 'Copiar prompt' }}</button>
                <pre>{{ p.prompt }}</pre>
              </details>
              <p v-if="p.fuentes?.length" class="vt-tool-meta">Fuentes: <span v-for="(f, i) in p.fuentes" :key="f.url"><a :href="f.url" target="_blank" rel="noopener">{{ f.nombre }}</a><span v-if="i < p.fuentes.length - 1"> · </span></span></p>
              <a class="vt-btn vt-btn-line vt-tool-link" :href="p.url" target="_blank" rel="noopener">Ver la fuente <i class="ti ti-arrow-up-right" aria-hidden="true"></i></a>
            </article>
          </div>
        </div>
      </section>

      <section id="como-crece" class="vt-section" aria-labelledby="how-title">
        <div class="vt-sec-head">
          <h2 class="vt-sec-title" id="how-title">Así crece esta página</h2>
          <p>Tú no editas nada. Solo mandas links; la clasificación, la descripción y la publicación van por Muse.</p>
        </div>
        <div>
          <ol class="vt-steps vt-flow">
            <li>
              <span class="n">1</span>
              <div><b>Tú pasas el link</b><span>De Instagram, YouTube, TikTok o Facebook — de uno en uno o varios juntos, por el chat.</span></div>
            </li>
            <li>
              <span class="n">2</span>
              <div><b>Muse lo ve y lo clasifica</b><span>Lo ubica en su categoría y escribe la descripción breve: de qué trata, quién lo hizo y qué herramientas usa.</span></div>
            </li>
            <li>
              <span class="n">3</span>
              <div><b>Se publica aquí</b><span>La página se actualiza con la tarjeta nueva y queda accesible desde cualquier teléfono o computadora.</span></div>
            </li>
          </ol>
        </div>
      </section>

      <footer class="vt-footer">
        <div class="vt-foot">
          <span><b>Videoteca de Wil</b> · Hecha con <a href="https://github.com/tabler/tabler" target="_blank" rel="noopener">Tabler</a> y <a href="https://vuejs.org" target="_blank" rel="noopener">Vue</a></span>
          <span>{{ total }} {{ total === 1 ? 'video' : 'videos' }} · Última actualización: {{ fechaActualizacion }} · Publicada en Cloudflare Pages</span>
        </div>
      </footer>
    </main>

    <aside class="vt-side-r" aria-label="Calendario">
      <CalendarPanel />
    </aside>

    <VideoDetalle :info="infoDetalle" @cerrar="detalle = null" />
  </div>
</template>
