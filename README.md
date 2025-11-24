<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Learner Driver Syllabus – Instructor App</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    :root {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      color-scheme: light dark;
      --bg: #0f172a;
      --card-bg: #111827;
      --card-border: #1f2937;
      --accent: #38bdf8;
      --accent-soft: rgba(56, 189, 248, 0.15);
      --text-main: #e5e7eb;
      --text-muted: #9ca3af;
      --danger: #f97373;
      --radius-lg: 18px;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      background: radial-gradient(circle at top, #1f2937 0, #020617 55%, #000 100%);
      color: var(--text-main);
    }

    .app {
      max-width: 1080px;
      margin: 0 auto;
      padding: 12px 12px 60px;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 10;
      padding: 10px 8px 12px;
      backdrop-filter: blur(14px);
      background: linear-gradient(to bottom,
        rgba(15, 23, 42, 0.96),
        rgba(15, 23, 42, 0.85),
        transparent);
    }

    .title {
      font-size: 1.25rem;
      font-weight: 650;
      letter-spacing: 0.02em;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .title span.logo-dot {
      width: 10px;
      height: 10px;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 30%, #e5e7eb, #22d3ee);
      box-shadow: 0 0 10px rgba(56,189,248,0.9);
    }

    .subtitle {
      font-size: 0.8rem;
      color: var(--text-muted);
      margin-top: 3px;
    }

    .layout {
      display: grid;
      grid-template-columns: minmax(0, 0.9fr) minmax(0, 2.1fr);
      gap: 12px;
      margin-top: 8px;
    }

    @media (max-width: 820px) {
      .layout {
        grid-template-columns: minmax(0, 1fr);
      }
    }

    .card {
      border-radius: var(--radius-lg);
      border: 1px solid var(--card-border);
      background: radial-gradient(circle at top left, #111827, #020617);
      box-shadow:
        0 18px 40px rgba(0, 0, 0, 0.65),
        0 0 0 1px rgba(148, 163, 184, 0.05);
      padding: 12px;
    }

    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
      gap: 8px;
    }

    .card-title {
      font-size: 0.9rem;
      font-weight: 600;
      letter-spacing: 0.03em;
      text-transform: uppercase;
      color: var(--text-muted);
    }

    .pill {
      font-size: 0.7rem;
      padding: 3px 8px;
      border-radius: 999px;
      border: 1px solid rgba(148, 163, 184, 0.5);
      color: var(--text-muted);
      display: inline-flex;
      align-items: center;
      gap: 4px;
      white-space: nowrap;
    }

    .pill-dot {
      width: 5px;
      height: 5px;
      border-radius: 999px;
      background: #22c55e;
      box-shadow: 0 0 6px rgba(34,197,94,0.9);
    }

    label { font-size: 0.8rem; }

    .field-group {
      display: flex;
      flex-direction: column;
      gap: 4px;
      margin-bottom: 8px;
    }

    .field-row {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
    }

    input[type="text"],
    select {
      background: #020617;
      border-radius: 999px;
      border: 1px solid rgba(148, 163, 184, 0.55);
      color: var(--text-main);
      padding: 7px 12px;
      font-size: 0.8rem;
      min-width: 0;
    }

    input[type="text"]::placeholder {
      color: #6b7280;
    }

    select { padding-right: 22px; }

    button {
      border-radius: 999px;
      border: none;
      cursor: pointer;
      padding: 7px 14px;
      font-size: 0.8rem;
      font-weight: 500;
      background: linear-gradient(to right, #22d3ee, #38bdf8);
      color: #020617;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      box-shadow: 0 10px 24px rgba(56,189,248,0.45);
      white-space: nowrap;
    }

    button.secondary {
      background: transparent;
      color: var(--text-muted);
      border: 1px solid rgba(148,163,184,0.5);
      box-shadow: none;
    }

    button.small {
      padding: 5px 10px;
      font-size: 0.75rem;
      box-shadow: none;
    }

    button[disabled] {
      opacity: 0.5;
      cursor: not-allowed;
      box-shadow: none;
    }

    .pupil-stats {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 4px;
      font-size: 0.75rem;
      color: var(--text-muted);
    }

    .badge {
      border-radius: 999px;
      padding: 3px 8px;
      border: 1px solid rgba(148,163,184,0.4);
      background: rgba(15,23,42,0.75);
    }

    .progress-bar {
      position: relative;
      width: 100%;
      height: 6px;
      border-radius: 999px;
      background: rgba(15,23,42,0.9);
      overflow: hidden;
      margin-top: 6px;
    }

    .progress-fill {
      position: absolute;
      inset: 0;
      width: 0%;
      border-radius: inherit;
      background: linear-gradient(to right, #22d3ee, #38bdf8);
      transition: width 0.25s ease-out;
    }

    .syllabus-header-row {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 6px;
    }

    .syllabus-header-row small {
      color: var(--text-muted);
      font-size: 0.75rem;
    }

    .section-list {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .section {
      border-radius: 14px;
      border: 1px solid rgba(55,65,81,0.9);
      background: radial-gradient(circle at top left, #020617, #020617);
      overflow: hidden;
    }

    .section-header {
      padding: 7px 9px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      cursor: pointer;
    }

    .section-main {
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .section-title {
      font-size: 0.8rem;
      font-weight: 600;
    }

    .section-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 4px;
      font-size: 0.7rem;
      color: var(--text-muted);
      align-items: center;
    }

    .section-pill {
      padding: 2px 6px;
      border-radius: 999px;
      border: 1px solid rgba(148, 163, 184, 0.4);
    }

    .chevron {
      font-size: 0.7rem;
      opacity: 0.8;
    }

    .section-progress {
      height: 4px;
      border-radius: 999px;
      background: rgba(31, 41, 55, 0.95);
      overflow: hidden;
      margin-top: 2px;
    }

    .section-progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(to right, #22c55e, #a3e635);
      transition: width 0.25s ease-out;
    }

    .section-body {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.25s ease-out, border-top 0.25s ease-out, background 0.25s ease-out;
      border-top: 1px solid transparent;
      background: rgba(15,23,42,0.7);
    }

    .section-body.open {
      border-top: 1px solid rgba(31,41,55,1);
      padding: 6px 9px 6px;
      max-height: 900px;
    }

    .item {
      display: flex;
      align-items: flex-start;
      gap: 8px;
      padding: 3px 0;
      justify-content: space-between;
    }

    .item-label {
      font-size: 0.8rem;
      line-height: 1.3;
      flex: 1;
      padding-right: 8px;
    }

    .rating-group {
      display: flex;
      gap: 4px;
      flex-shrink: 0;
      align-items: center;
    }

    .rating-pill {
      min-width: 24px;
      min-height: 24px;
      padding: 2px 6px;
      border-radius: 999px;
      border: 1px solid rgba(148,163,184,0.6);
      font-size: 0.75rem;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      background: rgba(15,23,42,0.9);
      color: var(--text-muted);
      user-select: none;
      touch-action: manipulation;
    }

    .rating-pill.active {
      border-color: var(--accent);
      background: var(--accent-soft);
      color: var(--text-main);
      box-shadow: 0 0 0 1px rgba(56,189,248,0.5);
    }

    .rating-pill.zero-active {
      border-color: rgba(148,163,184,0.5);
      background: transparent;
      color: #4b5563;
      box-shadow: none;
    }

    .rating-legend {
      font-size: 0.7rem;
      color: var(--text-muted);
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 6px;
      align-items: center;
    }

    .rating-legend span.key {
      border-radius: 999px;
      border: 1px solid rgba(148,163,184,0.4);
      padding: 2px 6px;
    }

    .no-pupil-warning {
      font-size: 0.8rem;
      color: var(--danger);
      margin-bottom: 4px;
    }

    .footer-note {
      margin-top: 10px;
      font-size: 0.7rem;
      color: var(--text-muted);
      text-align: right;
    }

    .playlist-row {
      display: flex;
      justify-content: flex-end;
      margin-bottom: 6px;
    }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <div class="title">
        <span class="logo-dot"></span>
        Learner Driver Syllabus
      </div>
      <div class="subtitle">
        In-car checklist – per-pupil progress (0–3 scale)
      </div>
    </header>

    <div class="layout">
      <!-- Pupil management / overview -->
      <section class="card" id="pupilCard">
        <div class="card-header">
          <div class="card-title">Pupil & session</div>
          <div class="pill">
            <span class="pill-dot"></span>
            Offline – stored on this device
          </div>
        </div>

        <div class="field-group">
          <label for="newPupilName">Add new pupil</label>
          <div class="field-row">
            <input
              type="text"
              id="newPupilName"
              placeholder="e.g. Alex – Tue 10am, Auto"
              autocomplete="off"
            />
            <button id="addPupilBtn" type="button">
              ➕ Add
            </button>
          </div>
        </div>

        <div class="field-group">
          <label for="pupilSelect">Current pupil</label>
          <div class="field-row">
            <select id="pupilSelect">
              <option value="">— Select or add a pupil —</option>
            </select>
            <button id="deletePupilBtn" class="secondary" type="button">
              🗑 Remove
            </button>
          </div>
        </div>

        <div class="pupil-stats" id="pupilStats" aria-live="polite"></div>

        <div class="progress-bar" aria-hidden="true">
          <div class="progress-fill" id="overallProgressFill"></div>
        </div>

        <p class="footer-note">
          Tip: bookmark this page or “Add to Home Screen” for quick access.
        </p>
      </section>

      <!-- Syllabus sections -->
      <section class="card">
        <div class="card-header syllabus-header-row">
          <div>
            <div class="card-title">Syllabus checklist</div>
            <small>0–3 scale per item, saved per pupil.</small>
          </div>
          <div class="pill">
            🎚 Tap 0–3 for each skill
          </div>
        </div>

        <!-- Playlist button -->
        <div class="playlist-row">
          <button
            class="small secondary"
            type="button"
            onclick="window.open('https://www.youtube.com/playlist?list=PLHuieogrDrGt9kw40KYARE-uG8w7eRlEr', '_blank')"
          >
            📺 Open Exeter Tricky Areas playlist
          </button>
        </div>

        <div class="rating-legend">
          <strong>Scale:</strong>
          <span class="key">0 – No knowledge</span>
          <span class="key">1 – Introduced</span>
          <span class="key">2 – Getting there</span>
          <span class="key">3 – Sorted</span>
        </div>

        <div id="noPupilWarning" class="no-pupil-warning" style="display:none;">
          Select a pupil first – ratings are stored per pupil.
        </div>

        <div id="sectionList" class="section-list"></div>
      </section>
    </div>
  </div>

  <script>
    // ---------------------------
    // Syllabus data
    // ---------------------------
    var syllabusData = [
      {
        id: "mirrors",
        title: "Awareness and use of mirrors",
        skills: ["Awareness"],
        items: [
          { id: "mirrors-number-plate", text: "I can read a number plate from 20 metres away" },
          { id: "mirrors-footbrake", text: "I know which mirror I should use before applying the footbrake and why" },
          { id: "mirrors-left-signal", text: "I know which mirror I should use before signalling or steering left (and why)" },
          { id: "mirrors-right-signal", text: "I know which mirror I should use before signalling or steering right (and why)" },
          { id: "mirrors-blind-spots", text: "I know where the car’s blind spots are – and when and why I should check blind spots as well as mirrors" },
          { id: "mirrors-multiple-actions", text: "I know which combination of mirrors are needed when planning more than one action (e.g. braking and steering left) and why" },
          { id: "mirrors-dutch-reach", text: "I understand the benefits of the ‘Dutch reach’ technique when opening the doors to exit the car" }
        ]
      },
      {
        id: "prestart",
        title: "Pre-start prep & checks",
        skills: ["Car Control"],
        items: [
          { id: "prestart-seat-position", text: "I can adjust seat, head restraint, steering wheel and mirrors, and ensure the door is closed and locked correctly" },
          { id: "prestart-dash-lights", text: "I understand the dashboard’s lights and dials" },
          { id: "prestart-windows", text: "I can open and close the driver’s side window" },
          { id: "prestart-wipers", text: "I can switch on the front and rear windscreen wipers and operate washers" },
          { id: "prestart-indicators", text: "With engine off – I can indicate left and right and explain when it’s appropriate to do so" },
          { id: "prestart-demisters", text: "I can operate the front and rear demisters" },
          { id: "prestart-horn", text: "I can sound the horn appropriately" },
          { id: "prestart-engine-on-off", text: "I can switch the engine on and off safely" },
          { id: "prestart-handbrake", text: "I can comfortably apply and release the handbrake correctly" }
        ]
      },
      {
        id: "making-car-stop",
        title: "Making the car stop",
        skills: ["Car Control"],
        items: [
          { id: "stop-footbrake-location", text: "I know where the footbrake is located and what it does" },
          { id: "stop-smooth", text: "I can brake to a progressive and smooth stop using the footbrake" },
          { id: "stop-accuracy", text: "I can stop accurately at a chosen point (e.g. at a line) to replicate give-way or traffic lights" },
          { id: "stop-firm", text: "I can stop the car firmly – as if in an emergency" },
          { id: "stop-secure", text: "I can ‘secure the car’ after stopping before removing my feet from the footbrake" }
        ]
      },
      {
        id: "making-car-go",
        title: "Making the car go (automatic)",
        skills: ["Car Control"],
        items: [
          { id: "go-gears-understanding", text: "I understand the two gears used when planning to move forwards or backwards" },
          { id: "go-drive-creep", text: "I understand and can control the unassisted ‘creep’ speed in Drive" },
          { id: "go-accelerator-control", text: "I can gently increase and control speed above creep using the accelerator" },
          { id: "go-effect-speed-steering", text: "I understand how higher speed affects steering control" },
          { id: "go-creep-0-1", text: "I can select Drive and creep the car between 0–1 mph, then return to a stop smoothly" },
          { id: "go-move-off-smooth", text: "I can move off smoothly, then increase or decrease speed and return to Drive’s default speed" }
        ]
      },
      {
        id: "making-car-turn",
        title: "Making the car turn",
        skills: ["Car Control"],
        items: [
          { id: "turn-eyes-hands-link", text: "I understand that my hands follow my eyes – by looking where I want to go, I control how much and when to steer" },
          { id: "turn-straight-line", text: "I can maintain a straight line without veering left or right" },
          { id: "turn-parking-position-left", text: "I can steer accurately to the left to finish reasonably close to and parallel with the kerb or bay lines (‘parking position’)" },
          { id: "turn-driving-position-right", text: "I can steer accurately to the right to finish in a good ‘normal driving position’" },
          { id: "turn-figure-eight", text: "I can steer comfortably and accurately in a figure of 8, removing steering at the correct times" },
          { id: "turn-90deg-assisted", text: "With instructor controlling the footbrake, I can turn 90° left/right and straighten up" },
          { id: "turn-90deg-self", text: "I can creep at 0–2 mph while steering 90° to face the other way, removing steering at the right time" }
        ]
      },
      {
        id: "moving-off-roadside",
        title: "Moving off from the side of the road",
        skills: ["Car Control", "Awareness", "Judgement"],
        items: [
          { id: "mo-understand-process", text: "I understand the process for moving off safely into the normal driving position" },
          { id: "mo-when-signal", text: "I understand when a signal is needed and how it could confuse others if misused" },
          { id: "mo-prepare-car", text: "I can prepare the car correctly, selecting Drive" },
          { id: "mo-observations", text: "I can use effective all-round observations to decide if it is safe to move off" },
          { id: "mo-judge-gap", text: "I can judge when to go, without affecting traffic ahead or behind" },
          { id: "mo-control", text: "I can set off under control and steer into the normal driving position (about 1 metre from the kerb/parked vehicles)" }
        ]
      },
      {
        id: "parking-roadside",
        title: "Parking up at the side of the road",
        skills: ["Car Control", "Awareness", "Forward Planning"],
        items: [
          { id: "park-understand-criteria", text: "I understand the criteria for a safe, legal and convenient place to stop on the left" },
          { id: "park-select-location", text: "I can choose a safe, legal and convenient place to stop the car" },
          { id: "park-mirrors-before", text: "I can use the relevant mirrors to check for other road users before parking up" },
          { id: "park-signal", text: "I can apply a timely signal when needed to warn others of my intention" },
          { id: "park-steering-accuracy", text: "I can use accurate steering to stop within a reasonable distance from the kerb" },
          { id: "park-smooth-stop", text: "I can bring the car to a smooth, gentle stop" },
          { id: "park-secure-car", text: "I can secure the car properly before removing my feet from the footbrake" }
        ]
      },
      {
        id: "meeting-traffic",
        title: "Meeting traffic",
        skills: ["Car Control", "Awareness", "Forward Planning", "Judgement"],
        items: [
          { id: "meet-priority-my-side", text: "I understand who has priority when parked vehicles are on my side of the road" },
          { id: "meet-priority-opposite-side", text: "I understand who has priority when parked vehicles are on the opposite side of the road" },
          { id: "meet-priority-both-sides", text: "I understand who has priority when parked vehicles are on both sides" },
          { id: "meet-priority-given", text: "I understand that priority is something I’m given, not something I own" },
          { id: "meet-hold-back", text: "I understand what ‘hold back’ means and how it prevents confusing traffic behind" },
          { id: "meet-scan-ahead", text: "I can scan the road ahead for meeting traffic situations" },
          { id: "meet-judge-go-or-wait", text: "I can judge whether to go or hold back to allow traffic ahead to continue" },
          { id: "meet-stop-when-needed", text: "I can comfortably stop and hold back when necessary" },
          { id: "meet-move-off-again", text: "I can decide when it’s safe to move off again and use effective observations" },
          { id: "meet-clearance-parked", text: "I can give adequate clearance when passing parked vehicles" }
        ]
      }
    ];

    // ---------------------------
    // State + persistence
    // ---------------------------
    var STORAGE_KEY = "learner_syllabus_v2";

    var appState = {
      pupils: [],
      ticksByPupil: {}, // { pupilName: { itemId: rating 0-3 } }
      currentPupil: ""
    };

    function loadState() {
      try {
        var stored = window.localStorage.getItem(STORAGE_KEY);
        if (!stored) return;
        var parsed = JSON.parse(stored);
        if (parsed && typeof parsed === "object") {
          if (parsed.pupils && parsed.pupils instanceof Array) {
            appState.pupils = parsed.pupils;
          }
          if (parsed.ticksByPupil && typeof parsed.ticksByPupil === "object") {
            appState.ticksByPupil = parsed.ticksByPupil;
          }
          if (parsed.currentPupil && typeof parsed.currentPupil === "string") {
            appState.currentPupil = parsed.currentPupil;
          }
        }
      } catch (e) {
        console.log("Could not load state", e);
      }
    }

    function saveState() {
      try {
        var payload = JSON.stringify(appState);
        window.localStorage.setItem(STORAGE_KEY, payload);
      } catch (e) {
        console.log("Could not save state", e);
      }
    }

    function ensurePupilState(name) {
      if (!appState.ticksByPupil[name]) {
        appState.ticksByPupil[name] = {};
      }
    }

    function getAllItemIds() {
      var ids = [];
      for (var i = 0; i < syllabusData.length; i++) {
        var section = syllabusData[i];
        if (section.items && section.items.length) {
          for (var j = 0; j < section.items.length; j++) {
            ids.push(section.items[j].id);
          }
        }
      }
      return ids;
    }

    // ---------------------------
    // DOM references
    // ---------------------------
    var pupilSelect = document.getElementById("pupilSelect");
    var addPupilBtn = document.getElementById("addPupilBtn");
    var deletePupilBtn = document.getElementById("deletePupilBtn");
    var newPupilNameInput = document.getElementById("newPupilName");
    var sectionListEl = document.getElementById("sectionList");
    var pupilStatsEl = document.getElementById("pupilStats");
    var overallProgressFillEl = document.getElementById("overallProgressFill");
    var noPupilWarningEl = document.getElementById("noPupilWarning");

    // ---------------------------
    // Rendering helpers
    // ---------------------------

    function renderPupilSelect() {
      while (pupilSelect.firstChild) {
        pupilSelect.removeChild(pupilSelect.firstChild);
      }

      var defaultOpt = document.createElement("option");
      defaultOpt.value = "";
      defaultOpt.textContent = "— Select or add a pupil —";
      pupilSelect.appendChild(defaultOpt);

      for (var i = 0; i < appState.pupils.length; i++) {
        var name = appState.pupils[i];
        var opt = document.createElement("option");
        opt.value = name;
        opt.textContent = name;
        pupilSelect.appendChild(opt);
      }

      pupilSelect.value = appState.currentPupil || "";
      updateNoPupilWarning();
      updateDeletePupilButtonState();
      updatePupilStatsAndOverall();
    }

    function updateDeletePupilButtonState() {
      deletePupilBtn.disabled = !appState.currentPupil;
    }

    function updateNoPupilWarning() {
      noPupilWarningEl.style.display = appState.currentPupil ? "none" : "block";
    }

    function calculateProgressForPupil(pupilName) {
      var allIds = getAllItemIds();
      var totalItems = allIds.length;
      var maxScore = totalItems * 3;

      if (!pupilName || !appState.ticksByPupil[pupilName]) {
        return { totalItems: totalItems, sumScore: 0, maxScore: maxScore };
      }
      var map = appState.ticksByPupil[pupilName];
      var sumScore = 0;
      for (var i = 0; i < allIds.length; i++) {
        var id = allIds[i];
        var val = map[id];
        if (typeof val === "number") {
          if (val < 0) val = 0;
          if (val > 3) val = 3;
          sumScore += val;
        }
      }
      return { totalItems: totalItems, sumScore: sumScore, maxScore: maxScore };
    }

    function calculateSectionProgress(sectionId, pupilName) {
      var section = null;
      for (var i = 0; i < syllabusData.length; i++) {
        if (syllabusData[i].id === sectionId) {
          section = syllabusData[i];
          break;
        }
      }
      if (!section) {
        return { totalItems: 0, sumScore: 0, maxScore: 0 };
      }

      var totalItems = section.items.length;
      var maxScore = totalItems * 3;

      if (!pupilName || !appState.ticksByPupil[pupilName]) {
        return { totalItems: totalItems, sumScore: 0, maxScore: maxScore };
      }

      var map = appState.ticksByPupil[pupilName];
      var sumScore = 0;
      for (var j = 0; j < section.items.length; j++) {
        var item = section.items[j];
        var val = map[item.id];
        if (typeof val === "number") {
          if (val < 0) val = 0;
          if (val > 3) val = 3;
          sumScore += val;
        }
      }

      return { totalItems: totalItems, sumScore: sumScore, maxScore: maxScore };
    }

    function updatePupilStatsAndOverall() {
      var pupilName = appState.currentPupil;
      var stats = calculateProgressForPupil(pupilName);
      var totalItems = stats.totalItems;
      var sumScore = stats.sumScore;
      var maxScore = stats.maxScore;

      pupilStatsEl.innerHTML = "";

      if (!pupilName) {
        pupilStatsEl.innerHTML = '<span class="badge">No pupil selected</span>';
        overallProgressFillEl.style.width = "0%";
        return;
      }

      var overallPercent = maxScore > 0 ? Math.round((sumScore / maxScore) * 100) : 0;
      var avgScore = totalItems ? (sumScore / totalItems).toFixed(1) : "0.0";

      var badge1 = document.createElement("span");
      badge1.className = "badge";
      badge1.textContent = "Overall: " + overallPercent + "% of syllabus (avg " + avgScore + "/3)";

      var badge2 = document.createElement("span");
      badge2.className = "badge";
      badge2.textContent = "Pupil: " + pupilName;

      pupilStatsEl.appendChild(badge1);
      pupilStatsEl.appendChild(badge2);

      overallProgressFillEl.style.width = overallPercent + "%";
    }

    function buildRatingGroup(itemId, sectionId) {
      var group = document.createElement("div");
      group.className = "rating-group";
      group.setAttribute("data-item-id", itemId);
      group.setAttribute("data-section-id", sectionId);

      for (var value = 0; value <= 3; value++) {
        var pill = document.createElement("div");
        pill.className = "rating-pill";
        pill.textContent = String(value);
        pill.setAttribute("data-value", String(value));
        group.appendChild(pill);
      }

      group.addEventListener("click", function (event) {
        var target = event.target || event.srcElement;
        if (!target || !target.getAttribute) return;
        var valueAttr = target.getAttribute("data-value");
        if (valueAttr === null) return;

        var pupilName = appState.currentPupil;
        if (!pupilName) {
          updateNoPupilWarning();
          return;
        }
        ensurePupilState(pupilName);

        var rating = parseInt(valueAttr, 10);
        var itemId = group.getAttribute("data-item-id");
        var sectionId = group.getAttribute("data-section-id");

        appState.ticksByPupil[pupilName][itemId] = rating;
        saveState();
        updateRatingGroupUI(group, rating);

        // find section element
        var el = group.parentNode;
        while (el && (!el.classList || !el.classList.contains("section"))) {
          el = el.parentNode;
        }
        if (el) {
          updateSectionProgress(el, sectionId);
        }
        updatePupilStatsAndOverall();
      });

      return group;
    }

    function updateRatingGroupUI(group, rating) {
      var pills = group.getElementsByClassName("rating-pill");
      for (var i = 0; i < pills.length; i++) {
        var p = pills[i];
        var v = parseInt(p.getAttribute("data-value"), 10);
        p.classList.remove("active");
        p.classList.remove("zero-active");
        if (v === 0 && rating === 0) {
          p.classList.add("zero-active");
        } else if (v === rating && rating > 0) {
          p.classList.add("active");
        }
      }
    }

    function renderSections() {
      sectionListEl.innerHTML = "";

      for (var i = 0; i < syllabusData.length; i++) {
        var section = syllabusData[i];

        var sectionEl = document.createElement("div");
        sectionEl.className = "section";
        sectionEl.setAttribute("data-section-id", section.id);

        var headerEl = document.createElement("div");
        headerEl.className = "section-header";

        var headerMain = document.createElement("div");
        headerMain.className = "section-main";

        var titleEl = document.createElement("div");
        titleEl.className = "section-title";
        titleEl.textContent = section.title;
        headerMain.appendChild(titleEl);

        var metaEl = document.createElement("div");
        metaEl.className = "section-meta";

        var skillsPill = document.createElement("span");
        skillsPill.className = "section-pill";
        skillsPill.textContent = section.skills.join(", ");
        metaEl.appendChild(skillsPill);

        var countSpan = document.createElement("span");
        countSpan.className = "section-pill";
        var prog = calculateSectionProgress(section.id, appState.currentPupil);
        var avgScore = prog.totalItems ? (prog.sumScore / prog.totalItems).toFixed(1) : "0.0";
        countSpan.textContent = "Avg " + avgScore + "/3";
        countSpan.setAttribute("data-role", "section-count");
        metaEl.appendChild(countSpan);

        headerMain.appendChild(metaEl);

        var sectionProgress = document.createElement("div");
        sectionProgress.className = "section-progress";
        var sectionProgressFill = document.createElement("div");
        sectionProgressFill.className = "section-progress-fill";
        var sectionPercent = prog.maxScore > 0 ? Math.round((prog.sumScore / prog.maxScore) * 100) : 0;
        sectionProgressFill.style.width = sectionPercent + "%";
        sectionProgressFill.setAttribute("data-role", "section-progress-fill");
        sectionProgress.appendChild(sectionProgressFill);
        headerMain.appendChild(sectionProgress);

        headerEl.appendChild(headerMain);

        var chevron = document.createElement("div");
        chevron.className = "chevron";
        chevron.textContent = "▼";
        headerEl.appendChild(chevron);

        sectionEl.appendChild(headerEl);

        var bodyEl = document.createElement("div");
        bodyEl.className = "section-body";

        for (var j = 0; j < section.items.length; j++) {
          var item = section.items[j];
          var itemEl = document.createElement("div");
          itemEl.className = "item";

          var labelEl = document.createElement("div");
          labelEl.className = "item-label";
          labelEl.textContent = item.text;

          var ratingGroup = buildRatingGroup(item.id, section.id);
          var pupilName = appState.currentPupil;
          var rating = 0;
          if (pupilName &&
              appState.ticksByPupil[pupilName] &&
              typeof appState.ticksByPupil[pupilName][item.id] === "number") {
            rating = appState.ticksByPupil[pupilName][item.id];
          }
          updateRatingGroupUI(ratingGroup, rating);

          itemEl.appendChild(labelEl);
          itemEl.appendChild(ratingGroup);

          bodyEl.appendChild(itemEl);
        }

        sectionEl.appendChild(bodyEl);
        sectionListEl.appendChild(sectionEl);

        // Expand/collapse
        (function(body) {
          headerEl.addEventListener("click", function () {
            var isOpen = body.classList.contains("open");
            var openBodies = document.getElementsByClassName("section-body");
            for (var k = 0; k < openBodies.length; k++) {
              openBodies[k].classList.remove("open");
            }
            if (!isOpen) {
              body.classList.add("open");
            }
          });
        })(bodyEl);
      }
    }

    function updateSectionProgress(sectionEl, sectionId) {
      var prog = calculateSectionProgress(sectionId, appState.currentPupil);
      var countEl = sectionEl.querySelector('[data-role="section-count"]');
      var fillEl = sectionEl.querySelector('[data-role="section-progress-fill"]');
      var avgScore = prog.totalItems ? (prog.sumScore / prog.totalItems).toFixed(1) : "0.0";
      if (countEl) {
        countEl.textContent = "Avg " + avgScore + "/3";
      }
      var sectionPercent = prog.maxScore > 0 ? Math.round((prog.sumScore / prog.maxScore) * 100) : 0;
      if (fillEl) {
        fillEl.style.width = sectionPercent + "%";
      }
    }

    function refreshRatingsForCurrentPupil() {
      var pupilName = appState.currentPupil;
      var sections = document.getElementsByClassName("section");
      for (var i = 0; i < sections.length; i++) {
        var sectionEl = sections[i];
        var sectionId = sectionEl.getAttribute("data-section-id");
        var bodyEl = sectionEl.querySelector(".section-body");
        if (!bodyEl) continue;
        var groups = bodyEl.getElementsByClassName("rating-group");
        for (var j = 0; j < groups.length; j++) {
          var group = groups[j];
          var itemId = group.getAttribute("data-item-id");
          var rating = 0;
          if (pupilName &&
              appState.ticksByPupil[pupilName] &&
              typeof appState.ticksByPupil[pupilName][itemId] === "number") {
            rating = appState.ticksByPupil[pupilName][itemId];
          }
          updateRatingGroupUI(group, rating);
        }
        updateSectionProgress(sectionEl, sectionId);
      }
    }

    // ---------------------------
    // Event wiring
    // ---------------------------

    addPupilBtn.addEventListener("click", function () {
      var name = newPupilNameInput.value;
      if (!name) return;
      name = name.trim();
      if (!name) return;

      if (appState.pupils.indexOf(name) !== -1) {
        appState.currentPupil = name;
        newPupilNameInput.value = "";
        renderPupilSelect();
        refreshRatingsForCurrentPupil();
        saveState();
        return;
      }

      appState.pupils.push(name);
      ensurePupilState(name);
      appState.currentPupil = name;
      newPupilNameInput.value = "";
      saveState();
      renderPupilSelect();
      refreshRatingsForCurrentPupil();
    });

    pupilSelect.addEventListener("change", function () {
      var selected = pupilSelect.value;
      appState.currentPupil = selected || "";
      updateNoPupilWarning();
      updateDeletePupilButtonState();
      refreshRatingsForCurrentPupil();
      updatePupilStatsAndOverall();
      saveState();
    });

    deletePupilBtn.addEventListener("click", function () {
      var name = appState.currentPupil;
      if (!name) return;
      var ok = window.confirm('Remove pupil "' + name + '" and all saved ratings for them?');
      if (!ok) return;

      var newList = [];
      for (var i = 0; i < appState.pupils.length; i++) {
        if (appState.pupils[i] !== name) {
          newList.push(appState.pupils[i]);
        }
      }
      appState.pupils = newList;
      delete appState.ticksByPupil[name];
      appState.currentPupil = "";
      saveState();
      renderPupilSelect();
      refreshRatingsForCurrentPupil();
    });

    // ---------------------------
    // Init
    // ---------------------------
    (function init() {
      loadState();
      renderPupilSelect();
      renderSections();
      refreshRatingsForCurrentPupil();
      updateNoPupilWarning();
      updateDeletePupilButtonState();
      updatePupilStatsAndOverall();
    })();
  </script>
</body>
</html>
