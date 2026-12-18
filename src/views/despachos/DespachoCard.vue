<script setup lang="ts">
import { computed } from 'vue'
import BaseBadge from '@/components/ui/BaseBadge.vue'
import RetrasoAviso from './RetrasoAviso.vue'
import EntregasParciales from './EntregasParciales.vue'
import FacturacionPedido from '../pedidos/FacturacionPedido.vue'
import { avanceEntregas, esEntregaParcial } from './entregas'
import { fechaCorta } from '@/composables/useAlertasPedidos'
import { formatDate, formatQty, formatPlazo, formatMoney } from '@/utils/format'
import { sacosDe } from '@/utils/sacos'
import type { Pedido, PedidoItem } from '@/types/erp'

/** Tarjeta de un pedido para bodega: qué sale, en qué estado está y su salida. */
const props = defineProps<{ pedido: Pedido }>()
const emit = defineEmits<{ despachar: []; corregir: []; retrasar: []; rechazoCliente: [] }>()

type Tono = 'success' | 'info' | 'danger' | 'warning'

const fotosOp = computed(() => {
  if (props.pedido.fotos?.length) return props.pedido.fotos
  return props.pedido.fotoUrl ? [props.pedido.fotoUrl] : []
})
const avance = computed(() => avanceEntregas(props.pedido))
const parcial = computed(() => esEntregaParcial(props.pedido))
/** Lo que falta en la unidad que cuenta bodega (sacos si sale en saco). */
const faltanTotal = computed(() => avance.value.reduce((s, a) => s + (a.it.librasPorSaco ? sacosDe(a.it, a.falta) : a.falta), 0))
const salida = computed(() => (props.pedido.despacho?.salidaAt ? new Date(props.pedido.despacho.salidaAt) : null))

const estado = computed((): { tone: Tono; label: string } => {
  if (props.pedido.estado === 'rechazado_cliente') return { tone: 'danger', label: 'Rechazado por el cliente' }
  if (salida.value) return { tone: 'success', label: 'Despachado' }
  const r = props.pedido.retrasos?.[props.pedido.retrasos.length - 1]
  if (props.pedido.estado === 'aprobado' && parcial.value) return { tone: 'warning', label: `Entrega parcial · faltan ${formatQty(faltanTotal.value)}` }
  if (props.pedido.estado === 'aprobado' && r) return { tone: 'warning', label: `Retrasado · sale ${fechaCorta(r.nuevaFecha)}` }
  if (props.pedido.estado === 'aprobado') return { tone: 'info', label: 'Aprobado · por despachar' }
  if (props.pedido.estado === 'rechazado') return { tone: 'danger', label: 'No aprobado' }
  if (props.pedido.estado === 'anulado') return { tone: 'danger', label: 'Anulado' }
  if (props.pedido.estado === 'en_espera') return { tone: 'warning', label: 'En espera' }
  return { tone: 'warning', label: 'Pendiente de revisión' }
})

/** Precio como lo puso el asesor: por libra si el producto sale en saco. */
const precioTexto = (it: PedidoItem) =>
  it.librasPorSaco ? `${formatMoney(it.precioUnitario)} por ${(it.unidad || 'libra').toLowerCase().replace(/s$/, '')}` : `${formatMoney(it.precioUnitario)} c/u`

const hora = (d: Date) => d.toLocaleString('es-EC', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' })
const miniatura = (u: string) => u.replace('/image/upload/', '/image/upload/c_fill,w_120,h_120/')
</script>

<template>
  <article class="dc" :class="{ 'is-listo': pedido.estado === 'aprobado' && !salida }">
    <header class="dc__head">
      <div class="dc__who">
        <strong>{{ pedido.clienteNombre }}</strong>
        <small><code>{{ pedido.numero }}</code> · {{ formatDate(pedido.createdAt) }} · {{ formatPlazo(pedido.plazoCreditoDias) }} · {{ pedido.vendedorNombre }}</small>
      </div>
      <BaseBadge :tone="estado.tone">{{ estado.label }}</BaseBadge>
    </header>

    <ul class="dc__items">
      <li v-for="(it, i) in pedido.items" :key="i">
        <!-- Producto en saco: bodega cuenta sacos; las libras van de referencia. -->
        <span class="dc__qty">
          {{ formatQty(it.librasPorSaco ? sacosDe(it, it.cantidad) : it.cantidad) }}
          <small v-if="pedido.entregas?.length" class="dc__avance">salió {{ formatQty(it.librasPorSaco ? sacosDe(it, avance[i]!.salio) : avance[i]!.salio) }}</small>
        </span>
        <span class="dc__uni">{{ it.librasPorSaco ? 'Sacos' : it.unidad }}<small v-if="it.librasPorSaco" class="dc__lbs">{{ formatQty(it.cantidad) }} {{ it.unidad }}</small></span>
        <span class="dc__prod">{{ it.productoNombre }}<small v-if="it.bodega">{{ it.bodega }}</small></span>
        <span class="dc__precio">{{ formatMoney(it.subtotal) }}<small>{{ precioTexto(it) }}</small></span>
      </li>
      <li class="dc__total">
        <span>Total del pedido</span>
        <b>{{ formatMoney(pedido.total) }}</b>
      </li>
    </ul>

    <p v-if="pedido.observacion" class="dc__nota"><i class="fa-solid fa-note-sticky" aria-hidden="true"></i> {{ pedido.observacion }}</p>

    <div v-if="fotosOp.length" class="dc__fotos">
      <span>Fotos de la OP</span>
      <a v-for="(u, k) in fotosOp" :key="u" :href="u" target="_blank" rel="noopener">
        <img :src="miniatura(u)" :alt="`Foto ${k + 1} de la orden de pedido`" loading="lazy" />
      </a>
    </div>

    <p v-if="pedido.estado === 'enviado'" class="dc__aviso is-warn">
      <i class="fa-solid fa-hand" aria-hidden="true"></i> Esperando aprobación de administración. No despachar todavía.
    </p>
    <p v-else-if="pedido.estado === 'en_espera'" class="dc__aviso is-warn">
      <i class="fa-solid fa-circle-pause" aria-hidden="true"></i> En espera de administración<template v-if="pedido.motivoEspera">: {{ pedido.motivoEspera }}</template>. No despachar todavía.
    </p>
    <p v-else-if="pedido.estado === 'rechazado'" class="dc__aviso is-error">
      <i class="fa-solid fa-ban" aria-hidden="true"></i> No aprobado<template v-if="pedido.motivoRechazo">: {{ pedido.motivoRechazo }}</template>. No se despacha.
    </p>
    <p v-else-if="pedido.estado === 'rechazado_cliente'" class="dc__aviso is-error">
      <i class="fa-solid fa-person-walking-arrow-loop-left" aria-hidden="true"></i>
      El cliente no lo recibió<template v-if="pedido.rechazoCliente">: {{ pedido.rechazoCliente.motivo }}</template>.
      <template v-if="pedido.rechazoCliente?.yaHabiaSalido">La mercadería regresa a bodega.</template>
      <template v-else>No se despacha.</template>
      <template v-if="pedido.facturacion || pedido.rechazoCliente?.yaHabiaSalido"> Si ya estaba facturado, regístralo como devolución (nota de crédito) en el ERP: ahí el stock vuelve solo al inventario de la app.</template>
    </p>
    <p v-else-if="pedido.estado === 'anulado'" class="dc__aviso is-error">
      <i class="fa-solid fa-ban" aria-hidden="true"></i> Anulado<template v-if="pedido.anulacion">: {{ pedido.anulacion.motivo }}</template>. No se despacha.
    </p>

    <FacturacionPedido :pedido="pedido" />
    <EntregasParciales :pedido="pedido" />
    <RetrasoAviso :pedido="pedido" />

    <div v-if="salida" class="dc__salida">
      <p class="dc__salio">
        <i class="fa-solid fa-truck-fast" aria-hidden="true"></i>
        <span>Salió de bodega el <b>{{ hora(salida) }}</b><small>{{ pedido.despacho?.despachadoPor }}</small></span>
      </p>
      <p v-if="pedido.despacho?.observacion" class="dc__nota">{{ pedido.despacho.observacion }}</p>
      <div v-if="pedido.despacho?.fotos.length" class="dc__fotos">
        <span>Fotos del despacho</span>
        <a v-for="(u, k) in pedido.despacho.fotos" :key="u" :href="u" target="_blank" rel="noopener">
          <img :src="miniatura(u)" :alt="`Foto ${k + 1} del despacho`" loading="lazy" />
        </a>
      </div>
      <button v-if="pedido.estado === 'aprobado' && pedido.entregas?.length" type="button" class="dc__btn is-sec" @click="emit('corregir')">
        <i class="fa-solid fa-pen-to-square" aria-hidden="true"></i> Corregir última entrega
      </button>
      <button v-if="pedido.estado === 'aprobado'" type="button" class="dc__btn is-sec" @click="emit('despachar')">
        <i class="fa-solid fa-camera" aria-hidden="true"></i> Agregar o cambiar fotos
      </button>
      <button v-if="pedido.estado === 'aprobado'" type="button" class="dc__btn is-sec is-peligro" @click="emit('rechazoCliente')">
        <i class="fa-solid fa-person-walking-arrow-loop-left" aria-hidden="true"></i> El cliente no lo recibió
      </button>
    </div>
    <div v-else-if="pedido.estado === 'aprobado'" class="dc__acc">
      <button type="button" class="dc__btn" @click="emit('despachar')">
        <i class="fa-solid fa-truck-ramp-box" aria-hidden="true"></i> {{ parcial ? 'Marcar otra entrega' : 'Marcar salida' }}
      </button>
      <button type="button" class="dc__btn is-sec" @click="emit('retrasar')">
        <i class="fa-solid fa-calendar-xmark" aria-hidden="true"></i> No sale hoy · registrar retraso
      </button>
      <button type="button" class="dc__btn is-sec is-peligro" @click="emit('rechazoCliente')">
        <i class="fa-solid fa-person-walking-arrow-loop-left" aria-hidden="true"></i> El cliente no lo recibió
      </button>
    </div>
  </article>
</template>

<style lang="scss" scoped>
.dc__btn.is-sec.is-peligro { color: $alert-error; &:hover { border-color: $alert-error; background: $alert-error-bg; } }
.dc {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 14px 16px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: var(--shadow-card);
  min-width: 0;
  overflow-wrap: anywhere;

  &.is-listo { border-color: rgba($primary, 0.45); }

  &__head { display: flex; align-items: flex-start; justify-content: space-between; gap: 10px; flex-wrap: wrap; }
  &__who {
    display: flex; flex-direction: column; gap: 2px; min-width: 0;
    strong { font-size: 0.95rem; font-weight: 800; overflow-wrap: anywhere; }
    small { font-family: $font-secondary; font-size: 0.72rem; color: var(--text-faint); overflow-wrap: anywhere; }
    code { font-weight: 700; color: $primary; }
  }

  &__items { list-style: none; display: flex; flex-direction: column; border: 1px solid var(--border); border-radius: 10px; overflow: hidden; }
  &__items li {
    display: flex; align-items: baseline; gap: 8px; padding: 9px 12px; font-family: $font-secondary;
    & + li { border-top: 1px solid var(--border); }
  }
  &__qty { min-width: 42px; font-size: 1.05rem; font-weight: 800; color: var(--text); font-variant-numeric: tabular-nums; text-align: right; }
  &__uni { min-width: 52px; font-size: 0.72rem; color: var(--text-soft); }
  &__prod {
    flex: 1; min-width: 0; font-size: 0.86rem; font-weight: 600;
    small { display: block; font-size: 0.68rem; font-weight: 500; color: var(--text-faint); }
  }
  &__precio {
    margin-left: auto; text-align: right; font-size: 0.84rem; font-weight: 700; font-variant-numeric: tabular-nums; white-space: nowrap;
    small { display: block; font-size: 0.64rem; font-weight: 500; color: var(--text-faint); }
  }
  &__total {
    justify-content: space-between; background: rgba($primary, 0.06);
    span { font-size: 0.78rem; font-weight: 600; color: var(--text-soft); }
    b { font-size: 0.95rem; font-weight: 800; font-variant-numeric: tabular-nums; }
  }

  &__lbs { display: block; font-size: 0.62rem; color: var(--text-faint); white-space: nowrap; }
  &__avance { display: block; font-size: 0.64rem; font-weight: 600; color: darken($alert-warning, 25%); white-space: nowrap; }
  &__nota { display: flex; gap: 6px; overflow-wrap: anywhere; font-family: $font-secondary; font-size: 0.78rem; color: var(--text-soft); font-style: italic; }

  &__fotos {
    display: flex; align-items: center; flex-wrap: wrap; gap: 8px;
    span { flex-basis: 100%; font-family: $font-secondary; font-size: 0.7rem; font-weight: 700; color: var(--text-faint); }
    img { width: 56px; height: 56px; border-radius: 8px; object-fit: cover; border: 1px solid var(--border); background: rgba($primary-dark, 0.05); font-size: 0; color: transparent; }
  }

  &__aviso {
    display: flex; align-items: flex-start; gap: 8px; padding: 10px 12px; border-radius: 9px; font-family: $font-secondary; font-size: 0.8rem; font-weight: 600;
    &.is-warn { background: $alert-warning-bg; color: darken($alert-warning, 25%); }
    &.is-error { background: $alert-error-bg; color: darken($alert-error, 8%); }
  }

  &__salida {
    display: flex; flex-direction: column; gap: 8px; padding: 10px 12px; border-radius: 10px; background: rgba($secondary, 0.08);
    min-width: 0;
  }
  &__salio {
    display: flex; align-items: flex-start; gap: 8px; font-family: $font-secondary; font-size: 0.82rem;
    i { flex-shrink: 0; margin-top: 3px; color: darken($secondary, 10%); }
    span { flex: 1; min-width: 0; }
    small { display: block; margin-top: 2px; font-size: 0.72rem; color: var(--text-soft); overflow-wrap: anywhere; }
  }

  &__acc { display: flex; flex-direction: column; gap: 8px; @media (min-width: 560px) { flex-direction: row; > * { flex: 1 1 0; } } }

  &__btn {
    display: inline-flex; align-items: center; justify-content: center; gap: 8px; min-height: 50px; padding: 0 16px;
    border: none; border-radius: 11px; background: $primary; color: $white;
    font-family: $font-principal; font-size: 0.92rem; font-weight: 800; cursor: pointer;
    &:hover { background: darken($primary, 6%); }
    &.is-sec { min-height: 44px; background: var(--surface); color: var(--text); border: 1px solid var(--border-strong); font-size: 0.82rem; font-weight: 700;
      &:hover { border-color: $primary; color: $primary; } }
  }
}
</style>
