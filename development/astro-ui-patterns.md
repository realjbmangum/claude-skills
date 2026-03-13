# Astro UI Patterns

> Animations, loading states, and data visualization for Astro sites

---

## Animations

### CSS Animations (No JS)

```css
/* Fade in on load */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

/* Slide in from left */
@keyframes slideIn {
  from { opacity: 0; transform: translateX(-20px); }
  to { opacity: 1; transform: translateX(0); }
}

/* Scale up */
@keyframes scaleIn {
  from { opacity: 0; transform: scale(0.95); }
  to { opacity: 1; transform: scale(1); }
}

/* Apply with staggered delays */
.animate { animation: fadeIn 0.5s ease-out forwards; }
.animate-delay-1 { animation-delay: 0.1s; }
.animate-delay-2 { animation-delay: 0.2s; }
.animate-delay-3 { animation-delay: 0.3s; }
```

```astro
<!-- Usage -->
<div class="animate opacity-0">First item</div>
<div class="animate animate-delay-1 opacity-0">Second item</div>
<div class="animate animate-delay-2 opacity-0">Third item</div>
```

### Tailwind Animation Utilities

```js
// tailwind.config.mjs - add custom animations
export default {
  theme: {
    extend: {
      animation: {
        'fade-in': 'fadeIn 0.5s ease-out forwards',
        'slide-up': 'slideUp 0.5s ease-out forwards',
        'bounce-in': 'bounceIn 0.6s ease-out forwards',
      },
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0', transform: 'translateY(10px)' },
          '100%': { opacity: '1', transform: 'translateY(0)' },
        },
        slideUp: {
          '0%': { opacity: '0', transform: 'translateY(20px)' },
          '100%': { opacity: '1', transform: 'translateY(0)' },
        },
        bounceIn: {
          '0%': { opacity: '0', transform: 'scale(0.9)' },
          '50%': { transform: 'scale(1.02)' },
          '100%': { opacity: '1', transform: 'scale(1)' },
        },
      },
    },
  },
}
```

### View Transitions (Page Transitions)

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: {
    viewTransitions: true
  }
});
```

```astro
---
// src/layouts/Layout.astro
import { ViewTransitions } from 'astro:transitions';
---
<html>
  <head>
    <ViewTransitions />
  </head>
  <body>
    <slot />
  </body>
</html>
```

```astro
<!-- Named transitions for specific elements -->
<h1 transition:name="page-title">Page Title</h1>
<img transition:name="hero-image" src="/hero.jpg" />

<!-- Transition animations -->
<div transition:animate="slide">Slides in</div>
<div transition:animate="fade">Fades in</div>
<div transition:animate="none">No transition</div>
```

### Scroll-Triggered Animations (Intersection Observer)

```astro
<div class="reveal">Content to animate</div>

<style>
  .reveal {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
  }
  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }
</style>

<script>
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
</script>
```

### Hover Animations

```css
/* Card lift effect */
.card {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.1);
}

/* Button press effect */
.btn {
  transition: transform 0.1s ease;
}
.btn:active {
  transform: scale(0.98);
}

/* Image zoom on hover */
.img-zoom {
  overflow: hidden;
}
.img-zoom img {
  transition: transform 0.3s ease;
}
.img-zoom:hover img {
  transform: scale(1.05);
}
```

---

## Loading States

### CSS Spinner

```astro
<div class="spinner"></div>

<style>
.spinner {
  width: 24px;
  height: 24px;
  border: 3px solid #e5e5e5;
  border-top-color: #f97316;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
</style>
```

### Spinner Sizes (Tailwind)

```astro
<!-- Small -->
<div class="w-4 h-4 border-2 border-gray-200 border-t-orange-500 rounded-full animate-spin"></div>

<!-- Medium -->
<div class="w-8 h-8 border-3 border-gray-200 border-t-orange-500 rounded-full animate-spin"></div>

<!-- Large -->
<div class="w-12 h-12 border-4 border-gray-200 border-t-orange-500 rounded-full animate-spin"></div>
```

### Skeleton Loaders

```astro
<!-- Text skeleton -->
<div class="skeleton h-4 w-3/4 rounded"></div>
<div class="skeleton h-4 w-1/2 rounded mt-2"></div>

<!-- Card skeleton -->
<div class="skeleton-card">
  <div class="skeleton h-48 rounded-t-lg"></div>
  <div class="p-4">
    <div class="skeleton h-6 w-3/4 rounded mb-2"></div>
    <div class="skeleton h-4 w-full rounded mb-1"></div>
    <div class="skeleton h-4 w-2/3 rounded"></div>
  </div>
</div>

<style>
.skeleton {
  background: linear-gradient(
    90deg,
    #e5e5e5 25%,
    #f0f0f0 50%,
    #e5e5e5 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
}

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
</style>
```

### Button Loading State

```astro
<button id="submit-btn" class="btn-primary">
  <span class="btn-text">Submit</span>
  <span class="btn-loading hidden">
    <svg class="w-5 h-5 animate-spin" viewBox="0 0 24 24">
      <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4" fill="none"></circle>
      <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z"></path>
    </svg>
    <span class="ml-2">Loading...</span>
  </span>
</button>

<script>
  const btn = document.getElementById('submit-btn');
  const btnText = btn.querySelector('.btn-text');
  const btnLoading = btn.querySelector('.btn-loading');

  function setLoading(loading) {
    btn.disabled = loading;
    btnText.classList.toggle('hidden', loading);
    btnLoading.classList.toggle('hidden', !loading);
  }

  // Usage: setLoading(true) / setLoading(false)
</script>
```

### Full Page Loading Overlay

```astro
<div id="loading-overlay" class="fixed inset-0 bg-white/80 backdrop-blur-sm flex items-center justify-center z-50 hidden">
  <div class="text-center">
    <div class="w-12 h-12 border-4 border-gray-200 border-t-orange-500 rounded-full animate-spin mx-auto mb-4"></div>
    <p class="text-gray-600">Loading...</p>
  </div>
</div>

<script>
  const overlay = document.getElementById('loading-overlay');

  function showLoading() { overlay.classList.remove('hidden'); }
  function hideLoading() { overlay.classList.add('hidden'); }
</script>
```

### Progress Bar

```astro
<div class="progress-bar">
  <div class="progress-fill" style="width: 0%"></div>
</div>

<style>
.progress-bar {
  height: 4px;
  background: #e5e5e5;
  border-radius: 2px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #f97316, #fb923c);
  transition: width 0.3s ease;
}
</style>

<script>
  function setProgress(percent) {
    document.querySelector('.progress-fill').style.width = `${percent}%`;
  }
</script>
```

---

## Charts & Graphs

### Chart.js (Recommended for simplicity)

**Install:**
```bash
npm install chart.js
```

**Bar Chart:**
```astro
<canvas id="barChart" class="max-w-lg"></canvas>

<script>
  import Chart from 'chart.js/auto';

  new Chart(document.getElementById('barChart'), {
    type: 'bar',
    data: {
      labels: ['Jan', 'Feb', 'Mar', 'Apr', 'May'],
      datasets: [{
        label: 'Sales',
        data: [12, 19, 3, 5, 2],
        backgroundColor: '#f97316',
        borderRadius: 4,
      }]
    },
    options: {
      responsive: true,
      plugins: {
        legend: { display: false }
      }
    }
  });
</script>
```

**Line Chart:**
```astro
<canvas id="lineChart"></canvas>

<script>
  import Chart from 'chart.js/auto';

  new Chart(document.getElementById('lineChart'), {
    type: 'line',
    data: {
      labels: ['Jan', 'Feb', 'Mar', 'Apr', 'May'],
      datasets: [{
        label: 'Visitors',
        data: [100, 150, 180, 220, 300],
        borderColor: '#f97316',
        backgroundColor: 'rgba(249, 115, 22, 0.1)',
        fill: true,
        tension: 0.3,
      }]
    },
    options: {
      responsive: true,
      scales: {
        y: { beginAtZero: true }
      }
    }
  });
</script>
```

**Doughnut/Pie Chart:**
```astro
<canvas id="doughnutChart" class="max-w-xs"></canvas>

<script>
  import Chart from 'chart.js/auto';

  new Chart(document.getElementById('doughnutChart'), {
    type: 'doughnut',
    data: {
      labels: ['Rock', 'Jazz', 'Electronic', 'Hip-Hop'],
      datasets: [{
        data: [40, 25, 20, 15],
        backgroundColor: ['#f97316', '#22c55e', '#3b82f6', '#a855f7'],
      }]
    },
    options: {
      responsive: true,
      plugins: {
        legend: { position: 'bottom' }
      }
    }
  });
</script>
```

### Lightweight Charts (Financial/Trading)

**Install:**
```bash
npm install lightweight-charts
```

```astro
<div id="priceChart" class="h-96"></div>

<script>
  import { createChart } from 'lightweight-charts';

  const chart = createChart(document.getElementById('priceChart'), {
    width: 600,
    height: 400,
    layout: {
      background: { color: '#ffffff' },
      textColor: '#333',
    },
    grid: {
      vertLines: { color: '#e5e5e5' },
      horzLines: { color: '#e5e5e5' },
    },
  });

  const lineSeries = chart.addLineSeries({ color: '#f97316' });
  lineSeries.setData([
    { time: '2024-01-01', value: 50 },
    { time: '2024-02-01', value: 55 },
    { time: '2024-03-01', value: 48 },
    { time: '2024-04-01', value: 62 },
  ]);
</script>
```

### Simple Stats Display (No Library)

```astro
<!-- Stat cards with animated counters -->
<div class="grid grid-cols-3 gap-6">
  <div class="stat-card">
    <p class="text-3xl font-bold text-orange-500">
      <span class="counter" data-target="1234">0</span>
    </p>
    <p class="text-gray-600">Subscribers</p>
  </div>
  <div class="stat-card">
    <p class="text-3xl font-bold text-green-500">
      $<span class="counter" data-target="5678">0</span>
    </p>
    <p class="text-gray-600">Revenue</p>
  </div>
  <div class="stat-card">
    <p class="text-3xl font-bold text-blue-500">
      <span class="counter" data-target="89">0</span>%
    </p>
    <p class="text-gray-600">Growth</p>
  </div>
</div>

<script>
  const counters = document.querySelectorAll('.counter');

  counters.forEach(counter => {
    const target = parseInt(counter.dataset.target);
    const duration = 2000;
    const step = target / (duration / 16);
    let current = 0;

    const update = () => {
      current += step;
      if (current < target) {
        counter.textContent = Math.floor(current).toLocaleString();
        requestAnimationFrame(update);
      } else {
        counter.textContent = target.toLocaleString();
      }
    };

    // Start when visible
    const observer = new IntersectionObserver(entries => {
      if (entries[0].isIntersecting) {
        update();
        observer.disconnect();
      }
    });
    observer.observe(counter);
  });
</script>
```

### Simple Bar Chart (No Library - CSS Only)

```astro
<div class="chart-bars">
  <div class="bar-group">
    <div class="bar" style="--height: 80%"></div>
    <span class="label">Jan</span>
  </div>
  <div class="bar-group">
    <div class="bar" style="--height: 65%"></div>
    <span class="label">Feb</span>
  </div>
  <div class="bar-group">
    <div class="bar" style="--height: 90%"></div>
    <span class="label">Mar</span>
  </div>
  <div class="bar-group">
    <div class="bar" style="--height: 45%"></div>
    <span class="label">Apr</span>
  </div>
</div>

<style>
.chart-bars {
  display: flex;
  align-items: flex-end;
  gap: 12px;
  height: 200px;
  padding: 16px;
  border-bottom: 2px solid #e5e5e5;
}

.bar-group {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.bar {
  width: 100%;
  max-width: 40px;
  height: var(--height);
  background: linear-gradient(180deg, #f97316, #fb923c);
  border-radius: 4px 4px 0 0;
  animation: growBar 1s ease-out forwards;
  transform-origin: bottom;
}

.label {
  margin-top: 8px;
  font-size: 12px;
  color: #666;
}

@keyframes growBar {
  from { transform: scaleY(0); }
  to { transform: scaleY(1); }
}
</style>
```

---

## Library Comparison

| Library | Size | Best For | Complexity |
|---------|------|----------|------------|
| **Chart.js** | ~60kb | General charts, easy setup | Low |
| **Recharts** | ~50kb | React integration | Medium |
| **Apache ECharts** | ~100kb+ | Complex interactive charts | High |
| **Lightweight Charts** | ~40kb | Financial/time series | Low |
| **D3.js** | ~80kb | Custom visualizations | High |
| **CSS only** | 0kb | Simple bars, progress | Low |

---

## Performance Tips

1. **Lazy load charts** - Only load chart libraries when needed
2. **Use CSS animations** when possible - GPU accelerated, no JS
3. **Intersection Observer** - Trigger animations only when visible
4. **Reduce motion** - Respect user preferences:
   ```css
   @media (prefers-reduced-motion: reduce) {
     *, *::before, *::after {
       animation-duration: 0.01ms !important;
       transition-duration: 0.01ms !important;
     }
   }
   ```

---

*Last updated: January 2025*
