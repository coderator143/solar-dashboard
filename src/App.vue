<template>
  <div class="dashboard-wrapper">
    <!-- Header -->
    <header class="dashboard-header">
      <div class="header-content">
        <h1 class="header-title">Solar Panel Tracking System</h1>
        <p class="header-subtitle">Real-time monitoring and control</p>
      </div>
    </header>

    <!-- Main Content -->
    <main class="dashboard-main">
      <!-- Top Cards Row -->
      <section class="cards-grid cards-grid-4">
        <!-- Tracking Status Card -->
        <div class="dashboard-card">
          <div class="card-header">
            <h3 class="card-title">Tracking Status</h3>
            <span class="card-icon">☀️</span>
          </div>
          <div class="card-body">
            <div class="status-item">
              <label class="status-label">Mode:</label>
              <span class="status-badge status-badge-success">{{ trackingMode }}</span>
            </div>
            <div class="status-item">
              <div class="label-row">
                <label class="status-label">Alignment</label>
                <span class="status-value">{{ alignment }}%</span>
              </div>
              <div class="progress-bar">
                <div class="progress-fill" :style="{ width: alignment + '%' }"></div>
              </div>
            </div>
            <p class="card-hint">34° tilt / 12° rotation</p>
          </div>
        </div>

        <!-- Power Output Card -->
        <div class="dashboard-card">
          <div class="card-header">
            <h3 class="card-title">Power Output</h3>
            <span class="card-icon">⚡</span>
          </div>
          <div class="card-body">
            <div class="metric-large">
              <p class="metric-value">{{ powerOutput }}</p>
              <p class="metric-unit">Watts</p>
            </div>
            <div class="metric-list">
              <div class="metric-item">
                <span class="metric-label">Voltage:</span>
                <span class="metric-text">{{ voltage }}</span>
              </div>
              <div class="metric-item">
                <span class="metric-label">Current:</span>
                <span class="metric-text">{{ current }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Battery Status Card -->
        <div class="dashboard-card">
          <div class="card-header">
            <h3 class="card-title">Battery Status</h3>
            <span class="card-icon">🔋</span>
          </div>
          <div class="card-body">
            <div class="metric-large">
              <p class="metric-value">{{ batteryLevel }}%</p>
            </div>
            <div class="progress-bar">
              <div class="progress-fill progress-fill-success" :style="{ width: batteryLevel + '%' }"></div>
            </div>
            <div class="status-item">
              <span class="metric-label">Charging</span>
              <span class="charging-rate">{{ chargingRate }}</span>
            </div>
          </div>
        </div>

        <!-- Today's Summary Card -->
        <div class="dashboard-card">
          <div class="card-header">
            <h3 class="card-title">Today's Summary</h3>
            <span class="card-icon">☀️</span>
          </div>
          <div class="card-body">
            <div class="metric-list">
              <div class="metric-item">
                <span class="metric-label">Peak Power:</span>
                <span class="metric-text">16.8 W</span>
              </div>
              <div class="metric-item">
                <span class="metric-label">Total Energy:</span>
                <span class="metric-text">142 Wh</span>
              </div>
              <div class="metric-item">
                <span class="metric-label">Peak Time:</span>
                <span class="metric-text">13:42</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Main Content Grid -->
      <section class="content-grid">
        <!-- Live Sensor Readings -->
        <aside class="sensor-section">
          <div class="dashboard-card">
            <div class="card-header">
              <h3 class="card-title">Live Sensor Readings</h3>
            </div>
            <p class="card-subtitle">4 photoresistor quadrants (0-1023 ADC)</p>
            
            <div class="card-body">
              <!-- Sensor Values -->
              <div class="sensor-values">
                <div v-for="(value, key) in sensors" :key="key" class="sensor-item">
                  <div class="sensor-header">
                    <span class="sensor-label">{{ formatSensorLabel(key) }}</span>
                    <span class="sensor-value">{{ Math.round(value) }}</span>
                  </div>
                  <div class="progress-bar">
                    <div class="progress-fill" :style="{ width: (value / 1023) * 100 + '%' }"></div>
                  </div>
                </div>
              </div>

              <!-- Sensor Heat Map -->
              <div class="heatmap-section">
                <p class="section-title">Sensor Heat Map</p>
                <div class="heatmap-grid">
                  <div class="heatmap-cell heatmap-hot" :data-value="Math.round(sensors.topLeft)">
                    {{ Math.round(sensors.topLeft) }}
                  </div>
                  <div class="heatmap-cell heatmap-hot" :data-value="Math.round(sensors.topRight)">
                    {{ Math.round(sensors.topRight) }}
                  </div>
                  <div class="heatmap-cell heatmap-warm" :data-value="Math.round(sensors.bottomLeft)">
                    {{ Math.round(sensors.bottomLeft) }}
                  </div>
                  <div class="heatmap-cell heatmap-cool" :data-value="Math.round(sensors.bottomRight)">
                    {{ Math.round(sensors.bottomRight) }}
                  </div>
                </div>
              </div>

              <!-- Sun Direction Vector -->
              <div class="sun-direction">
                <p class="section-title">Sun Direction Vector</p>
                <div class="compass">
                  <span class="compass-label compass-label-n">N</span>
                  <span class="compass-label compass-label-e">E</span>
                  <span class="compass-label compass-label-s">S</span>
                  <span class="compass-label compass-label-w">W</span>
                  
                  <svg class="compass-grid" viewBox="0 0 100 100" preserveAspectRatio="xMidYMid meet">
                    <line x1="50" y1="0" x2="50" y2="100" stroke="currentColor" stroke-width="0.5" />
                    <line x1="0" y1="50" x2="100" y2="50" stroke="currentColor" stroke-width="0.5" />
                  </svg>
                  
                  <div class="sun-indicator" :style="{ top: sunPosition.y + '%', left: sunPosition.x + '%' }"></div>
                </div>
              </div>
            </div>
          </div>
        </aside>

        <!-- Panel Orientation & Control -->
        <section class="control-section">
          <div class="dashboard-card">
            <div class="card-header">
              <h3 class="card-title">Panel Orientation & Control</h3>
            </div>
            <p class="card-subtitle">Servo positions and manual override</p>

            <div class="card-body">
              <!-- Control Mode Buttons -->
              <div class="control-mode-section">
                <p class="section-title">Control Mode:</p>
                <div class="button-group">
                  <button
                    @click="controlMode = 'auto'"
                    :class="['control-button', { 'control-button-active': controlMode === 'auto' }]"
                  >
                    AUTO TRACKING
                  </button>
                  <button
                    @click="controlMode = 'manual'"
                    :class="['control-button', { 'control-button-active': controlMode === 'manual' }]"
                  >
                    MANUAL
                  </button>
                </div>
              </div>

              <!-- Sliders -->
              <div class="sliders-grid">
                <!-- Tilt Slider -->
                <div class="slider-container">
                  <div class="slider-header">
                    <label class="slider-label">Tilt (Elevation)</label>
                    <span class="slider-value">{{ Math.round(tilt) }}°</span>
                  </div>
                  <!-- added visual progress bar above slider -->
                  <div class="slider-progress-bar">
                    <div class="slider-progress-fill" :style="{ width: (tilt / 90) * 100 + '%' }"></div>
                  </div>
                  <input
                    v-model.number="tilt"
                    type="range"
                    min="0"
                    max="90"
                    class="slider-input"
                    :disabled="controlMode === 'auto'"
                  />
                  <div class="slider-marks">
                    <span class="slider-mark">0°</span>
                    <span class="slider-mark">90°</span>
                  </div>
                </div>

                <!-- Rotation Slider -->
                <div class="slider-container">
                  <div class="slider-header">
                    <label class="slider-label">Rotation (Azimuth)</label>
                    <span class="slider-value">{{ Math.round(rotation) }}°</span>
                  </div>
                  <!-- added visual progress bar above slider -->
                  <div class="slider-progress-bar">
                    <div class="slider-progress-fill" :style="{ width: ((rotation + 90) / 180) * 100 + '%' }"></div>
                  </div>
                  <input
                    v-model.number="rotation"
                    type="range"
                    min="-90"
                    max="90"
                    class="slider-input"
                    :disabled="controlMode === 'auto'"
                  />
                  <div class="slider-marks">
                    <span class="slider-mark">-90°</span>
                    <span class="slider-mark">90°</span>
                  </div>
                </div>
              </div>

              <!-- Panel Visualization -->
              <div class="panel-visualization">
                <svg viewBox="0 0 200 200" class="panel-svg" preserveAspectRatio="xMidYMid meet">
                  <!-- Shadow/back -->
                  <rect x="60" y="80" width="80" height="60" fill="currentColor" opacity="0.15" />
                  <!-- Main panel -->
                  <g :transform="`rotate(${rotation} 100 100)`">
                    <rect
                      x="60" y="80" width="80" height="60"
                      fill="#2563eb"
                      stroke="#1e40af"
                      stroke-width="2"
                    />
                  </g>
                  <!-- Center axis -->
                  <circle cx="100" cy="100" r="2" fill="#1e40af" />
                </svg>
              </div>

              <!-- Status Indicator -->
              <div class="status-indicator">
                <span class="status-dot status-dot-active"></span>
                <span class="status-text">Auto-tracking active</span>
              </div>
            </div>
          </div>
        </section>
      </section>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const trackingMode = ref('AUTO')
const alignment = ref(94)
const powerOutput = ref('14.2 W')
const voltage = ref('18.4 V')
const current = ref('0.77 A')
const batteryLevel = ref(87)
const chargingRate = ref('+0.77A')
const sensors = ref({
  topLeft: 827,
  topRight: 792,
  bottomLeft: 257,
  bottomRight: 228
})
const sunPosition = ref({ x: 35, y: 25 })
const controlMode = ref('auto')
const tilt = ref(34)
const rotation = ref(12)

const formatSensorLabel = (key) => {
  const labels = {
    topLeft: 'Top Left (N)',
    topRight: 'Top Right (E)',
    bottomLeft: 'Bottom Left (W)',
    bottomRight: 'Bottom Right (S)'
  }
  return labels[key]
}

setInterval(() => {
  sensors.value.topLeft = Math.max(0, Math.min(1023, sensors.value.topLeft + (Math.random() - 0.5) * 50))
  sensors.value.topRight = Math.max(0, Math.min(1023, sensors.value.topRight + (Math.random() - 0.5) * 50))
  sensors.value.bottomLeft = Math.max(0, Math.min(1023, sensors.value.bottomLeft + (Math.random() - 0.5) * 30))
  sensors.value.bottomRight = Math.max(0, Math.min(1023, sensors.value.bottomRight + (Math.random() - 0.5) * 30))

  if (controlMode.value === 'auto') {
    tilt.value = Math.min(90, Math.max(0, tilt.value + (Math.random() - 0.5) * 5))
    rotation.value = Math.min(90, Math.max(-90, rotation.value + (Math.random() - 0.5) * 8))
  }
}, 2000)
</script>

<style scoped>
/* Comprehensive dashboard styling */

/* Color variables */
:root {
  --primary-blue: #2563eb;
  --primary-blue-dark: #1e40af;
  --primary-blue-light: #dbeafe;
  --accent-gold: #f59e0b;
  --accent-gold-light: #fef3c7;
  --success-green: #10b981;
  --success-green-light: #d1fae5;
  --neutral-50: #f9fafb;
  --neutral-100: #f3f4f6;
  --neutral-200: #e5e7eb;
  --neutral-300: #d1d5db;
  --neutral-400: #9ca3af;
  --neutral-500: #6b7280;
  --neutral-600: #4b5563;
  --neutral-700: #374151;
  --neutral-900: #111827;
}

/* Global Styles */
* {
  box-sizing: border-box;
}

.dashboard-wrapper {
  min-height: 100vh;
  background: #f3f4f6;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  color: var(--neutral-900);
}

/* Header */
.dashboard-header {
  background: white;
  border-bottom: 1px solid var(--neutral-200);
  padding: 2rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
}

.header-content {
  max-width: 1400px;
  margin: 0 auto;
}

.header-title {
  font-size: 2rem;
  font-weight: 700;
  margin: 0;
  color: var(--neutral-900);
  letter-spacing: -0.5px;
}

.header-subtitle {
  font-size: 0.95rem;
  color: var(--neutral-600);
  margin: 0.5rem 0 0;
  font-weight: 400;
}

/* Main Content */
.dashboard-main {
  max-width: 1400px;
  margin: 0 auto;
  padding: 2rem;
}

/* Cards Grid */
.cards-grid {
  display: grid;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.cards-grid-4 {
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
}

/* Card Component */
.dashboard-card {
  background: white;
  border: 1px solid var(--neutral-200);
  border-radius: 0.75rem;
  padding: 1.5rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
  transition: box-shadow 0.2s ease, border-color 0.2s ease;
}

.dashboard-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  border-color: var(--neutral-300);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
}

.card-title {
  font-size: 1rem;
  font-weight: 600;
  margin: 0;
  color: var(--neutral-900);
}

.card-subtitle {
  font-size: 0.85rem;
  color: var(--neutral-500);
  margin: -0.75rem 0 1rem;
  font-weight: 400;
}

.card-icon {
  font-size: 1.25rem;
}

.card-body {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.card-hint {
  font-size: 0.8rem;
  color: var(--neutral-500);
  margin: 0;
  font-weight: 400;
}

/* Status Items */
.status-item {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.status-label {
  font-size: 0.85rem;
  color: var(--neutral-600);
  font-weight: 500;
}

.label-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.status-value {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--neutral-900);
}

.status-badge {
  display: inline-block;
  padding: 0.375rem 0.75rem;
  border-radius: 0.375rem;
  font-size: 0.75rem;
  font-weight: 600;
  width: fit-content;
}

.status-badge-success {
  background: var(--success-green-light);
  color: var(--success-green);
}

/* Progress Bar */
.progress-bar {
  width: 100%;
  height: 0.5rem;
  background: var(--neutral-200);
  border-radius: 0.25rem;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: var(--neutral-900);
  transition: width 0.3s ease;
}

.progress-fill-success {
  background: var(--success-green);
}

/* Metrics */
.metric-large {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.metric-value {
  font-size: 2rem;
  font-weight: 700;
  margin: 0;
  color: var(--neutral-900);
}

.metric-unit {
  font-size: 0.85rem;
  color: var(--neutral-600);
  margin: 0;
  font-weight: 400;
}

.metric-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.metric-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.9rem;
}

.metric-label {
  color: var(--neutral-600);
  font-weight: 500;
}

.metric-text {
  color: var(--neutral-900);
  font-weight: 600;
}

.charging-rate {
  color: var(--success-green);
  font-weight: 600;
  font-size: 0.9rem;
}

/* Content Grid */
.content-grid {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 2rem;
}

@media (max-width: 1024px) {
  .content-grid {
    grid-template-columns: 1fr;
  }
}

.sensor-section {
  display: flex;
  flex-direction: column;
}

.control-section {
  display: flex;
  flex-direction: column;
}

/* Sensor Values */
.sensor-values {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.sensor-item {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.sensor-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.sensor-label {
  font-size: 0.9rem;
  color: var(--neutral-700);
  font-weight: 500;
}

.sensor-value {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--neutral-900);
}

/* Heatmap */
.heatmap-section {
  margin-bottom: 1.5rem;
}

.section-title {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--neutral-900);
  margin: 0 0 0.75rem;
}

.heatmap-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.75rem;
}

.heatmap-cell {
  padding: 1rem;
  border-radius: 0.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  font-size: 1rem;
  color: var(--neutral-900);
  transition: transform 0.2s ease;
}

.heatmap-cell:hover {
  transform: scale(1.05);
}

.heatmap-hot {
  background: var(--accent-gold);
}

.heatmap-warm {
  background: var(--accent-gold-light);
}

.heatmap-cool {
  background: var(--neutral-200);
}

/* Sun Direction */
.sun-direction {
  margin-bottom: 1rem;
}

.compass {
  position: relative;
  width: 100%;
  aspect-ratio: 1;
  border: 1px solid var(--neutral-300);
  border-radius: 0.5rem;
  background: var(--neutral-50);
  display: flex;
  align-items: center;
  justify-content: center;
}

.compass-label {
  position: absolute;
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--neutral-600);
}

.compass-label-n {
  top: 0.5rem;
}

.compass-label-s {
  bottom: 0.5rem;
}

.compass-label-e {
  right: 0.5rem;
}

.compass-label-w {
  left: 0.5rem;
}

.compass-grid {
  position: absolute;
  width: 50%;
  height: 50%;
  color: var(--neutral-300);
}

.sun-indicator {
  position: absolute;
  width: 0.75rem;
  height: 0.75rem;
  background: var(--accent-gold);
  border: 2px solid var(--accent-gold);
  border-radius: 50%;
  box-shadow: 0 0 8px rgba(245, 158, 11, 0.5);
  transform: translate(-50%, -50%);
  z-index: 10;
}

/* Control Mode */
.control-mode-section {
  margin-bottom: 2rem;
}

.button-group {
  display: flex;
  gap: 0.75rem;
}

.control-button {
  flex: 1;
  padding: 0.75rem 1rem;
  border: 1.5px solid var(--neutral-300);
  border-radius: 0.5rem;
  background: var(--neutral-50);
  color: var(--neutral-700);
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.control-button:hover:not(:disabled) {
  border-color: var(--neutral-400);
  background: var(--neutral-100);
}

.control-button-active {
  background: var(--neutral-900);
  color: white;
  border-color: var(--neutral-900);
}

.control-button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* Sliders */
.sliders-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  margin-bottom: 2rem;
}

@media (max-width: 768px) {
  .sliders-grid {
    grid-template-columns: 1fr;
  }
}

.slider-container {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.slider-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.slider-label {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--neutral-900);
}

.slider-value {
  font-size: 1rem;
  font-weight: 700;
  color: var(--neutral-900);
}

.slider-input {
  width: 100%;
  height: 0.5rem;
  appearance: none;
  background: var(--neutral-200);
  border-radius: 0.25rem;
  outline: none;
  cursor: pointer;
  transition: background 0.2s ease;
}

.slider-input::-webkit-slider-thumb {
  appearance: none;
  width: 1.25rem;
  height: 1.25rem;
  border-radius: 50%;
  background: var(--neutral-900);
  cursor: pointer;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
  transition: all 0.2s ease;
}

.slider-input::-webkit-slider-thumb:hover {
  transform: scale(1.1);
  box-shadow: 0 3px 8px rgba(0, 0, 0, 0.3);
}

.slider-input::-moz-range-thumb {
  width: 1.25rem;
  height: 1.25rem;
  border-radius: 50%;
  background: var(--neutral-900);
  cursor: pointer;
  border: none;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
  transition: all 0.2s ease;
}

.slider-input::-moz-range-thumb:hover {
  transform: scale(1.1);
  box-shadow: 0 3px 8px rgba(0, 0, 0, 0.3);
}

.slider-input:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.slider-marks {
  display: flex;
  justify-content: space-between;
  font-size: 0.8rem;
  color: var(--neutral-500);
}

.slider-mark {
  font-weight: 500;
}

/* Panel Visualization */
.panel-visualization {
  display: flex;
  justify-content: center;
  align-items: center;
  margin: 2rem 0;
  padding: 2rem;
  background: var(--neutral-50);
  border-radius: 0.75rem;
  border: 1px dashed var(--neutral-300);
}

.panel-svg {
  width: 150px;
  height: 150px;
  color: var(--primary-blue);
}

/* Status Indicator */
.status-indicator {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem;
  background: var(--success-green-light);
  border-radius: 0.5rem;
  font-size: 0.9rem;
}

.status-dot {
  width: 0.5rem;
  height: 0.5rem;
  border-radius: 50%;
  background: var(--neutral-400);
  animation: pulse-dim 2s ease-in-out infinite;
}

.status-dot-active {
  background: var(--success-green);
  animation: pulse-bright 2s ease-in-out infinite;
}

@keyframes pulse-bright {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.6;
  }
}

@keyframes pulse-dim {
  0%, 100% {
    opacity: 0.6;
  }
  50% {
    opacity: 1;
  }
}

.status-text {
  color: var(--success-green);
  font-weight: 500;
}

/* Responsive Design */
@media (max-width: 768px) {
  .dashboard-main {
    padding: 1rem;
  }

  .cards-grid-4 {
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  .card-title {
    font-size: 0.95rem;
  }

  .metric-value {
    font-size: 1.75rem;
  }

  .header-title {
    font-size: 1.5rem;
  }

  .sliders-grid {
    gap: 1.5rem;
  }
}

@media (max-width: 480px) {
  .dashboard-header {
    padding: 1.5rem 1rem;
  }

  .header-title {
    font-size: 1.25rem;
  }

  .header-subtitle {
    font-size: 0.85rem;
  }

  .card-body {
    gap: 0.75rem;
  }

  .button-group {
    flex-direction: column;
  }

  .heatmap-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* added styles for slider progress bars */
.slider-progress-bar {
  width: 100%;
  height: 0.5rem;
  background: var(--neutral-200);
  border-radius: 0.25rem;
  overflow: hidden;
  margin-bottom: 0.5rem;
}

.slider-progress-fill {
  height: 100%;
  background: var(--neutral-900);
  transition: width 0.2s ease;
}
</style>
