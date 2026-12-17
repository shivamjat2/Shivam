<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Std Uni — Student Study Portal</title>

  <!-- Bootstrap v5.3.9 CSS Only (No JavaScript) -->
  <link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css"
    rel="stylesheet"
    integrity="sha384-yEPZ7jP9S0QKiUQ0m3jjsO4ProIW7wvR9gXkI7JOGa2XVsw53Yke2bsdkBbjmmiX"
    crossorigin="anonymous"
  />

  <!-- Bootstrap Icons v1.13.2 CSS -->
  <link
    rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.13.2/font/bootstrap-icons.min.css"
  />

  <!-- Custom Stylesheet -->
  <link rel="stylesheet" href="style.css" />
</head>
<body class="app-body">

  <!-- Pure CSS Mobile Sidebar Toggle -->
  <input type="checkbox" id="sidebar-toggle" class="sidebar-toggle d-none" />

  <div class="app-shell d-flex min-vh-100">

    <!-- ==================== LEFT APP SIDEBAR ==================== -->
    <aside class="app-sidebar bg-white border-end d-flex flex-column p-3">
      <div class="d-flex align-items-center justify-content-between mb-4 px-2">
        <a href="#dashboard" class="d-flex align-items-center gap-2 text-decoration-none fw-bold fs-4 text-primary">
          <span class="brand-badge d-inline-flex align-items-center justify-content-center rounded-3 bg-primary text-white">
            <i class="bi bi-mortarboard-fill"></i>
          </span>
          <span>Std Uni</span>
        </a>
        <label for="sidebar-toggle" class="btn btn-sm btn-light d-lg-none" aria-label="Close menu">
          <i class="bi bi-x-lg"></i>
        </label>
      </div>

      <div class="small text-uppercase text-secondary fw-bold px-2 mb-2" style="font-size: 0.72rem; letter-spacing: 0.06em;">
        Workspace
      </div>
      <nav class="nav flex-column gap-1 mb-4">
        <a class="nav-link sidebar-link active" href="#dashboard">
          <i class="bi bi-grid-1x2-fill me-2"></i>Dashboard
        </a>
        <a class="nav-link sidebar-link" href="#syllabus">
          <i class="bi bi-list-check me-2"></i>Syllabus Tracker
        </a>
        <a class="nav-link sidebar-link" href="#notes">
          <i class="bi bi-folder2-open me-2"></i>Peer Notes Hub
        </a>
        <a class="nav-link sidebar-link" href="#flashcards">
          <i class="bi bi-layers-fill me-2"></i>Flashcards
        </a>
        <a class="nav-link sidebar-link" href="#timer">
          <i class="bi bi-stopwatch-fill me-2"></i>Focus Timer
        </a>
      </nav>

      <div class="small text-uppercase text-secondary fw-bold px-2 mb-2" style="font-size: 0.72rem; letter-spacing: 0.06em;">
        Active Subjects
      </div>
      <div class="d-flex flex-column gap-2 px-2 mb-4">
        <a href="#syllabus" class="d-flex align-items-center justify-content-between text-decoration-none text-dark small">
          <span><span class="dot bg-primary me-2"></span>CS-105 C Lang</span>
          <span class="text-secondary fw-semibold">75%</span>
        </a>
        <a href="#syllabus" class="d-flex align-items-center justify-content-between text-decoration-none text-dark small">
          <span><span class="dot bg-success me-2"></span>WD-201 Web Design</span>
          <span class="text-secondary fw-semibold">50%</span>
        </a>
        <a href="#syllabus" class="d-flex align-items-center justify-content-between text-decoration-none text-dark small">
          <span><span class="dot bg-warning me-2"></span>MA-102 Maths II</span>
          <span class="text-secondary fw-semibold">60%</span>
        </a>
        <a href="#syllabus" class="d-flex align-items-center justify-content-between text-decoration-none text-dark small">
          <span><span class="dot bg-info me-2"></span>EC-104 Digital Logic</span>
          <span class="text-secondary fw-semibold">85%</span>
        </a>
      </div>

      <!-- Student Profile Footer -->
      <div class="mt-auto p-3 rounded-4 bg-soft-card border">
        <div class="d-flex align-items-center gap-2">
          <div class="avatar-circle bg-primary text-white fw-bold d-flex align-items-center justify-content-center rounded-circle">
            SJ
          </div>
          <div class="overflow-hidden">
            <div class="fw-bold small text-truncate">Shivam Jat</div>
            <div class="text-secondary" style="font-size: 0.75rem;">B.Tech · Sem 2</div>
          </div>
        </div>
      </div>
    </aside>

    <!-- ==================== MAIN APP CONTENT ==================== -->
    <div class="flex-grow-1 d-flex flex-column min-w-0">

      <!-- Top App Bar -->
      <header class="sticky-top bg-white border-bottom px-3 px-lg-4 py-3">
        <div class="d-flex align-items-center justify-content-between gap-3">
          <div class="d-flex align-items-center gap-2 flex-grow-1">
            <label for="sidebar-toggle" class="btn btn-outline-secondary btn-sm d-lg-none" aria-label="Open menu">
              <i class="bi bi-list fs-5"></i>
            </label>
            <div class="input-group input-group-sm d-none d-sm-flex" style="max-width: 360px;">
              <span class="input-group-text bg-light border-end-0 text-secondary">
                <i class="bi bi-search"></i>
              </span>
              <input type="search" class="form-control bg-light border-start-0" placeholder="Search subject code, notes, or chapters..." aria-label="Search" />
            </div>
          </div>

          <div class="d-flex align-items-center gap-2">
            <span class="badge rounded-pill bg-warning-subtle text-warning-emphasis px-3 py-2 fw-semibold">
              <i class="bi bi-fire text-orange me-1"></i>12-Day Streak
            </span>
            <a href="#notes" class="btn btn-primary btn-sm rounded-pill px-3">
              <i class="bi bi-plus-lg me-1"></i>Upload Note
            </a>
          </div>
        </div>
      </header>

      <!-- Workspace Body -->
      <main class="p-3 p-lg-4 flex-grow-1">

        <!-- ========== 1. DASHBOARD OVERVIEW ========== -->
        <section id="dashboard" class="mb-5">
          <div class="d-flex flex-wrap justify-content-between align-items-center mb-3 gap-2">
            <div>
              <h1 class="h3 fw-bold mb-0">Welcome back, Shivam</h1>
              <p class="text-secondary small mb-0">Here is your semester study overview for today.</p>
            </div>
            <span class="badge bg-primary-subtle text-primary rounded-pill px-3 py-2">
              <i class="bi bi-calendar-event me-1"></i>End-Sem Exams in 18 Days
            </span>
          </div>

          <!-- KPI Row -->
          <div class="row g-3 mb-4">
            <div class="col-6 col-xl-3">
              <div class="card border-0 shadow-sm rounded-4 p-3 h-100 bg-white">
                <div class="d-flex justify-content-between align-items-center mb-2">
                  <span class="small text-secondary fw-semibold">Overall Syllabus</span>
                  <span class="kpi-icon bg-primary-subtle text-primary rounded-3"><i class="bi bi-pie-chart-fill"></i></span>
                </div>
                <div class="h3 fw-bold mb-2">68%</div>
                <div class="progress" style="height: 6px;">
                  <div class="progress-bar bg-primary" style="width: 68%;"></div>
                </div>
              </div>
            </div>

            <div class="col-6 col-xl-3">
              <div class="card border-0 shadow-sm rounded-4 p-3 h-100 bg-white">
                <div class="d-flex justify-content-between align-items-center mb-2">
                  <span class="small text-secondary fw-semibold">Chapters Completed</span>
                  <span class="kpi-icon bg-success-subtle text-success rounded-3"><i class="bi bi-check2-circle"></i></span>
                </div>
                <div class="h3 fw-bold mb-1">17 / 25</div>
                <div class="small text-success fw-medium">8 chapters remaining</div>
              </div>
            </div>

            <div class="col-6 col-xl-3">
              <div class="card border-0 shadow-sm rounded-4 p-3 h-100 bg-white">
                <div class="d-flex justify-content-between align-items-center mb-2">
                  <span class="small text-secondary fw-semibold">Focus Sessions</span>
                  <span class="kpi-icon bg-warning-subtle text-orange rounded-3"><i class="bi bi-stopwatch"></i></span>
                </div>
                <div class="h3 fw-bold mb-1">75 min</div>
                <div class="small text-secondary">3 Pomodoro blocks today</div>
              </div>
            </div>

            <div class="col-6 col-xl-3">
              <div class="card border-0 shadow-sm rounded-4 p-3 h-100 bg-white">
                <div class="d-flex justify-content-between align-items-center mb-2">
                  <span class="small text-secondary fw-semibold">Peer Notes Saved</span>
                  <span class="kpi-icon bg-info-subtle text-info-emphasis rounded-3"><i class="bi bi-journal-bookmark-fill"></i></span>
                </div>
                <div class="h3 fw-bold mb-1">14 Files</div>
                <div class="small text-secondary">Across 4 subject codes</div>
              </div>
            </div>
          </div>

          <!-- Daily Targets & Upcoming Exams -->
          <div class="row g-3">
            <div class="col-lg-7">
              <div class="card border-0 shadow-sm rounded-4 p-4 bg-white h-100">
                <div class="d-flex justify-content-between align-items-center mb-3">
                  <h2 class="h5 fw-bold mb-0">Today's Study Targets</h2>
                  <span class="small text-secondary">Click to check off</span>
                </div>
                <ul class="list-group list-group-flush">
                  <li class="list-group-item px-0 d-flex align-items-center justify-content-between">
                    <div>
                      <input class="form-check-input me-2 chapter-check" type="checkbox" id="t1" checked />
                      <label class="form-check-label chapter-label" for="t1">Revise Pointers &amp; Dynamic Memory (CS-105)</label>
                    </div>
                    <span class="badge bg-primary-subtle text-primary">CS-105</span>
                  </li>
                  <li class="list-group-item px-0 d-flex align-items-center justify-content-between">
                    <div>
                      <input class="form-check-input me-2 chapter-check" type="checkbox" id="t2" />
                      <label class="form-check-label chapter-label" for="t2">Practice Bootstrap 5 Grid Layouts (WD-201)</label>
                    </div>
                    <span class="badge bg-success-subtle text-success">WD-201</span>
                  </li>
                  <li class="list-group-item px-0 d-flex align-items-center justify-content-between border-bottom-0">
                    <div>
                      <input class="form-check-input me-2 chapter-check" type="checkbox" id="t3" />
                      <label class="form-check-label chapter-label" for="t3">Solve 10 Laplace Transform Problems (MA-102)</label>
                    </div>
                    <span class="badge bg-warning-subtle text-warning-emphasis">MA-102</span>
                  </li>
                </ul>
              </div>
            </div>

            <div class="col-lg-5">
              <div class="card border-0 shadow-sm rounded-4 p-4 bg-white h-100">
                <h2 class="h5 fw-bold mb-3">Upcoming Exams</h2>
                <div class="d-flex flex-column gap-3">
                  <div class="p-3 rounded-3 bg-soft-card d-flex justify-content-between align-items-center">
                    <div>
                      <div class="fw-bold small">CS-105 · Problem Solving Using C</div>
                      <div class="text-secondary" style="font-size: 0.78rem;">Unit 1–4 · Written + Practical</div>
                    </div>
                    <span class="badge bg-danger-subtle text-danger rounded-pill">In 18 Days</span>
                  </div>
                  <div class="p-3 rounded-3 bg-soft-card d-flex justify-content-between align-items-center">
                    <div>
                      <div class="fw-bold small">WD-201 · Web Design &amp; Bootstrap</div>
                      <div class="text-secondary" style="font-size: 0.78rem;">Project Submission &amp; Viva</div>
                    </div>
                    <span class="badge bg-primary-subtle text-primary rounded-pill">In 22 Days</span>
                  </div>
                  <div class="p-3 rounded-3 bg-soft-card d-flex justify-content-between align-items-center">
                    <div>
                      <div class="fw-bold small">MA-102 · Engineering Mathematics</div>
                      <div class="text-secondary" style="font-size: 0.78rem;">Differential Equations</div>
                    </div>
                    <span class="badge bg-secondary-subtle text-secondary rounded-pill">In 25 Days</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- ========== 2. SYLLABUS TRACKER ========== -->
        <section id="syllabus" class="mb-5">
          <div class="d-flex flex-wrap justify-content-between align-items-center mb-3 gap-2">
            <div>
              <h2 class="h4 fw-bold mb-0">Syllabus Tracker</h2>
              <p class="text-secondary small mb-0">Track chapter-by-chapter completion across your subjects.</p>
            </div>
          </div>

          <div class="row g-3">
            <div class="col-lg-6">
              <div class="card border-0 shadow-sm rounded-4 p-4 bg-white h-100">
                <div class="d-flex justify-content-between align-items-center mb-2">
                  <h3 class="h6 fw-bold mb-0">CS-105 · Problem Solving Using C</h3>
                  <span class="badge bg-primary rounded-pill">75%</span>
                </div>
                <div class="progress mb-3" style="height: 8px;">
                  <div class="progress-bar bg-primary" style="width: 75%;"></div>
                </div>
                <ul class="list-group list-group-flush">
                  <li class="list-group-item px-0">
                    <input class="form-check-input me-2 chapter-check" type="checkbox" id="c1" checked />
                    <label class="form-check-label chapter-label" for="c1">Unit 1: Flowcharts, Algorithms &amp; Data Types</label>
                  </li>
                  <li class="list-group-item px-0">
                    <input class="form-check-input me-2 chapter-check" type="checkbox" id="c2" checked />
                    <label class="form-check-label chapter-label" for="c2">Unit 2: Control Flow, Loops &amp; Functions</label>
                  </li>
                  <li class="list-group-item px-0">
                    <input class="form-check-input me-2 chapter-check" type="checkbox" id="c3" checked />
                    <label class="form-check-label chapter-label" for="c3">Unit 3: Arrays, Strings &amp; Pointers</label>
                  </li>
                  <li class="list-group-item px-0 border-bottom-0">
                    <input class="form-check-input me-2 chapter-check" type="checkbox" id="c4" />
                    <label class="form-check-label chapter-label" for="c4">Unit 4: Structures, Unions &amp; File I/O</label>
                  </li>
                </ul>
              </div>
            </div>

            <div class="col-lg-6">
              <div class="card border-0 shadow-sm rounded-4 p-4 bg-white h-100">
                <div class="d-flex justify-content-between align-items-center mb-2">
                  <h3 class="h6 fw-bold mb-0">WD-201 · Web Design &amp; Bootstrap</h3>
                  <span class="badge bg-success rounded-pill">50%</span>
                </div>
                <div class="progress mb-3" style="height: 8px;">
                  <div class="progress-bar bg-success" style="width: 50%;"></div>
                </div>
                <ul class="list-group list-group-flush">
                  <li class="list-group-item px-0">
                    <input class="form-check-input me-2 chapter-check" type="checkbox" id="w1" checked />
                    <label class="form-check-label chapter-label" for="w1">Unit 1: Semantic HTML5 &amp; Accessibility</label>
                  </li>
                  <li class="list-group-item px-0">
                    <input class="form-check-input me-2 chapter-check" type="checkbox" id="w2" checked />
                    <label class="form-check-label chapter-label" for="w2">Unit 2: CSS3 Flexbox, Grid &amp; Transitions</label>
                  </li>
                  <li class="list-group-item px-0">
                    <input class="form-check-input me-2 chapter-check" type="checkbox" id="w3" />
                    <label class="form-check-label chapter-label" for="w3">Unit 3: Bootstrap v5.3 Components &amp; Utilities</label>
                  </li>
                  <li class="list-group-item px-0 border-bottom-0">
                    <input class="form-check-input me-2 chapter-check" type="checkbox" id="w4" />
                    <label class="form-check-label chapter-label" for="w4">Unit 4: Responsive Multi-Page Deployment</label>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </section>

        <!-- ========== 3. PEER NOTES HUB ========== -->
        <section id="notes" class="mb-5">
          <div class="row g-4 align-items-start">
            <!-- Upload Card -->
            <div class="col-lg-4">
              <div class="card border-0 shadow-sm rounded-4 p-4 bg-white">
                <h2 class="h5 fw-bold mb-3">Share Study Notes</h2>
                <form action="#" method="post">
                  <div class="mb-3">
                    <label for="subjectCode" class="form-label small fw-semibold">Subject Code</label>
                    <input type="text" class="form-control form-control-sm" id="subjectCode" placeholder="e.g., CS-105" required />
                  </div>
                  <div class="mb-3">
                    <label for="noteTitle" class="form-label small fw-semibold">Note Title</label>
                    <input type="text" class="form-control form-control-sm" id="noteTitle" placeholder="e.g., Unit 3 Pointers Summary" required />
                  </div>
                  <div class="mb-3">
                    <label for="noteFile" class="form-label small fw-semibold">Attachment (PDF / Image)</label>
                    <input class="form-control form-control-sm" type="file" id="noteFile" accept=".pdf,.png,.jpg" />
                  </div>
                  <button type="submit" class="btn btn-primary btn-sm w-100 rounded-pill py-2">
                    <i class="bi bi-cloud-arrow-up me-1"></i>Upload to Hub
                  </button>
                </form>
              </div>
            </div>

            <!-- Notes Grid -->
            <div class="col-lg-8">
              <div class="d-flex justify-content-between align-items-center mb-3">
                <h2 class="h4 fw-bold mb-0">Peer Notes Hub</h2>
                <span class="small text-secondary">Sorted by recent uploads</span>
              </div>

              <div class="row g-3">
                <div class="col-md-6">
                  <div class="card border-0 shadow-sm rounded-4 p-3 bg-white h-100">
                    <div class="d-flex justify-content-between align-items-center mb-2">
                      <span class="badge bg-primary-subtle text-primary">CS-105</span>
                      <span class="small text-secondary"><i class="bi bi-file-earmark-pdf text-danger me-1"></i>2.4 MB</span>
                    </div>
                    <h3 class="h6 fw-bold mb-1">Pointers &amp; Dynamic Memory Notes</h3>
                    <p class="small text-secondary mb-3">Handwritten notes with pointer arithmetic examples.</p>
                    <div class="d-flex justify-content-between align-items-center mt-auto">
                      <span class="small text-secondary">By Aarav M.</span>
                      <a href="#" class="btn btn-sm btn-outline-primary rounded-pill">
                        <i class="bi bi-download me-1"></i>Download
                      </a>
                    </div>
                  </div>
                </div>

                <div class="col-md-6">
                  <div class="card border-0 shadow-sm rounded-4 p-3 bg-white h-100">
                    <div class="d-flex justify-content-between align-items-center mb-2">
                      <span class="badge bg-success-subtle text-success">WD-201</span>
                      <span class="small text-secondary"><i class="bi bi-file-earmark-pdf text-danger me-1"></i>1.8 MB</span>
                    </div>
                    <h3 class="h6 fw-bold mb-1">Bootstrap 5 Grid &amp; Flex Cheat Sheet</h3>
                    <p class="small text-secondary mb-3">Breakpoints, spacing utilities, and card components.</p>
                    <div class="d-flex justify-content-between align-items-center mt-auto">
                      <span class="small text-secondary">By Priya K.</span>
                      <a href="#" class="btn btn-sm btn-outline-primary rounded-pill">
                        <i class="bi bi-download me-1"></i>Download
                      </a>
                    </div>
                  </div>
                </div>

                <div class="col-md-6">
                  <div class="card border-0 shadow-sm rounded-4 p-3 bg-white h-100">
                    <div class="d-flex justify-content-between align-items-center mb-2">
                      <span class="badge bg-warning-subtle text-warning-emphasis">MA-102</span>
                      <span class="small text-secondary"><i class="bi bi-file-earmark-pdf text-danger me-1"></i>3.1 MB</span>
                    </div>
                    <h3 class="h6 fw-bold mb-1">Laplace &amp; Fourier Formula Bank</h3>
                    <p class="small text-secondary mb-3">5-page quick revision sheet for end-semester exams.</p>
                    <div class="d-flex justify-content-between align-items-center mt-auto">
                      <span class="small text-secondary">By Rohan S.</span>
                      <a href="#" class="btn btn-sm btn-outline-primary rounded-pill">
                        <i class="bi bi-download me-1"></i>Download
                      </a>
                    </div>
                  </div>
                </div>

                <div class="col-md-6">
                  <div class="card border-0 shadow-sm rounded-4 p-3 bg-white h-100">
                    <div class="d-flex justify-content-between align-items-center mb-2">
                      <span class="badge bg-info-subtle text-info-emphasis">EC-104</span>
                      <span class="small text-secondary"><i class="bi bi-file-earmark-pdf text-danger me-1"></i>1.2 MB</span>
                    </div>
                    <h3 class="h6 fw-bold mb-1">K-Map &amp; Flip-Flops Viva Guide</h3>
                    <p class="small text-secondary mb-3">Truth tables, timing diagrams, and solved questions.</p>
                    <div class="d-flex justify-content-between align-items-center mt-auto">
                      <span class="small text-secondary">By Neha V.</span>
                      <a href="#" class="btn btn-sm btn-outline-primary rounded-pill">
                        <i class="bi bi-download me-1"></i>Download
                      </a>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- ========== 4. FLASHCARDS & FOCUS TIMER ========== -->
        <section id="flashcards" class="mb-4">
          <div class="row g-4">
            <!-- Pure CSS 3D Flip Flashcards -->
            <div class="col-lg-8">
              <div class="d-flex justify-content-between align-items-center mb-3">
                <div>
                  <h2 class="h4 fw-bold mb-0">Active Recall Flashcards</h2>
                  <p class="text-secondary small mb-0">Click any card to flip between question and answer.</p>
                </div>
              </div>

              <div class="row g-3">
                <div class="col-md-6">
                  <input type="checkbox" id="fc1" class="flip-checkbox d-none" />
                  <label for="fc1" class="flip-card d-block">
                    <div class="flip-card-inner rounded-4 shadow-sm">
                      <div class="flip-card-front p-4 d-flex flex-column justify-content-center align-items-center text-center bg-white rounded-4 border">
                        <span class="badge bg-primary-subtle text-primary mb-2">CS-105 · Question</span>
                        <h3 class="h6 fw-bold mb-2">What does <code>malloc()</code> return on failure?</h3>
                        <span class="small text-secondary"><i class="bi bi-arrow-repeat me-1"></i>Tap to flip</span>
                      </div>
                      <div class="flip-card-back p-4 d-flex flex-column justify-content-center align-items-center text-center bg-primary text-white rounded-4">
                        <span class="badge bg-white text-primary mb-2">Answer</span>
                        <p class="small mb-0 fw-medium">It returns a <code>NULL</code> pointer when the system cannot allocate the requested memory block.</p>
                      </div>
                    </div>
                  </label>
                </div>

                <div class="col-md-6">
                  <input type="checkbox" id="fc2" class="flip-checkbox d-none" />
                  <label for="fc2" class="flip-card d-block">
                    <div class="flip-card-inner rounded-4 shadow-sm">
                      <div class="flip-card-front p-4 d-flex flex-column justify-content-center align-items-center text-center bg-white rounded-4 border">
                        <span class="badge bg-success-subtle text-success mb-2">WD-201 · Question</span>
                        <h3 class="h6 fw-bold mb-2">How many columns are in Bootstrap's grid?</h3>
                        <span class="small text-secondary"><i class="bi bi-arrow-repeat me-1"></i>Tap to flip</span>
                      </div>
                      <div class="flip-card-back p-4 d-flex flex-column justify-content-center align-items-center text-center bg-primary text-white rounded-4">
                        <span class="badge bg-white text-primary mb-2">Answer</span>
                        <p class="small mb-0 fw-medium">12 responsive columns powered by CSS Flexbox across 6 breakpoints (xs to xxl).</p>
                      </div>
                    </div>
                  </label>
                </div>

                <div class="col-md-6">
                  <input type="checkbox" id="fc3" class="flip-checkbox d-none" />
                  <label for="fc3" class="flip-card d-block">
                    <div class="flip-card-inner rounded-4 shadow-sm">
                      <div class="flip-card-front p-4 d-flex flex-column justify-content-center align-items-center text-center bg-white rounded-4 border">
                        <span class="badge bg-warning-subtle text-warning-emphasis mb-2">MA-102 · Question</span>
                        <h3 class="h6 fw-bold mb-2">What is the Laplace Transform of <code>1</code>?</h3>
                        <span class="small text-secondary"><i class="bi bi-arrow-repeat me-1"></i>Tap to flip</span>
                      </div>
                      <div class="flip-card-back p-4 d-flex flex-column justify-content-center align-items-center text-center bg-primary text-white rounded-4">
                        <span class="badge bg-white text-primary mb-2">Answer</span>
                        <p class="small mb-0 fw-medium"><code>L{1} = 1 / s</code> for all <code>s &gt; 0</code>.</p>
                      </div>
                    </div>
                  </label>
                </div>

                <div class="col-md-6">
                  <input type="checkbox" id="fc4" class="flip-checkbox d-none" />
                  <label for="fc4" class="flip-card d-block">
                    <div class="flip-card-inner rounded-4 shadow-sm">
                      <div class="flip-card-front p-4 d-flex flex-column justify-content-center align-items-center text-center bg-white rounded-4 border">
                        <span class="badge bg-info-subtle text-info-emphasis mb-2">EC-104 · Question</span>
                        <h3 class="h6 fw-bold mb-2">Which gates are called Universal Gates?</h3>
                        <span class="small text-secondary"><i class="bi bi-arrow-repeat me-1"></i>Tap to flip</span>
                      </div>
                      <div class="flip-card-back p-4 d-flex flex-column justify-content-center align-items-center text-center bg-primary text-white rounded-4">
                        <span class="badge bg-white text-primary mb-2">Answer</span>
                        <p class="small mb-0 fw-medium"><strong>NAND</strong> and <strong>NOR</strong> gates, because any Boolean function can be built using only them.</p>
                      </div>
                    </div>
                  </label>
                </div>
              </div>
            </div>

            <!-- Focus Timer Studio -->
            <div id="timer" class="col-lg-4">
              <div class="card border-0 shadow-sm rounded-4 p-4 bg-dark text-white h-100 text-center d-flex flex-column justify-content-between">
                <div>
                  <span class="text-uppercase small fw-bold text-info">Pomodoro Studio</span>
                  <h2 class="h5 fw-bold mb-3">Focus Timer</h2>

                  <div class="btn-group mb-4 w-100" role="group" aria-label="Timer modes">
                    <input type="radio" class="btn-check" name="timerMode" id="modeFocus" checked />
                    <label class="btn btn-outline-light btn-sm" for="modeFocus">25m Focus</label>

                    <input type="radio" class="btn-check" name="timerMode" id="modeShort" />
                    <label class="btn btn-outline-light btn-sm" for="modeShort">5m Break</label>

                    <input type="radio" class="btn-check" name="timerMode" id="modeLong" />
                    <label class="btn btn-outline-light btn-sm" for="modeLong">15m Rest</label>
                  </div>
                </div>

                <div class="timer-circle mx-auto my-2 d-flex flex-column align-items-center justify-content-center rounded-circle border border-4 border-primary">
                  <div class="display-5 fw-bold">25:00</div>
                  <div class="small text-secondary">Session #4</div>
                </div>

                <div class="d-flex justify-content-center gap-2 mt-4">
                  <button type="button" class="btn btn-primary rounded-pill px-4">
                    <i class="bi bi-play-fill me-1"></i>Start
                  </button>
                  <button type="button" class="btn btn-outline-light rounded-pill px-3" aria-label="Reset timer">
                    <i class="bi bi-arrow-clockwise"></i>
                  </button>
                </div>
              </div>
            </div>
          </div>
        </section>

      </main>
    </div>
  </div>

</body>
</html>
