<template>
  <label class="selection-card d-block mb-0" :class="{ selected }">
    <span class="d-flex justify-content-between align-items-start gap-3 mb-1">
      <span class="fw-bold text-muted selection-card-title">{{ title }}</span>
      <input
        type="radio"
        class="form-check-input selection-radio-input cursor-pointer flex-shrink-0 mt-1"
        :name="inputName"
        :checked="selected"
        :aria-label="title"
        :aria-describedby="description ? descriptionId : undefined"
        @click="$emit('toggle')"
        @keydown.space.prevent="$emit('toggle')"
      />
    </span>
    <span v-if="description" :id="descriptionId" class="d-block small text-muted mb-2 selection-card-description">
      {{ description }}
    </span>
    <slot />
  </label>
</template>

<script setup>
import { useId } from 'vue';

defineProps({
  title: { type: String, required: true },
  description: { type: String, default: '' },
  selected: { type: Boolean, default: false },
});
defineEmits(['toggle']);

// Cada tarjeta es independiente para permitir seleccionar varios campos.
const inputName = `selection-card-${useId()}`;
const descriptionId = `${inputName}-description`;
</script>

<style scoped>
.selection-card { min-width: 0; }
.selection-card-title,
.selection-card-description { overflow-wrap: anywhere; }
.selection-card:focus-within {
  outline: 2px solid var(--purple-sb-70);
  outline-offset: 2px;
}
@media (prefers-reduced-motion: reduce) {
  .selection-card, .selection-radio-input { transition: none; }
  .selection-card:hover { transform: none; }
}
</style>
