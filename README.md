# shiyanshahriar.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cinematic Video Editor & Storyteller | Portfolio</title>
    <!-- Tailwind CSS for modern, responsive layout -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Syne for headings, Inter for body -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Syne:wght@700;800&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        heading: ['Syne', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            dark: '#0a0a0a',
                            card: '#121212',
                            accent: '#c5a880', /* Cinematic Warm Gold */
                            accentHover: '#b3956d',
                            textMuted: '#8e8e93',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        html {
            scroll-behavior: smooth;
        }
        /* Custom scrollbar for dark theme */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0a0a0a;
        }
        ::-webkit-scrollbar-thumb {
            background: #262626;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #c5a880;
        }
    </style>
</head>
<body class="bg-brand-dark text-gray-100 font-sans antialiased selection:bg-brand-accent selection:text-brand-dark">

    <!-- Header / Navigation -->
    <header class="fixed top-0 left-0 w-full z-50 bg-brand-dark/80 backdrop-blur-md border-b border-white/5">
        <div class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
            <a href="#" class="font-heading text-xl tracking-wider text-white">
                ALEX <span class="text-brand-accent">MERCER</span>
            </a>
            <nav class="hidden md:flex items-center space-x-8 text-sm font-medium tracking-wide">
                <a href="#reel" class="hover:text-brand-accent transition-colors">Showreel</a>
                <a href="#work" class="hover:text-brand-accent transition-colors">Selected Work</a>
                <a href="#services" class="hover:text-brand-accent transition-colors">Services</a>
                <a href="#about" class="hover:text-brand-accent transition-colors">About</a>
                <a href="#contact" class="px-4 py-2 bg-white/5 hover:bg-white/10 border border-white/10 rounded transition-all text-xs font-semibold uppercase tracking-widest text-brand-accent">Get In Touch</a>
            </nav>
            <!-- Mobile Menu Button (simplified) -->
            <button class="md:hidden text-gray-400 hover:text-white focus:outline-none" onclick="toggleMobileMenu()">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
            </button>
        </div>
        <!-- Mobile Navigation Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-brand-dark border-b border-white/5 px-6 py-4 space-y-3">
            <a href="#reel" class="block text-sm py-2 hover:text-brand-accent">Showreel</a>
            <a href="#work" class="block text-sm py-2 hover:text-brand-accent">Selected Work</a>
            <a href="#services" class="block text-sm py-2 hover:text-brand-accent">Services</a>
            <a href="#about" class="block text-sm py-2 hover:text-brand-accent">About</a>
            <a href="#contact" class="block text-sm py-2 text-brand-accent font-semibold">Get In Touch</a>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="relative h-screen flex items-center justify-center overflow-hidden pt-20">
        <!-- Background Video / Image Placeholder -->
        <div class="absolute inset-0 z-0">
            <div class="absolute inset-0 bg-gradient-to-t from-brand-dark via-brand-dark/40 to-brand-dark/80 z-10"></div>
            <!-- Dynamic placeholder pattern; replace with a muted autoplaying HTML5 video for high production value -->
            <img src="https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?auto=format&fit=crop&q=80&w=2070" 
                 alt="Cinematic Background" 
                 class="w-full h-full object-cover opacity-30 scale-105 filter blur-[2px]">
        </div>

        <div class="relative z-20 text-center px-6 max-w-4xl mx-auto">
            <span class="text-brand-accent font-semibold tracking-widest uppercase text-xs md:text-sm mb-4 block">Cinematic Editor & Colorist</span>
            <h1 class="font-heading text-4xl md:text-7xl lg:text-8xl tracking-tight leading-none mb-6 text-white">
                Visualizing <span class="italic font-light">Stories</span> That Stay.
            </h1>
            <p class="text-brand-textMuted text-base md:text-xl max-w-2xl mx-auto mb-10 font-light leading-relaxed">
                Specializing in commercial, narrative, and documentary post-production. Giving rhythm, tone, and pacing to raw emotion.
            </p>
            <div class="flex flex-col sm:flex-row justify-center items-center gap-4">
                <a href="#reel" class="w-full sm:w-auto px-8 py-4 bg-brand-accent text-brand-dark font-semibold rounded hover:bg-brand-accentHover transition-colors duration-300 text-sm tracking-wide">
                    Watch Showreel
                </a>
                <a href="#work" class="w-full sm:w-auto px-8 py-4 border border-white/20 text-white rounded hover:bg-white/5 transition-colors duration-300 text-sm tracking-wide">
                    View Portfolio
                </a>
            </div>
        </div>

        <!-- Scroll Indicator -->
        <div class="absolute bottom-8 left-1/2 -translate-x-1/2 z-20 flex flex-col items-center">
            <span class="text-[10px] tracking-widest uppercase text-brand-textMuted mb-2">Scroll</span>
            <div class="w-[1px] h-12 bg-white/20 relative overflow-hidden">
                <div class="absolute top-0 left-0 w-full h-1/2 bg-brand-accent animate-bounce"></div>
            </div>
        </div>
    </section>

    <!-- Showreel Section (Featured Embed) -->
    <section id="reel" class="py-24 px-6 max-w-7xl mx-auto scroll-mt-20">
        <div class="text-center mb-12">
            <h2 class="font-heading text-3xl md:text-5xl mb-4 text-white">2026 Showreel</h2>
            <p class="text-brand-textMuted max-w-lg mx-auto text-sm md:text-base">A compilation of projects highlighting pacing, style, color grading, and creative narrative direction.</p>
        </div>

        <!-- Video Player Container (Widescreen 2.39:1 / Cinemascope ratio) -->
        <div class="relative aspect-[2.39/1] max-w-6xl mx-auto bg-brand-card rounded-lg overflow-hidden border border-white/10 shadow-2xl">
            <!-- Replace standard YouTube link with your custom Vimeo/YouTube embed code -->
            <iframe class="absolute top-0 left-0 w-full h-full" 
                    src="https://www.youtube.com/embed/dQw4w9WgXcQ?autoplay=0&mute=1" 
                    title="Showreel 2026" 
                    frameborder="0" 
                    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
                    allowfullscreen>
            </iframe>
        </div>
    </section>

    <!-- Selected Works Grid -->
    <section id="work" class="py-24 bg-brand-card/50 border-y border-white/5 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-6">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-end mb-16 gap-4">
                <div>
                    <span class="text-brand-accent font-semibold tracking-widest uppercase text-xs block mb-2">Projects</span>
                    <h2 class="font-heading text-3xl md:text-5xl text-white">Selected Works</h2>
                </div>
                <!-- Simple client side filter (UI visual only for now) -->
                <div class="flex flex-wrap gap-2 text-xs font-semibold tracking-wider uppercase">
                    <button class="px-4 py-2 bg-brand-accent text-brand-dark rounded">All</button>
                    <button class="px-4 py-2 bg-white/5 hover:bg-white/10 text-white rounded transition-colors">Commercial</button>
                    <button class="px-4 py-2 bg-white/5 hover:bg-white/10 text-white rounded transition-colors">Narrative</button>
                    <button class="px-4 py-2 bg-white/5 hover:bg-white/10 text-white rounded transition-colors">Music Video</button>
                </div>
            </div>

            <!-- Video Grid -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Card 1 -->
                <div class="group cursor-pointer">
                    <div class="relative aspect-video rounded-md overflow-hidden bg-brand-dark mb-4 border border-white/5">
                        <img src="https://images.unsplash.com/photo-1485846234645-a62644f84728?auto=format&fit=crop&q=80&w=1200" 
                             alt="The Last Horizon" 
                             class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105">
                        <div class="absolute inset-0 bg-brand-dark/60 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                            <span class="px-4 py-2 bg-white text-brand-dark text-xs font-bold uppercase tracking-wider rounded">Play Video</span>
                        </div>
                    </div>
                    <div class="flex justify-between items-start">
                        <div>
                            <h3 class="font-heading text-lg text-white group-hover:text-brand-accent transition-colors">The Last Horizon</h3>
                            <p class="text-brand-textMuted text-xs">Narrative Short — Director & Lead Editor</p>
                        </div>
                        <span class="text-xs border border-white/20 px-2 py-1 text-brand-textMuted rounded uppercase">2025</span>
                    </div>
                </div>

                <!-- Card 2 -->
                <div class="group cursor-pointer">
                    <div class="relative aspect-video rounded-md overflow-hidden bg-brand-dark mb-4 border border-white/5">
                        <img src="https://images.unsplash.com/photo-1511671782779-c97d3d27a1d4?auto=format&fit=crop&q=80&w=1200" 
                             alt="Neon Beats" 
                             class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105">
                        <div class="absolute inset-0 bg-brand-dark/60 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                            <span class="px-4 py-2 bg-white text-brand-dark text-xs font-bold uppercase tracking-wider rounded">Play Video</span>
                        </div>
                    </div>
                    <div class="flex justify-between items-start">
                        <div>
                            <h3 class="font-heading text-lg text-white group-hover:text-brand-accent transition-colors">Echoes of the Night</h3>
                            <p class="text-brand-textMuted text-xs">Music Video — Sound Design & Colorist</p>
                        </div>
                        <span class="text-xs border border-white/20 px-2 py-1 text-brand-textMuted rounded uppercase">2025</span>
                    </div>
                </div>

                <!-- Card 3 -->
                <div class="group cursor-pointer">
                    <div class="relative aspect-video rounded-md overflow-hidden bg-brand-dark mb-4 border border-white/5">
                        <img src="https://images.unsplash.com/photo-1536440136628-849c177e76a1?auto=format&fit=crop&q=80&w=1200" 
                             alt="Velocity Brand Ad" 
                             class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105">
                        <div class="absolute inset-0 bg-brand-dark/60 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                            <span class="px-4 py-2 bg-white text-brand-dark text-xs font-bold uppercase tracking-wider rounded">Play Video</span>
                        </div>
                    </div>
                    <div class="flex justify-between items-start">
                        <div>
                            <h3 class="font-heading text-lg text-white group-hover:text-brand-accent transition-colors">Velocity Sport</h3>
                            <p class="text-brand-textMuted text-xs">Commercial — Color Grading & Assembly</p>
                        </div>
                        <span class="text-xs border border-white/20 px-2 py-1 text-brand-textMuted rounded uppercase">2026</span>
                    </div>
                </div>

                <!-- Card 4 -->
                <div class="group cursor-pointer">
                    <div class="relative aspect-video rounded-md overflow-hidden bg-brand-dark mb-4 border border-white/5">
                        <img src="https://images.unsplash.com/photo-1539223470305-c9317009477b?auto=format&fit=crop&q=80&w=1200" 
                             alt="Documentary" 
                             class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105">
                        <div class="absolute inset-0 bg-brand-dark/60 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                            <span class="px-4 py-2 bg-white text-brand-dark text-xs font-bold uppercase tracking-wider rounded">Play Video</span>
                        </div>
                    </div>
                    <div class="flex justify-between items-start">
                        <div>
                            <h3 class="font-heading text-lg text-white group-hover:text-brand-accent transition-colors">Guardians of the Forest</h3>
                            <p class="text-brand-textMuted text-xs">Documentary — Narrative Structure & Editing</p>
                        </div>
                        <span class="text-xs border border-white/20 px-2 py-1 text-brand-textMuted rounded uppercase">2024</span>
                    </div>
                </div>

                <!-- Card 5 -->
                <div class="group cursor-pointer">
                    <div class="relative aspect-video rounded-md overflow-hidden bg-brand-dark mb-4 border border-white/5">
                        <img src="https://images.unsplash.com/photo-1509198397868-475647b2a1e5?auto=format&fit=crop&q=80&w=1200" 
                             alt="Cyber City" 
                             class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105">
                        <div class="absolute inset-0 bg-brand-dark/60 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                            <span class="px-4 py-2 bg-white text-brand-dark text-xs font-bold uppercase tracking-wider rounded">Play Video</span>
                        </div>
                    </div>
                    <div class="flex justify-between items-start">
                        <div>
                            <h3 class="font-heading text-lg text-white group-hover:text-brand-accent transition-colors">Neo Tokyo Glow</h3>
                            <p class="text-brand-textMuted text-xs">Concept Promo — Visual Effects & Edit</p>
                        </div>
                        <span class="text-xs border border-white/20 px-2 py-1 text-brand-textMuted rounded uppercase">2026</span>
                    </div>
                </div>

                <!-- Card 6 -->
                <div class="group cursor-pointer">
                    <div class="relative aspect-video rounded-md overflow-hidden bg-brand-dark mb-4 border border-white/5">
                        <img src="https://images.unsplash.com/photo-1518173946687-a4c8a383392e?auto=format&fit=crop&q=80&w=1200" 
                             alt="The Silent Sea" 
                             class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105">
                        <div class="absolute inset-0 bg-brand-dark/60 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                            <span class="px-4 py-2 bg-white text-brand-dark text-xs font-bold uppercase tracking-wider rounded">Play Video</span>
                        </div>
                    </div>
                    <div class="flex justify-between items-start">
                        <div>
                            <h3 class="font-heading text-lg text-white group-hover:text-brand-accent transition-colors">The Silent Sea</h3>
                            <p class="text-brand-textMuted text-xs">Cinematic Essay — Complete Post-Production</p>
                        </div>
                        <span class="text-xs border border-white/20 px-2 py-1 text-brand-textMuted rounded uppercase">2025</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services / Expertise Section -->
    <section id="services" class="py-24 max-w-7xl mx-auto px-6 scroll-mt-20">
        <div class="mb-16">
            <span class="text-brand-accent font-semibold tracking-widest uppercase text-xs block mb-2">Capabilities</span>
            <h2 class="font-heading text-3xl md:text-5xl text-white">Post-Production Services</h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-brand-card p-8 rounded-lg border border-white/5 hover:border-brand-accent/30 transition-colors">
                <div class="w-12 h-12 flex items-center justify-center bg-brand-accent/10 rounded mb-6 text-brand-accent">
                    <!-- Film Icon -->
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 4v16M17 4v16M3 8h4m10 0h4M3 12h18M3 16h4m10 0h4M4 20h16a1 1 0 001-1V5a1 1 0 00-1-1H4a1 1 0 00-1 1v14a1 1 0 001 1z"></path></svg>
                </div>
                <h3 class="font-heading text-xl text-white mb-3">Creative Video Editing</h3>
                <p class="text-brand-textMuted text-sm leading-relaxed">
                    Sculpting footage with custom pacing and narrative structure. Handling assemblies, rough cuts, and final masters with cinematic flow.
                </p>
            </div>

            <!-- Service 2 -->
            <div class="bg-brand-card p-8 rounded-lg border border-white/5 hover:border-brand-accent/30 transition-colors">
                <div class="w-12 h-12 flex items-center justify-center bg-brand-accent/10 rounded mb-6 text-brand-accent">
                    <!-- Palette Icon -->
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path></svg>
                </div>
                <h3 class="font-heading text-xl text-white mb-3">Cinematic Color Grading</h3>
                <p class="text-brand-textMuted text-sm leading-relaxed">
                    Translating mood through color. Skilled in color correction, exposure matching, and custom film emulation using DaVinci Resolve.
                </p>
            </div>

            <!-- Service 3 -->
            <div class="bg-brand-card p-8 rounded-lg border border-white/5 hover:border-brand-accent/30 transition-colors">
                <div class="w-12 h-12 flex items-center justify-center bg-brand-accent/10 rounded mb-6 text-brand-accent">
                    <!-- Speaker Icon -->
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"></path></svg>
                </div>
                <h3 class="font-heading text-xl text-white mb-3">Sound Design & Mix</h3>
                <p class="text-brand-textMuted text-sm leading-relaxed">
                    Immersing the audience through soundscape construction, Foley editing, ambient sound design, and crisp levels balancing.
                </p>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-24 bg-brand-card/50 border-t border-white/5 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-6 grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Bio text (Col span 7) -->
            <div class="lg:col-span-7">
                <span class="text-brand-accent font-semibold tracking-widest uppercase text-xs block mb-2">The Editor</span>
                <h2 class="font-heading text-3xl md:text-5xl mb-6 text-white">Behind the Cutting Room Floor</h2>
                <div class="space-y-4 text-brand-textMuted text-base leading-relaxed">
                    <p>
                        With over five years of experience in high-end video post-production, I approach video editing as modern digital sculpting. I specialize in selecting the precise frames that build genuine emotional tension.
                    </p>
                    <p>
                        My background spans working with commercial agencies, independent film directors, and digital content studios. I believe the best edits are those that feel invisible, moving audiences forward intuitively through the rhythm of imagery.
                    </p>
                </div>

                <!-- Workflow Tools -->
                <div class="mt-8 pt-8 border-t border-white/5">
                    <h4 class="text-xs uppercase tracking-widest text-white font-semibold mb-4">Post-production Toolkit</h4>
                    <div class="flex flex-wrap gap-4 text-xs font-semibold">
                        <span class="px-3 py-1.5 bg-brand-dark border border-white/10 rounded">DaVinci Resolve Studio</span>
                        <span class="px-3 py-1.5 bg-brand-dark border border-white/10 rounded">Premiere Pro</span>
                        <span class="px-3 py-1.5 bg-brand-dark border border-white/10 rounded">After Effects</span>
                        <span class="px-3 py-1.5 bg-brand-dark border border-white/10 rounded">Pro Tools</span>
                        <span class="px-3 py-1.5 bg-brand-dark border border-white/10 rounded">Logic Pro X</span>
                    </div>
                </div>
            </div>

            <!-- Profile Frame (Col span 5) -->
            <div class="lg:col-span-5 relative group">
                <div class="absolute -inset-1 bg-gradient-to-r from-brand-accent to-neutral-700 rounded-lg blur opacity-25 group-hover:opacity-40 transition duration-1000"></div>
                <div class="relative bg-brand-dark rounded-lg overflow-hidden border border-white/10 aspect-[4/5]">
                    <!-- Replace with personal professional portrait -->
                    <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&q=80&w=1200" 
                         alt="Alex Mercer Portrait" 
                         class="w-full h-full object-cover grayscale contrast-115">
                </div>
            </div>

        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-24 max-w-7xl mx-auto px-6 scroll-mt-20">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
            
            <!-- Contact Left -->
            <div>
                <span class="text-brand-accent font-semibold tracking-widest uppercase text-xs block mb-2">Collaboration</span>
                <h2 class="font-heading text-3xl md:text-5xl mb-6 text-white">Let's Edit Something Impactful</h2>
                <p class="text-brand-textMuted max-w-md mb-8 leading-relaxed">
                    Have a narrative piece, a brand campaign, or a documentary concept? Reach out to discuss timelines, post-production pipelines, and custom rates.
                </p>
                <div class="space-y-4">
                    <p class="text-sm flex items-center gap-3">
                        <span class="text-brand-accent">Email:</span>
                        <a href="mailto:alex@mercerfilms.com" class="hover:underline text-white">alex@mercerfilms.com</a>
                    </p>
                    <p class="text-sm flex items-center gap-3">
                        <span class="text-brand-accent">Vimeo:</span>
                        <a href="https://vimeo.com/" target="_blank" class="hover:underline text-white">vimeo.com/alexmercer</a>
                    </p>
                </div>
            </div>

            <!-- Contact Right (Form) -->
            <div class="bg-brand-card p-8 rounded-lg border border-white/5">
                <form action="#" method="POST" class="space-y-6">
                    <div>
                        <label for="name" class="block text-xs uppercase tracking-wider text-brand-textMuted mb-2">Your Name</label>
                        <input type="text" id="name" name="name" required class="w-full bg-brand-dark border border-white/10 rounded px-4 py-3 text-sm focus:outline-none focus:border-brand-accent transition-colors text-white">
                    </div>
                    <div>
                        <label for="email" class="block text-xs uppercase tracking-wider text-brand-textMuted mb-2">Your Email</label>
                        <input type="email" id="email" name="email" required class="w-full bg-brand-dark border border-white/10 rounded px-4 py-3 text-sm focus:outline-none focus:border-brand-accent transition-colors text-white">
                    </div>
                    <div>
                        <label for="project" class="block text-xs uppercase tracking-wider text-brand-textMuted mb-2">Project Details</label>
                        <textarea id="project" name="project" rows="4" required placeholder="Tell me briefly about your video project..." class="w-full bg-brand-dark border border-white/10 rounded px-4 py-3 text-sm focus:outline-none focus:border-brand-accent transition-colors text-white placeholder-gray-600"></textarea>
                    </div>
                    <button type="submit" class="w-full py-4 bg-brand-accent text-brand-dark font-bold text-xs uppercase tracking-widest hover:bg-brand-accentHover transition-colors rounded">
                        Send Inquiry
                    </button>
                </form>
            </div>

        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-brand-dark border-t border-white/5 py-12 px-6">
        <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center gap-6">
            <span class="text-xs text-brand-textMuted">© 2026 Alex Mercer Post-Production. All rights reserved.</span>
            <div class="flex space-x-6 text-xs text-brand-textMuted">
                <a href="#" class="hover:text-brand-accent transition-colors">Instagram</a>
                <a href="#" class="hover:text-brand-accent transition-colors">Vimeo</a>
                <a href="#" class="hover:text-brand-accent transition-colors">YouTube</a>
                <a href="#" class="hover:text-brand-accent transition-colors">LinkedIn</a>
            </div>
        </div>
    </footer>

    <!-- Mobile Menu Toggle Script -->
    <script>
        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu');
            if (menu.classList.contains('hidden')) {
                menu.classList.remove('hidden');
            } else {
                menu.classList.add('hidden');
            }
        }
    </script>
</body>
</html>
