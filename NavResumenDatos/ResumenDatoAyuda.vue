<template>
  <button ref="boton" class="resumen-ayuda" type="button" :aria-label="`Como interpretar ${titulo}`" :aria-expanded="visible" :aria-describedby="visible ? tooltipId : undefined" @click.stop="alternar" @focus="enfocado = true; descartado = false" @blur="enfocado = false">
    <span aria-hidden="true">i</span>
  </button>
  <Teleport to="body">
    <div v-if="visible" :id="tooltipId" ref="panel" class="resumen-ayuda-panel" role="tooltip" :style="posicion" @mouseenter="sobrePanel = true" @mouseleave="sobrePanel = false">
      <strong>{{ titulo }}</strong>
      <p>{{ descripcion }}</p>
    </div>
  </Teleport>
</template>
<script>
import { computed, getCurrentInstance, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue';

export default {
  props: { titulo: { type: String, required: true }, descripcion: { type: String, required: true }, hover: Boolean },
  setup(props) {
    const boton = ref(null);
    const panel = ref(null);
    const fijado = ref(false);
    const enfocado = ref(false);
    const sobrePanel = ref(false);
    const descartado = ref(false);
    const visible = ref(false);
    const posicion = ref({ visibility: 'hidden' });
    const tooltipId = `resumen-ayuda-${getCurrentInstance().uid}`;
    let espera;
    const solicitado = computed(() => !descartado.value && (props.hover || fijado.value || enfocado.value || sobrePanel.value));
    const colocar = () => {
      if (!visible.value || !boton.value || !panel.value) return;
      const ancla = boton.value.getBoundingClientRect();
      const ancho = Math.min(340, window.innerWidth - 24);
      const alto = panel.value.getBoundingClientRect().height;
      const izquierda = Math.max(12, Math.min(ancla.right - ancho, window.innerWidth - ancho - 12));
      const abajo = ancla.bottom + 10;
      const arriba = Math.max(12, ancla.top - alto - 10);
      posicion.value = { width: `${ancho}px`, left: `${izquierda}px`, top: `${abajo + alto < window.innerHeight - 12 ? abajo : arriba}px` };
    };
    const cerrar = () => { fijado.value = false; sobrePanel.value = false; descartado.value = true; visible.value = false; };
    const alternar = () => {
      if (fijado.value) cerrar();
      else { descartado.value = false; fijado.value = true; }
    };
    const teclado = (evento) => { if (evento.key === 'Escape' && visible.value) cerrar(); };
    const fuera = (evento) => { if (!boton.value?.contains(evento.target) && !panel.value?.contains(evento.target)) cerrar(); };
    watch(() => props.hover, (valor) => { if (valor) descartado.value = false; });
    watch(solicitado, async (abrir) => {
      clearTimeout(espera);
      if (abrir) {
        visible.value = true;
        await nextTick(); colocar();
      } else {
        espera = setTimeout(() => { visible.value = false; }, 160);
      }
    });
    onMounted(() => {
      document.addEventListener('keydown', teclado);
      document.addEventListener('pointerdown', fuera);
      window.addEventListener('resize', colocar);
      window.addEventListener('scroll', colocar, true);
    });
    onBeforeUnmount(() => {
      clearTimeout(espera);
      document.removeEventListener('keydown', teclado);
      document.removeEventListener('pointerdown', fuera);
      window.removeEventListener('resize', colocar);
      window.removeEventListener('scroll', colocar, true);
    });
    return { boton, panel, enfocado, sobrePanel, descartado, visible, posicion, tooltipId, alternar };
  },
};
</script>
<style scoped>
.resumen-ayuda { align-self: flex-start; flex-shrink: 0; display: inline-flex; align-items: center; justify-content: center; width: 22px; height: 22px; padding: 0; border: 1px solid #b9c6d8; border-radius: 50%; background: transparent; color: #586b86; font-family: Georgia, serif; font-weight: bold; font-size: .8rem; cursor: help; }
.resumen-ayuda:hover, .resumen-ayuda:focus-visible { background: #eaf0f8; outline: 2px solid #7893b7; outline-offset: 2px; }
.resumen-ayuda-panel { position: fixed; z-index: 20000; box-sizing: border-box; width: min(340px, calc(100vw - 24px)); padding: .85rem 1rem; max-height: calc(100vh - 24px); overflow-y: auto; border: 1px solid #d4deeb; border-radius: 9px; background: #fff; color: #43526b; box-shadow: 0 8px 26px rgba(40, 56, 80, .17); font-size: .81rem; line-height: 1.5; overflow-wrap: anywhere; }
.resumen-ayuda-panel strong { display: block; margin-bottom: .35rem; color: var(--blueBerry, #526489); }
.resumen-ayuda-panel p { margin: 0; white-space: normal; }
</style>
