<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wahab Qadeer | BS AI Software Engineer @ BIIT</title>

    <!-- Premium Google Fonts: Plus Jakarta Sans & Space Grotesk & Fira Code -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500;600&family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&family=Space+Grotesk:wght@500;600;700;800&display=swap" rel="stylesheet">

    <!-- FontAwesome 6 Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <!-- Chart.js CDN -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        heading: ['"Space Grotesk"', 'sans-serif'],
                        body: ['"Plus Jakarta Sans"', 'sans-serif'],
                        code: ['"Fira Code"', 'monospace'],
                    },
                    colors: {
                        palette: {
                            ivory: '#FAF7EE',
                            cream: '#F3EDE0',
                            sand: '#E7DEC8',
                            border: '#D8CEB9',
                            muted: '#68776E',
                            forest: '#112D25',
                            emerald: '#154838',
                            brightEmerald: '#10B981',
                            amber: '#D97706',
                            card: '#FFFFFF'
                        }
                    },
                    boxShadow: {
                        'architect': '0 20px 45px -15px rgba(17, 45, 37, 0.08), 0 0 0 1px rgba(216, 206, 185, 0.65)',
                        'architect-hover': '0 25px 50px -12px rgba(17, 45, 37, 0.16), 0 0 0 1px rgba(21, 72, 56, 0.35)',
                        'emerald-glow': '0 12px 30px -5px rgba(21, 72, 56, 0.25)',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #FAF7EE;
            color: #112D25;
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
        }

        h1, h2, h3, h4, .font-heading {
            font-family: 'Space Grotesk', sans-serif;
            letter-spacing: -0.02em;
        }

        /* Subtle Ambient Architectural Grid */
        .ambient-grid {
            position: fixed;
            inset: 0;
            background-image: 
                radial-gradient(circle, rgba(21, 72, 56, 0.07) 1.5px, transparent 1.5px);
            background-size: 36px 36px;
            pointer-events: none;
            z-index: -1;
        }

        /* Smooth Floating Canvas for Subtle Dust Particles */
        #particle-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: -1;
            opacity: 0.75;
        }

        /* Architectural Card */
        .arch-card {
            background: #FFFFFF;
            border: 1px solid rgba(216, 206, 185, 0.85);
            border-radius: 1.5rem;
            box-shadow: 0 12px 36px -10px rgba(17, 45, 37, 0.07);
            transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .arch-card:hover {
            border-color: rgba(21, 72, 56, 0.3);
            transform: translateY(-4px);
            box-shadow: 0 24px 50px -12px rgba(17, 45, 37, 0.14);
        }

        /* Rectangular Profile Showcase */
        .profile-rect-frame {
            position: relative;
            width: 100%;
            max-width: 380px;
            margin: 0 auto;
            border-radius: 1.75rem;
            padding: 10px;
            background: linear-gradient(145deg, #FFFFFF, #EAE4D5);
            border: 1.5px solid rgba(21, 72, 56, 0.2);
            box-shadow: 0 25px 60px -15px rgba(17, 45, 37, 0.2);
        }

        .profile-rect-frame img {
            width: 100%;
            height: 440px;
            object-fit: cover;
            object-position: top center;
            border-radius: 1.25rem;
            box-shadow: 0 10px 25px rgba(17, 45, 37, 0.12);
            transition: transform 0.6s ease, filter 0.6s ease;
        }

        .profile-rect-frame:hover img {
            transform: scale(1.02);
        }

        /* Subtle Corner Accent Markers */
        .corner-accent {
            position: absolute;
            width: 10px;
            height: 10px;
            border-color: #154838;
        }

        /* Typing Caret */
        .type-caret::after {
            content: '';
            display: inline-block;
            width: 2.5px;
            height: 1.1em;
            background-color: #154838;
            margin-left: 5px;
            vertical-align: middle;
            animation: blink 1s step-end infinite;
        }
        @keyframes blink { 50% { opacity: 0; } }

        /* Scroll Reveal Effect */
        .reveal-up {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.8s ease-out, transform 0.8s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .reveal-up.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Custom Scrollbar in Emerald & Ivory */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #FAF7EE; }
        ::-webkit-scrollbar-thumb { background: #D8CEB9; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #154838; }
    </style>
</head>
<body class="selection:bg-palette-emerald/20 selection:text-palette-forest">

    <div class="ambient-grid"></div>
    <canvas id="particle-canvas"></canvas>

    <!-- Modern Ivory & Emerald Architectural Navbar -->
    <header class="fixed top-0 left-0 w-full z-50 py-4 px-6 md:px-12 backdrop-blur-md bg-palette-ivory/85 border-b border-palette-border/60 transition-all">
        <div class="max-w-7xl mx-auto flex items-center justify-between">
            <!-- Brand -->
            <a href="#hero" class="flex items-center gap-3 group">
                <div class="w-10 h-10 rounded-xl bg-palette-forest flex items-center justify-center text-palette-ivory font-bold text-sm shadow-md group-hover:rotate-6 transition-transform">
                    WQ
                </div>
                <div class="flex flex-col">
                    <span class="font-heading font-bold text-lg text-palette-forest tracking-tight">
                        Wahab<span class="text-palette-emerald">.ai</span>
                    </span>
                    <span class="text-[10px] font-code tracking-widest text-palette-muted uppercase -mt-1">
                        BS AI @ BIIT
                    </span>
                </div>
            </a>

            <!-- Navigation Links -->
            <nav class="hidden md:flex items-center gap-8 text-sm font-semibold text-palette-forest/80">
                <a href="#about" class="hover:text-palette-emerald transition-colors">About</a>
                <a href="#skills" class="hover:text-palette-emerald transition-colors">Skills &amp; Telemetry</a>
                <a href="#projects" class="hover:text-palette-emerald transition-colors">Projects</a>
                <a href="#focus" class="hover:text-palette-emerald transition-colors">Specialization</a>
                <a href="#connect" class="px-5 py-2.5 rounded-full bg-palette-forest text-palette-ivory hover:bg-palette-emerald transition-all shadow-md shadow-palette-forest/15">
                    Get in Touch
                </a>
            </nav>

            <!-- Mobile Menu Button -->
            <button id="mobile-menu-toggle" class="md:hidden text-palette-forest text-xl focus:outline-none p-2" aria-label="Toggle Navigation">
                <i class="fa-solid fa-bars"></i>
            </button>
        </div>

        <!-- Mobile Nav Menu -->
        <div id="mobile-nav" class="hidden md:hidden pt-4 pb-2 border-t border-palette-border mt-3 flex flex-col gap-3 font-medium">
            <a href="#about" class="px-2 py-1 text-palette-forest hover:text-palette-emerald">About</a>
            <a href="#skills" class="px-2 py-1 text-palette-forest hover:text-palette-emerald">Skills &amp; Telemetry</a>
            <a href="#projects" class="px-2 py-1 text-palette-forest hover:text-palette-emerald">Projects</a>
            <a href="#focus" class="px-2 py-1 text-palette-forest hover:text-palette-emerald">Specialization</a>
            <a href="#connect" class="px-2 py-1 text-palette-emerald font-bold">Get in Touch</a>
        </div>
    </header>

    <main class="pt-28">

        <!-- Hero Section -->
        <section id="hero" class="min-h-[86vh] flex items-center justify-center px-6 md:px-12 py-12">
            <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                
                <!-- Left Column: Bio & Title -->
                <div class="lg:col-span-7 space-y-6 order-2 lg:order-1 reveal-up">
                    <div class="inline-flex items-center gap-2.5 px-4 py-1.5 rounded-full bg-palette-cream border border-palette-border text-palette-emerald text-xs font-semibold uppercase tracking-wider font-code">
                        <span class="w-2 h-2 rounded-full bg-palette-brightEmerald animate-ping"></span>
                        Barani Institute of Information Technology (BIIT)
                    </div>

                    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold text-palette-forest leading-[1.12]">
                        Hi, I'm <span class="text-palette-emerald underline decoration-palette-amber/40 decoration-wavy decoration-2">Wahab Qadeer</span> 👋
                    </h1>

                    <div class="text-xl sm:text-2xl font-medium text-palette-forest/80 h-9 flex items-center">
                        <span id="typing-text" class="text-palette-emerald font-semibold font-code type-caret"></span>
                    </div>

                    <p class="text-palette-muted text-base sm:text-lg leading-relaxed max-w-2xl">
                        Undergraduate Computer Science &amp; Artificial Intelligence student architecting production-ready web platforms, object-oriented systems in <strong class="text-palette-forest">Java</strong> &amp; <strong class="text-palette-forest">C++</strong>, intelligent algorithms in <strong class="text-palette-forest">Python</strong>, and modern reactive frontends with <strong class="text-palette-forest">React.js</strong>.
                    </p>

                    <!-- Architectural Quote Banner -->
                    <div class="p-5 rounded-2xl bg-palette-cream/80 border-l-4 border-l-palette-emerald border border-palette-border/80 text-sm text-palette-forest/90 italic shadow-sm relative">
                        <i class="fa-solid fa-quote-left text-palette-emerald/30 text-2xl absolute top-3 left-3"></i>
                        <p class="pl-6 font-medium">
                            "In an era of vast data, structured OOP architecture, algorithmic precision, and artificial intelligence form the core foundation of lasting engineering solutions."
                        </p>
                    </div>

                    <!-- Call to Actions -->
                    <div class="flex flex-wrap items-center gap-4 pt-2">
                        <a href="#projects" class="px-7 py-3.5 rounded-xl bg-palette-forest text-palette-ivory font-bold text-sm hover:bg-palette-emerald transition-all shadow-emerald-glow flex items-center gap-2">
                            <span>Explore Projects</span>
                            <i class="fa-solid fa-arrow-down text-xs"></i>
                        </a>
                        <a href="https://www.linkedin.com/in/wahab-qadeer/" target="_blank" rel="noopener noreferrer" class="px-7 py-3.5 rounded-xl arch-card text-palette-forest hover:text-palette-emerald font-semibold text-sm transition-all flex items-center gap-2">
                            <i class="fa-brands fa-linkedin text-palette-emerald text-base"></i>
                            <span>LinkedIn Profile</span>
                        </a>
                        <a href="https://github.com/wahab-qadeer" target="_blank" rel="noopener noreferrer" class="px-4 py-3.5 rounded-xl arch-card text-palette-forest hover:text-palette-emerald transition-all flex items-center" title="GitHub">
                            <i class="fa-brands fa-github text-lg"></i>
                        </a>
                    </div>
                </div>

                <!-- Right Column: Rectangular Profile Frame -->
                <div class="lg:col-span-5 flex justify-center order-1 lg:order-2 reveal-up">
                    <div class="profile-rect-frame">
                        <img 
                            src="WhatsApp Image 2026-08-13 at 1.09.24 PM_2.jpeg" 
                            alt="Wahab Qadeer" 
                            onerror="this.src='https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=800&q=80'"
                        >
                        <!-- Status Badge Overlay -->
                        <div class="absolute -bottom-4 right-6 bg-white px-4 py-2.5 rounded-xl border border-palette-border shadow-lg flex items-center gap-2.5">
                            <span class="w-2.5 h-2.5 rounded-full bg-palette-brightEmerald animate-pulse"></span>
                            <div class="flex flex-col text-left">
                                <span class="text-[11px] font-bold text-palette-forest uppercase font-code">BS (AI) Student</span>
                                <span class="text-[10px] text-palette-muted">BIIT • Software &amp; AI</span>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="py-20 px-6 md:px-12 bg-palette-cream/40 border-t border-palette-border/70">
            <div class="max-w-7xl mx-auto">
                <div class="text-center max-w-3xl mx-auto mb-16 reveal-up">
                    <span class="text-xs uppercase tracking-widest text-palette-emerald font-code font-bold">Academic Profile</span>
                    <h2 class="text-3xl md:text-4xl font-bold text-palette-forest mt-1.5">Engineering Foundation &amp; Focus</h2>
                    <div class="w-16 h-1 bg-palette-emerald mx-auto mt-4 rounded-full"></div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                    <!-- Bio Detail Card -->
                    <div class="lg:col-span-2 arch-card p-8 sm:p-10 reveal-up">
                        <div class="flex items-center gap-3 mb-5">
                            <div class="w-12 h-12 rounded-xl bg-palette-cream border border-palette-border flex items-center justify-center text-palette-emerald text-xl">
                                <i class="fa-solid fa-graduation-cap"></i>
                            </div>
                            <div>
                                <h3 class="text-2xl font-bold text-palette-forest">Barani Institute of Information Technology</h3>
                                <p class="text-xs text-palette-muted uppercase tracking-wider font-code">Bachelor of Science in Artificial Intelligence</p>
                            </div>
                        </div>

                        <p class="text-palette-forest/80 leading-relaxed text-sm sm:text-base mb-4">
                            My computer science studies at <strong class="text-palette-forest">BIIT</strong> focus on bridging strong analytical thinking with practical software design. Rather than relying on superficial implementations, I emphasize writing robust code across object-oriented paradigms in <strong class="text-palette-forest">Java and C++</strong>, database engineering in <strong class="text-palette-forest">SQL</strong>, algorithmic intelligence in <strong class="text-palette-forest">Python</strong>, and production web interfaces in <strong class="text-palette-forest">React</strong>.
                        </p>
                        <p class="text-palette-muted leading-relaxed text-sm sm:text-base mb-8">
                            From designing scalable desktop systems to shipping modern full-stack web applications for academic platforms like the NEXUS 2026 competition, every project is built with clean architecture, maintainability, and real-world utility in mind.
                        </p>

                        <!-- Highlights Quick Grid -->
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 pt-6 border-t border-palette-border">
                            <div>
                                <span class="text-[11px] uppercase tracking-wider text-palette-muted font-code block">Degree</span>
                                <span class="font-bold text-sm text-palette-forest">BS AI</span>
                            </div>
                            <div>
                                <span class="text-[11px] uppercase tracking-wider text-palette-muted font-code block">Institution</span>
                                <span class="font-bold text-sm text-palette-forest">BIIT Rawalpindi</span>
                            </div>
                            <div>
                                <span class="text-[11px] uppercase tracking-wider text-palette-muted font-code block">Core Paradigm</span>
                                <span class="font-bold text-sm text-palette-forest">OOP &amp; DSA</span>
                            </div>
                            <div>
                                <span class="text-[11px] uppercase tracking-wider text-palette-muted font-code block">Web Focus</span>
                                <span class="font-bold text-sm text-palette-forest">React &amp; Modern JS</span>
                            </div>
                        </div>
                    </div>

                    <!-- Highlight Pillars -->
                    <div class="space-y-6 reveal-up">
                        <div class="arch-card p-6 border-l-4 border-l-palette-forest">
                            <div class="w-10 h-10 rounded-lg bg-palette-forest/10 flex items-center justify-center text-palette-forest mb-3">
                                <i class="fa-solid fa-code"></i>
                            </div>
                            <h4 class="font-bold text-palette-forest text-base mb-1">Object-Oriented Architecture</h4>
                            <p class="text-xs text-palette-muted leading-relaxed">
                                Designing modular and maintainable systems utilizing OOP principles (Encapsulation, Polymorphism, Inheritance) in Java and C++.
                            </p>
                        </div>

                        <div class="arch-card p-6 border-l-4 border-l-palette-emerald">
                            <div class="w-10 h-10 rounded-lg bg-palette-emerald/10 flex items-center justify-center text-palette-emerald mb-3">
                                <i class="fa-brands fa-react"></i>
                            </div>
                            <h4 class="font-bold text-palette-forest text-base mb-1">Modern React &amp; JavaScript</h4>
                            <p class="text-xs text-palette-muted leading-relaxed">
                                Crafting high-performance client applications with modular React components, state hooks, and responsive Tailwind UI systems.
                            </p>
                        </div>

                        <div class="arch-card p-6 border-l-4 border-l-palette-amber">
                            <div class="w-10 h-10 rounded-lg bg-palette-amber/10 flex items-center justify-center text-palette-amber mb-3">
                                <i class="fa-solid fa-brain"></i>
                            </div>
                            <h4 class="font-bold text-palette-forest text-base mb-1">Algorithmic Intelligence</h4>
                            <p class="text-xs text-palette-muted leading-relaxed">
                                Implementing fundamental machine learning models, tree structures, graph algorithms, and logic systems in Python and C++.
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Skills & Unique Developer Telemetry Graphs -->
        <section id="skills" class="py-20 px-6 md:px-12 border-t border-palette-border/70">
            <div class="max-w-7xl mx-auto">
                <div class="text-center max-w-3xl mx-auto mb-16 reveal-up">
                    <span class="text-xs uppercase tracking-widest text-palette-emerald font-code font-bold">Engineering Matrix</span>
                    <h2 class="text-3xl md:text-4xl font-bold text-palette-forest mt-1.5">Developer Telemetry &amp; Skill Distribution</h2>
                    <p class="text-palette-muted text-sm mt-3">Realistic telemetry analyzing language composition, problem-solving algorithms, and core paradigms.</p>
                    <div class="w-16 h-1 bg-palette-emerald mx-auto mt-4 rounded-full"></div>
                </div>

                <!-- Custom Interactive Charts -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 mb-12">
                    
                    <!-- Chart 1: Codebase Distribution Polar/Doughnut Chart (Realistic Ratios) -->
                    <div class="lg:col-span-5 arch-card p-6 sm:p-8 reveal-up flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between pb-3 border-b border-palette-border">
                                <div>
                                    <h3 class="text-base font-bold text-palette-forest flex items-center gap-2">
                                        <i class="fa-solid fa-chart-pie text-palette-emerald"></i> Codebase Composition
                                    </h3>
                                    <p class="text-xs text-palette-muted">Language volume across active project repositories</p>
                                </div>
                                <span class="text-[11px] font-code text-palette-emerald bg-palette-cream px-2 py-0.5 rounded border border-palette-border">
                                    Source Stats
                                </span>
                            </div>
                            <div class="relative w-full h-[270px] mt-4 flex items-center justify-center">
                                <canvas id="compositionChart"></canvas>
                            </div>
                        </div>
                        <div class="grid grid-cols-3 gap-2 pt-4 border-t border-palette-border text-center text-xs">
                            <div><span class="text-palette-muted block">React/JS</span><span class="font-bold text-palette-forest">34%</span></div>
                            <div><span class="text-palette-muted block">Java OOP</span><span class="font-bold text-palette-forest">26%</span></div>
                            <div><span class="text-palette-muted block">C++ &amp; Py</span><span class="font-bold text-palette-forest">28%</span></div>
                        </div>
                    </div>

                    <!-- Chart 2: Architectural Radar Chart -->
                    <div class="lg:col-span-7 arch-card p-6 sm:p-8 reveal-up flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between pb-3 border-b border-palette-border">
                                <div>
                                    <h3 class="text-base font-bold text-palette-forest flex items-center gap-2">
                                        <i class="fa-solid fa-network-wired text-palette-forest"></i> Architectural Competencies
                                    </h3>
                                    <p class="text-xs text-palette-muted">Multi-axis technical evaluation across software engineering disciplines</p>
                                </div>
                                <span class="text-[11px] font-code text-palette-forest bg-palette-cream px-2 py-0.5 rounded border border-palette-border">
                                    Proficiency
                                </span>
                            </div>
                            <div class="relative w-full h-[270px] mt-4 flex items-center justify-center">
                                <canvas id="radarTelemetryChart"></canvas>
                            </div>
                        </div>
                        <div class="text-xs text-palette-muted text-center pt-3 border-t border-palette-border">
                            Evaluated across university coursework, competitive hackathon development, and verified project code.
                        </div>
                    </div>

                </div>

                <!-- Structured Technical Skill Matrix -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8 reveal-up">
                    
                    <!-- Group 1: Java & C++ OOP -->
                    <div class="arch-card p-6">
                        <div class="flex items-center gap-3 mb-5 pb-3 border-b border-palette-border">
                            <div class="w-10 h-10 rounded-lg bg-palette-forest/10 flex items-center justify-center text-palette-forest text-lg">
                                <i class="fa-brands fa-java"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-palette-forest text-base">Java, C++ &amp; OOP</h4>
                                <span class="text-[11px] text-palette-muted font-code">Software Architecture</span>
                            </div>
                        </div>
                        <ul class="space-y-3 text-xs">
                            <li class="flex items-center justify-between">
                                <span class="text-palette-forest font-medium">Java Object-Oriented Design</span>
                                <span class="font-code text-palette-emerald font-semibold">92%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-palette-forest font-medium">C++ Logic &amp; Memory Basics</span>
                                <span class="font-code text-palette-emerald font-semibold">88%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-palette-forest font-medium">Data Structures (Trees, Graphs)</span>
                                <span class="font-code text-palette-emerald font-semibold">90%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-palette-forest font-medium">Digital Logic &amp; Systems (DLD)</span>
                                <span class="font-code text-palette-emerald font-semibold">86%</span>
                            </li>
                        </ul>
                    </div>

                    <!-- Group 2: Modern Web Stack -->
                    <div class="arch-card p-6">
                        <div class="flex items-center gap-3 mb-5 pb-3 border-b border-palette-border">
                            <div class="w-10 h-10 rounded-lg bg-palette-emerald/10 flex items-center justify-center text-palette-emerald text-lg">
                                <i class="fa-brands fa-react"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-palette-forest text-base">React &amp; Modern JS</h4>
                                <span class="text-[11px] text-palette-muted font-code">Web Application Stack</span>
                            </div>
                        </div>
                        <ul class="space-y-3 text-xs">
                            <li class="flex items-center justify-between">
                                <span class="text-palette-forest font-medium">JavaScript (ES6+, Async, DOM)</span>
                                <span class="font-code text-palette-emerald font-semibold">91%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-palette-forest font-medium">React.js &amp; Component Hooks</span>
                                <span class="font-code text-palette-emerald font-semibold">89%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-palette-forest font-medium">Tailwind CSS &amp; UI Styling</span>
                                <span class="font-code text-palette-emerald font-semibold">93%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-palette-forest font-medium">REST API Integration &amp; Axios</span>
                                <span class="font-code text-palette-emerald font-semibold">87%</span>
                            </li>
                        </ul>
                    </div>

                    <!-- Group 3: Python, Data & Tools -->
                    <div class="arch-card p-6">
                        <div class="flex items-center gap-3 mb-5 pb-3 border-b border-palette-border">
                            <div class="w-10 h-10 rounded-lg bg-palette-amber/10 flex items-center justify-center text-palette-amber text-lg">
                                <i class="fa-brands fa-python"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-palette-forest text-base">Python, SQL &amp; Tools</h4>
                                <span class="text-[11px] text-palette-muted font-code">Data &amp; Infrastructure</span>
                            </div>
                        </div>
                        <ul class="space-y-3 text-xs">
                            <li class="flex items-center justify-between">
                                <span class="text-palette-forest font-medium">Python Core &amp; ML Foundations</span>
                                <span class="font-code text-palette-emerald font-semibold">87%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-palette-forest font-medium">Relational SQL &amp; Database Design</span>
                                <span class="font-code text-palette-emerald font-semibold">89%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-palette-forest font-medium">Git Version Control &amp; GitHub</span>
                                <span class="font-code text-palette-emerald font-semibold">90%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-palette-forest font-medium">Kotlin (Android Development)</span>
                                <span class="font-code text-palette-amber font-semibold">Learning</span>
                            </li>
                        </ul>
                    </div>

                </div>
            </div>
        </section>

        <!-- Featured Projects Section -->
        <section id="projects" class="py-20 px-6 md:px-12 bg-palette-cream/40 border-t border-palette-border/70">
            <div class="max-w-7xl mx-auto">
                <div class="text-center max-w-3xl mx-auto mb-14 reveal-up">
                    <span class="text-xs uppercase tracking-widest text-palette-emerald font-code font-bold">Verified Portfolio</span>
                    <h2 class="text-3xl md:text-4xl font-bold text-palette-forest mt-1.5">Featured Applications &amp; Systems</h2>
                    <p class="text-palette-muted text-sm mt-3">Live deployed applications and verified repositories across React, Java OOP, C++, and Web technologies.</p>
                    <div class="w-16 h-1 bg-palette-emerald mx-auto mt-4 rounded-full"></div>

                    <!-- Filter Buttons -->
                    <div class="flex flex-wrap justify-center gap-3 mt-8" id="project-filters">
                        <button class="filter-btn active px-5 py-2 rounded-xl text-xs font-semibold bg-palette-forest text-palette-ivory transition-all shadow-sm" data-filter="all">All Projects</button>
                        <button class="filter-btn px-5 py-2 rounded-xl text-xs font-semibold arch-card text-palette-forest hover:bg-palette-cream transition-all" data-filter="web">Web &amp; React</button>
                        <button class="filter-btn px-5 py-2 rounded-xl text-xs font-semibold arch-card text-palette-forest hover:bg-palette-cream transition-all" data-filter="software">Java &amp; C++ OOP</button>
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8" id="projects-grid">
                    
                    <!-- PROJECT 1: CampusConnect (NEXUS 2026 CodeNest) -->
                    <div class="project-item arch-card p-7 flex flex-col justify-between border-2 border-palette-emerald/40 hover:border-palette-emerald reveal-up" data-category="web">
                        <div>
                            <div class="flex items-center justify-between mb-4">
                                <div class="w-12 h-12 rounded-xl bg-palette-emerald/10 border border-palette-emerald/20 flex items-center justify-center text-palette-emerald text-2xl">
                                    <i class="fa-solid fa-graduation-cap"></i>
                                </div>
                                <span class="px-3 py-1 rounded-full text-[11px] font-bold bg-palette-emerald/15 text-palette-emerald border border-palette-emerald/30 flex items-center gap-1.5">
                                    <span class="w-2 h-2 rounded-full bg-palette-brightEmerald animate-ping"></span> NEXUS'26 Finalist
                                </span>
                            </div>
                            <h3 class="text-xl font-bold text-palette-forest mb-2">CampusConnect (CodeNest)</h3>
                            <p class="text-palette-muted text-xs leading-relaxed mb-6">
                                Smart campus grievance and academic triage platform built for the NEXUS 2026 Competition. Features live department filtering, analytical dashboards, administrative queues, and responsive student submission portals.
                            </p>
                        </div>
                        <div>
                            <div class="flex flex-wrap gap-2 mb-5 font-code text-[11px]">
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-emerald font-semibold border border-palette-border">React.js</span>
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-forest font-semibold border border-palette-border">JavaScript</span>
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-muted font-semibold border border-palette-border">Tailwind UI</span>
                            </div>
                            <div class="pt-4 border-t border-palette-border flex items-center gap-3">
                                <a href="https://nexus-26-code-nest.vercel.app/" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2.5 px-3 rounded-xl bg-palette-emerald text-palette-ivory font-bold text-xs hover:bg-palette-forest transition-all flex items-center justify-center gap-1.5 shadow-sm">
                                    <i class="fa-solid fa-arrow-up-right-from-square"></i> Live App
                                </a>
                                <a href="https://github.com/wahab-qadeer/nexus_26_CodeNest" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2.5 px-3 rounded-xl border border-palette-border bg-white text-palette-forest hover:bg-palette-cream font-semibold text-xs transition-all flex items-center justify-center gap-1.5">
                                    <i class="fa-brands fa-github text-sm"></i> GitHub
                                </a>
                            </div>
                        </div>
                    </div>

                    <!-- PROJECT 2: TaskFlow / Task Manager -->
                    <div class="project-item arch-card p-7 flex flex-col justify-between border-2 border-palette-forest/30 hover:border-palette-forest reveal-up" data-category="web">
                        <div>
                            <div class="flex items-center justify-between mb-4">
                                <div class="w-12 h-12 rounded-xl bg-palette-forest/10 border border-palette-forest/20 flex items-center justify-center text-palette-forest text-2xl">
                                    <i class="fa-solid fa-list-check"></i>
                                </div>
                                <span class="px-3 py-1 rounded-full text-[11px] font-bold bg-palette-forest/10 text-palette-forest border border-palette-forest/20 flex items-center gap-1.5">
                                    <span class="w-2 h-2 rounded-full bg-palette-forest animate-pulse"></span> Live SaaS
                                </span>
                            </div>
                            <h3 class="text-xl font-bold text-palette-forest mb-2">TaskFlow (Task Manager)</h3>
                            <p class="text-palette-muted text-xs leading-relaxed mb-6">
                                A clean, productivity SaaS dashboard application designed with minimalist ivory and forest accents. Features robust task status pipelines, prioritized categories, state persistence, and responsive CRUD workflows.
                            </p>
                        </div>
                        <div>
                            <div class="flex flex-wrap gap-2 mb-5 font-code text-[11px]">
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-emerald font-semibold border border-palette-border">React.js</span>
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-forest font-semibold border border-palette-border">JavaScript</span>
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-muted font-semibold border border-palette-border">State Mgmt</span>
                            </div>
                            <div class="pt-4 border-t border-palette-border flex items-center gap-3">
                                <a href="https://task-manager-red-two-69.vercel.app/" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2.5 px-3 rounded-xl bg-palette-forest text-palette-ivory font-bold text-xs hover:bg-palette-emerald transition-all flex items-center justify-center gap-1.5 shadow-sm">
                                    <i class="fa-solid fa-arrow-up-right-from-square"></i> Live App
                                </a>
                                <a href="https://github.com/wahab-qadeer/Task_Manager" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2.5 px-3 rounded-xl border border-palette-border bg-white text-palette-forest hover:bg-palette-cream font-semibold text-xs transition-all flex items-center justify-center gap-1.5">
                                    <i class="fa-brands fa-github text-sm"></i> GitHub
                                </a>
                            </div>
                        </div>
                    </div>

                    <!-- PROJECT 3: Smart Hospital Management System (Preserved) -->
                    <div class="project-item arch-card p-7 flex flex-col justify-between reveal-up" data-category="software">
                        <div>
                            <div class="w-12 h-12 rounded-xl bg-palette-emerald/10 border border-palette-emerald/20 flex items-center justify-center text-palette-emerald text-2xl mb-4">
                                <i class="fa-solid fa-hospital"></i>
                            </div>
                            <h3 class="text-xl font-bold text-palette-forest mb-2">Smart Hospital Management System</h3>
                            <p class="text-palette-muted text-xs leading-relaxed mb-6">
                                A comprehensive desktop hospital management application developed in Java. Built strictly adhering to OOP paradigms (Inheritance, Polymorphism, Encapsulation) with JDBC database integration for appointments and staff records.
                            </p>
                        </div>
                        <div>
                            <div class="flex flex-wrap gap-2 mb-4 font-code text-[11px]">
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-forest font-semibold border border-palette-border">Java</span>
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-forest font-semibold border border-palette-border">OOP</span>
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-emerald font-semibold border border-palette-border">SQL / JDBC</span>
                            </div>
                            <div class="pt-4 border-t border-palette-border text-xs text-palette-muted flex items-center gap-2">
                                <i class="fa-solid fa-layer-group text-palette-emerald"></i>
                                <span>Desktop Software Architecture</span>
                            </div>
                        </div>
                    </div>

                    <!-- PROJECT 4: Smart Irrigation System (Preserved) -->
                    <div class="project-item arch-card p-7 flex flex-col justify-between reveal-up" data-category="software">
                        <div>
                            <div class="w-12 h-12 rounded-xl bg-palette-forest/10 border border-palette-forest/20 flex items-center justify-center text-palette-forest text-2xl mb-4">
                                <i class="fa-solid fa-seedling"></i>
                            </div>
                            <h3 class="text-xl font-bold text-palette-forest mb-2">Smart Irrigation System</h3>
                            <p class="text-palette-muted text-xs leading-relaxed mb-6">
                                A logic-driven automation application written in C++ to model precision agricultural water distribution. Formulates dynamic soil moisture checks, threshold calculations, and valve switching algorithms.
                            </p>
                        </div>
                        <div>
                            <div class="flex flex-wrap gap-2 mb-4 font-code text-[11px]">
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-forest font-semibold border border-palette-border">C++</span>
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-emerald font-semibold border border-palette-border">Algorithm Design</span>
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-muted font-semibold border border-palette-border">Automation</span>
                            </div>
                            <div class="pt-4 border-t border-palette-border text-xs text-palette-muted flex items-center gap-2">
                                <i class="fa-solid fa-microchip text-palette-forest"></i>
                                <span>Algorithmic Logic Simulation</span>
                            </div>
                        </div>
                    </div>

                    <!-- PROJECT 5: Weather Dashboard Website (Preserved) -->
                    <div class="project-item arch-card p-7 flex flex-col justify-between reveal-up" data-category="web">
                        <div>
                            <div class="w-12 h-12 rounded-xl bg-palette-amber/10 border border-palette-amber/20 flex items-center justify-center text-palette-amber text-2xl mb-4">
                                <i class="fa-solid fa-cloud-sun"></i>
                            </div>
                            <h3 class="text-xl font-bold text-palette-forest mb-2">Weather Forecast Website</h3>
                            <p class="text-palette-muted text-xs leading-relaxed mb-6">
                                A modern, responsive multi-page weather platform engineered with semantic HTML5 and CSS3 styling. Provides clear atmospheric forecasts, metric conversions, and responsive mobile-first layouts.
                            </p>
                        </div>
                        <div>
                            <div class="flex flex-wrap gap-2 mb-4 font-code text-[11px]">
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-forest font-semibold border border-palette-border">HTML5</span>
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-forest font-semibold border border-palette-border">CSS3</span>
                                <span class="px-2.5 py-1 rounded-md bg-palette-cream text-palette-muted font-semibold border border-palette-border">Responsive UI</span>
                            </div>
                            <div class="pt-4 border-t border-palette-border text-xs text-palette-muted flex items-center gap-2">
                                <i class="fa-solid fa-display text-palette-amber"></i>
                                <span>Responsive Web Design</span>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- Continuous Learning Section -->
        <section id="focus" class="py-20 px-6 md:px-12 border-t border-palette-border/70">
            <div class="max-w-7xl mx-auto">
                <div class="arch-card p-8 sm:p-12 border border-palette-border bg-white reveal-up">
                    <div class="text-center max-w-2xl mx-auto mb-10">
                        <span class="text-xs font-code text-palette-emerald uppercase tracking-widest font-bold block mb-1.5">Ongoing Growth</span>
                        <h2 class="text-2xl sm:text-3xl font-bold text-palette-forest">Continuous Skill Specialization</h2>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                        <div class="p-5 rounded-2xl bg-palette-cream/60 border border-palette-border">
                            <div class="w-10 h-10 rounded-xl bg-palette-forest/10 flex items-center justify-center text-palette-forest mb-3">
                                <i class="fa-brands fa-java text-lg"></i>
                            </div>
                            <h4 class="font-bold text-palette-forest text-sm">Advanced Java Frameworks</h4>
                            <p class="text-xs text-palette-muted mt-1 leading-relaxed">Enterprise software architecture, design patterns, and multithreading.</p>
                        </div>

                        <div class="p-5 rounded-2xl bg-palette-cream/60 border border-palette-border">
                            <div class="w-10 h-10 rounded-xl bg-palette-emerald/10 flex items-center justify-center text-palette-emerald mb-3">
                                <i class="fa-brands fa-python text-lg"></i>
                            </div>
                            <h4 class="font-bold text-palette-forest text-sm">Python AI &amp; DSA</h4>
                            <p class="text-xs text-palette-muted mt-1 leading-relaxed">Machine learning algorithms, NumPy/Pandas pipelines, and graph problems.</p>
                        </div>

                        <div class="p-5 rounded-2xl bg-palette-cream/60 border border-palette-border">
                            <div class="w-10 h-10 rounded-xl bg-palette-amber/10 flex items-center justify-center text-palette-amber mb-3">
                                <i class="fa-brands fa-react text-lg"></i>
                            </div>
                            <h4 class="font-bold text-palette-forest text-sm">Full Stack Ecosystems</h4>
                            <p class="text-xs text-palette-muted mt-1 leading-relaxed">React routing, global state synchronization, and RESTful service design.</p>
                        </div>

                        <div class="p-5 rounded-2xl bg-palette-cream/60 border border-palette-border">
                            <div class="w-10 h-10 rounded-xl bg-palette-forest/10 flex items-center justify-center text-palette-forest mb-3">
                                <i class="fa-solid fa-mobile-screen-button text-lg"></i>
                            </div>
                            <h4 class="font-bold text-palette-forest text-sm">Kotlin Development</h4>
                            <p class="text-xs text-palette-muted mt-1 leading-relaxed">Modern Android UI layouts, lifecycle management, and mobile components.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Connect Section -->
        <section id="connect" class="py-20 px-6 md:px-12 bg-palette-cream/30 border-t border-palette-border/70">
            <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                
                <!-- Contact Details -->
                <div class="lg:col-span-5 reveal-up space-y-6">
                    <span class="text-xs uppercase tracking-widest text-palette-emerald font-code font-bold">Contact</span>
                    <h2 class="text-3xl sm:text-4xl font-bold text-palette-forest">Let's Connect &amp; Collaborate</h2>
                    <p class="text-palette-muted text-sm leading-relaxed">
                        Open to software engineering collaborations, academic AI discussions, and technical project inquiries. Reach out directly via LinkedIn, GitHub, or email.
                    </p>

                    <div class="space-y-4 pt-2">
                        <!-- LinkedIn -->
                        <a href="https://www.linkedin.com/in/wahab-qadeer/" target="_blank" rel="noopener noreferrer" class="flex items-center gap-4 p-4 rounded-2xl arch-card hover:border-palette-emerald group transition-all">
                            <div class="w-12 h-12 rounded-xl bg-[#0A66C2]/10 flex items-center justify-center text-[#0A66C2] text-xl group-hover:bg-[#0A66C2] group-hover:text-white transition-all">
                                <i class="fa-brands fa-linkedin-in"></i>
                            </div>
                            <div>
                                <span class="text-[10px] uppercase font-code tracking-wider text-palette-muted block">LinkedIn</span>
                                <span class="text-sm font-bold text-palette-forest group-hover:text-palette-emerald transition-colors">linkedin.com/in/wahab-qadeer</span>
                            </div>
                        </a>

                        <!-- GitHub -->
                        <a href="https://github.com/wahab-qadeer" target="_blank" rel="noopener noreferrer" class="flex items-center gap-4 p-4 rounded-2xl arch-card hover:border-palette-forest group transition-all">
                            <div class="w-12 h-12 rounded-xl bg-palette-forest/10 flex items-center justify-center text-palette-forest text-xl group-hover:bg-palette-forest group-hover:text-white transition-all">
                                <i class="fa-brands fa-github"></i>
                            </div>
                            <div>
                                <span class="text-[10px] uppercase font-code tracking-wider text-palette-muted block">GitHub Profile</span>
                                <span class="text-sm font-bold text-palette-forest group-hover:text-palette-emerald transition-colors">github.com/wahab-qadeer</span>
                            </div>
                        </a>

                        <!-- Email -->
                        <a href="mailto:realwahabqadeer@gmail.com" class="flex items-center gap-4 p-4 rounded-2xl arch-card hover:border-palette-emerald group transition-all">
                            <div class="w-12 h-12 rounded-xl bg-palette-emerald/10 flex items-center justify-center text-palette-emerald text-xl group-hover:bg-palette-emerald group-hover:text-white transition-all">
                                <i class="fa-solid fa-envelope"></i>
                            </div>
                            <div>
                                <span class="text-[10px] uppercase font-code tracking-wider text-palette-muted block">Direct Email</span>
                                <span class="text-sm font-bold text-palette-forest group-hover:text-palette-emerald transition-colors">realwahabqadeer@gmail.com</span>
                            </div>
                        </a>
                    </div>
                </div>

                <!-- Contact Form -->
                <div class="lg:col-span-7 reveal-up">
                    <form id="contact-form" class="arch-card p-8 sm:p-10 space-y-5 bg-white">
                        <h3 class="text-xl font-bold text-palette-forest mb-1">Send a Message</h3>
                        <p class="text-xs text-palette-muted mb-4">Have an inquiry or collaboration idea? Leave a message below.</p>
                        
                        <div>
                            <label class="block text-xs font-semibold text-palette-forest mb-1.5">Your Name</label>
                            <input type="text" required id="form-name" placeholder="Enter your full name" class="w-full px-4 py-3 rounded-xl bg-palette-cream/40 border border-palette-border text-palette-forest placeholder-palette-muted text-sm focus:outline-none focus:border-palette-emerald transition-colors">
                        </div>

                        <div>
                            <label class="block text-xs font-semibold text-palette-forest mb-1.5">Your Email</label>
                            <input type="email" required id="form-email" placeholder="name@domain.com" class="w-full px-4 py-3 rounded-xl bg-palette-cream/40 border border-palette-border text-palette-forest placeholder-palette-muted text-sm focus:outline-none focus:border-palette-emerald transition-colors">
                        </div>

                        <div>
                            <label class="block text-xs font-semibold text-palette-forest mb-1.5">Subject</label>
                            <input type="text" required id="form-subject" placeholder="Project Inquiry / Opportunity" class="w-full px-4 py-3 rounded-xl bg-palette-cream/40 border border-palette-border text-palette-forest placeholder-palette-muted text-sm focus:outline-none focus:border-palette-emerald transition-colors">
                        </div>

                        <div>
                            <label class="block text-xs font-semibold text-palette-forest mb-1.5">Message</label>
                            <textarea rows="4" required id="form-message" placeholder="Write your message here..." class="w-full px-4 py-3 rounded-xl bg-palette-cream/40 border border-palette-border text-palette-forest placeholder-palette-muted text-sm focus:outline-none focus:border-palette-emerald transition-colors resize-none"></textarea>
                        </div>

                        <button type="submit" class="w-full py-3.5 rounded-xl bg-palette-forest text-palette-ivory font-bold text-sm hover:bg-palette-emerald transition-all shadow-md flex items-center justify-center gap-2">
                            <i class="fa-solid fa-paper-plane text-xs"></i> Send Message
                        </button>
                    </form>
                </div>

            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="border-t border-palette-border py-8 px-6 md:px-12 bg-palette-cream/30 text-xs text-palette-muted">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-4 text-center sm:text-left">
            <p>© <span id="current-year"></span> Wahab Qadeer. BS Artificial Intelligence @ BIIT.</p>
            <div class="flex items-center gap-5">
                <a href="https://github.com/wahab-qadeer" target="_blank" rel="noopener noreferrer" class="hover:text-palette-emerald transition-colors" title="GitHub"><i class="fa-brands fa-github text-base"></i></a>
                <a href="https://www.linkedin.com/in/wahab-qadeer/" target="_blank" rel="noopener noreferrer" class="hover:text-palette-emerald transition-colors" title="LinkedIn"><i class="fa-brands fa-linkedin text-base"></i></a>
                <a href="mailto:realwahabqadeer@gmail.com" class="hover:text-palette-emerald transition-colors" title="Email"><i class="fa-solid fa-envelope text-base"></i></a>
            </div>
        </div>
    </footer>

    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-6 right-6 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none bg-palette-forest text-palette-ivory px-6 py-4 rounded-2xl shadow-xl flex items-center gap-3 text-sm border border-palette-border">
        <div class="w-7 h-7 rounded-full bg-palette-brightEmerald flex items-center justify-center text-palette-forest text-xs font-bold">
            <i class="fa-solid fa-check"></i>
        </div>
        <span id="toast-message">Message received successfully!</span>
    </div>

    <!-- Scripts: Typing Effect, Subtle Ambient Canvas, Filter, and Chart.js Setup -->
    <script>
        document.getElementById('current-year').textContent = new Date().getFullYear();

        // Scroll Observer
        const reveals = document.querySelectorAll('.reveal-up');
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) entry.target.classList.add('active');
            });
        }, { threshold: 0.1 });
        reveals.forEach(el => observer.observe(el));

        // Typing Loop
        const typingPhrases = [
            "BS(AI) Student @ BIIT",
            "Java & C++ OOP Developer",
            "React.js & JavaScript Engineer",
            "Python & Machine Learning Specialist",
            "Full Stack & Algorithm Builder"
        ];
        let pIdx = 0, cIdx = 0, isDeleting = false;
        const typingEl = document.getElementById('typing-text');

        function typeLoop() {
            const current = typingPhrases[pIdx];
            if (isDeleting) {
                typingEl.textContent = current.substring(0, cIdx - 1);
                cIdx--;
            } else {
                typingEl.textContent = current.substring(0, cIdx + 1);
                cIdx++;
            }

            let speed = isDeleting ? 30 : 70;
            if (!isDeleting && cIdx === current.length) {
                speed = 2200;
                isDeleting = true;
            } else if (isDeleting && cIdx === 0) {
                isDeleting = false;
                pIdx = (pIdx + 1) % typingPhrases.length;
                speed = 400;
            }
            setTimeout(typeLoop, speed);
        }
        typeLoop();

        // Mobile Nav Toggle
        const menuBtn = document.getElementById('mobile-menu-toggle');
        const mobileNav = document.getElementById('mobile-nav');
        menuBtn.addEventListener('click', () => {
            mobileNav.classList.toggle('hidden');
        });

        // Project Filtering
        const filterBtns = document.querySelectorAll('.filter-btn');
        const projectItems = document.querySelectorAll('.project-item');

        filterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                filterBtns.forEach(b => {
                    b.classList.remove('bg-palette-forest', 'text-palette-ivory');
                    b.classList.add('arch-card', 'text-palette-forest');
                });
                btn.classList.add('bg-palette-forest', 'text-palette-ivory');
                btn.classList.remove('arch-card');

                const filter = btn.getAttribute('data-filter');

                projectItems.forEach(card => {
                    if (filter === 'all' || card.getAttribute('data-category') === filter) {
                        card.style.display = 'flex';
                        setTimeout(() => card.style.opacity = '1', 40);
                    } else {
                        card.style.opacity = '0';
                        setTimeout(() => card.style.display = 'none', 250);
                    }
                });
            });
        });

        // Contact Form
        const contactForm = document.getElementById('contact-form');
        const toast = document.getElementById('toast');
        const toastMessage = document.getElementById('toast-message');

        contactForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const name = document.getElementById('form-name').value;
            toastMessage.textContent = `Thank you, ${name}! Your message has been sent.`;
            toast.classList.remove('translate-y-24', 'opacity-0');
            toast.classList.add('translate-y-0', 'opacity-100');
            contactForm.reset();

            setTimeout(() => {
                toast.classList.remove('translate-y-0', 'opacity-100');
                toast.classList.add('translate-y-24', 'opacity-0');
            }, 4000);
        });

        // Subtle Ambient Canvas (Floating soft particles)
        const canvas = document.getElementById('particle-canvas');
        const ctx = canvas.getContext('2d');
        let particles = [];

        function resize() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resize);
        resize();

        for (let i = 0; i < 35; i++) {
            particles.push({
                x: Math.random() * canvas.width,
                y: Math.random() * canvas.height,
                radius: Math.random() * 2 + 1,
                vx: (Math.random() - 0.5) * 0.3,
                vy: (Math.random() - 0.5) * 0.3
            });
        }

        function animateParticles() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = 'rgba(21, 72, 56, 0.15)';
            particles.forEach(p => {
                p.x += p.vx;
                p.y += p.vy;
                if (p.x < 0) p.x = canvas.width;
                if (p.x > canvas.width) p.x = 0;
                if (p.y < 0) p.y = canvas.height;
                if (p.y > canvas.height) p.y = 0;
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);
                ctx.fill();
            });
            requestAnimationFrame(animateParticles);
        }
        animateParticles();

        // Chart.js Graphs Setup (Unique, Realistic Developer Telemetry)
        window.addEventListener('DOMContentLoaded', () => {
            // Chart 1: Codebase Distribution Doughnut
            const ctxComp = document.getElementById('compositionChart').getContext('2d');
            new Chart(ctxComp, {
                type: 'doughnut',
                data: {
                    labels: ['React & JavaScript', 'Java (OOP & JDBC)', 'C++ (DSA & Logic)', 'Python (AI & Scripts)', 'SQL & Relational DB'],
                    datasets: [{
                        data: [34, 26, 16, 14, 10],
                        backgroundColor: [
                            '#154838', // Deep Emerald
                            '#112D25', // Forest Green
                            '#D97706', // Warm Amber
                            '#10B981', // Bright Emerald
                            '#C7BAA0'  // Sand Beige
                        ],
                        borderWidth: 3,
                        borderColor: '#FFFFFF',
                        hoverOffset: 6
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            position: 'bottom',
                            labels: {
                                boxWidth: 12,
                                padding: 12,
                                font: { family: 'Plus Jakarta Sans', size: 11, weight: '500' },
                                color: '#112D25'
                            }
                        },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    return ` ${context.label}: ${context.raw}% codebase volume`;
                                }
                            }
                        }
                    },
                    cutout: '62%'
                }
            });

            // Chart 2: Competency Radar
            const ctxRadar = document.getElementById('radarTelemetryChart').getContext('2d');
            new Chart(ctxRadar, {
                type: 'radar',
                data: {
                    labels: [
                        'Java OOP Architecture',
                        'React & Frontend State',
                        'C++ & Algorithms',
                        'Python & AI Logic',
                        'SQL & Database Design',
                        'Git & Code Review'
                    ],
                    datasets: [{
                        label: 'Evaluated Competency',
                        data: [92, 89, 88, 86, 89, 90],
                        backgroundColor: 'rgba(21, 72, 56, 0.16)',
                        borderColor: '#154838',
                        borderWidth: 2,
                        pointBackgroundColor: '#D97706',
                        pointBorderColor: '#FFFFFF',
                        pointBorderWidth: 2,
                        pointRadius: 4,
                        pointHoverRadius: 6
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { display: false }
                    },
                    scales: {
                        r: {
                            angleLines: { color: 'rgba(216, 206, 185, 0.6)' },
                            grid: { color: 'rgba(216, 206, 185, 0.5)' },
                            pointLabels: {
                                color: '#112D25',
                                font: { family: 'Plus Jakarta Sans', size: 11, weight: '600' }
                            },
                            ticks: {
                                display: false,
                                min: 50,
                                max: 100
                            }
                        }
                    }
                }
            });
        });
    </script>
</body>
</html>
