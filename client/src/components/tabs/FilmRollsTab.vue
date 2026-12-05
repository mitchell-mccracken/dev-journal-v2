<template>
  <div>
    <div class="d-flex justify-space-between align-center mb-4">
      <h2 :class="mobile ? 'text-h6' : 'text-h5'">Film Rolls</h2>
      <v-btn color="primary" :size="mobile ? 'small' : 'default'" @click="openCreateDialog">
        <v-icon start>mdi-plus</v-icon>
        {{ mobile ? 'New' : 'New Roll' }}
      </v-btn>
    </div>

    <v-alert v-if="error" type="error" class="mb-4" closable @click:close="error = null">
      {{ error }}
    </v-alert>

    <v-card v-if="loading" class="pa-4">
      <v-skeleton-loader type="table-row@3" />
    </v-card>

    <v-card v-else-if="rolls.length === 0" class="pa-8 text-center">
      <v-icon size="64" color="grey">mdi-filmstrip</v-icon>
      <p class="text-h6 mt-4">No film rolls yet</p>
      <p class="text-body-2 text-grey">Start tracking your film rolls.</p>
      <v-btn color="primary" class="mt-4" @click="openCreateDialog">
        <v-icon start>mdi-plus</v-icon>
        Add First Roll
      </v-btn>
    </v-card>

    <template v-else>
    <!-- Filters -->
    <v-card class="mb-4 pa-3" variant="tonal">
      <div class="d-flex align-center justify-space-between">
        <div class="d-flex align-center">
          <v-icon start size="small">mdi-filter-variant</v-icon>
          <span class="text-subtitle-2">Filters</span>
          <v-chip v-if="activeFilterCount > 0" size="x-small" color="primary" class="ml-2">
            {{ activeFilterCount }}
          </v-chip>
        </div>
        <div class="d-flex align-center">
          <v-btn v-if="activeFilterCount > 0" variant="text" size="small" @click="clearFilters">
            Clear
          </v-btn>
          <v-btn v-if="mobile" icon variant="text" size="small" @click="filtersExpanded = !filtersExpanded">
            <v-icon>{{ filtersExpanded ? 'mdi-chevron-up' : 'mdi-chevron-down' }}</v-icon>
          </v-btn>
        </div>
      </div>
      <v-expand-transition>
        <v-row v-show="!mobile || filtersExpanded" dense class="mt-1">
          <v-col cols="12" sm="6" md="3">
            <v-select
              v-model="filterStatus"
              label="Status"
              :items="statusOptions"
              item-title="label"
              item-value="value"
              placeholder="All statuses"
              persistent-placeholder
              multiple
              clearable
              density="compact"
              variant="outlined"
              hide-details
            >
              <template #selection="{ item, index }">
                <v-chip v-if="index === 0" size="small" :color="getStatusColor(item.value)">
                  {{ item.title }}
                </v-chip>
                <span v-else-if="index === 1" class="text-caption text-grey ml-1">
                  +{{ filterStatus.length - 1 }}
                </span>
              </template>
            </v-select>
          </v-col>
          <v-col cols="12" sm="6" md="3">
            <v-select
              v-model="filterCamera"
              label="Camera"
              :items="cameraFilterOptions"
              item-title="label"
              item-value="value"
              placeholder="All cameras"
              persistent-placeholder
              multiple
              clearable
              density="compact"
              variant="outlined"
              hide-details
            >
              <template #selection="{ item, index }">
                <v-chip v-if="index === 0" size="small">{{ item.title }}</v-chip>
                <span v-else-if="index === 1" class="text-caption text-grey ml-1">
                  +{{ filterCamera.length - 1 }}
                </span>
              </template>
            </v-select>
          </v-col>
          <v-col cols="12" sm="6" md="3">
            <v-select
              v-model="filterFilmStock"
              label="Film Stock"
              :items="filmStockFilterOptions"
              item-title="label"
              item-value="value"
              placeholder="All film stocks"
              persistent-placeholder
              multiple
              clearable
              density="compact"
              variant="outlined"
              hide-details
            >
              <template #selection="{ item, index }">
                <v-chip v-if="index === 0" size="small">{{ item.title }}</v-chip>
                <span v-else-if="index === 1" class="text-caption text-grey ml-1">
                  +{{ filterFilmStock.length - 1 }}
                </span>
              </template>
            </v-select>
          </v-col>
          <v-col cols="12" sm="6" md="3">
            <v-select
              v-model="filterDateRange"
              label="Date Added"
              :items="dateRangeOptions"
              item-title="label"
              item-value="value"
              density="compact"
              variant="outlined"
              hide-details
            />
          </v-col>
          <template v-if="filterDateRange === 'custom'">
            <v-col cols="12" sm="6" md="3">
              <v-text-field
                v-model="filterDateFrom"
                label="From"
                type="date"
                density="compact"
                variant="outlined"
                hide-details
                clearable
                @click:clear="filterDateFrom = ''"
              />
            </v-col>
            <v-col cols="12" sm="6" md="3">
              <v-text-field
                v-model="filterDateTo"
                label="To"
                type="date"
                density="compact"
                variant="outlined"
                hide-details
                clearable
                @click:clear="filterDateTo = ''"
              />
            </v-col>
          </template>
        </v-row>
      </v-expand-transition>
    </v-card>

    <!-- No rolls match filters -->
    <v-card v-if="filteredRolls.length === 0" class="pa-8 text-center">
      <v-icon size="64" color="grey">mdi-filter-remove-outline</v-icon>
      <p class="text-h6 mt-4">No rolls match your filters</p>
      <p class="text-body-2 text-grey">Try adjusting or clearing your filters.</p>
      <v-btn color="primary" variant="tonal" class="mt-4" @click="clearFilters">
        Clear filters
      </v-btn>
    </v-card>

    <!-- Mobile Card Layout -->
    <div v-else-if="mobile">
      <v-card v-for="roll in filteredRolls" :key="roll._id" class="mb-3">
        <v-card-item>
          <template #title>
            <div class="d-flex align-center justify-space-between">
              <span>{{ roll.filmStock?.make }} {{ roll.filmStock?.name }}</span>
              <div>
                <v-btn icon size="small" variant="text" @click="openEditDialog(roll)">
                  <v-icon size="small">mdi-pencil</v-icon>
                </v-btn>
                <v-btn icon size="small" variant="text" color="error" @click="confirmDelete(roll)">
                  <v-icon size="small">mdi-delete</v-icon>
                </v-btn>
              </div>
            </div>
          </template>
          <template #subtitle>
            <div>{{ roll.camera ? `${roll.camera.make} ${roll.camera.name}` : 'No camera' }}</div>
            <div>Added: {{ formatDate(roll.createdAt) }}</div>
          </template>
        </v-card-item>
        <v-card-text class="pt-0">
          <div class="d-flex flex-wrap gap-2 mb-2">
            <v-chip size="small" :color="getStatusColor(roll.status)">
              {{ roll.status }}
            </v-chip>
            <v-chip size="small" variant="outlined">
              {{ roll.frameCount }} frames
            </v-chip>
            <v-chip v-if="roll.shotAtIso" size="small" variant="outlined" color="primary">
              Shot @ ISO {{ roll.shotAtIso }}
            </v-chip>
          </div>
          <div class="text-caption text-grey">
            Loaded: {{ roll.dateLoaded ? formatDate(roll.dateLoaded) : '—' }}
          </div>
        </v-card-text>
      </v-card>
    </div>

    <!-- Desktop Table Layout -->
    <v-table v-else>
      <thead>
        <tr>
          <th>Film Stock</th>
          <th>Camera</th>
          <th>Status</th>
          <th>Frames</th>
          <th>Shot at ISO</th>
          <th>Date Loaded</th>
          <th class="text-right">Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="roll in filteredRolls" :key="roll._id">
          <td>
            <strong>{{ roll.filmStock?.make }} {{ roll.filmStock?.name }}</strong>
          </td>
          <td>{{ roll.camera ? `${roll.camera.make} ${roll.camera.name}` : '—' }}</td>
          <td>
            <v-chip size="small" :color="getStatusColor(roll.status)">
              {{ roll.status }}
            </v-chip>
          </td>
          <td>{{ roll.frameCount }}</td>
          <td>{{ roll.shotAtIso || '—' }}</td>
          <td>{{ roll.dateLoaded ? formatDate(roll.dateLoaded) : '—' }}</td>
          <td class="text-right">
            <v-btn icon size="small" variant="text" @click="openEditDialog(roll)">
              <v-icon>mdi-pencil</v-icon>
            </v-btn>
            <v-btn icon size="small" variant="text" color="error" @click="confirmDelete(roll)">
              <v-icon>mdi-delete</v-icon>
            </v-btn>
          </td>
        </tr>
      </tbody>
    </v-table>
    </template>

    <!-- Delete Confirmation Dialog -->
    <v-dialog v-model="deleteDialogOpen" max-width="400">
      <v-card>
        <v-card-title>Delete Roll?</v-card-title>
        <v-card-text>
          Are you sure you want to delete this film roll? This action cannot be undone.
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn variant="text" @click="deleteDialogOpen = false">Cancel</v-btn>
          <v-btn color="error" :loading="deleting" @click="deleteRoll">Delete</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- Film Roll Dialog -->
    <FilmRollDialog
      v-model="filmRollDialog"
      :film-stocks="sortedFilmStocks"
      :cameras="sortedCameras"
      :chemical-batches="chemicalBatches"
      :editing-roll="editingRoll"
      :saving="saving"
      :show-all-fields="true"
      @save="saveRoll"
    />
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, computed } from 'vue';
import { useDisplay } from 'vuetify';
import { 
  filmRollsApi, 
  filmStocksApi, 
  camerasApi, 
  chemicalBatchesApi,
  type FilmRoll, 
  type FilmRollInput,
  type FilmStock,
  type Camera,
  type ChemicalBatch
} from '@/services/api';
import FilmRollDialog from '../dialogs/FilmRollDialog.vue';

const display = useDisplay();
const mobile = computed(() => display.smAndDown.value);

const rolls = ref<FilmRoll[]>([]);
const filmStocks = ref<(FilmStock & { displayName: string })[]>([]);
const cameras = ref<(Camera & { displayName: string })[]>([]);
const chemicalBatches = ref<ChemicalBatch[]>([]);
const loading = ref(true);
const error = ref<string | null>(null);
const saving = ref(false);
const deleting = ref(false);

const filmRollDialog = ref(false);
const deleteDialogOpen = ref(false);
const editingRoll = ref<FilmRoll | null>(null);
const deletingRoll = ref<FilmRoll | null>(null);

// Filters (multi-select: an empty array means "all")
const DEFAULT_STATUSES = ['loaded'];
const filterCamera = ref<string[]>([]);
const filterFilmStock = ref<string[]>([]);
const filterStatus = ref<string[]>([...DEFAULT_STATUSES]);
type DateRange = 'year' | '6months' | 'all' | 'custom';
const filterDateRange = ref<DateRange>('year');
const filterDateFrom = ref<string>('');
const filterDateTo = ref<string>('');
const filtersExpanded = ref(false);

const statusOptions = [
  { label: 'Loaded', value: 'loaded' },
  { label: 'Shot', value: 'shot' },
  { label: 'Developed', value: 'developed' },
  { label: 'Scanned', value: 'scanned' },
];

const dateRangeOptions = [
  { label: 'Past year', value: 'year' },
  { label: 'Past 6 months', value: '6months' },
  { label: 'All time', value: 'all' },
  { label: 'Custom', value: 'custom' },
];

const cameraFilterOptions = computed(() =>
  cameras.value.map(c => ({ label: c.displayName, value: c._id }))
);

const filmStockFilterOptions = computed(() =>
  filmStocks.value.map(s => ({ label: s.displayName, value: s._id }))
);

const isDefaultStatus = computed(() =>
  filterStatus.value.length === DEFAULT_STATUSES.length &&
  DEFAULT_STATUSES.every(s => filterStatus.value.includes(s))
);

// Number of filter fields changed from their defaults
const activeFilterCount = computed(() => {
  let n = 0;
  if (filterCamera.value.length) n++;
  if (filterFilmStock.value.length) n++;
  if (!isDefaultStatus.value) n++;
  if (filterDateRange.value !== 'year') n++;
  return n;
});

const clearFilters = () => {
  filterCamera.value = [];
  filterFilmStock.value = [];
  filterStatus.value = [...DEFAULT_STATUSES];
  filterDateRange.value = 'year';
  filterDateFrom.value = '';
  filterDateTo.value = '';
};

// Lower bound for the date filter, applied to createdAt. null = no lower bound.
const dateCutoff = (): Date | null => {
  const now = new Date();
  if (filterDateRange.value === 'year') {
    const d = new Date(now);
    d.setFullYear(d.getFullYear() - 1);
    return d;
  }
  if (filterDateRange.value === '6months') {
    const d = new Date(now);
    d.setMonth(d.getMonth() - 6);
    return d;
  }
  if (filterDateRange.value === 'custom') {
    return filterDateFrom.value ? new Date(filterDateFrom.value) : null;
  }
  return null; // 'all'
};

// Upper bound (inclusive) for the custom date filter. null = no upper bound.
const dateUpperBound = (): Date | null => {
  if (filterDateRange.value === 'custom' && filterDateTo.value) {
    const d = new Date(filterDateTo.value);
    d.setHours(23, 59, 59, 999);
    return d;
  }
  return null;
};

const filteredRolls = computed(() => {
  const from = dateCutoff();
  const to = dateUpperBound();
  return rolls.value.filter((r) => {
    if (filterCamera.value.length && !filterCamera.value.includes(r.camera?._id ?? '')) return false;
    if (filterFilmStock.value.length && !filterFilmStock.value.includes(r.filmStock?._id ?? '')) return false;
    if (filterStatus.value.length && !filterStatus.value.includes(r.status)) return false;
    const created = new Date(r.createdAt);
    if (from && created < from) return false;
    if (to && created > to) return false;
    return true;
  });
});

// Usage counts derived from loaded rolls, used to sort dialog dropdowns.
const usageMap = (key: 'filmStock' | 'camera') => {
  const m = new Map<string, { count: number; lastUsed: number }>();
  for (const r of rolls.value) {
    const id = r[key]?._id;
    if (!id) continue;
    const when = new Date(r.dateLoaded || r.createdAt).getTime();
    const cur = m.get(id) ?? { count: 0, lastUsed: 0 };
    m.set(id, { count: cur.count + 1, lastUsed: Math.max(cur.lastUsed, when) });
  }
  return m;
};

const sortedFilmStocks = computed(() => {
  const u = usageMap('filmStock');
  return [...filmStocks.value].sort((a, b) => {
    const A = u.get(a._id) ?? { count: 0, lastUsed: 0 };
    const B = u.get(b._id) ?? { count: 0, lastUsed: 0 };
    return B.count - A.count || B.lastUsed - A.lastUsed;
  });
});

const sortedCameras = computed(() => {
  const u = usageMap('camera');
  return [...cameras.value].sort((a, b) => {
    const A = u.get(a._id) ?? { count: 0, lastUsed: 0 };
    const B = u.get(b._id) ?? { count: 0, lastUsed: 0 };
    return B.count - A.count || B.lastUsed - A.lastUsed;
  });
});

const fetchData = async () => {
  loading.value = true;
  error.value = null;
  try {
    const [rollsRes, stocksRes, camerasRes, batchesRes] = await Promise.all([
      filmRollsApi.getAll(),
      filmStocksApi.getAll(),
      camerasApi.getAll(),
      chemicalBatchesApi.getAll(),
    ]);
    rolls.value = rollsRes.data;
    filmStocks.value = stocksRes.data.map(s => ({ ...s, displayName: `${s.make} ${s.name}` }));
    cameras.value = camerasRes.data.map(c => ({ ...c, displayName: `${c.make} ${c.name}` }));
    chemicalBatches.value = batchesRes.data;
  } catch (err: any) {
    error.value = err.response?.data?.message || 'Failed to load data';
  } finally {
    loading.value = false;
  }
};

const openCreateDialog = () => {
  editingRoll.value = null;
  filmRollDialog.value = true;
};

const openEditDialog = (roll: FilmRoll) => {
  editingRoll.value = roll;
  filmRollDialog.value = true;
};

const saveRoll = async (filmRollData: FilmRollInput) => {
  saving.value = true;
  error.value = null;
  try {
    if (editingRoll.value) {
      await filmRollsApi.update(editingRoll.value._id, filmRollData);
    } else {
      await filmRollsApi.create(filmRollData);
    }
    filmRollDialog.value = false;
    editingRoll.value = null;
    await fetchData();
  } catch (err: any) {
    error.value = err.response?.data?.message || 'Failed to save roll';
  } finally {
    saving.value = false;
  }
};

const confirmDelete = (roll: FilmRoll) => {
  deletingRoll.value = roll;
  deleteDialogOpen.value = true;
};

const deleteRoll = async () => {
  if (!deletingRoll.value) return;

  deleting.value = true;
  error.value = null;
  try {
    await filmRollsApi.delete(deletingRoll.value._id);
    deleteDialogOpen.value = false;
    await fetchData();
  } catch (err: any) {
    error.value = err.response?.data?.message || 'Failed to delete roll';
  } finally {
    deleting.value = false;
  }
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

const formatDate = (dateString: string) => {
  return new Date(dateString).toLocaleDateString();
};

// Expose refresh method for parent component
const refresh = () => fetchData();
defineExpose({ refresh });

onMounted(fetchData);
</script>
