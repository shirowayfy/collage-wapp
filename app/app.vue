<template>
  <div class="app-wrapper">
    <header class="app-header">
      <h1>Photo Collage Creator</h1>
      <p>Create beautiful photo collages for printing</p>
    </header>

    <main class="app-main">
      <div class="filter-section">
        <Filter
          ref="filterRef"
          @photo-change="handlePhotoChange"
          @grid-change="handleGridChange"
          @quality-change="handleQualityChange"
          @rotate="handleRotate"
          @print="handlePrint"
        />
      </div>

      <!-- Full-width print and save buttons -->
      <div class="print-section">
        <button @click="handlePrint" class="full-print-button">
          Открыть предпросмотр
        </button>
        <button @click="saveAsImage" class="save-image-button">
          Сохранить как изображение
        </button>
      </div>

      <section class="content-area">
        <PrintArea
          ref="printAreaRef"
          :images="images"
          :grid-layout="currentGrid"
          :print-quality="currentQuality"
          :rotation-angle="rotationAngle"
        />
      </section>
    </main>

    <!-- Dedicated print area - always visible but hidden from view -->
    <div class="dedicated-print-area" ref="dedicatedPrintArea">
      <div class="print-grid" :style="printGridStyle">
        <div
          v-for="(image, index) in limitedImages"
          :key="`print-${index}`"
          class="print-grid-item"
          :style="getPrintGridItemStyle(index)"
        >
          <img
            v-if="image"
            :src="image"
            :alt="`Print Image ${index + 1}`"
            class="print-grid-image"
          />
          <div v-else class="print-placeholder"></div>
        </div>
      </div>
    </div>

    <!-- Print Modal -->
    <div v-if="showPrintModal" class="print-modal" @click="closePrintModal">
      <div class="print-modal-content" @click.stop>
        <div class="print-modal-header">
          <h3>Print Preview</h3>
          <button @click="closePrintModal" class="close-button">×</button>
        </div>
        <div class="print-modal-body">
          <div class="print-preview-grid" :style="printGridStyle">
            <div
              v-for="(image, index) in limitedImages"
              :key="`preview-${index}`"
              class="print-preview-item"
              :style="getPrintGridItemStyle(index)"
            >
              <img
                v-if="image"
                :src="image"
                :alt="`Preview Image ${index + 1}`"
                class="print-preview-image"
              />
              <div v-else class="print-preview-placeholder"></div>
            </div>
          </div>
        </div>
        <div class="print-modal-footer">
          <button @click="closePrintModal" class="cancel-button">Cancel</button>
          <button @click="executePrint" class="print-button">Print</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from "vue";
import Filter from "./components/Filter.vue";
import PrintArea from "./components/PrintArea.vue";

// Reactive state
const filterRef = ref(null);
const printAreaRef = ref(null);
const dedicatedPrintArea = ref(null);
const images = ref([]);
const currentGrid = ref("3x3");
const currentQuality = ref("normal");
const rotationAngle = ref(0);
const showPrintModal = ref(false);

// Computed properties for print area
const limitedImages = computed(() => {
  const [rows, cols] = currentGrid.value.split("x").map(Number);
  const maxImages = rows * cols;
  return images.value.slice(0, maxImages);
});

const printGridStyle = computed(() => {
  const [rows, cols] = currentGrid.value.split("x").map(Number);
  return {
    display: "grid",
    gridTemplateColumns: `repeat(${cols}, 1fr)`,
    gridTemplateRows: `repeat(${rows}, 1fr)`,
    gap: "0px",
    width: "794px",
    height: "1123px",
    padding: "0px",
    background: "white",
    border: "1px solid #000",
  };
});

const getPrintGridItemStyle = (index) => {
  const [rows, cols] = currentGrid.value.split("x").map(Number);
  const row = Math.floor(index / cols);
  const col = index % cols;

  return {
    gridRow: `${row + 1} / ${row + 2}`,
    gridColumn: `${col + 1} / ${col + 2}`,
    border: "1px solid #000",
    display: "flex",
    alignItems: "center",
    justifyContent: "center",
    overflow: "hidden",
    background: "white",
  };
};

// Event handlers
const handlePhotoChange = (files) => {
  if (files && files.length > 0) {
    files.forEach((file) => {
      const reader = new FileReader();
      reader.onload = (e) => {
        images.value.push(e.target.result);
      };
      reader.readAsDataURL(file);
    });
  }
};

const handleGridChange = (grid) => {
  currentGrid.value = grid;
};

const handleQualityChange = (quality) => {
  currentQuality.value = quality;
};

const handleRotate = () => {
  rotationAngle.value = (rotationAngle.value + 90) % 360;
  console.log("Rotation angle:", rotationAngle.value);
};

const handlePrint = () => {
  if (images.value.length === 0) {
    alert("Пожалуйста, загрузите изображения для печати");
    return;
  }

  // Go directly to printing
  executePrint();
};

const closePrintModal = () => {
  showPrintModal.value = false;
};

const saveAsImage = async () => {
  if (images.value.length === 0) {
    alert("Пожалуйста, загрузите изображения для печати");
    return;
  }

  try {
    // Create a canvas with high resolution (2x for better quality)
    const canvas = document.createElement("canvas");
    const ctx = canvas.getContext("2d");

    // Set canvas size (A4 dimensions in pixels at 300 DPI)
    const width = 2480; // 210mm * 300 DPI / 25.4
    const height = 3508; // 297mm * 300 DPI / 25.4
    canvas.width = width;
    canvas.height = height;

    // Fill with white background
    ctx.fillStyle = "white";
    ctx.fillRect(0, 0, width, height);

    // Draw border
    ctx.strokeStyle = "black";
    ctx.lineWidth = 4;
    ctx.strokeRect(2, 2, width - 4, height - 4);

    // Calculate grid layout
    const [rows, cols] = currentGrid.value.split("x").map(Number);
    const maxImages = rows * cols;
    const imagesToSave = images.value.slice(0, maxImages);

    const cellWidth = (width - 8) / cols;
    const cellHeight = (height - 8) / rows;

    // Load and draw images
    const imagePromises = imagesToSave.map((src, index) => {
      return new Promise((resolve) => {
        const img = new Image();
        img.crossOrigin = "anonymous";
        img.onload = () => {
          const row = Math.floor(index / cols);
          const col = index % cols;

          const x = 4 + col * cellWidth;
          const y = 4 + row * cellHeight;

          // Draw cell border
          ctx.strokeStyle = "black";
          ctx.lineWidth = 2;
          ctx.strokeRect(x, y, cellWidth, cellHeight);

          // Calculate image dimensions to fit in cell with padding
          const padding = 8;
          const maxImgWidth = cellWidth - padding * 2;
          const maxImgHeight = cellHeight - padding * 2;

          // Calculate scaling to fit image in cell while maintaining aspect ratio
          const scaleX = maxImgWidth / img.width;
          const scaleY = maxImgHeight / img.height;
          const scale = Math.min(scaleX, scaleY);

          const imgWidth = img.width * scale;
          const imgHeight = img.height * scale;

          // Center image in cell
          const imgX = x + (cellWidth - imgWidth) / 2;
          const imgY = y + (cellHeight - imgHeight) / 2;

          // Apply rotation if needed
          if (rotationAngle.value !== 0) {
            ctx.save();
            ctx.translate(imgX + imgWidth / 2, imgY + imgHeight / 2);
            ctx.rotate((rotationAngle.value * Math.PI) / 180);
            ctx.drawImage(
              img,
              -imgWidth / 2,
              -imgHeight / 2,
              imgWidth,
              imgHeight
            );
            ctx.restore();
          } else {
            ctx.drawImage(img, imgX, imgY, imgWidth, imgHeight);
          }

          resolve();
        };
        img.onerror = () => resolve(); // Skip failed images
        img.src = src;
      });
    });

    // Wait for all images to load and draw
    await Promise.all(imagePromises);

    // Convert canvas to blob with high quality
    canvas.toBlob(
      (blob) => {
        if (blob) {
          // Create download link
          const url = URL.createObjectURL(blob);
          const a = document.createElement("a");
          a.href = url;
          a.download = `collage-${currentGrid.value}-${Date.now()}.png`;
          document.body.appendChild(a);
          a.click();
          document.body.removeChild(a);
          URL.revokeObjectURL(url);
        }
      },
      "image/png",
      1.0
    );
  } catch (error) {
    console.error("Error saving image:", error);
    alert("Ошибка при сохранении изображения");
  }
};

const executePrint = () => {
  if (images.value.length === 0) {
    alert("Пожалуйста, загрузите изображения для печати");
    return;
  }

  // Create a new window for printing
  const printWindow = window.open("", "_blank");

  // Create the print HTML content
  const [rows, cols] = currentGrid.value.split("x").map(Number);
  const maxImages = rows * cols;
  const imagesToPrint = images.value.slice(0, maxImages);

  const printHTML = `
    <!DOCTYPE html>
    <html>
    <head>
      <title></title>
      <style>
        * {
          margin: 0;
          padding: 0;
          box-sizing: border-box;
        }
        
        body {
          background: white;
          font-family: Arial, sans-serif;
          display: flex;
          justify-content: center;
          align-items: center;
          min-height: 100vh;
        }
        
        .print-container {
          width: 794px;
          height: 1123px;
          background: white;
          border: 2px solid #000;
          display: grid;
          grid-template-columns: repeat(${cols}, 1fr);
          grid-template-rows: repeat(${rows}, 1fr);
          gap: 0;
          page-break-inside: avoid;
          break-inside: avoid;
        }
        
        .print-item {
          border: 1px solid #000;
          display: flex;
          align-items: center;
          justify-content: center;
          overflow: hidden;
          background: white;
        }
        
        .print-image {
          width: 100%;
          height: 100%;
          object-fit: contain;
          transform: rotate(${rotationAngle.value}deg);
          transform-origin: center center;
        }
        
        .print-placeholder {
          width: 100%;
          height: 100%;
          background: white;
          border: 1px solid #000;
        }
        
        @media print {
          body { 
            margin: 0; 
            background: white;
          }
          .print-container { 
            margin: 0; 
            border: 2px solid #000;
          }
          
          /* Hide browser headers and footers */
          @page {
            margin: 0;
            padding: 14px;
            size: A4;
          }
          
          /* Ensure clean print */
          html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            page-break-after: avoid;
            page-break-before: avoid;
          }
          
          .print-container {
            page-break-inside: avoid;
            break-inside: avoid;
            page-break-after: avoid;
            page-break-before: avoid;
          }
        }
      </style>
    </head>
    <body>
      <div class="print-container">
        ${imagesToPrint
          .map(
            (image, index) => `
          <div class="print-item">
            <img src="${image}" alt="Image ${index + 1}" class="print-image" />
          </div>
        `
          )
          .join("")}
        ${Array.from(
          { length: maxImages - imagesToPrint.length },
          (_, index) => `
          <div class="print-placeholder"></div>
        `
        ).join("")}
      </div>
    </body>
    </html>
  `;

  // Write content to print window
  printWindow.document.write(printHTML);
  printWindow.document.close();

  // Configure print window
  printWindow.document.title = "";

  // Wait for content to load then print
  printWindow.onload = () => {
    // Additional print configuration
    printWindow.document.title = "";

    // Small delay to ensure everything is loaded
    setTimeout(() => {
      printWindow.print();
      // Don't close the window automatically - let user close it manually
      // printWindow.close();
    }, 100);
  };

  closePrintModal();
};

// Lifecycle
onMounted(() => {
  // Initialize with default values from Filter component
  if (filterRef.value) {
    currentGrid.value = filterRef.value.selectedGrid;
    currentQuality.value = filterRef.value.selectedQuality;
  }
});
</script>

<style>
/* CSS Reset - Remove default margins and padding */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html,
body {
  margin: 0;
  padding: 0;
  height: 100%;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica,
    Arial, sans-serif;
  line-height: 1.6;
}
</style>

<style scoped>
.app-wrapper {
  min-height: 100vh;
  background: white;
}

.app-header {
  text-align: center;
  padding: 3rem 2rem 2rem;
  background: #4a7c59;
  color: white;
  border: none;
}

.app-header h1 {
  margin: 0 0 1rem 0;
  font-size: 2.5rem;
  font-weight: bold;
  color: white;
}

.app-header p {
  margin: 0;
  font-size: 1.125rem;
  color: #e8f5e8;
  font-weight: normal;
}

.app-main {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 0 2rem 3rem;
  max-width: 1600px;
  margin: 0 auto;
  align-items: center;
}

.filter-section {
  width: 100%;
  display: flex;
  justify-content: center;
  padding: 0;
}

.print-section {
  width: 100%;
  display: flex;
  justify-content: center;
  gap: 1rem;
  padding: 0 2rem;
  margin-bottom: 1rem;
}

.full-print-button {
  width: 100%;
  max-width: 800px;
  padding: 0.8rem 2rem;
  background: #4a7c59;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.full-print-button:hover {
  background: #4a7c59;
  box-shadow: 0 4px 12px rgba(40, 167, 69, 0.4);
}

.full-print-button:active {
  box-shadow: 0 2px 4px rgba(40, 167, 69, 0.3);
}

.save-image-button {
  width: 100%;
  max-width: 400px;
  padding: 0.8rem 2rem;
  background: #6c757d;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.save-image-button:hover {
  background: #5a6268;
  box-shadow: 0 4px 12px rgba(108, 117, 125, 0.4);
}

.save-image-button:active {
  box-shadow: 0 2px 4px rgba(108, 117, 125, 0.3);
}

.content-area {
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: flex-start;
}

/* Responsive design */
@media (max-width: 768px) {
  .app-header h1 {
    font-size: 2rem;
  }

  .app-header p {
    font-size: 1rem;
  }

  .app-main {
    padding: 0 1rem 2rem;
    gap: 0.75rem;
  }

  .app-header {
    padding: 2rem 1rem 1.5rem;
  }

  .print-section {
    padding: 0;
  }

  .print-section {
    flex-direction: column;
    gap: 0.5rem;
  }

  .full-print-button,
  .save-image-button {
    font-size: 14px;
    max-width: 90%;
  }

  .full-print-button {
    position: fixed;
    bottom: 4.5rem;
    left: 50%;
    transform: translateX(-50%);
    z-index: 9999;
    margin: 0 auto;
    width: 90%;
  }

  .save-image-button {
    position: fixed;
    bottom: 1rem;
    left: 50%;
    transform: translateX(-50%);
    z-index: 9999;
    margin: 0 auto;
    width: 90%;
  }
}

@media (max-width: 480px) {
  .app-header h1 {
    font-size: 1.75rem;
  }

  .app-main {
    padding: 0 0.5rem 1.5rem;
  }
}

/* Print styles */
@media print {
  /* Hide everything except the dedicated print area */
  .app-header,
  .filter-section,
  .info-display,
  .app-wrapper,
  .app-main,
  .content-area,
  .print-area-container {
    display: none !important;
  }

  /* Show the dedicated print area */
  .dedicated-print-area {
    position: fixed !important;
    top: 0 !important;
    left: 0 !important;
    width: 100vw !important;
    height: 100vh !important;
    z-index: 9999 !important;
    overflow: visible !important;
  }

  .print-grid {
    width: 794px !important;
    height: 1123px !important;
    margin: 0 auto !important;
  }

  .print-grid-item {
    border: 1px solid #000 !important;
  }

  .print-grid-image {
    width: 100% !important;
    height: 100% !important;
    object-fit: contain !important;
  }

  .print-placeholder {
    width: 100% !important;
    height: 100% !important;
    background: white !important;
    border: 1px solid #000 !important;
  }

  /* Remove all margins and padding */
  * {
    margin: 0 !important;
    padding: 0 !important;
  }

  body {
    background: white !important;
    margin: 0 !important;
    padding: 0 !important;
  }

  html {
    background: white !important;
  }

  /* Page settings */
  @page {
    margin: 0 !important;
    size: A4 !important;
  }
}

/* Additional print class styles */
body.printing .print-area {
  position: fixed !important;
  top: 0 !important;
  left: 0 !important;
  width: 100vw !important;
  height: 100vh !important;
  z-index: 9999 !important;
}

/* Dedicated print area - hidden from view but available for printing */
.dedicated-print-area {
  position: absolute;
  top: -9999px;
  left: -9999px;
  width: 794px;
  height: 1123px;
  overflow: hidden;
  background: white;
  z-index: -1;
}

.print-grid {
  width: 100%;
  height: 100%;
}

.print-grid-item {
  position: relative;
}

.print-grid-image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  transform: rotate(v-bind('rotationAngle + "deg"'));
  transform-origin: center center;
}

.print-placeholder {
  width: 100%;
  height: 100%;
  background: white;
  border: 1px solid #000;
}

/* Print Modal Styles */
.print-modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10000;
}

.print-modal-content {
  background: white;
  border-radius: 8px;
  width: 90vw;
  max-width: 900px;
  max-height: 80vh;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

.print-modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid #e0e0e0;
  background: #f8f9fa;
}

.print-modal-header h3 {
  margin: 0;
  color: #333;
  font-size: 1.25rem;
}

.close-button {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: #666;
  padding: 0;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 4px;
}

.close-button:hover {
  background: #e9ecef;
  color: #333;
}

.print-modal-body {
  padding: 1.5rem;
  flex: 1;
  overflow: auto;
  display: flex;
  justify-content: center;
  align-items: center;
}

.print-preview-grid {
  border: 2px solid #333;
  background: white;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

.print-preview-item {
  border: 1px solid #000;
}

.print-preview-image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  transform: rotate(v-bind('rotationAngle + "deg"'));
  transform-origin: center center;
}

.print-preview-placeholder {
  width: 100%;
  height: 100%;
  background: white;
  border: 1px solid #000;
}

.print-modal-footer {
  padding: 1rem 1.5rem;
  border-top: 1px solid #e0e0e0;
  background: #f8f9fa;
  display: flex;
  justify-content: space-between;
  gap: 1rem;
}

.cancel-button,
.print-button {
  flex: 1;
  padding: 0.75rem 1.5rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 500;
  transition: all 0.2s ease;
}

.cancel-button {
  background: white;
  color: #666;
}

.cancel-button:hover {
  background: #f8f9fa;
  border-color: #bbb;
}

.print-button {
  background: #007bff;
  color: white;
  border-color: #007bff;
}

.print-button:hover {
  background: #0056b3;
  border-color: #0056b3;
}
</style>
