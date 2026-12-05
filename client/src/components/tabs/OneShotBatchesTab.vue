<template>
  <div>
    <div class="d-flex justify-space-between align-center mb-4">
      <h2 :class="mobile ? 'text-h6' : 'text-h5'">One-Shot Batches</h2>
      <v-btn color="primary" :size="mobile ? 'small' : 'default'" @click="openDialog()">
        <v-icon start>mdi-plus</v-icon>
        {{ mobile ? 'New' : 'New One-Shot Batch' }}
      </v-btn>
    </div>

    <div
      v-if="!loading && batches.length > 0"
      class="d-flex ga-3 mb-4"
      :class="mobile ? 'flex-column' : 'align-center'"
    >
      <v-text-field
        v-model="searchQuery"
        label="Search"
        placeholder="Developer, film, notes…"
        prepend-inner-icon="mdi-magnify"
        clearable
        density="compact"
        variant="outlined"
        hide-details
        class="flex-grow-1"
      />
      <v-autocomplete
        v-model="developerFilter"
        :items="developerOptions"
        item-title="label"
        item-value="value"
        label="Filter by developer"
        prepend-inner-icon="mdi-filter-variant"
        multiple
        chips
        closable-chips
        clearable
        density="compact"
        variant="outlined"
        hide-details
        :style="mobile ? '' : 'max-width: 400px; min-width: 260px'"
      />
      <v-select
        v-model="resultFilter"
        :items="resultFilterOptions"
        item-title="label"
        item-value="value"
        label="Result"
        prepend-inner-icon="mdi-check-decagram-outline"
        multiple
        chips
        closable-chips
        clearable
        density="compact"
        variant="outlined"
        hide-details
        :style="mobile ? '' : 'max-width: 300px; min-width: 200px'"
      />
    </div>

    <v-alert v-if="error" type="error" class="mb-4" closable @click:close="error = null">
      {{ error }}
    </v-alert>

    <v-card v-if="loading" class="pa-4">
      <v-skeleton-loader type="table-row@3" />
    </v-card>

    <v-card v-else-if="batches.length === 0" class="pa-8 text-center">
      <v-icon size="64" color="grey">mdi-flask-empty</v-icon>
      <p class="text-h6 mt-4">No one-shot batches yet</p>
      <p class="text-body-2 text-grey">Track your one-shot chemical batch usage.</p>
      <v-btn color="primary" class="mt-4" @click="openDialog()">
        <v-icon start>mdi-plus</v-icon>
        Add First Batch
      </v-btn>
    </v-card>

    <v-card v-else-if="filteredBatches.length === 0" class="pa-8 text-center">
      <v-icon size="48" color="grey">mdi-filter-remove</v-icon>
      <p class="text-body-1 mt-4">No batches match your search</p>
      <v-btn variant="text" color="primary" class="mt-2" @click="clearFilters">
        Clear search &amp; filters
      </v-btn>
    </v-card>

    <!-- Mobile: Card layout -->
    <div v-else-if="mobile">
      <v-card v-for="batch in filteredBatches" :key="batch._id" class="mb-3">
        <v-card-item>
          <template #title>
            <div class="d-flex align-center justify-space-between">
              <div class="d-flex align-center ga-2">
                <span>{{ formatDate(batch.developedAt || batch.createdAt) }}</span>
                <v-chip
                  v-if="batch.result"
                  :color="RESULT_META[batch.result].color"
                  :prepend-icon="RESULT_META[batch.result].icon"
                  size="x-small"
                  label
                >
                  {{ RESULT_META[batch.result].label }}
                </v-chip>
              </div>
              <div>
                <v-btn icon size="small" variant="text" @click="openDialog(batch)">
                  <v-icon size="small">mdi-pencil</v-icon>
                </v-btn>
                <v-btn icon size="small" variant="text" color="error" @click="confirmDelete(batch)">
                  <v-icon size="small">mdi-delete</v-icon>
                </v-btn>
              </div>
            </div>
          </template>
        </v-card-item>
        <v-card-text class="pt-0">
          <div class="mb-2">
            <strong>Developer:</strong> {{ batch.developer.name }}
            <span v-if="batch.developer.ratio" class="text-grey">({{ batch.developer.ratio }})</span>
          </div>
          <div class="mb-2">
            <strong>Fixer:</strong> {{ batch.fixer.name }}
            <span v-if="batch.fixer.ratio" class="text-grey">({{ batch.fixer.ratio }})</span>
          </div>
          <div v-if="batch.stopBath" class="mb-2">
            <strong>Stop Bath:</strong> {{ batch.stopBath.name }}
            <span v-if="batch.stopBath.ratio" class="text-grey">({{ batch.stopBath.ratio }})</span>
          </div>
          <div v-if="batch.filmRolls && batch.filmRolls.length > 0" class="mb-2">
            <div class="d-flex align-center justify-space-between">
              <strong>Film Rolls:</strong>
              <v-btn
                v-if="batch.filmRolls.length > 1"
                size="x-small"
                variant="text"
                color="primary"
                @click="openRollDetails(batch.filmRolls)"
              >
                View all
              </v-btn>
            </div>
            <v-list density="compact" class="py-0" bg-color="transparent">
              <v-list-item
                v-for="roll in batch.filmRolls"
                :key="roll._id"
                class="px-2"
                rounded
                append-icon="mdi-chevron-right"
                @click="openRollDetails([roll])"
              >
                <v-list-item-title class="text-body-2">
                  {{ roll.filmStock.make }} {{ roll.filmStock.name }}
                  <v-chip
                    v-if="roll.shotAtIso"
                    size="x-small"
                    color="primary"
                    variant="tonal"
                    class="ml-1"
                  >
                    @ {{ roll.shotAtIso }}
                  </v-chip>
                </v-list-item-title>
                <v-list-item-subtitle v-if="roll.camera">
                  {{ roll.camera.make }} {{ roll.camera.name }}
                </v-list-item-subtitle>
                <div
                  v-if="roll.notes"
                  class="text-body-2 text-medium-emphasis mt-1 d-flex align-start"
                  style="white-space: pre-wrap"
                >
                  <v-icon size="x-small" class="mr-1 mt-1">mdi-note-text-outline</v-icon>
                  <span>{{ roll.notes }}</span>
                </div>
              </v-list-item>
            </v-list>
          </div>
          <div v-if="batch.notes" class="text-grey">
            {{ batch.notes }}
          </div>
        </v-card-text>
      </v-card>
    </div>

    <!-- Desktop: Table layout -->
    <v-table v-else>
      <thead>
        <tr>
          <th>Date</th>
          <th>Result</th>
          <th>Developer</th>
          <th>Fixer</th>
          <th>Stop Bath</th>
          <th>Film Rolls</th>
          <th>Notes</th>
          <th class="text-right">Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="batch in filteredBatches" :key="batch._id">
          <td>{{ formatDate(batch.developedAt || batch.createdAt) }}</td>
          <td>
            <v-chip
              v-if="batch.result"
              :color="RESULT_META[batch.result].color"
              :prepend-icon="RESULT_META[batch.result].icon"
              size="small"
              label
            >
              {{ RESULT_META[batch.result].label }}
            </v-chip>
            <span v-else>—</span>
          </td>
          <td>
            {{ batch.developer.name }}
            <span v-if="batch.developer.ratio" class="text-grey">({{ batch.developer.ratio }})</span>
          </td>
          <td>
            {{ batch.fixer.name }}
            <span v-if="batch.fixer.ratio" class="text-grey">({{ batch.fixer.ratio }})</span>
          </td>
          <td>
            <span v-if="batch.stopBath">
              {{ batch.stopBath.name }}
              <span v-if="batch.stopBath.ratio" class="text-grey">({{ batch.stopBath.ratio }})</span>
            </span>
            <span v-else>—</span>
          </td>
          <td>
            <v-btn
              v-if="batch.filmRolls && batch.filmRolls.length > 0"
              size="small"
              variant="text"
              color="primary"
              class="px-1"
              @click="openRollDetails(batch.filmRolls)"
            >
              {{ batch.filmRolls.length }} roll{{ batch.filmRolls.length > 1 ? 's' : '' }}
            </v-btn>
            <span v-else>—</span>
          </td>
          <td>{{ batch.notes || '—' }}</td>
          <td class="text-right">
            <v-btn icon size="small" variant="text" @click="openDialog(batch)">
              <v-icon>mdi-pencil</v-icon>
            </v-btn>
            <v-btn icon size="small" variant="text" color="error" @click="confirmDelete(batch)">
              <v-icon>mdi-delete</v-icon>
            </v-btn>
          </td>
        </tr>
      </tbody>
    </v-table>

    <!-- Dialog -->
    <v-dialog v-model="dialog" max-width="600">
      <v-card>
        <v-card-title>
          {{ editingBatch ? 'Edit One-Shot Batch' : 'Add One-Shot Batch' }}
        </v-card-title>
        <v-card-text>
          <v-form ref="formRef" @submit.prevent="saveBatch">
            <v-select
              v-model="form.developer"
              :items="developerOptions"
              item-title="label"
              item-value="value"
              label="Developer *"
              :rules="[(v: string) => !!v || 'Developer is required']"
              required
            />

            <v-select
              v-model="form.fixer"
              :items="fixerOptions"
              item-title="label"
              item-value="value"
              label="Fixer *"
              :rules="[(v: string) => !!v || 'Fixer is required']"
              required
            />

            <v-select
              v-model="form.stopBath"
              :items="stopBathOptions"
              item-title="label"
              item-value="value"
              label="Stop Bath"
              clearable
            />

            <div class="d-flex align-center ga-2">
              <v-select
                v-model="form.filmRolls"
                :items="filmRollOptions"
                item-title="label"
                item-value="value"
                label="Film Rolls"
                multiple
                chips
                clearable
                hint="Select the film rolls developed with this batch"
                persistent-hint
                class="flex-grow-1"
              />
              <v-btn
                icon
                size="small"
                color="primary"
                variant="text"
                @click="openFilmRollDialog"
                class="mt-n6"
              >
                <v-icon>mdi-plus</v-icon>
              </v-btn>
            </div>

            <v-text-field
              v-model="form.developedAt"
              label="Developed Date"
              type="date"
              class="mt-4"
            />

            <v-select
              v-model="form.result"
              :items="resultOptions"
              item-title="label"
              item-value="value"
              label="How did it turn out?"
              clearable
              @click:clear="form.result = null"
            >
              <template #item="{ props, item }">
                <v-list-item
                  v-bind="props"
                  :prepend-icon="RESULT_META[item.value as BatchResult].icon"
                  :base-color="RESULT_META[item.value as BatchResult].color"
                />
              </template>
            </v-select>

            <v-textarea
              v-model="form.notes"
              label="Notes"
              rows="3"
            />
          </v-form>
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn text @click="dialog = false">Cancel</v-btn>
          <v-btn color="primary" @click="saveBatch">Save</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- Delete confirmation -->
    <v-dialog v-model="deleteDialog" max-width="400">
      <v-card>
        <v-card-title>Confirm Delete</v-card-title>
        <v-card-text>
          Are you sure you want to delete this one-shot batch?
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn text @click="deleteDialog = false">Cancel</v-btn>
          <v-btn color="error" @click="deleteBatch">Delete</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- Film Roll Creation Dialog -->
    <FilmRollDialog
      v-model="filmRollDialog"
      :film-stocks="filmStocks"
      :cameras="cameras"
      :saving="savingFilmRoll"
      @save="saveFilmRoll"
    />

    <!-- Film Roll Details -->
    <FilmRollDetailsDialog v-model="rollDetailsDialog" :rolls="rollDetails" />

    <!-- Snackbar -->
    <v-snackbar v-model="snackbar" :color="snackbarColor">
      {{ snackbarText }}
    </v-snackbar>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, computed } from 'vue';
import { useDisplay } from 'vuetify';
import Fuse from 'fuse.js';
import {
  oneShotBatchesApi,
  genericChemicalsApi,
  filmRollsApi,
  filmStocksApi,
  camerasApi,
  type OneShotChemicalBatch,
  type OneShotChemicalBatchInput,
  type BatchResult,
  type GenericChemical,
  type FilmRoll,
  type FilmStock,
  type Camera,
} from '@/services/api';
import FilmRollDialog from '@/components/dialogs/FilmRollDialog.vue';
import FilmRollDetailsDialog from '@/components/dialogs/FilmRollDetailsDialog.vue';

const display = useDisplay();
const mobile = computed(() => display.smAndDown.value);

const batches = ref<OneShotChemicalBatch[]>([]);
const chemicals = ref<GenericChemical[]>([]);
const filmRolls = ref<FilmRoll[]>([]);
const filmStocks = ref<FilmStock[]>([]);
const cameras = ref<Camera[]>([]);
const dialog = ref(false);
const deleteDialog = ref(false);
const filmRollDialog = ref(false);
const editingBatch = ref<OneShotChemicalBatch | null>(null);
const batchToDelete = ref<OneShotChemicalBatch | null>(null);
const snackbar = ref(false);
const snackbarText = ref('');
const snackbarColor = ref('success');
const formRef = ref<any>(null);
const loading = ref(true);
const error = ref<string | null>(null);
const savingFilmRoll = ref(false);
const rollDetailsDialog = ref(false);
const rollDetails = ref<FilmRoll[]>([]);

const openRollDetails = (rolls: FilmRoll[]) => {
  rollDetails.value = rolls;
  rollDetailsDialog.value = true;
};

const form = ref<OneShotChemicalBatchInput>({
  developer: '',
  fixer: '',
  stopBath: undefined,
  filmRolls: [],
  developedAt: undefined,
  notes: '',
  result: null,
});

const RESULT_META: Record<BatchResult, { label: string; color: string; icon: string }> = {
  good: { label: 'Good', color: 'success', icon: 'mdi-emoticon-happy-outline' },
  ok: { label: 'OK', color: 'warning', icon: 'mdi-emoticon-neutral-outline' },
  bad: { label: 'Bad', color: 'error', icon: 'mdi-emoticon-sad-outline' },
};

const resultOptions = (Object.keys(RESULT_META) as BatchResult[]).map(value => ({
  label: RESULT_META[value].label,
  value,
}));

// 'unrated' matches batches with no result (all batches from before this field existed)
const resultFilterOptions = [...resultOptions, { label: 'Not rated', value: 'unrated' }];
const resultFilter = ref<Array<BatchResult | 'unrated'>>([]);

// Filter chemicals by type for dropdowns
const developerOptions = computed(() => 
  chemicals.value
    .filter(c => c.type === 'developer')
    .map(c => ({
      label: c.ratio ? `${c.name} (${c.ratio})` : c.name,
      value: c._id,
    }))
);

const fixerOptions = computed(() => 
  chemicals.value
    .filter(c => c.type === 'fixer' || c.type === 'other')
    .map(c => ({
      label: c.ratio ? `${c.name} (${c.ratio})` : c.name,
      value: c._id,
    }))
);

const stopBathOptions = computed(() => 
  chemicals.value
    .filter(c => c.type === 'stopBath' || c.type === 'other')
    .map(c => ({
      label: c.ratio ? `${c.name} (${c.ratio})` : c.name,
      value: c._id,
    }))
);

const developerFilter = ref<string[]>([]);
const searchQuery = ref<string | null>('');

// Flattened, searchable view of each batch for Fuse
const searchIndex = computed(() => {
  const docs = batches.value.map(batch => {
    const rolls = (batch.filmRolls || []).filter(r => typeof r !== 'string');
    return {
      id: batch._id,
      developer: typeof batch.developer === 'string'
        ? ''
        : [batch.developer?.name, batch.developer?.ratio].filter(Boolean).join(' '),
      filmStocks: rolls.map(r => {
        const s = r.filmStock;
        if (!s || typeof s === 'string') return '';
        return [s.make, s.name, s.iso, s.format, s.type].filter(Boolean).join(' ');
      }),
      batchNotes: batch.notes || '',
      rollNotes: rolls.map(r => r.notes || ''),
      result: batch.result ? RESULT_META[batch.result].label : '',
    };
  });
  return new Fuse(docs, {
    keys: [
      { name: 'developer', weight: 3 },
      { name: 'filmStocks', weight: 2 },
      { name: 'batchNotes', weight: 1 },
      { name: 'rollNotes', weight: 1 },
      { name: 'result', weight: 1 },
    ],
    threshold: 0.3,
    ignoreLocation: true, // match anywhere in long notes, not just near the start
    minMatchCharLength: 2,
  });
});

const filteredBatches = computed(() => {
  let result = batches.value;

  if (developerFilter.value.length > 0) {
    result = result.filter(batch => {
      const devId = typeof batch.developer === 'string' ? batch.developer : batch.developer?._id;
      return !!devId && developerFilter.value.includes(devId);
    });
  }

  if (resultFilter.value.length > 0) {
    result = result.filter(batch =>
      resultFilter.value.includes(batch.result ?? 'unrated')
    );
  }

  const query = searchQuery.value?.trim();
  if (query) {
    // Keep original (date) order; search only decides what's shown
    const matchIds = new Set(searchIndex.value.search(query).map(r => r.item.id));
    result = result.filter(batch => matchIds.has(batch._id));
  }

  return result;
});

const clearFilters = () => {
  developerFilter.value = [];
  resultFilter.value = [];
  searchQuery.value = '';
};

const filmRollOptions = computed(() =>
  filmRolls.value.map(roll => ({
    label: `${roll.filmStock.make} ${roll.filmStock.name}${roll.shotAtIso ? ` @ ${roll.shotAtIso}` : ''}${roll.camera ? ` - ${roll.camera.make} ${roll.camera.name}` : ''}`,
    value: roll._id,
  }))
);

const formatDate = (dateString: string) => {
  if (!dateString) return '-';
  return new Date(dateString).toLocaleDateString();
};

const loadBatches = async () => {
  loading.value = true;
  error.value = null;
  try {
    const response = await oneShotBatchesApi.getAll();
    batches.value = response.data.data;
  } catch (error) {
    console.error('Error loading batches:', error);
    showSnackbar('Error loading batches', 'error');
  } finally {
    loading.value = false;
  }
};

const loadChemicals = async () => {
  try {
    const response = await genericChemicalsApi.getAll();
    chemicals.value = response.data.data;
  } catch (error) {
    console.error('Error loading chemicals:', error);
    showSnackbar('Error loading chemicals', 'error');
  }
};

const loadFilmRolls = async () => {
  try {
    const response = await filmRollsApi.getAll();
    filmRolls.value = response.data;
  } catch (error) {
    console.error('Error loading film rolls:', error);
    showSnackbar('Error loading film rolls', 'error');
  }
};

const loadFilmStocks = async () => {
  try {
    const response = await filmStocksApi.getAll();
    filmStocks.value = response.data;
  } catch (error) {
    console.error('Error loading film stocks:', error);
    showSnackbar('Error loading film stocks', 'error');
  }
};

const loadCameras = async () => {
  try {
    const response = await camerasApi.getAll();
    cameras.value = response.data;
  } catch (error) {
    console.error('Error loading cameras:', error);
    showSnackbar('Error loading cameras', 'error');
  }
};

const openDialog = (batch?: OneShotChemicalBatch) => {
  if (batch) {
    editingBatch.value = batch;
    form.value = {
      developer: typeof batch.developer === 'string' ? batch.developer : batch.developer._id,
      fixer: typeof batch.fixer === 'string' ? batch.fixer : batch.fixer._id,
      stopBath: batch.stopBath ? (typeof batch.stopBath === 'string' ? batch.stopBath : batch.stopBath._id) : undefined,
      filmRolls: batch.filmRolls ? batch.filmRolls.map(roll => typeof roll === 'string' ? roll : roll._id) : [],
      developedAt: batch.developedAt ? batch.developedAt.split('T')[0] : undefined,
      notes: batch.notes || '',
      result: batch.result ?? null,
    };
  } else {
    editingBatch.value = null;
    form.value = {
      developer: '',
      fixer: '',
      stopBath: undefined,
      filmRolls: [],
      developedAt: undefined,
      notes: '',
      result: null,
    };
  }
  dialog.value = true;
};

const saveBatch = async () => {
  const { valid } = await formRef.value?.validate();
  if (!valid) return;

  try {
    if (editingBatch.value) {
      await oneShotBatchesApi.update(editingBatch.value._id, form.value);
      showSnackbar('Batch updated successfully', 'success');
    } else {
      await oneShotBatchesApi.create(form.value);
      showSnackbar('Batch created successfully', 'success');
    }
    dialog.value = false;
    await loadBatches();
  } catch (error: any) {
    console.error('Error saving batch:', error);
    const message = error.response?.data?.message || 'Error saving batch';
    showSnackbar(message, 'error');
  }
};

const confirmDelete = (batch: OneShotChemicalBatch) => {
  batchToDelete.value = batch;
  deleteDialog.value = true;
};

const openFilmRollDialog = () => {
  filmRollDialog.value = true;
};

const saveFilmRoll = async (filmRollData: any) => {
  savingFilmRoll.value = true;
  try {
    const response = await filmRollsApi.create(filmRollData);
    const newRoll = response.data;
    
    // Add to local filmRolls array (at the beginning)
    filmRolls.value.splice(0, 0, newRoll);
    
    // Add to selected film rolls in the batch form
    if (!form.value.filmRolls) {
      form.value.filmRolls = [];
    }
    form.value.filmRolls.splice(0, 0, newRoll._id);
    
    showSnackbar('Film roll created successfully', 'success');
    filmRollDialog.value = false;
  } catch (error: any) {
    console.error('Error creating film roll:', error);
    const message = error.response?.data?.message || 'Error creating film roll';
    showSnackbar(message, 'error');
  } finally {
    savingFilmRoll.value = false;
  }
};

const deleteBatch = async () => {
  if (!batchToDelete.value) return;

  try {
    await oneShotBatchesApi.delete(batchToDelete.value._id);
    showSnackbar('Batch deleted successfully', 'success');
    deleteDialog.value = false;
    await loadBatches();
  } catch (error) {
    console.error('Error deleting batch:', error);
    showSnackbar('Error deleting batch', 'error');
  }
};

const showSnackbar = (text: string, color: string) => {
  snackbarText.value = text;
  snackbarColor.value = color;
  snackbar.value = true;
};

const refresh = async () => {
  await loadBatches();
  await loadChemicals();
  await loadFilmRolls();
  await loadFilmStocks();
  await loadCameras();
};

onMounted(async () => {
  await loadChemicals();
  await loadFilmRolls();
  await loadFilmStocks();
  await loadCameras();
  await loadBatches();
});

defineExpose({ refresh });
</script>
