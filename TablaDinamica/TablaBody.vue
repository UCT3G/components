<template>

  <tbody>
    <tr v-for="(fila_data,nofila) in data_table.valor" :key="`fila-${nofila}`" @click="filaClick(fila_data, nofila, $event)">
      <td v-for="(fila_estrutura, index) in json.filas" :key="`fila-${nofila}-columna-${index}`" :class="getIndicadorClass(fila_data)" :style="getEstilosFila(index)">
        <div v-if="$slots.acciones && index === json.filas.length - 1" class="conBorde controles" @click.stop>
          <slot name="acciones" :registro="fila_data" :indice="nofila" />
        </div>
        <template v-else>
        <!-- Verifica el tipo de contenido de la fila -->
        <div v-if="fila_estrutura.type == 'label' && getCellValue(fila_data, index) != null" :class="Indicadores ? 'conBordeCentrado' : 'conBorde'" :title="getCellValue(fila_data, index)">
            <span v-if = "getCellValue(fila_data, index) != null" class="td-titulo">{{ obtenerNombreColumna(json,index) }}: </span>{{ getCellValue(fila_data, index) }}
        </div>
        <div v-else-if="fila_estrutura.type == 'teleport'" class="conBorde">
          <span :name="`fila_estrutura-${nofila}-${index}`" :index="index"></span>
        </div>
        <!-- Cuando es el un formulario dinamico es un boton aqui -->
        <div v-else-if="CambiarMayuscula(fila_estrutura.type) === 'COMPUESTO'"
          class="d-flex sinBorde">
            <template v-for="(elemento, index_componente) in fila_estrutura.componente" :key="`elemento-${index_componente}`">
              <div v-if="CambiarMayuscula(elemento.nombre) =='FORMULARIO'" class="m-1">
                <!-- ABRE FORMULARIO ASOCIADO A LA TABLA -->
                <button @click.stop="turnOnFormularioCRUD(nofila,data_table.idGenerales)" class="btn btn-primary">Editar</button>
              </div>
              <div v-if="CambiarMayuscula(elemento.nombre) =='NEW_TAB'" class="m-1">
                <!-- ABRE NUEVA PESTAÑA -->
                <button @click.stop="AbrirPestaña(fila_data, index, index_componente, elemento.path)" class="btn btn-primary">Link</button>
              </div>
              <div v-if="CambiarMayuscula(elemento.nombre) =='BUTTON'" class="m-1">
                <!-- BOTON QUE MODIFICA EL JSON-->
                <button @click.stop="button_evento(fila_data, index, index_componente)" class="btn btn-primary">{{elemento.titulo}}</button>
              </div>
              <div v-if="CambiarMayuscula(elemento.nombre) =='COMPONENTE'" class="m-1">
                <!-- COMPONENTES PERSONALIZADOS -->

                <template v-if="fila_data['col-'+index][0][0].valor">
                  <component :is="getComponent(fila_data['col-'+index][0][0].nombre_componente)"
                  v-bind="fila_data['col-'+index][0][0].valor"
                  @elementoSeleccionado="button_evento(fila_data, index, $event)" ></component>
                </template>

              </div>
            </template>
        </div>
        <!-- Carga dinámicamente el componente si el tipo es 'componente' -->
        <!--<component v-else-if="fila_estrutura.type === 'componente'" :is="getComponent(fila_estrutura.componente)" :data="fila_estrutura.data"></component>-->
        <div v-else class="conBorde controles" :title="getCellValue(fila_data, index)">
            <span ></span>
        </div>
        </template>
      </td>
    </tr>
  </tbody>
</template>

<script>
  import { defineComponent, onMounted, defineAsyncComponent } from 'vue';

  export default defineComponent({
    name: 'TablaBody',
    components: {

    },
    props: {
      json: {
        type: Object,
        default: () => ({})
      },
      data_table: {
        type: Object,
        default: () => (
          {
            valor:[[1,'nombre test','descripcion',5,'Activo','']],
            propiedades:{
              id_formulario:14,
              modulos:[1,2]
            }
          }
        )
      },
      Indicadores: {
        type: Boolean,
        default: false
      },
      columnaFija: {
        type: Array,
        default: () => []
      },
      stickyOffsets: {
        type: Array,
        default: () => []
      }
    },
    emits: ['button_evento', 'turnOnFormularioCRUD', 'fila_click'],
    setup(props,context) {

      const getIndicadorClass = (fila_data) => {
        // Si no hay semáforo activo o no existe indicador, no aplica color
        if (!props.json.semaforo?.activo_tabla || !Array.isArray(props.json.semaforo.colores)) {
          if (props.Indicadores && fila_data.indicador != null) {
            const valor = Number(fila_data.indicador);
            if (valor >= 99.98) return 'azul';
            if (valor > 98 && valor <= 99.97) return 'verde';
            if (valor < 97.99) return 'rojo';
          }
          return '';
        }
        const semaforo = props.json.semaforo;

        // Recupera el nombre de la columna del semáforo
        const nombreColumna = semaforo.nombre_columna;

        // Accede dinámicamente a fila_data usando el nombre de la columna
        const indicador = fila_data[nombreColumna];

        if (indicador === undefined) {
          return ''; // Si no existe el indicador, no se aplica color
        }

        // Función para normalizar valores (fechas DD-MM-YYYY a YYYY-MM-DD o strings numéricos a Número)
        const normalizarDato = (val) => {
          if (typeof val === 'string') {
            const regexFecha = /^(\d{2})[-/](\d{2})[-/](\d{4})$/;
            const match = val.match(regexFecha);
            if (match) {
              return `${match[3]}-${match[2]}-${match[1]}`; // YYYY-MM-DD para comparaciones de texto correctas
            }
            const numVal = parseFloat(val);
            if (!isNaN(numVal)) {
              return numVal;
            }
          }
          return val;
        };

        const indNormalizado = normalizarDato(indicador);

        // Recorremos las reglas del semáforo
        for (const colorRule of semaforo.colores) {
          var valorInicial;
          var valorFinal;
          var hoy = new Date();

          if (colorRule.valor_inicial == 'hoy') {
            // Genera fecha en formato YYYY-MM-DD para comparar
            valorInicial = `${hoy.getFullYear()}-${String(hoy.getMonth() + 1).padStart(2, '0')}-${String(hoy.getDate()).padStart(2, '0')}`;
          } else {
            valorInicial = normalizarDato(colorRule.valor_inicial);
          }

          if (colorRule.valor_final == 'hoy') {
            valorFinal = `${hoy.getFullYear()}-${String(hoy.getMonth() + 1).padStart(2, '0')}-${String(hoy.getDate()).padStart(2, '0')}`;
          } else {
            valorFinal = normalizarDato(colorRule.valor_final);
          }

          // VALIDA SI TRAE VALORES POR COLUMNA SECUNDARIA
          if (colorRule.valor_inicial_col?.trim?.() !== "") {
            if (colorRule.valor_inicial_col in fila_data) {
              valorInicial = normalizarDato(fila_data[colorRule.valor_inicial_col]);
            }
          }

          if (colorRule.valor_final_col?.trim?.() !== "") {
            if (colorRule.valor_final_col in fila_data) {
              valorFinal = normalizarDato(fila_data[colorRule.valor_final_col]);
            }
          }

          // Comprobamos la regla "mayor"
          if (colorRule.regla == 'mayor' && indNormalizado > valorInicial) {
            return colorRule.color;
          }

          // Comprobamos la regla "rango"
          if (colorRule.regla == 'entre' && indNormalizado >= valorInicial && indNormalizado <= valorFinal) {
            return colorRule.color;
          }

          // Comprobamos la regla "menor"
          if (colorRule.regla == 'menor' && indNormalizado < valorFinal) {
            return colorRule.color;
          }
        }

        return ''; // No aplica ningún color si no cumple con ninguna regla
      };


      const getComponent = (nombre_componente) => {
        switch (nombre_componente) {
          case 'ListaDesplegableSimpleSTR':
            return defineAsyncComponent(() => import('@/components/ListaDesplegable/ListaDesplegableSimpleSTR.vue'));
          case 'DropDownTrespuntos':
            return defineAsyncComponent(() => import('@/components/ListaDesplegable/DropDownTrespuntos.vue'));
          case 'InputSwitch':
            return defineAsyncComponent(() => import('@/components/Inputs/InputSwitch.vue'));


          default:
            return defineAsyncComponent(() => import('@/components/TablaDinamica/componenteUndefined'));

        }

      };

      const button_evento = (fila_data, index, index_componente) => {
        context.emit('button_evento',{fila_data, index, index_componente})
      }

      const turnOnFormularioCRUD =(index, idGenerales)=>{
          context.emit('turnOnFormularioCRUD',{no_columna:index,idGenerales_:idGenerales[index]})
      }

      const AbrirPestaña =(fila_data, index, index_componente, path)=>{
        let data = fila_data?.[`col-${index}`]?.[index_componente] || []
        //el data esta compuesto por objetos con los campos name_campo, valor que sedeveran agregar a la url
        let url = path
        data.forEach(element => {
          url = url.includes('?')?url+'&':url+'?'
          url += `${element.name_campo}=${element.valor}`
        });
        //Se abre nueva pestaña
        window.open(url, '_blank');
      }

      const filaDataAsArray = (fila_data)=> {
        return Object.values(fila_data ?? {});
      }

      const normalizarClave = (valor = '') => {
        return valor.toString().trim().toLowerCase().replace(/\s+/g, '_');
      }

      const getColumna = (json, index) => {
        return json?.columnas?.[index] ?? null;
      }

      const getFieldKey = (columna) => {
        if (!columna) {
          return '';
        }

        return normalizarClave(columna.campo_nombre || columna.titulo || '');
      }

      const getCellValue = (fila_data, index) => {
        const columna = getColumna(props.json, index);
        const fieldKey = getFieldKey(columna);

        if (fieldKey && Object.prototype.hasOwnProperty.call(fila_data, fieldKey)) {
          return fila_data[fieldKey];
        }

        const legacyKey = normalizarClave(columna?.titulo || '');
        if (legacyKey && Object.prototype.hasOwnProperty.call(fila_data, legacyKey)) {
          return fila_data[legacyKey];
        }

        return filaDataAsArray(fila_data)[index] ?? null;
      }

      const CambiarMayuscula = (cadena)=>{
        let cadena_regreso = cadena != null || cadena != ''?cadena.toUpperCase():''
        return cadena_regreso
      }

      const validarEstructuraJSON = () => {
        if (!Array.isArray(props.json.filas)) {
          alert('La estructura del JSON falta o está mal: se esperaba "filas" como un array.');
          return false;
        }

        for (const fila of props.json.filas) {
          if (typeof fila.type !== 'string') {
            alert('Cada fila debe tener una propiedad "type" de tipo string.');
            return false;
          }

          if (fila.type === 'compuesto') {
            if (!Array.isArray(fila.componente)) {
              alert('Para las filas de tipo "compuesto", "componente" debe ser un array.');
              return false;
            }

            for (const componente of fila.componente) {
              if (typeof componente.nombre !== 'string') {
                alert('Cada componente dentro de "componente" debe tener una propiedad "nombre" de tipo string.');
                return false;
              }

              if (componente.nombre === 'new_tab') {
                if (!Array.isArray(componente.data) || typeof componente.path !== 'string' || componente.data.some(d => typeof d.name_campo !== 'string')) {
                  alert('Para los componentes de tipo "new_tab", "data" debe ser un array y cada elemento debe tener las propiedades "name_campo" y "path" de tipo string.');
                  return false;
                }
              } else if (componente.nombre === 'COMPONENTE') {
                if (typeof componente.path !== 'string') {
                  alert('Para los componentes de tipo "COMPONENTE", "path" debe ser una cadena que represente la ruta al componente.');
                  return false;
                }
              }
            }
          }
        }

        return true; // La estructura JSON es correcta
      };

      onMounted(() => {
        validarEstructuraJSON();
      });

      const obtenerNombreColumna = (json,index) => {
        return getColumna(json, index)?.titulo || ''
      }

      const filaClick = (fila, index, event) => {
        if (event.target.closest('.DropDownTrespuntos')) return;
        console.log("SE DIO CLICK");
        // emit('fila_click', {fila, index});
        context.emit('fila_click',{fila, index});
      }

      const getEstilosFila = (index) => {
        const estilos = {};

        if (props.columnaFija.includes(index + 1)) {
          estilos.position = 'sticky';
          estilos.zIndex = 6;
          estilos.backgroundColor = 'var(--tabla-dinamica-fondo-fijo, var(--bg-table))';
          estilos.boxShadow = '2px 0 0 var(--blueBerryPastel)';

          if (props.stickyOffsets && props.stickyOffsets[index] !== undefined) {
            estilos.left = `${props.stickyOffsets[index]}px`;
          } else {
            // Fallback si no está calculado aún
            let left = 0;
            for (let i = 0; i < index; i++) {
              if (props.columnaFija.includes(i + 1)) {
                const widthStr = props.json.columnas[i].width_col || "150px";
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
        getComponent,
        turnOnFormularioCRUD,
        filaDataAsArray,
        getCellValue,
        AbrirPestaña,
        CambiarMayuscula,
        button_evento,
        obtenerNombreColumna,
        filaClick,
        getIndicadorClass,
        getEstilosFila
      };
    }
  });


  </script>

  <style scoped>
  /* Estilos específicos para el componente */
  .azul {
    color: #018FC7;
  }

  .verde {
    color: #5DC460;
  }

  .rojo {
    color:  #E26a2C;
  }

  tbody tr {
    cursor: pointer;
  }


  </style>

