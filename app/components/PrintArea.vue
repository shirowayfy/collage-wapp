<template>
  <div class="print-area-container" ref="containerRef">
    <div class="print-area" :style="printAreaStyle">
      <div class="grid-container" :style="gridContainerStyle">
        <div
          v-for="(image, index) in displayImages"
          :key="index"
          class="grid-item"
          :style="getGridItemStyle(index)"
        >
          <img
            v-if="image"
            :src="image"
            :alt="`Image ${index + 1}`"
            class="grid-image"
            @load="onImageLoad"
            @error="onImageError"
          />
          <div v-else class="placeholder">
            <!-- Empty placeholder -->
          </div>
        </div>
      </div>

      <!-- Hidden high-quality render area for actual printing -->
      <div class="hidden-print-area" :style="hiddenPrintAreaStyle">
        <div class="grid-container" :style="gridContainerStyle">
          <div
            v-for="(image, index) in limitedImages"
            :key="`hidden-${index}`"
            class="grid-item"
            :style="getGridItemStyle(index)"
          >
            <img
              v-if="image"
              :src="image"
              :alt="`Image ${index + 1}`"
              class="grid-image"
            />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, ref, watch, onMounted, nextTick } from "vue";

// Props
const props = defineProps({
  images: {
    type: Array,
    default: () => [],
  },
  gridLayout: {
    type: String,
    default: "3x3",
  },
  printQuality: {
    type: String,
    default: "normal",
  },
  rotationAngle: {
    type: Number,
    default: 0,
  },
});

// Reactive state
const loadedImages = ref(0);
const totalImages = ref(0);
const containerRef = ref(null);
const containerWidth = ref(0);

// A4 aspect ratio constant (width:height = 1:1.414)
const A4_ASPECT_RATIO = 1.414;

// Computed properties for responsive dimensions
const displayDimensions = computed(() => {
  const maxWidth = 800; // Maximum width constraint
  const width = Math.min(containerWidth.value || 794, maxWidth); // fallback to default A4 width, capped at maxWidth
  const height = Math.round(width * A4_ASPECT_RATIO);
  return { width, height };
});

// Computed properties for actual print dimensions
const actualPrintDimensions = computed(() => {
  const { width, height } = displayDimensions.value;
  const qualityMultiplier = getQualityMultiplier(props.printQuality);
  return {
    width: Math.round(width * qualityMultiplier),
    height: Math.round(height * qualityMultiplier),
  };
});

// Grid configuration
const gridConfig = computed(() => {
  const [rows, cols] = props.gridLayout.split("x").map(Number);
  return { rows, cols };
});

// Maximum images allowed based on grid
const maxImagesAllowed = computed(() => {
  return gridConfig.value.rows * gridConfig.value.cols;
});

// Limited images array (truncated to grid size)
const limitedImages = computed(() => {
  return props.images.slice(0, maxImagesAllowed.value);
});

// Display images (always the same for user)
const displayImages = computed(() => {
  const maxSlots = maxImagesAllowed.value;
  const result = [...limitedImages.value];
  while (result.length < maxSlots) {
    result.push(null);
  }
  return result.slice(0, maxSlots);
});

// Styles for display (responsive size with A4 aspect ratio)
const printAreaStyle = computed(() => ({
  width: `${displayDimensions.value.width}px`,
  height: `${displayDimensions.value.height}px`,
  maxWidth: "100%",
  maxHeight: "100%",
}));

// Styles for hidden print area (actual quality)
const hiddenPrintAreaStyle = computed(() => ({
  width: `${actualPrintDimensions.value.width}px`,
  height: `${actualPrintDimensions.value.height}px`,
  position: "absolute",
  top: "-9999px",
  left: "-9999px",
  visibility: "hidden",
}));

const gridContainerStyle = computed(() => ({
  display: "grid",
  gridTemplateColumns: `repeat(${gridConfig.value.cols}, 1fr)`,
  gridTemplateRows: `repeat(${gridConfig.value.rows}, 1fr)`,
  gap: "4px",
  width: "100%",
  height: "100%",
  boxSizing: "border-box",
}));

// Methods
const getQualityMultiplier = (quality) => {
  const multipliers = {
    draft: 0.5,
    normal: 1,
    high: 2,
    ultra: 4,
  };
  return multipliers[quality] || 1;
};

const getGridItemStyle = (index) => {
  const { rows, cols } = gridConfig.value;
  const row = Math.floor(index / cols);
  const col = index % cols;

  return {
    gridRow: `${row + 1} / ${row + 2}`,
    gridColumn: `${col + 1} / ${col + 2}`,
  };
};

const updateDimensions = () => {
  if (containerRef.value) {
    const rect = containerRef.value.getBoundingClientRect();
    containerWidth.value = rect.width;
  }
};

const onImageLoad = () => {
  loadedImages.value++;
};

const onImageError = (event) => {
  console.error("Failed to load image:", event.target.src);
};

// Watch for changes in grid layout to reset loaded images count
watch(
  () => props.gridLayout,
  () => {
    loadedImages.value = 0;
  }
);

// Watch for changes in images array
watch(
  () => props.images,
  (newImages) => {
    totalImages.value = newImages.length;
  },
  { immediate: true }
);

// Lifecycle hooks
onMounted(async () => {
  await nextTick();
  updateDimensions();

  // Set up resize observer for responsive behavior
  if (typeof ResizeObserver !== "undefined") {
    const resizeObserver = new ResizeObserver(() => {
      updateDimensions();
    });

    if (containerRef.value) {
      resizeObserver.observe(containerRef.value);
    }
  }
});

// Expose methods and properties for parent component
defineExpose({
  displayDimensions,
  actualPrintDimensions,
  gridConfig,
  loadedImages,
  totalImages,
  maxImagesAllowed,
  limitedImages,
  updateDimensions,
});
</script>

<style scoped>
.print-area-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
  padding: 2rem;
  width: 100%;
}

.print-area {
  background: white;
  border: 1px solid #ddd;
  overflow: hidden;
  position: relative;
  box-sizing: border-box;
}

.print-area:hover {
  border-color: #ccc;
}

.grid-container {
  width: 100%;
  height: 100%;
}

.grid-item {
  position: relative;
  background: white;
  border: 1px solid #ddd;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.grid-item:hover {
  border-color: #ccc;
  background: #f9f9f9;
}

.grid-image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  transform: rotate(v-bind('props.rotationAngle + "deg"'));
  transform-origin: center center;
}

.placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  background: #f9f9f9;
  border: 1px solid #eee;
}

.info-display {
  width: 100%;
  max-width: 600px;
  background: white;
  border: 1px solid #ddd;
}

.info-content {
  display: flex;
  gap: 2rem;
  flex-wrap: wrap;
  justify-content: center;
  padding: 1.5rem 2rem;
}

.info-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  color: black;
}

.info-label {
  font-size: 0.75rem;
  font-weight: bold;
  text-transform: uppercase;
}

.hidden-print-area {
  /* This area is hidden but contains the high-quality version for printing */
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .print-area-container {
    padding: 1rem;
  }

  .info-content {
    flex-direction: column;
    gap: 1rem;
    padding: 1rem;
  }
}

@media (max-width: 480px) {
  .print-area-container {
    padding: 0.5rem;
  }
}
</style>
