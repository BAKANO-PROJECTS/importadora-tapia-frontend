<script setup lang="ts">
import { ref, computed, watch, nextTick } from 'vue'
import BaseSpinner from '@/components/ui/BaseSpinner.vue'
import FotoOrdenPedido from '../pedidos/FotoOrdenPedido.vue'
import { usePedidosStore } from '@/stores/pedidos'
import { cantidadTexto, sacosDe } from '@/utils/sacos'
import { avanceEntregas } from './entregas'
import type { Pedido } from '@/types/erp'
import type { ApiError } from '@/types'

/**
 * Bodega marca la salida del pedido: la hora la pone el sistema; fotos y nota opcionales.
 * Si el cliente recibe por partes, bodega pone cuánto sale ahora de cada producto;
 * cuando sale lo último, el pedido queda despachado.
 */
const props = defineProps<{ pedido: Pedido | null; corregir: boolean }>()
const emit = defineEmits<{ close: []; corregido: [numero: string] }>()

const store = usePedidosStore()
const fotos = ref<string[]>([])
const observacion = ref('')
const subiendo = ref(false)
const guardando = ref(false)
const error = ref('')
const motivo = ref('')
const dialogo = ref<HTMLElement>()
const cerrar = () => { if (!guardando.value && !subiendo.value) emit('close') }
const salen = ref<(number | '')[]>([])

// Al corregir, cada tope es lo registrado en la última salida, incluso si fue cero.
const avance = computed(() => {
  const p = props.pedido
  if (!p) return []
  return avanceEntregas(p, props.corregir ? p.entregas?.slice(-1) : p.entregas).map(({ it, salio, falta }) => {
    const limite = props.corregir ? salio : falta
    return { it, salio, limite, maximo: it.librasPorSaco ? sacosDe(it, limite) : limite }
  })
})
/** Convertir sacos a la unidad del ERP. Conservar el valor exacto de las líneas sin cambios. */
const salenLibras = computed(() =>
  avance.value.map(({ it, limite, maximo }, i) => {
    const n = salen.value[i]
    if (typeof n !== 'number') return NaN
    if (!it.librasPorSaco) return n
    return n === maximo ? limite : Math.round(n * it.librasPorSaco * 100) / 100
  }),
)
const yaHuboEntregas = computed(() => !!props.pedido?.entregas?.length)
function lineaValida(i: number) {
  const n = salenLibras.value[i]!
  return Number.isFinite(n) && n >= 0 && n <= avance.value[i]!.limite
}
const lineasValidas = computed(() => avance.value.every((_, i) => lineaValida(i)))
const algoSale = computed(() => salenLibras.value.some((n) => n > 0))
const completa = computed(() => avance.value.every((a, i) => salenLibras.value[i] === a.limite))
const yaSalio = computed(() => !!props.pedido?.despacho?.salidaAt)
const puedeGuardar = computed(() => {
  if (guardando.value || subiendo.value) return false
  if (yaSalio.value && !props.corregir) return true
  if (!lineasValidas.value || !algoSale.value) return false
  return !props.corregir || (yaSalio.value && !completa.value && motivo.value.trim().length >= 3)
})
const horaSalida = computed(() =>
  props.pedido?.despacho?.salidaAt
    ? new Date(props.pedido.despacho.salidaAt).toLocaleString('es-EC', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' })
    : '',
)

watch(
  () => props.pedido,
  (p, _, onCleanup) => {
    if (!p) return
    fotos.value = [...(p.despacho?.fotos || [])]
    observacion.value = p.despacho?.observacion || ''
    error.value = ''
    motivo.value = ''
    salen.value = avance.value.map((a) => a.maximo)
    const origen = document.activeElement
    const fondo = document.getElementById('app')
    fondo?.setAttribute('inert', '')
    nextTick(() => dialogo.value?.focus())
    onCleanup(() => {
      fondo?.removeAttribute('inert')
      if (origen instanceof HTMLElement && origen.isConnected) origen.focus({ preventScroll: true })
    })
  },
)

async function confirmar() {
  const p = props.pedido
  if (!p || !puedeGuardar.value) return
  guardando.value = true
  error.value = ''
  try {
    const salidaAt = p.despacho?.salidaAt
    if (props.corregir) {
      if (!salidaAt) return
      await store.corregirDespacho(p._id, { salidaAt, cantidades: salenLibras.value, motivo: motivo.value.trim() })
      emit('corregido', p.numero)
    } else {
      await store.marcarDespacho(p._id, {
        fotos: fotos.value,
        observacion: observacion.value.trim() || undefined,
        ...(salidaAt ? { salidaAt } : { cantidades: salenLibras.value }),
      })
    }
    emit('close')
  } catch (err) {
    error.value = (err as ApiError)?.message || 'No se pudo guardar la salida. Vuelve a intentar.'
  } finally {
    guardando.value = false
  }
}
</script>

<template>
  <Teleport to="body">
    <transition name="modal">
      <div v-if="pedido" class="modal-backdrop" @click.self="cerrar">
        <div ref="dialogo" tabindex="-1" @keydown.esc="cerrar" class="modal" role="dialog" aria-modal="true" aria-labelledby="salida-bodega-titulo">
          <header class="modal__head">
            <div>
              <h2 id="salida-bodega-titulo">
                <i class="fa-solid fa-truck-ramp-box" aria-hidden="true"></i>
                {{ corregir ? 'Corregir última entrega' : yaSalio ? 'Fotos del despacho' : 'Marcar salida' }}
              </h2>
              <p class="modal__hint">
                {{ pedido.numero }} · {{ pedido.clienteNombre }} · {{ pedido.items.length }} producto{{ pedido.items.length === 1 ? '' : 's' }}
              </p>
            </div>
            <button type="button" class="modal__x" aria-label="Cerrar" :disabled="guardando || subiendo" @click="cerrar">
              <i class="fa-solid fa-xmark"></i>
            </button>
          </header>

          <p class="hora">
            <i class="fa-solid fa-clock" aria-hidden="true"></i>
            <span v-if="yaSalio">Salió el <b>{{ horaSalida }}</b>. Esa hora no cambia.</span>
            <span v-else>La hora de salida la marca el sistema al confirmar y no se puede editar.</span>
          </p>

          <div v-if="!yaSalio || corregir" class="field">
            <span v-if="corregir">¿Cuánto salió en la última entrega?</span>
            <span v-else>¿Cuánto sale ahora? <em class="opt">· si el cliente recibe por partes, baja la cantidad</em></span>
            <ul class="lineas">
              <li v-for="(a, i) in avance" :key="i" class="linea" :class="{ 'is-error': !lineaValida(i) }">
                <div class="linea__info">
                  <strong>{{ a.it.productoNombre }}</strong>
                  <small v-if="corregir">
                    <template v-if="a.it.bodega">{{ a.it.bodega }} · </template>Registrado {{ cantidadTexto(a.it, a.limite) }}
                    <b v-if="lineaValida(i)" class="saldo" aria-live="polite">Pendiente {{ cantidadTexto(a.it, a.limite - salenLibras[i]!) }}</b>
                  </small>
                  <small v-else>
                    Pedido {{ cantidadTexto(a.it) }}
                    <template v-if="a.salio"> · ya salieron {{ cantidadTexto(a.it, a.salio) }}</template>
                    · faltan <b>{{ cantidadTexto(a.it, a.limite) }}</b>
                    <template v-if="a.it.librasPorSaco"> · pon los sacos</template>
                  </small>
                </div>
                <label class="linea__salida">
                  <span v-if="corregir">{{ a.it.librasPorSaco ? 'Sacos' : a.it.unidad || 'Unidades' }}</span>
                  <input
                    v-model.number="salen[i]"
                    type="number"
                    inputmode="decimal"
                    min="0"
                    step="any"
                    :max="a.maximo"
                    :disabled="a.limite === 0 || guardando"
                    :aria-invalid="!lineaValida(i)"
                    class="linea__qty"
                    :aria-label="`${corregir ? 'Última entrega' : 'Salida'} de ${a.it.productoNombre} en ${a.it.librasPorSaco ? 'sacos' : a.it.unidad || 'unidades'}`"
                  />
                </label>
              </li>
            </ul>
            <small v-if="!lineasValidas" class="falta">Indica una cantidad entre 0 y {{ corregir ? 'lo registrado' : 'lo que falta' }}.</small>
            <small v-else-if="!algoSale" class="falta">Pon cuánto sale en esta entrega.</small>
            <small v-else-if="corregir && completa" class="falta">Reduce al menos una cantidad para corregir la entrega.</small>
            <small v-else-if="!completa" class="parcial">
              <i class="fa-solid fa-boxes-stacked" aria-hidden="true"></i> El saldo quedará en «Por despachar».<template v-if="corregir"> Se conservan las fotos, la nota y la facturación.</template>
            </small>
          </div>

          <label v-if="corregir" class="field motivo">
            <span>Motivo de la corrección (mínimo 3 caracteres)</span>
            <textarea v-model="motivo" class="obs" rows="2" required minlength="3" maxlength="500" :disabled="guardando" placeholder="Ej.: el cliente retiró solo una parte"></textarea>
          </label>

          <div v-if="!corregir" class="field">
            <span>Fotos del despacho <em class="opt">· opcional</em></span>
            <FotoOrdenPedido
              v-model="fotos"
              texto-foto="Tomar foto del despacho"
              titulo-recorte="Recorta la foto del despacho"
              nombre="del despacho"
              @ocupado="(v) => (subiendo = v)"
            />
          </div>

          <label v-if="!corregir" class="field">
            <span>Observación (opcional)</span>
            <textarea id="despacho-observacion" v-model="observacion" rows="2" class="obs" placeholder="Ej.: salió en el camión de la mañana"></textarea>
          </label>

          <p v-if="error" class="modal__error" role="alert">{{ error }}</p>

          <div class="modal__actions">
            <div class="modal__btns">
              <button type="button" class="modal__cancel" :disabled="guardando || subiendo" @click="cerrar">Cancelar</button>
              <button
                type="button"
                class="modal__save"
                :disabled="!puedeGuardar"
                @click="confirmar"
              >
                <BaseSpinner v-if="guardando" :size="14" light />
                {{ corregir ? 'Confirmar corrección' : yaSalio ? 'Guardar fotos' : !completa ? 'Confirmar entrega parcial' : yaHuboEntregas ? 'Confirmar última entrega' : 'Confirmar salida' }}
              </button>
            </div>
          </div>
        </div>
      </div>
    </transition>
  </Teleport>
</template>

<style lang="scss" scoped>
@use '../equipo/form-modal';

.modal:focus { outline: none; }
.modal__head {
  top: -18px;
  @media (min-width: 560px) { top: -22px; }
}
.modal__save {
  background: darken($primary, 12%);
  &:hover:not(:disabled) { background: darken($primary, 17%); }
}
.modal__x { width: 44px; height: 44px; }
.motivo { margin: 14px 0; }
.saldo { display: block; font-size: 0.8rem; }
.hora {
  display: flex; align-items: flex-start; gap: 8px; margin: 4px 0 14px; padding: 10px 12px; border-radius: 9px;
  background: var(--accent-soft); font-family: $font-secondary; font-size: 0.8rem; color: var(--text);
  i { margin-top: 2px; color: $primary; }
}
.lineas { list-style: none; display: flex; flex-direction: column; gap: 8px; margin-top: 6px; }
.linea {
  display: flex; align-items: center; gap: 10px; padding: 8px 10px; border: 1px solid var(--border); border-radius: 10px;
  font-family: $font-secondary;
  &.is-error { border-color: $alert-error; }
  &__info { flex: 1; min-width: 0;
    strong { display: block; font-size: 0.82rem; font-weight: 700; overflow-wrap: anywhere; }
    small { font-size: 0.75rem; color: var(--text-soft); b { color: var(--text); } } }
  &__salida { display: flex; flex-direction: column; gap: 4px; width: 92px; font-size: 0.75rem; text-align: right; }
  &__qty { width: 100%; min-height: 44px; padding: 6px 8px; border: 1px solid var(--border-strong); border-radius: 8px;
    font-family: $font-secondary; font-size: 1rem; font-weight: 700; text-align: right; color: var(--text); background: var(--surface);
    &:focus { outline: none; border-color: $primary; box-shadow: 0 0 0 3px rgba($primary, 0.12); }
    &:disabled { opacity: 0.5; } }
}
.falta { display: block; margin-top: 6px; font-family: $font-secondary; font-size: 0.72rem; color: darken($alert-warning, 29%); }
.parcial { display: flex; gap: 6px; align-items: center; margin-top: 6px; padding: 8px 10px; border-radius: 9px;
  background: $alert-warning-bg; font-family: $font-secondary; font-size: 0.74rem; font-weight: 600; color: darken($alert-warning, 28%); }
.obs {
  width: 100%; padding: 10px 12px; border: 1px solid var(--border-strong); border-radius: 9px;
  font-family: $font-secondary; font-size: 1rem; color: var(--text); background: var(--surface); resize: vertical;
  &:focus { outline: none; border-color: $primary; box-shadow: 0 0 0 3px rgba($primary, 0.12); }
}
</style>
