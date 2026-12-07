<template>
  <div class="form-container">
    <div class="input-row">
      <div class="campo-descripcion">
        <label for="tabla-descripcion">Descripción</label>
        <input id="tabla-descripcion" v-model="descripcion" type="text" />
      </div>

      <div class="campo-consulta">
        <label for="tabla-consulta">Consulta sql Tabla</label>
        <textarea id="tabla-consulta" v-model="consulta" rows="4" />
      </div>
    </div>

    <div class="button-row">
      <button type="button" class="btn btn-primary m-1" @click="cancelar">Cancelar</button>
      <button type="button" class="btn btn-primary m-1" @click="saveBtn">Guardar</button>
    </div>
  </div>
</template>

<script>
import { defineComponent, ref, toRefs, onMounted } from 'vue';
import axios from '@/../axios-config.js';
import { useStore } from 'vuex';

export default defineComponent({
  name: 'FormDinamico',
  props:{
    tablaBase:{
      type: Object,
      default: null,
    }
  },
  setup(props) {
    const store = useStore();
    const { tablaBase } = toRefs(props);
    const id_tabla = ref();
    const descripcion = ref("");
    const consulta = ref("");
    const jsonData = ref(null);
    onMounted(() => {
    if (tablaBase.value?.id_tabla) {
      id_tabla.value = tablaBase.value.id_tabla;

      axios.get('/Dinamicos/GetFormData', {
            params: {id_tabla: id_tabla.value},
          })
          .then(response => {
            // console.log('Respuesta del backend:', response.data);
            jsonData.value = response.data.json_form;
            // Cargar valores en el formulario
            descripcion.value = jsonData.value.descripcion || "";
            consulta.value = jsonData.value.consulta || "";
          })
          .catch(error => {
            console.error('Error en la petición al backend:', error);
          });

    }
  });

    const saveBtn = async () => {

      id_tabla.value = tablaBase.value.id_tabla;

      const payload = {
        id_tabla: id_tabla.value,
        descripcion: descripcion.value,
        consulta: consulta.value,
      };

      const getCredenciales = () => {
          const token = store.state.user.token; // Ajusta según la estructura de tu store
          return {
              headers: {
                  Authorization: `Bearer ${token}`
              }
          };
      };

      try {
        const headers = getCredenciales();
       const response = await axios.post('/Dinamicos/Form', payload, headers);
       console.log('Respuesta del backend:', response.data);
      } catch (error) {
       console.error('Error al enviar los datos:', error);
      }
    };

    const cancelar = () => {
      descripcion.value = jsonData.value?.descripcion || "";
      consulta.value = jsonData.value?.consulta || "";
    };

    return {
      descripcion,
      consulta,
      saveBtn,
      cancelar,
      id_tabla
    };
  },
});
</script>

<style scoped>
.form-container {
  padding: 24px clamp(12px, 4vw, 64px) 0;
  color: var(--txttitulo);
  font-family: 'Monserrat', sans-serif;
}

.input-row {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px 12px;
  margin-bottom: 12px;
}

.campo-descripcion,
.campo-consulta {
  min-width: 0;
  display: flex;
  flex-direction: column;
}

.campo-consulta { grid-column: 1 / -1; }

input,
textarea {
  width: 100%;
  background-color: var(--input, #d0e8f0);
  color: var(--input-txt, #4a6572);
  border: none;
  border-radius: 12px;
  padding: 10px 16px;
  font: inherit;
  line-height: 1.5;
}

textarea {
  resize: vertical;
  min-height: 116px;
  max-height: 45vh;
}

label {
  color: inherit;
  font-family: 'MonserratSemiBoldItalic', sans-serif;
  font-style: italic;
  margin: 0 0 16px;
  text-align: left;
  cursor: default;
}

input:focus-visible,
textarea:focus-visible {
  outline: 2px solid var(--blueBerry);
  outline-offset: 2px;
}

.button-row {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
}

@media (max-width: 680px) {
  .form-container { padding: 16px 8px 0; }
  .input-row { grid-template-columns: 1fr; gap: 16px; }
}
</style>
