<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Chilokot High School — Result Sheet &amp; GPA Calculator</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background: linear-gradient(180deg, #f1f5f9 0%, #f8fafc 100%);
      color: #0f172a;
    }
    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    input[type="number"] {
      -moz-appearance: textfield;
    }
    @media print {
      body {
        background: #ffffff !important;
      }
      .no-print {
        display: none !important;
      }
      .print-card {
        box-shadow: none !important;
        border: 1px solid #cbd5e1 !important;
      }
    }
  </style>
</head>
<body class="min-h-screen antialiased">
  <!-- Toast Notification -->
  <div id="toast" class="no-print fixed bottom-5 right-5 z-50 hidden max-w-sm rounded-xl bg-slate-900 px-4 py-3 text-sm font-medium text-white shadow-xl ring-1 ring-white/10 transition-all"></div>

  <!-- In-page Confirmation Modal -->
  <div id="confirm-modal" class="no-print fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 p-4 backdrop-blur-sm">
    <div class="w-full max-w-sm rounded-2xl bg-white p-5 shadow-2xl ring-1 ring-slate-200">
      <h3 class="text-base font-bold text-slate-900" id="confirm-title">Confirm Action</h3>
      <p class="mt-1.5 text-sm text-slate-600" id="confirm-message">Are you sure you want to proceed?</p>
      <div class="mt-5 flex justify-end gap-2">
        <button id="confirm-cancel" class="rounded-xl border border-slate-200 bg-slate-50 px-4 py-2 text-xs font-semibold text-slate-700 hover:bg-slate-100">Cancel</button>
        <button id="confirm-ok" class="rounded-xl bg-rose-600 px-4 py-2 text-xs font-semibold text-white hover:bg-rose-700">Delete</button>
      </div>
    </div>
  </div>

  <!-- Top Header -->
  <header class="no-print border-b border-emerald-900/20 bg-gradient-to-r from-slate-900 via-emerald-900 to-teal-800 text-white shadow-md">
    <div class="mx-auto flex max-w-6xl flex-col gap-3.5 px-4 py-4 sm:flex-row sm:items-center sm:justify-between">
      <div class="flex items-center gap-3">
        <div class="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-white/15 ring-1 ring-white/25 backdrop-blur-sm">
          <svg class="h-6 w-6 text-emerald-200" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l9-5-9-5-9 5 9 5z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z" />
          </svg>
        </div>
        <div>
          <h1 class="text-lg font-extrabold tracking-tight sm:text-xl">Chilokot High School — Result Sheet &amp; GPA System</h1>
          <p class="text-xs text-emerald-100/90">Class 6–10 (Half-Yearly, Annual, Pre-Test, Test &amp; SSC) • Separate CQ, MCQ &amp; Practical Pass Checks</p>
        </div>
      </div>

      <nav class="flex flex-wrap items-center gap-2">
        <button id="btn-nav-calculator" class="rounded-xl bg-white px-3.5 py-2 text-xs font-semibold text-emerald-900 shadow-sm transition hover:bg-emerald-50 sm:text-sm">Marks Entry</button>
        <button id="btn-nav-sheet" class="rounded-xl bg-white/10 px-3.5 py-2 text-xs font-semibold text-white ring-1 ring-white/15 transition hover:bg-white/20 sm:text-sm">Saved Result Sheet (<span id="sheet-count-badge">0</span>)</button>
        <button id="btn-nav-rules" class="rounded-xl bg-white/10 px-3.5 py-2 text-xs font-semibold text-white ring-1 ring-white/15 transition hover:bg-white/20 sm:text-sm">Pass &amp; Grade Rules</button>
      </nav>
    </div>
  </header>

  <main class="mx-auto max-w-6xl px-3 py-6 sm:px-6">
    <!-- VIEW 1: CALCULATOR & MARKSHEET -->
    <section id="view-calculator" class="space-y-5">
      <!-- Group Selector + Action Bar -->
      <div class="no-print flex flex-col gap-3 rounded-2xl border border-slate-200/90 bg-white p-4 shadow-sm sm:flex-row sm:items-center sm:justify-between">
        <div>
          <span class="block text-[11px] font-bold uppercase tracking-wider text-slate-400">Academic Group</span>
          <div class="mt-1.5 flex flex-wrap gap-2" role="tablist" aria-label="Academic Group">
            <button data-group="science" class="group-tab rounded-xl px-4 py-2 text-sm font-semibold transition">Science</button>
            <button data-group="humanities" class="group-tab rounded-xl px-4 py-2 text-sm font-semibold transition">Humanities</button>
            <button data-group="business" class="group-tab rounded-xl px-4 py-2 text-sm font-semibold transition">Business Studies</button>
          </div>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button id="btn-fill-sample" class="inline-flex items-center gap-1.5 rounded-xl border border-emerald-200 bg-emerald-50 px-3.5 py-2 text-xs font-semibold text-emerald-800 transition hover:bg-emerald-100 sm:text-sm">Fill Sample Marks</button>
          <button id="btn-reset-marks" class="inline-flex items-center gap-1.5 rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2 text-xs font-semibold text-slate-700 transition hover:bg-slate-100 sm:text-sm">Clear Marks</button>
          <button id="btn-print" class="inline-flex items-center gap-1.5 rounded-xl bg-slate-900 px-3.5 py-2 text-xs font-semibold text-white shadow-sm transition hover:bg-slate-800 sm:text-sm">Print / Save PDF</button>
        </div>
      </div>

      <!-- Result Summary Banner -->
      <div id="result-banner" class="print-card overflow-hidden rounded-2xl border border-slate-200/90 bg-white shadow-sm">
        <div class="h-1.5 w-full bg-gradient-to-r from-emerald-600 via-teal-500 to-emerald-700"></div>
        <div class="grid grid-cols-1 gap-5 p-5 lg:grid-cols-12 lg:items-center">
          <div class="lg:col-span-5">
            <div class="flex flex-wrap items-center gap-2">
              <div id="status-badge" class="inline-flex items-center rounded-full px-3 py-1 text-xs font-bold"></div>
              <span id="group-label-badge" class="rounded-full bg-slate-100 px-3 py-1 text-xs font-semibold text-slate-700"></span>
              <span id="exam-label-badge" class="rounded-full bg-teal-50 px-3 py-1 text-xs font-semibold text-teal-800 ring-1 ring-teal-200/60"></span>
            </div>
            <h2 class="mt-2.5 text-xl font-extrabold tracking-tight text-slate-900" id="summary-student-name">Student Result Summary</h2>
            <p class="mt-1 text-xs font-medium text-slate-500 sm:text-sm" id="summary-student-meta"></p>
            <p id="fail-reason-text" class="mt-2.5 hidden rounded-xl border border-rose-200 bg-rose-50 px-3 py-2 text-xs font-medium text-rose-700"></p>
          </div>

          <div class="grid grid-cols-2 gap-3 sm:grid-cols-4 lg:col-span-7">
            <div class="rounded-2xl bg-gradient-to-br from-emerald-700 to-teal-700 p-3.5 text-center text-white shadow-sm">
              <div class="text-[11px] font-semibold uppercase tracking-wide text-emerald-100">Final GPA</div>
              <div id="final-gpa" class="mt-1 text-3xl font-extrabold tracking-tight">0.00</div>
              <div id="final-grade" class="mt-0.5 text-xs font-semibold text-emerald-100">Grade: F</div>
            </div>
            <div class="rounded-2xl border border-slate-200 bg-slate-50/80 p-3.5 text-center">
              <div class="text-[11px] font-semibold uppercase tracking-wide text-slate-500">Without 4th Sub</div>
              <div id="without-fourth-gpa" class="mt-1 text-2xl font-bold text-slate-800">0.00</div>
              <div class="mt-0.5 text-[11px] text-slate-500">9 Core Subjects</div>
            </div>
            <div class="rounded-2xl border border-slate-200 bg-slate-50/80 p-3.5 text-center">
              <div class="text-[11px] font-semibold uppercase tracking-wide text-slate-500">4th Sub Bonus</div>
              <div id="fourth-bonus" class="mt-1 text-2xl font-bold text-teal-700">+0.00</div>
              <div class="mt-0.5 text-[11px] text-slate-500">(GP - 2.00)</div>
            </div>
            <div class="rounded-2xl border border-slate-200 bg-slate-50/80 p-3.5 text-center">
              <div class="text-[11px] font-semibold uppercase tracking-wide text-slate-500">Total Marks</div>
              <div id="total-marks" class="mt-1 text-2xl font-bold text-slate-800">0</div>
              <div id="total-max-marks" class="mt-0.5 text-[11px] text-slate-500">Out of 1150</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Student Details Form -->
      <div class="print-card rounded-2xl border border-slate-200/90 bg-white p-4 shadow-sm sm:p-5">
        <div class="mb-3.5 flex items-center justify-between">
          <h3 class="text-sm font-bold text-slate-800 sm:text-base">Student &amp; Exam Information</h3>
          <span class="no-print inline-flex items-center gap-1.5 rounded-full bg-emerald-50 px-2.5 py-0.5 text-[11px] font-semibold text-emerald-700 ring-1 ring-emerald-200/70">
            <span class="h-1.5 w-1.5 rounded-full bg-emerald-500"></span> Auto-saved locally
          </span>
        </div>

        <div class="grid grid-cols-1 gap-3 sm:grid-cols-2 lg:grid-cols-6">
          <div class="lg:col-span-2">
            <label for="stu-name" class="mb-1 block text-xs font-semibold text-slate-600">Student Name</label>
            <input id="stu-name" type="text" value="Tanvir Ahmed" placeholder="Enter student name" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm font-medium focus:border-emerald-600 focus:outline-none focus:ring-2 focus:ring-emerald-100" />
          </div>
          <div>
            <label for="stu-roll" class="mb-1 block text-xs font-semibold text-slate-600">Roll Number</label>
            <input id="stu-roll" type="text" value="104521" placeholder="Roll No." class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm font-medium focus:border-emerald-600 focus:outline-none focus:ring-2 focus:ring-emerald-100" />
          </div>
          <div>
            <label for="stu-class" class="mb-1 block text-xs font-semibold text-slate-600">Class</label>
            <select id="stu-class" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-medium focus:border-emerald-600 focus:outline-none focus:ring-2 focus:ring-emerald-100">
              <option value="Class 6">Class 6</option>
              <option value="Class 7">Class 7</option>
              <option value="Class 8">Class 8</option>
              <option value="Class 9">Class 9</option>
              <option value="Class 10" selected>Class 10</option>
            </select>
          </div>
          <div>
            <label for="stu-exam" class="mb-1 block text-xs font-semibold text-slate-600">Exam Type</label>
            <select id="stu-exam" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-medium focus:border-emerald-600 focus:outline-none focus:ring-2 focus:ring-emerald-100">
              <option value="Half-Yearly Exam">Half-Yearly Exam</option>
              <option value="Annual Exam">Annual Exam</option>
              <option value="Pre-Test Exam">Pre-Test Exam</option>
              <option value="Test Exam" selected>Test Exam</option>
              <option value="SSC Final Exam">SSC Final Exam</option>
            </select>
          </div>
          <div>
            <label for="stu-year" class="mb-1 block text-xs font-semibold text-slate-600">Exam Year</label>
            <input id="stu-year" type="text" value="2026" placeholder="2026" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm font-medium focus:border-emerald-600 focus:outline-none focus:ring-2 focus:ring-emerald-100" />
          </div>
        </div>

        <div class="mt-3 grid grid-cols-1 gap-3 sm:grid-cols-2">
          <div>
            <label for="stu-school" class="mb-1 block text-xs font-semibold text-slate-600">School Name</label>
            <input id="stu-school" type="text" value="Chilokot High School" placeholder="Enter school name" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm font-medium focus:border-emerald-600 focus:outline-none focus:ring-2 focus:ring-emerald-100" />
          </div>
          <div>
            <label for="fourth-subject-select" class="mb-1 block text-xs font-semibold text-slate-600">4th Subject (Optional)</label>
            <select id="fourth-subject-select" class="w-full rounded-xl border border-emerald-300 bg-emerald-50/40 px-3 py-2 text-sm font-semibold text-slate-800 focus:border-emerald-600 focus:outline-none focus:ring-2 focus:ring-emerald-100"></select>
          </div>
        </div>
      </div>

      <!-- Marks Entry Table -->
      <div class="print-card overflow-hidden rounded-2xl border border-slate-200/90 bg-white shadow-sm">
        <div class="flex flex-col gap-2.5 border-b border-slate-200 bg-slate-50/80 px-4 py-3.5 sm:flex-row sm:items-center sm:justify-between">
          <div>
            <h3 class="text-sm font-bold text-slate-800 sm:text-base">Subject-wise Marks Entry &amp; Auto Result</h3>
            <p class="text-xs text-slate-500">Must pass CQ, MCQ, and Practical components individually (33% minimum in each).</p>
          </div>
          <button id="btn-add-to-sheet" class="no-print inline-flex items-center justify-center gap-1.5 rounded-xl bg-emerald-700 px-4 py-2.5 text-xs font-semibold text-white shadow-sm transition hover:bg-emerald-800 sm:text-sm">
            <span>+ Save to Result Sheet</span>
          </button>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full min-w-[760px] border-collapse text-left text-sm">
            <thead>
              <tr class="border-b border-slate-200 bg-slate-100/80 text-xs font-semibold text-slate-600">
                <th class="px-4 py-3">Subject (Code)</th>
                <th class="px-3 py-3 text-center">CQ / Written</th>
                <th class="px-3 py-3 text-center">MCQ</th>
                <th class="px-3 py-3 text-center">Practical</th>
                <th class="px-3 py-3 text-center">Total</th>
                <th class="px-3 py-3 text-center">Grade</th>
                <th class="px-3 py-3 text-center">Point</th>
                <th class="px-4 py-3 text-center">Status</th>
              </tr>
            </thead>
            <tbody id="marks-table-body" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- VIEW 2: MULTI-STUDENT CLASS RESULT SHEET -->
    <section id="view-sheet" class="hidden space-y-5">
      <div class="rounded-2xl border border-slate-200/90 bg-white p-5 shadow-sm">
        <div class="flex flex-col gap-3 lg:flex-row lg:items-center lg:justify-between">
          <div>
            <h2 class="text-lg font-bold text-slate-900">Saved Class / Batch Result Sheet</h2>
            <p class="text-xs text-slate-500 sm:text-sm">All saved records stay permanently in your browser until you delete them. Export a JSON backup to move across devices.</p>
          </div>
          <div class="flex flex-wrap gap-2">
            <select id="sheet-filter-class" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs font-medium text-slate-700 sm:text-sm">
              <option value="all">All Classes</option>
              <option value="Class 6">Class 6</option>
              <option value="Class 7">Class 7</option>
              <option value="Class 8">Class 8</option>
              <option value="Class 9">Class 9</option>
              <option value="Class 10">Class 10</option>
            </select>
            <select id="sheet-filter-group" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs font-medium text-slate-700 sm:text-sm">
              <option value="all">All Groups</option>
              <option value="science">Science</option>
              <option value="humanities">Humanities</option>
              <option value="business">Business Studies</option>
            </select>
            <button id="btn-export-csv" class="rounded-xl bg-emerald-700 px-3.5 py-2 text-xs font-semibold text-white transition hover:bg-emerald-800 sm:text-sm">Export CSV</button>
            <button id="btn-export-json" class="rounded-xl border border-slate-300 bg-white px-3.5 py-2 text-xs font-semibold text-slate-700 transition hover:bg-slate-50 sm:text-sm">Backup JSON</button>
            <label for="input-import-json" class="cursor-pointer rounded-xl border border-slate-300 bg-white px-3.5 py-2 text-xs font-semibold text-slate-700 transition hover:bg-slate-50 sm:text-sm">Restore JSON</label>
            <input id="input-import-json" type="file" accept=".json,application/json" class="hidden" />
            <button id="btn-clear-sheet" class="rounded-xl border border-rose-200 bg-rose-50 px-3.5 py-2 text-xs font-semibold text-rose-700 transition hover:bg-rose-100 sm:text-sm">Delete All</button>
          </div>
        </div>

        <div class="mt-4 overflow-x-auto">
          <table class="w-full min-w-[820px] border-collapse text-left text-sm">
            <thead>
              <tr class="border-b border-slate-200 bg-slate-100 text-xs font-semibold text-slate-600">
                <th class="px-3 py-3">Roll</th>
                <th class="px-3 py-3">Student Name</th>
                <th class="px-3 py-3">Class &amp; Exam</th>
                <th class="px-3 py-3">Group</th>
                <th class="px-3 py-3 text-center">Total Marks</th>
                <th class="px-3 py-3 text-center">GPA</th>
                <th class="px-3 py-3 text-center">Grade</th>
                <th class="px-3 py-3 text-center">Status</th>
                <th class="no-print px-3 py-3 text-center">Actions</th>
              </tr>
            </thead>
            <tbody id="class-sheet-body" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- VIEW 3: PASS MARKS & GRADING RULES -->
    <section id="view-rules" class="hidden space-y-5">
      <div class="grid grid-cols-1 gap-5 lg:grid-cols-2">
        <div class="rounded-2xl border border-slate-200/90 bg-white p-5 shadow-sm">
          <h2 class="text-base font-bold text-slate-900 sm:text-lg">Grading Scale (33% Pass, 80% A+)</h2>
          <div class="mt-3 overflow-x-auto">
            <table class="w-full border-collapse text-sm">
              <thead>
                <tr class="border-b border-slate-200 bg-slate-50 text-xs font-semibold text-slate-600">
                  <th class="px-3 py-2 text-left">Marks Range (%)</th>
                  <th class="px-3 py-2 text-center">Out of 100</th>
                  <th class="px-3 py-2 text-center">Out of 50 (ICT)</th>
                  <th class="px-3 py-2 text-center">Grade</th>
                  <th class="px-3 py-2 text-center">Point</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100 text-center">
                <tr class="bg-emerald-50/40 font-semibold text-emerald-800"><td class="px-3 py-2 text-left">80% – 100%</td><td>80 – 100</td><td>40 – 50</td><td>A+</td><td>5.00</td></tr>
                <tr><td class="px-3 py-2 text-left">70% – 79%</td><td>70 – 79</td><td>35 – 39</td><td>A</td><td>4.00</td></tr>
                <tr><td class="px-3 py-2 text-left">60% – 69%</td><td>60 – 69</td><td>30 – 34</td><td>A-</td><td>3.50</td></tr>
                <tr><td class="px-3 py-2 text-left">50% – 59%</td><td>50 – 59</td><td>25 – 29</td><td>B</td><td>3.00</td></tr>
                <tr><td class="px-3 py-2 text-left">40% – 49%</td><td>40 – 49</td><td>20 – 24</td><td>C</td><td>2.00</td></tr>
                <tr><td class="px-3 py-2 text-left">33% – 39%</td><td>33 – 39</td><td>17 – 19</td><td>D</td><td>1.00</td></tr>
                <tr class="bg-rose-50/40 text-rose-700"><td class="px-3 py-2 text-left">0% – 32%</td><td>0 – 32</td><td>0 – 16</td><td>F</td><td>0.00</td></tr>
              </tbody>
            </table>
          </div>
        </div>

        <div class="rounded-2xl border border-slate-200/90 bg-white p-5 shadow-sm">
          <h2 class="text-base font-bold text-slate-900 sm:text-lg">CQ, MCQ &amp; Practical Pass Marks</h2>
          <div class="mt-3 space-y-3 text-sm text-slate-700">
            <div class="rounded-xl border border-slate-200 bg-slate-50 p-3">
              <div class="font-bold text-slate-900">1. Non-Practical 100-Mark Subjects</div>
              <p class="mt-1 text-xs text-slate-600">Math, Religion, BGS, General Science, Accounting, History, Civics, etc.</p>
              <ul class="mt-1.5 list-inside list-disc text-xs">
                <li>CQ (Creative Question) out of 70: <strong>Pass 23</strong></li>
                <li>MCQ (Multiple Choice) out of 30: <strong>Pass 10</strong></li>
                <li>Total out of 100: <strong>Pass 33</strong></li>
              </ul>
            </div>
            <div class="rounded-xl border border-slate-200 bg-slate-50 p-3">
              <div class="font-bold text-slate-900">2. Practical-Based 100-Mark Subjects</div>
              <p class="mt-1 text-xs text-slate-600">Physics, Chemistry, Biology, Higher Math, Agriculture, Home Science</p>
              <ul class="mt-1.5 list-inside list-disc text-xs">
                <li>CQ out of 50: <strong>Pass 17</strong></li>
                <li>MCQ out of 25: <strong>Pass 8</strong></li>
                <li>Practical out of 25: <strong>Pass 8</strong></li>
              </ul>
            </div>
            <div class="rounded-xl border border-slate-200 bg-slate-50 p-3">
              <div class="font-bold text-slate-900">3. Information &amp; Communication Technology (ICT - 50 Marks)</div>
              <ul class="mt-1.5 list-inside list-disc text-xs">
                <li>MCQ out of 25: <strong>Pass 8</strong></li>
                <li>Practical out of 25: <strong>Pass 8</strong></li>
                <li>Total out of 50: <strong>Pass 17</strong> (A+ at 40)</li>
              </ul>
            </div>
            <div class="rounded-xl border border-emerald-200 bg-emerald-50/50 p-3">
              <div class="font-bold text-emerald-900">4. Bangla, English &amp; 4th Subject Rules</div>
              <p class="mt-1 text-xs text-emerald-800">Bangla (1st + 2nd) and English (1st + 2nd) each combine to 200 marks (pass 66). Points above 2.00 in the 4th subject are added as a bonus to the 9 compulsory subjects, divided by 9, and capped at 5.00.</p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <script>
    (function () {
      const GROUP_NAMES = {
        science: 'Science',
        humanities: 'Humanities',
        business: 'Business Studies'
      };

      const COMMON_SUBJECTS = [
        { id: 'bangla1', name: 'Bangla 1st Paper', code: '101', cqMax: 70, cqPass: 23, mcqMax: 30, mcqPass: 10, pracMax: 0, pracPass: 0, combinedWith: 'bangla', sample: { cq: 58, mcq: 26, prac: 0 } },
        { id: 'bangla2', name: 'Bangla 2nd Paper', code: '102', cqMax: 100, cqPass: 33, mcqMax: 0, mcqPass: 0, pracMax: 0, pracPass: 0, combinedWith: 'bangla', cqLabel: 'Written 100', sample: { cq: 82, mcq: 0, prac: 0 } },
        { id: 'english1', name: 'English 1st Paper', code: '107', cqMax: 100, cqPass: 33, mcqMax: 0, mcqPass: 0, pracMax: 0, pracPass: 0, combinedWith: 'english', cqLabel: 'Written 100', sample: { cq: 84, mcq: 0, prac: 0 } },
        { id: 'english2', name: 'English 2nd Paper', code: '108', cqMax: 100, cqPass: 33, mcqMax: 0, mcqPass: 0, pracMax: 0, pracPass: 0, combinedWith: 'english', cqLabel: 'Written 100', sample: { cq: 80, mcq: 0, prac: 0 } },
        { id: 'math', name: 'Mathematics', code: '109', cqMax: 70, cqPass: 23, mcqMax: 30, mcqPass: 10, pracMax: 0, pracPass: 0, sample: { cq: 62, mcq: 27, prac: 0 } },
        { id: 'religion', name: 'Religion & Moral Education', code: '111', cqMax: 70, cqPass: 23, mcqMax: 30, mcqPass: 10, pracMax: 0, pracPass: 0, sample: { cq: 60, mcq: 26, prac: 0 } },
        { id: 'ict', name: 'Information & Communication Technology (ICT)', code: '154', cqMax: 0, cqPass: 0, mcqMax: 25, mcqPass: 8, pracMax: 25, pracPass: 8, totalMax: 50, totalPass: 17, sample: { cq: 0, mcq: 22, prac: 23 } }
      ];

      const GROUP_CONFIG = {
        science: {
          compulsory: [
            { id: 'bgs', name: 'Bangladesh & Global Studies', code: '150', cqMax: 70, cqPass: 23, mcqMax: 30, mcqPass: 10, pracMax: 0, pracPass: 0, sample: { cq: 56, mcq: 25, prac: 0 } },
            { id: 'physics', name: 'Physics', code: '136', cqMax: 50, cqPass: 17, mcqMax: 25, mcqPass: 8, pracMax: 25, pracPass: 8, sample: { cq: 42, mcq: 22, prac: 24 } },
            { id: 'chemistry', name: 'Chemistry', code: '137', cqMax: 50, cqPass: 17, mcqMax: 25, mcqPass: 8, pracMax: 25, pracPass: 8, sample: { cq: 40, mcq: 21, prac: 24 } },
            { id: 'biology', name: 'Biology', code: '138', cqMax: 50, cqPass: 17, mcqMax: 25, mcqPass: 8, pracMax: 25, pracPass: 8, sample: { cq: 41, mcq: 20, prac: 23 } }
          ],
          fourthOptions: [
            { id: 'hmath', name: 'Higher Mathematics', code: '126', cqMax: 50, cqPass: 17, mcqMax: 25, mcqPass: 8, pracMax: 25, pracPass: 8, sample: { cq: 44, mcq: 22, prac: 24 } },
            { id: 'agri', name: 'Agriculture Studies', code: '134', cqMax: 50, cqPass: 17, mcqMax: 25, mcqPass: 8, pracMax: 25, pracPass: 8, sample: { cq: 43, mcq: 22, prac: 24 } },
            { id: 'home', name: 'Home Science', code: '151', cqMax: 50, cqPass: 17, mcqMax: 25, mcqPass: 8, pracMax: 25, pracPass: 8, sample: { cq: 42, mcq: 21, prac: 24 } }
          ]
        },
        humanities: {
          compulsory: [
            { id: 'gscience', name: 'General Science', code: '127', cqMax: 70, cqPass: 23, mcqMax: 30, mcqPass: 10, pracMax: 0, pracPass: 0, sample: { cq: 55, mcq: 24, prac: 0 } },
            { id: 'history', name: 'History of Bangladesh & World Civilization', code: '153', cqMax: 70, cqPass: 23, mcqMax: 30, mcqPass: 10, pracMax: 0, pracPass: 0, sample: { cq: 56, mcq: 25, prac: 0 } },
            { id: 'geography', name: 'Geography & Environment', code: '110', cqMax: 50, cqPass: 17, mcqMax: 25, mcqPass: 8, pracMax: 25, pracPass: 8, sample: { cq: 41, mcq: 21, prac: 23 } },
            { id: 'civics', name: 'Civics & Citizenship', code: '140', cqMax: 70, cqPass: 23, mcqMax: 30, mcqPass: 10, pracMax: 0, pracPass: 0, sample: { cq: 54, mcq: 24, prac: 0 } }
          ],
          fourthOptions: [
            { id: 'economics', name: 'Economics', code: '141', cqMax: 70, cqPass: 23, mcqMax: 30, mcqPass: 10, pracMax: 0, pracPass: 0, sample: { cq: 58, mcq: 26, prac: 0 } },
            { id: 'agri', name: 'Agriculture Studies', code: '134', cqMax: 50, cqPass: 17, mcqMax: 25, mcqPass: 8, pracMax: 25, pracPass: 8, sample: { cq: 42, mcq: 22, prac: 24 } },
            { id: 'home', name: 'Home Science', code: '151', cqMax: 50, cqPass: 17, mcqMax: 25, mcqPass: 8, pracMax: 25, pracPass: 8, sample: { cq: 41, mcq: 21, prac: 24 } }
          ]
        },
        business: {
          compulsory: [
            { id: 'gscience', name: 'General Science', code: '127', cqMax: 70, cqPass: 23, mcqMax: 30, mcqPass: 10, pracMax: 0, pracPass: 0, sample: { cq: 56, mcq: 25, prac: 0 } },
            { id: 'accounting', name: 'Accounting', code: '146', cqMax: 70, cqPass: 23, mcqMax: 30, mcqPass: 10, pracMax: 0, pracPass: 0, sample: { cq: 60, mcq: 26, prac: 0 } },
            { id: 'finance', name: 'Finance & Banking', code: '152', cqMax: 70, cqPass: 23, mcqMax: 30, mcqPass: 10, pracMax: 0, pracPass: 0, sample: { cq: 57, mcq: 25, prac: 0 } },
            { id: 'business_ent', name: 'Business Entrepreneurship', code: '143', cqMax: 70, cqPass: 23, mcqMax: 30, mcqPass: 10, pracMax: 0, pracPass: 0, sample: { cq: 59, mcq: 26, prac: 0 } }
          ],
          fourthOptions: [
            { id: 'agri', name: 'Agriculture Studies', code: '134', cqMax: 50, cqPass: 17, mcqMax: 25, mcqPass: 8, pracMax: 25, pracPass: 8, sample: { cq: 43, mcq: 22, prac: 24 } },
            { id: 'home', name: 'Home Science', code: '151', cqMax: 50, cqPass: 17, mcqMax: 25, mcqPass: 8, pracMax: 25, pracPass: 8, sample: { cq: 42, mcq: 21, prac: 24 } }
          ]
        }
      };

      const STORAGE_KEY = 'bd_ssc_result_sheet_v2';
      const DRAFT_KEY = 'bd_ssc_current_draft_v3';

      let state = {
        activeView: 'calculator',
        group: 'science',
        fourthId: 'hmath',
        marks: {},
        savedSheet: []
      };

      function loadStorage() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (raw) {
            const parsed = JSON.parse(raw);
            if (Array.isArray(parsed)) state.savedSheet = parsed;
          }
          const draftRaw = localStorage.getItem(DRAFT_KEY);
          if (draftRaw) {
            const draft = JSON.parse(draftRaw);
            if (draft && typeof draft === 'object') {
              if (draft.group && GROUP_CONFIG[draft.group]) state.group = draft.group;
              if (draft.fourthId) state.fourthId = draft.fourthId;
              if (draft.marks && typeof draft.marks === 'object') state.marks = draft.marks;
              if (draft.student) {
                document.getElementById('stu-name').value = draft.student.name ?? 'Tanvir Ahmed';
                document.getElementById('stu-roll').value = draft.student.roll ?? '104521';
                document.getElementById('stu-class').value = draft.student.studentClass ?? 'Class 10';
                document.getElementById('stu-exam').value = draft.student.examType ?? 'Test Exam';
                document.getElementById('stu-year').value = draft.student.year ?? '2026';
                document.getElementById('stu-school').value = draft.student.school ?? 'Chilokot High School';
              }
            }
          }
        } catch (e) { /* ignore storage errors */ }
      }

      function saveDraft() {
        try {
          const draft = {
            group: state.group,
            fourthId: state.fourthId,
            marks: state.marks,
            student: {
              name: document.getElementById('stu-name').value,
              roll: document.getElementById('stu-roll').value,
              studentClass: document.getElementById('stu-class').value,
              examType: document.getElementById('stu-exam').value,
              year: document.getElementById('stu-year').value,
              school: document.getElementById('stu-school').value
            }
          };
          localStorage.setItem(DRAFT_KEY, JSON.stringify(draft));
        } catch (e) {}
      }

      function saveSheetToStorage() {
        try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state.savedSheet)); } catch (e) {}
      }

      function showToast(msg) {
        const el = document.getElementById('toast');
        el.textContent = msg;
        el.classList.remove('hidden');
        clearTimeout(el._timer);
        el._timer = setTimeout(() => el.classList.add('hidden'), 2800);
      }

      function openConfirm(title, message, onConfirm) {
        const modal = document.getElementById('confirm-modal');
        document.getElementById('confirm-title').textContent = title;
        document.getElementById('confirm-message').textContent = message;
        modal.classList.remove('hidden');
        modal.classList.add('flex');

        const cancelBtn = document.getElementById('confirm-cancel');
        const okBtn = document.getElementById('confirm-ok');

        const close = () => {
          modal.classList.add('hidden');
          modal.classList.remove('flex');
        };
        cancelBtn.onclick = close;
        okBtn.onclick = () => {
          close();
          onConfirm();
        };
      }

      function getGradeFromPercent(pct) {
        if (pct >= 80) return { grade: 'A+', gp: 5.0 };
        if (pct >= 70) return { grade: 'A', gp: 4.0 };
        if (pct >= 60) return { grade: 'A-', gp: 3.5 };
        if (pct >= 50) return { grade: 'B', gp: 3.0 };
        if (pct >= 40) return { grade: 'C', gp: 2.0 };
        if (pct >= 33) return { grade: 'D', gp: 1.0 };
        return { grade: 'F', gp: 0.0 };
      }

      function getGpaLetter(gpa) {
        if (gpa >= 5.0) return 'A+';
        if (gpa >= 4.0) return 'A';
        if (gpa >= 3.5) return 'A-';
        if (gpa >= 3.0) return 'B';
        if (gpa >= 2.0) return 'C';
        if (gpa >= 1.0) return 'D';
        return 'F';
      }

      function getActiveSubjects() {
        const cfg = GROUP_CONFIG[state.group];
        const fourth = cfg.fourthOptions.find(s => s.id === state.fourthId) || cfg.fourthOptions[0];
        state.fourthId = fourth.id;
        return [
          ...COMMON_SUBJECTS.map(s => ({ ...s, isFourth: false })),
          ...cfg.compulsory.map(s => ({ ...s, isFourth: false })),
          { ...fourth, isFourth: true }
        ];
      }

      function fillSampleMarks() {
        const subs = getActiveSubjects();
        subs.forEach(s => {
          state.marks[s.id] = { ...s.sample };
        });
        renderMarksTable();
        calculateResult();
      }

      function resetMarks() {
        const subs = getActiveSubjects();
        subs.forEach(s => {
          state.marks[s.id] = { cq: '', mcq: '', prac: '' };
        });
        renderMarksTable();
        calculateResult();
      }

      function clampInput(val, max) {
        if (val === '' || val === null || val === undefined) return '';
        const n = Number(val);
        if (Number.isNaN(n)) return '';
        return Math.max(0, Math.min(max, Math.floor(n)));
      }

      function evaluateSubject(sub) {
        const m = state.marks[sub.id] || { cq: '', mcq: '', prac: '' };
        const cq = m.cq === '' ? 0 : Number(m.cq);
        const mcq = m.mcq === '' ? 0 : Number(m.mcq);
        const prac = m.prac === '' ? 0 : Number(m.prac);
        const total = cq + mcq + prac;
        const maxTotal = sub.totalMax || (sub.cqMax + sub.mcqMax + sub.pracMax);

        const reasons = [];
        if (sub.cqMax > 0 && cq < sub.cqPass) reasons.push('CQ');
        if (sub.mcqMax > 0 && mcq < sub.mcqPass) reasons.push('MCQ');
        if (sub.pracMax > 0 && prac < sub.pracPass) reasons.push('Prac.');

        const pct = maxTotal > 0 ? (total / maxTotal) * 100 : 0;
        const passed = reasons.length === 0 && pct >= 33;
        const gradeObj = passed ? getGradeFromPercent(pct) : { grade: 'F', gp: 0.0 };

        return { cq, mcq, prac, total, maxTotal, pct, passed, reasons, ...gradeObj };
      }

      function renderGroupTabs() {
        document.querySelectorAll('.group-tab').forEach(btn => {
          const isActive = btn.dataset.group === state.group;
          btn.className = isActive
            ? 'group-tab rounded-xl bg-emerald-700 px-4 py-2 text-sm font-semibold text-white shadow-sm transition'
            : 'group-tab rounded-xl bg-slate-100 px-4 py-2 text-sm font-semibold text-slate-700 transition hover:bg-slate-200';
        });

        const select = document.getElementById('fourth-subject-select');
        const options = GROUP_CONFIG[state.group].fourthOptions;
        select.innerHTML = options.map(o => `<option value="${o.id}" ${o.id === state.fourthId ? 'selected' : ''}>${o.name} (Code: ${o.code})</option>`).join('');
      }

      function renderMarksTable() {
        const tbody = document.getElementById('marks-table-body');
        const subs = getActiveSubjects();

        tbody.innerHTML = subs.map(sub => {
          const m = state.marks[sub.id] || { cq: '', mcq: '', prac: '' };
          const cqCell = sub.cqMax > 0
            ? `<div class="flex flex-col items-center">
                 <input data-sub="${sub.id}" data-field="cq" type="number" min="0" max="${sub.cqMax}" value="${m.cq}" placeholder="0-${sub.cqMax}" class="mark-input w-20 rounded-xl border border-slate-300 px-2 py-1.5 text-center text-sm font-semibold focus:border-emerald-600 focus:outline-none focus:ring-2 focus:ring-emerald-100" />
                 <span class="mt-0.5 text-[10px] text-slate-400">${sub.cqLabel || 'Max ' + sub.cqMax} | Pass ${sub.cqPass}</span>
               </div>`
            : `<span class="text-xs text-slate-300">—</span>`;

          const mcqCell = sub.mcqMax > 0
            ? `<div class="flex flex-col items-center">
                 <input data-sub="${sub.id}" data-field="mcq" type="number" min="0" max="${sub.mcqMax}" value="${m.mcq}" placeholder="0-${sub.mcqMax}" class="mark-input w-20 rounded-xl border border-slate-300 px-2 py-1.5 text-center text-sm font-semibold focus:border-emerald-600 focus:outline-none focus:ring-2 focus:ring-emerald-100" />
                 <span class="mt-0.5 text-[10px] text-slate-400">Max ${sub.mcqMax} | Pass ${sub.mcqPass}</span>
               </div>`
            : `<span class="text-xs text-slate-300">—</span>`;

          const pracCell = sub.pracMax > 0
            ? `<div class="flex flex-col items-center">
                 <input data-sub="${sub.id}" data-field="prac" type="number" min="0" max="${sub.pracMax}" value="${m.prac}" placeholder="0-${sub.pracMax}" class="mark-input w-20 rounded-xl border border-slate-300 px-2 py-1.5 text-center text-sm font-semibold focus:border-emerald-600 focus:outline-none focus:ring-2 focus:ring-emerald-100" />
                 <span class="mt-0.5 text-[10px] text-slate-400">Max ${sub.pracMax} | Pass ${sub.pracPass}</span>
               </div>`
            : `<span class="text-xs text-slate-300">—</span>`;

          return `
            <tr class="${sub.isFourth ? 'bg-emerald-50/40' : 'hover:bg-slate-50/80'} transition-colors">
              <td class="px-4 py-2.5">
                <div class="flex items-center gap-2">
                  <span class="font-semibold text-slate-800">${sub.name}</span>
                  ${sub.isFourth ? '<span class="rounded-md bg-emerald-100 px-1.5 py-0.5 text-[10px] font-bold text-emerald-800">4th Subject</span>' : ''}
                </div>
                <div class="text-[11px] text-slate-400">Code: ${sub.code} • Full Marks: ${sub.totalMax || 100}</div>
              </td>
              <td class="px-3 py-2.5 text-center">${cqCell}</td>
              <td class="px-3 py-2.5 text-center">${mcqCell}</td>
              <td class="px-3 py-2.5 text-center">${pracCell}</td>
              <td class="px-3 py-2.5 text-center font-bold text-slate-800" id="row-total-${sub.id}">0</td>
              <td class="px-3 py-2.5 text-center font-bold" id="row-grade-${sub.id}">—</td>
              <td class="px-3 py-2.5 text-center font-semibold text-slate-700" id="row-gp-${sub.id}">0.00</td>
              <td class="px-4 py-2.5 text-center" id="row-status-${sub.id}"></td>
            </tr>
          `;
        }).join('');

        tbody.querySelectorAll('.mark-input').forEach(inp => {
          inp.addEventListener('input', (e) => {
            const subId = e.target.dataset.sub;
            const field = e.target.dataset.field;
            const max = Number(e.target.getAttribute('max'));
            const cleaned = clampInput(e.target.value, max);
            if (String(cleaned) !== e.target.value && e.target.value !== '') {
              e.target.value = cleaned;
            }
            if (!state.marks[subId]) state.marks[subId] = { cq: '', mcq: '', prac: '' };
            state.marks[subId][field] = cleaned;
            calculateResult();
          });
        });
      }

      function calculateResult() {
        const subs = getActiveSubjects();
        const evals = {};
        let totalMarks = 0;
        let maxMarks = 0;

        subs.forEach(s => {
          const ev = evaluateSubject(s);
          evals[s.id] = ev;
          totalMarks += ev.total;
          maxMarks += ev.maxTotal;

          const totalEl = document.getElementById(`row-total-${s.id}`);
          const gradeEl = document.getElementById(`row-grade-${s.id}`);
          const gpEl = document.getElementById(`row-gp-${s.id}`);
          const statusEl = document.getElementById(`row-status-${s.id}`);

          if (totalEl) totalEl.textContent = ev.total;
          if (gradeEl) {
            gradeEl.textContent = ev.grade;
            gradeEl.className = `px-3 py-2.5 text-center font-bold ${ev.passed ? 'text-emerald-700' : 'text-rose-600'}`;
          }
          if (gpEl) gpEl.textContent = ev.gp.toFixed(2);
          if (statusEl) {
            statusEl.innerHTML = ev.passed
              ? '<span class="inline-flex rounded-full bg-emerald-100 px-2.5 py-0.5 text-xs font-semibold text-emerald-800">PASS</span>'
              : `<span class="inline-flex rounded-full bg-rose-100 px-2.5 py-0.5 text-xs font-semibold text-rose-700">FAIL (${ev.reasons.length ? ev.reasons.join(', ') : '<33%'})</span>`;
          }
        });

        const b1 = evals['bangla1'];
        const b2 = evals['bangla2'];
        const banglaTotal = b1.total + b2.total;
        const banglaPass = b1.passed && b2.passed && banglaTotal >= 66;
        const banglaResult = banglaPass ? getGradeFromPercent(banglaTotal / 2) : { grade: 'F', gp: 0.0 };

        const e1 = evals['english1'];
        const e2 = evals['english2'];
        const engTotal = e1.total + e2.total;
        const engPass = engTotal >= 66;
        const engResult = engPass ? getGradeFromPercent(engTotal / 2) : { grade: 'F', gp: 0.0 };

        if (engPass) {
          ['english1', 'english2'].forEach(eid => {
            const st = document.getElementById(`row-status-${eid}`);
            const gr = document.getElementById(`row-grade-${eid}`);
            const gp = document.getElementById(`row-gp-${eid}`);
            if (st) st.innerHTML = '<span class="inline-flex rounded-full bg-emerald-100 px-2.5 py-0.5 text-xs font-semibold text-emerald-800">PASS (Combined)</span>';
            if (gr) {
              gr.textContent = engResult.grade;
              gr.className = 'px-3 py-2.5 text-center font-bold text-emerald-700';
            }
            if (gp) gp.textContent = engResult.gp.toFixed(2);
          });
        }

        const failedSubjects = [];
        if (!banglaPass) failedSubjects.push('Bangla');
        if (!engPass) failedSubjects.push('English');

        let compulsoryGpSum = banglaResult.gp + engResult.gp;
        let fourthGp = 0;

        subs.forEach(s => {
          if (s.combinedWith) return;
          const ev = evals[s.id];
          if (s.isFourth) {
            fourthGp = ev.gp;
          } else {
            compulsoryGpSum += ev.gp;
            if (!ev.passed) failedSubjects.push(s.name);
          }
        });

        const hasCompulsoryFail = failedSubjects.length > 0;
        const bonus = hasCompulsoryFail ? 0 : Math.max(0, fourthGp - 2.0);
        const withoutFourthGpa = hasCompulsoryFail ? 0 : Math.min(5.0, compulsoryGpSum / 9);
        const finalGpa = hasCompulsoryFail ? 0 : Math.min(5.0, (compulsoryGpSum + bonus) / 9);
        const finalLetter = hasCompulsoryFail ? 'F' : getGpaLetter(finalGpa);

        const name = document.getElementById('stu-name').value.trim() || 'Unnamed Student';
        const roll = document.getElementById('stu-roll').value.trim() || '—';
        const studentClass = document.getElementById('stu-class').value;
        const examType = document.getElementById('stu-exam').value;
        const year = document.getElementById('stu-year').value.trim() || '2026';
        const school = document.getElementById('stu-school').value.trim() || 'Chilokot High School';

        document.getElementById('summary-student-name').textContent = name;
        document.getElementById('summary-student-meta').textContent = `Roll: ${roll} • ${studentClass} • ${school}`;
        document.getElementById('group-label-badge').textContent = GROUP_NAMES[state.group];
        document.getElementById('exam-label-badge').textContent = `${examType} (${year})`;

        const badge = document.getElementById('status-badge');
        const failText = document.getElementById('fail-reason-text');
        if (hasCompulsoryFail) {
          badge.textContent = 'FAIL';
          badge.className = 'inline-flex items-center rounded-full bg-rose-100 px-3 py-1 text-xs font-bold text-rose-700';
          failText.textContent = `Failed Subjects: ${failedSubjects.join(', ')} (Failing any compulsory subject results in GPA 0.00)`;
          failText.classList.remove('hidden');
        } else {
          badge.textContent = 'PASSED';
          badge.className = 'inline-flex items-center rounded-full bg-emerald-100 px-3 py-1 text-xs font-bold text-emerald-800';
          failText.classList.add('hidden');
        }

        document.getElementById('final-gpa').textContent = finalGpa.toFixed(2);
        document.getElementById('final-grade').textContent = `Grade: ${finalLetter}`;
        document.getElementById('without-fourth-gpa').textContent = withoutFourthGpa.toFixed(2);
        document.getElementById('fourth-bonus').textContent = `+${bonus.toFixed(2)}`;
        document.getElementById('total-marks').textContent = totalMarks;
        document.getElementById('total-max-marks').textContent = `Out of ${maxMarks}`;

        saveDraft();

        return {
          name, roll, studentClass, examType, year, school,
          group: state.group,
          groupName: GROUP_NAMES[state.group],
          fourthId: state.fourthId,
          marks: JSON.parse(JSON.stringify(state.marks)),
          totalMarks,
          maxMarks,
          finalGpa: finalGpa.toFixed(2),
          finalGrade: finalLetter,
          passed: !hasCompulsoryFail
        };
      }

      function saveCurrentToSheet() {
        const res = calculateResult();
        const entry = {
          id: Date.now().toString(),
          roll: res.roll,
          studentClass: res.studentClass,
          examType: res.examType,
          year: res.year,
          school: res.school,
          name: res.name,
          group: res.group,
          groupName: res.groupName,
          fourthId: res.fourthId,
          marks: res.marks,
          totalMarks: res.totalMarks,
          maxMarks: res.maxMarks,
          gpa: res.finalGpa,
          grade: res.finalGrade,
          passed: res.passed
        };
        state.savedSheet.push(entry);
        saveSheetToStorage();
        renderClassSheet();
        showToast(`${res.name}'s result saved permanently!`);
      }

      function loadEntryToEditor(id) {
        const item = state.savedSheet.find(r => r.id === id);
        if (!item) return;
        state.group = item.group || 'science';
        state.fourthId = item.fourthId || GROUP_CONFIG[state.group].fourthOptions[0].id;
        state.marks = item.marks ? JSON.parse(JSON.stringify(item.marks)) : {};

        document.getElementById('stu-name').value = item.name || '';
        document.getElementById('stu-roll').value = item.roll || '';
        document.getElementById('stu-class').value = item.studentClass || 'Class 10';
        document.getElementById('stu-exam').value = item.examType || 'Test Exam';
        document.getElementById('stu-year').value = item.year || '2026';
        document.getElementById('stu-school').value = item.school || 'Chilokot High School';

        renderGroupTabs();
        renderMarksTable();
        calculateResult();
        switchView('calculator');
        showToast(`Loaded ${item.name}'s marksheet for viewing/editing.`);
      }

      function renderClassSheet() {
        document.getElementById('sheet-count-badge').textContent = state.savedSheet.length;
        const filterGroup = document.getElementById('sheet-filter-group').value;
        const filterClass = document.getElementById('sheet-filter-class').value;
        const rows = state.savedSheet.filter(r =>
          (filterGroup === 'all' || r.group === filterGroup) &&
          (filterClass === 'all' || (r.studentClass || 'Class 10') === filterClass)
        );
        const tbody = document.getElementById('class-sheet-body');

        if (rows.length === 0) {
          tbody.innerHTML = `<tr><td colspan="9" class="px-4 py-8 text-center text-sm text-slate-400">No student results saved yet. Enter marks in "Marks Entry" and click "+ Save to Result Sheet".</td></tr>`;
          return;
        }

        tbody.innerHTML = rows.map(r => `
          <tr class="hover:bg-slate-50">
            <td class="px-3 py-2.5 font-semibold text-slate-700">${r.roll}</td>
            <td class="px-3 py-2.5">
              <div class="font-semibold text-slate-900">${r.name}</div>
              <div class="text-[11px] text-slate-400">${r.school || 'Chilokot High School'}</div>
            </td>
            <td class="px-3 py-2.5 text-xs font-medium text-slate-700">${r.studentClass || 'Class 10'} • ${r.examType || 'Test Exam'} (${r.year || '2026'})</td>
            <td class="px-3 py-2.5 text-xs text-slate-600">${r.groupName}</td>
            <td class="px-3 py-2.5 text-center font-semibold text-slate-800">${r.totalMarks} / ${r.maxMarks}</td>
            <td class="px-3 py-2.5 text-center font-bold text-emerald-700">${r.gpa}</td>
            <td class="px-3 py-2.5 text-center font-bold">${r.grade}</td>
            <td class="px-3 py-2.5 text-center">
              ${r.passed
                ? '<span class="rounded-full bg-emerald-100 px-2.5 py-0.5 text-xs font-semibold text-emerald-800">PASS</span>'
                : '<span class="rounded-full bg-rose-100 px-2.5 py-0.5 text-xs font-semibold text-rose-700">FAIL</span>'}
            </td>
            <td class="no-print px-3 py-2.5 text-center">
              <div class="flex items-center justify-center gap-1">
                <button data-load-id="${r.id}" class="load-sheet-row rounded-lg px-2 py-1 text-xs font-semibold text-emerald-700 hover:bg-emerald-50">Open</button>
                <button data-del-id="${r.id}" class="del-sheet-row rounded-lg px-2 py-1 text-xs font-semibold text-rose-600 hover:bg-rose-50">Delete</button>
              </div>
            </td>
          </tr>
        `).join('');

        tbody.querySelectorAll('.load-sheet-row').forEach(btn => {
          btn.addEventListener('click', () => loadEntryToEditor(btn.dataset.loadId));
        });

        tbody.querySelectorAll('.del-sheet-row').forEach(btn => {
          btn.addEventListener('click', () => {
            const id = btn.dataset.delId;
            openConfirm('Delete Record', 'Are you sure you want to delete this student result?', () => {
              state.savedSheet = state.savedSheet.filter(item => item.id !== id);
              saveSheetToStorage();
              renderClassSheet();
              showToast('Record deleted.');
            });
          });
        });
      }

      function exportCsv() {
        if (state.savedSheet.length === 0) {
          showToast('No records available to export.');
          return;
        }
        const headers = ['Roll', 'Name', 'School', 'Class', 'Exam Type', 'Year', 'Group', 'Total Marks', 'Max Marks', 'GPA', 'Grade', 'Status'];
        const lines = [headers.join(',')];
        state.savedSheet.forEach(r => {
          const esc = v => `"${String(v ?? '').replace(/"/g, '""')}"`;
          lines.push([esc(r.roll), esc(r.name), esc(r.school || 'Chilokot High School'), esc(r.studentClass || 'Class 10'), esc(r.examType || 'Test Exam'), esc(r.year || '2026'), esc(r.groupName), r.totalMarks, r.maxMarks, r.gpa, r.grade, r.passed ? 'PASSED' : 'FAIL'].join(','));
        });
        const blob = new Blob(['\uFEFF' + lines.join('\n')], { type: 'text/csv;charset=utf-8;' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'result_sheet_chilokot_high_school.csv';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        showToast('CSV file downloaded!');
      }

      function exportJsonBackup() {
        if (state.savedSheet.length === 0) {
          showToast('No saved records to backup.');
          return;
        }
        const blob = new Blob([JSON.stringify(state.savedSheet, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'chilokot_results_backup.json';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        showToast('JSON backup downloaded!');
      }

      function importJsonBackup(file) {
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (e) => {
          try {
            const parsed = JSON.parse(e.target.result);
            if (!Array.isArray(parsed)) throw new Error('Invalid format');
            state.savedSheet = parsed;
            saveSheetToStorage();
            renderClassSheet();
            showToast(`Restored ${parsed.length} records!`);
          } catch (err) {
            showToast('Invalid JSON backup file.');
          }
        };
        reader.readAsText(file);
      }

      function switchView(view) {
        state.activeView = view;
        document.getElementById('view-calculator').classList.toggle('hidden', view !== 'calculator');
        document.getElementById('view-sheet').classList.toggle('hidden', view !== 'sheet');
        document.getElementById('view-rules').classList.toggle('hidden', view !== 'rules');

        const activeCls = 'rounded-xl bg-white px-3.5 py-2 text-xs font-semibold text-emerald-900 shadow-sm transition hover:bg-emerald-50 sm:text-sm';
        const idleCls = 'rounded-xl bg-white/10 px-3.5 py-2 text-xs font-semibold text-white ring-1 ring-white/15 transition hover:bg-white/20 sm:text-sm';

        document.getElementById('btn-nav-calculator').className = view === 'calculator' ? activeCls : idleCls;
        document.getElementById('btn-nav-sheet').className = view === 'sheet' ? activeCls : idleCls;
        document.getElementById('btn-nav-rules').className = view === 'rules' ? activeCls : idleCls;
      }

      document.getElementById('btn-nav-calculator').addEventListener('click', () => switchView('calculator'));
      document.getElementById('btn-nav-sheet').addEventListener('click', () => switchView('sheet'));
      document.getElementById('btn-nav-rules').addEventListener('click', () => switchView('rules'));

      document.querySelectorAll('.group-tab').forEach(btn => {
        btn.addEventListener('click', () => {
          state.group = btn.dataset.group;
          state.fourthId = GROUP_CONFIG[state.group].fourthOptions[0].id;
          renderGroupTabs();
          fillSampleMarks();
        });
      });

      document.getElementById('fourth-subject-select').addEventListener('change', (e) => {
        state.fourthId = e.target.value;
        const subs = getActiveSubjects();
        const fourthSub = subs.find(s => s.isFourth);
        if (fourthSub && !state.marks[fourthSub.id]) {
          state.marks[fourthSub.id] = { ...fourthSub.sample };
        }
        renderMarksTable();
        calculateResult();
      });

      ['stu-name', 'stu-roll', 'stu-class', 'stu-exam', 'stu-year', 'stu-school'].forEach(id => {
        document.getElementById(id).addEventListener('input', calculateResult);
        document.getElementById(id).addEventListener('change', calculateResult);
      });

      document.getElementById('btn-fill-sample').addEventListener('click', () => {
        fillSampleMarks();
        showToast('Sample marks filled!');
      });

      document.getElementById('btn-reset-marks').addEventListener('click', () => {
        resetMarks();
        showToast('All marks cleared.');
      });

      document.getElementById('btn-print').addEventListener('click', () => window.print());
      document.getElementById('btn-add-to-sheet').addEventListener('click', saveCurrentToSheet);
      document.getElementById('sheet-filter-group').addEventListener('change', renderClassSheet);
      document.getElementById('sheet-filter-class').addEventListener('change', renderClassSheet);
      document.getElementById('btn-export-csv').addEventListener('click', exportCsv);
      document.getElementById('btn-export-json').addEventListener('click', exportJsonBackup);
      document.getElementById('input-import-json').addEventListener('change', (e) => {
        importJsonBackup(e.target.files[0]);
        e.target.value = '';
      });
      document.getElementById('btn-clear-sheet').addEventListener('click', () => {
        if (state.savedSheet.length === 0) return;
        openConfirm('Delete All Results', 'Are you sure you want to permanently delete all saved student results?', () => {
          state.savedSheet = [];
          saveSheetToStorage();
          renderClassSheet();
          showToast('All saved results deleted.');
        });
      });

      // Init
      loadStorage();
      renderGroupTabs();
      if (Object.keys(state.marks).length === 0) {
        fillSampleMarks();
      } else {
        renderMarksTable();
        calculateResult();
      }
      renderClassSheet();
    })();
  </script>
</body>
</html>
