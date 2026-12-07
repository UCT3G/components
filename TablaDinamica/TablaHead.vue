<template>
  <thead>
    <tr>
      <th
        v-for="(columna, index) in json.columnas"
        :key="`columna-${index}`"
        :class="['col-12', { 'sticky-col-header': columnaFija.includes(index + 1) }]"
        :style="getEstilosColumna(index)"
      >
        <div class="d-flex TablaDinamica_nombreCampo">
          <p :title="columna.titulo">
            <span>{{ columna.titulo }}</span>
          </p>
        </div>

        <div class="TablaDinamica_contenedorFiltro col-12">
          <div class="position-relative TablaDinamica_orderable">
            <div v-if="columna.ordenable" class="">
              <DynamicSvgLoader
                title="vista edicion"
                @click="changeOrder(index)"
                :fileName="iconoRow(index)"
                width_icon="10px"
                :icon_active="true"
              ></DynamicSvgLoader>
            </div>
          </div>

          <div class="tablaDinamica-filtro-content">
            <div v-if="columna.filtro" class="d-flex">
              <template v-if="tipoFiltroAvanzado(columna)">
                <button
                  type="button"
                  class="TablaDinamica_abrirFiltroComparacion"
                  :aria-label="`Filtrar ${columna.titulo}`"
                  :title="`Filtrar ${columna.titulo}`"
                  aria-haspopup="dialog"
                  @click="abrirFiltroComparacion($event, columna)"
                >{{ resumenFiltroComparacion(columna.valor, tipoFiltroAvanzado(columna)) }}</button>
                <form
                  popover
                  class="TablaDinamica_filtroComparacion"
                  role="dialog"
                  :aria-label="`Filtro de ${columna.titulo}`"
                  @submit.prevent="aplicarFiltroComparacion($event, index)"
                >
                  <label>
                    Comparación con un valor
                    <select v-model="filtroComparacion.operador" @change="cambiarOperadorNumero">
                      <option value="gt">{{ tipoFiltroAvanzado(columna) === 'fecha' ? 'Después de' : 'Mayor que' }}</option>
                      <option value="lt">{{ tipoFiltroAvanzado(columna) === 'fecha' ? 'Antes de' : 'Menor que' }}</option>
                      <option value="eq">{{ tipoFiltroAvanzado(columna) === 'fecha' ? 'En la fecha' : 'Igual que' }}</option>
                      <option v-if="filtroComparacion.operador === 'gte'" value="gte">{{ tipoFiltroAvanzado(columna) === 'fecha' ? 'Desde ese día' : 'Mayor o igual que' }}</option>
                      <option v-if="filtroComparacion.operador === 'lte'" value="lte">{{ tipoFiltroAvanzado(columna) === 'fecha' ? 'Hasta ese día' : 'Menor o igual que' }}</option>
                    </select>
                  </label>
                  <label>{{ filtroComparacion.operador === 'eq' ? (tipoFiltroAvanzado(columna) === 'fecha' ? 'Fecha' : 'Valor') : 'Desde' }}
                    <DatePickerInput
                      v-if="tipoFiltroAvanzado(columna) === 'fecha'"
                      :valorInput="filtroComparacion.valor"
                      @update:fechaActualizada="filtroComparacion.valor = $event"
                    />
                    <input v-else v-model.trim="filtroComparacion.valor" type="text" inputmode="decimal" required autofocus>
                  </label>
                  <label v-if="filtroComparacion.operador !== 'eq'">Hasta (opcional)
                    <DatePickerInput
                      v-if="tipoFiltroAvanzado(columna) === 'fecha'"
                      :valorInput="filtroComparacion.hasta"
                      :minDate="filtroComparacion.valor"
                      @update:fechaActualizada="filtroComparacion.hasta = $event"
                    />
                    <input v-else v-model.trim="filtroComparacion.hasta" type="text" inputmode="decimal">
                  </label>
                  <small v-if="tipoFiltroAvanzado(columna) === 'fecha' && filtroComparacion.operador !== 'eq'" class="d-block mb-2">
                    Con dos fechas, se incluyen ambos días.
                  </small>
                  <p v-if="errorFiltroComparacion" class="text-danger" role="alert">{{ errorFiltroComparacion }}</p>
                  <div class="d-flex justify-content-end gap-2">
                    <button type="button" class="btn btn-sm btn-outline-secondary" @click="limpiarFiltroComparacion($event, index)">Limpiar</button>
                    <button type="submit" class="btn btn-sm btn-primary">Aplicar</button>
                  </div>
                </form>
              </template>
              <input
                v-else-if="columna.type === 'texto'"
                @change="actualizarValor($event, index)"
                type="text"
                class="form-control"
                placeholder="..."
              />
              <input
                v-else-if="['number', 'number_mayor_igual_que', 'number_menor_que'].includes(columna.type)"
                @change="actualizarValor($event, index)"
                type="number"
                class="form-control"
                placeholder="..."
              />
              <input
                v-else-if="['date', 'date_mayor_igual_que', 'date_menor_igual_que', 'date_menor_que'].includes(columna.type)"
                @change="actualizarValor($event, index)"
                :value="columna.valor || ''"
                type="date"
                class="form-control"
                placeholder="..."
              />
              <select
                v-else-if="columna.type === 'select'"
                v-model="columna.valor"
                @change="actualizarValor($event, index)"
                class="form-select"
              >
                <option :value="''" selected>...</option>
                <option
                  v-for="opcion in columna.opciones"
                  :key="opcion.texto"
                  :value="opcion.valor"
                >
                  {{ opcion.texto }}
                </option>
              </select>
            </div>
          </div>
        </div>
      </th>
    </tr>
  </thead>
</template>

<script>
import { defineComponent, nextTick, reactive, ref, toRef } from "vue";
import DynamicSvgLoader from "@/components/LoaderSVG/LoaderSVG.vue";
import DatePickerInput from "@/components/Inputs/DatePikerInput.vue";

export default defineComponent({
  name: "TablaHead",
  components: {
    DynamicSvgLoader,
    DatePickerInput,
  },
  props: {
    json: {
      type: Object,
      default: () => ({}),
    },
    columnaFija: {
      type: Array,
      default: () => [],
    },
    stickyOffsets: {
      type: Array,
      default: () => [],
    },
    posicionesDegradado: {
      type: Array,
      default: () => [],
    },
    filtrosNumericosAvanzados: {
      type: Boolean,
      default: false,
    },
    filtrosFechaAvanzados: {
      type: Boolean,
      default: false,
    },
  },
  setup(props) {
    const json = toRef(props, "json");
    const operadoresPorControl = {
      number: "eq",
      number_mayor_que: "gt",
      number_mayor_igual_que: "gte",
      number_menor_que: "lt",
      number_menor_igual_que: "lte",
      date: "eq",
      date_mayor_que: "gt",
      date_mayor_igual_que: "gte",
      date_menor_que: "lt",
      date_menor_igual_que: "lte",
    };
    const simbolos = { eq: "=", gt: ">", gte: "≥", lt: "<", lte: "≤" };
    const filtroComparacion = reactive({ operador: "eq", valor: "", hasta: "" });
    const errorFiltroComparacion = ref("");

    const tipoFiltroAvanzado = (columna) => {
      const control = columna.control ?? columna.type;
      if (!Object.hasOwn(operadoresPorControl, control)) return null;
      if (control.startsWith("date")) return props.filtrosFechaAvanzados ? "fecha" : null;
      return props.filtrosNumericosAvanzados ? "numero" : null;
    };

    const resumenFiltroComparacion = (valor, tipo) => {
      const mostrar = (dato) => tipo === "fecha" && /^\d{4}-\d{2}-\d{2}$/.test(dato)
        ? dato.split("-").reverse().join("/")
        : dato;
      if (valor && typeof valor === "object") {
        return valor.hasta != null
          ? `${mostrar(valor.desde)} – ${mostrar(valor.hasta)}`
          : `${simbolos[valor.operador]} ${mostrar(valor.desde)}`;
      }
      return valor == null || valor === "" ? "..." : mostrar(valor);
    };

    const posicionarFiltroComparacion = (panel, boton) => {
      const rect = boton.getBoundingClientRect();
      const espacioDebajo = window.innerHeight - rect.bottom - 12;
      const espacioArriba = rect.top - 12;
      panel.style.maxHeight = "";
      const haciaAbajo = panel.offsetHeight <= espacioDebajo || espacioDebajo >= espacioArriba;
      panel.style.maxHeight = `${Math.max(0, haciaAbajo ? espacioDebajo : espacioArriba)}px`;
      panel.style.left = `${Math.max(8, Math.min(rect.left, window.innerWidth - panel.offsetWidth - 8))}px`;
      panel.style.top = `${haciaAbajo ? rect.bottom + 4 : Math.max(8, rect.top - panel.offsetHeight - 4)}px`;
    };

    const abrirFiltroComparacion = async ({ currentTarget: boton }, columna) => {
      const guardado = columna.valor;
      const estructurado = guardado && typeof guardado === "object";
      filtroComparacion.operador = (estructurado ? guardado.operador : null)
        ?? operadoresPorControl[columna.control ?? columna.type];
      filtroComparacion.valor = String((estructurado ? guardado.desde : guardado) ?? "");
      filtroComparacion.hasta = String((estructurado ? guardado.hasta : null) ?? "");
      if (filtroComparacion.operador === "eq") filtroComparacion.hasta = "";
      errorFiltroComparacion.value = "";

      const panel = boton.nextElementSibling;
      await nextTick();
      panel.showPopover();
      posicionarFiltroComparacion(panel, boton);
    };

    const cambiarOperadorNumero = async ({ currentTarget: selector }) => {
      const panel = selector.closest("form");
      if (filtroComparacion.operador === "eq") filtroComparacion.hasta = "";
      errorFiltroComparacion.value = "";
      await nextTick();
      posicionarFiltroComparacion(panel, panel.previousElementSibling);
    };

    const aplicarFiltroComparacion = ({ currentTarget: panel }, index) => {
      const { operador, valor, hasta } = filtroComparacion;
      const esFecha = tipoFiltroAvanzado(json.value.columnas[index]) === "fecha";
      const esNumero = (texto) => /^[+-]?(?:\d+(?:\.\d*)?|\.\d+)$/.test(texto) && Number.isFinite(Number(texto));
      const esFechaISO = (texto) => /^\d{4}-\d{2}-\d{2}$/.test(texto);
      const esValido = esFecha ? esFechaISO : esNumero;
      if (!esValido(valor) || (hasta !== "" && !esValido(hasta))) {
        errorFiltroComparacion.value = esFecha ? "Selecciona una fecha válida." : "Escribe valores numéricos válidos.";
        return;
      }
      if (hasta !== "" && (esFecha ? hasta < valor : Number(hasta) < Number(valor))) {
        errorFiltroComparacion.value = "Hasta debe ser mayor o igual que Desde.";
        return;
      }
      json.value.columnas[index].valor = { operador, desde: valor, ...(hasta !== "" && { hasta }) };
      panel.hidePopover();
    };

    const limpiarFiltroComparacion = ({ currentTarget: boton }, index) => {
      json.value.columnas[index].valor = "";
      boton.closest("form").hidePopover();
    };

    // Cambio aquí: iconoRow ahora es un método
    const iconoRow = (index) => {
      const columna = json.value.columnas[index]; // Accede directamente a la columna utilizando el índice
      switch (columna.bOrder) {
        case "asc":
          return "icons/UCT_ADMIN/miniRowDown";

        //return 'icons/UCT_ADMIN/miniRowUP';
        case "desc":
          return "icons/UCT_ADMIN/miniRowUp";
        default:
          return "icons/UCT_ADMIN/miniRowUpDown";
      }
    };

    const changeOrder = (index) => {
      // Obteniendo el orden actual de la columna seleccionada
      let ordenActual = json.value.columnas[index].bOrder;

      // Reiniciando el orden de todas las columnas a ''
      json.value.columnas.forEach((columna, idx) => {
        if (idx !== index) {
          columna.bOrder = "";
        }
      });

      // Cambiando el orden de la columna seleccionada basado en el estado actual
      switch (ordenActual) {
        case "":
          json.value.columnas[index].bOrder = "asc";
          break;
        case "asc":
          json.value.columnas[index].bOrder = "desc";
          break;
        default:
          json.value.columnas[index].bOrder = "";
          break;
      }
    };

    const actualizarValor = (event, index) => {
      json.value.columnas[index].valor = event.target.value;
      // emit('valorCambiado'); // Emitir un evento para notificar al componente padre
    };

    const getEstilosColumna = (index) => {
      const estilos = { width: json.value.columnas[index].width_col };
      
      if (props.columnaFija.includes(index + 1)) {
        estilos.position = 'sticky';
        estilos.zIndex = 14;
        // La columna fija conserva el tramo que ocupa en la fila original.
        estilos['--tabla-dinamica-posicion-degradado'] = `${-(props.posicionesDegradado[index] ?? 0)}px`;
        
        if (props.stickyOffsets && props.stickyOffsets[index] !== undefined) {
          estilos.left = `${props.stickyOffsets[index]}px`;
        } else {
          // Backup fallback si no se ha calculado
          let left = 0;
          for (let i = 0; i < index; i++) {
            if (props.columnaFija.includes(i + 1)) {
              const widthStr = json.value.columnas[i].width_col || "150px";
              const widthVal = parseInt(widthStr) || 150;
              left += widthVal;
            }
          }
          estilos.left = `${left}px`;
        }
      }
      
      return estilos;
    };

    return {
      changeOrder,
      iconoRow,
      actualizarValor,
      getEstilosColumna,
      tipoFiltroAvanzado,
      filtroComparacion,
      errorFiltroComparacion,
      resumenFiltroComparacion,
      abrirFiltroComparacion,
      cambiarOperadorNumero,
      aplicarFiltroComparacion,
      limpiarFiltroComparacion,
    };
  },
});
</script>

<style scoped>
th p {
  margin: 0;
  padding: 0;
}
/* Estilos específicos para el componente */
th .loaderSVG-contend-selected {
  margin: 0;
  padding: 0;
}
.tablaDinamica-filtro-content {
  min-height: 20px;
}

.TablaDinamica_abrirFiltroComparacion {
  flex: 1;
  min-width: 0;
  height: 32px;
  padding-inline: 8px;
  overflow: hidden;
  border: 0;
  border-radius: 0 10px 10px 0;
  background: var(--input);
  color: var(--txt-table);
  text-align: left;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.TablaDinamica_filtroComparacion {
  position: fixed;
  inset: auto;
  margin: 0;
  width: min(260px, calc(100vw - 16px));
  box-sizing: border-box;
  overflow: auto;
  max-height: calc(100dvh - 16px);
  padding: 12px;
  border: 1px solid var(--gris2);
  border-radius: 10px;
  background: var(--input-bg);
  color: var(--txt-table);
  box-shadow: 0 8px 20px #0003;
}

.TablaDinamica_filtroComparacion label {
  display: block;
  margin: 0;
  color: inherit;
  font-size: 12px;
}

.TablaDinamica_filtroComparacion label + label {
  margin-top: 8px;
}

.TablaDinamica_filtroComparacion label select,
.TablaDinamica_filtroComparacion label :deep(input) {
  display: block;
  width: 100%;
  box-sizing: border-box;
  border-radius: 6px !important;
}

.TablaDinamica_nombreCampo[data-v-74e73a92] {
  align-items: center;
  justify-content: center;
  padding-bottom: 15px !important;
}

.sticky-col-header {
  background-color: var(--input-bg) !important;
  background-image: var(--tabla-dinamica-degradado, linear-gradient(90deg, var(--purple-sb), var(--bluelight-sb))) !important;
  background-repeat: no-repeat !important;
  background-size: var(--tabla-dinamica-ancho-encabezado, 100%) var(--tabla-dinamica-alto-titulo, 31px) !important;
  background-position: var(--tabla-dinamica-posicion-degradado, 0px) top !important;
}
</style>
