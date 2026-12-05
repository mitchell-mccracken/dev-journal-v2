<template>
  <v-dialog v-model="isOpen" max-width="500" scrollable>
    <v-card>
      <v-card-title class="d-flex align-center">
        <span>{{ title }}</span>
        <v-spacer />
        <v-btn icon size="small" variant="text" @click="isOpen = false">
          <v-icon>mdi-close</v-icon>
        </v-btn>
      </v-card-title>
      <v-divider />
      <v-card-text class="pa-3">
        <p v-if="rolls.length === 0" class="text-grey text-center my-4">No film rolls attached.</p>
        <v-card
          v-for="roll in rolls"
          :key="roll._id"
          variant="tonal"
          class="mb-3"
        >
          <v-card-item>
            <v-card-title class="text-subtitle-1 font-weight-bold">
              {{ roll.filmStock?.make }} {{ roll.filmStock?.name }}
            </v-card-title>
            <v-card-subtitle v-if="stockMeta(roll)">{{ stockMeta(roll) }}</v-card-subtitle>
            <template #append>
              <v-chip size="small" :color="getStatusColor(roll.status)">{{ roll.status }}</v-chip>
            </template>
          </v-card-item>
          <v-card-text v-if="roll.notes" class="pt-0 pb-2">
            <v-sheet rounded color="surface" class="pa-3">
              <div class="text-caption text-grey mb-1">Notes</div>
              <div class="text-body-1" style="white-space: pre-wrap">{{ roll.notes }}</div>
            </v-sheet>
          </v-card-text>
          <v-list density="compact" bg-color="transparent" class="py-0">
            <v-list-item prepend-icon="mdi-speedometer" title="Shot at ISO">
              <template #append>
                <span class="text-body-2 font-weight-bold">{{ roll.shotAtIso || '—' }}</span>
              </template>
            </v-list-item>
            <v-list-item prepend-icon="mdi-camera" title="Camera">
              <template #append>
                <span class="text-body-2">
                  {{ roll.camera ? `${roll.camera.make} ${roll.camera.name}` : '—' }}
                </span>
              </template>
            </v-list-item>
            <v-list-item prepend-icon="mdi-filmstrip" title="Frames">
              <template #append>
                <span class="text-body-2">{{ roll.frameCount ?? '—' }}</span>
              </template>
            </v-list-item>
            <v-list-item prepend-icon="mdi-calendar-start" title="Loaded">
              <template #append>
                <span class="text-body-2">{{ formatDate(roll.dateLoaded) }}</span>
              </template>
            </v-list-item>
            <v-list-item prepend-icon="mdi-calendar-end" title="Finished">
              <template #append>
                <span class="text-body-2">{{ formatDate(roll.dateFinished) }}</span>
              </template>
            </v-list-item>
            <v-list-item prepend-icon="mdi-counter" title="Counts as full roll">
              <template #append>
                <span class="text-body-2">{{ roll.countAsFullRoll ? 'Yes' : 'No' }}</span>
              </template>
            </v-list-item>
          </v-list>
        </v-card>
      </v-card-text>
    </v-card>
  </v-dialog>
</template>

<script setup lang="ts">
import { computed } from 'vue';
import type { FilmRoll } from '@/services/api';

interface Props {
  modelValue: boolean;
  rolls: FilmRoll[];
}

const props = defineProps<Props>();
const emit = defineEmits<{ (e: 'update:modelValue', value: boolean): void }>();

const isOpen = computed({
  get: () => props.modelValue,
  set: (value) => emit('update:modelValue', value),
});

const title = computed(() =>
  props.rolls.length === 1 ? 'Film Roll' : `Film Rolls (${props.rolls.length})`
);

const stockMeta = (roll: FilmRoll) =>
  [roll.filmStock?.format, roll.filmStock?.iso ? `ISO ${roll.filmStock.iso}` : null, roll.filmStock?.type]
    .filter(Boolean)
    .join(' · ');

const formatDate = (dateString?: string) => {
  if (!dateString) return '—';
  return new Date(dateString).toLocaleDateString();
};

const getStatusColor = (status: string) => {
  const colors: Record<string, string> = {
    loaded: 'blue',
    shot: 'orange',
    developed: 'success',
    scanned: 'purple',
  };
  return colors[status] || 'grey';
};
</script>
