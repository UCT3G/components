# SemaforoResumen

`SemaforoResumen.vue` muestra un conjunto de tarjetas con indicadores. La pantalla que lo usa prepara los valores y, si necesita otros indicadores, define sus propias tarjetas mediante `grupos`.

## Parámetros

| Prop | Tipo | Valor predeterminado | Uso |
| --- | --- | --- | --- |
| `resumen` | Objeto | `null` | Contiene el valor de cada indicador, con una clave por tarjeta. |
| `grupos` | Arreglo | Tarjetas de usuarios | Define el contenido y el orden de las tarjetas. |
| `etiqueta` | Cadena | `'Resumen de usuarios'` | Define el nombre accesible de la sección (`aria-label`). |
| `compacto` | Booleano | `true` | Controla la variante de diseño. Usa `:compacto="false"` para mostrar la variante normal. |

Cada elemento de `grupos` contiene estos campos.

| Campo | Uso |
| --- | --- |
| `id` | Identificador único de la tarjeta. Debe coincidir con una clave de `resumen`. |
| `titulo` | Texto visible en la tarjeta. |
| `estilo` | Apariencia de la tarjeta. El componente incluye `total`, `aprobado`, `pendiente` y `alerta`. |
| `criterio` | Texto opcional que se muestra al pasar el puntero sobre la tarjeta. |

Si un valor es `null`, `undefined` o la clave está ausente, la tarjeta muestra `—`. Un valor `0` se muestra como `0`. Todas las tarjetas usan el mismo icono.

## Uso con los indicadores de usuarios

Importa el componente desde `@/components/Semaforo/SemaforoResumen.vue`. Al omitir `grupos`, el resumen espera las claves `total`, `verde`, `amarillo` y `rojo`.

```vue
<SemaforoResumen :resumen="{ total: 25, verde: 18, amarillo: 5, rojo: 2 }" />
```

## Uso con indicadores personalizados

Pasa `grupos` y `resumen` con las mismas claves. Este ejemplo muestra dos indicadores de vacantes y usa la variante normal del diseño.

```vue
<script setup>
import SemaforoResumen from '@/components/Semaforo/SemaforoResumen.vue';

const resumenVacantes = { abiertas: 12, cubiertas: 0 };

const gruposVacantes = [
  {
    id: 'abiertas',
    titulo: 'Vacantes abiertas',
    estilo: 'pendiente',
    criterio: 'Vacantes con reclutamiento activo',
  },
  {
    id: 'cubiertas',
    titulo: 'Vacantes cubiertas',
    estilo: 'aprobado',
  },
];
</script>

<template>
  <SemaforoResumen
    :resumen="resumenVacantes"
    :grupos="gruposVacantes"
    etiqueta="Resumen de vacantes"
    :compacto="false"
  />
</template>
```

Si los datos cambian, la pantalla puede pasar un `ref` o un `computed` como `resumen`.