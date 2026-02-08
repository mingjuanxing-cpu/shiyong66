<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mulanlu // Global Certainty Delivery Platform</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://code.iconify.design/iconify-icon/1.0.7/iconify-icon.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&amp;display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; }
        .glass-card {
            background: rgba(15, 23, 42, 0.6);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .glass-card:hover {
            border-color: rgba(34, 211, 238, 0.3);
            background: rgba(15, 23, 42, 0.8);
            transform: translateY(-4px);
        }
        .text-gradient {
            background: linear-gradient(135deg, #fff 0%, #94a3b8 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .accent-gradient {
            background: linear-gradient(90deg, #22d3ee, #818cf8, #c084fc);
        }
        .glow-cyan { box-shadow: 0 0 20px rgba(34, 211, 238, 0.2); }
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #020617; }
        ::-webkit-scrollbar-thumb { background: #1e293b; border-radius: 10px; }
    </style>
</head>
<body class="bg-[#020617] text-slate-300 antialiased selection:bg-cyan-500/30 relative overflow-x-hidden">

    <!-- Three.js Background -->
    <canvas id="flow-canvas" class="fixed inset-0 -z-10 w-full h-full opacity-40"></canvas>

    <!-- Navigation -->
    <nav class="fixed top-0 left-0 right-0 z-50 border-b border-white/5 bg-[#020617]/40 backdrop-blur-xl">
        <div class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
            <a href="#" class="flex items-center gap-3 group">
                <div class="w-10 h-10 rounded-lg accent-gradient p-[1px]">
                    <div class="w-full h-full bg-[#020617] rounded-[7px] flex items-center justify-center">
                        <iconify-icon icon="solar:hedron-linear" class="text-cyan-400 text-xl"></iconify-icon>
                    </div>
                </div>
                <span class="text-xl font-semibold tracking-tighter text-white">MULANLU</span>
            </a>
            
            <div class="hidden lg:flex items-center gap-10 text-xs font-medium uppercase tracking-widest text-slate-400">
                <a href="#vision" class="hover:text-cyan-400 transition-colors">Vision</a>
                <a href="#sectors" class="hover:text-cyan-400 transition-colors">Sectors</a>
                <a href="#model" class="hover:text-cyan-400 transition-colors">Business Model</a>
                <a href="#investor" class="hover:text-cyan-400 transition-colors">Investor Relations</a>
            </div>

            <button class="px-6 py-2.5 bg-white text-slate-950 text-xs font-semibold rounded-full hover:bg-cyan-50 transition-all uppercase tracking-wider">
                Partner Login
            </button>
        </div>
    </nav>

    <main class="relative z-10 pt-40">
        
        <!-- Hero Section -->
        <section class="max-w-7xl mx-auto px-6 mb-32">
            <div class="max-w-4xl">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-500/10 border border-cyan-500/20 text-cyan-400 text-[10px] font-bold tracking-[0.2em] mb-8 uppercase">
                    Deterministic Delivery Platform // V1.0
                </div>
                <h1 class="text-6xl md:text-8xl font-medium tracking-tight text-white mb-8 leading-[0.95]">
                    Certainty is the <br>
                    <span class="text-transparent bg-clip-text accent-gradient">New Commodity.</span>
                </h1>
                <p class="text-lg md:text-xl text-slate-400 font-light max-w-2xl leading-relaxed mb-12">
                    Mulanlu integrates AI-structured demand with premium human execution to provide high-trust, actionable solutions for global cross-border mobility.
                </p>
                <div class="flex flex-wrap gap-4">
                    <button class="px-8 py-4 bg-white text-slate-950 font-semibold text-sm rounded-xl hover:bg-cyan-50 transition-all flex items-center gap-3">
                        View Whitepaper
                        <iconify-icon icon="solar:document-bold-duotone" class="text-lg"></iconify-icon>
                    </button>
                    <button class="px-8 py-4 glass-card text-white font-medium text-sm rounded-xl flex items-center gap-3">
                        Investor Access
                        <iconify-icon icon="solar:round-alt-arrow-right-linear" class="text-lg"></iconify-icon>
                    </button>
                </div>
            </div>
        </section>

        <!-- Core Value Grid -->
        <section id="sectors" class="max-w-7xl mx-auto px-6 py-24">
            <div class="mb-16">
                <h2 class="text-3xl font-medium text-white tracking-tight mb-4">The Six Pillars</h2>
                <p class="text-slate-400 font-light">Powered by our core <span class="text-cyan-400 font-medium">Time Auction</span> engine.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Sector 1 -->
                <div class="glass-card p-8 rounded-3xl relative overflow-hidden group">
                    <div class="w-12 h-12 rounded-2xl bg-cyan-500/10 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                        <iconify-icon icon="solar:city-linear" class="text-cyan-400 text-2xl" stroke-width="1.5"></iconify-icon>
                    </div>
                    <h3 class="text-xl font-medium text-white mb-3 tracking-tight">Urban Mobility</h3>
                    <p class="text-sm text-slate-400 leading-relaxed font-light">Localized service networks for seamless cross-border relocation and city integration.</p>
                </div>

                <!-- Sector 2 -->
                <div class="glass-card p-8 rounded-3xl relative overflow-hidden group">
                    <div class="w-12 h-12 rounded-2xl bg-indigo-500/10 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                        <iconify-icon icon="solar:banknote-linear" class="text-indigo-400 text-2xl" stroke-width="1.5"></iconify-icon>
                    </div>
                    <h3 class="text-xl font-medium text-white mb-3 tracking-tight">Time Auction</h3>
                    <p class="text-sm text-slate-400 leading-relaxed font-light">The core clearing engine that prioritizes urgency and ensures service deliverability.</p>
                </div>

                <!-- Sector 3 -->
                <div class="glass-card p-8 rounded-3xl relative overflow-hidden group">
                    <div class="w-12 h-12 rounded-2xl bg-purple-500/10 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                        <iconify-icon icon="solar:shield-check-linear" class="text-purple-400 text-2xl" stroke-width="1.5"></iconify-icon>
                    </div>
                    <h3 class="text-xl font-medium text-white mb-3 tracking-tight">Risk Protocol</h3>
                    <p class="text-sm text-slate-400 leading-relaxed font-light">Identity-anchored trust layers with biometric verification and standardized risk flagging.</p>
                </div>

                <!-- Sector 4 -->
                <div class="glass-card p-8 rounded-3xl relative overflow-hidden group">
                    <div class="w-12 h-12 rounded-2xl bg-blue-500/10 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                        <iconify-icon icon="solar:globus-linear" class="text-blue-400 text-2xl" stroke-width="1.5"></iconify-icon>
                    </div>
                    <h3 class="text-xl font-medium text-white mb-3 tracking-tight">Global Logistics</h3>
                    <p class="text-sm text-slate-400 leading-relaxed font-light">Deterministic physical delivery connecting global nodes with structured tracking.</p>
                </div>

                <!-- Sector 5 -->
                <div class="glass-card p-8 rounded-3xl relative overflow-hidden group">
                    <div class="w-12 h-12 rounded-2xl bg-emerald-500/10 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                        <iconify-icon icon="solar:cpu-linear" class="text-emerald-400 text-2xl" stroke-width="1.5"></iconify-icon>
                    </div>
                    <h3 class="text-xl font-medium text-white mb-3 tracking-tight">AI Structuring</h3>
                    <p class="text-sm text-slate-400 leading-relaxed font-light">Natural language demand converted into executable, structured delivery tickets.</p>
                </div>

                <!-- Sector 6 -->
                <div class="glass-card p-8 rounded-3xl relative overflow-hidden group">
                    <div class="w-12 h-12 rounded-2xl bg-amber-500/10 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                        <iconify-icon icon="solar:users-group-rounded-linear" class="text-amber-400 text-2xl" stroke-width="1.5"></iconify-icon>
                    </div>
                    <h3 class="text-xl font-medium text-white mb-3 tracking-tight">Expert Nodes</h3>
                    <p class="text-sm text-slate-400 leading-relaxed font-light">A curated network of human professionals ensuring real-world completion of tasks.</p>
                </div>
            </div>
        </section>

        <!-- Business Model Section -->
        <section id="model" class="py-24 border-y border-white/5 bg-slate-900/20 backdrop-blur-sm">
            <div class="max-w-7xl mx-auto px-6 grid lg:grid-cols-2 gap-20 items-center">
                <div class="space-y-8">
                    <h2 class="text-4xl font-medium text-white tracking-tight leading-tight">
                        A Scalable Ecosystem <br>for the <span class="text-cyan-400">Mobile World.</span>
                    </h2>
                    <p class="text-slate-400 font-light text-lg leading-relaxed">
                        Mulanlu solves the "trust gap" in global mobility by standardizing human services. We transform ephemeral requests into measurable, tradable goods.
                    </p>
                    
                    <div class="space-y-6">
                        <div class="flex gap-4">
                            <div class="w-6 h-6 rounded-full bg-cyan-500/20 flex items-center justify-center shrink-0 mt-1">
                                <iconify-icon icon="solar:check-circle-linear" class="text-cyan-400 text-sm"></iconify-icon>
                            </div>
                            <div>
                                <h4 class="text-white font-medium mb-1">Dual-Market Engine</h4>
                                <p class="text-sm text-slate-500 font-light">Simultaneously driving B2B partnerships and high-value consumer fulfillment.</p>
                            </div>
                        </div>
                        <div class="flex gap-4">
                            <div class="w-6 h-6 rounded-full bg-cyan-500/20 flex items-center justify-center shrink-0 mt-1">
                                <iconify-icon icon="solar:check-circle-linear" class="text-cyan-400 text-sm"></iconify-icon>
                            </div>
                            <div>
                                <h4 class="text-white font-medium mb-1">Revenue Sustainability</h4>
                                <p class="text-sm text-slate-500 font-light">Transaction-based commissions, premium auctions, and SaaS enterprise nodes.</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="relative">
                    <div class="aspect-square glass-card rounded-[2.5rem] p-12 flex items-center justify-center overflow-hidden border-cyan-500/10 shadow-2xl">
                        <div class="absolute inset-0 bg-gradient-to-br from-cyan-500/5 to-purple-500/5"></div>
                        <!-- Abstract Visual Representative of Time Auction -->
                        <div class="relative w-full h-full border-2 border-dashed border-white/5 rounded-full animate-[spin_20s_linear_infinite] flex items-center justify-center">
                            <div class="w-2/3 h-2/3 border border-cyan-500/20 rounded-full animate-[spin_10s_linear_infinite_reverse] flex items-center justify-center">
                                <iconify-icon icon="solar:hourglass-linear" class="text-6xl text-cyan-400/50"></iconify-icon>
                            </div>
                        </div>
                        <div class="absolute inset-0 flex items-center justify-center">
                            <div class="text-center">
                                <div class="text-4xl font-medium text-white mb-1">99.8%</div>
                                <div class="text-[10px] text-slate-500 uppercase tracking-widest font-semibold">Delivery Certainty</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Investor/CTA Section -->
        <section id="investor" class="max-w-7xl mx-auto px-6 py-32 text-center">
            <div class="max-w-3xl mx-auto space-y-10">
                <h2 class="text-4xl md:text-5xl font-medium text-white tracking-tight">Invest in Global Liquidity.</h2>
                <p class="text-slate-400 font-light text-lg">
                    Join us in building the infrastructure for the next generation of global mobility. Our roadmap leads to a decentralized metaverse of human services.
                </p>
                <div class="pt-6">
                    <button class="px-12 py-5 accent-gradient text-slate-950 font-bold text-sm rounded-full hover:scale-105 transition-all shadow-[0_0_40px_-10px_rgba(34,211,238,0.5)] uppercase tracking-widest">
                        Inquire about Series A
                    </button>
                </div>
                <div class="flex justify-center gap-12 pt-16">
                    <div class="text-center">
                        <div class="text-2xl font-medium text-white mb-1">24/7</div>
                        <div class="text-[10px] text-slate-500 uppercase tracking-widest">Execution</div>
                    </div>
                    <div class="text-center">
                        <div class="text-2xl font-medium text-white mb-1">40+</div>
                        <div class="text-[10px] text-slate-500 uppercase tracking-widest">Global Nodes</div>
                    </div>
                    <div class="text-center">
                        <div class="text-2xl font-medium text-white mb-1">AI-Led</div>
                        <div class="text-[10px] text-slate-500 uppercase tracking-widest">Risk Mgmt</div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Footer -->
        <footer class="border-t border-white/5 py-20 bg-black/40">
            <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-4 gap-12">
                <div class="col-span-1 md:col-span-2 space-y-6">
                    <div class="flex items-center gap-3">
                        <iconify-icon icon="solar:hedron-linear" class="text-cyan-400 text-2xl"></iconify-icon>
                        <span class="text-xl font-semibold tracking-tighter text-white uppercase">Mulanlu</span>
                    </div>
                    <p class="text-sm text-slate-500 max-w-sm font-light">
                        The definitive platform for global mobility services. Bridging the gap between digital demand and physical reality.
                    </p>
                </div>
                <div>
                    <h5 class="text-white text-xs font-semibold uppercase tracking-widest mb-6">Network</h5>
                    <ul class="space-y-4 text-sm text-slate-500 font-light">
                        <li><a href="#" class="hover:text-cyan-400">Urban Nodes</a></li>
                        <li><a href="#" class="hover:text-cyan-400">Time Clearing</a></li>
                        <li><a href="#" class="hover:text-cyan-400">Merchant APIs</a></li>
                    </ul>
                </div>
                <div>
                    <h5 class="text-white text-xs font-semibold uppercase tracking-widest mb-6">Company</h5>
                    <ul class="space-y-4 text-sm text-slate-500 font-light">
                        <li><a href="#" class="hover:text-cyan-400">Brand Story</a></li>
                        <li><a href="#" class="hover:text-cyan-400">Risk Policy</a></li>
                        <li><a href="#" class="hover:text-cyan-400">Contact HQ</a></li>
                    </ul>
                </div>
            </div>
            <div class="max-w-7xl mx-auto px-6 mt-20 pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between gap-4 text-[10px] uppercase tracking-[0.2em] text-slate-600">
                <span>© 2024 MULANLU INTERNATIONAL. ALL RIGHTS RESERVED.</span>
                <div class="flex gap-6">
                    <a href="#">Privacy</a>
                    <a href="#">Security</a>
                    <a href="#">Ethics</a>
                </div>
            </div>
        </footer>
    </main>

    <script>
        // Three.js Flowing Lines Background
        const canvas = document.getElementById('flow-canvas');
        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });
        
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

        const group = new THREE.Group();
        scene.add(group);

        const createLine = () => {
            const points = [];
            const segments = 20;
            const radius = 5 + Math.random() * 15;
            const startAngle = Math.random() * Math.PI * 2;
            
            for (let i = 0; i < segments; i++) {
                const angle = startAngle + (i / segments) * 0.5;
                const x = Math.cos(angle) * radius;
                const z = Math.sin(angle) * radius;
                const y = (i / segments - 0.5) * 40;
                points.push(new THREE.Vector3(x, y, z));
            }

            const curve = new THREE.CatmullRomCurve3(points);
            const geometry = new THREE.BufferGeometry().setFromPoints(curve.getPoints(100));
            const material = new THREE.LineBasicMaterial({ 
                color: Math.random() > 0.5 ? 0x22d3ee : 0x818cf8,
                transparent: true,
                opacity: 0.2 + Math.random() * 0.3
            });

            const line = new THREE.Line(geometry, material);
            line.userData = { 
                speed: 0.001 + Math.random() * 0.005,
                rotSpeed: (Math.random() - 0.5) * 0.01
            };
            return line;
        };

        for (let i = 0; i < 40; i++) {
            group.add(createLine());
        }

        camera.position.z = 30;

        function animate() {
            requestAnimationFrame(animate);
            
            group.children.forEach(line => {
                line.rotation.y += line.userData.speed;
                line.position.y += Math.sin(Date.now() * 0.001 * line.userData.speed) * 0.01;
            });

            group.rotation.y += 0.001;
            
            renderer.render(scene, camera);
        }

        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

        animate();

        // Mouse interaction for subtle movement
        document.addEventListener('mousemove', (e) => {
            const x = (e.clientX / window.innerWidth - 0.5) * 2;
            const y = -(e.clientY / window.innerHeight - 0.5) * 2;
            camera.position.x += (x - camera.position.x) * 0.05;
            camera.position.y += (y - camera.position.y) * 0.05;
            camera.lookAt(scene.position);
        });
    </script>

</body>
</html>
