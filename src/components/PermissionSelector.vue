<template>
  <div v-if="permissions.read">
    <!-- ERROR STATE -->
    <div v-if="state == 'error'" class="q-pa-lg text-center text-red-3">
      <div><q-icon size="lg" name="fas fa-bomb"></q-icon></div>
      <div class="text-h6">ERRO!</div>
      <div class="text-caption">
        <b>{{ error.response?.status ?? '' }}</b>
        {{ error.response?.statusText ?? '' }}
      </div>
      <small>Favor entrar em contato com o administrador do sistema.</small>
    </div>

    <!-- EMPTY STATE -->
    <div v-else-if="state == 'empty'" class="q-pa-lg text-center text-grey-8">
      <div><q-icon size="lg" name="far fa-folder-open"></q-icon> *</div>
      <div class="text-h6">Nenhuma Permissão disponível.</div>
    </div>

    <!-- LOADING STATE -->
    <div v-else-if="state == 'loading'" class="q-pa-lg text-center text-grey-8">
      <div><q-spinner-gears size="lg" /></div>
      <div class="text-caption">Carregando...</div>
    </div>

    <!-- READY STATE -->
    <div v-else-if="state == 'ready'" class="row">
      <div v-for="(column, index) in optionColumns" :key="index" class="col-12 col-md-4">
        <q-option-group :disable="props.readonly || !permissions.manage" v-model="selectedPermissions" :options="column"
          :color="props.color" type="checkbox" />
      </div>
    </div>
    <Confirm ref="ConfirmRef" />
  </div>
</template>

<script setup>
// IMPORTS
import { ref, onMounted, computed, getCurrentInstance, watch, nextTick } from 'vue'
import ENDPOINTS from '../ENDPOINTS'


// INITIALIZATION
const emit = defineEmits([
  'iam-permission-selector-fetchlist-before',
  'iam-permission-selector-fetchlist-after',
  'iam-permission-selector-fetchlist-error',
  'iam-permission-selector-save-before',
  'iam-permission-selector-save-after',
  'iam-permission-selector-save-error',
])
const props = defineProps({
  readonly: Boolean,
  color: {
    type: String,
    default: 'primary'
  },
  ProfileKey: {
    type: String,
    required: true
  }
})
defineExpose({
  getProfileKey: () => props.ProfileKey,
  reload,
  save
})
onMounted(async () => {
  await fetchProfilePermissions()
})


// MODEL
const selectedPermissions = defineModel({
  type: Array,
  default: () => []
})


// VARS
var watcherLock = false
const profilePermissions = ref([])
const isLoading = ref(true)
const error = ref(null)
const requiredPermissions = [
  'iam.users.read',
  'iam.users.manage',
]
const parentsIndex = ref({})
const childrenIndex = ref({})
const ConfirmRef = ref({})


// COMPUTED
const options = computed(() => profilePermissions.value.map(p => ({
  label: p.ds_title,
  value: p.ds_tag
})))
const COLUMN_COUNT = 3
const optionColumns = computed(() => {
  const perColumn = Math.ceil(options.value.length / COLUMN_COUNT)
  const columns = []
  for (let i = 0; i < COLUMN_COUNT; i++)
    columns.push(options.value.slice(i * perColumn, (i + 1) * perColumn))
  return columns
})
const state = computed(() => {
  switch (true) {
    case isLoading.value:
      return 'loading';
    case error.value:
      return 'error';
    case options.value.length < 1:
      return 'empty';
    default:
      return 'ready';
  }
})
const permissions = computed(() => ({
  read: getService('iam/permissions').requireAny(requiredPermissions),
  manage: getService('iam/permissions').requireAll(requiredPermissions[1])
}))


// WATCHERS
watch(() => [...selectedPermissions.value], (newVal, oldVal) => {
  if (watcherLock) {
    watcherLock = false
    return
  }

  const added = newVal.filter(v => !oldVal.includes(v))
  const removed = oldVal.filter(v => !newVal.includes(v))

  if (added.length) onAdd(added, oldVal)
  if (removed.length) onRemove(removed, oldVal)
})


// FUNCTIONS
const getService = getCurrentInstance().appContext.config.globalProperties.$getService;
const moduleExists = getCurrentInstance().appContext.config.globalProperties.$moduleExists;
function storeParentingIndexes(p) {
  // 1. index parents:
  for (let i = 0; i < p.parents.length; i++) {
    let parent = p.parents[i]
    if (!parentsIndex.value.hasOwnProperty(parent)) {
      parentsIndex.value[parent] = []
    }
    parentsIndex.value[parent].push(p.ds_tag)
  }

  childrenIndex.value[p.ds_tag] = p.parents
}
async function fetchProfilePermissions() {
  isLoading.value = true
  emit('iam-permission-selector-fetchlist-before', props.ProfileKey)

  try {
    // Fetch profilePermissions
    const { data } = await getService('toolcase/http').get(`${ENDPOINTS.PROFILES.PERMISSION}/${props.ProfileKey}`)
    profilePermissions.value = data

    // Index permission relationships and collect the profile's current selection.
    const attachedPermissions = []
    for (let i = 0; i < data.length; i++) {
      const p = data[i];
      if (p.attached == 'Y')
        attachedPermissions.push(p.ds_tag)

      if (p.parents.length)
        storeParentingIndexes(p)
    }

    // Hydration is not a user change and should not trigger dependency prompts.
    watcherLock = true
    try {
      selectedPermissions.value = attachedPermissions
      await nextTick()
    } finally {
      watcherLock = false
    }

    // emits list fetching ending event
    emit('iam-permission-selector-fetchlist-after', data)
  } catch (e) {
    error.value = e
    console.error("An error has occurred on the attempt to retrieve profile's permissions.", e)
    toastError(e)
    emit('iam-permission-selector-fetchlist-error', e)
  } finally {
    isLoading.value = false
  }
}
async function reload() {
  await fetchProfilePermissions()
}
async function save() {
  isLoading.value = true
  emit('iam-permission-selector-save-before', selectedPermissions.value)

  try {
    const payload = { permission_tags: selectedPermissions.value }
    const response = await getService('toolcase/http').put(`${ENDPOINTS.PROFILES.PERMISSION}/${props.ProfileKey}`, payload)
    emit('iam-permission-selector-save-after', response)
  } catch (e) {
    console.error("An error has occurred on the attempt to save profile's permissions.", e)
    emit('iam-permission-selector-save-error', e)
    throw e
  } finally {
    isLoading.value = false
  }
}
async function onAdd(addList, oldVal) {
  const selected = new Set(selectedPermissions.value)
  const visited = new Set(addList)
  const pending = [...addList]
  const parentsToAdd = new Set()

  while (pending.length) {
    const childTag = pending.pop()
    const parents = childrenIndex.value[childTag] ?? []

    for (const parent of parents) {
      if (visited.has(parent)) continue

      visited.add(parent)
      pending.push(parent)

      if (!selected.has(parent)) {
        parentsToAdd.add(parent)
      }
    }
  }

  if (parentsToAdd.size) {
    const confirmChange = await ConfirmRef.value.ask(
      "Adicionar permissões necessárias?",
      'positive',
      "A(s) permissão(ões) adicionada(s) dependem de outras permissões. Ao adicionar aquelas, estas outras serão adicionadas automaticamente."
    )

    if (!confirmChange) {
      watcherLock = true
      selectedPermissions.value = [...oldVal]
      return
    }

    selectedPermissions.value = [
      ...selectedPermissions.value,
      ...parentsToAdd
    ]
  }
}
async function onRemove(removeList, oldVal) {
  const selected = new Set(selectedPermissions.value)
  const visited = new Set(removeList)
  const pending = [...removeList]
  const childrenToRemove = new Set()

  while (pending.length) {
    const parentTag = pending.pop()
    const children = parentsIndex.value[parentTag] ?? []

    for (const child of children) {
      if (visited.has(child)) continue

      visited.add(child)

      if (selected.has(child)) {
        childrenToRemove.add(child)
        pending.push(child)
      }
    }
  }

  if (childrenToRemove.size) {
    const confirmChange = await ConfirmRef.value.ask(
      "Remover permissões dependentes?",
      'negative',
      "A(s) permissão(ões) removida(s) possuem outras dependentes. Se remover aquelas, estas outras serão removidas automaticamente."
    )

    if (!confirmChange) {
      watcherLock = true
      selectedPermissions.value = [...oldVal]
      return
    }

    selectedPermissions.value = selectedPermissions.value.filter(
      p => !childrenToRemove.has(p)
    )
  }
}
function toastError(error) {
  if (moduleExists('toolcase'))
    getService('toolcase/utils').notifyError(error)

}
</script>