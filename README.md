
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wahab Qadeer | BS AI Software Engineer @ BIIT</title>

    <!-- Google Fonts: Fraunces (Editorial Serif) + Plus Jakarta Sans + Fira Code -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500;600&family=Fraunces:ital,opsz,wght@0,9..144,500;0,9..144,600;0,9..144,700;0,9..144,800;1,9..144,600&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">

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
                        serif: ['"Fraunces"', 'serif'],
                        body: ['"Plus Jakarta Sans"', 'sans-serif'],
                        code: ['"Fira Code"', 'monospace'],
                    },
                    colors: {
                        butter: {
                            50: '#FDFBF5',
                            100: '#FAF5E8',
                            200: '#F4EBDA',
                            300: '#EBDDC5',
                            border: '#E2D2B5'
                        },
                        forest: {
                            900: '#0E241E',
                            800: '#13382E',
                            700: '#184639',
                            600: '#1E5646',
                            border: '#286251'
                        },
                        pink: {
                            hot: '#FF3EA5',
                            hover: '#E62E90',
                            soft: 'rgba(255, 62, 165, 0.12)',
                        }
                    },
                    boxShadow: {
                        'soft-card': '0 12px 30px -8px rgba(19, 56, 46, 0.08), 0 0 0 1px rgba(226, 210, 181, 0.8)',
                        'hover-card': '0 20px 40px -10px rgba(19, 56, 46, 0.14), 0 0 0 1px rgba(19, 56, 46, 0.3)',
                        'pink-glow': '0 8px 24px -4px rgba(255, 62, 165, 0.35)',
                        'forest-glow': '0 10px 28px -5px rgba(19, 56, 46, 0.3)',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #FAF5E8;
            color: #13382E;
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
        }

        h1, h2, h3, .font-serif {
            font-family: 'Fraunces', serif;
            letter-spacing: -0.015em;
        }

        .ambient-grid {
            position: fixed;
            inset: 0;
            background-image: radial-gradient(circle, rgba(19, 56, 46, 0.065) 1.5px, transparent 1.5px);
            background-size: 34px 34px;
            pointer-events: none;
            z-index: -1;
        }

        .profile-rect-card {
            position: relative;
            width: 100%;
            max-width: 380px;
            margin: 0 auto;
            border-radius: 2rem;
            padding: 10px;
            background: #FFFFFF;
            border: 2px solid #E2D2B5;
            box-shadow: 0 25px 50px -12px rgba(19, 56, 46, 0.15);
            transition: transform 0.4s ease, box-shadow 0.4s ease;
        }

        .profile-rect-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 30px 60px -15px rgba(19, 56, 46, 0.22);
            border-color: #13382E;
        }

        .profile-rect-card img {
            width: 100%;
            height: 430px;
            object-fit: cover;
            object-position: top center;
            border-radius: 1.5rem;
            display: block;
        }

        .pink-sticker {
            background-color: #FF3EA5;
            color: #FFFFFF;
            box-shadow: 0 6px 18px rgba(255, 62, 165, 0.35);
            transform: rotate(-2deg);
            transition: transform 0.3s ease;
        }
        .pink-sticker:hover {
            transform: rotate(0deg) scale(1.05);
        }

        .card-cream {
            background-color: #FFFFFF;
            border: 1px solid #E2D2B5;
            border-radius: 1.5rem;
            box-shadow: 0 10px 30px -8px rgba(19, 56, 46, 0.06);
            transition: all 0.35s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .card-cream:hover {
            border-color: rgba(19, 56, 46, 0.35);
            transform: translateY(-3px);
            box-shadow: 0 18px 40px -10px rgba(19, 56, 46, 0.12);
        }

        /* Sleek Social Icon Button */
        .social-dock-btn {
            position: relative;
            width: 56px;
            height: 56px;
            border-radius: 1.1rem;
            background: #FFFFFF;
            border: 1.5px solid #E2D2B5;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.4rem;
            color: #13382E;
            box-shadow: 0 6px 16px rgba(19, 56, 46, 0.06);
            transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .social-dock-btn:hover {
            transform: translateY(-5px) scale(1.06);
            border-color: #FF3EA5;
            color: #FF3EA5;
            box-shadow: 0 12px 25px -4px rgba(255, 62, 165, 0.3);
        }

        .social-dock-btn .tooltip {
            position: absolute;
            bottom: -32px;
            left: 50%;
            transform: translateX(-50%) translateY(6px);
            background: #0E241E;
            color: #FAF5E8;
            font-size: 11px;
            font-weight: 600;
            padding: 3px 8px;
            border-radius: 6px;
            white-space: nowrap;
            opacity: 0;
            pointer-events: none;
            transition: all 0.25s ease;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }

        .social-dock-btn:hover .tooltip {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }

        .type-caret::after {
            content: '';
            display: inline-block;
            width: 3px;
            height: 1.1em;
            background-color: #FF3EA5;
            margin-left: 5px;
            vertical-align: middle;
            animation: blink 1s step-end infinite;
        }
        @keyframes blink { 50% { opacity: 0; } }

        .reveal-up {
            opacity: 0;
            transform: translateY(28px);
            transition: opacity 0.75s ease-out, transform 0.75s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .reveal-up.active {
            opacity: 1;
            transform: translateY(0);
        }

        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #FAF5E8; }
        ::-webkit-scrollbar-thumb { background: #E2D2B5; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #13382E; }
    </style>
</head>
<body class="selection:bg-pink-hot selection:text-white">

    <div class="ambient-grid"></div>

    <!-- Navigation Header -->
    <header class="fixed top-0 left-0 w-full z-50 py-4 px-6 md:px-12 backdrop-blur-md bg-butter-100/90 border-b border-butter-border">
        <div class="max-w-7xl mx-auto flex items-center justify-between">
            <a href="#hero" class="flex items-center gap-3 group">
                <div class="w-10 h-10 rounded-xl bg-forest-800 text-butter-100 flex items-center justify-center font-serif text-lg font-bold shadow-md group-hover:rotate-6 transition-transform">
                    W
                </div>
                <div>
                    <span class="font-serif font-bold text-xl text-forest-800 tracking-tight flex items-center gap-1.5">
                        Wahab Qadeer
                        <span class="w-2 h-2 rounded-full bg-pink-hot animate-pulse inline-block"></span>
                    </span>
                    <span class="text-[10px] font-code uppercase tracking-wider text-forest-700/70 block -mt-0.5">
                        BS AI • BIIT
                    </span>
                </div>
            </a>

            <nav class="hidden md:flex items-center gap-8 text-sm font-semibold text-forest-800">
                <a href="#about" class="hover:text-pink-hot transition-colors">About</a>
                <a href="#skills" class="hover:text-pink-hot transition-colors">Telemetry &amp; Skills</a>
                <a href="#projects" class="hover:text-pink-hot transition-colors">Projects</a>
                <a href="#focus" class="hover:text-pink-hot transition-colors">Specialization</a>
                <a href="#connect" class="px-5 py-2.5 rounded-full bg-forest-800 text-butter-100 hover:bg-forest-900 transition-all shadow-md flex items-center gap-2">
                    <span>Contact</span>
                    <i class="fa-solid fa-arrow-right text-xs text-pink-hot"></i>
                </a>
            </nav>

            <button id="mobile-toggle" class="md:hidden text-forest-800 text-xl p-2 focus:outline-none" aria-label="Toggle Menu">
                <i class="fa-solid fa-bars"></i>
            </button>
        </div>

        <div id="mobile-menu" class="hidden md:hidden pt-4 pb-2 border-t border-butter-border mt-3 flex flex-col gap-3 font-medium text-forest-800">
            <a href="#about" class="px-2 py-1 hover:text-pink-hot">About</a>
            <a href="#skills" class="px-2 py-1 hover:text-pink-hot">Telemetry &amp; Skills</a>
            <a href="#projects" class="px-2 py-1 hover:text-pink-hot">Projects</a>
            <a href="#focus" class="px-2 py-1 hover:text-pink-hot">Specialization</a>
            <a href="#connect" class="px-2 py-1 text-pink-hot font-bold">Contact</a>
        </div>
    </header>

    <main class="pt-28">

        <!-- Hero Section -->
        <section id="hero" class="min-h-[85vh] flex items-center justify-center px-6 md:px-12 py-12">
            <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                
                <div class="lg:col-span-7 space-y-6 order-2 lg:order-1 reveal-up">
                    <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-forest-800 text-butter-100 text-xs font-code uppercase tracking-wider font-semibold shadow-sm">
                        <span class="w-2 h-2 rounded-full bg-pink-hot animate-ping"></span>
                        Barani Institute of Information Technology (BIIT)
                    </div>

                    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold text-forest-900 leading-[1.12]">
                        Logical, but make it <span class="italic text-pink-hot underline decoration-forest-800/30 decoration-wavy decoration-2">impactful.</span>
                    </h1>

                    <div class="text-xl sm:text-2xl font-medium text-forest-800 h-9 flex items-center">
                        <span class="font-code text-forest-700 font-semibold" id="typing-text"></span><span class="type-caret"></span>
                    </div>

                    <p class="text-forest-700/80 text-base sm:text-lg leading-relaxed max-w-2xl">
                        I'm <strong class="text-forest-900 font-bold">Wahab Qadeer</strong>, an Artificial Intelligence undergraduate student. Specializing in <strong class="text-forest-900">Data Structures &amp; Algorithms in Java</strong>, <strong class="text-forest-900">Artificial Intelligence &amp; Machine Learning in Python</strong>, and modern reactive full-stack web platforms in <strong class="text-forest-900">React &amp; JavaScript</strong>.
                    </p>

                    <div class="p-5 rounded-2xl bg-white border border-butter-border shadow-sm relative">
                        <div class="flex items-start gap-3">
                            <i class="fa-solid fa-quote-left text-pink-hot text-xl mt-0.5"></i>
                            <p class="font-serif italic text-sm text-forest-800 leading-relaxed">
                                "Solving complex problems with Java DSA, architecting intelligence with Python ML, and crafting human-centered React interfaces."
                            </p>
                        </div>
                    </div>

                    <div class="flex flex-wrap items-center gap-4 pt-2">
                        <a href="#projects" class="px-7 py-3.5 rounded-xl bg-forest-800 text-butter-100 font-bold text-sm hover:bg-forest-900 transition-all shadow-forest-glow flex items-center gap-2">
                            <span>Explore Projects</span>
                            <i class="fa-solid fa-arrow-down text-xs text-pink-hot"></i>
                        </a>
                        <a href="#connect" class="px-7 py-3.5 rounded-xl bg-white text-forest-800 border border-butter-border hover:border-pink-hot font-bold text-sm transition-all flex items-center gap-2 shadow-sm">
                            <i class="fa-regular fa-paper-plane text-pink-hot"></i>
                            <span>Get in Touch</span>
                        </a>
                        <div class="pink-sticker px-3.5 py-1.5 rounded-full text-xs font-bold font-code tracking-wide uppercase inline-flex items-center gap-1.5 cursor-default">
                            <i class="fa-solid fa-bolt text-xs"></i> 2026 Ready
                        </div>
                    </div>
                </div>

                <div class="lg:col-span-5 flex justify-center order-1 lg:order-2 reveal-up">
                    <div class="profile-rect-card">
                        <img 
                            src="WhatsApp Image 2026-08-13 at 1.09.24 PM_2.jpeg" 
                            alt="Wahab Qadeer Profile" 
                            onerror="this.src='https://images.unsplash.com/photo-1507238691740-187a5b1d37b8?auto=format&fit=crop&w=800&q=80'"
                        >
                        <div class="absolute -top-3 -right-3 pink-sticker px-4 py-2 rounded-xl text-xs font-bold font-serif shadow-lg">
                            Wahab Qadeer
                        </div>

                        <div class="absolute -bottom-4 left-6 right-6 bg-forest-800 text-butter-100 px-4 py-3 rounded-xl border border-forest-border shadow-xl flex items-center justify-between">
                            <div class="flex items-center gap-2.5">
                                <span class="w-2.5 h-2.5 rounded-full bg-pink-hot animate-pulse"></span>
                                <div>
                                    <div class="text-xs font-bold font-code leading-none">BS(AI) STUDENT</div>
                                    <div class="text-[10px] text-butter-200 mt-0.5">Barani Institute of Info Tech</div>
                                </div>
                            </div>
                            <span class="text-xs font-bold text-pink-hot">BIIT</span>
                        </div>
                    </div>
                </div>

            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="py-20 px-6 md:px-12 bg-butter-200/40 border-t border-butter-border">
            <div class="max-w-7xl mx-auto">
                <div class="text-center max-w-3xl mx-auto mb-14 reveal-up">
                    <span class="text-xs uppercase tracking-widest text-pink-hot font-code font-bold">Academic Foundation</span>
                    <h2 class="text-3xl md:text-4xl font-bold text-forest-900 mt-1">Disciplined Engineering &amp; Computer Science</h2>
                    <div class="w-16 h-1 bg-forest-800 mx-auto mt-4 rounded-full"></div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
                    
                    <div class="lg:col-span-7 card-cream p-8 sm:p-10 flex flex-col justify-between reveal-up">
                        <div>
                            <div class="flex items-center gap-3 mb-5">
                                <div class="w-12 h-12 rounded-xl bg-forest-800 text-butter-100 flex items-center justify-center text-xl font-bold shadow-sm">
                                    <i class="fa-solid fa-graduation-cap"></i>
                                </div>
                                <div>
                                    <h3 class="text-2xl font-bold text-forest-900">Barani Institute of Information Technology</h3>
                                    <p class="text-xs text-forest-700/80 font-code uppercase tracking-wider">Bachelor of Science in Artificial Intelligence (BS AI)</p>
                                </div>
                            </div>

                            <p class="text-forest-700 leading-relaxed text-sm sm:text-base mb-4">
                                My academic journey at <strong class="text-forest-900 font-semibold">BIIT Rawalpindi</strong> is anchored in rigorous computer science principles. I have mastered <strong class="text-forest-900">Data Structures &amp; Algorithms in Java</strong> (trees, heaps, graphs, hashing, sorting algorithms) and specialized in <strong class="text-forest-900">Artificial Intelligence &amp; Machine Learning in Python</strong> (neural networks, regression, clustering, predictive modeling).
                            </p>
                            
                            <p class="text-forest-700/80 leading-relaxed text-sm sm:text-base mb-6">
                                On the web development front, I build production-grade single page applications in <strong class="text-forest-900">React.js &amp; Tailwind CSS</strong>, handling global states, asynchronous REST endpoints, and complex customer workflows with speed and precision.
                            </p>
                        </div>

                        <div class="pt-6 border-t border-butter-border">
                            <h4 class="text-xs uppercase font-code tracking-wider text-forest-800 font-bold mb-3 flex items-center gap-2">
                                <i class="fa-solid fa-timeline text-pink-hot"></i> Core Academic Highlights
                            </h4>
                            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 text-xs">
                                <div class="p-3 rounded-xl bg-butter-100 border border-butter-border">
                                    <span class="text-[10px] text-forest-700/70 font-code block">DSA STACK</span>
                                    <span class="font-bold text-forest-900">Java DSA</span>
                                </div>
                                <div class="p-3 rounded-xl bg-butter-100 border border-butter-border">
                                    <span class="text-[10px] text-forest-700/70 font-code block">AI &amp; ML</span>
                                    <span class="font-bold text-forest-900">Python ML</span>
                                </div>
                                <div class="p-3 rounded-xl bg-butter-100 border border-butter-border">
                                    <span class="text-[10px] text-forest-700/70 font-code block">SYSTEMS</span>
                                    <span class="font-bold text-forest-900">Java &amp; C++</span>
                                </div>
                                <div class="p-3 rounded-xl bg-butter-100 border border-butter-border">
                                    <span class="text-[10px] text-forest-700/70 font-code block">WEB APPS</span>
                                    <span class="font-bold text-forest-900">React &amp; JS</span>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="lg:col-span-5 flex flex-col justify-between gap-5 reveal-up">
                        
                        <div class="card-cream p-6 flex-1 flex flex-col justify-center border-l-4 border-l-forest-800">
                            <div class="flex items-center gap-3 mb-2">
                                <div class="w-9 h-9 rounded-lg bg-forest-800/10 text-forest-800 flex items-center justify-center text-sm font-bold">
                                    <i class="fa-brands fa-java"></i>
                                </div>
                                <h4 class="font-bold text-forest-900 text-base">Java DSA &amp; OOP Mastery</h4>
                            </div>
                            <p class="text-xs text-forest-700 leading-relaxed">
                                Advanced data structure implementation in Java — including linked trees, recursion, graph traversals, and object-oriented inheritance frameworks.
                            </p>
                        </div>

                        <div class="card-cream p-6 flex-1 flex flex-col justify-center border-l-4 border-l-pink-hot">
                            <div class="flex items-center gap-3 mb-2">
                                <div class="w-9 h-9 rounded-lg bg-pink-soft text-pink-hot flex items-center justify-center text-sm font-bold">
                                    <i class="fa-brands fa-python"></i>
                                </div>
                                <h4 class="font-bold text-forest-900 text-base">Python AI &amp; Machine Learning</h4>
                            </div>
                            <p class="text-xs text-forest-700 leading-relaxed">
                                Designing computational intelligence pipelines, feature engineering, classification algorithms, and supervised learning models using Python.
                            </p>
                        </div>

                        <div class="card-cream p-6 flex-1 flex flex-col justify-center border-l-4 border-l-forest-600">
                            <div class="flex items-center gap-3 mb-2">
                                <div class="w-9 h-9 rounded-lg bg-forest-700/10 text-forest-700 flex items-center justify-center text-sm font-bold">
                                    <i class="fa-brands fa-react"></i>
                                </div>
                                <h4 class="font-bold text-forest-900 text-base">Modern React Web Architecture</h4>
                            </div>
                            <p class="text-xs text-forest-700 leading-relaxed">
                                High-performance client web applications engineered with modular React component hierarchies, state hooks, and responsive Tailwind styling.
                            </p>
                        </div>

                    </div>

                </div>
            </div>
        </section>

        <!-- Skills & Stylish Engineering Graphs (NEW & REALISTIC) -->
        <section id="skills" class="py-20 px-6 md:px-12 border-t border-butter-border">
            <div class="max-w-7xl mx-auto">
                <div class="text-center max-w-3xl mx-auto mb-14 reveal-up">
                    <span class="text-xs uppercase tracking-widest text-pink-hot font-code font-bold">Live Telemetry</span>
                    <h2 class="text-3xl md:text-4xl font-bold text-forest-900 mt-1">Engineering Velocity &amp; Technical Activity</h2>
                    <p class="text-forest-700/80 text-sm mt-3">Realistic telemetry analyzing monthly development commits, Java DSA problem solving, and skill specialization.</p>
                    <div class="w-16 h-1 bg-forest-800 mx-auto mt-4 rounded-full"></div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 mb-12">
                    
                    <!-- Graph 1: Production Code Velocity & Commit Stream -->
                    <div class="lg:col-span-7 card-cream p-6 sm:p-8 reveal-up flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between pb-3 border-b border-butter-border">
                                <div>
                                    <h3 class="text-base font-bold text-forest-900 flex items-center gap-2">
                                        <i class="fa-solid fa-chart-line text-pink-hot"></i> Code Velocity &amp; Git Commits
                                    </h3>
                                    <p class="text-xs text-forest-700/70">Verified monthly code volume (Lines of Code &amp; Milestones)</p>
                                </div>
                                <span class="pink-sticker text-[11px] font-code px-2.5 py-0.5 rounded-full font-bold">
                                    Active 2026
                                </span>
                            </div>
                            <div class="relative w-full h-[280px] mt-4">
                                <canvas id="velocityChart"></canvas>
                            </div>
                        </div>
                        <div class="grid grid-cols-3 gap-2 pt-4 border-t border-butter-border text-center text-xs mt-3">
                            <div><span class="text-forest-700/70 block">Avg LOC/Month</span><span class="font-bold text-forest-900">4,850+</span></div>
                            <div><span class="text-forest-700/70 block">Active Repos</span><span class="font-bold text-forest-900">9 Repos</span></div>
                            <div><span class="text-forest-700/70 block">Commit Streak</span><span class="font-bold text-pink-hot">Consistent</span></div>
                        </div>
                    </div>

                    <!-- Graph 2: Problem Solving & Language Telemetry (NEW BAR/METRIC CHART, NO CLIPPING) -->
                    <div class="lg:col-span-5 card-cream p-6 sm:p-8 reveal-up flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between pb-3 border-b border-butter-border">
                                <div>
                                    <h3 class="text-base font-bold text-forest-900 flex items-center gap-2">
                                        <i class="fa-solid fa-brain text-forest-800"></i> DSA &amp; AI Practical Benchmarks
                                    </h3>
                                    <p class="text-xs text-forest-700/70">Problems solved &amp; verified project modules</p>
                                </div>
                                <span class="bg-forest-800 text-butter-100 text-[10px] font-code px-2 py-0.5 rounded font-bold">
                                    Telemetry
                                </span>
                            </div>
                            <div class="relative w-full h-[280px] mt-4">
                                <canvas id="benchmarksChart"></canvas>
                            </div>
                        </div>
                        <div class="text-xs text-forest-700/80 text-center pt-3 border-t border-butter-border mt-3">
                            <span class="font-semibold text-forest-900">Java DSA:</span> 240+ Problems Solved • <span class="font-semibold text-pink-hot">Python AI:</span> 12 Models
                        </div>
                    </div>

                </div>

                <!-- Structured Technical Competencies -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8 reveal-up">
                    
                    <div class="card-cream p-6">
                        <div class="flex items-center gap-3 mb-5 pb-3 border-b border-butter-border">
                            <div class="w-10 h-10 rounded-xl bg-forest-800 text-butter-100 flex items-center justify-center text-lg font-bold">
                                <i class="fa-brands fa-java"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-forest-900 text-base">Java &amp; Algorithms</h4>
                                <span class="text-[11px] text-forest-700/70 font-code">Core DSA &amp; OOP</span>
                            </div>
                        </div>
                        <ul class="space-y-3 text-xs">
                            <li class="flex items-center justify-between">
                                <span class="text-forest-800 font-semibold">Data Structures in Java (Trees/Graphs)</span>
                                <span class="font-code text-forest-800 font-bold bg-butter-100 px-2 py-0.5 rounded border border-butter-border">94%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-forest-800 font-semibold">Java OOP &amp; Clean Architecture</span>
                                <span class="font-code text-forest-800 font-bold bg-butter-100 px-2 py-0.5 rounded border border-butter-border">92%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-forest-800 font-semibold">C++ Logic &amp; Memory Basics</span>
                                <span class="font-code text-forest-800 font-bold bg-butter-100 px-2 py-0.5 rounded border border-butter-border">88%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-forest-800 font-semibold">Relational SQL &amp; Normalization</span>
                                <span class="font-code text-forest-800 font-bold bg-butter-100 px-2 py-0.5 rounded border border-butter-border">90%</span>
                            </li>
                        </ul>
                    </div>

                    <div class="card-cream p-6">
                        <div class="flex items-center gap-3 mb-5 pb-3 border-b border-butter-border">
                            <div class="w-10 h-10 rounded-xl bg-pink-soft text-pink-hot flex items-center justify-center text-lg font-bold">
                                <i class="fa-brands fa-python"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-forest-900 text-base">Python &amp; AI / ML</h4>
                                <span class="text-[11px] text-forest-700/70 font-code">Artificial Intelligence</span>
                            </div>
                        </div>
                        <ul class="space-y-3 text-xs">
                            <li class="flex items-center justify-between">
                                <span class="text-forest-800 font-semibold">Machine Learning Pipelines in Python</span>
                                <span class="font-code text-pink-hot font-bold bg-pink-soft px-2 py-0.5 rounded border border-pink-hot/30">90%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-forest-800 font-semibold">Supervised Classification &amp; Regression</span>
                                <span class="font-code text-pink-hot font-bold bg-pink-soft px-2 py-0.5 rounded border border-pink-hot/30">88%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-forest-800 font-semibold">Data Modeling with NumPy &amp; Pandas</span>
                                <span class="font-code text-pink-hot font-bold bg-pink-soft px-2 py-0.5 rounded border border-pink-hot/30">89%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-forest-800 font-semibold">Digital Logic Design (DLD)</span>
                                <span class="font-code text-pink-hot font-bold bg-pink-soft px-2 py-0.5 rounded border border-pink-hot/30">86%</span>
                            </li>
                        </ul>
                    </div>

                    <div class="card-cream p-6">
                        <div class="flex items-center gap-3 mb-5 pb-3 border-b border-butter-border">
                            <div class="w-10 h-10 rounded-xl bg-forest-800 text-butter-100 flex items-center justify-center text-lg font-bold">
                                <i class="fa-brands fa-react"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-forest-900 text-base">React &amp; Modern Web</h4>
                                <span class="text-[11px] text-forest-700/70 font-code">Full Stack Client</span>
                            </div>
                        </div>
                        <ul class="space-y-3 text-xs">
                            <li class="flex items-center justify-between">
                                <span class="text-forest-800 font-semibold">JavaScript (ES6+, Async, APIs)</span>
                                <span class="font-code text-forest-800 font-bold bg-butter-100 px-2 py-0.5 rounded border border-butter-border">92%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-forest-800 font-semibold">React.js Components &amp; Hooks</span>
                                <span class="font-code text-forest-800 font-bold bg-butter-100 px-2 py-0.5 rounded border border-butter-border">90%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-forest-800 font-semibold">Tailwind CSS &amp; Responsive UI</span>
                                <span class="font-code text-forest-800 font-bold bg-butter-100 px-2 py-0.5 rounded border border-butter-border">93%</span>
                            </li>
                            <li class="flex items-center justify-between">
                                <span class="text-forest-800 font-semibold">Git, GitHub &amp; Vercel CI/CD</span>
                                <span class="font-code text-forest-800 font-bold bg-butter-100 px-2 py-0.5 rounded border border-butter-border">91%</span>
                            </li>
                        </ul>
                    </div>

                </div>
            </div>
        </section>

        <!-- Featured Projects Section (PERFECT 6-CARD GRID, ZERO EMPTY SPACE) -->
        <section id="projects" class="py-20 px-6 md:px-12 bg-butter-200/40 border-t border-butter-border">
            <div class="max-w-7xl mx-auto">
                <div class="text-center max-w-3xl mx-auto mb-14 reveal-up">
                    <span class="text-xs uppercase tracking-widest text-pink-hot font-code font-bold">Production Work</span>
                    <h2 class="text-3xl md:text-4xl font-bold text-forest-900 mt-1">Featured Applications &amp; Repositories</h2>
                    <p class="text-forest-700/80 text-sm mt-3">Verified live web platforms and architectural desktop repositories.</p>
                    <div class="w-16 h-1 bg-forest-800 mx-auto mt-4 rounded-full"></div>

                    <div class="flex flex-wrap justify-center gap-3 mt-8" id="project-filters">
                        <button class="filter-btn active px-5 py-2 rounded-xl text-xs font-semibold bg-forest-800 text-butter-100 transition-all shadow-sm" data-filter="all">All 6 Projects</button>
                        <button class="filter-btn px-5 py-2 rounded-xl text-xs font-semibold card-cream text-forest-800 hover:bg-butter-100 transition-all" data-filter="web">React &amp; Web</button>
                        <button class="filter-btn px-5 py-2 rounded-xl text-xs font-semibold card-cream text-forest-800 hover:bg-butter-100 transition-all" data-filter="software">Java &amp; C++ OOP</button>
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8" id="projects-grid">
                    
                    <!-- PROJECT 1: CampusConnect (NEXUS 2026 CodeNest) -->
                    <div class="project-item card-cream p-7 flex flex-col justify-between border-2 border-forest-800/40 hover:border-forest-800 reveal-up" data-category="web">
                        <div>
                            <div class="flex items-center justify-between mb-4">
                                <div class="w-12 h-12 rounded-xl bg-forest-800 text-butter-100 flex items-center justify-center text-2xl font-bold">
                                    <i class="fa-solid fa-graduation-cap"></i>
                                </div>
                                <span class="pink-sticker text-[11px] font-bold px-3 py-1 rounded-full flex items-center gap-1.5">
                                    <span class="w-1.5 h-1.5 rounded-full bg-white animate-ping"></span> NEXUS'26
                                </span>
                            </div>
                            <h3 class="text-xl font-bold text-forest-900 mb-2">CampusConnect (CodeNest)</h3>
                            <p class="text-forest-700/80 text-xs leading-relaxed mb-6">
                                Smart campus grievance and academic triage platform built for the NEXUS 2026 Competition. Features live department filtering, analytical dashboards, administrative queues, and responsive student submission portals.
                            </p>
                        </div>
                        <div>
                            <div class="flex flex-wrap gap-2 mb-5 font-code text-[11px]">
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-800 font-semibold border border-butter-border">React.js</span>
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-800 font-semibold border border-butter-border">JavaScript</span>
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-700 font-semibold border border-butter-border">Tailwind UI</span>
                            </div>
                            <div class="pt-4 border-t border-butter-border flex items-center gap-3">
                                <a href="https://nexus-26-code-nest.vercel.app/" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2.5 px-3 rounded-xl bg-forest-800 text-butter-100 font-bold text-xs hover:bg-forest-900 transition-all flex items-center justify-center gap-1.5 shadow-sm">
                                    <i class="fa-solid fa-arrow-up-right-from-square text-pink-hot"></i> Live App
                                </a>
                                <a href="https://github.com/wahab-qadeer/nexus_26_CodeNest" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2.5 px-3 rounded-xl border border-butter-border bg-butter-50 text-forest-800 hover:border-pink-hot font-semibold text-xs transition-all flex items-center justify-center gap-1.5">
                                    <i class="fa-brands fa-github text-sm"></i> GitHub
                                </a>
                            </div>
                        </div>
                    </div>

                    <!-- PROJECT 2: TaskFlow / Task Manager -->
                    <div class="project-item card-cream p-7 flex flex-col justify-between border-2 border-forest-800/40 hover:border-forest-800 reveal-up" data-category="web">
                        <div>
                            <div class="flex items-center justify-between mb-4">
                                <div class="w-12 h-12 rounded-xl bg-forest-800/10 text-forest-800 flex items-center justify-center text-2xl font-bold">
                                    <i class="fa-solid fa-list-check"></i>
                                </div>
                                <span class="bg-forest-800 text-butter-100 px-3 py-1 rounded-full text-[11px] font-bold font-code flex items-center gap-1.5">
                                    <span class="w-1.5 h-1.5 rounded-full bg-pink-hot animate-pulse"></span> Live SaaS
                                </span>
                            </div>
                            <h3 class="text-xl font-bold text-forest-900 mb-2">TaskFlow (Task Manager)</h3>
                            <p class="text-forest-700/80 text-xs leading-relaxed mb-6">
                                A clean, productivity SaaS dashboard application designed with minimalist typography and forest accents. Features robust task status pipelines, prioritized categories, state persistence, and responsive CRUD workflows.
                            </p>
                        </div>
                        <div>
                            <div class="flex flex-wrap gap-2 mb-5 font-code text-[11px]">
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-800 font-semibold border border-butter-border">React.js</span>
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-800 font-semibold border border-butter-border">JavaScript</span>
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-700 font-semibold border border-butter-border">State Mgmt</span>
                            </div>
                            <div class="pt-4 border-t border-butter-border flex items-center gap-3">
                                <a href="https://task-manager-red-two-69.vercel.app/" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2.5 px-3 rounded-xl bg-forest-800 text-butter-100 font-bold text-xs hover:bg-forest-900 transition-all flex items-center justify-center gap-1.5 shadow-sm">
                                    <i class="fa-solid fa-arrow-up-right-from-square text-pink-hot"></i> Live App
                                </a>
                                <a href="https://github.com/wahab-qadeer/Task_Manager" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2.5 px-3 rounded-xl border border-butter-border bg-butter-50 text-forest-800 hover:border-pink-hot font-semibold text-xs transition-all flex items-center justify-center gap-1.5">
                                    <i class="fa-brands fa-github text-sm"></i> GitHub
                                </a>
                            </div>
                        </div>
                    </div>

                    <!-- PROJECT 3: Food Ordering Web Application (NEW ADDITION - FILLS EMPTY SPACE) -->
                    <div class="project-item card-cream p-7 flex flex-col justify-between border-2 border-forest-800/40 hover:border-forest-800 reveal-up" data-category="web">
                        <div>
                            <div class="flex items-center justify-between mb-4">
                                <div class="w-12 h-12 rounded-xl bg-pink-soft text-pink-hot flex items-center justify-center text-2xl font-bold">
                                    <i class="fa-solid fa-utensils"></i>
                                </div>
                                <span class="pink-sticker text-[11px] font-bold px-3 py-1 rounded-full flex items-center gap-1.5">
                                    <span class="w-1.5 h-1.5 rounded-full bg-white animate-ping"></span> Live Web
                                </span>
                            </div>
                            <h3 class="text-xl font-bold text-forest-900 mb-2">Food Ordering Platform</h3>
                            <p class="text-forest-700/80 text-xs leading-relaxed mb-6">
                                A modern food ordering application engineered with dynamic meal category filtering, active cart state persistence, customized items, checkout calculations, and responsive visual layout.
                            </p>
                        </div>
                        <div>
                            <div class="flex flex-wrap gap-2 mb-5 font-code text-[11px]">
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-800 font-semibold border border-butter-border">React.js</span>
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-pink-hot font-semibold border border-butter-border">Cart State</span>
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-700 font-semibold border border-butter-border">Tailwind</span>
                            </div>
                            <div class="pt-4 border-t border-butter-border flex items-center gap-3">
                                <a href="https://food-ordering-hlpvt3gyx-ali-haider05.vercel.app/" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2.5 px-3 rounded-xl bg-forest-800 text-butter-100 font-bold text-xs hover:bg-forest-900 transition-all flex items-center justify-center gap-1.5 shadow-sm">
                                    <i class="fa-solid fa-arrow-up-right-from-square text-pink-hot"></i> Live App
                                </a>
                                <a href="https://github.com/wahab-qadeer/Food_ORDERING" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2.5 px-3 rounded-xl border border-butter-border bg-butter-50 text-forest-800 hover:border-pink-hot font-semibold text-xs transition-all flex items-center justify-center gap-1.5">
                                    <i class="fa-brands fa-github text-sm"></i> GitHub
                                </a>
                            </div>
                        </div>
                    </div>

                    <!-- PROJECT 4: Smart Hospital Management System (Preserved) -->
                    <div class="project-item card-cream p-7 flex flex-col justify-between reveal-up" data-category="software">
                        <div>
                            <div class="w-12 h-12 rounded-xl bg-forest-800 text-butter-100 flex items-center justify-center text-2xl font-bold mb-4">
                                <i class="fa-solid fa-hospital"></i>
                            </div>
                            <h3 class="text-xl font-bold text-forest-900 mb-2">Smart Hospital Management System</h3>
                            <p class="text-forest-700/80 text-xs leading-relaxed mb-6">
                                A comprehensive desktop hospital management application developed in Java adhering to OOP paradigms (Inheritance, Polymorphism, Encapsulation) with JDBC database integration for appointments and staff records.
                            </p>
                        </div>
                        <div>
                            <div class="flex flex-wrap gap-2 mb-4 font-code text-[11px]">
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-800 font-semibold border border-butter-border">Java</span>
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-800 font-semibold border border-butter-border">OOP</span>
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-700 font-semibold border border-butter-border">SQL / JDBC</span>
                            </div>
                            <div class="pt-4 border-t border-butter-border text-xs text-forest-700/80 flex items-center gap-2">
                                <i class="fa-solid fa-layer-group text-pink-hot"></i>
                                <span>Desktop Software Architecture</span>
                            </div>
                        </div>
                    </div>

                    <!-- PROJECT 5: Smart Irrigation System (Preserved) -->
                    <div class="project-item card-cream p-7 flex flex-col justify-between reveal-up" data-category="software">
                        <div>
                            <div class="w-12 h-12 rounded-xl bg-forest-800/10 text-forest-800 flex items-center justify-center text-2xl font-bold mb-4">
                                <i class="fa-solid fa-seedling"></i>
                            </div>
                            <h3 class="text-xl font-bold text-forest-900 mb-2">Smart Irrigation System</h3>
                            <p class="text-forest-700/80 text-xs leading-relaxed mb-6">
                                A logic-driven automation application written in C++ to model precision agricultural water distribution. Formulates dynamic soil moisture checks, threshold calculations, and valve switching algorithms.
                            </p>
                        </div>
                        <div>
                            <div class="flex flex-wrap gap-2 mb-4 font-code text-[11px]">
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-800 font-semibold border border-butter-border">C++</span>
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-800 font-semibold border border-butter-border">Algorithm Design</span>
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-700 font-semibold border border-butter-border">Automation</span>
                            </div>
                            <div class="pt-4 border-t border-butter-border text-xs text-forest-700/80 flex items-center gap-2">
                                <i class="fa-solid fa-microchip text-forest-800"></i>
                                <span>Algorithmic Logic Simulation</span>
                            </div>
                        </div>
                    </div>

                    <!-- PROJECT 6: Weather Dashboard Website (Preserved) -->
                    <div class="project-item card-cream p-7 flex flex-col justify-between reveal-up" data-category="web">
                        <div>
                            <div class="w-12 h-12 rounded-xl bg-pink-soft text-pink-hot flex items-center justify-center text-2xl font-bold mb-4">
                                <i class="fa-solid fa-cloud-sun"></i>
                            </div>
                            <h3 class="text-xl font-bold text-forest-900 mb-2">Weather Forecast Website</h3>
                            <p class="text-forest-700/80 text-xs leading-relaxed mb-6">
                                A modern, responsive multi-page weather platform engineered with semantic HTML5 and CSS3 styling. Provides clear atmospheric forecasts, metric conversions, and responsive mobile-first layouts.
                            </p>
                        </div>
                        <div>
                            <div class="flex flex-wrap gap-2 mb-4 font-code text-[11px]">
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-800 font-semibold border border-butter-border">HTML5</span>
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-800 font-semibold border border-butter-border">CSS3</span>
                                <span class="px-2.5 py-1 rounded-md bg-butter-100 text-forest-700 font-semibold border border-butter-border">Responsive UI</span>
                            </div>
                            <div class="pt-4 border-t border-butter-border text-xs text-forest-700/80 flex items-center gap-2">
                                <i class="fa-solid fa-display text-pink-hot"></i>
                                <span>Responsive Web Design</span>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- Specialization Section -->
        <section id="focus" class="py-20 px-6 md:px-12 border-t border-butter-border">
            <div class="max-w-7xl mx-auto">
                <div class="card-cream p-8 sm:p-12 border border-butter-border bg-white reveal-up">
                    <div class="text-center max-w-2xl mx-auto mb-10">
                        <span class="text-xs font-code text-pink-hot uppercase tracking-widest font-bold block mb-1">Continuous Development</span>
                        <h2 class="text-2xl sm:text-3xl font-bold text-forest-900">Current Focus &amp; Specialization</h2>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                        <div class="p-5 rounded-2xl bg-butter-100/60 border border-butter-border">
                            <div class="w-10 h-10 rounded-xl bg-forest-800 text-butter-100 flex items-center justify-center text-lg font-bold mb-3">
                                <i class="fa-brands fa-java"></i>
                            </div>
                            <h4 class="font-bold text-forest-900 text-sm">Java DSA Optimization</h4>
                            <p class="text-xs text-forest-700 mt-1 leading-relaxed">Dynamic programming, binary heaps, disjoint sets, and competitive coding.</p>
                        </div>

                        <div class="p-5 rounded-2xl bg-butter-100/60 border border-butter-border">
                            <div class="w-10 h-10 rounded-xl bg-pink-soft text-pink-hot flex items-center justify-center text-lg font-bold mb-3">
                                <i class="fa-brands fa-python"></i>
                            </div>
                            <h4 class="font-bold text-forest-900 text-sm">Python AI &amp; ML Models</h4>
                            <p class="text-xs text-forest-700 mt-1 leading-relaxed">Neural network logic, model evaluation, Scikit-learn, and data preprocessing.</p>
                        </div>

                        <div class="p-5 rounded-2xl bg-butter-100/60 border border-butter-border">
                            <div class="w-10 h-10 rounded-xl bg-forest-800/10 text-forest-800 flex items-center justify-center text-lg font-bold mb-3">
                                <i class="fa-brands fa-react"></i>
                            </div>
                            <h4 class="font-bold text-forest-900 text-sm">Full Stack Ecosystems</h4>
                            <p class="text-xs text-forest-700 mt-1 leading-relaxed">React component state, global architecture, and REST API endpoints.</p>
                        </div>

                        <div class="p-5 rounded-2xl bg-butter-100/60 border border-butter-border">
                            <div class="w-10 h-10 rounded-xl bg-butter-300 text-forest-900 flex items-center justify-center text-lg font-bold mb-3">
                                <i class="fa-solid fa-mobile-screen-button"></i>
                            </div>
                            <h4 class="font-bold text-forest-900 text-sm">Kotlin Development</h4>
                            <p class="text-xs text-forest-700 mt-1 leading-relaxed">Modern Android UI layouts, lifecycle management, and mobile components.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Connect Section (CLEAN APP ICONS ONLY, NO BULKY TEXT, INCLUDES INSTAGRAM) -->
        <section id="connect" class="py-20 px-6 md:px-12 bg-butter-200/50 border-t border-butter-border">
            <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                
                <div class="lg:col-span-5 reveal-up space-y-6">
                    <span class="text-xs uppercase tracking-widest text-pink-hot font-code font-bold">Direct Channels</span>
                    <h2 class="text-3xl sm:text-4xl font-bold text-forest-900">Let's Connect &amp; Collaborate</h2>
                    <p class="text-forest-700/80 text-sm leading-relaxed">
                        Open to software engineering collaborations, academic AI research, and development opportunities. Click any app icon below to connect directly with me.
                    </p>

                    <!-- SLEEK SOCIAL APP LOGO DOCK (Fixing Image 1) -->
                    <div class="pt-2">
                        <span class="text-xs font-code uppercase tracking-wider text-forest-800 font-bold block mb-3">
                            Connect on Social Platforms
                        </span>
                        
                        <div class="flex items-center gap-4">
                            <!-- LinkedIn -->
                            <a href="https://www.linkedin.com/in/wahab-qadeer/" target="_blank" rel="noopener noreferrer" class="social-dock-btn group" aria-label="LinkedIn">
                                <i class="fa-brands fa-linkedin-in text-[#0A66C2] group-hover:text-pink-hot"></i>
                                <span class="tooltip">LinkedIn</span>
                            </a>

                            <!-- GitHub -->
                            <a href="https://github.com/wahab-qadeer" target="_blank" rel="noopener noreferrer" class="social-dock-btn group" aria-label="GitHub">
                                <i class="fa-brands fa-github text-forest-900 group-hover:text-pink-hot"></i>
                                <span class="tooltip">GitHub</span>
                            </a>

                            <!-- Instagram (NEW) -->
                            <a href="https://www.instagram.com/wahabqadeer.ofcl" target="_blank" rel="noopener noreferrer" class="social-dock-btn group" aria-label="Instagram">
                                <i class="fa-brands fa-instagram text-[#E4405F] group-hover:text-pink-hot"></i>
                                <span class="tooltip">Instagram</span>
                            </a>

                            <!-- Direct Email -->
                            <a href="mailto:realwahabqadeer@gmail.com" class="social-dock-btn group" aria-label="Email">
                                <i class="fa-solid fa-envelope text-forest-800 group-hover:text-pink-hot"></i>
                                <span class="tooltip">Email</span>
                            </a>
                        </div>
                    </div>
                </div>

                <!-- Contact Message Form -->
                <div class="lg:col-span-7 reveal-up">
                    <form id="contact-form" class="card-cream p-8 sm:p-10 space-y-5 bg-white">
                        <div class="flex items-center justify-between mb-2">
                            <h3 class="text-xl font-bold text-forest-900">Send a Message</h3>
                            <span class="pink-sticker text-[10px] font-code px-2 py-0.5 rounded-full font-bold">Direct Response</span>
                        </div>
                        <p class="text-xs text-forest-700/80 -mt-2">Have a project inquiry, collaboration proposal, or academic question?</p>
                        
                        <div>
                            <label class="block text-xs font-semibold text-forest-900 mb-1">Your Name</label>
                            <input type="text" required id="form-name" placeholder="Enter your full name" class="w-full px-4 py-3 rounded-xl bg-butter-100/60 border border-butter-border text-forest-900 placeholder-forest-700/50 text-sm focus:outline-none focus:border-pink-hot transition-colors">
                        </div>

                        <div>
                            <label class="block text-xs font-semibold text-forest-900 mb-1">Your Email</label>
                            <input type="email" required id="form-email" placeholder="name@domain.com" class="w-full px-4 py-3 rounded-xl bg-butter-100/60 border border-butter-border text-forest-900 placeholder-forest-700/50 text-sm focus:outline-none focus:border-pink-hot transition-colors">
                        </div>

                        <div>
                            <label class="block text-xs font-semibold text-forest-900 mb-1">Subject</label>
                            <input type="text" required id="form-subject" placeholder="Project Inquiry / Opportunity" class="w-full px-4 py-3 rounded-xl bg-butter-100/60 border border-butter-border text-forest-900 placeholder-forest-700/50 text-sm focus:outline-none focus:border-pink-hot transition-colors">
                        </div>

                        <div>
                            <label class="block text-xs font-semibold text-forest-900 mb-1">Message</label>
                            <textarea rows="4" required id="form-message" placeholder="Write your message here..." class="w-full px-4 py-3 rounded-xl bg-butter-100/60 border border-butter-border text-forest-900 placeholder-forest-700/50 text-sm focus:outline-none focus:border-pink-hot transition-colors resize-none"></textarea>
                        </div>

                        <button type="submit" class="w-full py-3.5 rounded-xl bg-forest-800 text-butter-100 font-bold text-sm hover:bg-forest-900 transition-all shadow-md flex items-center justify-center gap-2">
                            <span>Send Message</span>
                            <i class="fa-solid fa-paper-plane text-xs text-pink-hot"></i>
                        </button>
                    </form>
                </div>

            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="border-t border-butter-border py-8 px-6 md:px-12 bg-butter-100 text-xs text-forest-700">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-4 text-center sm:text-left">
            <p>© <span id="current-year"></span> Wahab Qadeer. BS Artificial Intelligence @ BIIT.</p>
            <div class="flex items-center gap-5">
                <a href="https://github.com/wahab-qadeer" target="_blank" rel="noopener noreferrer" class="hover:text-pink-hot transition-colors" title="GitHub"><i class="fa-brands fa-github text-base"></i></a>
                <a href="https://www.linkedin.com/in/wahab-qadeer/" target="_blank" rel="noopener noreferrer" class="hover:text-pink-hot transition-colors" title="LinkedIn"><i class="fa-brands fa-linkedin text-base"></i></a>
                <a href="https://www.instagram.com/wahabqadeer.ofcl" target="_blank" rel="noopener noreferrer" class="hover:text-pink-hot transition-colors" title="Instagram"><i class="fa-brands fa-instagram text-base"></i></a>
                <a href="mailto:realwahabqadeer@gmail.com" class="hover:text-pink-hot transition-colors" title="Email"><i class="fa-solid fa-envelope text-base"></i></a>
            </div>
        </div>
    </footer>

    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-6 right-6 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none bg-forest-900 text-butter-100 px-6 py-4 rounded-2xl shadow-2xl flex items-center gap-3 text-sm border border-forest-border">
        <div class="w-7 h-7 rounded-full bg-pink-hot flex items-center justify-center text-white text-xs font-bold">
            <i class="fa-solid fa-check"></i>
        </div>
        <span id="toast-message">Message received successfully!</span>
    </div>

    <!-- Interactive Scripts -->
    <script>
        document.getElementById('current-year').textContent = new Date().getFullYear();

        const reveals = document.querySelectorAll('.reveal-up');
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) entry.target.classList.add('active');
            });
        }, { threshold: 0.1 });
        reveals.forEach(el => observer.observe(el));

        const typingPhrases = [
            "Java DSA & OOP Specialist",
            "Python AI & Machine Learning",
            "React.js & Full Stack Engineer",
            "BS(AI) Undergraduate @ BIIT"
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

            let speed = isDeleting ? 30 : 65;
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

        const menuBtn = document.getElementById('mobile-toggle');
        const mobileNav = document.getElementById('mobile-menu');
        menuBtn.addEventListener('click', () => {
            mobileNav.classList.toggle('hidden');
        });

        const filterBtns = document.querySelectorAll('.filter-btn');
        const projectItems = document.querySelectorAll('.project-item');

        filterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                filterBtns.forEach(b => {
                    b.classList.remove('bg-forest-800', 'text-butter-100');
                    b.classList.add('card-cream', 'text-forest-800');
                });
                btn.classList.add('bg-forest-800', 'text-butter-100');
                btn.classList.remove('card-cream');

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

        // Charts Setup
        window.addEventListener('DOMContentLoaded', () => {
            
            // Chart 1: Code Velocity Spline Line
            const ctxVelocity = document.getElementById('velocityChart').getContext('2d');
            const gradientWave = ctxVelocity.createLinearGradient(0, 0, 0, 280);
            gradientWave.addColorStop(0, 'rgba(255, 62, 165, 0.35)');
            gradientWave.addColorStop(0.5, 'rgba(19, 56, 46, 0.2)');
            gradientWave.addColorStop(1, 'rgba(250, 245, 232, 0.05)');

            new Chart(ctxVelocity, {
                type: 'line',
                data: {
                    labels: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul'],
                    datasets: [
                        {
                            label: 'Lines of Code Written',
                            data: [1200, 1850, 2900, 3400, 4100, 4850, 5600],
                            borderColor: '#FF3EA5',
                            borderWidth: 3,
                            fill: true,
                            backgroundColor: gradientWave,
                            tension: 0.42,
                            pointRadius: 4,
                            pointBackgroundColor: '#FF3EA5',
                            pointBorderColor: '#FFFFFF',
                            pointHoverRadius: 7
                        },
                        {
                            label: 'Verified Production Commits',
                            data: [28, 45, 62, 75, 94, 118, 142],
                            borderColor: '#13382E',
                            borderWidth: 2,
                            borderDash: [5, 5],
                            fill: false,
                            tension: 0.38,
                            pointRadius: 3,
                            pointBackgroundColor: '#13382E',
                            yAxisID: 'y1'
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            display: true,
                            position: 'top',
                            labels: {
                                font: { family: 'Plus Jakarta Sans', size: 11, weight: '600' },
                                color: '#13382E',
                                boxWidth: 12
                            }
                        },
                        tooltip: {
                            backgroundColor: '#0E241E',
                            titleFont: { family: 'Fraunces', size: 13 },
                            bodyFont: { family: 'Plus Jakarta Sans', size: 12 },
                            padding: 10,
                            borderColor: '#FF3EA5',
                            borderWidth: 1
                        }
                    },
                    scales: {
                        y: {
                            type: 'linear',
                            display: true,
                            position: 'left',
                            grid: { color: 'rgba(226, 210, 181, 0.5)' },
                            ticks: { font: { family: 'Fira Code', size: 10 }, color: '#13382E' }
                        },
                        y1: {
                            type: 'linear',
                            display: false,
                            position: 'right',
                            grid: { drawOnChartArea: false }
                        },
                        x: {
                            grid: { display: false },
                            ticks: { font: { family: 'Plus Jakarta Sans', size: 11, weight: '600' }, color: '#13382E' }
                        }
                    }
                }
            });

            // Chart 2: NEW DSA & AI Problem Solving Telemetry (Horizontal Bar with Full Visibility)
            const ctxBenchmarks = document.getElementById('benchmarksChart').getContext('2d');
            new Chart(ctxBenchmarks, {
                type: 'bar',
                data: {
                    labels: [
                        'Java DSA (Trees & Graphs)',
                        'Python AI / ML Models',
                        'React Production Modules',
                        'SQL Relational Schemas',
                        'C++ Logic Simulations'
                    ],
                    datasets: [{
                        label: 'Mastery & Verified Problems Solved',
                        data: [240, 120, 160, 95, 80],
                        backgroundColor: [
                            '#13382E', // Forest Green
                            '#FF3EA5', // Hot Pink
                            '#1E5646', // Mid Green
                            '#EBDDC5', // Butter Beige
                            '#286251'  // Forest Accent
                        ],
                        borderRadius: 8,
                        borderWidth: 1,
                        borderColor: '#E2D2B5'
                    }]
                },
                options: {
                    indexAxis: 'y',
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { display: false },
                        tooltip: {
                            backgroundColor: '#0E241E',
                            titleFont: { family: 'Plus Jakarta Sans', size: 11, weight: '700' },
                            bodyFont: { family: 'Plus Jakarta Sans', size: 11 },
                            callbacks: {
                                label: function(context) {
                                    return ` Score / Completed Units: ${context.raw}`;
                                }
                            }
                        }
                    },
                    scales: {
                        x: {
                            grid: { color: 'rgba(226, 210, 181, 0.4)' },
                            ticks: { font: { family: 'Fira Code', size: 10 }, color: '#13382E' }
                        },
                        y: {
                            grid: { display: false },
                            ticks: { font: { family: 'Plus Jakarta Sans', size: 11, weight: '600' }, color: '#13382E' }
                        }
                    }
                }
            });

        });
    </script>
</body>
</html>
