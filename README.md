
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio | Software Engineer</title>

    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500;600&family=Inter:wght@300;400;500;600;700&family=Space+Grotesk:wght@500;600;700;800&display=swap" rel="stylesheet">

    <!-- FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        heading: ['"Space Grotesk"', 'sans-serif'],
                        body: ['Inter', 'sans-serif'],
                        code: ['"Fira Code"', 'monospace'],
                    },
                    colors: {
                        system: { 950: '#020806', 900: '#03120f', 800: '#06241e', 700: '#09362d' },
                        neon: { emerald: '#10b981', teal: '#14b8a6', lime: '#a3e635', cyan: '#06b6d4' }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #020806;
            color: #e2e8f0;
            font-family: 'Inter', sans-serif;
            overflow-x: hidden;
        }
        h1, h2, h3, .font-heading { font-family: 'Space Grotesk', sans-serif; }
        
        #ambient-canvas {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            z-index: -10; pointer-events: none; opacity: 0.6;
        }

        .glass-card {
            background: rgba(6, 36, 30, 0.45);
            backdrop-filter: blur(14px);
            border: 1px solid rgba(20, 184, 166, 0.2);
            transition: all 0.35s ease;
        }
        .glass-card:hover {
            background: rgba(9, 54, 45, 0.65);
            border-color: rgba(16, 185, 129, 0.5);
            transform: translateY(-4px);
            box-shadow: 0 10px 30px rgba(16, 185, 129, 0.18);
        }

        .image-showcase {
            position: relative;
            max-width: 360px;
            margin: 0 auto;
            border-radius: 1.5rem;
            padding: 8px;
            background: linear-gradient(145deg, rgba(20,184,166,0.35), rgba(3,18,15,0.9));
            box-shadow: 0 20px 45px rgba(0,0,0,0.6);
            animation: floatSmooth 6s ease-in-out infinite;
        }
        @keyframes floatSmooth {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .text-gradient {
            background: linear-gradient(135deg, #10b981 0%, #14b8a6 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .text-gradient-lime {
            background: linear-gradient(135deg, #10b981 0%, #a3e635 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .reveal-up {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.7s ease, transform 0.7s ease;
        }
        .reveal-up.active { opacity: 1; transform: translateY(0); }

        .type-caret::after {
            content: '';
            display: inline-block;
            width: 3px;
            height: 1em;
            background-color: #10b981;
            margin-left: 4px;
            vertical-align: middle;
            animation: blink 1s step-end infinite;
        }
        @keyframes blink { 50% { opacity: 0; } }

        .chart-container {
            position: relative;
            width: 100%;
            height: 280px;
        }

        ::-webkit-scrollbar { width: 7px; }
        ::-webkit-scrollbar-track { background: #020806; }
        ::-webkit-scrollbar-thumb { background: #09362d; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #10b981; }
    </style>
</head>
<body class="selection:bg-neon-emerald/30 selection:text-neon-lime">

    <canvas id="ambient-canvas"></canvas>

    <!-- Header Navigation -->
    <header class="fixed top-0 left-0 w-full z-50 py-4 px-6 md:px-12 backdrop-blur-md bg-system-950/80 border-b border-system-700/50">
        <div class="max-w-7xl mx-auto flex items-center justify-between">
            <a href="#hero" class="flex items-center gap-2 group">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-neon-emerald to-neon-teal flex items-center justify-center text-system-950 font-bold text-lg shadow-lg shadow-neon-emerald/20">
                    &lt;/&gt;
                </div>
                <span class="font-heading font-bold text-xl text-white group-hover:text-neon-emerald transition-colors">
                    Dev<span class="text-neon-teal">Profile</span>
                </span>
            </a>

            <nav class="hidden md:flex items-center gap-8 text-sm font-medium">
                <a href="#skills" class="text-gray-300 hover:text-neon-emerald transition-colors">Skills & Analytics</a>
                <a href="#projects" class="text-gray-300 hover:text-neon-emerald transition-colors">Projects</a>
                <a href="#contact" class="px-5 py-2 rounded-full border border-neon-teal/40 bg-neon-teal/10 text-neon-teal hover:bg-neon-teal hover:text-system-950 transition-all">
                    Contact
                </a>
            </nav>

            <button id="mobile-toggle" class="md:hidden text-gray-300 hover:text-neon-emerald text-xl">
                <i class="fa-solid fa-bars"></i>
            </button>
        </div>

        <div id="mobile-nav" class="hidden md:hidden pt-4 pb-2 border-t border-system-800 mt-3 flex flex-col gap-3">
            <a href="#skills" class="text-gray-300 hover:text-neon-emerald">Skills & Analytics</a>
            <a href="#projects" class="text-gray-300 hover:text-neon-emerald">Projects</a>
            <a href="#contact" class="text-neon-teal font-semibold">Contact</a>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="hero" class="min-h-screen pt-32 pb-20 flex items-center px-6 md:px-12">
        <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Image Showcase -->
            <div class="lg:col-span-5 flex justify-center order-2 lg:order-1 reveal-up">
                <div class="image-showcase">
                    <img src="https://images.unsplash.com/photo-1507238691740-187a5b1d37b8?auto=format&fit=crop&w=700&q=80" alt="Developer Profile" class="w-full h-auto rounded-xl object-cover">
                    <div class="mt-3 text-center">
                        <span class="text-xs font-code text-neon-emerald bg-system-950/80 px-3 py-1 rounded-full border border-neon-emerald/30">
                            Available for Development Roles
                        </span>
                    </div>
                </div>
            </div>

            <!-- Content -->
            <div class="lg:col-span-7 space-y-6 order-1 lg:order-2 reveal-up">
                <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-system-800/60 border border-neon-teal/30 text-neon-teal text-xs tracking-wide uppercase font-code">
                    <i class="fa-solid fa-code text-neon-lime"></i> Software Engineer &amp; Full Stack Developer
                </div>

                <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold text-white leading-tight">
                    Engineering Modern Web Apps With <span class="text-gradient">React, JavaScript</span> &amp; <span class="text-gradient-lime">Python</span>.
                </h1>

                <div class="text-lg md:text-xl text-gray-300">
                    <span>Expertise in </span>
                    <span id="typed-text" class="text-neon-emerald font-semibold type-caret"></span>
                </div>

                <p class="text-gray-400 text-base md:text-lg max-w-2xl leading-relaxed">
                    Building scalable, responsive, and reliable web applications. Creating interactive user interfaces and robust application logic with modern industry standards.
                </p>

                <div class="flex flex-wrap items-center gap-4 pt-2">
                    <a href="#projects" class="px-7 py-3 rounded-xl bg-gradient-to-r from-neon-emerald to-neon-teal text-system-950 font-bold hover:shadow-lg hover:shadow-neon-emerald/30 transition-all flex items-center gap-2">
                        <span>View Projects</span>
                        <i class="fa-solid fa-arrow-down text-xs"></i>
                    </a>
                    <a href="#skills" class="px-7 py-3 rounded-xl glass-card text-white hover:text-neon-emerald font-medium transition-all">
                        Technical Skills
                    </a>
                </div>

                <!-- Skills Quick Row -->
                <div class="pt-6 border-t border-system-800/80 flex flex-wrap items-center gap-6 text-gray-300 text-sm">
                    <div class="flex items-center gap-2">
                        <i class="fa-brands fa-js text-yellow-400 text-lg"></i>
                        <span>JavaScript</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <i class="fa-brands fa-react text-neon-cyan text-lg"></i>
                        <span>React JS</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <i class="fa-brands fa-python text-neon-emerald text-lg"></i>
                        <span>Python</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills & Animated Graphs Section -->
    <section id="skills" class="py-20 px-6 md:px-12 bg-system-950/60 border-t border-system-800/50">
        <div class="max-w-7xl mx-auto">
            <div class="text-center max-w-3xl mx-auto mb-14 reveal-up">
                <span class="text-xs uppercase tracking-widest text-neon-teal font-code font-semibold">Technical Profile</span>
                <h2 class="text-3xl md:text-4xl font-bold text-white mt-2">Skills &amp; Performance Telemetry</h2>
                <div class="w-16 h-1 bg-gradient-to-r from-neon-emerald to-neon-lime mx-auto mt-4 rounded-full"></div>
            </div>

            <!-- Graphs Container -->
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 mb-12">
                <!-- Chart 1: Skill Distribution -->
                <div class="glass-card p-6 rounded-2xl reveal-up">
                    <div class="flex items-center justify-between mb-4 pb-2 border-b border-system-700/50">
                        <h3 class="font-bold text-white flex items-center gap-2 text-base">
                            <i class="fa-solid fa-chart-pie text-neon-emerald"></i> Proficiency Breakdown
                        </h3>
                        <span class="text-xs font-code text-neon-teal">Chart.js Radar</span>
                    </div>
                    <div class="chart-container">
                        <canvas id="radarChart"></canvas>
                    </div>
                </div>

                <!-- Chart 2: Proficiency Rating -->
                <div class="glass-card p-6 rounded-2xl reveal-up">
                    <div class="flex items-center justify-between mb-4 pb-2 border-b border-system-700/50">
                        <h3 class="font-bold text-white flex items-center gap-2 text-base">
                            <i class="fa-solid fa-chart-column text-neon-lime"></i> Mastery Levels (%)
                        </h3>
                        <span class="text-xs font-code text-neon-lime">Chart.js Bars</span>
                    </div>
                    <div class="chart-container">
                        <canvas id="barChart"></canvas>
                    </div>
                </div>
            </div>

            <!-- Skill Badges -->
            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-4 reveal-up">
                <div class="glass-card p-4 rounded-xl text-center">
                    <i class="fa-brands fa-js text-3xl text-yellow-400 mb-2"></i>
                    <h4 class="font-semibold text-white text-sm">JavaScript</h4>
                    <span class="text-xs text-neon-emerald font-code">ES6+ / Async</span>
                </div>
                <div class="glass-card p-4 rounded-xl text-center">
                    <i class="fa-brands fa-react text-3xl text-neon-cyan mb-2"></i>
                    <h4 class="font-semibold text-white text-sm">React JS</h4>
                    <span class="text-xs text-neon-cyan font-code">Hooks / State</span>
                </div>
                <div class="glass-card p-4 rounded-xl text-center">
                    <i class="fa-brands fa-python text-3xl text-neon-emerald mb-2"></i>
                    <h4 class="font-semibold text-white text-sm">Python</h4>
                    <span class="text-xs text-neon-emerald font-code">Core / Backend</span>
                </div>
                <div class="glass-card p-4 rounded-xl text-center">
                    <i class="fa-brands fa-html5 text-3xl text-orange-500 mb-2"></i>
                    <h4 class="font-semibold text-white text-sm">HTML5 / CSS3</h4>
                    <span class="text-xs text-orange-400 font-code">Responsive</span>
                </div>
                <div class="glass-card p-4 rounded-xl text-center">
                    <i class="fa-solid fa-wind text-3xl text-neon-teal mb-2"></i>
                    <h4 class="font-semibold text-white text-sm">Tailwind CSS</h4>
                    <span class="text-xs text-neon-teal font-code">Utility Styling</span>
                </div>
                <div class="glass-card p-4 rounded-xl text-center">
                    <i class="fa-brands fa-git-alt text-3xl text-red-400 mb-2"></i>
                    <h4 class="font-semibold text-white text-sm">Git &amp; GitHub</h4>
                    <span class="text-xs text-red-400 font-code">Version Control</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Featured Projects Section -->
    <section id="projects" class="py-20 px-6 md:px-12 border-t border-system-800/50">
        <div class="max-w-7xl mx-auto">
            <div class="text-center max-w-3xl mx-auto mb-14 reveal-up">
                <span class="text-xs uppercase tracking-widest text-neon-lime font-code font-semibold">Latest Work</span>
                <h2 class="text-3xl md:text-4xl font-bold text-white mt-2">Featured Projects</h2>
                <div class="w-16 h-1 bg-gradient-to-r from-neon-emerald to-neon-lime mx-auto mt-4 rounded-full"></div>
            </div>

            <!-- Two New Projects -->
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                
                <!-- Project 1: Campus Connect -->
                <div class="glass-card rounded-2xl overflow-hidden flex flex-col justify-between reveal-up group">
                    <div class="bg-gradient-to-tr from-system-900 to-system-800 p-8 border-b border-system-700/50">
                        <div class="flex items-center justify-between mb-4">
                            <span class="px-3 py-1 rounded-full text-xs font-semibold bg-neon-emerald/20 text-neon-emerald border border-neon-emerald/40 flex items-center gap-1.5">
                                <span class="w-2 h-2 rounded-full bg-neon-emerald animate-ping"></span> Live Project
                            </span>
                            <span class="text-xs font-code text-gray-400">Web Application</span>
                        </div>
                        <div class="w-12 h-12 rounded-xl bg-system-950/80 border border-neon-teal/40 flex items-center justify-center text-xl text-neon-emerald mb-3">
                            <i class="fa-solid fa-graduation-cap"></i>
                        </div>
                        <h3 class="text-2xl font-bold text-white group-hover:text-neon-emerald transition-colors">Campus Connect</h3>
                    </div>

                    <div class="p-8 flex-1 flex flex-col justify-between space-y-6">
                        <p class="text-gray-300 text-sm md:text-base leading-relaxed">
                            A connected platform built for modern educational communities. Seamlessly facilitates student networking, campus resources, study collaboration, and updates within an intuitive interface.
                        </p>

                        <div class="flex flex-wrap gap-2">
                            <span class="px-2.5 py-1 text-xs rounded-md bg-system-800 text-neon-emerald border border-system-700">JavaScript</span>
                            <span class="px-2.5 py-1 text-xs rounded-md bg-system-800 text-neon-teal border border-system-700">React JS</span>
                            <span class="px-2.5 py-1 text-xs rounded-md bg-system-800 text-neon-cyan border border-system-700">Web App</span>
                        </div>

                        <!-- Direct Links Requested -->
                        <div class="pt-4 border-t border-system-800 flex flex-wrap gap-4">
                            <a href="https://lnkd.in/dqvH5xpi" target="_blank" rel="noopener noreferrer" class="flex-1 min-w-[140px] text-center px-4 py-2.5 rounded-xl bg-neon-emerald text-system-950 font-bold hover:bg-neon-lime transition-all flex items-center justify-center gap-2 text-sm shadow-md shadow-neon-emerald/20">
                                <span>🌐 Live App</span>
                                <i class="fa-solid fa-arrow-up-right-from-square text-xs"></i>
                            </a>
                            <a href="https://lnkd.in/d8MYczd4" target="_blank" rel="noopener noreferrer" class="flex-1 min-w-[140px] text-center px-4 py-2.5 rounded-xl border border-system-600 bg-system-900/80 hover:border-neon-teal text-white font-medium hover:text-neon-teal transition-all flex items-center justify-center gap-2 text-sm">
                                <i class="fa-brands fa-github text-base"></i>
                                <span>📂 GitHub</span>
                            </a>
                        </div>
                    </div>
                </div>

                <!-- Project 2: taskflow_todo -->
                <div class="glass-card rounded-2xl overflow-hidden flex flex-col justify-between reveal-up group">
                    <div class="bg-gradient-to-tr from-system-900 to-system-800 p-8 border-b border-system-700/50">
                        <div class="flex items-center justify-between mb-4">
                            <span class="px-3 py-1 rounded-full text-xs font-semibold bg-neon-teal/20 text-neon-teal border border-neon-teal/40 flex items-center gap-1.5">
                                <span class="w-2 h-2 rounded-full bg-neon-teal animate-ping"></span> Live Project
                            </span>
                            <span class="text-xs font-code text-gray-400">Productivity Tool</span>
                        </div>
                        <div class="w-12 h-12 rounded-xl bg-system-950/80 border border-neon-teal/40 flex items-center justify-center text-xl text-neon-teal mb-3">
                            <i class="fa-solid fa-list-check"></i>
                        </div>
                        <h3 class="text-2xl font-bold text-white group-hover:text-neon-teal transition-colors">TaskFlow ToDo</h3>
                    </div>

                    <div class="p-8 flex-1 flex flex-col justify-between space-y-6">
                        <p class="text-gray-300 text-sm md:text-base leading-relaxed">
                            A productivity application designed for smart workflow management, task prioritization, status tracking, and seamless state persistence for everyday execution.
                        </p>

                        <div class="flex flex-wrap gap-2">
                            <span class="px-2.5 py-1 text-xs rounded-md bg-system-800 text-yellow-300 border border-system-700">JavaScript</span>
                            <span class="px-2.5 py-1 text-xs rounded-md bg-system-800 text-neon-teal border border-system-700">Frontend State</span>
                            <span class="px-2.5 py-1 text-xs rounded-md bg-system-800 text-neon-lime border border-system-700">Responsive UI</span>
                        </div>

                        <!-- Direct Links Requested -->
                        <div class="pt-4 border-t border-system-800 flex flex-wrap gap-4">
                            <a href="https://lnkd.in/dn9DNFFW" target="_blank" rel="noopener noreferrer" class="flex-1 min-w-[140px] text-center px-4 py-2.5 rounded-xl bg-neon-teal text-system-950 font-bold hover:bg-neon-lime transition-all flex items-center justify-center gap-2 text-sm shadow-md shadow-neon-teal/20">
                                <span>🌐 Live App</span>
                                <i class="fa-solid fa-arrow-up-right-from-square text-xs"></i>
                            </a>
                            <a href="https://lnkd.in/dDqVCzcB" target="_blank" rel="noopener noreferrer" class="flex-1 min-w-[140px] text-center px-4 py-2.5 rounded-xl border border-system-600 bg-system-900/80 hover:border-neon-teal text-white font-medium hover:text-neon-teal transition-all flex items-center justify-center gap-2 text-sm">
                                <i class="fa-brands fa-github text-base"></i>
                                <span>💻 GitHub</span>
                            </a>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- Contact & Footer Section -->
    <footer id="contact" class="py-16 px-6 md:px-12 bg-system-950 border-t border-system-800">
        <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6 text-center md:text-left">
            <div>
                <h3 class="font-heading font-bold text-xl text-white">Let's Build Something Great Together</h3>
                <p class="text-gray-400 text-sm mt-1">Available for software engineering roles, collaborations, and projects.</p>
            </div>
            <div class="flex items-center gap-4">
                <a href="https://lnkd.in/d8MYczd4" target="_blank" rel="noopener noreferrer" class="w-10 h-10 rounded-xl glass-card flex items-center justify-center text-gray-300 hover:text-neon-emerald transition-colors" title="GitHub">
                    <i class="fa-brands fa-github"></i>
                </a>
                <a href="#hero" class="w-10 h-10 rounded-xl glass-card flex items-center justify-center text-gray-300 hover:text-neon-lime transition-colors" title="Back to top">
                    <i class="fa-solid fa-arrow-up"></i>
                </a>
            </div>
        </div>
    </footer>

    <!-- Interactive Scripts: Particle Canvas, Typing, Chart.js & Observers -->
    <script>
        // Ambient Particle Canvas Animation
        const canvas = document.getElementById('ambient-canvas');
        const ctx = canvas.getContext('2d');
        let particles = [];

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        class Particle {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 2 + 0.8;
                this.speedX = (Math.random() - 0.5) * 0.5;
                this.speedY = (Math.random() - 0.5) * 0.5;
                this.color = Math.random() > 0.5 ? 'rgba(16, 185, 129, 0.4)' : 'rgba(20, 184, 166, 0.35)';
            }
            update() {
                this.x += this.speedX;
                this.y += this.speedY;
                if (this.x < 0 || this.x > canvas.width) this.speedX *= -1;
                if (this.y < 0 || this.y > canvas.height) this.speedY *= -1;
            }
            draw() {
                ctx.fillStyle = this.color;
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fill();
            }
        }

        function initParticles() {
            particles = [];
            const count = Math.min(Math.floor(window.innerWidth / 20), 45);
            for (let i = 0; i < count; i++) {
                particles.push(new Particle());
            }
        }
        initParticles();

        function animateCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach(p => {
                p.update();
                p.draw();
            });
            requestAnimationFrame(animateCanvas);
        }
        animateCanvas();

        // Typing Effect
        const phrases = [
            "Modern JavaScript Applications",
            "Reactive React JS Interfaces",
            "Scalable Python Backend Code",
            "Clean Architecture & UX Design"
        ];
        let pIndex = 0, charIndex = 0, isDeleting = false;
        const typedEl = document.getElementById('typed-text');

        function typeLoop() {
            const current = phrases[pIndex];
            if (isDeleting) {
                typedEl.textContent = current.substring(0, charIndex - 1);
                charIndex--;
            } else {
                typedEl.textContent = current.substring(0, charIndex + 1);
                charIndex++;
            }

            let speed = isDeleting ? 40 : 80;
            if (!isDeleting && charIndex === current.length) {
                speed = 1800;
                isDeleting = true;
            } else if (isDeleting && charIndex === 0) {
                isDeleting = false;
                pIndex = (pIndex + 1) % phrases.length;
                speed = 400;
            }
            setTimeout(typeLoop, speed);
        }
        typeLoop();

        // Mobile Nav Toggle
        const toggleBtn = document.getElementById('mobile-toggle');
        const mobileNav = document.getElementById('mobile-nav');
        toggleBtn.addEventListener('click', () => {
            mobileNav.classList.toggle('hidden');
        });

        // Intersection Observer for Scroll Reveals
        const revealElements = document.querySelectorAll('.reveal-up');
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, { threshold: 0.1 });
        revealElements.forEach(el => observer.observe(el));

        // Chart.js Graphs Setup
        window.addEventListener('DOMContentLoaded', () => {
            // Radar Chart: Skill Spectrum
            const ctxRadar = document.getElementById('radarChart').getContext('2d');
            new Chart(ctxRadar, {
                type: 'radar',
                data: {
                    labels: ['JavaScript', 'React JS', 'Python', 'Tailwind/CSS', 'Git/GitHub', 'REST APIs'],
                    datasets: [{
                        label: 'Proficiency',
                        data: [92, 88, 85, 90, 86, 84],
                        backgroundColor: 'rgba(16, 185, 129, 0.25)',
                        borderColor: '#10b981',
                        borderWidth: 2,
                        pointBackgroundColor: '#14b8a6',
                        pointBorderColor: '#ffffff',
                        pointHoverBackgroundColor: '#a3e635'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { display: false } },
                    scales: {
                        r: {
                            angleLines: { color: 'rgba(20, 184, 166, 0.2)' },
                            grid: { color: 'rgba(20, 184, 166, 0.15)' },
                            pointLabels: { color: '#cbd5e1', font: { family: 'Inter', size: 11 } },
                            ticks: { display: false, min: 0, max: 100 }
                        }
                    }
                }
            });

            // Bar Chart: Core Capabilities
            const ctxBar = document.getElementById('barChart').getContext('2d');
            new Chart(ctxBar, {
                type: 'bar',
                data: {
                    labels: ['JavaScript', 'React JS', 'Python', 'Tailwind', 'Git'],
                    datasets: [{
                        label: 'Mastery (%)',
                        data: [92, 88, 85, 90, 86],
                        backgroundColor: [
                            'rgba(250, 204, 21, 0.8)',
                            'rgba(6, 182, 212, 0.8)',
                            'rgba(16, 185, 129, 0.8)',
                            'rgba(20, 184, 166, 0.8)',
                            'rgba(249, 115, 22, 0.8)'
                        ],
                        borderRadius: 8
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { display: false } },
                    scales: {
                        y: {
                            min: 0,
                            max: 100,
                            grid: { color: 'rgba(255, 255, 255, 0.08)' },
                            ticks: { color: '#94a3b8' }
                        },
                        x: {
                            grid: { display: false },
                            ticks: { color: '#cbd5e1', font: { family: 'Inter' } }
                        }
                    }
                }
            });
        });
    </script>
</body>
</html>
