<template>
  <div class="filter-container">
    <div class="filter-field">
      <label class="filter-label">📸 Фото</label>
      <div class="photo-input-wrapper">
        <UInput
          type="file"
          accept="image/*"
          multiple
          @change="handlePhotoChange"
          class="photo-input"
          placeholder=""
        />
        <span class="photo-input-text">Добавить</span>
      </div>
    </div>

    <div class="filter-field">
      <label class="filter-label">🔲 Сетка</label>
      <select
        v-model="selectedGrid"
        @change="handleGridChange"
        class="grid-select"
        size="sm"
      >
        <option value="" disabled>Выберите сетку</option>
        <option value="2x2">2×2 Сетка</option>
        <option value="3x3">3×3 Сетка</option>
        <option value="3x4">3×4 Сетка</option>
        <option value="4x4">4×4 Сетка</option>
        <option value="4x5">4×5 Сетка</option>
        <option value="5x5">5×5 Сетка</option>
      </select>
    </div>

    <div class="filter-field">
      <label class="filter-label">⚡ Качество</label>
      <select
        v-model="selectedQuality"
        @change="handleQualityChange"
        class="quality-select"
      >
        <option value="" disabled>Выберите качество</option>
        <option value="draft">Черновик (72 DPI)</option>
        <option value="normal">Обычное (150 DPI)</option>
        <option value="high">Высокое (300 DPI)</option>
        <option value="ultra">Ультра (600 DPI)</option>
      </select>
    </div>

    <div class="filter-field">
      <label class="filter-label">🔄 Поворот</label>
      <button @click="handleRotate" class="rotate-button" type="button">
        Повернуть
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from "vue";

// Reactive state
const selectedGrid = ref("3x3");
const selectedQuality = ref("ultra");

// Emits for parent component communication
const emit = defineEmits([
  "photo-change",
  "grid-change",
  "quality-change",
  "rotate",
  "print",
]);

// Event handlers
const handlePhotoChange = (event) => {
  const files = Array.from(event.target.files || []);
  if (files.length > 0) {
    emit("photo-change", files);
  }
};

const handleGridChange = (value) => {
  console.log("Grid changed to:", value);
  emit("grid-change", value);
};

const handleQualityChange = (value) => {
  console.log("Quality changed to:", value);
  emit("quality-change", value);
};

const handleRotate = () => {
  console.log("Rotate clicked");
  emit("rotate");
};

const handlePrint = () => {
  console.log("Print clicked");
  emit("print");
};

// Watch for changes in the reactive values
watch(selectedGrid, (newValue) => {
  console.log("Grid watcher:", newValue);
  emit("grid-change", newValue);
});

watch(selectedQuality, (newValue) => {
  console.log("Quality watcher:", newValue);
  emit("quality-change", newValue);
});

// Expose values for parent component access
defineExpose({
  selectedGrid,
  selectedQuality,
});
</script>

<style scoped>
.filter-container {
  display: flex;
  flex-direction: row;
  gap: 1rem;
  padding: 1rem;
  border: 1px solid #e0e0e0;
  width: 100%;
  max-width: 800px;
  align-items: center;
  justify-content: center;
  background: #fafafa;
  border-radius: 6px;
  margin: 1rem auto;
}

.filter-field {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 160px;
  padding: 0.5rem;
}

.filter-label {
  font-weight: 500;
  color: #666;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.3px;
  margin-bottom: 0.5rem;
  padding: 0.25rem 0.5rem;
  background: #e8e8e8;
  color: #555;
  border-radius: 4px;
  width: 120px;
  text-align: center;
}

.photo-input-wrapper {
  position: relative;
  width: 140px;
  height: 32px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  padding: 6px 8px;
  font-size: 13px;
  color: #333;
  font-family: inherit;
}

.photo-input-wrapper:hover {
  border-color: #bbb;
  background: #f8f8f8;
}

.photo-input-wrapper:focus-within {
  border-color: #666;
  outline: none;
}

.photo-input {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  cursor: pointer;
  z-index: 2;
  margin: 0;
  padding: 0;
}

.photo-input-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  pointer-events: none;
  color: #666;
  font-size: 13px;
  font-weight: 500;
  z-index: 1;
  user-select: none;
}

.grid-select,
.quality-select {
  width: 140px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: white;
  height: 32px;
  padding: 6px 8px;
  font-size: 13px;
  color: #333;
  font-family: inherit;
}

.grid-select:hover,
.quality-select:hover {
  border-color: #bbb;
}

.grid-select:focus,
.quality-select:focus {
  border-color: #666;
  outline: none;
}

.rotate-button {
  width: 140px;
  height: 32px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: white;
  padding: 6px 8px;
  font-size: 13px;
  color: #333;
  font-family: inherit;
  cursor: pointer;
  transition: all 0.2s ease;
}

.rotate-button:hover {
  border-color: #bbb;
  background: #f8f8f8;
}

.rotate-button:focus {
  border-color: #666;
  outline: none;
}

.rotate-button:active {
  background: #f0f0f0;
}

.print-button {
  width: 140px;
  height: 32px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: white;
  padding: 6px 8px;
  font-size: 13px;
  color: #333;
  font-family: inherit;
  cursor: pointer;
  transition: all 0.2s ease;
}

.print-button:hover {
  border-color: #bbb;
  background: #f8f8f8;
}

.print-button:focus {
  border-color: #666;
  outline: none;
}

.print-button:active {
  background: #f0f0f0;
}

/* Responsive design */
@media (max-width: 768px) {
  .filter-container {
    flex-direction: column;
    gap: 0.75rem;
    padding: 0.75rem;
    max-width: 350px;
  }

  .filter-field {
    width: 200px;
    padding: 0.25rem;
  }

  .filter-label {
    width: 160px;
  }

  .photo-input,
  .grid-select,
  .quality-select {
    width: 180px;
  }
}

@media (max-width: 480px) {
  .filter-container {
    margin: 0 0.5rem 0.5rem 0.5rem;
    gap: 0.5rem;
  }

  .filter-field {
    width: 180px;
  }

  .filter-label {
    width: 140px;
  }

  .photo-input,
  .grid-select,
  .quality-select {
    width: 160px;
  }
}
</style>
