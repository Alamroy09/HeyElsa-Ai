<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>HeyElsaAI Community Quiz</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    /* small custom styles */
    body { font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; }
    .option:disabled { cursor: default; }
    .answer-pill { background-color: #d1fae5; color: #065f46; padding: .45rem .65rem; border-radius: .5rem; display: inline-block; font-weight: 600; }
    .fade { transition: all .28s ease; opacity: 1; transform: translateY(0); }
    .fade.hidden { opacity: 0; transform: translateY(6px); height: 0; overflow: hidden; padding: 0; margin: 0; }
  </style>
</head>
<body class="bg-gradient-to-b from-slate-50 to-white min-h-screen flex items-center justify-center p-6">

  <div id="app" class="w-full max-w-3xl bg-white rounded-2xl shadow-xl overflow-hidden transition-all duration-500">
    <!-- content injected by JS -->
  </div>

<script>
/* =========================
   Fresh 10 Questions (English)
   ========================= */
const QUESTIONS = [
  {
    q: "What primary user problem does HeyElsaAI aim to solve?",
    options: [
      "Faster block confirmations",
      "Making DeFi interactions simple using natural language",
      "Lowering token listing fees",
      "Providing NFT artwork"
    ],
    answer: 1
  },
  {
    q: "Which wallet security approach is HeyElsaAI known to use?",
    options: [
      "Single private key stored locally",
      "Multi-Party Computation (MPC) shares",
      "Only hardware wallet integration",
      "Password-based cloud key storage"
    ],
    answer: 1
  },
  {
    q: "What does ‘intent-based flow’ mean for HeyElsaAI?",
    options: [
      "It generates referral intent URLs",
      "Users express what they want and the system plans execution",
      "It only displays intent logs",
      "It schedules social posts automatically"
    ],
    answer: 1
  },
  {
    q: "Which of the following is a notable HeyElsaAI feature?",
    options: [
      "Automatic on-chain execution from plain English commands",
      "Creating new proof-of-work chains",
      "Building only NFT marketplaces",
      "Centralized custody of all funds"
    ],
    answer: 0
  },
  {
    q: "What is a likely purpose of their Points / engagement system?",
    options: [
      "To sell user data exclusively",
      "To reward early users and prepare for token incentives",
      "To enforce paid subscriptions only",
      "To provide free gas forever"
    ],
    answer: 1
  },
  {
    q: "Which audience is HeyElsaAI primarily targeting?",
    options: [
      "Only institutional hedge funds",
      "Everyday users who want simpler DeFi UX",
      "Only NFT artists",
      "On-chain games only"
    ],
    answer: 1
  },
  {
    q: "HeyElsaAI’s developer offering (SDK/API) primarily helps:",
    options: [
      "Integrate intent agents into wallets and apps",
      "Host static websites",
      "Mine new tokens programmatically",
      "Automatically create animations"
    ],
    answer: 0
  },
  {
    q: "Which technical layer is central for HeyElsaAI to act on behalf of users?",
    options: [
      "Natural-language intent parser + agent execution",
      "Pure frontend templates",
      "Legacy FTP servers",
      "Manual CSV batch uploads"
    ],
    answer: 0
  },
  {
    q: "What is a realistic risk for users when using AI-driven DeFi agents?",
    options: [
      "Intent misinterpretation leading to wrong transactions",
      "Unlimited free tokens",
      "Guaranteed 100% profit",
      "Automatic identity verification with government"
    ],
    answer: 0
  },
  {
    q: "How should an early user approach HeyElsaAI right now?",
    options: [
      "Use it for learning and small interactions, verify before large moves",
      "Send all funds immediately and trust the protocol",
      "Avoid entirely because it is illegal",
      "Only use for social media management"
    ],
    answer: 0
  }
];

/* =========================
   App State & Helpers
   ========================= */
let state = {
  page: 'start',    // 'start' | 'quiz' | 'result'
  index: 0,
  answers: Array(QUESTIONS.length).fill(null),
  score: 0
};

const app = document.getElementById('app');

/* Utility: create safe HTML from template strings */
function html(strings, ...values) {
  return strings.reduce((acc, s, i) => acc + s + (values[i] || ''), '');
}

/* =========================
   Start Page (Professional)
   ========================= */
function renderStart() {
  app.innerHTML = html`
    <div class="px-8 py-12 text-center">
      <div class="mx-auto w-20 h-20 mb-5 bg-gradient-to-br from-indigo-600 to-pink-500 rounded-2xl flex items-center justify-center text-white font-bold text-3xl shadow-lg">EL</div>
      <h1 class="text-3xl font-semibold text-slate-800 mb-2">HeyElsaAI Community Quiz</h1>
      <p class="text-slate-500 mb-6">10 questions · Quick read · Learn more about HeyElsaAI</p>

      <div class="max-w-xl mx-auto text-left bg-slate-50 border border-slate-100 rounded-xl p-5 mb-8">
        <p class="text-sm text-slate-700 mb-2"><strong>What to expect</strong></p>
        <ul class="text-sm text-slate-500 space-y-2">
          <li>• Short multiple choice questions about HeyElsaAI concepts and features.</li>
          <li>• Results show your score and let you reveal correct answers one-by-one.</li>
          <li>• Use this for community learning, sharing, or onboarding activities.</li>
        </ul>
      </div>

      <div class="flex items-center justify-center gap-4">
        <button id="startBtn" class="px-8 py-3 rounded-xl bg-gradient-to-r from-indigo-600 to-pink-500 text-white text-base font-medium hover:shadow-xl transition">Start Quiz</button>
        <button id="howBtn" class="px-5 py-3 rounded-xl border border-slate-200 bg-white text-sm text-slate-600 hover:bg-slate-50">How it works</button>
      </div>

      <div class="mt-8 text-sm text-slate-400">Arcium style UI · Built for communities</div>
    </div>
  `;

  document.getElementById('startBtn').addEventListener('click', () => {
    state.page = 'quiz';
    state.index = 0;
    state.answers = Array(QUESTIONS.length).fill(null);
    state.score = 0;
    renderQuiz();
  });

  document.getElementById('howBtn').addEventListener('click', () => {
    alert("Answer questions one by one. Each selection will show correct/incorrect color briefly. After finishing you'll get a score and can reveal correct answers per question.");
  });
}

/* =========================
   Quiz Page
   ========================= */
function renderQuiz() {
  const q = QUESTIONS[state.index];
  app.innerHTML = html`
    <div class="p-6">
      <div class="flex items-center justify-between mb-4">
        <div class="text-sm text-slate-500">Question ${state.index + 1} of ${QUESTIONS.length}</div>
        <div class="text-sm text-slate-500">Score: ${state.score}</div>
      </div>

      <div class="w-full h-2 bg-slate-100 rounded-full mb-4 overflow-hidden">
        <div class="h-2 bg-indigo-500 rounded-full transition-all" style="width:${((state.index + 1)/QUESTIONS.length)*100}%"></div>
      </div>

      <div class="bg-slate-50 p-6 rounded-xl mb-4">
        <h2 class="text-lg font-medium text-slate-800 mb-3">${escapeHtml(q.q)}</h2>

        <div class="grid grid-cols-1 gap-3">
          ${q.options.map((opt, i) => `
            <button class="option text-left p-3 rounded-lg border bg-white hover:bg-indigo-50 border-slate-200 transition" data-i="${i}">
              <div class="flex items-center gap-3">
                <div class="w-7 h-7 rounded-full bg-slate-100 flex items-center justify-center text-xs font-semibold text-slate-500">${String.fromCharCode(65+i)}</div>
                <div class="text-sm text-slate-700">${escapeHtml(opt)}</div>
              </div>
            </button>
          `).join('')}
        </div>

        <div class="flex items-center gap-3 mt-5">
          <button id="prevBtn" class="px-3 py-2 rounded-lg border bg-white text-sm text-slate-700 ${state.index===0 ? 'opacity-50 cursor-not-allowed' : '' }">Previous</button>
          <div class="ml-auto flex gap-2">
            <button id="skipBtn" class="px-3 py-2 rounded-lg border bg-white text-sm text-slate-700">Skip</button>
            <button id="nextBtn" class="px-4 py-2 rounded-lg bg-indigo-600 text-white text-sm">Next</button>
          </div>
        </div>

      </div>

      <div class="text-xs text-slate-400">Tip: You can change your answer by clicking a different option before you move forward.</div>
    </div>
  `;

  // attach listeners for options
  document.querySelectorAll('.option').forEach(btn => {
    btn.addEventListener('click', () => {
      if (btn.disabled) return;
      const selected = Number(btn.getAttribute('data-i'));
      handleSelection(selected);
    });
  });

  document.getElementById('prevBtn').addEventListener('click', () => {
    if (state.index === 0) return;
    state.index--;
    renderQuiz();
  });

  document.getElementById('nextBtn').addEventListener('click', () => {
    // if no answer selected, move forward but leave null
    state.index++;
    if (state.index >= QUESTIONS.length) {
      // finalize score (recompute)
      computeScore();
      state.page = 'result';
      renderResult();
    } else {
      renderQuiz();
    }
  });

  document.getElementById('skipBtn').addEventListener('click', () => {
    state.index++;
    if (state.index >= QUESTIONS.length) {
      computeScore();
      state.page = 'result';
      renderResult();
    } else {
      renderQuiz();
    }
  });
}

/* handle selection: mark UI accordingly then advance after short delay */
function handleSelection(selectedIndex) {
  const q = QUESTIONS[state.index];
  // store answer
  state.answers[state.index] = selectedIndex;

  // UI feedback: mark correct/incorrect
  const btns = Array.from(document.querySelectorAll('.option'));
  const correct = q.answer;
  btns.forEach((b, idx) => {
    b.disabled = true;
    if (idx === correct) {
      b.classList.add('bg-green-50', 'border-green-300');
    } else if (idx === selectedIndex && idx !== correct) {
      b.classList.add('bg-red-50', 'border-red-300');
    }
  });

  // small delay then go to next
  setTimeout(() => {
    state.index++;
    if (state.index >= QUESTIONS.length) {
      computeScore();
      state.page = 'result';
      renderResult();
    } else {
      renderQuiz();
    }
  }, 850);
}

/* Score compute */
function computeScore() {
  let s = 0;
  for (let i=0;i<QUESTIONS.length;i++){
    if (state.answers[i] === QUESTIONS[i].answer) s++;
  }
  state.score = s;
}

/* =========================
   Result Page (Show Correct Answer toggle)
   ========================= */
function renderResult() {
  // Build question blocks with Show Correct Answer button (toggle)
  const blocks = QUESTIONS.map((q, i) => {
    return `
      <div class="p-4 border rounded-lg mb-3">
        <div class="flex items-start gap-3">
          <div class="text-sm font-medium">Q${i+1}.</div>
          <div class="text-sm text-slate-700 flex-1">${escapeHtml(q.q)}</div>
          <div class="ml-auto text-sm text-slate-500">${state.answers[i] === null ? 'Unanswered' : 'Your: ' + String.fromCharCode(65 + (state.answers[i] ?? 0))}</div>
        </div>

        <div class="mt-3">
          <button class="show-btn inline-flex items-center gap-2 px-3 py-2 rounded-lg bg-indigo-600 text-white text-sm" data-i="${i}">Show Correct Answer</button>

          <div class="mt-3 answer-container fade hidden" id="answer-${i}">
            <span class="answer-pill"> ${String.fromCharCode(65 + q.answer)}. ${escapeHtml(q.options[q.answer])}</span>
          </div>
        </div>
      </div>
    `;
  }).join('');

  app.innerHTML = html`
    <div class="p-6">
      <div class="text-center py-6">
        <div class="text-5xl font-bold text-indigo-600">${state.score}</div>
        <div class="text-sm text-slate-500 mt-1">out of ${QUESTIONS.length}</div>
        <h3 class="mt-3 text-lg font-semibold">${state.score >= 8 ? "Great job!" : state.score >= 5 ? "Nice effort!" : "Keep learning!"}</h3>
        <p class="text-slate-500 mt-2">Click the button below each question to reveal the correct answer.</p>
      </div>

      <div class="mb-6">
        ${blocks}
      </div>

      <div class="flex flex-col items-center gap-3 mt-4">
        <button id="retake" class="px-5 py-2 rounded-lg bg-white border border-slate-300 text-slate-700 hover:bg-slate-50">Retake Quiz</button>
        <a id="followX" href="https://x.com/heyelsaai" target="_blank" class="px-5 py-2 rounded-lg bg-gradient-to-r from-indigo-600 to-pink-500 text-white hover:shadow-md transition">Follow on X</a>
        <p class="text-xs text-slate-400 mt-3">Built by Rubel</p>
      </div>
    </div>
  `;

  // attach toggle handlers
  document.querySelectorAll('.show-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      const i = Number(btn.getAttribute('data-i'));
      const container = document.getElementById('answer-'+i);
      if (!container) return;
      const isHidden = container.classList.contains('hidden');
      if (isHidden) {
        container.classList.remove('hidden');
        // force reflow to animate (optional)
        setTimeout(()=> container.classList.remove('hidden'), 10);
        btn.textContent = 'Hide Correct Answer';
      } else {
        container.classList.add('hidden');
        btn.textContent = 'Show Correct Answer';
      }
    });
  });

  document.getElementById('retake').addEventListener('click', () => {
    state.page = 'start';
    renderStart();
  });
}

/* =========================
   Helpers & Init
   ========================= */

/* escape HTML to be safe */
function escapeHtml(text) {
  if (!text && text !== 0) return '';
  return String(text)
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;");
}

// initial render
renderStart();

</script>
</body>
</html># HeyElsa-Ai
