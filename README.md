<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>منصة الدكتور عبدالله العبادلي التعليمية — اشتراك كورس اللغة الإنجليزية</title>
  <meta name="description" content="منصة الدكتور عبدالله العبادلي التعليمية المتخصصة في كورس اللغة الإنجليزية بنظام الاشتراك: باقات الكورس، القواعد والأزمنة، المفردات، القراءة والترجمة، والاختبارات وحجز الحصص." />
  <meta name="keywords" content="منصة الدكتور عبدالله العبادلي التعليمية, د. عبدالله العبادلي, كورس اللغة الإنجليزية, اشتراك كورس إنجليزي, قواعد اللغة الإنجليزية, اختبارات إنجليزي" />
  <meta name="robots" content="index, follow" />
  <meta property="og:title" content="منصة الدكتور عبدالله العبادلي التعليمية — اشتراك كورس اللغة الإنجليزية" />
  <meta property="og:description" content="اشترك في كورس اللغة الإنجليزية بإشراف د. عبدالله العبادلي مع دروس، اختبارات تفاعلية، ومتابعة حالة الاشتراك." />
  <meta property="og:type" content="website" />
  <!-- ضع وسم التحقق الخاص بـ Google Search Console داخل head عند التجهيز للنشر -->
  <!-- <meta name="google-site-verification" content="YOUR_VERIFICATION_CODE_HERE" /> -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Plus+Jakarta+Sans:wght@500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-alabaster: #f8f5ef;
      --bg-cream: #efe8dc;
      --surface-card: #fffdf9;
      --wood-dark: #4a2e1b;
      --wood-medium: #7c4d2b;
      --wood-light: #b98354;
      --navy-ink: #172538;
      --slate-muted: #516175;
      --border-soft: #e2d5c1;
      --accent-gold: #9e6728;
      --success-bg: #e8f5ee;
      --success-text: #1c643e;
      --error-bg: #fdecec;
      --error-text: #9e2323;
      --lock-bg: #f6efe4;
      --radius-lg: 18px;
      --radius-md: 12px;
      --shadow-soft: 0 10px 28px rgba(23, 37, 56, 0.06);
      --shadow-wood: 0 8px 22px rgba(74, 46, 27, 0.12);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Cairo', 'Plus Jakarta Sans', sans-serif;
      background: linear-gradient(180deg, var(--bg-alabaster) 0%, var(--bg-cream) 100%);
      color: var(--navy-ink);
      line-height: 1.75;
      min-height: 100vh;
    }

    .en-text {
      font-family: 'Plus Jakarta Sans', 'Cairo', sans-serif;
      direction: ltr;
      display: inline-block;
    }

    .container {
      width: min(1140px, 92%);
      margin: 0 auto;
    }

    .topbar {
      background: linear-gradient(90deg, var(--wood-dark) 0%, var(--wood-medium) 55%, var(--wood-dark) 100%);
      color: #fffaf2;
      border-bottom: 3px solid var(--wood-light);
      position: sticky;
      top: 0;
      z-index: 40;
      box-shadow: var(--shadow-wood);
    }

    .topbar-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      padding: 14px 0;
      flex-wrap: wrap;
    }

    .brand-group {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-badge {
      width: 46px;
      height: 46px;
      border-radius: 12px;
      background: linear-gradient(135deg, #f3e4ce 0%, #d4a373 100%);
      color: var(--wood-dark);
      display: grid;
      place-items: center;
      font-weight: 800;
      font-size: 1.1rem;
      box-shadow: inset 0 1px 2px rgba(255, 255, 255, 0.7);
      flex-shrink: 0;
    }

    .brand-title {
      font-size: 1.12rem;
      font-weight: 800;
      line-height: 1.3;
    }

    .brand-sub {
      font-size: 0.84rem;
      color: #f4e4ce;
    }

    .topbar-right {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .sub-badge {
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 700;
      border: 1px solid rgba(255, 250, 242, 0.35);
      background: rgba(23, 37, 56, 0.35);
      color: #fffaf2;
    }

    .sub-badge.active-plan {
      background: var(--success-bg);
      color: var(--success-text);
      border-color: #9ad1b2;
    }

    .mode-switch {
      display: flex;
      background: rgba(23, 37, 56, 0.32);
      padding: 4px;
      border-radius: 999px;
      border: 1px solid rgba(255, 250, 242, 0.25);
      gap: 4px;
    }

    .mode-btn {
      border: none;
      background: transparent;
      color: #fffaf2;
      padding: 7px 16px;
      border-radius: 999px;
      font-family: inherit;
      font-weight: 700;
      font-size: 0.9rem;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .mode-btn.active {
      background: var(--surface-card);
      color: var(--navy-ink);
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.16);
    }

    .hero {
      padding: 32px 0 22px;
    }

    .hero-card {
      background: linear-gradient(135deg, var(--surface-card) 0%, #faf3e6 100%);
      border: 1px solid var(--border-soft);
      border-right: 6px solid var(--wood-medium);
      border-radius: var(--radius-lg);
      padding: 28px;
      box-shadow: var(--shadow-soft);
      display: grid;
      grid-template-columns: 1.45fr 1fr;
      gap: 24px;
      align-items: center;
    }

    .eyebrow {
      display: inline-block;
      background: #f3e6d3;
      color: var(--wood-dark);
      font-weight: 700;
      font-size: 0.85rem;
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 10px;
      border: 1px solid #dec6a4;
    }

    .hero h1 {
      font-size: clamp(1.45rem, 2.7vw, 2.1rem);
      color: var(--navy-ink);
      line-height: 1.35;
      margin-bottom: 10px;
    }

    .hero p {
      color: var(--slate-muted);
      font-size: 0.98rem;
      margin-bottom: 18px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--navy-ink) 0%, #263c59 100%);
      color: #ffffff;
      border: none;
      padding: 11px 20px;
      border-radius: var(--radius-md);
      font-family: inherit;
      font-weight: 700;
      font-size: 0.95rem;
      cursor: pointer;
      transition: transform 0.15s ease, opacity 0.2s ease;
    }

    .btn-primary:hover {
      transform: translateY(-1px);
      opacity: 0.96;
    }

    .btn-wood {
      background: linear-gradient(135deg, var(--wood-medium) 0%, var(--wood-dark) 100%);
      color: #fffaf2;
      border: none;
      padding: 11px 20px;
      border-radius: var(--radius-md);
      font-family: inherit;
      font-weight: 700;
      font-size: 0.95rem;
      cursor: pointer;
    }

    .btn-outline {
      background: var(--surface-card);
      color: var(--navy-ink);
      border: 1px solid var(--border-soft);
      padding: 10px 16px;
      border-radius: var(--radius-md);
      font-family: inherit;
      font-weight: 700;
      font-size: 0.9rem;
      cursor: pointer;
    }

    .stats-panel {
      background: var(--bg-alabaster);
      border: 1px solid var(--border-soft);
      border-radius: var(--radius-md);
      padding: 18px;
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }

    .stat-box {
      background: var(--surface-card);
      border: 1px solid var(--border-soft);
      border-radius: 10px;
      padding: 12px;
    }

    .stat-label {
      font-size: 0.8rem;
      color: var(--slate-muted);
    }

    .stat-value {
      font-size: 1.15rem;
      font-weight: 800;
      color: var(--wood-dark);
      margin-top: 2px;
    }

    .section {
      padding: 18px 0 32px;
    }

    .section-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 16px;
      flex-wrap: wrap;
    }

    .section-title {
      font-size: 1.28rem;
      font-weight: 800;
      color: var(--navy-ink);
    }

    .section-sub {
      font-size: 0.9rem;
      color: var(--slate-muted);
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 18px;
    }

    .card, .plan-card {
      background: var(--surface-card);
      border: 1px solid var(--border-soft);
      border-radius: var(--radius-lg);
      padding: 22px;
      box-shadow: var(--shadow-soft);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 14px;
    }

    .plan-card.featured {
      border: 2px solid var(--wood-medium);
      background: linear-gradient(180deg, #fffdf9 0%, #fbf3e4 100%);
    }

    .plan-card.subscribed {
      border: 2px solid var(--success-text);
    }

    .price-tag {
      font-size: 1.55rem;
      font-weight: 800;
      color: var(--wood-dark);
      margin: 6px 0;
    }

    .price-period {
      font-size: 0.85rem;
      color: var(--slate-muted);
      font-weight: 600;
    }

    .feature-list {
      list-style: none;
      display: grid;
      gap: 7px;
      margin: 8px 0 12px;
      font-size: 0.91rem;
      color: var(--navy-ink);
    }

    .feature-list li::before {
      content: "• ";
      color: var(--wood-medium);
      font-weight: 800;
    }

    .filters {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 18px;
    }

    .chip {
      border: 1px solid var(--border-soft);
      background: var(--surface-card);
      color: var(--navy-ink);
      padding: 7px 15px;
      border-radius: 999px;
      font-family: inherit;
      font-weight: 700;
      font-size: 0.88rem;
      cursor: pointer;
      transition: all 0.18s ease;
    }

    .chip.active {
      background: var(--wood-medium);
      color: #fffaf2;
      border-color: var(--wood-dark);
    }

    .card-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 8px;
      flex-wrap: wrap;
    }

    .tag {
      display: inline-block;
      font-size: 0.78rem;
      font-weight: 700;
      padding: 3px 10px;
      border-radius: 999px;
      background: #f4e8d8;
      color: var(--wood-dark);
    }

    .status-pill {
      font-size: 0.78rem;
      font-weight: 700;
      padding: 3px 10px;
      border-radius: 999px;
      background: #e9eef5;
      color: var(--navy-ink);
    }

    .status-pill.done {
      background: var(--success-bg);
      color: var(--success-text);
    }

    .status-pill.locked {
      background: var(--lock-bg);
      color: var(--wood-dark);
      border: 1px solid #dec6a4;
    }

    .card h3, .plan-card h3 {
      font-size: 1.12rem;
      color: var(--navy-ink);
      margin-bottom: 6px;
    }

    .card p, .plan-card p {
      color: var(--slate-muted);
      font-size: 0.93rem;
    }

    .example-box {
      background: var(--bg-alabaster);
      border: 1px dashed #cfa97e;
      border-radius: var(--radius-md);
      padding: 12px 14px;
      margin-top: 10px;
      font-size: 0.92rem;
    }

    .card-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding-top: 10px;
      border-top: 1px solid var(--border-soft);
      flex-wrap: wrap;
    }

    .quiz-box {
      background: var(--surface-card);
      border: 1px solid var(--border-soft);
      border-radius: var(--radius-lg);
      padding: 24px;
      box-shadow: var(--shadow-soft);
    }

    .quiz-item {
      padding: 18px 0;
      border-bottom: 1px solid var(--border-soft);
    }

    .quiz-item:last-of-type {
      border-bottom: none;
    }

    .quiz-q {
      font-weight: 700;
      font-size: 1rem;
      margin-bottom: 10px;
      color: var(--navy-ink);
    }

    .options-list {
      display: grid;
      gap: 8px;
    }

    .option-btn {
      text-align: right;
      background: var(--bg-alabaster);
      border: 1px solid var(--border-soft);
      border-radius: 10px;
      padding: 10px 14px;
      font-family: inherit;
      font-size: 0.93rem;
      color: var(--navy-ink);
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .option-btn:hover {
      border-color: var(--wood-medium);
      background: #f6ede0;
    }

    .option-btn.selected {
      border-color: var(--navy-ink);
      background: #e5ecf5;
      font-weight: 700;
    }

    .option-btn.correct {
      background: var(--success-bg);
      border-color: var(--success-text);
      color: var(--success-text);
      font-weight: 700;
    }

    .option-btn.wrong {
      background: var(--error-bg);
      border-color: var(--error-text);
      color: var(--error-text);
      font-weight: 700;
    }

    .explain-note {
      margin-top: 8px;
      padding: 10px 12px;
      border-radius: 10px;
      background: #f9f3e8;
      border-right: 4px solid var(--wood-medium);
      font-size: 0.89rem;
      color: var(--navy-ink);
      display: none;
    }

    .explain-note.show {
      display: block;
    }

    .quiz-result-banner {
      margin-top: 16px;
      padding: 14px 18px;
      border-radius: var(--radius-md);
      background: #eef4fb;
      border: 1px solid #c6d7eb;
      font-weight: 700;
      display: none;
    }

    .quiz-result-banner.show {
      display: block;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .field.full {
      grid-column: 1 / -1;
    }

    label {
      font-weight: 700;
      font-size: 0.9rem;
      color: var(--navy-ink);
    }

    input, select, textarea {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid #cbb99f;
      background: var(--bg-alabaster);
      font-family: inherit;
      font-size: 0.93rem;
      color: var(--navy-ink);
    }

    input:focus, select:focus, textarea:focus {
      outline: 2px solid var(--wood-medium);
      background: #ffffff;
    }

    .feedback-msg {
      margin-top: 12px;
      padding: 12px 14px;
      border-radius: 10px;
      font-weight: 700;
      font-size: 0.92rem;
      display: none;
    }

    .feedback-msg.show.ok {
      display: block;
      background: var(--success-bg);
      color: var(--success-text);
    }

    .feedback-msg.show.warn {
      display: block;
      background: var(--error-bg);
      color: var(--error-text);
    }

    .bookings-list {
      margin-top: 16px;
      display: grid;
      gap: 10px;
    }

    .booking-item {
      background: var(--bg-alabaster);
      border: 1px solid var(--border-soft);
      border-radius: 12px;
      padding: 12px 14px;
      font-size: 0.9rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(23, 37, 56, 0.58);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 18px;
      z-index: 60;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-card {
      background: var(--surface-card);
      border: 1px solid var(--border-soft);
      border-top: 5px solid var(--wood-medium);
      border-radius: var(--radius-lg);
      width: min(640px, 100%);
      max-height: 88vh;
      overflow-y: auto;
      padding: 24px;
      box-shadow: 0 20px 45px rgba(23, 37, 56, 0.25);
    }

    .modal-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 14px;
    }

    .close-btn {
      background: var(--bg-cream);
      border: 1px solid var(--border-soft);
      color: var(--navy-ink);
      width: 34px;
      height: 34px;
      border-radius: 8px;
      font-weight: 800;
      cursor: pointer;
    }

    footer {
      background: var(--wood-dark);
      color: #f9efe0;
      padding: 22px 0;
      margin-top: 24px;
      border-top: 3px solid var(--wood-light);
      font-size: 0.9rem;
    }

    .footer-inner {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    @media (max-width: 960px) {
      .grid-3 {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 820px) {
      .hero-card,
      .grid-2,
      .form-grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="container topbar-inner">
      <div class="brand-group">
        <div class="brand-badge">EN</div>
        <div>
          <div class="brand-title">منصة الدكتور عبدالله العبادلي التعليمية</div>
          <div class="brand-sub">إشراف د. عبدالله العبادلي — كورس اللغة الإنجليزية بنظام الاشتراك</div>
        </div>
      </div>
      <div class="topbar-right">
        <span id="headerSubBadge" class="sub-badge">حالة الكورس: درس مجاني تمهيدي</span>
        <div class="mode-switch" role="tablist" aria-label="وضع المنصة">
          <button id="btnStudyMode" class="mode-btn active" type="button" onclick="setMode('study')">وضع المذاكرة</button>
          <button id="btnQuizMode" class="mode-btn" type="button" onclick="setMode('quiz')">وضع الاختبار</button>
        </div>
      </div>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <div class="hero-card">
        <div>
          <span class="eyebrow">كورس اللغة الإنجليزية بالاشتراك (English Course Subscription)</span>
          <h1>اشترك في كورس اللغة الإنجليزية وافتح جميع الدروس والاختبارات والمتابعة</h1>
          <p>
            منصة مخصصة لمادة <strong>اللغة الإنجليزية</strong> بإشراف <strong>د. عبدالله العبادلي</strong> بنظام اشتراك الكورس: جرّب الدرس التمهيدي المجاني أولاً، ثم فعّل باقة الكورس المناسبة لفتح الدروس الكاملة، الاختبارات التفاعلية، وحجز الحصص.
          </p>
          <div class="hero-actions">
            <button class="btn-wood" type="button" onclick="scrollToSection('plansSection')">اختر باقة اشتراك الكورس</button>
            <button class="btn-primary" type="button" onclick="scrollToSection('lessonsSection')">تصفح دروس الكورس</button>
            <button class="btn-outline" type="button" onclick="scrollToSection('bookingSection')">حجز حصص أونلاين</button>
          </div>
        </div>
        <div class="stats-panel">
          <div class="stat-box">
            <div class="stat-label">الاشتراك الحالي</div>
            <div class="stat-value" id="currentPlanLabel">غير مشترك</div>
          </div>
          <div class="stat-box">
            <div class="stat-label">الدروس المكتملة</div>
            <div class="stat-value" id="completedCount">0 / 4</div>
          </div>
          <div class="stat-box">
            <div class="stat-label">أعلى نتيجة اختبار</div>
            <div class="stat-value" id="bestQuizScore">0 / 4</div>
          </div>
          <div class="stat-box">
            <div class="stat-label">الحصص المحجوزة</div>
            <div class="stat-value" id="bookingsCount">0</div>
          </div>
        </div>
      </div>
    </section>

    <section id="plansSection" class="section">
      <div class="section-head">
        <div>
          <h2 class="section-title">باقات اشتراك كورس اللغة الإنجليزية</h2>
          <p class="section-sub">فعّل اشتراكك في الكورس لفتح الدروس الكاملة والاختبارات الفورية وحفظ بيانات المشترك.</p>
        </div>
        <button id="cancelSubBtn" class="btn-outline" type="button" onclick="cancelSubscription()" style="display:none;">إلغاء الاشتراك الحالي</button>
      </div>

      <div class="grid-3" id="plansGrid"></div>
    </section>

    <section id="lessonsSection" class="section">
      <div class="section-head">
        <div>
          <h2 class="section-title">محتوى كورس اللغة الإنجليزية</h2>
          <p class="section-sub">الدرس الأول متاح للمعاينة المجانية، وبقية دروس الكورس تُفتح فور تفعيل الاشتراك.</p>
        </div>
        <button class="btn-outline" type="button" onclick="resetProgress()">إعادة ضبط التقدم</button>
      </div>

      <div class="filters" id="categoryFilters">
        <button class="chip active" type="button" data-cat="all" onclick="filterLessons('all', this)">الكل (4)</button>
        <button class="chip" type="button" data-cat="grammar" onclick="filterLessons('grammar', this)">القواعد والأزمنة</button>
        <button class="chip" type="button" data-cat="vocabulary" onclick="filterLessons('vocabulary', this)">المفردات والاصطلاحات</button>
        <button class="chip" type="button" data-cat="reading" onclick="filterLessons('reading', this)">القراءة والترجمة</button>
        <button class="chip" type="button" data-cat="exams" onclick="filterLessons('exams', this)">التدريب على الامتحانات</button>
      </div>

      <div class="grid-2" id="lessonsGrid"></div>
    </section>

    <section id="quizSection" class="section">
      <div class="section-head">
        <div>
          <h2 class="section-title">اختبارات الكورس التفاعلية</h2>
          <p class="section-sub">متاحة للمشتركين في كورس اللغة الإنجليزية لتقييم المستوى وتثبيت القواعد.</p>
        </div>
      </div>

      <div class="quiz-box">
        <div id="quizLockedNotice" style="margin-bottom:14px; padding:12px 14px; border-radius:10px; background:#f9f3e8; border-right:4px solid var(--wood-medium); display:none;">
          هذا الاختبار مخصص لمشتركي الكورس. اختر باقة من قسم <strong>باقات اشتراك الكورس</strong> لتفعيل الاختبارات الكاملة.
        </div>
        <div id="quizContainer"></div>
        <div style="display:flex; gap:10px; flex-wrap:wrap; margin-top:16px;">
          <button id="gradeQuizBtn" class="btn-primary" type="button" onclick="gradeQuiz()">تصحيح الاختبار</button>
          <button class="btn-outline" type="button" onclick="clearQuizSelection()">مسح الإجابات</button>
        </div>
        <div id="quizResultBanner" class="quiz-result-banner"></div>
      </div>
    </section>

    <section class="section">
      <div class="grid-2">
        <div class="card">
          <div>
            <span class="tag">فحص الفهم السريع</span>
            <h2 class="section-title" style="margin-top:8px;">اختبار ترجمة وصياغة فوري</h2>
            <p class="section-sub" style="margin-top:4px;">
              اكتب المقابل الإنجليزي الدقيق لعبارة: <strong>«تجنّب المشكلات أثناء المراجعة»</strong> (يُقبل <span class="en-text">avoid issues</span> أو <span class="en-text">avoid problems</span>).
            </p>
            <div class="field" style="margin-top:14px;">
              <label for="conceptInput">إجابتك باللغة الإنجليزية</label>
              <input id="conceptInput" type="text" placeholder="مثال: avoid issues during review" />
            </div>
            <div style="margin-top:12px;">
              <button class="btn-wood" type="button" onclick="checkConcept()">تحقق من الإجابة</button>
            </div>
            <div id="conceptFeedback" class="feedback-msg"></div>
          </div>
        </div>

        <div id="bookingSection" class="card">
          <div>
            <span class="tag">حجز حصص الكورس أونلاين</span>
            <h2 class="section-title" style="margin-top:8px;">سجّل بياناتك وحجز حصتك</h2>
            <p class="section-sub" style="margin-top:4px;">سجّل اسمك ورقم/وسيلة التواصل وحالة اشتراكك لحجز جلسة شرح أو مراجعة مع د. عبدالله العبادلي.</p>
            <form id="bookingForm" class="form-grid" style="margin-top:14px;" onsubmit="handleBookingSubmit(event)">
              <div class="field">
                <label for="studentName">اسم الطالب</label>
                <input id="studentName" type="text" required placeholder="اكتب اسمك الكامل" />
              </div>
              <div class="field">
                <label for="studentLevel">المسار أو الباقة</label>
                <select id="studentLevel">
                  <option value="الباقة الشهرية للكورس (Monthly Course)">الباقة الشهرية للكورس (Monthly Course)</option>
                  <option value="الباقة المكثفة للامتحانات (Exam Intensive)">الباقة المكثفة للامتحانات (Exam Intensive)</option>
                  <option value="باقة المتابعة الكاملة (Full Course + Live)">باقة المتابعة الكاملة (Full Course + Live)</option>
                </select>
              </div>
              <div class="field full">
                <label for="sessionNote">ملاحظات أو نقطة تريد التركيز عليها</label>
                <textarea id="sessionNote" rows="2" placeholder="مثال: مراجعة الأزمنة وحل قطع الفهم"></textarea>
              </div>
              <div class="field full">
                <button class="btn-primary" type="submit">تأكيد طلب الحجز</button>
              </div>
            </form>
            <div id="bookingFeedback" class="feedback-msg"></div>
            <div id="bookingsList" class="bookings-list"></div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <div id="subscribeModal" class="modal-backdrop" onclick="closeModalOnBackdrop(event, 'subscribeModal')">
    <div class="modal-card">
      <div class="modal-head">
        <h3 id="subModalTitle">تفعيل اشتراك الكورس</h3>
        <button class="close-btn" type="button" onclick="closeModal('subscribeModal')">✕</button>
      </div>
      <form id="subscribeForm" class="form-grid" onsubmit="confirmSubscription(event)">
        <input type="hidden" id="selectedPlanId" />
        <div class="field full">
          <label for="subStudentName">اسم المشترك</label>
          <input id="subStudentName" type="text" required placeholder="اكتب اسمك الكامل" />
        </div>
        <div class="field">
          <label for="subPhone">رقم الهاتف أو واتساب</label>
          <input id="subPhone" type="text" required placeholder="مثال: 010xxxxxxxx" />
        </div>
        <div class="field">
          <label for="paymentMethod">طريقة السداد المختارة</label>
          <select id="paymentMethod">
            <option value="محفظة إلكترونية (Vodafone / InstaPay)">محفظة إلكترونية (Vodafone / InstaPay)</option>
            <option value="تحويل بنكي">تحويل بنكي</option>
            <option value="تأكيد حجز ودفع مع الإدارة">تأكيد حجز ودفع مع الإدارة</option>
          </select>
        </div>
        <div class="field full" style="margin-top:6px;">
          <button class="btn-wood" type="submit">تأكيد وتفعيل الاشتراك الآن</button>
        </div>
      </form>
    </div>
  </div>

  <div id="lessonModal" class="modal-backdrop" onclick="closeModalOnBackdrop(event, 'lessonModal')">
    <div class="modal-card">
      <div class="modal-head">
        <h3 id="modalTitle">عنوان الدرس</h3>
        <button class="close-btn" type="button" onclick="closeModal('lessonModal')">✕</button>
      </div>
      <div id="modalBody"></div>
    </div>
  </div>

  <footer>
    <div class="container footer-inner">
      <div><strong>منصة الدكتور عبدالله العبادلي التعليمية</strong> — كورس اللغة الإنجليزية بالاشتراك بإشراف د. عبدالله العبادلي</div>
      <div>جاهزة للنشر كملف <span class="en-text">index.html</span> والربط مع <span class="en-text">Google Search Console</span></div>
    </div>
  </footer>

  <script>
    const STORAGE_KEY = 'dr_abdullah_elabedly_en_sub_platform_v1';

    const PLANS = [
      {
        id: 'monthly',
        name: 'اشتراك شهري — كورس الإنجليزي',
        price: '250 ج.م',
        period: 'شهرياً / وصول كامل للدروس والاختبارات',
        featured: false,
        summary: 'مناسب للمتابعة الشهرية المنتظمة في القواعد، المفردات، والاختبارات التفاعلية.',
        features: [
          'فتح جميع دروس القواعد والأزمنة والمفردات والقراءة',
          'الاختبارات التفاعلية مع التفسير الفوري',
          'حفظ تقدمك ونتائجك تلقائياً'
        ]
      },
      {
        id: 'intensive',
        name: 'اشتراك مكثف — مراجعة وامتحانات',
        price: '450 ج.م',
        period: 'للترم أو فترة المراجعة المكثفة',
        featured: true,
        summary: 'مصمم للتركيز على حل أسئلة الامتحانات، الروابط، والترجمة السياقية بدقة.',
        features: [
          'كل مزايا الباقة الشهرية بالكامل',
          'أولوية في نماذج التدريب على الامتحانات والترجمة',
          'إمكانية حجز حصص مراجعة مركزة'
        ]
      },
      {
        id: 'vip',
        name: 'اشتراك متابعة خاصة — حصص أونلاين',
        price: '750 ج.م',
        period: 'متابعة فردية + حصص مباشرة مع د. عبدالله العبادلي',
        featured: false,
        summary: 'يشمل فتح كامل محتوى الكورس مع أولوية حجز الحصص المباشرة وتقييم الأداء.',
        features: [
          'فتح كامل لجميع دروس واختبارات كورس اللغة الإنجليزية',
          'أولوية حجز الحصص المباشرة أونلاين',
          'خطة مذاكرة ومتابعة مستمرة'
        ]
      }
    ];

    const LESSONS = [
      {
        id: 'en-tenses',
        category: 'grammar',
        categoryLabel: 'القواعد والأزمنة',
        freePreview: true,
        title: 'المضارع التام والمضارع التام المستمر (درس تمهيدي مجاني)',
        summary: 'التمييز العملي بين أثر الحدث المكتمل واستمرارية الفعل حتى لحظة الكلام.',
        exampleEn: 'She has been practicing English every morning, and she has already finished two mock tests.',
        exampleAr: 'هي تتدرب على الإنجليزية كل صباح، وقد أنهت بالفعل اختبارين تجريبيين.',
        notes: [
          'نستخدم Present Perfect Simple للتركيز على النتيجة أو الإنجاز (has/have + past participle).',
          'نستخدم Present Perfect Continuous للتركيز على استمرار النشاط أو المدة (has/have been + verb-ing).',
          'انتبه للكلمات الدالة مثل since و for و already و yet.'
        ]
      },
      {
        id: 'en-vocab',
        category: 'vocabulary',
        categoryLabel: 'المفردات والاصطلاحات',
        freePreview: false,
        title: 'التعبيرات العملية والأفعال المركبة الشائعة',
        summary: 'استخدام التعبيرات الدقيقة في السياق اليومي والأكاديمي بدلاً من الترجمة الحرفية.',
        exampleEn: 'Double-check your settings and avoid issues before submitting your assignment.',
        exampleAr: 'راجع إعداداتك وتجنّب المشكلات قبل تسليم التكليف.',
        notes: [
          'تعلّم الكلمة داخل جملة كاملة يثبّت المعنى والاستخدام الصحيح.',
          'فهم المتلازمات اللفظية (Collocations) يرفع دقة الكتابة والترجمة.'
        ]
      },
      {
        id: 'en-reading',
        category: 'reading',
        categoryLabel: 'القراءة والترجمة',
        freePreview: false,
        title: 'استخراج الفكرة الرئيسية والترجمة السياقية',
        summary: 'قراءة الفقرات الإنجليزية بسرعة وفهم المعنى العام دون توقف عند كل كلمة مفردة.',
        exampleEn: 'Consistent daily practice outperforms last-minute cramming in long-term retention.',
        exampleAr: 'الممارسة اليومية المنتظمة تتفوق على الاستذكار المتأخر في تثبيت المعلومات على المدى الطويل.',
        notes: [
          'حدّد الجملة المفتاحية (Topic Sentence) في بداية كل فقرة.',
          'خمّن معنى الكلمة غير المألوفة من سياق الجملة أولاً قبل فتح القاموس.'
        ]
      },
      {
        id: 'en-exams',
        category: 'exams',
        categoryLabel: 'التدريب على الامتحانات',
        freePreview: false,
        title: 'استراتيجيات حل أسئلة الاختيار والروابط',
        summary: 'تجنّب المشتتات الشائعة في أسئلة القواعد، الروابط السببية، وصياغة الجمل.',
        exampleEn: 'Although the passage looked long, every answer was directly supported by the text.',
        exampleAr: 'رغم أن القطعة بدت طويلة، فإن كل إجابة كانت مدعومة مباشرة بالنص.',
        notes: [
          'احذف الخيارات المستبعدة نحوياً أو منطقياً لتقليص الاختيارات.',
          'فرّق بين روابط التناقض (although / despite) وروابط السبب (because / because of).'
        ]
      }
    ];

    const QUIZ = [
      {
        id: 'q1',
        question: '1. By the time we arrived, the lecture ______.',
        options: [
          'had already started',
          'has already start',
          'is starting already',
          'was start'
        ],
        correctIndex: 0,
        explanation: 'عند ربط حدثين في الماضي وقع أحدهما قبل الآخر نستخدم الماضي التام (had + past participle) للحدث الأسبق.'
      },
      {
        id: 'q2',
        question: '2. ______ the difficulty of the task, the students completed it on time.',
        options: [
          'Although',
          'Despite',
          'Because',
          'Unless'
        ],
        correctIndex: 1,
        explanation: 'تأتي Despite متبوعة باسم أو عبارة اسمية (the difficulty...) للتعبير عن التناقض.'
      },
      {
        id: 'q3',
        question: '3. Which phrase best means «يتجنب المشكلات» in everyday English?',
        options: [
          'avoid issues',
          'forget answers',
          'delay exams',
          'lose notes'
        ],
        correctIndex: 0,
        explanation: 'تُستخدم عبارة avoid issues أو avoid problems للدلالة على تجنب المشكلات.'
      },
      {
        id: 'q4',
        question: '4. He ______ here since 2023.',
        options: [
          'lives',
          'is living',
          'has lived',
          'had live'
        ],
        correctIndex: 2,
        explanation: 'وجود since مع نقطة زمنية محددة والارتباط بالحاضر يستدعي المضارع التام (has lived).'
      }
    ];

    let state = {
      mode: 'study',
      filter: 'all',
      subscription: null,
      completedLessons: [],
      quizAnswers: {},
      bestQuizScore: 0,
      bookings: []
    };

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          state = { ...state, ...parsed };
        }
      } catch (e) {
        // Ignore storage errors
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        // Ignore storage errors
      }
    }

    function isSubscribed() {
      return Boolean(state.subscription && state.subscription.planId);
    }

    function setMode(mode) {
      state.mode = mode;
      saveState();
      document.getElementById('btnStudyMode').classList.toggle('active', mode === 'study');
      document.getElementById('btnQuizMode').classList.toggle('active', mode === 'quiz');
      if (mode === 'quiz') {
        scrollToSection('quizSection');
      }
    }

    function scrollToSection(id) {
      const el = document.getElementById(id);
      if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function openSubscribeModal(planId) {
      const plan = PLANS.find((p) => p.id === planId);
      if (!plan) return;
      document.getElementById('selectedPlanId').value = plan.id;
      document.getElementById('subModalTitle').textContent = `تفعيل: ${plan.name} (${plan.price})`;
      if (state.subscription && state.subscription.studentName) {
        document.getElementById('subStudentName').value = state.subscription.studentName;
      }
      document.getElementById('subscribeModal').classList.add('open');
    }

    function confirmSubscription(e) {
      e.preventDefault();
      const planId = document.getElementById('selectedPlanId').value;
      const plan = PLANS.find((p) => p.id === planId);
      const studentName = document.getElementById('subStudentName').value.trim();
      const phone = document.getElementById('subPhone').value.trim();
      const paymentMethod = document.getElementById('paymentMethod').value;

      if (!plan || !studentName || !phone) return;

      state.subscription = {
        planId: plan.id,
        planName: plan.name,
        price: plan.price,
        studentName,
        phone,
        paymentMethod,
        date: new Date().toLocaleDateString('ar-EG')
      };
      saveState();
      closeModal('subscribeModal');
      renderPlans();
      renderLessons();
      renderQuiz();
      updateStats();
    }

    function cancelSubscription() {
      state.subscription = null;
      saveState();
      renderPlans();
      renderLessons();
      renderQuiz();
      updateStats();
    }

    function renderPlans() {
      const grid = document.getElementById('plansGrid');
      const cancelBtn = document.getElementById('cancelSubBtn');
      cancelBtn.style.display = isSubscribed() ? 'inline-block' : 'none';

      grid.innerHTML = PLANS.map((plan) => {
        const isCurrent = state.subscription && state.subscription.planId === plan.id;
        return `
          <article class="plan-card ${plan.featured ? 'featured' : ''} ${isCurrent ? 'subscribed' : ''}">
            <div>
              <div class="card-top">
                <span class="tag">${isCurrent ? 'اشتراكك الحالي ✓' : 'باقة كورس الإنجليزي'}</span>
              </div>
              <h3>${plan.name}</h3>
              <div class="price-tag">${plan.price}</div>
              <div class="price-period">${plan.period}</div>
              <p style="margin-top:8px;">${plan.summary}</p>
              <ul class="feature-list">
                ${plan.features.map((f) => `<li>${f}</li>`).join('')}
              </ul>
            </div>
            <div>
              <button
                class="${isCurrent ? 'btn-outline' : 'btn-wood'}"
                style="width:100%;"
                type="button"
                onclick="openSubscribeModal('${plan.id}')"
              >
                ${isCurrent ? 'تعديل بيانات الاشتراك' : 'اشترك في هذه الباقة'}
              </button>
            </div>
          </article>
        `;
      }).join('');
    }

    function filterLessons(cat, btn) {
      state.filter = cat;
      saveState();
      document.querySelectorAll('.chip').forEach((c) => c.classList.remove('active'));
      if (btn) btn.classList.add('active');
      renderLessons();
    }

    function toggleComplete(id) {
      const lesson = LESSONS.find((l) => l.id === id);
      if (!lesson) return;
      if (!lesson.freePreview && !isSubscribed()) {
        openSubscribeModal('monthly');
        return;
      }
      if (state.completedLessons.includes(id)) {
        state.completedLessons = state.completedLessons.filter((item) => item !== id);
      } else {
        state.completedLessons.push(id);
      }
      saveState();
      renderLessons();
      updateStats();
    }

    function resetProgress() {
      state.completedLessons = [];
      state.quizAnswers = {};
      state.bestQuizScore = 0;
      saveState();
      renderLessons();
      renderQuiz();
      updateStats();
      const banner = document.getElementById('quizResultBanner');
      banner.className = 'quiz-result-banner';
      banner.textContent = '';
    }

    function renderLessons() {
      const grid = document.getElementById('lessonsGrid');
      const items = state.filter === 'all'
        ? LESSONS
        : LESSONS.filter((l) => l.category === state.filter);
      const unlockedAll = isSubscribed();

      grid.innerHTML = items.map((lesson) => {
        const canAccess = lesson.freePreview || unlockedAll;
        const isDone = state.completedLessons.includes(lesson.id);

        return `
          <article class="card">
            <div>
              <div class="card-top">
                <span class="tag">${lesson.categoryLabel}</span>
                ${
                  !canAccess
                    ? '<span class="status-pill locked">يتطلب اشتراك الكورس 🔒</span>'
                    : `<span class="status-pill ${isDone ? 'done' : ''}">${isDone ? 'مكتمل ✓' : (lesson.freePreview ? 'معاينة مجانية' : 'متاح للمشتركين')}</span>`
                }
              </div>
              <h3>${lesson.title}</h3>
              <p>${lesson.summary}</p>
              ${
                canAccess
                  ? `
                    <div class="example-box">
                      <div class="en-text"><strong>${lesson.exampleEn}</strong></div>
                      <div style="margin-top:4px; color:var(--slate-muted);">${lesson.exampleAr}</div>
                    </div>
                  `
                  : `
                    <div class="example-box">
                      <strong>محتوى الدرس مقفل لحين تفعيل الاشتراك:</strong> اشترك في أي باقة من باقات كورس اللغة الإنجليزية لفتح الشرح الكامل والأمثلة والملاحظات.
                    </div>
                  `
              }
            </div>
            <div class="card-footer">
              ${
                canAccess
                  ? `
                    <button class="btn-primary" type="button" onclick="openLessonModal('${lesson.id}')">فتح الشرح الكامل</button>
                    <button class="btn-outline" type="button" onclick="toggleComplete('${lesson.id}')">
                      ${isDone ? 'إلغاء الإكمال' : 'تحديد كمكتمل'}
                    </button>
                  `
                  : `
                    <button class="btn-wood" type="button" onclick="openSubscribeModal('monthly')">اشترك لفتح الدرس</button>
                  `
              }
            </div>
          </article>
        `;
      }).join('');
    }

    function openLessonModal(id) {
      const lesson = LESSONS.find((l) => l.id === id);
      if (!lesson) return;
      if (!lesson.freePreview && !isSubscribed()) {
        openSubscribeModal('monthly');
        return;
      }
      document.getElementById('modalTitle').textContent = lesson.title;
      document.getElementById('modalBody').innerHTML = `
        <p style="margin-bottom:12px;">${lesson.summary}</p>
        <div class="example-box" style="margin-bottom:14px;">
          <div class="en-text"><strong>${lesson.exampleEn}</strong></div>
          <div style="margin-top:4px;">${lesson.exampleAr}</div>
        </div>
        <h4 style="margin-bottom:8px; color:var(--wood-dark);">نقاط أساسية للمذاكرة:</h4>
        <ul style="padding-right:20px; display:grid; gap:6px; margin-bottom:18px;">
          ${lesson.notes.map((n) => `<li>${n}</li>`).join('')}
        </ul>
        <button class="btn-wood" type="button" onclick="toggleComplete('${lesson.id}'); closeModal('lessonModal');">
          ${state.completedLessons.includes(lesson.id) ? 'إلغاء تعليم الدرس كمكتمل' : 'حفظ الدرس كمكتمل'}
        </button>
      `;
      document.getElementById('lessonModal').classList.add('open');
    }

    function closeModal(modalId) {
      document.getElementById(modalId).classList.remove('open');
    }

    function closeModalOnBackdrop(e, modalId) {
      if (e.target.id === modalId) closeModal(modalId);
    }

    function renderQuiz() {
      const container = document.getElementById('quizContainer');
      const notice = document.getElementById('quizLockedNotice');
      const gradeBtn = document.getElementById('gradeQuizBtn');
      const subscribed = isSubscribed();

      notice.style.display = subscribed ? 'none' : 'block';
      gradeBtn.disabled = !subscribed;
      gradeBtn.style.opacity = subscribed ? '1' : '0.6';

      container.innerHTML = QUIZ.map((q) => {
        const chosen = state.quizAnswers[q.id];
        return `
          <div class="quiz-item" id="quiz-item-${q.id}">
            <div class="quiz-q">${q.question}</div>
            <div class="options-list">
              ${q.options.map((opt, idx) => {
                const isSel = chosen === idx ? 'selected' : '';
                return `
                  <button
                    class="option-btn ${isSel}"
                    type="button"
                    ${subscribed ? `onclick="selectOption('${q.id}', ${idx})"` : `onclick="openSubscribeModal('monthly')"`}
                  >
                    <span class="en-text">${opt}</span>
                  </button>
                `;
              }).join('')}
            </div>
            <div id="explain-${q.id}" class="explain-note">${q.explanation}</div>
          </div>
        `;
      }).join('');
    }

    function selectOption(qId, idx) {
      if (!isSubscribed()) {
        openSubscribeModal('monthly');
        return;
      }
      state.quizAnswers[qId] = idx;
      saveState();
      const itemEl = document.getElementById('quiz-item-' + qId);
      const btns = itemEl.querySelectorAll('.option-btn');
      btns.forEach((b, i) => {
        b.classList.remove('selected', 'correct', 'wrong');
        if (i === idx) b.classList.add('selected');
      });
    }

    function clearQuizSelection() {
      state.quizAnswers = {};
      saveState();
      renderQuiz();
      const banner = document.getElementById('quizResultBanner');
      banner.className = 'quiz-result-banner';
      banner.textContent = '';
    }

    function gradeQuiz() {
      if (!isSubscribed()) {
        openSubscribeModal('monthly');
        return;
      }
      let score = 0;
      QUIZ.forEach((q) => {
        const chosen = state.quizAnswers[q.id];
        const itemEl = document.getElementById('quiz-item-' + q.id);
        const btns = itemEl.querySelectorAll('.option-btn');
        btns.forEach((b, i) => {
          b.classList.remove('selected', 'correct', 'wrong');
          if (i === q.correctIndex) {
            b.classList.add('correct');
          } else if (chosen === i && i !== q.correctIndex) {
            b.classList.add('wrong');
          }
        });
        if (chosen === q.correctIndex) score += 1;
        const expEl = document.getElementById('explain-' + q.id);
        expEl.classList.add('show');
      });

      if (score > state.bestQuizScore) {
        state.bestQuizScore = score;
      }
      saveState();
      updateStats();

      const banner = document.getElementById('quizResultBanner');
      banner.className = 'quiz-result-banner show';
      banner.textContent = `نتيجتك في الاختبار: ${score} من ${QUIZ.length} — راجع التفسيرات أسفل كل سؤال لتثبيت القاعدة.`;
    }

    function checkConcept() {
      const input = document.getElementById('conceptInput').value.trim().toLowerCase();
      const box = document.getElementById('conceptFeedback');
      if (!input) {
        box.className = 'feedback-msg show warn';
        box.textContent = 'اكتب العبارة باللغة الإنجليزية أولاً قبل التحقق.';
        return;
      }
      const valid = input.includes('avoid issue') || input.includes('avoid problem');
      if (valid) {
        box.className = 'feedback-msg show ok';
        box.textContent = 'ممتاز! الصياغة صحيحة ومناسبة للاستخدام العملي والأكاديمي.';
      } else {
        box.className = 'feedback-msg show warn';
        box.textContent = 'جرّب تضمين عبارة «avoid issues» أو «avoid problems» في جملتك.';
      }
    }

    function handleBookingSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('studentName').value.trim();
      const level = document.getElementById('studentLevel').value;
      const note = document.getElementById('sessionNote').value.trim();
      const feedback = document.getElementById('bookingFeedback');

      if (!name) return;

      const entry = {
        id: Date.now(),
        name,
        level,
        note: note || 'حصة كورس لغة إنجليزية أونلاين',
        subStatus: isSubscribed() ? `مشترك (${state.subscription.price})` : 'غير مشترك بعد',
        date: new Date().toLocaleDateString('ar-EG')
      };

      state.bookings.unshift(entry);
      saveState();
      updateStats();
      renderBookings();

      e.target.reset();
      feedback.className = 'feedback-msg show ok';
      feedback.textContent = `تم تسجيل طلب حجز الحصة بنجاح باسم ${name} ضمن منصة الدكتور عبدالله العبادلي التعليمية.`;
    }

    function renderBookings() {
      const list = document.getElementById('bookingsList');
      if (!state.bookings.length) {
        list.innerHTML = '';
        return;
      }
      list.innerHTML = state.bookings.map((b) => `
        <div class="booking-item">
          <div>
            <strong>${b.name}</strong> — <span>${b.level}</span> (${b.subStatus})
            <div style="color:var(--slate-muted); font-size:0.84rem;">${b.note}</div>
          </div>
          <span class="tag">${b.date}</span>
        </div>
      `).join('');
    }

    function updateStats() {
      const subscribed = isSubscribed();
      const badge = document.getElementById('headerSubBadge');
      const planLabel = document.getElementById('currentPlanLabel');

      if (subscribed) {
        badge.textContent = `اشتراك مفعل: ${state.subscription.price}`;
        badge.classList.add('active-plan');
        planLabel.textContent = state.subscription.price;
      } else {
        badge.textContent = 'حالة الكورس: درس مجاني تمهيدي';
        badge.classList.remove('active-plan');
        planLabel.textContent = 'غير مشترك';
      }

      document.getElementById('completedCount').textContent = `${state.completedLessons.length} / ${LESSONS.length}`;
      document.getElementById('bestQuizScore').textContent = `${state.bestQuizScore} / ${QUIZ.length}`;
      document.getElementById('bookingsCount').textContent = String(state.bookings.length);
    }

    loadState();
    setMode(state.mode === 'quiz' ? 'quiz' : 'study');
    document.querySelectorAll('.chip').forEach((c) => {
      c.classList.toggle('active', c.dataset.cat === state.filter);
    });
    renderPlans();
    renderLessons();
    renderQuiz();
    renderBookings();
    updateStats();
  </script>
</body>
</html>
