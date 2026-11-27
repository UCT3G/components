<template>
  <section class="semaforo" aria-label="Resumen de usuarios">
    <div v-for="grupo in grupos" :key="grupo.id" class="indicador" :class="grupo.estilo" :title="grupo.criterio">
      <span class="indicador-icono" aria-hidden="true"><img :src="iconoResumen" alt=""></span>
      <div class="indicador-datos">
        <span>{{ grupo.titulo }}</span>
        <strong>{{ resumen?.[grupo.id] ?? '—' }}</strong>
      </div>
    </div>
  </section>
</template>

<script setup>
import iconoResumen from '@/assets/images/icons/recurso-imagen.svg';

defineProps({ resumen: { type: Object, default: null } });

const grupos = [
  { id: 'total', titulo: 'Total de usuarios', estilo: 'total' },
  { id: 'verde', titulo: 'Perfiles completos', estilo: 'aprobado', criterio: 'Aprobados sin diferencias en datos comparables' },
  { id: 'amarillo', titulo: 'Perfiles pendientes', estilo: 'pendiente', criterio: 'Pendientes de aprobación, con diferencias o con datos insuficientes' },
  { id: 'rojo', titulo: 'Requieren atención', estilo: 'alerta', criterio: 'Rechazados o con inconsistencias entre documentos' },
];
</script>

<style scoped>
.semaforo {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: clamp(10px, 1.25vw, 22px);
  margin-right: clamp(0px, .8vw, 14px);
}
.indicador {
  display: flex;
  align-items: center;
  gap: clamp(10px, .8vw, 14px);
  min-width: 0;
  min-height: clamp(88px, 7.75vw, 128px);
  padding: 12px 8px;
  border: 1px solid var(--indicador-borde);
  border-radius: 16px;
  background: var(--indicador-fondo);
  color: var(--black, #111);
  text-align: left;
}
.indicador-icono {
  display: grid;
  place-items: center;
  flex: 0 0 clamp(42px, 5.2vw, 86px);
  aspect-ratio: 1;
  border-radius: 50%;
  background: var(--highlighter);
}
.indicador-icono img { width: 61%; opacity: .28; }
.indicador-datos { display: grid; gap: 6px; font-size: clamp(.95rem, 1.45vw, 1.5rem); font-weight: 700; }
.indicador strong { font-size: clamp(2rem, 3.25vw, 3.5rem); line-height: 1.04; font-variant-numeric: tabular-nums; }
.total {
  --indicador-fondo: var(--kpi-total-bg);
  --indicador-borde: var(--kpi-total-icon);
}
.aprobado {
  --indicador-fondo: var(--kpi-aprobado-bg);
  --indicador-borde: var(--kpi-aprobado-icon);
}
.pendiente {
  --indicador-fondo: var(--kpi-pendiente-bg);
  --indicador-borde: var(--kpi-pendiente-icon);
}
.alerta {
  --indicador-fondo: var(--kpi-alerta-bg);
  --indicador-borde: var(--kpi-alerta-icon);
}
@media (max-width: 900px) { .semaforo { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
@media (max-width: 360px) { .semaforo { grid-template-columns: 1fr; } }
</style>
