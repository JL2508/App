<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#101411">
  <title>Dein Training</title>
  <style>
    :root {
      color-scheme: dark;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: #101411;
      color: #f4f6f2;
      font-synthesis: none;
    }

    * {
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      margin: 0;
      display: grid;
      place-items: center;
      padding: 28px 20px;
      background:
        radial-gradient(ellipse at 50% 0%, rgba(120, 171, 111, 0.13), transparent 48%),
        #101411;
    }

    .app-shell {
      display: grid;
      grid-template-columns: minmax(0, 760px);
      justify-content: center;
      align-items: start;
      width: min(100%, 948px);
    }

    .app-shell.has-stopwatch {
      grid-template-columns: minmax(0, 760px) 152px;
      gap: 20px;
    }

    main {
      grid-column: 1;
      grid-row: 1;
      width: 100%;
      min-width: 0;
    }

    .eyebrow {
      margin: 0 0 12px;
      color: #a6c59e;
      font-size: 0.76rem;
      font-weight: 700;
      letter-spacing: 0.16em;
      text-transform: uppercase;
    }

    h1 {
      margin: 0;
      font-size: clamp(2.4rem, 8vw, 4rem);
      letter-spacing: -0.06em;
      line-height: 1;
    }

    .intro {
      margin: 16px 0 32px;
      color: #a5ada5;
      font-size: 1.05rem;
      line-height: 1.6;
    }

    [hidden] {
      display: none !important;
    }

    .back-button {
      margin: 0 0 28px;
      padding: 0;
      border: 0;
      background: none;
      color: #c1d9b8;
      font: inherit;
      cursor: pointer;
    }

    .back-button:hover {
      color: #f4f6f2;
    }

    .back-button:focus-visible,
    input:focus-visible {
      outline: 3px solid #a6c59e;
      outline-offset: 3px;
    }

    .workout-heading {
      margin-bottom: 28px;
    }

    .workout-heading .intro {
      margin-bottom: 0;
    }

    .timer-card {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
      margin-bottom: 24px;
      padding: 18px 20px;
      border: 1px solid #303a31;
      border-radius: 18px;
      background: linear-gradient(145deg, #1d251e, #171d18);
    }

    .timer-card .eyebrow {
      margin-bottom: 6px;
    }

    .timer-display {
      margin: 0;
      font-size: clamp(1.8rem, 6vw, 2.4rem);
      font-variant-numeric: tabular-nums;
      font-weight: 700;
      letter-spacing: 0.02em;
    }

    .timer-status {
      margin: 5px 0 0;
      color: #a5ada5;
      font-size: 0.85rem;
    }

    .timer-button {
      min-height: 46px;
      padding: 0 18px;
      border: 1px solid #a6c59e;
      border-radius: 12px;
      background: #a6c59e;
      color: #101411;
      font: inherit;
      font-weight: 700;
      cursor: pointer;
    }

    .timer-button:hover {
      background: #c1d9b8;
    }

    .timer-button:focus-visible {
      outline: 3px solid #f4f6f2;
      outline-offset: 3px;
    }

    .stopwatch-widget {
      position: sticky;
      top: 28px;
      grid-column: 2;
      grid-row: 1;
      width: 100%;
      margin: 0;
      padding: 6px;
      border: 1px solid #435343;
      border-radius: 12px;
      background: #171d18;
    }

    .stopwatch-widget .eyebrow {
      margin: 0;
      font-size: 0.6rem;
    }

    .stopwatch-header {
      display: grid;
      grid-template-columns: 1fr;
      align-items: center;
      justify-items: center;
      gap: 2px;
    }

    .stopwatch-display {
      margin: 0;
      padding-left: 8px;
      font-size: 1rem;
      font-variant-numeric: tabular-nums;
      font-weight: 700;
      justify-self: center;
      text-align: center;
    }

    .stopwatch-controls {
      min-width: 0;
    }

    .stopwatch-actions {
      display: grid;
      grid-template-columns: 1fr;
      gap: 3px;
      min-width: 0;
    }

    .stopwatch-button,
    .editor-button,
    .editor-action {
      min-height: 38px;
      padding: 0 10px;
      border: 1px solid #435343;
      border-radius: 9px;
      background: #222c23;
      color: #e9eee6;
      font: inherit;
      font-size: 0.82rem;
      cursor: pointer;
    }

    .stopwatch-button {
      min-height: 30px;
      width: 100%;
      min-width: 0;
      padding: 0 6px;
      font-size: 0.75rem;
      text-align: center;
    }

    .stopwatch-button:hover,
    .editor-button:hover,
    .editor-action:hover:not(:disabled) {
      border-color: #a6c59e;
      background: #2b382b;
    }

    .editor-button:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    .stopwatch-button:focus-visible,
    .editor-button:focus-visible,
    .editor-action:focus-visible,
    .exercise-editor input:focus-visible,
    .add-exercise-form input:focus-visible {
      outline: 3px solid #a6c59e;
      outline-offset: 3px;
    }

    .progress-card {
      margin-bottom: 18px;
      padding: 16px 18px;
      border: 1px solid #303a31;
      border-radius: 16px;
      background: #171d18;
    }

    .storage-status {
      margin: -6px 0 16px;
      color: #f0c58c;
      font-size: 0.9rem;
    }

    .progress-heading {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 10px;
      color: #dce5d8;
      font-size: 0.88rem;
      font-weight: 600;
    }

    .progress-heading span:last-child {
      color: #c1d9b8;
      font-variant-numeric: tabular-nums;
    }

    .progress-bar {
      display: block;
      width: 100%;
      height: 10px;
      overflow: hidden;
      border: 0;
      border-radius: 999px;
      background: #303a31;
      appearance: none;
    }

    .progress-bar::-webkit-progress-bar {
      border-radius: 999px;
      background: #303a31;
    }

    .progress-bar::-webkit-progress-value {
      border-radius: 999px;
      background: #a6c59e;
      transition: width 180ms ease;
    }

    .progress-bar::-moz-progress-bar {
      border-radius: 999px;
      background: #a6c59e;
    }

    .exercise-list {
      display: grid;
      gap: 12px;
    }

    .editor-topbar {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 16px;
      margin: 0 0 20px;
    }

    .editor-topbar h1 {
      font-size: clamp(2rem, 6vw, 3rem);
    }

    .exercise-editor-list,
    .add-exercise-form {
      display: grid;
      gap: 12px;
    }

    .exercise-editor,
    .add-exercise-form {
      padding: 18px;
      border: 1px solid #303a31;
      border-radius: 16px;
      background: linear-gradient(145deg, #1d251e, #171d18);
    }

    .exercise-editor-fields {
      display: grid;
      grid-template-columns: minmax(0, 2fr) minmax(90px, 0.7fr) minmax(90px, 0.7fr);
      gap: 10px;
    }

    .exercise-editor label,
    .add-exercise-form label {
      display: grid;
      gap: 6px;
      color: #a5ada5;
      font-size: 0.8rem;
    }

    .exercise-editor input,
    .add-exercise-form input {
      width: 100%;
      min-width: 0;
      padding: 10px;
      border: 1px solid #3a463b;
      border-radius: 9px;
      background: #111612;
      color: #f4f6f2;
      font: inherit;
    }

    .exercise-editor-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 12px;
    }

    .editor-action:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .editor-action-delete {
      margin-left: auto;
      border-color: #704545;
      color: #ffd2d2;
    }

    .add-exercise-form h2 {
      margin: 0;
      font-size: 1rem;
    }

    .add-exercise-fields {
      display: grid;
      grid-template-columns: minmax(0, 2fr) minmax(90px, 0.7fr) minmax(90px, 0.7fr);
      gap: 10px;
    }

    .editor-status {
      min-height: 20px;
      margin: 0 0 12px;
      color: #f0c58c;
      font-size: 0.9rem;
    }

    .exercise {
      padding: 20px;
      border: 1px solid #303a31;
      border-radius: 18px;
      background: linear-gradient(145deg, #1d251e, #171d18);
    }

    .exercise h2 {
      margin: 0;
      font-size: 1.05rem;
      letter-spacing: -0.02em;
    }

    .exercise-plan {
      margin: 6px 0 16px;
      color: #a5ada5;
      font-size: 0.88rem;
    }

    .set-list {
      display: grid;
      gap: 8px;
    }

    .set-row {
      display: grid;
      grid-template-columns: minmax(75px, 0.8fr) minmax(0, 1fr) minmax(0, 1fr);
      align-items: center;
      gap: 8px;
    }

    .set-complete {
      display: flex;
      align-items: center;
      gap: 6px;
      color: #c1d9b8;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
    }

    .set-checkbox {
      width: 18px;
      height: 18px;
      flex: 0 0 auto;
      margin: 0;
      accent-color: #a6c59e;
      cursor: pointer;
    }

    .set-checkbox:disabled {
      cursor: not-allowed;
    }

    .set-checkbox:focus-visible,
    .history-delete:focus-visible {
      outline: 3px solid #a6c59e;
      outline-offset: 3px;
    }

    .field-label {
      display: grid;
      gap: 5px;
      color: #a5ada5;
      font-size: 0.75rem;
    }

    .field-label input {
      width: 100%;
      min-width: 0;
      padding: 10px 11px;
      border: 1px solid #3a463b;
      border-radius: 10px;
      background: #111612;
      color: #f4f6f2;
      font: inherit;
      font-size: 0.95rem;
    }

    .field-label input::placeholder {
      color: #687168;
    }

    .tiles {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 16px;
    }

    .tile {
      min-height: 220px;
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      justify-content: space-between;
      padding: 22px;
      border: 1px solid #303a31;
      border-radius: 22px;
      background: linear-gradient(145deg, #1d251e, #171d18);
      color: inherit;
      text-align: left;
      cursor: pointer;
      transition: border-color 160ms ease, transform 160ms ease, background 160ms ease;
    }

    .tile:hover {
      transform: translateY(-3px);
      border-color: #84aa79;
    }

    .tile:focus-visible {
      outline: 3px solid #a6c59e;
      outline-offset: 4px;
    }

    .tile[aria-pressed="true"] {
      border-color: #a6c59e;
      background: linear-gradient(145deg, #293829, #1b241c);
    }

    .icon {
      width: 52px;
      height: 52px;
      display: grid;
      place-items: center;
      border-radius: 16px;
      background: #2b382b;
      color: #c1d9b8;
      font-size: 1.6rem;
    }

    .tile-copy {
      display: grid;
      gap: 7px;
    }

    .tile-title {
      font-size: 1.25rem;
      font-weight: 700;
      letter-spacing: -0.03em;
    }

    .tile-description {
      color: #a5ada5;
      font-size: 0.9rem;
    }

    .status {
      min-height: 24px;
      margin: 20px 2px 0;
      color: #c1d9b8;
      font-size: 0.92rem;
    }

    .history-section {
      margin-top: 32px;
    }

    .history-section h2 {
      margin: 0 0 14px;
      font-size: 1.15rem;
    }

    .history-list {
      display: grid;
      gap: 10px;
    }

    .history-entry {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      padding: 16px 18px;
      border: 1px solid #303a31;
      border-radius: 16px;
      background: linear-gradient(145deg, #1d251e, #171d18);
      touch-action: pan-y;
    }

    .history-type {
      margin: 0 0 5px;
      font-size: 1rem;
      font-weight: 700;
    }

    .history-meta {
      margin: 0;
      color: #a5ada5;
      font-size: 0.86rem;
    }

    .history-delete {
      min-height: 40px;
      padding: 0 12px;
      border: 1px solid #704545;
      border-radius: 10px;
      background: #3a2525;
      color: #ffd2d2;
      font: inherit;
      cursor: pointer;
    }

    .history-delete:hover {
      background: #503030;
    }

    .history-status {
      margin: 0 0 12px;
      color: #f0c58c;
      font-size: 0.9rem;
    }

    @media (max-width: 760px) {
      .app-shell.has-stopwatch {
        grid-template-columns: minmax(0, 1fr) 92px;
        gap: 8px;
      }

      .stopwatch-widget {
        top: 12px;
      }

      .stopwatch-widget .eyebrow {
        font-size: 0.52rem;
        letter-spacing: 0.08em;
        text-align: center;
      }

      .stopwatch-header {
        grid-template-columns: 1fr;
        justify-items: center;
        gap: 2px;
      }

      .stopwatch-display {
        font-size: 1rem;
        justify-self: center;
      }

      .stopwatch-button {
        min-height: 28px;
        padding: 3px 2px;
        font-size: 0.64rem;
        line-height: 1.15;
        white-space: normal;
      }

    }

    @media (max-width: 480px) {
      .tiles {
        grid-template-columns: 1fr;
      }

      .tile {
        min-height: 170px;
      }

      .timer-card {
        align-items: stretch;
        flex-direction: column;
      }

      .timer-button {
        width: 100%;
      }

      .set-row {
        grid-template-columns: minmax(72px, 0.8fr) minmax(0, 1fr) minmax(0, 1fr);
        gap: 6px;
      }

      .set-complete {
        gap: 4px;
        font-size: 0.8rem;
      }

      .exercise-editor-fields,
      .add-exercise-fields {
        grid-template-columns: 1fr 1fr;
      }

      .exercise-editor-fields label:first-child,
      .add-exercise-fields label:first-child {
        grid-column: 1 / -1;
      }

      .editor-topbar {
        flex-direction: column;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      *,
      *::before,
      *::after {
        scroll-behavior: auto !important;
        transition-duration: 0.01ms !important;
      }
    }
  </style>
</head>
<body>
  <div class="app-shell" id="app-shell">
    <aside class="stopwatch-widget" id="stopwatch-widget" aria-label="Separate Stoppuhr" hidden>
      <div class="stopwatch-header">
        <p class="eyebrow">Stoppuhr</p>
        <p class="stopwatch-display" id="stopwatch-display" role="timer" aria-live="off">00:00</p>
      </div>
      <div class="stopwatch-controls" id="stopwatch-controls">
        <div class="stopwatch-actions">
          <button class="stopwatch-button" id="stopwatch-start" type="button">Starten</button>
          <button class="stopwatch-button" id="stopwatch-pause" type="button" hidden>Pause</button>
          <button class="stopwatch-button" id="stopwatch-reset" type="button">Zurücksetzen</button>
        </div>
      </div>
    </aside>
    <main>
    <section class="view" id="home-view">
      <p class="eyebrow">Dein Trainingsbereich</p>
      <h1>Womit<br>startest du?</h1>
      <p class="intro">Wähle aus, welchen Bereich du heute trainieren möchtest.</p>

      <section class="tiles" aria-label="Trainingsbereich auswählen">
        <button class="tile" type="button" data-area="Oberkörper">
          <span class="icon" aria-hidden="true">↑</span>
          <span class="tile-copy">
            <span class="tile-title">Oberkörper</span>
            <span class="tile-description">Brust · Rücken · Arme</span>
          </span>
        </button>
        <button class="tile" type="button" data-area="Unterkörper">
          <span class="icon" aria-hidden="true">↓</span>
          <span class="tile-copy">
            <span class="tile-title">Unterkörper</span>
            <span class="tile-description">Beine · Gesäß · Waden</span>
          </span>
        </button>
      </section>

      <section class="history-section" id="history-section" aria-labelledby="history-heading" hidden>
        <h2 id="history-heading">Trainingsverlauf</h2>
        <p class="history-status" id="history-status" aria-live="polite" hidden></p>
        <div class="history-list" id="history-list" role="list"></div>
      </section>
    </section>

    <section class="view" id="workout-view" hidden>
      <button class="back-button" type="button" data-back>← Zurück</button>
      <header class="workout-heading">
        <p class="eyebrow">Dein Trainingsplan</p>
        <h1 id="workout-title">Oberkörper</h1>
        <p class="intro">Trage für jeden Satz dein Gewicht und die geschafften Wiederholungen ein.</p>
        <button class="editor-button" id="edit-exercises-button" type="button">Übungen bearbeiten</button>
      </header>
      <section class="progress-card" aria-label="Trainingsfortschritt">
        <div class="progress-heading">
          <span id="progress-count">0 von 0 Sätzen erledigt</span>
          <span id="progress-percent">0%</span>
        </div>
        <progress class="progress-bar" id="progress-bar" value="0" max="0" aria-label="Abgeschlossene Sätze"></progress>
      </section>
      <p class="storage-status" id="storage-status" aria-live="polite" hidden></p>
      <section class="timer-card" aria-label="Trainingsdauer">
        <div>
          <p class="eyebrow">Trainingsdauer</p>
          <p class="timer-display" id="timer" role="timer" aria-live="off">00:00:00</p>
          <p class="timer-status" id="timer-status" aria-live="polite">Starte den Timer, wenn du mit dem Training beginnst.</p>
        </div>
        <div>
          <button class="timer-button" id="timer-start" type="button">Training starten</button>
          <button class="timer-button" id="timer-stop" type="button" hidden>Training beenden</button>
        </div>
      </section>
      <div class="exercise-list" id="exercise-list"></div>
    </section>

    <section class="view" id="exercise-editor-view" hidden>
      <button class="back-button" type="button" data-back-to-workout>← Zurück zum Training</button>
      <header class="editor-topbar">
        <div>
          <p class="eyebrow">Trainingsplan anpassen</p>
          <h1>Übungen bearbeiten</h1>
          <p class="intro">Ändere Namen und Vorgaben, sortiere Übungen oder füge neue hinzu.</p>
        </div>
      </header>
      <p class="editor-status" id="exercise-editor-status" aria-live="polite"></p>
      <div class="exercise-editor-list" id="exercise-editor-list"></div>
      <form class="add-exercise-form" id="add-exercise-form">
        <h2>Übung hinzufügen</h2>
        <div class="add-exercise-fields">
          <label>
            Übungsname
            <input name="name" type="text" maxlength="80" required>
          </label>
          <label>
            Sätze
            <input name="sets" type="number" min="1" max="30" step="1" value="3" required>
          </label>
          <label>
            Ziel-Wiederholungen
            <input name="reps" type="number" min="1" max="1000" step="1" value="8" required>
          </label>
        </div>
        <button class="editor-button" type="submit">Übung hinzufügen</button>
      </form>
    </section>

    </main>
  </div>

  <script>
    const defaultExercisePlans = {
      "Oberkörper": [
        { id: "incline-chest-press", name: "Incline Chest Press (Maschine)", sets: 3, reps: 8 },
        { id: "latzug-kabelzug", name: "Latzug am Kabelzug", sets: 3, reps: 8 },
        { id: "shoulder-press", name: "Shoulder Press (Maschine)", sets: 3, reps: 8 },
        { id: "lateral-rowing", name: "Lateral Rowing (Machine sw/gold)", sets: 3, reps: 8 },
        { id: "butterfly", name: "Butterfly", sets: 2, reps: 12 },
        { id: "reverse-butterfly", name: "Reverse Butterfly", sets: 2, reps: 12 },
        { id: "seitheben-maschine", name: "Seitheben (Maschine)", sets: 2, reps: 12 },
        { id: "trizeps-oben-kabelzug", name: "Trizeps nach oben (Kabelzug)", sets: 2, reps: 12 },
        { id: "bizeps-langhantel", name: "Bizeps Curls (Langhantel)", sets: 2, reps: 12 },
        { id: "trizeps-unten-kabelzug", name: "Trizeps nach unten (Kabelzug)", sets: 2, reps: 12 },
        { id: "hammercurls-kabelzug", name: "Hammercurls (Kabelzug)", sets: 2, reps: 12 }
      ],
      "Unterkörper": [
        { id: "lower-hip-thrust", name: "Hip Thrust", sets: 3, reps: 8 },
        { id: "lower-leg-press", name: "Beinpresse", sets: 3, reps: 8 },
        { id: "lower-leg-extension", name: "Beinstrecker", sets: 2, reps: 12 },
        { id: "lower-leg-curl", name: "Beinbeuger", sets: 2, reps: 12 },
        { id: "lower-calf-raise", name: "Wadenheben", sets: 3, reps: 12 },
        { id: "lower-adductors", name: "Adduktoren (Innen)", sets: 2, reps: 12 },
        { id: "lower-abductors", name: "Abduktoren (Außen)", sets: 2, reps: 12 },
        { id: "lower-crunches", name: "Crunches", sets: 3, reps: 12 },
        { id: "lower-leg-raises", name: "Beinheben", sets: 2, reps: 12 },
        { id: "lower-rotary-torso", name: "Rotary Torso", sets: 3, reps: 12 }
      ]
    };
    let exercisePlans = {};
    let exercises = [];
    let totalSetCount = 0;

    const views = {
      home: document.querySelector("#home-view"),
      workout: document.querySelector("#workout-view"),
      exerciseEditor: document.querySelector("#exercise-editor-view")
    };
    const appShell = document.querySelector("#app-shell");
    const exerciseList = document.querySelector("#exercise-list");
    const timerDisplay = document.querySelector("#timer");
    const timerStatus = document.querySelector("#timer-status");
    const startTimerButton = document.querySelector("#timer-start");
    const stopTimerButton = document.querySelector("#timer-stop");
    const progressBar = document.querySelector("#progress-bar");
    const progressCount = document.querySelector("#progress-count");
    const progressPercent = document.querySelector("#progress-percent");
    const workoutTitle = document.querySelector("#workout-title");
    const historySection = document.querySelector("#history-section");
    const historyList = document.querySelector("#history-list");
    const historyStatus = document.querySelector("#history-status");
    const editExercisesButton = document.querySelector("#edit-exercises-button");
    const exerciseEditorList = document.querySelector("#exercise-editor-list");
    const exerciseEditorStatus = document.querySelector("#exercise-editor-status");
    const addExerciseForm = document.querySelector("#add-exercise-form");
    const stopwatchDisplay = document.querySelector("#stopwatch-display");
    const stopwatchStartButton = document.querySelector("#stopwatch-start");
    const stopwatchPauseButton = document.querySelector("#stopwatch-pause");
    const stopwatchResetButton = document.querySelector("#stopwatch-reset");
    const stopwatchWidget = document.querySelector("#stopwatch-widget");
    const historyStorageKey = "fitness-app-workout-history";
    const exerciseStorageKeys = {
      "Oberkörper": "fitness-app-upper-body-plan",
      "Unterkörper": "fitness-app-lower-body-plan"
    };
    const sessionStorageKey = "fitness-app-session-state";
    const storageStatus = document.querySelector("#storage-status");
    let timerStartedAt = null;
    let timerInterval = null;
    let currentWorkoutType = null;
    let workoutHistory = [];
    let historyStatusMessage = "";
    let activeSwipe = null;
    let stopwatchStartedAt = null;
    let stopwatchElapsedMs = 0;
    let stopwatchInterval = null;
    let sessionEntries = {};

    function showView(name) {
      Object.entries(views).forEach(([viewName, view]) => {
        view.hidden = viewName !== name;
      });
      updateStopwatchVisibility();
      window.scrollTo(0, 0);
    }

    function updateStopwatchVisibility() {
      const homeIsVisible = !views.home.hidden;
      const shouldShow = !homeIsVisible || stopwatchStartedAt !== null || stopwatchElapsedMs > 0;
      stopwatchWidget.hidden = !shouldShow;
      appShell.classList.toggle("has-stopwatch", shouldShow);
    }

    function isValidExercise(exercise) {
      return exercise !== null
        && typeof exercise === "object"
        && typeof exercise.name === "string"
        && exercise.name.trim() !== ""
        && Number.isInteger(exercise.sets)
        && exercise.sets >= 1
        && exercise.sets <= 30
        && Number.isInteger(exercise.reps)
        && exercise.reps >= 1
        && exercise.reps <= 1000;
    }

    function loadExercisePlan(workoutType) {
      const storageKey = exerciseStorageKeys[workoutType];
      const defaultPlan = defaultExercisePlans[workoutType];
      let parsedPlan;
      try {
        const storedPlan = window.localStorage.getItem(storageKey);
        if (storedPlan === null) {
          return defaultPlan.map((exercise) => ({ ...exercise }));
        }

        parsedPlan = JSON.parse(storedPlan);
        if (!Array.isArray(parsedPlan) || parsedPlan.length === 0 || !parsedPlan.every(isValidExercise)) {
          throw new Error("Stored exercise plan has an invalid format.");
        }
      } catch (error) {
        console.error("Could not load exercise plan.", error);
        exerciseEditorStatus.textContent = "Übungen konnten nicht geladen werden. Der Standardplan wird verwendet.";
        return defaultPlan.map((exercise) => ({ ...exercise }));
      }

      const usedIds = new Set();
      const normalizedPlan = parsedPlan.map((exercise, index) => {
        let id = typeof exercise.id === "string" && exercise.id.trim() !== ""
          ? exercise.id.trim()
          : `legacy-exercise-${index}`;
        while (usedIds.has(id)) {
          id = `${id}-${index}`;
        }
        usedIds.add(id);
        return {
          id,
          name: exercise.name.trim(),
          sets: exercise.sets,
          reps: exercise.reps
        };
      });

      if (parsedPlan.some((exercise, index) => exercise.id !== normalizedPlan[index].id)) {
        try {
          window.localStorage.setItem(storageKey, JSON.stringify(normalizedPlan));
        } catch (error) {
          console.error("Could not migrate exercise IDs.", error);
          exerciseEditorStatus.textContent = "Übungs-IDs konnten nicht dauerhaft gespeichert werden.";
        }
      }
      return normalizedPlan;
    }

    function setStorageStatus(message) {
      storageStatus.textContent = message;
      storageStatus.hidden = message === "";
    }

    function validTimestamp(value) {
      return Number.isFinite(value) && value > 0;
    }

    function loadSessionState() {
      try {
        const storedState = window.localStorage.getItem(sessionStorageKey);
        if (storedState === null) {
          return;
        }

        const parsedState = JSON.parse(storedState);
        if (parsedState === null || typeof parsedState !== "object" || Array.isArray(parsedState)) {
          throw new Error("Stored session state has an invalid format.");
        }
        if (parsedState.entries !== undefined
          && (parsedState.entries === null || typeof parsedState.entries !== "object" || Array.isArray(parsedState.entries))) {
          throw new Error("Stored set data has an invalid format.");
        }

        const entries = {};
        Object.entries(parsedState.entries || {}).forEach(([exerciseId, sets]) => {
          if (!Array.isArray(sets)) {
            throw new Error("Stored set data has an invalid format.");
          }
          entries[exerciseId] = sets.map((entry) => {
            if (entry === null || entry === undefined) {
              return { weight: "", reps: "", completed: false };
            }
            if (typeof entry !== "object"
              || typeof entry.weight !== "string"
              || typeof entry.reps !== "string"
              || typeof entry.completed !== "boolean") {
              throw new Error("Stored set data has an invalid format.");
            }
            return { weight: entry.weight, reps: entry.reps, completed: entry.completed };
          });
        });

        const restoredTimerStartedAt = parsedState.timerStartedAt === null
          || parsedState.timerStartedAt === undefined
          ? null
          : parsedState.timerStartedAt;
        const restoredStopwatchStartedAt = parsedState.stopwatchStartedAt === null
          || parsedState.stopwatchStartedAt === undefined
          ? null
          : parsedState.stopwatchStartedAt;
        if ((restoredTimerStartedAt !== null && !validTimestamp(restoredTimerStartedAt))
          || (restoredStopwatchStartedAt !== null && !validTimestamp(restoredStopwatchStartedAt))
          || (parsedState.stopwatchElapsedMs !== undefined
            && (!Number.isFinite(parsedState.stopwatchElapsedMs) || parsedState.stopwatchElapsedMs < 0))
          || (parsedState.currentWorkoutType !== undefined
            && parsedState.currentWorkoutType !== null
            && parsedState.currentWorkoutType !== "Oberkörper"
            && parsedState.currentWorkoutType !== "Unterkörper")) {
          throw new Error("Stored timer state has an invalid format.");
        }

        sessionEntries = entries;
        timerStartedAt = restoredTimerStartedAt;
        currentWorkoutType = timerStartedAt === null
          ? null
          : parsedState.currentWorkoutType === "Unterkörper" ? "Unterkörper" : "Oberkörper";
        stopwatchStartedAt = restoredStopwatchStartedAt;
        stopwatchElapsedMs = parsedState.stopwatchElapsedMs || 0;
        pruneSessionEntries();
      } catch (error) {
        console.error("Could not load session state.", error);
        setStorageStatus("Gespeicherte Trainingsdaten konnten nicht geladen werden.");
      }
    }

    function saveSessionState() {
      try {
        window.localStorage.setItem(sessionStorageKey, JSON.stringify({
          entries: sessionEntries,
          timerStartedAt,
          currentWorkoutType: timerStartedAt === null ? null : currentWorkoutType,
          stopwatchElapsedMs,
          stopwatchStartedAt
        }));
        setStorageStatus("");
        return true;
      } catch (error) {
        console.error("Could not save session state.", error);
        setStorageStatus("Änderungen konnten nicht dauerhaft gespeichert werden.");
        return false;
      }
    }

    function getSetEntry(exerciseId, setIndex) {
      if (!sessionEntries[exerciseId]) {
        sessionEntries[exerciseId] = [];
      }
      if (!sessionEntries[exerciseId][setIndex]) {
        sessionEntries[exerciseId][setIndex] = { weight: "", reps: "", completed: false };
      }
      return sessionEntries[exerciseId][setIndex];
    }

    function pruneSessionEntries() {
      const currentExercises = new Map();
      Object.values(exercisePlans).forEach((plan) => {
        plan.forEach((exercise) => currentExercises.set(exercise.id, exercise));
      });
      Object.keys(sessionEntries).forEach((exerciseId) => {
        const exercise = currentExercises.get(exerciseId);
        if (!exercise) {
          delete sessionEntries[exerciseId];
          return;
        }
        const sets = sessionEntries[exerciseId];
        sets.length = exercise.sets;
        for (let setIndex = 0; setIndex < exercise.sets; setIndex += 1) {
          if (!sets[setIndex]) {
            sets[setIndex] = { weight: "", reps: "", completed: false };
          }
        }
      });
    }

    function saveExercisePlan() {
      try {
        const storageKey = exerciseStorageKeys[currentWorkoutType];
        if (!storageKey) {
          throw new Error("Cannot save an exercise plan without a selected workout type.");
        }
        window.localStorage.setItem(storageKey, JSON.stringify(exercises));
        exerciseEditorStatus.textContent = "";
      } catch (error) {
        console.error("Could not save exercise plan.", error);
        exerciseEditorStatus.textContent = "Änderungen konnten nicht dauerhaft gespeichert werden.";
      }
    }

    function renderExerciseList() {
      exerciseList.replaceChildren();
      totalSetCount = exercises.reduce((total, exercise) => total + exercise.sets, 0);
      progressBar.max = totalSetCount;
      exercises.forEach((exercise) => {
        exerciseList.append(createExerciseCard(exercise));
      });
      updateProgress();
    }

    function setExerciseEditingAllowed(allowed) {
      editExercisesButton.disabled = !allowed;
      editExercisesButton.textContent = allowed
        ? "Übungen bearbeiten"
        : "Training beenden, um Übungen zu bearbeiten";
    }

    function createEditorField(exercise, index, field, labelText, type) {
      const label = document.createElement("label");
      label.append(document.createTextNode(labelText));

      const input = document.createElement("input");
      input.type = type;
      input.dataset.index = String(index);
      input.dataset.field = field;
      input.value = String(exercise[field]);
      if (field !== "name") {
        input.min = "1";
        input.max = field === "sets" ? "30" : "1000";
        input.step = "1";
        input.required = true;
      } else {
        input.maxLength = 80;
        input.required = true;
      }
      label.append(input);
      return label;
    }

    function renderExerciseEditor() {
      exerciseEditorList.replaceChildren();
      exercises.forEach((exercise, index) => {
        const card = document.createElement("article");
        card.className = "exercise-editor";

        const fields = document.createElement("div");
        fields.className = "exercise-editor-fields";
        fields.append(
          createEditorField(exercise, index, "name", "Übungsname", "text"),
          createEditorField(exercise, index, "sets", "Sätze", "number"),
          createEditorField(exercise, index, "reps", "Ziel-Wiederholungen", "number")
        );
        card.append(fields);

        const actions = document.createElement("div");
        actions.className = "exercise-editor-actions";
        [
          { action: "move-up", text: "↑ Nach oben", disabled: index === 0 },
          { action: "move-down", text: "↓ Nach unten", disabled: index === exercises.length - 1 },
          { action: "delete", text: "Löschen", className: "editor-action-delete", disabled: false }
        ].forEach((item) => {
          const button = document.createElement("button");
          button.className = `editor-action${item.className ? ` ${item.className}` : ""}`;
          button.type = "button";
          button.dataset.action = item.action;
          button.dataset.index = String(index);
          button.disabled = item.disabled;
          button.textContent = item.text;
          actions.append(button);
        });
        card.append(actions);
        exerciseEditorList.append(card);
      });
    }

    function formatDuration(totalSeconds) {
      const hours = Math.floor(totalSeconds / 3600);
      const minutes = Math.floor((totalSeconds % 3600) / 60);
      const seconds = totalSeconds % 60;
      return [hours, minutes, seconds]
        .map((part) => String(part).padStart(2, "0"))
        .join(":");
    }

    function updateTimer() {
      if (timerStartedAt === null) {
        return;
      }

      const elapsedSeconds = Math.max(0, Math.floor((Date.now() - timerStartedAt) / 1000));
      timerDisplay.textContent = formatDuration(elapsedSeconds);
    }

    function formatStopwatch(elapsedMilliseconds) {
      const totalSeconds = Math.floor(elapsedMilliseconds / 1000);
      const minutes = Math.floor(totalSeconds / 60);
      const seconds = totalSeconds % 60;
      return `${String(minutes).padStart(2, "0")}:${String(seconds).padStart(2, "0")}`;
    }

    function updateStopwatch() {
      const elapsedMilliseconds = stopwatchElapsedMs
        + (stopwatchStartedAt === null ? 0 : Math.max(0, Date.now() - stopwatchStartedAt));
      stopwatchDisplay.textContent = formatStopwatch(elapsedMilliseconds);
    }

    function updateProgress() {
      const completedSetCount = exerciseList.querySelectorAll(".set-checkbox:checked").length;
      progressBar.value = completedSetCount;
      progressCount.textContent = `${completedSetCount} von ${totalSetCount} Sätzen erledigt`;
      progressPercent.textContent = `${Math.round((completedSetCount / totalSetCount) * 100)}%`;
    }

    function setSetCheckEnabled(enabled, reset = false) {
      exerciseList.querySelectorAll(".set-checkbox").forEach((checkbox) => {
        const entry = getSetEntry(checkbox.dataset.exerciseId, Number(checkbox.dataset.setIndex));
        if (reset) {
          checkbox.checked = false;
          entry.completed = false;
        }
        checkbox.disabled = !enabled;
      });
      updateProgress();
      if (reset) {
        saveSessionState();
      }
    }

    function isValidHistoryEntry(entry) {
      return entry !== null
        && typeof entry === "object"
        && typeof entry.id === "string"
        && (entry.type === "Oberkörper" || entry.type === "Unterkörper")
        && typeof entry.endedAt === "string"
        && Number.isFinite(Date.parse(entry.endedAt))
        && Number.isInteger(entry.durationSeconds)
        && entry.durationSeconds >= 0;
    }

    function loadWorkoutHistory() {
      try {
        const storedHistory = window.localStorage.getItem(historyStorageKey);
        if (storedHistory === null) {
          return [];
        }

        const parsedHistory = JSON.parse(storedHistory);
        if (!Array.isArray(parsedHistory) || !parsedHistory.every(isValidHistoryEntry)) {
          throw new Error("Stored workout history has an invalid format.");
        }
        return parsedHistory.sort((first, second) => Date.parse(second.endedAt) - Date.parse(first.endedAt));
      } catch (error) {
        console.error("Could not load workout history.", error);
        historyStatusMessage = "Der Trainingsverlauf konnte nicht geladen werden.";
        return [];
      }
    }

    function persistWorkoutHistory() {
      try {
        window.localStorage.setItem(historyStorageKey, JSON.stringify(workoutHistory));
        historyStatusMessage = "";
        return true;
      } catch (error) {
        console.error("Could not save workout history.", error);
        historyStatusMessage = "Der Trainingsverlauf konnte nicht gespeichert werden.";
        return false;
      }
    }

    function renderWorkoutHistory() {
      historyList.replaceChildren();
      workoutHistory.forEach((entry) => {
        const card = document.createElement("article");
        card.className = "history-entry";
        card.dataset.entryId = entry.id;
        card.setAttribute("role", "listitem");

        const details = document.createElement("div");
        const type = document.createElement("p");
        type.className = "history-type";
        type.textContent = entry.type;
        details.append(type);

        const dateTime = new Intl.DateTimeFormat("de-DE", {
          dateStyle: "medium",
          timeStyle: "short"
        }).format(new Date(entry.endedAt));
        const meta = document.createElement("p");
        meta.className = "history-meta";
        meta.textContent = `${dateTime} · Dauer ${formatDuration(entry.durationSeconds)}`;
        details.append(meta);

        const deleteButton = document.createElement("button");
        deleteButton.className = "history-delete";
        deleteButton.type = "button";
        deleteButton.dataset.entryId = entry.id;
        deleteButton.textContent = "Löschen";
        deleteButton.setAttribute("aria-label", `${entry.type} vom ${dateTime} löschen`);

        card.append(details, deleteButton);
        historyList.append(card);
      });

      historyStatus.textContent = historyStatusMessage;
      historyStatus.hidden = historyStatusMessage === "";
      historySection.hidden = workoutHistory.length === 0 && historyStatusMessage === "";
    }

    function deleteWorkoutHistoryEntry(entryId) {
      const entry = workoutHistory.find((item) => item.id === entryId);
      if (!entry) {
        return;
      }

      const dateTime = new Intl.DateTimeFormat("de-DE", {
        dateStyle: "medium",
        timeStyle: "short"
      }).format(new Date(entry.endedAt));
      if (!window.confirm(`${entry.type} vom ${dateTime} wirklich löschen?`)) {
        return;
      }

      workoutHistory = workoutHistory.filter((entry) => entry.id !== entryId);
      persistWorkoutHistory();
      renderWorkoutHistory();
    }

    function saveCompletedWorkout(durationSeconds) {
      if (currentWorkoutType === null) {
        return;
      }

      workoutHistory.unshift({
        id: `${Date.now()}-${Math.random().toString(36).slice(2, 8)}`,
        type: currentWorkoutType,
        endedAt: new Date().toISOString(),
        durationSeconds
      });
      persistWorkoutHistory();
      renderWorkoutHistory();
    }

    function saveEditedExercisePlan() {
      saveExercisePlan();
      pruneSessionEntries();
      saveSessionState();
      renderExerciseList();
      renderExerciseEditor();
    }

    function handleExerciseEditorChange(event) {
      const input = event.target;
      if (!input.matches(".exercise-editor input")) {
        return;
      }

      const index = Number(input.dataset.index);
      const field = input.dataset.field;
      let value = input.value.trim();

      if (field === "name") {
        if (value === "") {
          exerciseEditorStatus.textContent = "Der Übungsname darf nicht leer sein.";
          renderExerciseEditor();
          return;
        }
      } else {
        value = Number(value);
        const maximum = field === "sets" ? 30 : 1000;
        if (!Number.isInteger(value) || value < 1 || value > maximum) {
          exerciseEditorStatus.textContent = `Bitte einen gültigen Wert für ${field === "sets" ? "Sätze" : "Wiederholungen"} eingeben.`;
          renderExerciseEditor();
          return;
        }
      }

      exercises[index] = { ...exercises[index], [field]: value };
      saveEditedExercisePlan();
    }

    function handleExerciseEditorClick(event) {
      const button = event.target.closest("[data-action]");
      if (!button) {
        return;
      }

      const index = Number(button.dataset.index);
      const action = button.dataset.action;
      if (action === "delete") {
        if (exercises.length === 1) {
          exerciseEditorStatus.textContent = "Mindestens eine Übung muss im Trainingsplan bleiben.";
          return;
        }
        if (!window.confirm(`„${exercises[index].name}“ wirklich aus dem Trainingsplan löschen?`)) {
          return;
        }
        exercises.splice(index, 1);
      } else {
        const destination = action === "move-up" ? index - 1 : index + 1;
        if (destination < 0 || destination >= exercises.length) {
          return;
        }
        [exercises[index], exercises[destination]] = [exercises[destination], exercises[index]];
      }

      saveEditedExercisePlan();
    }

    function handleAddExercise(event) {
      event.preventDefault();
      const formData = new FormData(addExerciseForm);
      const exercise = {
        id: `exercise-${Date.now()}-${Math.random().toString(36).slice(2, 8)}`,
        name: String(formData.get("name")).trim(),
        sets: Number(formData.get("sets")),
        reps: Number(formData.get("reps"))
      };

      if (!isValidExercise(exercise) || exercise.name.length > 80) {
        exerciseEditorStatus.textContent = "Bitte einen Namen und gültige Satz- und Wiederholungszahlen eingeben.";
        return;
      }

      exercises.push(exercise);
      saveExercisePlan();
      pruneSessionEntries();
      saveSessionState();
      addExerciseForm.reset();
      renderExerciseList();
      renderExerciseEditor();
    }

    startTimerButton.addEventListener("click", () => {
      timerStartedAt = Date.now();
      timerDisplay.textContent = "00:00:00";
      timerStatus.textContent = "Training läuft.";
      startTimerButton.hidden = true;
      stopTimerButton.hidden = false;
      setExerciseEditingAllowed(false);
      setSetCheckEnabled(true, true);
      timerInterval = window.setInterval(updateTimer, 1000);
      saveSessionState();
    });

    stopTimerButton.addEventListener("click", () => {
      if (timerStartedAt === null) {
        return;
      }
      if (!window.confirm("Training wirklich beenden? Häkchen, Fortschritt und Trainingstimer werden zurückgesetzt.")) {
        return;
      }

      const durationSeconds = Math.max(0, Math.floor((Date.now() - timerStartedAt) / 1000));
      window.clearInterval(timerInterval);
      timerStartedAt = null;
      timerInterval = null;
      startTimerButton.textContent = "Training starten";
      startTimerButton.hidden = false;
      stopTimerButton.hidden = true;
      setExerciseEditingAllowed(true);
      saveCompletedWorkout(durationSeconds);
      currentWorkoutType = null;
      setSetCheckEnabled(false, true);
      timerDisplay.textContent = "00:00:00";
      timerStatus.textContent = "Training beendet. Du kannst direkt neu starten.";
    });

    stopwatchStartButton.addEventListener("click", () => {
      if (stopwatchStartedAt !== null) {
        return;
      }

      stopwatchStartedAt = Date.now();
      stopwatchStartButton.hidden = true;
      stopwatchPauseButton.hidden = false;
      updateStopwatchVisibility();
      stopwatchInterval = window.setInterval(updateStopwatch, 1000);
      updateStopwatch();
      saveSessionState();
    });

    stopwatchPauseButton.addEventListener("click", () => {
      if (stopwatchStartedAt === null) {
        return;
      }

      stopwatchElapsedMs += Math.max(0, Date.now() - stopwatchStartedAt);
      stopwatchStartedAt = null;
      window.clearInterval(stopwatchInterval);
      stopwatchInterval = null;
      stopwatchStartButton.textContent = "Weiter";
      stopwatchStartButton.hidden = false;
      stopwatchPauseButton.hidden = true;
      updateStopwatch();
      updateStopwatchVisibility();
      saveSessionState();
    });

    stopwatchResetButton.addEventListener("click", () => {
      if (stopwatchInterval !== null) {
        window.clearInterval(stopwatchInterval);
      }
      stopwatchStartedAt = null;
      stopwatchElapsedMs = 0;
      stopwatchInterval = null;
      stopwatchStartButton.textContent = "Starten";
      stopwatchStartButton.hidden = false;
      stopwatchPauseButton.hidden = true;
      updateStopwatch();
      updateStopwatchVisibility();
      saveSessionState();
    });

    document.addEventListener("visibilitychange", () => {
      updateTimer();
      updateStopwatch();
    });

    window.addEventListener("pagehide", saveSessionState);

    exerciseList.addEventListener("change", (event) => {
      if (event.target.classList.contains("set-checkbox")) {
        const entry = getSetEntry(event.target.dataset.exerciseId, Number(event.target.dataset.setIndex));
        entry.completed = event.target.checked;
        updateProgress();
        saveSessionState();
      }
    });

    exerciseList.addEventListener("input", (event) => {
      if (!event.target.classList.contains("set-value")) {
        return;
      }
      const entry = getSetEntry(event.target.dataset.exerciseId, Number(event.target.dataset.setIndex));
      entry[event.target.dataset.field] = event.target.value;
      saveSessionState();
    });

    editExercisesButton.addEventListener("click", () => {
      renderExerciseEditor();
      showView("exerciseEditor");
    });

    document.querySelector("[data-back-to-workout]").addEventListener("click", () => {
      showView("workout");
    });

    exerciseEditorList.addEventListener("change", handleExerciseEditorChange);
    exerciseEditorList.addEventListener("click", handleExerciseEditorClick);
    addExerciseForm.addEventListener("submit", handleAddExercise);

    historyList.addEventListener("click", (event) => {
      const deleteButton = event.target.closest(".history-delete");
      if (deleteButton) {
        deleteWorkoutHistoryEntry(deleteButton.dataset.entryId);
      }
    });

    historyList.addEventListener("pointerdown", (event) => {
      if (event.button !== 0) {
        return;
      }
      const card = event.target.closest(".history-entry");
      if (card) {
        activeSwipe = {
          entryId: card.dataset.entryId,
          pointerId: event.pointerId,
          startX: event.clientX,
          startY: event.clientY
        };
      }
    });

    function deleteSwipedHistoryEntry(event) {
      if (activeSwipe === null || event.pointerId !== activeSwipe.pointerId) {
        return false;
      }

      const deltaX = event.clientX - activeSwipe.startX;
      const deltaY = event.clientY - activeSwipe.startY;
      if (deltaX < -90 && Math.abs(deltaX) > Math.abs(deltaY)) {
        const { entryId } = activeSwipe;
        activeSwipe = null;
        deleteWorkoutHistoryEntry(entryId);
        return true;
      }
      return false;
    }

    window.addEventListener("pointermove", (event) => {
      deleteSwipedHistoryEntry(event);
    });

    window.addEventListener("pointerup", (event) => {
      if (activeSwipe === null || event.pointerId !== activeSwipe.pointerId) {
        return;
      }

      if (!deleteSwipedHistoryEntry(event)) {
        activeSwipe = null;
      }
    });

    window.addEventListener("pointercancel", (event) => {
      if (activeSwipe !== null && event.pointerId === activeSwipe.pointerId) {
        activeSwipe = null;
      }
    });

    function createExerciseCard(exercise) {
      const card = document.createElement("article");
      card.className = "exercise";

      const title = document.createElement("h2");
      title.textContent = exercise.name;
      card.append(title);

      const plan = document.createElement("p");
      plan.className = "exercise-plan";
      plan.textContent = `${exercise.sets} Sätze × ${exercise.reps} Wiederholungen`;
      card.append(plan);

      const setList = document.createElement("div");
      setList.className = "set-list";

      for (let setIndex = 0; setIndex < exercise.sets; setIndex += 1) {
        const row = document.createElement("div");
        row.className = "set-row";
        const setData = getSetEntry(exercise.id, setIndex);

        const setComplete = document.createElement("label");
        setComplete.className = "set-complete";

        const checkbox = document.createElement("input");
        checkbox.className = "set-checkbox";
        checkbox.type = "checkbox";
        checkbox.disabled = true;
        checkbox.checked = setData.completed;
        checkbox.dataset.exerciseId = exercise.id;
        checkbox.dataset.setIndex = String(setIndex);
        checkbox.setAttribute("aria-label", `${exercise.name}, Satz ${setIndex + 1} erledigt`);
        setComplete.append(checkbox);

        const setNumber = document.createElement("span");
        setNumber.textContent = `Satz ${setIndex + 1}`;
        setComplete.append(setNumber);
        row.append(setComplete);

        [
          { label: "Gewicht (kg)", name: "weight", step: "any", placeholder: "z. B. 40" },
          { label: "Wdh. geschafft", name: "reps", step: "1", placeholder: `Ziel: ${exercise.reps}` }
        ].forEach((field) => {
          const label = document.createElement("label");
          label.className = "field-label";
          label.append(document.createTextNode(field.label));

          const input = document.createElement("input");
          input.className = "set-value";
          input.type = "number";
          input.min = "0";
          input.step = field.step;
          input.inputMode = field.step === "1" ? "numeric" : "decimal";
          input.placeholder = field.placeholder;
          input.setAttribute("aria-label", `${exercise.name}, Satz ${setIndex + 1}: ${field.label}`);
          input.name = `exercise-${exercise.id}-set-${setIndex + 1}-${field.name}`;
          input.dataset.exerciseId = exercise.id;
          input.dataset.setIndex = String(setIndex);
          input.dataset.field = field.name;
          input.value = setData[field.name];
          label.append(input);
          row.append(label);
        });

        setList.append(row);
      }

      card.append(setList);
      return card;
    }

    function restoreTimers() {
      setSetCheckEnabled(timerStartedAt !== null);
      if (timerStartedAt !== null) {
        timerDisplay.textContent = formatDuration(Math.max(0, Math.floor((Date.now() - timerStartedAt) / 1000)));
        timerStatus.textContent = "Training läuft.";
        startTimerButton.hidden = true;
        stopTimerButton.hidden = false;
        setExerciseEditingAllowed(false);
        timerInterval = window.setInterval(updateTimer, 1000);
      } else {
        timerDisplay.textContent = "00:00:00";
        startTimerButton.hidden = false;
        stopTimerButton.hidden = true;
        setExerciseEditingAllowed(true);
      }

      if (stopwatchStartedAt !== null) {
        stopwatchStartButton.hidden = true;
        stopwatchPauseButton.hidden = false;
        stopwatchInterval = window.setInterval(updateStopwatch, 1000);
      } else if (stopwatchElapsedMs > 0) {
        stopwatchStartButton.textContent = "Weiter";
        stopwatchStartButton.hidden = false;
        stopwatchPauseButton.hidden = true;
      }
      updateStopwatch();
      updateStopwatchVisibility();

      if (timerStartedAt !== null) {
        showView("workout");
      }
    }

    exercisePlans = {
      "Oberkörper": loadExercisePlan("Oberkörper"),
      "Unterkörper": loadExercisePlan("Unterkörper")
    };
    loadSessionState();
    exercises = exercisePlans[currentWorkoutType || "Oberkörper"];
    workoutTitle.textContent = currentWorkoutType || "Oberkörper";
    renderExerciseList();
    renderExerciseEditor();
    workoutHistory = loadWorkoutHistory();
    renderWorkoutHistory();
    restoreTimers();

    document.querySelectorAll(".tile").forEach((tile) => {
      tile.addEventListener("click", () => {
        if (timerStartedAt !== null) {
          showView("workout");
          return;
        }

        currentWorkoutType = tile.dataset.area;
        exercises = exercisePlans[currentWorkoutType];
        workoutTitle.textContent = currentWorkoutType;
        exerciseEditorStatus.textContent = "";
        renderExerciseList();
        renderExerciseEditor();
        showView("workout");
      });
    });

    document.querySelectorAll("[data-back]").forEach((button) => {
      button.addEventListener("click", () => showView("home"));
    });
  </script>
</body>
</html>
