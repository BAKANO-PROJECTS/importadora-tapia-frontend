<script setup lang="ts">
import { onMounted, computed, ref } from 'vue'
import { useErpStore } from '@/stores/erp'
import PageHeader from '@/components/ui/PageHeader.vue'
import BaseBadge from '@/components/ui/BaseBadge.vue'
import DataTable, { type Column } from '@/components/ui/DataTable.vue'
import { formatQty } from '@/utils/format'
import { erpService } from '@/services/erp.service'
import { useUserStore } from '@/stores/user'
import AvisoAsignacion from './inventario/AvisoAsignacion.vue'
import CuposModal from './inventario/CuposModal.vue'
import ReservasModal from './inventario/ReservasModal.vue'
import SacoModal from './inventario/SacoModal.vue'
import type { AsignacionInventario, CupoProducto, InventarioItem } from '@/types/erp'

const erp = useErpStore()
const userStore = useUserStore()
const asignacion = ref<AsignacionInventario | null>(null)

// Cupos por asesor (admin: todos; vendedor: los suyos). Si falla, la tabla sigue igual.
const cupos = ref<Record<string, CupoProducto>>({})
const cupoEditando = ref<{ pro_codigo: string; pro_nombre: string } | null>(null)
async function cargarCupos() {
  try {
    cupos.value = Object.fromEntries((await erpService.getCupos()).map((c) => [c.proCodigo, c]))
  } catch {
    cupos.value = {}
  }
}
function cupoGuardado(proCodigo: string, c: CupoProducto | null) {
  const m = { ...cupos.value }
  if (c) m[proCodigo] = c
  else delete m[proCodigo]
  cupos.value = m
}
/** Texto corto del cupo: admin ve el total repartido; vendedor lo que le queda. */
function textoCupo(proCodigo: string): string | null {
  const c = cupos.value[proCodigo]
  if (!c?.cupos.length) return null
  if (userStore.isAdmin) return `Cupo ${formatQty(c.cupos.reduce((s, x) => s + x.cantidad, 0))} · ${c.cupos.length} asesor${c.cupos.length === 1 ? '' : 'es'}`
  return `Tu cupo: te quedan ${formatQty(c.cupos[0]!.queda)} de ${formatQty(c.cupos[0]!.cantidad)}`
}

onMounted(async () => {
  // Una anulación en otro dispositivo puede haber liberado existencias.
  erp.fetchInventario(true)
  if (userStore.isAdmin || userStore.isVendedor) cargarCupos()
  if (userStore.isVendedor) {
    try {
      asignacion.value = await erpService.miAsignacionInventario()
    } catch {
      asignacion.value = null
    }
  }
})

const bodega = ref('todas')

const bodegas = computed(() => {
  const set = new Set(erp.inventario.data.map((i) => i.bod_nombre))
  return [...set].sort()
})

const rows = computed(() =>
  bodega.value === 'todas'
    ? erp.inventario.data
    : erp.inventario.data.filter((i) => i.bod_nombre === bodega.value),
)

const columns: Column[] = [
  { key: 'pro_codigo', label: 'Código', width: '90px', sortable: true },
  { key: 'pro_nombre', label: 'Producto', sortable: true },
  { key: 'uni_nombre', label: 'Unidad' },
  { key: 'bod_nombre', label: 'Bodega', sortable: true },
  { key: 'disponible', label: 'Disponible', align: 'right', sortable: true },
  { key: 'solo_contado', label: 'Venta', align: 'center' },
  { key: 'cupo', label: 'Cupo', align: 'center' },
]

/** Admin: marcar/desmarcar "solo contado" (aplica a todas las bodegas del producto). */
const guardandoRegla = ref<string | null>(null)
async function toggleSoloContado(row: { pro_codigo: string; pro_nombre: string; solo_contado?: boolean }) {
  if (!userStore.isAdmin || guardandoRegla.value) return
  guardandoRegla.value = row.pro_codigo
  try {
    const r = await erpService.guardarReglaProducto(row.pro_codigo, { soloContado: !row.solo_contado, proNombre: row.pro_nombre })
    for (const i of erp.inventario.data) if (i.pro_codigo === r.proCodigo) i.solo_contado = r.soloContado
  } finally {
    guardandoRegla.value = null
  }
}

/** Admin: libras por saco del producto (se vende por libra, sale en saco). */
const sacoEditando = ref<InventarioItem | null>(null)
function sacoGuardado(proCodigo: string, libras: number | null) {
  for (const i of erp.inventario.data) if (i.pro_codigo === proCodigo) i.libras_por_saco = libras
}

const count = computed(() => (erp.inventario.fetchedAt ? rows.value.length : null))

/** Admin: qué OP apartan el stock de una fila, para marcar las ya facturadas. */
const reservasDe = ref<InventarioItem | null>(null)
/** Tras marcar una OP, el servidor recalcula lo apartado (puede seguir apartada hasta que el ERP la descuente). */
function quitarReserva() {
  reservasDe.value = null
  erp.fetchInventario(true)
}

/** Lo que se puede vender: stock del ERP menos lo apartado por pedidos que el ERP aún no descuenta. */
const libre = (row: { stock_actual: string; disponible?: number }) => String(row.disponible ?? row.stock_actual)

function exceso(row: { stock_actual: string; reservado?: number }) {
  return row.reservado && row.reservado > Number(row.stock_actual) ? row.reservado - Number(row.stock_actual) : 0
}

function stockTone(value: string): 'danger' | 'warning' | 'success' {
  const n = Number(value)
  if (n <= 0) return 'danger'
  if (n < 10) return 'warning'
  return 'success'
}

function stockLabel(value: string): string {
  const n = Number(value)
  if (n <= 0) return 'Sin stock'
  if (n < 10) return 'Bajo'
  return 'Disponible'
}
</script>

<template>
  <div>
    <AvisoAsignacion :asignacion="asignacion" />

    <PageHeader
      title="Inventario"
      subtitle="Existencias por producto y bodega"
      source="erp"
      :updated-at="erp.inventario.fetchedAt"
      :count="count"
      :refreshing="erp.inventario.loading && !!erp.inventario.fetchedAt"
      @refresh="erp.fetchInventario(true)"
    >
      <template #actions>
        <div class="chips">
          <button
            type="button"
            class="chips__chip"
            :class="{ 'is-active': bodega === 'todas' }"
            @click="bodega = 'todas'"
          >
            Todas
          </button>
          <button
            v-for="b in bodegas"
            :key="b"
            type="button"
            class="chips__chip"
            :class="{ 'is-active': bodega === b }"
            @click="bodega = b"
          >
            {{ b.replace('Bodega ', '') }}
          </button>
        </div>
      </template>
    </PageHeader>

    <DataTable
      :columns="columns"
      :rows="rows"
      :loading="erp.inventario.loading && !erp.inventario.fetchedAt"
      :error="erp.inventario.error"
      :search-keys="['pro_nombre', 'pro_codigo', 'bod_nombre']"
      search-placeholder="Buscar producto o bodega…"
      :page-size="12"
      @retry="erp.fetchInventario(true)"
    >
      <template #cell-pro_nombre="{ value }">
        <strong class="product">{{ value }}</strong>
      </template>

      <template #cell-disponible="{ row }">
        <div class="stock">
          <span class="stock__qty">{{ formatQty(libre(row)) }}</span>
          <BaseBadge :tone="stockTone(libre(row))">{{ stockLabel(libre(row)) }}</BaseBadge>
        </div>
        <small v-if="exceso(row)" class="stock__res">
          Las reservas superan el stock por {{ formatQty(exceso(row)) }} {{ row.uni_nombre }}.
        </small>
        <button v-if="row.reservado && row.reservadoPor" type="button" class="stock__res stock__res--btn" @click="reservasDe = row">
          {{ formatQty(row.stock_actual) }} en ERP · {{ formatQty(row.reservado) }} apartado · ver OP
        </button>
        <small v-else-if="row.reservado" class="stock__res">
          {{ formatQty(row.stock_actual) }} en ERP · {{ formatQty(row.reservado) }} apartado
        </small>
        <button v-else-if="row.reservadoPor" type="button" class="stock__res stock__res--btn" @click="reservasDe = row">Separar para traslado</button>
      </template>
      <template #cell-solo_contado="{ row }">
        <button
          v-if="userStore.isAdmin"
          type="button"
          class="contado-btn"
          :class="{ 'is-on': row.solo_contado }"
          :disabled="guardandoRegla === row.pro_codigo"
          :title="row.solo_contado ? 'Quitar la regla de solo contado' : 'Marcar como solo contado'"
          @click="toggleSoloContado(row)"
        >
          <i class="fa-solid" :class="row.solo_contado ? 'fa-money-bill-wave' : 'fa-handshake'"></i>
          {{ row.solo_contado ? 'Solo contado' : 'Crédito o contado' }}
        </button>
        <BaseBadge v-else :tone="row.solo_contado ? 'warning' : 'neutral'">
          {{ row.solo_contado ? 'Solo contado' : 'Crédito o contado' }}
        </BaseBadge>
        <button v-if="userStore.isAdmin" type="button" class="contado-btn saco-btn" :class="{ 'is-saco': row.libras_por_saco }" @click="sacoEditando = row">
          <i class="fa-solid fa-sack-xmark" aria-hidden="true"></i>
          {{ row.libras_por_saco ? `Saco de ${formatQty(row.libras_por_saco)} ${row.uni_nombre}` : 'Suelto · poner saco' }}
        </button>
        <span v-else-if="row.libras_por_saco" class="contado-btn saco-btn is-saco">
          <i class="fa-solid fa-sack-xmark" aria-hidden="true"></i> Saco de {{ formatQty(row.libras_por_saco) }} {{ row.uni_nombre }}
        </span>
      </template>

      <template #cell-cupo="{ row }">
        <button
          v-if="userStore.isAdmin"
          type="button"
          class="contado-btn"
          :class="{ 'is-cupo': textoCupo(row.pro_codigo) }"
          @click="cupoEditando = row"
        >
          <i class="fa-solid fa-users-line"></i>
          {{ textoCupo(row.pro_codigo) || 'Sin cupo' }}
        </button>
        <BaseBadge v-else-if="textoCupo(row.pro_codigo)" tone="warning">{{ textoCupo(row.pro_codigo) }}</BaseBadge>
      </template>

      <template #mobile-card="{ row }">
        <div class="mcard">
          <div class="mcard__head">
            <strong>{{ row.pro_nombre }}</strong>
            <BaseBadge :tone="stockTone(libre(row))">{{ stockLabel(libre(row)) }}</BaseBadge>
          </div>
          <p class="mcard__meta">
            {{ row.bod_nombre }} · {{ row.uni_nombre }} ·
            <b>{{ formatQty(libre(row)) }}</b> disponible
            <template v-if="row.reservado"> · {{ formatQty(row.stock_actual) }} en ERP, {{ formatQty(row.reservado) }} apartado</template>
          </p>
          <small v-if="exceso(row)" class="stock__res">
            Las reservas superan el stock por {{ formatQty(exceso(row)) }} {{ row.uni_nombre }}.
          </small>
          <button v-if="row.reservado && row.reservadoPor" type="button" class="stock__res stock__res--btn" @click="reservasDe = row">
            Ver qué OP lo apartan
          </button>
          <button v-else-if="row.reservadoPor" type="button" class="stock__res stock__res--btn" @click="reservasDe = row">Separar para traslado</button>
          <button
            v-if="userStore.isAdmin"
            type="button"
            class="contado-btn"
            :class="{ 'is-on': row.solo_contado }"
            :disabled="guardandoRegla === row.pro_codigo"
            @click="toggleSoloContado(row)"
          >
            <i class="fa-solid" :class="row.solo_contado ? 'fa-money-bill-wave' : 'fa-handshake'"></i>
            {{ row.solo_contado ? 'Solo contado' : 'Crédito o contado' }}
          </button>
          <span v-else-if="row.solo_contado" class="contado-btn is-on"><i class="fa-solid fa-money-bill-wave"></i> Solo contado</span>
          <button v-if="userStore.isAdmin" type="button" class="contado-btn saco-btn" :class="{ 'is-saco': row.libras_por_saco }" @click="sacoEditando = row">
            <i class="fa-solid fa-sack-xmark" aria-hidden="true"></i>
            {{ row.libras_por_saco ? `Saco de ${formatQty(row.libras_por_saco)} ${row.uni_nombre}` : 'Suelto · poner saco' }}
          </button>
          <span v-else-if="row.libras_por_saco" class="contado-btn saco-btn is-saco">
            <i class="fa-solid fa-sack-xmark" aria-hidden="true"></i> Saco de {{ formatQty(row.libras_por_saco) }} {{ row.uni_nombre }}
          </span>
          <button
            v-if="userStore.isAdmin"
            type="button"
            class="contado-btn"
            :class="{ 'is-cupo': textoCupo(row.pro_codigo) }"
            @click="cupoEditando = row"
          >
            <i class="fa-solid fa-users-line"></i>
            {{ textoCupo(row.pro_codigo) || 'Sin cupo' }}
          </button>
          <span v-else-if="textoCupo(row.pro_codigo)" class="contado-btn is-cupo"><i class="fa-solid fa-users-line"></i> {{ textoCupo(row.pro_codigo) }}</span>
        </div>
      </template>
    </DataTable>

    <ReservasModal :producto="reservasDe" @close="reservasDe = null" @facturado="quitarReserva" />
    <SacoModal :producto="sacoEditando" @close="sacoEditando = null" @guardado="sacoGuardado" />
    <CuposModal
      :producto="cupoEditando"
      :cupo="cupoEditando ? cupos[cupoEditando.pro_codigo] || null : null"
      @close="cupoEditando = null"
      @guardado="cupoGuardado"
    />
  </div>
</template>

<style lang="scss" scoped>
.contado-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  min-height: 32px;
  padding: 0 10px;
  border: 1px solid var(--border-strong);
  border-radius: 999px;
  background: var(--surface);
  font-family: $font-secondary;
  font-size: 0.7rem;
  font-weight: 700;
  color: var(--text-soft);
  cursor: pointer;
  white-space: nowrap;
  transition: border-color 0.2s ease, background 0.2s ease, color 0.2s ease;
  i { color: var(--text-faint); }
  &:hover { border-color: $primary; color: var(--text); }
  &.is-on { border-color: rgba($alert-warning, 0.7); background: $alert-warning-bg; color: darken($alert-warning, 25%); i { color: darken($alert-warning, 15%); } }
  &:disabled { opacity: 0.6; cursor: wait; }
  &.is-cupo { border-color: rgba($primary, 0.5); background: var(--accent-soft); color: $primary; i { color: $primary; } }
}
.mcard .contado-btn { margin-top: 8px; margin-right: 6px; }
.saco-btn { margin-top: 6px;
  &.is-saco { border-color: rgba($primary, 0.35); background: rgba($primary, 0.08); color: $primary; } }

.chips {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;

  &__chip {
    padding: 7px 13px;
    border: 1px solid var(--border-strong);
    border-radius: 999px;
    background: var(--surface);
    font-family: $font-secondary;
    font-size: 0.74rem;
    font-weight: 600;
    color: var(--text-soft);
    cursor: pointer;
    transition: all 0.2s ease;

    &:hover {
      border-color: $primary;
      color: $primary;
    }

    &.is-active {
      background: $primary;
      border-color: $primary;
      color: $white;
      box-shadow: 0 3px 10px rgba($primary, 0.3);
    }
  }
}

.product {
  font-weight: 600;
}

.stock {
  display: inline-flex;
  align-items: center;
  justify-content: flex-end;
  gap: 10px;

  &__qty {
    font-weight: 700;
    min-width: 46px;
  }

  &__res {
    display: block;
    margin-top: 3px;
    font-family: $font-secondary;
    font-size: 0.68rem;
    color: darken($alert-warning, 25%);
    text-align: right;
  }

  &__res--btn {
    margin-left: auto;
    padding: 4px 0;
    min-height: 32px;
    background: none;
    border: none;
    cursor: pointer;
    font-weight: 700;
    text-decoration: underline;
  }
}

.mcard {
  font-family: $font-secondary;

  &__head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;

    strong {
      font-size: 0.84rem;
      font-weight: 700;
    }
  }

  &__meta {
    margin-top: 6px;
    font-size: 0.76rem;
    color: var(--text-soft);

    b {
      color: var(--text);
    }
  }
}
</style>
