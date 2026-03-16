<template>
  <div class="pagination-wrapper" v-if="totalPages > 0">

    <!-- Info row -->
    <div class="pagination-info" v-if="showInfo">
      <span class="showing-text">
        Showing
        <strong>{{ startItem }}</strong>
        –
        <strong>{{ startItem + itemCount - 1 }}</strong>
        of <strong>{{ totalItems }}</strong> {{ itemLabel }}
      </span>

      <div class="items-per-page" v-if="showPageSize">
        <label for="page-size">Items per page:</label>
        <!--
          FIX: bind :value to the prop directly (not a local ref).
          On change, emit update:page-size with a plain Number so the parent
          can update its own ref and pass it back — keeping this component
          fully controlled and preventing the "stale limit" bug.
        -->
        <select
          id="page-size"
          :value="pageSize"
          @change="onPageSizeChange"
        >
          <option
            v-for="size in pageSizeOptions"
            :key="size"
            :value="size"
          >{{ size }}</option>
        </select>
      </div>
    </div>

    <!-- Page controls -->
    <div class="pagination-controls">
      <button
        v-if="showFirstLast"
        class="pagination-btn"
        :disabled="currentPage === 1"
        @click="goToPage(1)"
        title="First page"
      >
        <span class="btn-icon">⟪</span>
      </button>

      <button
        class="pagination-btn"
        :disabled="currentPage === 1"
        @click="goToPage(currentPage - 1)"
        title="Previous page"
      >
        <span class="btn-icon">‹</span>
        <span v-if="showLabels" class="btn-label">Previous</span>
      </button>

      <div class="page-numbers">
        <button
          v-if="displayPages[0] > 1"
          class="pagination-btn page-number"
          @click="goToPage(1)"
        >1</button>

        <span v-if="displayPages[0] > 2" class="pagination-ellipsis">…</span>

        <button
          v-for="page in displayPages"
          :key="page"
          :class="['pagination-btn', 'page-number', { active: currentPage === page }]"
          @click="goToPage(page)"
        >{{ page }}</button>

        <span
          v-if="displayPages[displayPages.length - 1] < totalPages - 1"
          class="pagination-ellipsis"
        >…</span>

        <button
          v-if="displayPages[displayPages.length - 1] < totalPages"
          class="pagination-btn page-number"
          @click="goToPage(totalPages)"
        >{{ totalPages }}</button>
      </div>

      <button
        class="pagination-btn"
        :disabled="currentPage === totalPages"
        @click="goToPage(currentPage + 1)"
        title="Next page"
      >
        <span v-if="showLabels" class="btn-label">Next</span>
        <span class="btn-icon">›</span>
      </button>

      <button
        v-if="showFirstLast"
        class="pagination-btn"
        :disabled="currentPage === totalPages"
        @click="goToPage(totalPages)"
        title="Last page"
      >
        <span class="btn-icon">⟫</span>
      </button>
    </div>

    <!-- Jump to page -->
    <div class="jump-to-page" v-if="showJumpTo">
      <label for="jump-page">Go to page:</label>
      <input
        type="number"
        id="jump-page"
        :min="1"
        :max="totalPages"
        v-model.number="jumpToPageNumber"
        @keyup.enter="handleJumpToPage"
      />
      <button class="pagination-btn btn-jump" @click="handleJumpToPage">Go</button>
    </div>

  </div>
</template>

<script setup>
import { ref, computed, watch, defineEmits, defineProps } from 'vue';

const props = defineProps({
  /** Current page — controlled via v-model */
  modelValue: {
    type: Number,
    required: true,
    validator: (v) => v >= 1
  },
  /** Total items across ALL pages (from server) */
  totalItems: {
    type: Number,
    required: true,
    validator: (v) => v >= 0
  },
  /**
   * Items per page.
   * IMPORTANT: this must be the parent's authoritative value.
   * The component never stores its own copy — it is fully controlled.
   */
  pageSize: {
    type: Number,
    default: 10,
    validator: (v) => v > 0
  },
  /**
   * The actual number of items rendered on the current page.
   * Pass items.length from the parent — this reflects what the server
   * actually returned, not a calculation that races with pageSize changes.
   * Defaults to pageSize so the component works without this prop.
   */
  itemCount: {
    type: Number,
    default: null
  },
  pageSizeOptions: {
    type: Array,
    default: () => [5, 10, 20, 50]
  },
  maxVisiblePages: {
    type: Number,
    default: 5
  },
  showFirstLast: { type: Boolean, default: false },
  showLabels:    { type: Boolean, default: false },
  showInfo:      { type: Boolean, default: true  },
  showPageSize:  { type: Boolean, default: true  },
  showJumpTo:    { type: Boolean, default: false },
  itemLabel:     { type: String,  default: 'items' }
});

const emit = defineEmits(['update:modelValue', 'update:page-size', 'page-change']);

// currentPage is a computed r/w alias for the v-model prop
const currentPage = computed({
  get: () => props.modelValue,
  set: (val) => emit('update:modelValue', val)
});

// totalPages derived purely from props — no local state
const totalPages = computed(() =>
  Math.max(1, Math.ceil(props.totalItems / props.pageSize))
);

const startItem = computed(() => {
  if (props.totalItems === 0) return 0;
  return (currentPage.value - 1) * props.pageSize + 1;
});

/*
 * itemCount: how many records the server actually returned for this page.
 * Using this instead of (currentPage * pageSize) prevents the display
 * from briefly showing wrong numbers when pageSize changes but the server
 * hasn't responded yet.
 */
const itemCount = computed(() => {
  if (props.totalItems === 0) return 0;
  // Use the real rendered count if the parent passed it, otherwise
  // fall back to min(pageSize, remaining items) as a safe estimate.
  if (props.itemCount !== null) return props.itemCount;
  return Math.min(props.pageSize, props.totalItems - (currentPage.value - 1) * props.pageSize);
});

const displayPages = computed(() => {
  const total   = totalPages.value;
  const current = currentPage.value;
  const max     = props.maxVisiblePages;

  if (total <= max) {
    return Array.from({ length: total }, (_, i) => i + 1);
  }

  const half  = Math.floor(max / 2);
  let start   = Math.max(current - half, 1);
  let end     = Math.min(start + max - 1, total);

  if (end === total) start = Math.max(total - max + 1, 1);

  return Array.from({ length: end - start + 1 }, (_, i) => start + i);
});

// Jump-to-page local input (only UI state — safe to keep local)
const jumpToPageNumber = ref(props.modelValue);
watch(() => props.modelValue, (val) => { jumpToPageNumber.value = val; });

// ── Methods ───────────────────────────────────────────────────────────────────

const goToPage = (page) => {
  if (page < 1 || page > totalPages.value || page === currentPage.value) return;
  currentPage.value = page;
  emit('page-change', page);
};

/**
 * FIX: parse to Number immediately so the parent always receives a plain
 * integer, never a string or array. The parent updates its own ref and
 * passes it back via :page-size, keeping a single source of truth.
 */
const onPageSizeChange = (event) => {
  const newSize = Number(event.target.value);
  if (!newSize || newSize < 1) return;
  emit('update:page-size', newSize);
};

const handleJumpToPage = () => {
  const page = jumpToPageNumber.value;
  if (page >= 1 && page <= totalPages.value) {
    goToPage(page);
  } else {
    jumpToPageNumber.value = currentPage.value;
  }
};
</script>

<style scoped>
.pagination-wrapper {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-top: 30px;
  padding-top: 20px;
  border-top: 1px solid #dee2e6;
}

.pagination-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
  font-size: 14px;
  color: #6c757d;
}

.showing-text { font-weight: 500; }

.items-per-page {
  display: flex;
  align-items: center;
  gap: 8px;
}
.items-per-page label { font-size: 14px; color: #495057; }
.items-per-page select {
  padding: 6px 12px;
  border: 1px solid #dee2e6;
  border-radius: 4px;
  font-size: 14px;
  background: white;
  cursor: pointer;
  transition: all 0.2s;
}
.items-per-page select:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.pagination-controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.page-numbers {
  display: flex;
  gap: 4px;
  align-items: center;
}

.pagination-btn {
  min-width: 38px;
  height: 38px;
  padding: 8px 12px;
  border: 1px solid #dee2e6;
  background: white;
  color: #495057;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.2s;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
}
.pagination-btn:hover:not(:disabled):not(.active) {
  background: #f8f9fa;
  border-color: #667eea;
  color: #667eea;
}
.pagination-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
  background: #f8f9fa;
}
.pagination-btn.active {
  background: #667eea;
  color: white;
  border-color: #667eea;
}
.pagination-btn.page-number { min-width: 38px; }
.btn-icon  { font-size: 16px; line-height: 1; }
.btn-label { font-size: 14px; }

.pagination-ellipsis {
  padding: 0 8px;
  color: #6c757d;
  font-weight: bold;
}

.jump-to-page {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  font-size: 14px;
}
.jump-to-page label { color: #495057; font-weight: 500; }
.jump-to-page input {
  width: 70px;
  padding: 6px 12px;
  border: 1px solid #dee2e6;
  border-radius: 4px;
  font-size: 14px;
  text-align: center;
}
.jump-to-page input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}
.btn-jump {
  padding: 6px 16px;
  background: #667eea;
  color: white;
  border-color: #667eea;
}
.btn-jump:hover:not(:disabled) {
  background: #5568d3;
  border-color: #5568d3;
}

/* Remove number spinners */
.jump-to-page input[type='number']::-webkit-inner-spin-button,
.jump-to-page input[type='number']::-webkit-outer-spin-button { -webkit-appearance: none; margin: 0; }
.jump-to-page input[type='number'] { -moz-appearance: textfield; }

@media (max-width: 768px) {
  .pagination-info { flex-direction: column; align-items: flex-start; }
  .pagination-controls { width: 100%; overflow-x: auto; padding: 10px 0; }
  .pagination-btn .btn-label { display: none; }
  .jump-to-page { width: 100%; }
}
@media (max-width: 480px) {
  .pagination-btn { min-width: 32px; height: 32px; padding: 6px 10px; font-size: 13px; }
  .page-numbers { gap: 2px; }
  .pagination-controls { gap: 4px; }
}
</style>