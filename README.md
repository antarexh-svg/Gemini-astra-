<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pomodoro Timer</title>
  <style>
    :root {
      --bg: #f8f9fb;
      --surface: #ffffff;
      --surface-subtle: #f1f3f7;
      --text: #111827;
      --text-muted: #6b7280;
      --border: #e5e7eb;
      --ring-track: #e5e7eb;
      --shadow: 0 20px 50px rgba(17, 24, 39, 0.08);
      --accent: #ef4444;
      --accent-soft: rgba(239, 68, 68, 0.12);
      --radius: 24px;
    }

    [data-theme="dark"] {
      --bg: #0f1117;
      --surface: #171a23;
      --surface-subtle: #202431;
      --text: #f3f4f6;
      --text-muted: #9ca3af;
      --border: #2a2f3d;
      --ring-track: #262b38;
      --shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
    }

    [data-mode="focus"] {
      --accent: #ef4444;
      --accent-soft: rgba(239, 68, 68, 0.14);
    }

    [data-mode="short"] {
      --accent: #10b981;
      --accent-soft: rgba(16, 185, 129, 0.14);
    }

    [data-mode="long"] {
      --accent: #3b82f6;
      --accent-soft: rgba(59, 130, 246, 0.14);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 20px;
      transition: background 0.3s ease, color 0.3s ease;
    }

    .app {
      width: 100%;
      max-width: 420px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 28px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 24px;
      transition: background 0.3s ease, border-color 0.3s ease;
    }

    /* Header */
    .header {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 700;
      font-size: 1.05rem;
      letter-spacing: -0.02em;
    }

    .brand-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: var(--accent);
      transition: background 0.3s ease;
    }

    .header-actions {
      display: flex;
      gap: 8px;
    }

    .icon-btn {
      width: 38px;
      height: 38px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: var(--surface-subtle);
      color: var(--text);
      display: grid;
      place-items: center;
      cursor: pointer;
      transition: transform 0.15s ease, background 0.2s ease, border-color 0.2s ease;
    }

    .icon-btn:hover {
      border-color: var(--accent);
    }

    .icon-btn:active {
      transform: scale(0.95);
    }

    /* Mode Tabs */
    .tabs {
      width: 100%;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      background: var(--surface-subtle);
      padding: 5px;
      border-radius: 14px;
      gap: 4px;
    }

    .tab {
      border: none;
      background: transparent;
      color: var(--text-muted);
      font-size: 0.875rem;
      font-weight: 600;
      padding: 9px 6px;
      border-radius: 10px;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .tab.active {
      background: var(--surface);
      color: var(--accent);
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
    }

    /* Timer Ring */
    .timer-wrapper {
      position: relative;
      width: 260px;
      height: 260px;
      display: grid;
      place-items: center;
      margin: 6px 0;
    }

    .progress-svg {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      transform: rotate(-90deg);
    }

    .ring-track {
      fill: none;
      stroke: var(--ring-track);
      stroke-width: 10;
    }

    .ring-progress {
      fill: none;
      stroke: var(--accent);
      stroke-width: 10;
      stroke-linecap: round;
      transition: stroke-dashoffset 0.35s linear, stroke 0.3s ease;
    }

    .timer-center {
      text-align: center;
      z-index: 1;
    }

    .time-display {
      font-size: 3.75rem;
      font-weight: 700;
      letter-spacing: -0.04em;
      font-variant-numeric: tabular-nums;
      line-height: 1.05;
    }

    .status-label {
      margin-top: 8px;
      font-size: 0.85rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--text-muted);
    }

    /* Controls */
    .controls {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .btn-primary {
      min-width: 136px;
      height: 50px;
      border: none;
      border-radius: 16px;
      background: var(--accent);
      color: #ffffff;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      box-shadow: 0 8px 20px var(--accent-soft);
      transition: transform 0.15s ease, filter 0.2s ease, background 0.3s ease;
    }

    .btn-primary:hover {
      filter: brightness(1.06);
    }

    .btn-primary:active {
      transform: scale(0.97);
    }

    .btn-secondary {
      width: 50px;
      height: 50px;
      border-radius: 16px;
      border: 1px solid var(--border);
      background: var(--surface-subtle);
      color: var(--text);
      display: grid;
      place-items: center;
      cursor: pointer;
      transition: transform 0.15s ease, border-color 0.2s ease;
    }

    .btn-secondary:hover {
      border-color: var(--accent);
    }

    .btn-secondary:active {
      transform: scale(0.95);
    }

    /* Session Indicator */
    .session-bar {
      width: 100%;
      padding-top: 16px;
      border-top: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .dots {
      display: flex;
      gap: 8px;
    }

    .dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: var(--ring-track);
      transition: background 0.25s ease, transform 0.25s ease;
    }

    .dot.filled {
      background: var(--accent);
      transform: scale(1.1);
    }

    /* Keyboard hint */
    .hint {
      font-size: 0.75rem;
      color: var(--text-muted);
      opacity: 0.8;
    }

    kbd {
      background: var(--surface-subtle);
      border: 1px solid var(--border);
      border-radius: 5px;
      padding: 1px 5px;
      font-family: inherit;
      font-size: 0.7rem;
    }

    /* Settings Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.45);
      backdrop-filter: blur(4px);
      display: none;
      place-items: center;
      padding: 20px;
      z-index: 10;
    }

    .modal-backdrop.open {
      display: grid;
    }

    .modal {
      width: 100%;
      max-width: 360px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 24px;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    .modal-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .modal-title {
      font-size: 1.05rem;
      font-weight: 700;
    }

    .field-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .field label {
      font-size: 0.75rem;
      font-weight: 600;
      color: var(--text-muted);
    }

    .field input[type="number"] {
      width: 100%;
      padding: 10px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--surface-subtle);
      color: var(--text);
      font-size: 0.95rem;
      font-weight: 600;
      text-align: center;
    }

    .toggle-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 0.9rem;
      font-weight: 500;
    }

    .toggle-row input {
      width: 18px;
      height: 18px;
      accent-color: var(--accent);
      cursor: pointer;
    }

    .modal-footer {
      display: flex;
      justify-content: flex-end;
      gap: 10px;
      margin-top: 4px;
    }

    .btn-ghost {
      padding: 10px 16px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: transparent;
      color: var(--text);
      font-weight: 600;
      cursor: pointer;
    }

    .btn-save {
      padding: 10px 18px;
      border-radius: 12px;
      border: none;
      background: var(--accent);
      color: #ffffff;
      font-weight: 600;
      cursor: pointer;
    }
  </style>
</head>
<body data-mode="focus">
  <main class="app">
    <header class="header">
      <div class="brand">
        <span class="brand-dot"></span>
        <span>Pomodoro</span>
      </div>
      <div class="header-actions">
        <button class="icon-btn" id="themeToggle" aria-label="Toggle dark mode" title="Toggle theme">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/>
          </svg>
        </button>
        <button class="icon-btn" id="settingsBtn" aria-label="Open settings" title="Settings">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="3"/>
            <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9c.26.604.852.997 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/>
          </svg>
        </button>
      </div>
    </header>

    <div class="tabs" role="tablist">
      <button class="tab active" data-mode="focus" role="tab" aria-selected="true">Focus</button>
      <button class="tab" data-mode="short" role="tab" aria-selected="false">Short Break</button>
      <button class="tab" data-mode="long" role="tab" aria-selected="false">Long Break</button>
    </div>

    <div class="timer-wrapper">
      <svg class="progress-svg" viewBox="0 0 260 260">
        <circle class="ring-track" cx="130" cy="130" r="118" />
        <circle class="ring-progress" id="progressRing" cx="130" cy="130" r="118" />
      </svg>
      <div class="timer-center">
        <div class="time-display" id="timeDisplay">25:00</div>
        <div class="status-label" id="statusLabel">Ready to focus</div>
      </div>
    </div>

    <div class="controls">
      <button class="btn-secondary" id="resetBtn" aria-label="Reset timer" title="Reset (R)">
        <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M3 12a9 9 0 1 0 3-6.7L3 8"/>
          <path d="M3 3v5h5"/>
        </svg>
      </button>

      <button class="btn-primary" id="startPauseBtn">Start</button>

      <button class="btn-secondary" id="skipBtn" aria-label="Skip session" title="Skip to next">
        <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
          <polygon points="5 4 15 12 5 20 5 4"/>
          <line x1="19" y1="5" x2="19" y2="19"/>
        </svg>
      </button>
    </div>

    <div class="session-bar">
      <span id="sessionText">Completed: 0</span>
      <div class="dots" id="sessionDots" aria-label="Cycle progress">
        <span class="dot"></span>
        <span class="dot"></span>
        <span class="dot"></span>
        <span class="dot"></span>
      </div>
    </div>

    <div class="hint">
      Press <kbd>Space</kbd> to start/pause · <kbd>R</kbd> to reset
    </div>
  </main>

  <!-- Settings Modal -->
  <div class="modal-backdrop" id="settingsModal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal">
      <div class="modal-header">
        <h2 class="modal-title" id="modalTitle">Timer Settings</h2>
        <button class="icon-btn" id="closeSettings" aria-label="Close settings">✕</button>
      </div>

      <div class="field-grid">
        <div class="field">
          <label for="focusInput">Focus (min)</label>
          <input type="number" id="focusInput" min="1" max="120" value="25" />
        </div>
        <div class="field">
          <label for="shortInput">Short (min)</label>
          <input type="number" id="shortInput" min="1" max="60" value="5" />
        </div>
        <div class="field">
          <label for="longInput">Long (min)</label>
          <input type="number" id="longInput" min="1" max="60" value="15" />
        </div>
      </div>

      <label class="toggle-row">
        <span>Auto-start next session</span>
        <input type="checkbox" id="autoStartToggle" />
      </label>

      <label class="toggle-row">
        <span>Completion chime</span>
        <input type="checkbox" id="soundToggle" checked />
      </label>

      <div class="modal-footer">
        <button class="btn-ghost" id="cancelSettings">Cancel</button>
        <button class="btn-save" id="saveSettings">Save</button>
      </div>
    </div>
  </div>

  <script>
    const RADIUS = 118;
    const CIRCUMFERENCE = 2 * Math.PI * RADIUS;

    const DEFAULT_SETTINGS = {
      focus: 25,
      short: 5,
      long: 15,
      autoStart: false,
      sound: true,
      theme: window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light"
    };

    let settings = { ...DEFAULT_SETTINGS, ...JSON.parse(localStorage.getItem("pomodoro_settings") || "{}") };
    let mode = "focus";
    let completedFocus = Number(localStorage.getItem("pomodoro_completed") || 0);
    let totalSeconds = settings.focus * 60;
    let remainingSeconds = totalSeconds;
    let isRunning = false;
    let timerId = null;
    let endTime = null;

    // DOM Elements
    const body = document.body;
    const progressRing = document.getElementById("progressRing");
    const timeDisplay = document.getElementById("timeDisplay");
    const statusLabel = document.getElementById("statusLabel");
    const startPauseBtn = document.getElementById("startPauseBtn");
    const resetBtn = document.getElementById("resetBtn");
    const skipBtn = document.getElementById("skipBtn");
    const tabs = document.querySelectorAll(".tab");
    const sessionText = document.getElementById("sessionText");
    const sessionDots = document.querySelectorAll("#sessionDots .dot");
    const themeToggle = document.getElementById("themeToggle");

    // Modal Elements
    const settingsBtn = document.getElementById("settingsBtn");
    const settingsModal = document.getElementById("settingsModal");
    const closeSettings = document.getElementById("closeSettings");
    const cancelSettings = document.getElementById("cancelSettings");
    const saveSettingsBtn = document.getElementById("saveSettings");
    const focusInput = document.getElementById("focusInput");
    const shortInput = document.getElementById("shortInput");
    const longInput = document.getElementById("longInput");
    const autoStartToggle = document.getElementById("autoStartToggle");
    const soundToggle = document.getElementById("soundToggle");

    // Setup SVG ring
    progressRing.style.strokeDasharray = CIRCUMFERENCE;
    progressRing.style.strokeDashoffset = 0;

    function applyTheme(theme) {
      document.documentElement.setAttribute("data-theme", theme);
      settings.theme = theme;
      localStorage.setItem("pomodoro_settings", JSON.stringify(settings));
    }

    function formatTime(sec) {
      const m = Math.floor(sec / 60);
      const s = sec % 60;
      return `${String(m).padStart(2, "0")}:${String(s).padStart(2, "0")}`;
    }

    function getStatusText() {
      if (isRunning) {
        return mode === "focus" ? "Stay focused" : "Take a breather";
      }
      return mode === "focus" ? "Ready to focus" : "Break paused";
    }

    function updateUI() {
      const formatted = formatTime(remainingSeconds);
      timeDisplay.textContent = formatted;
      statusLabel.textContent = getStatusText();
      startPauseBtn.textContent = isRunning ? "Pause" : "Start";

      const progress = totalSeconds > 0 ? remainingSeconds / totalSeconds : 0;
      progressRing.style.strokeDashoffset = CIRCUMFERENCE * (1 - progress);

      const modeTitle = mode === "focus" ? "Focus" : mode === "short" ? "Short Break" : "Long Break";
      document.title = `${formatted} — ${modeTitle}`;

      sessionText.textContent = `Completed: ${completedFocus}`;
      const cycleCount = completedFocus % 4;
      sessionDots.forEach((dot, i) => {
        dot.classList.toggle("filled", i < cycleCount || (completedFocus > 0 && cycleCount === 0 && mode === "long"));
      });
    }

    function switchMode(newMode, autoRun = false) {
      pauseTimer();
      mode = newMode;
      body.setAttribute("data-mode", mode);

      tabs.forEach((tab) => {
        const active = tab.dataset.mode === mode;
        tab.classList.toggle("active", active);
        tab.setAttribute("aria-selected", active);
      });

      totalSeconds = settings[mode] * 60;
      remainingSeconds = totalSeconds;
      updateUI();

      if (autoRun) startTimer();
    }

    function startTimer() {
      if (isRunning) return;
      isRunning = true;
      endTime = Date.now() + remainingSeconds * 1000;
      updateUI();

      timerId = setInterval(() => {
        const diff = Math.round((endTime - Date.now()) / 1000);
        if (diff <= 0) {
          remainingSeconds = 0;
          updateUI();
          handleSessionComplete();
        } else {
          remainingSeconds = diff;
          updateUI();
        }
      }, 250);
    }

    function pauseTimer() {
      if (!isRunning) return;
      isRunning = false;
      clearInterval(timerId);
      timerId = null;
      updateUI();
    }

    function resetTimer() {
      pauseTimer();
      totalSeconds = settings[mode] * 60;
      remainingSeconds = totalSeconds;
      updateUI();
    }

    function handleSessionComplete() {
      pauseTimer();
      if (settings.sound) playChime();

      if (mode === "focus") {
        completedFocus += 1;
        localStorage.setItem("pomodoro_completed", completedFocus);
        const nextMode = completedFocus % 4 === 0 ? "long" : "short";
        switchMode(nextMode, settings.autoStart);
      } else {
        switchMode("focus", settings.autoStart);
      }
    }

    // Synthesized completion chime using Web Audio API (no external files)
    function playChime() {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const notes = [523.25, 659.25, 783.99]; // C5, E5, G5
        notes.forEach((freq, i) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = "sine";
          osc.frequency.value = freq;

          const start = ctx.currentTime + i * 0.14;
          gain.gain.setValueAtTime(0.001, start);
          gain.gain.exponentialRampToValueAtTime(0.18, start + 0.03);
          gain.gain.exponentialRampToValueAtTime(0.0001, start + 0.6);

          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(start);
          osc.stop(start + 0.65);
        });
      } catch (_) {}
    }

    // Settings Modal Logic
    function openModal() {
      focusInput.value = settings.focus;
      shortInput.value = settings.short;
      longInput.value = settings.long;
      autoStartToggle.checked = settings.autoStart;
      soundToggle.checked = settings.sound;
      settingsModal.classList.add("open");
    }

    function closeModal() {
      settingsModal.classList.remove("open");
    }

    function saveSettings() {
      settings.focus = Math.min(120, Math.max(1, Number(focusInput.value) || 25));
      settings.short = Math.min(60, Math.max(1, Number(shortInput.value) || 5));
      settings.long = Math.min(60, Math.max(1, Number(longInput.value) || 15));
      settings.autoStart = autoStartToggle.checked;
      settings.sound = soundToggle.checked;

      localStorage.setItem("pomodoro_settings", JSON.stringify(settings));
      closeModal();
      resetTimer();
    }

    // Event Listeners
    startPauseBtn.addEventListener("click", () => (isRunning ? pauseTimer() : startTimer()));
    resetBtn.addEventListener("click", resetTimer);
    skipBtn.addEventListener("click", handleSessionComplete);

    tabs.forEach((tab) => {
      tab.addEventListener("click", () => switchMode(tab.dataset.mode));
    });

    themeToggle.addEventListener("click", () => {
      applyTheme(settings.theme === "dark" ? "light" : "dark");
    });

    settingsBtn.addEventListener("click", openModal);
    closeSettings.addEventListener("click", closeModal);
    cancelSettings.addEventListener("click", closeModal);
    saveSettingsBtn.addEventListener("click", saveSettings);
    settingsModal.addEventListener("click", (e) => {
      if (e.target === settingsModal) closeModal();
    });

    document.addEventListener("keydown", (e) => {
      if (settingsModal.classList.contains("open")) {
        if (e.key === "Escape") closeModal();
        return;
      }
      if (e.code === "Space") {
        e.preventDefault();
        isRunning ? pauseTimer() : startTimer();
      } else if (e.key.toLowerCase() === "r") {
        resetTimer();
      }
    });

    // Initialize
    applyTheme(settings.theme);
    updateUI();
  </script>
</body>
</html>
