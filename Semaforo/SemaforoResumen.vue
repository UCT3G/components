<template>
  <section class="semaforo" :class="{ 'semaforo--compacto': compacto }" :aria-label="etiqueta">
    <div v-for="grupo in grupos" :key="grupo.id" class="indicador" :class="grupo.estilo" :title="grupo.criterio">
      <span class="indicador-icono" aria-hidden="true"><img :src="grupo.icono || iconosResumen[grupo.id] || iconoResumen" alt=""></span>
      <div class="indicador-datos">
        <span>{{ grupo.titulo }}</span>
        <strong>{{ resumen?.[grupo.id] ?? '—' }}</strong>
      </div>
    </div>
  </section>
</template>

<script setup>
import iconoResumen from '@/assets/images/icons/recurso-imagen.svg';
import iconoUsuarios from '@/assets/images/iconos_ats/RECLUTAMIENTO/usuarios.svg';
import iconoCompleto from '@/assets/images/iconos_ats/RECLUTAMIENTO/usuario_completo.svg';
import iconoPendiente from '@/assets/images/iconos_ats/RECLUTAMIENTO/usuario_precaucion.svg';
import iconoAtencion from '@/assets/images/iconos_ats/RECLUTAMIENTO/usuario_error.svg';

const iconosResumen = {
  total: iconoUsuarios,
  verde: iconoCompleto,
  amarillo: iconoPendiente,
  rojo: iconoAtencion,
};

// Los ids de los grupos corresponden a las claves del objeto resumen.
defineProps({
  resumen: { type: Object, default: null },
  etiqueta: { type: String, default: 'Resumen de usuarios' },
  compacto: { type: Boolean, default: true },
  grupos: {
    type: Array,
    default: () => [
      { id: 'total', titulo: 'Total de usuarios', estilo: 'total' },
      { id: 'verde', titulo: 'Perfiles completos', estilo: 'aprobado', criterio: 'Aprobados sin diferencias en datos comparables' },
      { id: 'amarillo', titulo: 'Perfiles pendientes', estilo: 'pendiente', criterio: 'Pendientes de aprobación, con diferencias o con datos insuficientes' },
      { id: 'rojo', titulo: 'Requieren atención', estilo: 'alerta', criterio: 'Rechazados o con inconsistencias entre documentos' },
    ],
  },
});
</script>

<style scoped>
.semaforo {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, var(--semaforo-ancho, 220px)), 1fr));
  align-items: stretch;
  gap: var(--semaforo-gap, 10px);
  min-width: 0;
  margin: 0;
}
.indicador {
  display: flex;
  align-items: center;
  min-width: 0;
  box-sizing: border-box;
  gap: 12px;
  padding: 14px;
  border: 1px solid var(--indicador-borde);
  border-radius: 10px;
  background: var(--indicador-fondo);
  color: var(--black, #111);
  text-align: left;
}
.indicador-icono {
  display: grid;
  place-items: center;
  flex: 0 0 40px;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  /*background: var(--highlighter);*/
}
.indicador-icono img { width: 70%; height: 70%; object-fit: contain; }
.indicador-datos {
  display: grid;
  min-width: 0;
  gap: 4px;
  font-size: .85rem;
  font-weight: 700;
  line-height: 1.3;
  overflow-wrap: anywhere;
}
.indicador strong { font-size: 1.75rem; line-height: 1.1; font-variant-numeric: tabular-nums; }
.semaforo--compacto {
  --semaforo-ancho: 190px;
}
.semaforo--compacto .indicador 
{ padding: 15px 12px; 
  gap: 50px; 
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
  border-radius: 15px;
}
.semaforo--compacto .indicador-icono { flex-basis: 52px; width: 52px; height: 52px; }
.semaforo--compacto .indicador-datos { font-size: 1.1rem; gap: 2px; }
.semaforo--compacto .indicador strong { font-size: 1.4rem; text-align: center; }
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


</style>
