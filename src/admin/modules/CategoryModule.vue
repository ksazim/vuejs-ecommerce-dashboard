<template>
  <div class="dashboard">
    <div class="container">
      <!-- Header -->
      <div class="header">
        <h1>Category Management</h1>
        <button class="add-btn" @click="openCreateModal">Add New Category</button>
      </div>

      <!-- Filter Panel Component -->
      <FilterPanel
        title="Search & Filter"
        :fields="filterFields"
        v-model="searchFilters"
        @submit="handleSearch"
        @reset="handleReset"
      />

      <!-- Loading State -->
      <div v-if="isLoading && !items.length" class="loading-container">
        <div class="spinner-large"></div>
        <p>Loading categories...</p>
      </div>

      <!-- Error State -->
      <div v-else-if="hasError && !items.length" class="error-container">
        <div class="error-icon">⚠️</div>
        <h3>Failed to Load Categories</h3>
        <p>{{ errorMessage }}</p>
        <button class="retry-btn" @click="loadData">Retry</button>
      </div>

      <!-- DataTable Component -->
      <div v-else class="table-container">
        <DataTable
          :data="paginatedData"
          :columns="tableColumns"
          :actions="tableActions"
          result-label="categories"
          @action="handleAction"
          @sort="handleSort"
        >
          <!-- Custom slot for icon column -->
          <template #cell-icon="{ value }">
            <img v-if="value" :src="baseUrl + '/' + value" alt="icon" class="category-icon" />
            <span v-else class="no-icon">—</span>
          </template>

          <!-- Custom slot for parent category -->
          <template #cell-category_id="{ value }">
            <span class="parent-badge" v-if="value">{{ getCategoryName(value) }}</span>
            <span v-else class="no-parent">Root</span>
          </template>
        </DataTable>

        <!-- Pagination Component -->
        <!-- <Pagination
          v-model="currentPage"
          :total-items="filteredData.length"
          :page-size="itemsPerPage"
          :page-size-options="[5, 10, 20, 50]"
          item-label="categories"
          :show-first-last="true"
          :show-jump-to="true"
          @update:page-size="handlePageSizeChange"
          @page-change="handlePageChange"
        /> -->
      </div>
    </div>

    <!-- Create/Edit Modal -->
    <BaseModal
      v-model="showFormModal"
      :mode="modalMode"
      entity-name="category"
      :fields="formFields"
      :initial-data="selectedItem"
      :on-submit="handleFormSubmit"
      size="large"
      @success="handleModalSuccess"
      @error="handleModalError"
    />

    <!-- Delete Confirmation Modal -->
    <BaseModal
      v-model="showDeleteModal"
      mode="delete"
      entity-name="category"
      :initial-data="selectedItem"
      :on-submit="handleDeleteSubmit"
      delete-message="This category will be permanently removed from the system."
      @success="handleDeleteSuccess"
      @error="handleModalError"
    />

    <!-- View Modal -->
    <BaseModal
      v-model="showViewModal"
      mode="view"
      entity-name="category"
      :fields="formFields"
      :initial-data="selectedItem"
      size="large"
    />

    <!-- Notification Modal -->
    <NotificationModal
      v-model="notification.show"
      :type="notification.type"
      :title="notification.title"
      :message="notification.message"
      :details="notification.details"
      :list="notification.list"
      :confirm-label="notification.confirmLabel"
      :auto-close="notification.autoClose"
    />
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue';
import { useCrudStore } from '@/store/crud';
import FilterPanel from './components/FilterComponent.vue';
import DataTable from './components/TableComponent.vue';
// import Pagination from './components/PaginationComponent.vue';
import BaseModal from './components/ActionModalComponent.vue';
import NotificationModal from './components/NotificationModal.vue';

// Store
const crudStore = useCrudStore();
const baseUrl = process.env.VUE_APP_BASE_URL

// Modal states
const showFormModal = ref(false);
const showDeleteModal = ref(false);
const showViewModal = ref(false);
const modalMode = ref('create');
const selectedItem = ref({});

// All categories (for parent category lookup)
const allCategories = ref([]);

// Notification state
const notification = ref({
  show: false,
  type: 'success',
  title: '',
  message: '',
  details: '',
  list: [],
  confirmLabel: 'OK',
  autoClose: 0
});

const showNotification = (type, message, options = {}) => {
  notification.value = {
    show: true,
    type,
    message,
    title: options.title || '',
    details: options.details || '',
    list: options.list || [],
    confirmLabel: options.confirmLabel || 'OK',
    autoClose: options.autoClose || 0
  };
};

// Computed properties from store
const items = computed(() => crudStore.getAllItems);
const isLoading = computed(() => crudStore.isLoading);
const hasError = computed(() => crudStore.hasError);
const errorMessage = computed(() => crudStore.getError?.message || 'An error occurred');

// Helper: get parent category name by ID
const getCategoryName = (id) => {
  const cat = allCategories.value.find(c => c.id == id);
  return cat ? cat.name : `#${id}`;
};

// Search and pagination state
const searchFilters = ref({
  search: '',
  status: '',
  date: ''
});

const currentPage = ref(1);
const itemsPerPage = ref(10);
const sortConfig = ref({ by: 'created_at', order: 'desc' });

// Form fields configuration
const formFields = computed(() => [
  {
    name: 'name',
    label: 'Category Name',
    type: 'text',
    required: true,
    placeholder: 'Enter category name...',
    description: 'The name of the category as it will appear to users'
  },
  {
    name: 'category_id',
    label: 'Parent Category',
    type: 'select',
    required: false,
    placeholder: 'None (Root Category)',
    options: allCategories.value.map(c => ({ value: c.id, label: c.name }))
  },
  {
    name: 'icon',
    label: 'Icon',
    type: 'file',
    required: false,
    accept: 'image/*'
  },
  {
    name: 'order',
    label: 'Display Order',
    type: 'number',
    required: false,
    placeholder: 'Enter display order...'
  },
  {
    name: 'status',
    label: 'Status',
    type: 'radio',
    required: true,
    default: 'active',
    options: [
      { value: 'active', label: 'Active' },
      { value: 'inactive', label: 'Inactive' }
    ]
  }
]);

// Filter fields configuration
const filterFields = [
  {
    name: 'search',
    label: 'Category Name',
    type: 'text',
    placeholder: 'Search by name...'
  },
  {
    name: 'status',
    label: 'Status',
    type: 'select',
    placeholder: 'All Status',
    options: [
      { value: 'active', label: 'Active' },
      { value: 'inactive', label: 'Inactive' }
    ]
  },
  {
    name: 'date',
    label: 'Date',
    type: 'date'
  }
];

// Table columns configuration
const tableColumns = [
  {
    key: 'id',
    label: 'ID',
    sortable: true
  },
  {
    key: 'name',
    label: 'Category Name',
    sortable: true
  },
  {
    key: 'icon',
    label: 'Icon',
    type: 'custom',
    sortable: false,
    width: '80px'
  },
  {
    key: 'category_id',
    label: 'Parent Category',
    type: 'custom',
    sortable: false
  },
  {
    key: 'order',
    label: 'Order',
    sortable: true
  },
  {
    key: 'status',
    label: 'Status',
    type: 'status',
    sortable: true
  },
  {
    key: 'actions',
    label: 'Actions',
    type: 'actions',
    align: 'center'
  }
];

const tableActions = [
  { name: 'view',   label: 'View',   class: 'btn-view'   },
  { name: 'edit',   label: 'Edit',   class: 'btn-edit'   },
  { name: 'delete', label: 'Delete', class: 'btn-delete' }
];

// Computed — client-side filtered data
const filteredData = computed(() => {
  let filtered = items.value.filter(item => {
    const matchesName = !searchFilters.value.search ||
      item.name.toLowerCase().includes(searchFilters.value.search.toLowerCase());

    const matchesStatus = !searchFilters.value.status ||
      item.status === searchFilters.value.status;

    const matchesDate = !searchFilters.value.date ||
      item.created_at?.startsWith(searchFilters.value.date);

    return matchesName && matchesStatus && matchesDate;
  });

  if (sortConfig.value.by) {
    filtered.sort((a, b) => {
      const aVal = a[sortConfig.value.by];
      const bVal = b[sortConfig.value.by];
      if (aVal < bVal) return sortConfig.value.order === 'asc' ? -1 : 1;
      if (aVal > bVal) return sortConfig.value.order === 'asc' ? 1 : -1;
      return 0;
    });
  }

  return filtered;
});

// Computed — paginated data
const paginatedData = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage.value;
  return filteredData.value.slice(start, start + itemsPerPage.value);
});

// Load categories from API
const loadData = async () => {
  crudStore.clearError();

  const params = {
    page: currentPage.value,
    limit: itemsPerPage.value
  };

  if (searchFilters.value.search)  params.search = searchFilters.value.search;
  if (searchFilters.value.status)  params.status = searchFilters.value.status;
  if (searchFilters.value.date)    params.date   = searchFilters.value.date;
  if (sortConfig.value.by) {
    params.sort_by    = sortConfig.value.by;
    params.sort_order = sortConfig.value.order;
  }

  const result = await crudStore.fetchAll('/admin/categries', params);

  if (!result.success) {
    showNotification('error', 'Failed to load categories', {
      details: result.error.message || 'Please try again later.'
    });
  } else {
    // Cache all categories for parent label lookup
    allCategories.value = result.data?.list ?? items.value;
  }
};

// Modal handlers
const openCreateModal = () => {
  modalMode.value = 'create';
  selectedItem.value = {};
  showFormModal.value = true;
};

const openEditModal = async (item) => {
  const result = await crudStore.fetchById('/admin/categries/', item.id);
  if (result.success) {
    modalMode.value = 'edit';
    selectedItem.value = { ...result.data };
    showFormModal.value = true;
  } else {
    showNotification('error', 'Failed to load category details', {
      details: result.error.message
    });
  }
};

const openDeleteModal = (item) => {
  selectedItem.value = { ...item };
  showDeleteModal.value = true;
};

const openViewModal = async (item) => {
  const result = await crudStore.fetchById('/admin/categries/', item.id);
  if (result.success) {
    selectedItem.value = { ...result.data };
    showViewModal.value = true;
  } else {
    showNotification('error', 'Failed to load category details', {
      details: result.error.message
    });
  }
};

// Form submit handler (create / edit)
const handleFormSubmit = async (data, mode, initialData) => {
  let formData;

  if (data instanceof FormData) {
    formData = data;
  } else {
    formData = new FormData();
    Object.entries(data).forEach(([key, value]) => {
      if (value !== null && value !== undefined && value !== '') {
        formData.append(key, value instanceof File ? value : String(value));
      }
    });
  }

  let result;

  if (mode === 'create') {
    result = await crudStore.create('/admin/categries', formData);
  } else {
    // Laravel PUT via POST + _method spoofing
    formData.append('_method', 'PUT');
    result = await crudStore.post(`/admin/categries/${initialData.id}`, formData);
  }

  if (!result.success) {
    throw new Error(result.error.message);
  }

  return result.data;
};

// Delete submit handler
const handleDeleteSubmit = async (data) => {
  const result = await crudStore.delete('/admin/categries/', data.id);
  if (!result.success) throw new Error(result.error.message);
  return result.data;
};

// Success handlers
const handleModalSuccess = ({ data, mode }) => {
  const label = data?.name || 'The category';
  const msg   = mode === 'create'
    ? `${label} has been added successfully.`
    : `Changes to ${label} have been saved.`;

  showNotification('success', `Category ${mode === 'create' ? 'created' : 'updated'} successfully!`, {
    details: msg,
    autoClose: 3000
  });

  loadData();
};

const handleDeleteSuccess = () => {
  showNotification('success', 'Category deleted successfully!', {
    details: 'The category has been permanently removed.',
    autoClose: 3000
  });
  loadData();
};

// Error handler
const handleModalError = ({ error }) => {
  let errorList = [];
  let errorDetails = '';

  if (error.response?.data?.errors) {
    errorDetails = 'Please check the following fields:';
    errorList = Object.entries(error.response.data.errors).map(
      ([field, messages]) => `${field}: ${Array.isArray(messages) ? messages.join(', ') : messages}`
    );
  }

  showNotification('error', error.message || 'An unexpected error occurred.', {
    details: errorDetails || 'Please check your input and try again.',
    list: errorList
  });
};

// Search / filter handlers
const handleSearch = () => {
  currentPage.value = 1;
  loadData();
  showNotification('info', 'Search filters applied', {
    details: `Found ${filteredData.value.length} category(s) matching your criteria.`,
    autoClose: 2000
  });
};

const handleReset = () => {
  searchFilters.value = { search: '', status: '', date: '' };
  currentPage.value = 1;
  loadData();
  showNotification('info', 'Filters reset', {
    details: 'All filters have been cleared.',
    autoClose: 2000
  });
};

const handleSort = (sortData) => {
  sortConfig.value = sortData;
  loadData();
};

const handleAction = ({ action, row }) => {
  const map = { view: openViewModal, edit: openEditModal, delete: openDeleteModal };
  map[action]?.(row);
};

// const handlePageChange     = (page)    => { currentPage.value  = page;    loadData(); };
// const handlePageSizeChange = (newSize) => { itemsPerPage.value = newSize; currentPage.value = 1; loadData(); };

onMounted(() => loadData());
onBeforeUnmount(() => crudStore.clearCurrentItem());
</script>

<style scoped>
.dashboard {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  min-height: 100vh;
  background: #f0f2f5;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  background: white;
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

.header {
  background: #1d283a;
  color: white;
  padding: 30px 40px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header h1 {
  font-size: 28px;
  font-weight: 600;
  margin: 0;
}

.add-btn {
  background: white;
  color: #667eea;
  border: none;
  padding: 12px 24px;
  border-radius: 6px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all 0.3s ease;
}

.add-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.add-btn::before {
  content: '+';
  font-size: 20px;
  font-weight: bold;
}

/* Loading */
.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 80px 40px;
  text-align: center;
}

.spinner-large {
  width: 60px;
  height: 60px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #667eea;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin-bottom: 20px;
}

@keyframes spin {
  0%   { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.loading-container p {
  font-size: 16px;
  color: #6c757d;
  margin: 0;
}

/* Error */
.error-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 80px 40px;
  text-align: center;
}

.error-icon   { font-size: 64px; margin-bottom: 20px; }
.error-container h3 { font-size: 24px; color: #dc3545; margin: 0 0 10px; }
.error-container p  { font-size: 16px; color: #6c757d; margin: 0 0 20px; }

.retry-btn {
  padding: 12px 32px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.retry-btn:hover {
  background: #5568d3;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

/* Table */
.table-container { padding: 40px; }

/* Category icon */
.category-icon {
  width: 40px;
  height: 40px;
  object-fit: cover;
  border-radius: 6px;
  border: 1px solid #e9ecef;
}

.no-icon { color: #adb5bd; font-size: 18px; }

/* Parent badge */
.parent-badge {
  display: inline-block;
  padding: 3px 10px;
  background: #e8eafd;
  color: #4a5ae8;
  border-radius: 12px;
  font-size: 13px;
  font-weight: 500;
}

.no-parent {
  color: #adb5bd;
  font-size: 13px;
  font-style: italic;
}

/* Responsive */
@media (max-width: 768px) {
  .header {
    flex-direction: column;
    gap: 20px;
    text-align: center;
  }

  .table-container,
  .loading-container,
  .error-container {
    padding: 20px;
  }

  .dashboard { padding: 10px; }
}
</style>