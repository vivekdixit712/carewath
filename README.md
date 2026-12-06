<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CashFlow — VIP Gaming Arena & Admin Control</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons CDN -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=JetBrains+Mono:wght@500;600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #05070c;
            color: #f8fafc;
            font-family: 'Inter', sans-serif;
            overflow-x: hidden;
            -webkit-tap-highlight-color: transparent;
        }
        .gold-gradient {
            background: linear-gradient(135deg, #fde047 0%, #f59e0b 48%, #d97706 100%);
        }
        .gold-text {
            background: linear-gradient(135deg, #fef08a 0%, #f59e0b 55%, #fbbf24 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .glass-panel {
            background: rgba(15, 20, 32, 0.88);
            backdrop-filter: blur(14px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }
        .ball-green {
            background: radial-gradient(circle at 30% 30%, #34d399, #059669);
            box-shadow: 0 3px 10px rgba(16, 185, 129, 0.4);
        }
        .ball-red {
            background: radial-gradient(circle at 30% 30%, #fb7185, #e11d48);
            box-shadow: 0 3px 10px rgba(244, 63, 94, 0.4);
        }
        .ball-green-violet {
            background: linear-gradient(135deg, #10b981 50%, #8b5cf6 50%);
            box-shadow: 0 3px 10px rgba(139, 92, 246, 0.4);
        }
        .ball-red-violet {
            background: linear-gradient(135deg, #f43f5e 50%, #8b5cf6 50%);
            box-shadow: 0 3px 10px rgba(139, 92, 246, 0.4);
        }
        @keyframes marqueeScroll {
            0% { transform: translateX(100%); }
            100% { transform: translateX(-100%); }
        }
        .animate-marquee {
            display: inline-block;
            white-space: nowrap;
            animation: marqueeScroll 24s linear infinite;
        }
        .animate-marquee:hover {
            animation-play-state: paused;
        }
        @keyframes pulseGold {
            0%, 100% { box-shadow: 0 0 0 0 rgba(245, 158, 11, 0.45); }
            50% { box-shadow: 0 0 24px 5px rgba(245, 158, 11, 0.25); }
        }
        .glow-gold {
            animation: pulseGold 2.8s infinite;
        }
        ::-webkit-scrollbar { width: 5px; height: 5px; }
        ::-webkit-scrollbar-track { background: #090d16; }
        ::-webkit-scrollbar-thumb { background: #1e293b; border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: #f59e0b; }
    </style>
</head>
<body class="min-h-screen flex justify-center bg-[#040509]">

    <!-- GLOBAL TOAST NOTIFICATIONS -->
    <div id="toast-container" class="fixed top-4 left-1/2 -translate-x-1/2 z-[150] w-[92%] max-w-[430px] pointer-events-none flex flex-col gap-2"></div>

    <!-- ===================================================================== -->
    <!-- 1. VIP AUTHENTICATION GATE (#auth-screen)                             -->
    <!-- ===================================================================== -->
    <section id="auth-screen" class="w-full max-w-[440px] min-h-screen flex flex-col justify-between p-5 bg-gradient-to-b from-[#141a2b] via-[#090c14] to-[#05070c] border-x border-white/10 shadow-[0_0_60px_rgba(0,0,0,0.95)]">
        <!-- Top Bar -->
        <div class="flex items-center justify-between">
            <span class="px-2.5 py-1 rounded-full bg-white/5 border border-white/10 text-[10px] font-semibold text-slate-400 flex items-center gap-1.5">
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-ping"></span> VIP Server Live
            </span>
            <button onclick="openAdminLoginModal()" class="px-3 py-1.5 rounded-full bg-amber-500/15 hover:bg-amber-500/25 border border-amber-500/40 text-amber-400 text-[11px] font-extrabold flex items-center gap-1.5 transition active:scale-95">
                <i data-lucide="shield-check" class="w-3.5 h-3.5"></i> Admin Portal
            </button>
        </div>

        <!-- Brand Logo -->
        <div class="text-center space-y-2.5 my-3">
            <div class="w-16 h-16 rounded-2xl gold-gradient flex items-center justify-center mx-auto shadow-xl shadow-amber-500/25 glow-gold">
                <i data-lucide="crown" class="w-9 h-9 text-slate-950 stroke-[2.5]"></i>
            </div>
            <div>
                <h1 id="auth-brand-title" class="text-3xl font-black tracking-tight gold-text">CashFlow</h1>
                <p class="text-xs text-slate-400 font-medium">VIP Color Prediction & Instant Arcade Gaming</p>
            </div>
        </div>

        <!-- Auth Card -->
        <div class="glass-panel rounded-3xl p-5 shadow-2xl space-y-4">
            <div class="grid grid-cols-2 gap-1.5 bg-slate-950/90 p-1 rounded-2xl border border-white/10">
                <button type="button" id="auth-tab-login" onclick="switchAuthTab('login')" class="py-2.5 rounded-xl gold-gradient text-slate-950 font-extrabold text-xs transition">
                    Login
                </button>
                <button type="button" id="auth-tab-signup" onclick="switchAuthTab('signup')" class="py-2.5 rounded-xl text-slate-400 hover:text-white font-bold text-xs transition">
                    Sign Up
                </button>
            </div>

            <!-- LOGIN FORM -->
            <form id="login-form" onsubmit="handleUserLogin(event)" class="space-y-3.5">
                <div>
                    <label class="block text-[11px] font-bold text-slate-300 uppercase mb-1">User Number</label>
                    <div class="flex items-center bg-slate-950 border border-white/15 focus-within:border-amber-500 rounded-xl overflow-hidden">
                        <span class="px-3 py-2.5 text-xs font-mono font-bold text-amber-400 border-r border-white/10 bg-white/[0.02]">+91</span>
                        <input id="login-number" type="tel" maxlength="10" placeholder="10-digit mobile number" required class="w-full bg-transparent px-3 py-2.5 text-xs font-mono text-white focus:outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-[11px] font-bold text-slate-300 uppercase mb-1">User Password</label>
                    <div class="relative flex items-center bg-slate-950 border border-white/15 focus-within:border-amber-500 rounded-xl">
                        <input id="login-password" type="password" placeholder="Enter your password" required class="w-full bg-transparent px-3.5 py-2.5 text-xs text-white focus:outline-none pr-10">
                        <button type="button" onclick="togglePassVisibility('login-password', this)" class="absolute right-3 text-slate-400 hover:text-amber-400">
                            <i data-lucide="eye" class="w-4 h-4"></i>
                        </button>
                    </div>
                </div>

                <button type="submit" class="w-full py-3.5 rounded-xl gold-gradient text-slate-950 font-extrabold text-xs tracking-wide shadow-lg shadow-amber-500/20 hover:brightness-105 active:scale-95 transition">
                    LOG IN TO CASHFLOW
                </button>

                <div class="bg-slate-950/90 border border-white/10 rounded-xl p-2.5 flex items-center justify-between">
                    <div class="text-[11px] text-slate-400">
                        Demo: <span class="text-white font-mono">9876543210</span> / <span class="text-amber-400 font-mono">123456</span>
                    </div>
                    <button type="button" onclick="autoFillDemoUser()" class="px-2.5 py-1 rounded-lg bg-amber-500/20 hover:bg-amber-500/30 text-amber-300 text-[10px] font-extrabold transition">
                        Auto-Fill Demo User
                    </button>
                </div>
            </form>

            <!-- SIGN UP FORM -->
            <form id="signup-form" onsubmit="handleUserSignup(event)" class="hidden space-y-3">
                <div>
                    <label class="block text-[11px] font-bold text-slate-300 uppercase mb-1">User Name</label>
                    <input id="signup-name" type="text" placeholder="Enter your full name" required class="w-full bg-slate-950 border border-white/15 focus:border-amber-500 rounded-xl px-3.5 py-2.5 text-xs text-white focus:outline-none">
                </div>

                <div>
                    <label class="block text-[11px] font-bold text-slate-300 uppercase mb-1">User Number</label>
                    <div class="flex items-center bg-slate-950 border border-white/15 focus-within:border-amber-500 rounded-xl overflow-hidden">
                        <span class="px-3 py-2.5 text-xs font-mono font-bold text-amber-400 border-r border-white/10 bg-white/[0.02]">+91</span>
                        <input id="signup-number" type="tel" maxlength="10" placeholder="10-digit mobile number" required class="w-full bg-transparent px-3 py-2.5 text-xs font-mono text-white focus:outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-[11px] font-bold text-slate-300 uppercase mb-1">User Password</label>
                    <div class="relative flex items-center bg-slate-950 border border-white/15 focus-within:border-amber-500 rounded-xl">
                        <input id="signup-password" type="password" minlength="4" placeholder="Create password (min 4 chars)" required class="w-full bg-transparent px-3.5 py-2.5 text-xs text-white focus:outline-none pr-10">
                        <button type="button" onclick="togglePassVisibility('signup-password', this)" class="absolute right-3 text-slate-400 hover:text-amber-400">
                            <i data-lucide="eye" class="w-4 h-4"></i>
                        </button>
                    </div>
                </div>

                <div class="bg-emerald-500/10 border border-emerald-500/25 rounded-xl px-3 py-2 flex items-center gap-2 text-[11px] text-emerald-300">
                    <i data-lucide="gift" class="w-4 h-4 text-emerald-400 shrink-0"></i>
                    <span>Instant Welcome Bonus: <strong id="auth-signup-bonus-label" class="font-mono text-white">₹10,000.00</strong></span>
                </div>

                <button type="submit" class="w-full py-3.5 rounded-xl gold-gradient text-slate-950 font-extrabold text-xs tracking-wide shadow-lg shadow-amber-500/20 hover:brightness-105 active:scale-95 transition">
                    CREATE ACCOUNT & ENTER
                </button>
            </form>
        </div>

        <p class="text-center text-[10px] text-slate-500 py-2">
            CashFlow VIP Gaming • 18+ Entertainment Platform
        </p>
    </section>

    <!-- ===================================================================== -->
    <!-- 2. USER GAMING APP (#user-app)                                        -->
    <!-- ===================================================================== -->
    <div id="user-app" class="hidden w-full max-w-[440px] min-h-screen bg-[#090c14] relative flex flex-col border-x border-white/10 shadow-[0_0_60px_rgba(0,0,0,0.95)] pb-20">

        <!-- Maintenance Mode Overlay Banner -->
        <div id="user-maintenance-banner" class="hidden bg-rose-600 text-white px-3.5 py-2 text-[11px] font-bold flex items-center justify-between border-b border-rose-400/40">
            <span class="flex items-center gap-1.5"><i data-lucide="alert-triangle" class="w-4 h-4 shrink-0"></i> Maintenance Mode Active — Betting Paused</span>
            <span class="px-1.5 py-0.5 rounded bg-black/30 text-[9px] uppercase">Notice</span>
        </div>

        <!-- TOP STICKY HEADER -->
        <header class="sticky top-0 z-30 glass-panel border-b border-white/10 px-3.5 py-2.5 flex items-center justify-between">
            <div class="flex items-center gap-2">
                <div class="w-9 h-9 rounded-xl gold-gradient flex items-center justify-center shadow-md shadow-amber-500/20">
                    <i data-lucide="crown" class="w-5 h-5 text-slate-950 stroke-[2.5]"></i>
                </div>
                <div>
                    <h1 id="header-brand-title" class="text-base font-black tracking-tight gold-text leading-none">CashFlow</h1>
                    <span id="header-user-meta" class="text-[10px] text-slate-400 font-medium">VIP Member</span>
                </div>
            </div>

            <div class="flex items-center gap-2">
                <button onclick="openAnnouncementsModal()" class="relative w-8 h-8 rounded-full bg-slate-900 border border-white/10 flex items-center justify-center text-slate-300 hover:text-amber-400 transition">
                    <i data-lucide="bell" class="w-4 h-4"></i>
                    <span class="w-2 h-2 rounded-full bg-rose-500 absolute top-1.5 right-1.5"></span>
                </button>

                <div class="flex items-center gap-2 bg-slate-900/95 border border-amber-500/35 rounded-full pl-3 pr-1 py-1">
                    <div class="text-right">
                        <div class="text-[8px] text-amber-400/80 uppercase font-bold leading-none">Wallet</div>
                        <div id="header-wallet-balance" class="text-xs font-mono font-extrabold text-white">₹10,000.00</div>
                    </div>
                    <button onclick="openDepositModal()" class="w-7 h-7 rounded-full gold-gradient flex items-center justify-center text-slate-950 hover:scale-105 transition active:scale-95" title="Quick Deposit">
                        <i data-lucide="plus" class="w-4 h-4 stroke-[2.5]"></i>
                    </button>
                </div>
            </div>
        </header>

        <!-- MAIN TAB CONTENT AREA -->
        <main class="flex-1 px-3.5 pt-3 space-y-4">

            <!-- ==================== TAB 1: HOME ==================== -->
            <div id="tab-home" class="user-tab-view space-y-4">

                <!-- Dynamic Promotional Banner Carousel -->
                <div id="home-banner-box" class="relative rounded-2xl overflow-hidden bg-gradient-to-br from-[#171e31] via-[#111625] to-amber-950/50 border border-amber-500/30 p-4 shadow-xl transition-all">
                    <div class="flex justify-between items-start gap-3">
                        <div class="space-y-1.5 flex-1">
                            <span id="home-banner-badge" class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[10px] font-extrabold bg-amber-500/20 text-amber-300 border border-amber-500/30">
                                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-ping"></span> LIVE ARENA
                            </span>
                            <h2 id="home-banner-title" class="text-base font-extrabold text-white leading-snug">Predict Colors & Win Up To 9X Instantly!</h2>
                            <p id="home-banner-sub" class="text-[11px] text-slate-300/85">30s Fast Rounds • Instant Wallet Settlement</p>
                        </div>
                        <div class="w-12 h-12 rounded-2xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center shrink-0">
                            <i data-lucide="trophy" class="w-6 h-6 text-amber-400"></i>
                        </div>
                    </div>

                    <div class="flex items-center justify-between mt-3 pt-2.5 border-t border-white/10">
                        <div id="home-banner-dots" class="flex items-center gap-1.5"></div>
                        <div class="flex gap-2">
                            <button onclick="openDepositModal()" class="px-3 py-1.5 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-slate-950 font-extrabold text-[11px] transition active:scale-95">
                                + Deposit
                            </button>
                            <button onclick="openWithdrawModal()" class="px-3 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-amber-400 border border-amber-500/30 font-bold text-[11px] transition active:scale-95">
                                Withdraw
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Live Scrolling Announcement Marquee -->
                <div class="glass-panel rounded-xl px-3 py-2 flex items-center gap-2 border border-amber-500/20">
                    <i data-lucide="volume-2" class="w-4 h-4 text-amber-400 shrink-0"></i>
                    <div class="overflow-hidden flex-1">
                        <div id="home-marquee-strip" class="animate-marquee text-[11px] font-medium text-slate-200">
                            🔥 Welcome to CashFlow VIP! Instant UPI, Bank & USDT Deposits Active • Win Go 30s Live Now!
                        </div>
                    </div>
                    <button onclick="openAnnouncementsModal()" class="px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 text-[10px] font-bold shrink-0">Notices</button>
                </div>

                <!-- Game Category Selector Pills -->
                <div class="grid grid-cols-3 gap-2">
                    <button onclick="selectGameLobby('wingo')" id="lobby-pill-wingo" class="p-2.5 rounded-2xl bg-gradient-to-b from-amber-500/25 to-slate-900 border border-amber-500/50 text-left transition">
                        <div class="flex items-center justify-between mb-1">
                            <span class="w-7 h-7 rounded-lg bg-emerald-500/20 text-emerald-400 flex items-center justify-center"><i data-lucide="disc" class="w-4 h-4"></i></span>
                            <span class="text-[9px] font-extrabold px-1.5 py-0.5 rounded bg-emerald-500 text-slate-950">30S</span>
                        </div>
                        <div class="text-xs font-extrabold text-white">Win Go</div>
                        <div class="text-[9px] text-slate-400">Color Lottery</div>
                    </button>

                    <button onclick="selectGameLobby('crash')" id="lobby-pill-crash" class="p-2.5 rounded-2xl bg-slate-900/80 border border-white/10 text-left hover:border-white/25 transition">
                        <div class="flex items-center justify-between mb-1">
                            <span class="w-7 h-7 rounded-lg bg-rose-500/20 text-rose-400 flex items-center justify-center"><i data-lucide="rocket" class="w-4 h-4"></i></span>
                            <span class="text-[9px] font-extrabold px-1.5 py-0.5 rounded bg-rose-500/20 text-rose-300">HOT</span>
                        </div>
                        <div class="text-xs font-extrabold text-white">Aviator</div>
                        <div class="text-[9px] text-slate-400">Rocket Crash</div>
                    </button>

                    <button onclick="selectGameLobby('mines')" id="lobby-pill-mines" class="p-2.5 rounded-2xl bg-slate-900/80 border border-white/10 text-left hover:border-white/25 transition">
                        <div class="flex items-center justify-between mb-1">
                            <span class="w-7 h-7 rounded-lg bg-violet-500/20 text-violet-400 flex items-center justify-center"><i data-lucide="gem" class="w-4 h-4"></i></span>
                            <span class="text-[9px] font-extrabold px-1.5 py-0.5 rounded bg-violet-500/20 text-violet-300">4x4</span>
                        </div>
                        <div class="text-xs font-extrabold text-white">Mines</div>
                        <div class="text-[9px] text-slate-400">Gem Grid</div>
                    </button>
                </div>

                <!-- ==================== GAME A: WIN GO 30S ==================== -->
                <div id="lobby-game-wingo" class="space-y-3.5">
                    <!-- Period & Countdown Header -->
                    <div class="rounded-2xl bg-gradient-to-r from-[#171d2f] to-[#20182b] border border-amber-500/30 p-3.5 flex items-center justify-between shadow-lg">
                        <div class="space-y-1">
                            <div class="flex items-center gap-1.5">
                                <span class="px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 text-[10px] font-extrabold">Win Go 30s</span>
                                <button onclick="showToast('Green/Red = 2x • Violet = 4.5x • Big/Small = 2x • Exact Number = 9x', 'info')" class="text-[10px] text-slate-400 underline">Rules</button>
                            </div>
                            <div class="text-[10px] text-slate-400 uppercase font-semibold">Period ID</div>
                            <div id="wingo-period-display" class="text-sm font-mono font-extrabold text-white tracking-wider">2026120110001</div>
                        </div>

                        <div class="text-right space-y-1">
                            <div class="text-[10px] text-slate-400 uppercase font-semibold">Time Remaining</div>
                            <div class="flex items-center justify-end gap-1 font-mono font-black text-xl">
                                <span class="bg-slate-950 border border-white/15 px-2 py-1 rounded-lg text-amber-400">0</span>
                                <span class="bg-slate-950 border border-white/15 px-2 py-1 rounded-lg text-amber-400">0</span>
                                <span class="text-amber-400">:</span>
                                <span id="wingo-sec-tens" class="bg-slate-950 border border-white/15 px-2 py-1 rounded-lg text-emerald-400">3</span>
                                <span id="wingo-sec-ones" class="bg-slate-950 border border-white/15 px-2 py-1 rounded-lg text-emerald-400">0</span>
                            </div>
                        </div>
                    </div>

                    <!-- Betting Board -->
                    <div class="relative glass-panel rounded-2xl p-3.5 space-y-3 border border-white/10">
                        <!-- Last 5 Seconds Lock Overlay -->
                        <div id="wingo-lock-screen" class="hidden absolute inset-0 z-20 rounded-2xl bg-slate-950/90 backdrop-blur-xs flex flex-col items-center justify-center">
                            <div id="wingo-lock-num" class="text-5xl font-mono font-black text-amber-400 animate-bounce">5</div>
                            <div class="text-xs font-bold text-slate-300 mt-1">Bet Locked • Drawing Result...</div>
                        </div>

                        <!-- Join Green / Violet / Red -->
                        <div class="grid grid-cols-3 gap-2">
                            <button onclick="openBetSlip('Color', 'Green', 2)" class="py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold text-xs shadow-lg shadow-emerald-600/25 transition active:scale-95">
                                Join Green <span class="opacity-85 font-mono text-[10px]">2x</span>
                            </button>
                            <button onclick="openBetSlip('Color', 'Violet', 4.5)" class="py-2.5 rounded-xl bg-violet-600 hover:bg-violet-500 text-white font-extrabold text-xs shadow-lg shadow-violet-600/25 transition active:scale-95">
                                Join Violet <span class="opacity-85 font-mono text-[10px]">4.5x</span>
                            </button>
                            <button onclick="openBetSlip('Color', 'Red', 2)" class="py-2.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-extrabold text-xs shadow-lg shadow-rose-600/25 transition active:scale-95">
                                Join Red <span class="opacity-85 font-mono text-[10px]">2x</span>
                            </button>
                        </div>

                        <!-- 0-9 Number Buttons -->
                        <div class="grid grid-cols-5 gap-2 bg-slate-950/80 p-2.5 rounded-xl border border-white/5">
                            <button onclick="openBetSlip('Number', '0', 9)" class="h-10 rounded-full ball-red-violet font-mono font-black text-sm text-white flex items-center justify-center active:scale-90 transition">0</button>
                            <button onclick="openBetSlip('Number', '1', 9)" class="h-10 rounded-full ball-green font-mono font-black text-sm text-white flex items-center justify-center active:scale-90 transition">1</button>
                            <button onclick="openBetSlip('Number', '2', 9)" class="h-10 rounded-full ball-red font-mono font-black text-sm text-white flex items-center justify-center active:scale-90 transition">2</button>
                            <button onclick="openBetSlip('Number', '3', 9)" class="h-10 rounded-full ball-green font-mono font-black text-sm text-white flex items-center justify-center active:scale-90 transition">3</button>
                            <button onclick="openBetSlip('Number', '4', 9)" class="h-10 rounded-full ball-red font-mono font-black text-sm text-white flex items-center justify-center active:scale-90 transition">4</button>
                            <button onclick="openBetSlip('Number', '5', 9)" class="h-10 rounded-full ball-green-violet font-mono font-black text-sm text-white flex items-center justify-center active:scale-90 transition">5</button>
                            <button onclick="openBetSlip('Number', '6', 9)" class="h-10 rounded-full ball-red font-mono font-black text-sm text-white flex items-center justify-center active:scale-90 transition">6</button>
                            <button onclick="openBetSlip('Number', '7', 9)" class="h-10 rounded-full ball-green font-mono font-black text-sm text-white flex items-center justify-center active:scale-90 transition">7</button>
                            <button onclick="openBetSlip('Number', '8', 9)" class="h-10 rounded-full ball-red font-mono font-black text-sm text-white flex items-center justify-center active:scale-90 transition">8</button>
                            <button onclick="openBetSlip('Number', '9', 9)" class="h-10 rounded-full ball-green font-mono font-black text-sm text-white flex items-center justify-center active:scale-90 transition">9</button>
                        </div>

                        <!-- Big / Small Buttons -->
                        <div class="grid grid-cols-2 gap-2">
                            <button onclick="openBetSlip('Size', 'Big', 2)" class="py-2.5 rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 text-slate-950 font-black text-xs shadow transition active:scale-95">
                                BIG (5–9) • 2x
                            </button>
                            <button onclick="openBetSlip('Size', 'Small', 2)" class="py-2.5 rounded-xl bg-gradient-to-r from-sky-500 to-indigo-500 text-white font-black text-xs shadow transition active:scale-95">
                                SMALL (0–4) • 2x
                            </button>
                        </div>
                    </div>

                    <!-- History vs My Orders Sub-Tabs -->
                    <div class="glass-panel rounded-2xl overflow-hidden border border-white/10">
                        <div class="grid grid-cols-2 bg-slate-900/95 border-b border-white/10 p-1 gap-1">
                            <button onclick="switchWinGoRecordTab('history')" id="wg-rec-tab-history" class="py-2 rounded-xl bg-amber-500 text-slate-950 font-extrabold text-xs transition">
                                Game History (10)
                            </button>
                            <button onclick="switchWinGoRecordTab('orders')" id="wg-rec-tab-orders" class="py-2 rounded-xl text-slate-400 hover:text-white font-bold text-xs transition">
                                My Orders (<span id="wg-my-orders-count">0</span>)
                            </button>
                        </div>

                        <!-- Game History Table -->
                        <div id="wg-panel-history">
                            <table class="w-full text-left text-xs">
                                <thead>
                                    <tr class="text-[10px] text-slate-400 uppercase border-b border-white/5 bg-slate-950/50">
                                        <th class="py-2 px-3">Period</th>
                                        <th class="py-2 px-3 text-center">Number</th>
                                        <th class="py-2 px-3 text-center">Big/Small</th>
                                        <th class="py-2 px-3 text-right">Color</th>
                                    </tr>
                                </thead>
                                <tbody id="wingo-history-tbody" class="divide-y divide-white/5 font-mono text-[11px]"></tbody>
                            </table>
                        </div>

                        <!-- My Orders Table -->
                        <div id="wg-panel-orders" class="hidden divide-y divide-white/5 max-h-64 overflow-y-auto"></div>
                    </div>
                </div>

                <!-- ==================== GAME B: AVIATOR / CRASH ==================== -->
                <div id="lobby-game-crash" class="hidden space-y-3">
                    <div class="glass-panel rounded-2xl p-3.5 border border-rose-500/30 space-y-3">
                        <div class="flex items-center justify-between">
                            <div>
                                <h3 class="text-sm font-extrabold text-white flex items-center gap-1.5">
                                    <i data-lucide="rocket" class="w-4 h-4 text-rose-400"></i> CashFlow Aviator
                                </h3>
                                <p class="text-[10px] text-slate-400">Cash out before the rocket flies away!</p>
                            </div>
                            <div id="crash-recent-pills" class="flex gap-1 text-[10px] font-mono">
                                <span class="px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-400 font-bold">2.45x</span>
                                <span class="px-2 py-0.5 rounded bg-rose-500/20 text-rose-400 font-bold">1.15x</span>
                                <span class="px-2 py-0.5 rounded bg-violet-500/20 text-violet-400 font-bold">6.20x</span>
                            </div>
                        </div>

                        <div class="relative rounded-2xl overflow-hidden bg-[#060911] border border-white/10 h-44 flex items-center justify-center">
                            <canvas id="crash-canvas" class="w-full h-full block"></canvas>
                            <div class="absolute inset-0 flex flex-col items-center justify-center pointer-events-none">
                                <div id="crash-mult-text" class="text-4xl font-mono font-black text-white drop-shadow">1.00x</div>
                                <div id="crash-sub-text" class="text-[11px] font-bold text-slate-400 mt-1">Ready for Takeoff</div>
                            </div>
                        </div>

                        <div class="grid grid-cols-2 gap-2.5 items-end">
                            <div>
                                <label class="block text-[10px] text-slate-400 font-bold uppercase mb-1">Bet Stake (₹)</label>
                                <input id="crash-stake-input" type="number" value="100" min="10" class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2.5 text-xs font-mono font-bold text-amber-400 focus:outline-none">
                            </div>
                            <button id="crash-btn" onclick="toggleCrashRound()" class="py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-slate-950 font-black text-xs shadow-lg transition active:scale-95">
                                PLACE BET & FLY
                            </button>
                        </div>
                    </div>
                </div>

                <!-- ==================== GAME C: TREASURE MINES ==================== -->
                <div id="lobby-game-mines" class="hidden space-y-3">
                    <div class="glass-panel rounded-2xl p-3.5 border border-violet-500/30 space-y-3">
                        <div class="flex items-center justify-between">
                            <div>
                                <h3 class="text-sm font-extrabold text-white flex items-center gap-1.5">
                                    <i data-lucide="gem" class="w-4 h-4 text-violet-400"></i> Treasure Mines (4x4)
                                </h3>
                                <p class="text-[10px] text-slate-400">Find diamonds & cash out anytime</p>
                            </div>
                            <div class="text-right">
                                <div class="text-[9px] text-slate-400 uppercase">Current Payout</div>
                                <div id="mines-payout-text" class="text-sm font-mono font-extrabold text-emerald-400">₹0.00</div>
                            </div>
                        </div>

                        <div id="mines-board" class="grid grid-cols-4 gap-2 bg-slate-950/90 p-2.5 rounded-2xl border border-white/10"></div>

                        <div class="grid grid-cols-3 gap-2 items-end">
                            <div>
                                <label class="block text-[10px] text-slate-400 font-bold mb-1">Bet (₹)</label>
                                <input id="mines-stake-input" type="number" value="100" min="10" class="w-full bg-slate-950 border border-white/15 rounded-xl px-2.5 py-2 text-xs font-mono font-bold text-amber-400">
                            </div>
                            <div>
                                <label class="block text-[10px] text-slate-400 font-bold mb-1">Mines</label>
                                <select id="mines-bombs-select" class="w-full bg-slate-950 border border-white/15 rounded-xl px-2.5 py-2 text-xs font-mono text-white">
                                    <option value="1">1 Mine</option>
                                    <option value="2">2 Mines</option>
                                    <option value="3" selected>3 Mines</option>
                                    <option value="4">4 Mines</option>
                                </select>
                            </div>
                            <button id="mines-btn" onclick="toggleMinesRound()" class="py-2.5 rounded-xl gold-gradient text-slate-950 font-black text-xs shadow transition active:scale-95">
                                START GAME
                            </button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- ==================== TAB 2: ACTIVITY ==================== -->
            <div id="tab-activity" class="user-tab-view hidden space-y-4">
                <div class="rounded-2xl bg-gradient-to-r from-amber-500/20 via-slate-900 to-emerald-500/15 border border-amber-500/30 p-4">
                    <h2 class="text-base font-extrabold text-white">7-Day Daily Check-In Streak</h2>
                    <p class="text-xs text-slate-300 mt-0.5">Claim daily attendance rewards (+₹50 to +₹500) directly into your CashFlow wallet.</p>
                </div>

                <div id="activity-checkin-grid" class="grid grid-cols-4 gap-2"></div>

                <button onclick="claimDailyAttendance()" class="w-full py-3 rounded-xl gold-gradient text-slate-950 font-extrabold text-xs shadow-lg transition active:scale-95">
                    CLAIM TODAY'S CHECK-IN REWARD
                </button>

                <!-- Win Streak & Active Events -->
                <div class="glass-panel rounded-2xl p-4 space-y-3 border border-white/10">
                    <h3 class="text-xs font-extrabold text-amber-400 uppercase tracking-wider">Win Streak & Active Events</h3>
                    <div class="bg-slate-950/80 border border-white/5 rounded-xl p-3 flex items-center justify-between">
                        <div>
                            <div class="text-xs font-bold text-white">3X Win Go Streak Bonus</div>
                            <div class="text-[10px] text-slate-400">Win 3 consecutive rounds in Win Go 30s</div>
                        </div>
                        <button onclick="claimEventBonus('streak3', 300)" class="px-3 py-1.5 rounded-lg bg-emerald-500 text-slate-950 font-extrabold text-[11px]">Claim ₹300</button>
                    </div>
                    <div class="bg-slate-950/80 border border-white/5 rounded-xl p-3 flex items-center justify-between">
                        <div>
                            <div class="text-xs font-bold text-white">First Crypto / UPI Deposit Event</div>
                            <div class="text-[10px] text-slate-400">Instant extra bonus on your first top-up</div>
                        </div>
                        <button onclick="claimEventBonus('firstdep', 500)" class="px-3 py-1.5 rounded-lg bg-amber-500 text-slate-950 font-extrabold text-[11px]">Claim ₹500</button>
                    </div>
                </div>
            </div>

            <!-- ==================== TAB 3: PROMOTION ==================== -->
            <div id="tab-promotion" class="user-tab-view hidden space-y-4">
                <div class="rounded-2xl bg-gradient-to-br from-amber-500/25 via-[#151b2b] to-violet-950/40 border border-amber-500/35 p-4 text-center space-y-2">
                    <span class="px-2.5 py-0.5 rounded-full bg-amber-500/20 text-amber-300 text-[10px] font-extrabold">PARTNER REFERRAL DASHBOARD</span>
                    <h2 class="text-lg font-black text-white">Earn <span id="promo-commission-display" class="text-amber-400">3.5%</span> Lifetime Commission</h2>
                    <p class="text-[11px] text-slate-300">Invite players with your UID code and earn instant rebates on every bet.</p>
                </div>

                <div class="grid grid-cols-2 gap-2.5">
                    <div class="glass-panel rounded-2xl p-3.5 text-center">
                        <div class="text-[10px] text-slate-400 uppercase font-bold">Total Subordinates</div>
                        <div class="text-xl font-mono font-black text-white mt-1">18</div>
                    </div>
                    <div class="glass-panel rounded-2xl p-3.5 text-center">
                        <div class="text-[10px] text-slate-400 uppercase font-bold">Commission Earned</div>
                        <div class="text-xl font-mono font-black text-emerald-400 mt-1">₹2,450.00</div>
                    </div>
                </div>

                <div class="glass-panel rounded-2xl p-4 space-y-3 border border-white/10">
                    <div>
                        <label class="block text-[10px] text-slate-400 uppercase font-bold mb-1">Your Unique Invite Code</label>
                        <div class="flex items-center justify-between bg-slate-950 border border-white/10 rounded-xl px-3.5 py-2.5">
                            <span id="promo-uid-code" class="font-mono font-extrabold text-amber-400 text-sm">CF882910</span>
                            <button onclick="copyToClipboard('promo-uid-code', 'Invite Code')" class="px-2.5 py-1 rounded-lg bg-amber-500/20 text-amber-300 text-[11px] font-bold">Copy Code</button>
                        </div>
                    </div>
                    <div>
                        <label class="block text-[10px] text-slate-400 uppercase font-bold mb-1">Partner Invitation Link</label>
                        <div class="flex items-center justify-between gap-2 bg-slate-950 border border-white/10 rounded-xl px-3.5 py-2.5">
                            <span id="promo-ref-link" class="font-mono text-[11px] text-slate-300 truncate">https://cashflow.vip/signup?ref=CF882910</span>
                            <button onclick="copyToClipboard('promo-ref-link', 'Referral Link')" class="px-2.5 py-1 rounded-lg gold-gradient text-slate-950 text-[11px] font-extrabold shrink-0">Copy Link</button>
                        </div>
                    </div>
                </div>

                <!-- Multi-Tier Commission Rules -->
                <div class="glass-panel rounded-2xl p-4 space-y-2 border border-white/10 text-xs">
                    <h3 class="font-extrabold text-white">Multi-Tier Commission Structure</h3>
                    <div class="flex justify-between py-1.5 border-b border-white/5 text-slate-300"><span>Tier 1 (Direct Invite)</span><span class="font-mono font-bold text-amber-400">3.5% Rebate</span></div>
                    <div class="flex justify-between py-1.5 border-b border-white/5 text-slate-300"><span>Tier 2 (Sub-Agent)</span><span class="font-mono font-bold text-emerald-400">1.5% Rebate</span></div>
                    <div class="flex justify-between py-1.5 text-slate-300"><span>Tier 3 (Network Level)</span><span class="font-mono font-bold text-sky-400">0.75% Rebate</span></div>
                </div>
            </div>

            <!-- ==================== TAB 4: WALLET ==================== -->
            <div id="tab-wallet" class="user-tab-view hidden space-y-4">
                <div class="rounded-2xl gold-gradient p-4 text-slate-950 shadow-xl space-y-3">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-extrabold uppercase tracking-wider opacity-85">Total Wallet Balance</span>
                        <i data-lucide="wallet" class="w-5 h-5"></i>
                    </div>
                    <div id="wallet-main-balance" class="text-3xl font-mono font-black">₹10,000.00</div>
                    <div class="grid grid-cols-2 gap-2.5 pt-1">
                        <button onclick="openDepositModal()" class="py-2.5 rounded-xl bg-slate-950 text-amber-400 font-extrabold text-xs shadow transition active:scale-95">
                            + Deposit
                        </button>
                        <button onclick="openWithdrawModal()" class="py-2.5 rounded-xl bg-white/95 text-slate-950 font-extrabold text-xs shadow transition active:scale-95">
                            Withdraw
                        </button>
                    </div>
                </div>

                <!-- Complete Transaction Ledger -->
                <div class="glass-panel rounded-2xl overflow-hidden border border-white/10">
                    <div class="px-3.5 py-2.5 bg-slate-900/90 border-b border-white/10 flex items-center justify-between">
                        <span class="text-xs font-extrabold text-white">Transaction Ledger</span>
                        <span class="text-[10px] text-slate-400">Deposits • Bets • Wins</span>
                    </div>
                    <div id="wallet-transactions-list" class="divide-y divide-white/5 max-h-[380px] overflow-y-auto"></div>
                </div>
            </div>

            <!-- ==================== TAB 5: ACCOUNT ==================== -->
            <div id="tab-account" class="user-tab-view hidden space-y-4">
                <div class="glass-panel rounded-2xl p-4 border border-amber-500/30 flex items-center gap-3.5">
                    <div class="w-14 h-14 rounded-2xl gold-gradient flex items-center justify-center text-slate-950 font-black text-xl shrink-0">
                        <span id="account-avatar-char">V</span>
                    </div>
                    <div class="flex-1 min-w-0">
                        <div class="flex items-center gap-2">
                            <h2 id="account-user-name" class="text-base font-extrabold text-white truncate">VIP Demo Player</h2>
                            <span class="px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 text-[10px] font-extrabold">VIP 4</span>
                        </div>
                        <div class="text-xs font-mono text-slate-300 mt-0.5">+91 <span id="account-user-number">9876543210</span></div>
                        <div class="text-[11px] font-mono text-amber-400 mt-0.5">UID: <span id="account-user-uid">CF882910</span></div>
                    </div>
                </div>

                <!-- Quick Stats -->
                <div class="grid grid-cols-2 gap-2.5">
                    <div class="glass-panel rounded-2xl p-3.5 text-center">
                        <div class="text-[10px] text-slate-400 uppercase font-bold">Total Bets Placed</div>
                        <div id="account-stat-bets" class="text-xl font-mono font-black text-white mt-1">0</div>
                    </div>
                    <div class="glass-panel rounded-2xl p-3.5 text-center">
                        <div class="text-[10px] text-slate-400 uppercase font-bold">Total Wins</div>
                        <div id="account-stat-wins" class="text-xl font-mono font-black text-emerald-400 mt-1">0</div>
                    </div>
                </div>

                <!-- Switch to Admin Portal & Log Out -->
                <div class="space-y-2.5">
                    <button onclick="openAdminLoginModal()" class="w-full py-3.5 rounded-2xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-500/40 text-amber-300 font-extrabold text-xs flex items-center justify-center gap-2 transition">
                        <i data-lucide="shield-check" class="w-4 h-4"></i> Switch to Admin Portal
                    </button>

                    <button onclick="handleUserLogout()" class="w-full py-3.5 rounded-2xl bg-rose-500/15 hover:bg-rose-500/25 border border-rose-500/40 text-rose-400 font-extrabold text-xs flex items-center justify-center gap-2 transition">
                        <i data-lucide="log-out" class="w-4 h-4"></i> Log Out
                    </button>
                </div>
            </div>
        </main>

        <!-- FIXED 5-TAB BOTTOM NAVIGATION -->
        <nav class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[440px] z-30 glass-panel border-t border-white/10 px-2 py-1.5 grid grid-cols-5">
            <button onclick="switchUserTab('home')" id="bottom-nav-home" class="user-bottom-btn flex flex-col items-center justify-center py-1 text-amber-400 font-bold">
                <i data-lucide="home" class="w-5 h-5"></i>
                <span class="text-[10px] mt-0.5">Home</span>
            </button>
            <button onclick="switchUserTab('activity')" id="bottom-nav-activity" class="user-bottom-btn flex flex-col items-center justify-center py-1 text-slate-400 hover:text-white">
                <i data-lucide="gift" class="w-5 h-5"></i>
                <span class="text-[10px] mt-0.5">Activity</span>
            </button>
            <button onclick="switchUserTab('promotion')" id="bottom-nav-promotion" class="user-bottom-btn flex flex-col items-center justify-center py-1 text-slate-400 hover:text-white">
                <i data-lucide="share-2" class="w-5 h-5"></i>
                <span class="text-[10px] mt-0.5">Promotion</span>
            </button>
            <button onclick="switchUserTab('wallet')" id="bottom-nav-wallet" class="user-bottom-btn flex flex-col items-center justify-center py-1 text-slate-400 hover:text-white">
                <i data-lucide="wallet" class="w-5 h-5"></i>
                <span class="text-[10px] mt-0.5">Wallet</span>
            </button>
            <button onclick="switchUserTab('account')" id="bottom-nav-account" class="user-bottom-btn flex flex-col items-center justify-center py-1 text-slate-400 hover:text-white">
                <i data-lucide="user" class="w-5 h-5"></i>
                <span class="text-[10px] mt-0.5">Account</span>
            </button>
        </nav>
    </div>

    <!-- ===================================================================== -->
    <!-- WIN GO INTERACTIVE BET SLIP BOTTOM DRAWER                             -->
    <!-- ===================================================================== -->
    <div id="betslip-drawer" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-xs flex items-end justify-center">
        <div class="w-full max-w-[440px] bg-[#131826] border-t border-amber-500/40 rounded-t-3xl p-5 space-y-4 shadow-2xl">
            <div class="flex items-center justify-between">
                <div>
                    <span class="text-[10px] text-slate-400 uppercase font-bold">Win Go 30s Bet Slip</span>
                    <h3 id="betslip-header-text" class="text-base font-black text-amber-400">Join Green (2x)</h3>
                </div>
                <button onclick="closeBetSlip()" class="w-8 h-8 rounded-full bg-slate-800 flex items-center justify-center text-slate-300"><i data-lucide="x" class="w-4 h-4"></i></button>
            </div>

            <div>
                <label class="block text-[11px] text-slate-400 font-bold mb-1.5">Contract Amount (₹)</label>
                <div class="grid grid-cols-5 gap-1.5">
                    <button type="button" onclick="selectBetBase(10)" id="bs-base-10" class="bs-base-btn py-2 rounded-xl bg-amber-500 text-slate-950 font-mono font-extrabold text-xs">₹10</button>
                    <button type="button" onclick="selectBetBase(50)" id="bs-base-50" class="bs-base-btn py-2 rounded-xl bg-slate-800 text-white font-mono font-bold text-xs">₹50</button>
                    <button type="button" onclick="selectBetBase(100)" id="bs-base-100" class="bs-base-btn py-2 rounded-xl bg-slate-800 text-white font-mono font-bold text-xs">₹100</button>
                    <button type="button" onclick="selectBetBase(500)" id="bs-base-500" class="bs-base-btn py-2 rounded-xl bg-slate-800 text-white font-mono font-bold text-xs">₹500</button>
                    <button type="button" onclick="selectBetBase(1000)" id="bs-base-1000" class="bs-base-btn py-2 rounded-xl bg-slate-800 text-white font-mono font-bold text-xs">₹1000</button>
                </div>
            </div>

            <div>
                <label class="block text-[11px] text-slate-400 font-bold mb-1.5">Quantity Multiplier</label>
                <div class="grid grid-cols-5 gap-1.5">
                    <button type="button" onclick="selectBetMult(1)" id="bs-mult-1" class="bs-mult-btn py-2 rounded-xl bg-amber-500 text-slate-950 font-mono font-extrabold text-xs">X1</button>
                    <button type="button" onclick="selectBetMult(2)" id="bs-mult-2" class="bs-mult-btn py-2 rounded-xl bg-slate-800 text-white font-mono font-bold text-xs">X2</button>
                    <button type="button" onclick="selectBetMult(5)" id="bs-mult-5" class="bs-mult-btn py-2 rounded-xl bg-slate-800 text-white font-mono font-bold text-xs">X5</button>
                    <button type="button" onclick="selectBetMult(10)" id="bs-mult-10" class="bs-mult-btn py-2 rounded-xl bg-slate-800 text-white font-mono font-bold text-xs">X10</button>
                    <button type="button" onclick="selectBetMult(20)" id="bs-mult-20" class="bs-mult-btn py-2 rounded-xl bg-slate-800 text-white font-mono font-bold text-xs">X20</button>
                </div>
            </div>

            <div class="bg-slate-950/90 border border-white/10 rounded-xl p-3 flex items-center justify-between">
                <span class="text-xs text-slate-400 font-semibold">Total Bet Amount</span>
                <span id="betslip-total-display" class="text-base font-mono font-black text-emerald-400">₹10.00</span>
            </div>

            <button onclick="placeWinGoBet()" class="w-full py-3.5 rounded-xl gold-gradient text-slate-950 font-black text-xs shadow-lg transition active:scale-95">
                CONFIRM BET
            </button>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- DEPOSIT MODAL (DYNAMIC MULTI-GATEWAY & CUSTOM QR CODE RENDERER)       -->
    <!-- ===================================================================== -->
    <div id="deposit-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-xs flex items-center justify-center p-3">
        <div class="w-full max-w-[420px] bg-[#131826] border border-amber-500/35 rounded-3xl p-5 space-y-3.5 max-h-[92vh] overflow-y-auto">
            <div class="flex items-center justify-between">
                <h3 class="text-base font-extrabold text-white flex items-center gap-2">
                    <i data-lucide="arrow-down-circle" class="w-5 h-5 text-emerald-400"></i> Deposit Funds
                </h3>
                <button onclick="closeDepositModal()" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>

            <!-- Active Payment Method Pills (Dynamically populated from Admin Gateway & USDT) -->
            <div>
                <label class="block text-[10px] text-slate-400 uppercase font-bold mb-1.5">Select Payment Channel</label>
                <div id="dep-gateway-tabs" class="flex gap-1.5 overflow-x-auto pb-1"></div>
            </div>

            <!-- Selected Gateway Details + Custom QR Code Display -->
            <div id="dep-selected-gateway-card" class="bg-slate-950/95 border border-amber-500/25 rounded-2xl p-3.5 space-y-2.5 text-xs"></div>

            <!-- Deposit Submission Form -->
            <form onsubmit="submitUserDeposit(event)" class="space-y-3">
                <div>
                    <label class="block text-[11px] text-slate-400 font-bold mb-1">Deposit Amount (₹)</label>
                    <div class="grid grid-cols-4 gap-1.5 mb-2">
                        <button type="button" onclick="setDepositQuickAmount(100)" class="py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 font-mono text-xs font-bold">₹100</button>
                        <button type="button" onclick="setDepositQuickAmount(500)" class="py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 font-mono text-xs font-bold">₹500</button>
                        <button type="button" onclick="setDepositQuickAmount(1000)" class="py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 font-mono text-xs font-bold">₹1,000</button>
                        <button type="button" onclick="setDepositQuickAmount(5000)" class="py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 font-mono text-xs font-bold">₹5,000</button>
                    </div>
                    <input id="dep-amount-input" oninput="updateDepositConversionNote()" type="number" min="100" value="1000" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2.5 text-xs font-mono font-bold text-amber-400 focus:outline-none">
                    <div id="dep-usdt-note" class="hidden text-[11px] text-emerald-400 font-mono mt-1">≈ 10.87 USDT payable</div>
                </div>

                <div>
                    <label class="block text-[11px] text-slate-400 font-bold mb-1">12-Digit UTR / Transaction Hash</label>
                    <input id="dep-utr-input" type="text" placeholder="Enter 12-digit UTR or TxID" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2.5 text-xs font-mono text-white focus:outline-none">
                </div>

                <div>
                    <label class="block text-[11px] text-slate-400 font-bold mb-1">Payment Screenshot Proof</label>
                    <input id="dep-proof-input" type="file" accept="image/*" onchange="handleDepositScreenshotUpload(this)" class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-[11px] text-slate-300 file:mr-2 file:py-1 file:px-2.5 file:rounded-lg file:border-0 file:bg-amber-500/20 file:text-amber-300 file:font-bold">
                    <div id="dep-proof-preview-wrap" class="hidden mt-2 flex items-center gap-2 bg-slate-900 p-2 rounded-xl border border-white/10">
                        <img id="dep-proof-preview-img" src="" alt="Proof" class="w-10 h-10 rounded-lg object-cover border border-amber-500/40">
                        <span class="text-[11px] text-emerald-400 font-semibold">Screenshot attached & ready for Admin audit</span>
                    </div>
                </div>

                <button type="submit" class="w-full py-3 rounded-xl gold-gradient text-slate-950 font-black text-xs shadow-lg transition active:scale-95">
                    SUBMIT DEPOSIT & PROOF
                </button>
            </form>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- WITHDRAW MODAL                                                        -->
    <!-- ===================================================================== -->
    <div id="withdraw-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-xs flex items-center justify-center p-3">
        <div class="w-full max-w-[400px] bg-[#131826] border border-amber-500/35 rounded-3xl p-5 space-y-3.5">
            <div class="flex items-center justify-between">
                <h3 class="text-base font-extrabold text-white flex items-center gap-2">
                    <i data-lucide="arrow-up-circle" class="w-5 h-5 text-amber-400"></i> Withdraw Funds
                </h3>
                <button onclick="closeWithdrawModal()" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>

            <form onsubmit="submitUserWithdraw(event)" class="space-y-3">
                <div>
                    <label class="block text-[11px] text-slate-400 font-bold mb-1">Payout Method</label>
                    <select id="wd-method-select" class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2.5 text-xs text-white focus:outline-none">
                        <option value="UPI">UPI Instant Transfer</option>
                        <option value="Bank">Bank Account (IMPS/NEFT)</option>
                        <option value="USDT">USDT Crypto (TRC20/BEP20)</option>
                    </select>
                </div>
                <div>
                    <label class="block text-[11px] text-slate-400 font-bold mb-1">UPI ID / Bank A/C + IFSC / USDT Wallet</label>
                    <input id="wd-address-input" type="text" placeholder="e.g. player@ybl or TRC20 wallet address" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2.5 text-xs font-mono text-white focus:outline-none">
                </div>
                <div>
                    <label class="block text-[11px] text-slate-400 font-bold mb-1">Withdraw Amount (₹)</label>
                    <input id="wd-amount-input" type="number" min="100" value="500" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2.5 text-xs font-mono font-bold text-amber-400 focus:outline-none">
                </div>
                <button type="submit" class="w-full py-3 rounded-xl gold-gradient text-slate-950 font-black text-xs shadow-lg transition active:scale-95">
                    SUBMIT WITHDRAWAL REQUEST
                </button>
            </form>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- ANNOUNCEMENTS POPUP MODAL                                             -->
    <!-- ===================================================================== -->
    <div id="announcements-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="w-full max-w-[390px] bg-[#131826] border border-amber-500/35 rounded-3xl p-5 space-y-3.5 max-h-[80vh] overflow-y-auto">
            <div class="flex items-center justify-between">
                <h3 class="text-base font-extrabold text-amber-400 flex items-center gap-2">
                    <i data-lucide="megaphone" class="w-5 h-5"></i> System Announcements
                </h3>
                <button onclick="document.getElementById('announcements-modal').classList.add('hidden')" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <div id="announcements-modal-list" class="space-y-2.5"></div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- ADMIN LOGIN GATE MODAL                                                -->
    <!-- ===================================================================== -->
    <div id="admin-login-modal" class="hidden fixed inset-0 z-[100] bg-black/85 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="w-full max-w-[390px] bg-[#111624] border border-amber-500/40 rounded-3xl p-6 space-y-4 shadow-2xl">
            <div class="flex items-center justify-between">
                <div class="flex items-center gap-2.5">
                    <div class="w-10 h-10 rounded-xl gold-gradient flex items-center justify-center text-slate-950 shadow">
                        <i data-lucide="shield-check" class="w-5 h-5 stroke-[2.5]"></i>
                    </div>
                    <div>
                        <h3 class="text-base font-extrabold text-white">CashFlow Admin Login</h3>
                        <p class="text-[11px] text-slate-400">Super Admin & Staff Access</p>
                    </div>
                </div>
                <button onclick="document.getElementById('admin-login-modal').classList.add('hidden')" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>

            <form onsubmit="handleAdminLogin(event)" class="space-y-3">
                <div>
                    <label class="block text-[11px] font-bold text-slate-300 uppercase mb-1">Admin Username</label>
                    <input id="adm-login-user" type="text" placeholder="Enter admin username" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3.5 py-2.5 text-xs font-mono text-white focus:outline-none focus:border-amber-500">
                </div>
                <div>
                    <label class="block text-[11px] font-bold text-slate-300 uppercase mb-1">Admin Password</label>
                    <input id="adm-login-pass" type="password" placeholder="Enter admin password" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3.5 py-2.5 text-xs font-mono text-white focus:outline-none focus:border-amber-500">
                </div>
                <button type="submit" class="w-full py-3 rounded-xl gold-gradient text-slate-950 font-black text-xs shadow-lg transition active:scale-95">
                    ENTER ADMIN CONTROL PANEL
                </button>
            </form>

            <div class="bg-slate-950/90 border border-white/10 rounded-xl p-2.5 flex items-center justify-between">
                <span class="text-[11px] text-slate-400">Default: <strong class="text-amber-400 font-mono">admin</strong> / <strong class="text-amber-400 font-mono">admin123</strong></span>
                <button type="button" onclick="autoFillAdminLogin()" class="px-2.5 py-1 rounded-lg bg-amber-500/20 hover:bg-amber-500/30 text-amber-300 text-[10px] font-extrabold">
                    Auto-Fill Admin
                </button>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 3. FULL 9-MODULE ADMIN CONTROL PANEL (#admin-screen)                  -->
    <!-- ===================================================================== -->
    <div id="admin-screen" class="hidden w-full min-h-screen bg-[#07090f] text-slate-100 flex flex-col lg:flex-row">

        <!-- Mobile Admin Top Bar -->
        <header class="lg:hidden sticky top-0 z-40 glass-panel border-b border-white/10 px-4 py-3 flex items-center justify-between">
            <div class="flex items-center gap-2.5">
                <button onclick="toggleAdminMobileMenu()" class="p-2 rounded-xl bg-slate-900 border border-white/10 text-amber-400">
                    <i data-lucide="menu" class="w-5 h-5"></i>
                </button>
                <div>
                    <span class="font-black text-sm gold-text">CashFlow Admin</span>
                    <span id="adm-mob-role" class="ml-1.5 px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 text-[10px] font-bold">Super Admin</span>
                </div>
            </div>
            <button onclick="returnToUserApp()" class="px-3 py-1.5 rounded-xl bg-emerald-500 text-slate-950 text-xs font-extrabold flex items-center gap-1">
                <i data-lucide="smartphone" class="w-3.5 h-3.5"></i> Back to User App
            </button>
        </header>

        <!-- Admin Sidebar Navigation -->
        <aside id="admin-sidebar-drawer" class="hidden lg:flex flex-col w-64 shrink-0 bg-[#0c101b] border-r border-white/10 p-4 justify-between fixed lg:sticky top-0 h-screen z-50 overflow-y-auto">
            <div class="space-y-5">
                <div class="flex items-center justify-between">
                    <div class="flex items-center gap-2.5">
                        <div class="w-9 h-9 rounded-xl gold-gradient flex items-center justify-center text-slate-950 shadow">
                            <i data-lucide="crown" class="w-5 h-5 stroke-[2.5]"></i>
                        </div>
                        <div>
                            <div class="font-black text-base gold-text leading-none">CashFlow</div>
                            <div class="text-[10px] text-slate-400 font-bold mt-0.5">ADMIN CONTROL</div>
                        </div>
                    </div>
                    <button onclick="toggleAdminMobileMenu()" class="lg:hidden text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
                </div>

                <!-- Logged Staff Info -->
                <div class="bg-slate-950/90 border border-amber-500/25 rounded-2xl p-3 flex items-center gap-2.5">
                    <div class="w-9 h-9 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center font-black text-xs">
                        <i data-lucide="shield" class="w-4 h-4"></i>
                    </div>
                    <div class="min-w-0">
                        <div id="adm-sidebar-username" class="text-xs font-extrabold text-white truncate">admin</div>
                        <div id="adm-sidebar-role" class="text-[10px] text-amber-400 font-bold">Super Admin</div>
                    </div>
                </div>

                <!-- 9 Navigation Modules -->
                <nav class="space-y-1">
                    <button onclick="switchAdminSection('users')" id="adm-tab-users" class="adm-sidebar-btn w-full flex items-center justify-between px-3 py-2.5 rounded-xl bg-amber-500/15 text-amber-400 border border-amber-500/30 font-bold text-xs transition">
                        <span class="flex items-center gap-2.5"><i data-lucide="users" class="w-4 h-4"></i> 1. User Details</span>
                    </button>
                    <button onclick="switchAdminSection('orders')" id="adm-tab-orders" class="adm-sidebar-btn w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-slate-400 hover:bg-white/5 hover:text-white font-semibold text-xs transition">
                        <span class="flex items-center gap-2.5"><i data-lucide="file-check-2" class="w-4 h-4"></i> 2. Order & Proof</span>
                    </button>
                    <button onclick="switchAdminSection('deposit')" id="adm-tab-deposit" class="adm-sidebar-btn w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-slate-400 hover:bg-white/5 hover:text-white font-semibold text-xs transition">
                        <span class="flex items-center gap-2.5"><i data-lucide="arrow-down-left" class="w-4 h-4"></i> 3. Deposit</span>
                        <span id="adm-count-dep" class="px-1.5 py-0.5 rounded-full bg-emerald-500/20 text-emerald-400 text-[10px] font-mono font-bold">0</span>
                    </button>
                    <button onclick="switchAdminSection('withdraw')" id="adm-tab-withdraw" class="adm-sidebar-btn w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-slate-400 hover:bg-white/5 hover:text-white font-semibold text-xs transition">
                        <span class="flex items-center gap-2.5"><i data-lucide="arrow-up-right" class="w-4 h-4"></i> 4. Withdraw</span>
                        <span id="adm-count-wd" class="px-1.5 py-0.5 rounded-full bg-amber-500/20 text-amber-400 text-[10px] font-mono font-bold">0</span>
                    </button>
                    <button onclick="switchAdminSection('gateway')" id="adm-tab-gateway" class="adm-sidebar-btn w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-slate-400 hover:bg-white/5 hover:text-white font-semibold text-xs transition">
                        <span class="flex items-center gap-2.5"><i data-lucide="qr-code" class="w-4 h-4"></i> 5. Gateway & USDT</span>
                    </button>
                    <button onclick="switchAdminSection('banner')" id="adm-tab-banner" class="adm-sidebar-btn w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-slate-400 hover:bg-white/5 hover:text-white font-semibold text-xs transition">
                        <span class="flex items-center gap-2.5"><i data-lucide="image" class="w-4 h-4"></i> 6. Banner</span>
                    </button>
                    <button onclick="switchAdminSection('announcement')" id="adm-tab-announcement" class="adm-sidebar-btn w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-slate-400 hover:bg-white/5 hover:text-white font-semibold text-xs transition">
                        <span class="flex items-center gap-2.5"><i data-lucide="megaphone" class="w-4 h-4"></i> 7. Announcement</span>
                    </button>
                    <button onclick="switchAdminSection('setting')" id="adm-tab-setting" class="adm-sidebar-btn w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-slate-400 hover:bg-white/5 hover:text-white font-semibold text-xs transition">
                        <span class="flex items-center gap-2.5"><i data-lucide="sliders" class="w-4 h-4"></i> 8. Setting</span>
                    </button>
                    <button onclick="switchAdminSection('admins')" id="adm-tab-admins" class="adm-sidebar-btn w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-slate-400 hover:bg-white/5 hover:text-white font-semibold text-xs transition">
                        <span class="flex items-center gap-2.5"><i data-lucide="user-cog" class="w-4 h-4"></i> 9. Admins and Role</span>
                    </button>
                </nav>
            </div>

            <div class="pt-4 border-t border-white/10">
                <button onclick="returnToUserApp()" class="w-full py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-slate-950 font-black text-xs flex items-center justify-center gap-1.5 shadow transition">
                    <i data-lucide="smartphone" class="w-4 h-4"></i> Back to User App
                </button>
            </div>
        </aside>

        <!-- Admin Main Content Area -->
        <main class="flex-1 p-4 lg:p-6 max-w-6xl mx-auto w-full space-y-5">

            <!-- Top 5 KPI Summary Cards -->
            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3">
                <div class="glass-panel rounded-2xl p-3.5 border border-white/10">
                    <div class="text-[10px] text-slate-400 uppercase font-bold">Total Users</div>
                    <div id="kpi-total-users" class="text-xl font-mono font-black text-white mt-1">0</div>
                </div>
                <div class="glass-panel rounded-2xl p-3.5 border border-emerald-500/25">
                    <div class="text-[10px] text-slate-400 uppercase font-bold">Total User Balance</div>
                    <div id="kpi-total-balance" class="text-xl font-mono font-black text-emerald-400 mt-1">₹0</div>
                </div>
                <div class="glass-panel rounded-2xl p-3.5 border border-amber-500/25">
                    <div class="text-[10px] text-slate-400 uppercase font-bold">Pending Deposits</div>
                    <div id="kpi-pending-deps" class="text-xl font-mono font-black text-amber-400 mt-1">0</div>
                </div>
                <div class="glass-panel rounded-2xl p-3.5 border border-rose-500/25">
                    <div class="text-[10px] text-slate-400 uppercase font-bold">Pending Withdrawals</div>
                    <div id="kpi-pending-wds" class="text-xl font-mono font-black text-rose-400 mt-1">0</div>
                </div>
                <div class="glass-panel rounded-2xl p-3.5 border border-violet-500/25 col-span-2 sm:col-span-1">
                    <div class="text-[10px] text-slate-400 uppercase font-bold">Total Game Bets</div>
                    <div id="kpi-total-bets" class="text-xl font-mono font-black text-violet-400 mt-1">0</div>
                </div>
            </div>

            <!-- ==================== MODULE 1: USER DETAILS ==================== -->
            <section id="adm-sec-users" class="adm-section-panel space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                        <h2 class="text-lg font-extrabold text-white">1. User Details & Wallet Controls</h2>
                        <p class="text-xs text-slate-400">Search users by UID, Name, or Mobile Number. Adjust wallet balances (+₹500 / -₹500 or custom) and Ban/Unban users.</p>
                    </div>
                    <input id="adm-search-users" oninput="renderAdminUsers()" type="text" placeholder="Search UID, Name, Number..." class="bg-slate-900 border border-white/15 rounded-xl px-3.5 py-2 text-xs text-white focus:outline-none focus:border-amber-500">
                </div>

                <div class="glass-panel rounded-2xl overflow-hidden border border-white/10">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left text-xs">
                            <thead>
                                <tr class="bg-slate-900/90 text-slate-400 uppercase text-[10px] border-b border-white/10">
                                    <th class="py-3 px-4">UID & Name</th>
                                    <th class="py-3 px-4">Mobile Number</th>
                                    <th class="py-3 px-4">Password</th>
                                    <th class="py-3 px-4">Wallet Balance</th>
                                    <th class="py-3 px-4">Status</th>
                                    <th class="py-3 px-4 text-right">Quick Actions</th>
                                </tr>
                            </thead>
                            <tbody id="adm-users-table" class="divide-y divide-white/5"></tbody>
                        </table>
                    </div>
                </div>
            </section>

            <!-- ==================== MODULE 2: ORDER & PROOF ==================== -->
            <section id="adm-sec-orders" class="adm-section-panel hidden space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                        <h2 class="text-lg font-extrabold text-white">2. Order & Payment Proof Audit</h2>
                        <p class="text-xs text-slate-400">Unified view of Win Go / Mini-game Bet Orders and Deposit Screenshot Proofs.</p>
                    </div>
                    <div class="flex gap-1.5">
                        <button onclick="filterAdminOrders('all')" id="ord-btn-all" class="px-3 py-1.5 rounded-xl bg-amber-500 text-slate-950 font-bold text-xs">All</button>
                        <button onclick="filterAdminOrders('proof')" id="ord-btn-proof" class="px-3 py-1.5 rounded-xl bg-slate-900 text-slate-300 font-bold text-xs">Deposit Proofs</button>
                        <button onclick="filterAdminOrders('bet')" id="ord-btn-bet" class="px-3 py-1.5 rounded-xl bg-slate-900 text-slate-300 font-bold text-xs">Game Bets</button>
                    </div>
                </div>

                <div class="glass-panel rounded-2xl overflow-hidden border border-white/10">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left text-xs">
                            <thead>
                                <tr class="bg-slate-900/90 text-slate-400 uppercase text-[10px] border-b border-white/10">
                                    <th class="py-3 px-4">ID / Period</th>
                                    <th class="py-3 px-4">User</th>
                                    <th class="py-3 px-4">Category</th>
                                    <th class="py-3 px-4">Selection / UTR</th>
                                    <th class="py-3 px-4">Amount</th>
                                    <th class="py-3 px-4">Proof / Outcome</th>
                                    <th class="py-3 px-4 text-right">Status / Action</th>
                                </tr>
                            </thead>
                            <tbody id="adm-orders-table" class="divide-y divide-white/5"></tbody>
                        </table>
                    </div>
                </div>
            </section>

            <!-- ==================== MODULE 3: DEPOSIT ==================== -->
            <section id="adm-sec-deposit" class="adm-section-panel hidden space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                        <h2 class="text-lg font-extrabold text-white">3. Deposit Requests & Approval Queue</h2>
                        <p class="text-xs text-slate-400">Approve deposits to credit user wallets immediately, or reject invalid UTRs.</p>
                    </div>
                    <div class="flex gap-1.5">
                        <button onclick="filterAdminDeposits('All')" id="dep-btn-All" class="px-3 py-1.5 rounded-xl bg-amber-500 text-slate-950 font-bold text-xs">All</button>
                        <button onclick="filterAdminDeposits('Pending')" id="dep-btn-Pending" class="px-3 py-1.5 rounded-xl bg-slate-900 text-slate-300 font-bold text-xs">Pending</button>
                        <button onclick="filterAdminDeposits('Approved')" id="dep-btn-Approved" class="px-3 py-1.5 rounded-xl bg-slate-900 text-slate-300 font-bold text-xs">Approved</button>
                        <button onclick="filterAdminDeposits('Rejected')" id="dep-btn-Rejected" class="px-3 py-1.5 rounded-xl bg-slate-900 text-slate-300 font-bold text-xs">Rejected</button>
                    </div>
                </div>

                <div class="glass-panel rounded-2xl overflow-hidden border border-white/10">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left text-xs">
                            <thead>
                                <tr class="bg-slate-900/90 text-slate-400 uppercase text-[10px] border-b border-white/10">
                                    <th class="py-3 px-4">Req ID</th>
                                    <th class="py-3 px-4">User</th>
                                    <th class="py-3 px-4">Gateway</th>
                                    <th class="py-3 px-4">Amount</th>
                                    <th class="py-3 px-4">UTR & Screenshot</th>
                                    <th class="py-3 px-4">Status</th>
                                    <th class="py-3 px-4 text-right">Action</th>
                                </tr>
                            </thead>
                            <tbody id="adm-deposits-table" class="divide-y divide-white/5"></tbody>
                        </table>
                    </div>
                </div>
            </section>

            <!-- ==================== MODULE 4: WITHDRAW ==================== -->
            <section id="adm-sec-withdraw" class="adm-section-panel hidden space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                        <h2 class="text-lg font-extrabold text-white">4. Withdrawal Requests & Payouts</h2>
                        <p class="text-xs text-slate-400">Mark payouts as Paid or Reject to automatically refund the amount back to the user's wallet.</p>
                    </div>
                    <div class="flex gap-1.5">
                        <button onclick="filterAdminWithdraws('All')" id="wd-btn-All" class="px-3 py-1.5 rounded-xl bg-amber-500 text-slate-950 font-bold text-xs">All</button>
                        <button onclick="filterAdminWithdraws('Pending')" id="wd-btn-Pending" class="px-3 py-1.5 rounded-xl bg-slate-900 text-slate-300 font-bold text-xs">Pending</button>
                        <button onclick="filterAdminWithdraws('Paid')" id="wd-btn-Paid" class="px-3 py-1.5 rounded-xl bg-slate-900 text-slate-300 font-bold text-xs">Paid</button>
                        <button onclick="filterAdminWithdraws('Rejected')" id="wd-btn-Rejected" class="px-3 py-1.5 rounded-xl bg-slate-900 text-slate-300 font-bold text-xs">Rejected</button>
                    </div>
                </div>

                <div class="glass-panel rounded-2xl overflow-hidden border border-white/10">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left text-xs">
                            <thead>
                                <tr class="bg-slate-900/90 text-slate-400 uppercase text-[10px] border-b border-white/10">
                                    <th class="py-3 px-4">Req ID</th>
                                    <th class="py-3 px-4">User</th>
                                    <th class="py-3 px-4">Method & Address</th>
                                    <th class="py-3 px-4">Amount</th>
                                    <th class="py-3 px-4">Status</th>
                                    <th class="py-3 px-4 text-right">Action</th>
                                </tr>
                            </thead>
                            <tbody id="adm-withdraws-table" class="divide-y divide-white/5"></tbody>
                        </table>
                    </div>
                </div>
            </section>

            <!-- ==================== MODULE 5: GATEWAY & USDT (MULTI-METHOD + QR UPLOAD) ==================== -->
            <section id="adm-sec-gateway" class="adm-section-panel hidden space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                        <h2 class="text-lg font-extrabold text-white">5. Multi-Payment Gateway & Custom QR Code Manager</h2>
                        <p class="text-xs text-slate-400">Add unlimited UPI IDs, Bank Accounts, USDT Wallets, or Payment Links with Custom QR Code uploads synced live to User Deposit.</p>
                    </div>
                    <!-- Global USDT-to-INR Exchange Rate Editor -->
                    <div class="flex items-center gap-2 bg-slate-900 border border-amber-500/30 rounded-xl px-3 py-2">
                        <span class="text-[11px] font-bold text-amber-400">1 USDT = ₹</span>
                        <input id="adm-usdt-rate-input" type="number" step="0.5" value="92" class="w-16 bg-slate-950 border border-white/15 rounded-lg px-2 py-1 text-xs font-mono font-bold text-white">
                        <button onclick="saveGlobalUsdtRate()" class="px-2.5 py-1 rounded-lg gold-gradient text-slate-950 font-extrabold text-[11px]">Save Rate</button>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
                    <!-- Add New Payment Method Form -->
                    <form onsubmit="addPaymentGatewayMethod(event)" class="lg:col-span-5 glass-panel rounded-2xl p-4 border border-amber-500/30 space-y-3 h-fit">
                        <h3 class="text-sm font-extrabold text-amber-400 flex items-center gap-2">
                            <i data-lucide="plus-circle" class="w-4 h-4"></i> Add New Payment Method
                        </h3>

                        <div>
                            <label class="block text-[11px] text-slate-400 font-bold mb-1">Method Type</label>
                            <select id="gw-new-type" class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:outline-none">
                                <option value="UPI ID">UPI ID</option>
                                <option value="Bank Transfer">Bank Transfer</option>
                                <option value="USDT Crypto">USDT Crypto (TRC20 / BEP20)</option>
                                <option value="Auto Payment Link">Auto Payment Gateway / Link</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-[11px] text-slate-400 font-bold mb-1">Label / Display Title</label>
                            <input id="gw-new-label" type="text" placeholder="e.g. Fast UPI QR #1 or HDFC IMPS" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-[11px] text-slate-400 font-bold mb-1">UPI ID / Bank A/C / Wallet Address / URL</label>
                            <input id="gw-new-value" type="text" placeholder="e.g. cashflow@ybl or TQn9Y2khEs..." required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs font-mono text-white focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-[11px] text-slate-400 font-bold mb-1">Extra Details (IFSC / Network / Instructions)</label>
                            <input id="gw-new-extra" type="text" placeholder="e.g. TRC20 Network or IFSC: HDFC0001248" class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-[11px] text-slate-400 font-bold mb-1">Custom QR Code Image Upload (Optional)</label>
                            <input id="gw-new-qr-file" type="file" accept="image/*" onchange="previewNewGatewayQr(this)" class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-[11px] text-slate-300 file:mr-2 file:py-1 file:px-2.5 file:rounded-lg file:border-0 file:bg-amber-500/20 file:text-amber-300 file:font-bold">
                            <div id="gw-qr-preview-box" class="hidden mt-2 flex items-center gap-3 bg-slate-950 p-2 rounded-xl border border-white/10">
                                <img id="gw-qr-preview-img" src="" alt="QR Preview" class="w-14 h-14 rounded-lg bg-white p-1 object-contain">
                                <span class="text-[11px] text-emerald-400 font-semibold">Custom QR ready to attach</span>
                            </div>
                        </div>

                        <button type="submit" class="w-full py-3 rounded-xl gold-gradient text-slate-950 font-black text-xs shadow-lg transition active:scale-95">
                            + ADD PAYMENT METHOD
                        </button>
                    </form>

                    <!-- Saved Payment Gateways List -->
                    <div class="lg:col-span-7 space-y-3">
                        <div class="text-xs font-extrabold text-slate-300 uppercase tracking-wider">Saved Payment Gateways & QR Codes</div>
                        <div id="adm-gateways-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
                    </div>
                </div>
            </section>

            <!-- ==================== MODULE 6: BANNER ==================== -->
            <section id="adm-sec-banner" class="adm-section-panel hidden space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                        <h2 class="text-lg font-extrabold text-white">6. Home Slider Banners</h2>
                        <p class="text-xs text-slate-400">Create promotional banners, toggle Active/Hidden status, or delete banners.</p>
                    </div>
                    <button onclick="document.getElementById('add-banner-modal').classList.remove('hidden')" class="px-3.5 py-2 rounded-xl gold-gradient text-slate-950 font-extrabold text-xs flex items-center gap-1.5">
                        <i data-lucide="plus" class="w-4 h-4"></i> Add New Banner
                    </button>
                </div>
                <div id="adm-banners-grid" class="grid grid-cols-1 md:grid-cols-3 gap-4"></div>
            </section>

            <!-- ==================== MODULE 7: ANNOUNCEMENT ==================== -->
            <section id="adm-sec-announcement" class="adm-section-panel hidden space-y-4">
                <div>
                    <h2 class="text-lg font-extrabold text-white">7. Announcement & Live Marquee Control</h2>
                    <p class="text-xs text-slate-400">Update the live scrolling marquee bar on the Home screen and publish instant system notices.</p>
                </div>

                <div class="glass-panel rounded-2xl p-4 border border-white/10 space-y-3">
                    <label class="block text-xs font-bold text-amber-400">Live Scrolling Marquee Text</label>
                    <div class="flex flex-col sm:flex-row gap-2">
                        <input id="adm-marquee-editor" type="text" class="flex-1 bg-slate-950 border border-white/15 rounded-xl px-3.5 py-2.5 text-xs text-white focus:outline-none">
                        <button onclick="updateLiveMarquee()" class="px-4 py-2.5 rounded-xl gold-gradient text-slate-950 font-extrabold text-xs">Save Marquee</button>
                    </div>
                </div>

                <div class="glass-panel rounded-2xl p-4 border border-white/10 space-y-3">
                    <h3 class="text-xs font-extrabold text-white uppercase">Publish Instant System Notice</h3>
                    <form onsubmit="publishSystemNotice(event)" class="grid grid-cols-1 sm:grid-cols-4 gap-2">
                        <input id="adm-notice-title" type="text" placeholder="Notice Title" required class="bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs text-white">
                        <input id="adm-notice-body" type="text" placeholder="Notice message body..." required class="sm:col-span-2 bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs text-white">
                        <button type="submit" class="py-2 rounded-xl bg-emerald-500 text-slate-950 font-extrabold text-xs">Publish Notice</button>
                    </form>
                    <div id="adm-notices-list" class="space-y-2 pt-2"></div>
                </div>
            </section>

            <!-- ==================== MODULE 8: SETTING & WIN GO OVERRIDE ==================== -->
            <section id="adm-sec-setting" class="adm-section-panel hidden space-y-4">
                <div>
                    <h2 class="text-lg font-extrabold text-white">8. Platform Settings & Win Go 30s Next Result Override</h2>
                    <p class="text-xs text-slate-400">Control global app settings and force the exact winning number (0–9) for the upcoming Win Go 30s round.</p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <form onsubmit="saveAppSettings(event)" class="glass-panel rounded-2xl p-4 border border-white/10 space-y-3">
                        <h3 class="text-sm font-extrabold text-amber-400">App Configuration</h3>
                        <div>
                            <label class="block text-[11px] text-slate-400 mb-1">App Name</label>
                            <input id="set-app-name" type="text" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs text-white">
                        </div>
                        <div class="grid grid-cols-2 gap-2.5">
                            <div>
                                <label class="block text-[11px] text-slate-400 mb-1">Sign-Up Welcome Bonus (₹)</label>
                                <input id="set-signup-bonus" type="number" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs font-mono text-white">
                            </div>
                            <div>
                                <label class="block text-[11px] text-slate-400 mb-1">Referral Commission (%)</label>
                                <input id="set-ref-comm" type="number" step="0.5" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs font-mono text-white">
                            </div>
                        </div>
                        <div class="flex items-center justify-between bg-slate-950/90 border border-white/10 rounded-xl p-3">
                            <div>
                                <div class="text-xs font-bold text-white">Maintenance Mode</div>
                                <div class="text-[10px] text-slate-400">Displays maintenance banner & pauses bets in User App</div>
                            </div>
                            <input id="set-maint-checkbox" type="checkbox" class="w-4 h-4 accent-rose-500">
                        </div>
                        <button type="submit" class="w-full py-2.5 rounded-xl gold-gradient text-slate-950 font-black text-xs">SAVE APP SETTINGS</button>
                    </form>

                    <!-- Win Go 30s Next Result Override -->
                    <div class="glass-panel rounded-2xl p-4 border border-amber-500/35 space-y-3">
                        <div class="flex items-center justify-between">
                            <h3 class="text-sm font-extrabold text-emerald-400 flex items-center gap-1.5">
                                <i data-lucide="cpu" class="w-4 h-4"></i> Win Go 30s Next Result Override
                            </h3>
                            <span id="adm-live-timer-pill" class="px-2.5 py-0.5 rounded bg-slate-900 text-amber-400 font-mono text-xs font-bold">30s</span>
                        </div>
                        <div class="bg-slate-950/90 border border-white/10 rounded-xl p-2.5 flex items-center justify-between text-xs">
                            <span class="text-slate-400">Upcoming Round Mode:</span>
                            <span id="adm-override-label" class="font-mono font-extrabold text-amber-400">AUTO RANDOM</span>
                        </div>
                        <div class="grid grid-cols-5 gap-2">
                            <button type="button" onclick="forceNextWinGoNumber(0)" class="py-2 rounded-xl bg-slate-900 hover:bg-violet-600 border border-white/10 font-mono font-extrabold text-xs">0 (R+V)</button>
                            <button type="button" onclick="forceNextWinGoNumber(1)" class="py-2 rounded-xl bg-slate-900 hover:bg-emerald-600 border border-white/10 font-mono font-extrabold text-xs">1 (G)</button>
                            <button type="button" onclick="forceNextWinGoNumber(2)" class="py-2 rounded-xl bg-slate-900 hover:bg-rose-600 border border-white/10 font-mono font-extrabold text-xs">2 (R)</button>
                            <button type="button" onclick="forceNextWinGoNumber(3)" class="py-2 rounded-xl bg-slate-900 hover:bg-emerald-600 border border-white/10 font-mono font-extrabold text-xs">3 (G)</button>
                            <button type="button" onclick="forceNextWinGoNumber(4)" class="py-2 rounded-xl bg-slate-900 hover:bg-rose-600 border border-white/10 font-mono font-extrabold text-xs">4 (R)</button>
                            <button type="button" onclick="forceNextWinGoNumber(5)" class="py-2 rounded-xl bg-slate-900 hover:bg-violet-600 border border-white/10 font-mono font-extrabold text-xs">5 (G+V)</button>
                            <button type="button" onclick="forceNextWinGoNumber(6)" class="py-2 rounded-xl bg-slate-900 hover:bg-rose-600 border border-white/10 font-mono font-extrabold text-xs">6 (R)</button>
                            <button type="button" onclick="forceNextWinGoNumber(7)" class="py-2 rounded-xl bg-slate-900 hover:bg-emerald-600 border border-white/10 font-mono font-extrabold text-xs">7 (G)</button>
                            <button type="button" onclick="forceNextWinGoNumber(8)" class="py-2 rounded-xl bg-slate-900 hover:bg-rose-600 border border-white/10 font-mono font-extrabold text-xs">8 (R)</button>
                            <button type="button" onclick="forceNextWinGoNumber(9)" class="py-2 rounded-xl bg-slate-900 hover:bg-emerald-600 border border-white/10 font-mono font-extrabold text-xs">9 (G)</button>
                        </div>
                        <button type="button" onclick="forceNextWinGoNumber(null)" class="w-full py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-bold text-xs">
                            Reset to Auto Random
                        </button>
                    </div>
                </div>
            </section>

            <!-- ==================== MODULE 9: ADMINS AND ROLE ==================== -->
            <section id="adm-sec-admins" class="adm-section-panel hidden space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                        <h2 class="text-lg font-extrabold text-white">9. Admins & Role Management</h2>
                        <p class="text-xs text-slate-400">Create and manage Super Admin, Finance Manager, Support Agent, and Game Operator staff accounts.</p>
                    </div>
                    <button onclick="document.getElementById('add-admin-modal').classList.remove('hidden')" class="px-3.5 py-2 rounded-xl gold-gradient text-slate-950 font-extrabold text-xs flex items-center gap-1.5">
                        <i data-lucide="user-plus" class="w-4 h-4"></i> Add Admin Staff
                    </button>
                </div>

                <div class="glass-panel rounded-2xl overflow-hidden border border-white/10">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left text-xs">
                            <thead>
                                <tr class="bg-slate-900/90 text-slate-400 uppercase text-[10px] border-b border-white/10">
                                    <th class="py-3 px-4">Username</th>
                                    <th class="py-3 px-4">Password</th>
                                    <th class="py-3 px-4">Role</th>
                                    <th class="py-3 px-4">Access Scope</th>
                                    <th class="py-3 px-4 text-right">Actions</th>
                                </tr>
                            </thead>
                            <tbody id="adm-staff-table" class="divide-y divide-white/5"></tbody>
                        </table>
                    </div>
                </div>
            </section>
        </main>
    </div>

    <!-- ===================================================================== -->
    <!-- ADMIN HELPER MODALS (PROOF VIEWER / ADD BANNER / ADD ADMIN)           -->
    <!-- ===================================================================== -->
    <div id="proof-viewer-modal" class="hidden fixed inset-0 z-[120] bg-black/85 flex items-center justify-center p-4">
        <div class="w-full max-w-[380px] bg-[#131826] border border-amber-500/40 rounded-3xl p-5 space-y-3 text-center">
            <div class="flex items-center justify-between">
                <h3 class="text-sm font-extrabold text-white">Payment Screenshot Proof</h3>
                <button onclick="document.getElementById('proof-viewer-modal').classList.add('hidden')" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <p id="proof-viewer-meta" class="text-xs font-mono text-amber-400">UTR: 123456789012</p>
            <img id="proof-viewer-img" src="" alt="Payment Proof" class="w-full max-h-72 object-contain rounded-2xl bg-slate-950 border border-white/10 mx-auto">
        </div>
    </div>

    <div id="add-banner-modal" class="hidden fixed inset-0 z-[120] bg-black/80 flex items-center justify-center p-4">
        <form onsubmit="createNewBanner(event)" class="w-full max-w-[380px] bg-[#131826] border border-amber-500/35 rounded-3xl p-5 space-y-3">
            <h3 class="text-base font-extrabold text-white">Add Home Slider Banner</h3>
            <input id="bn-badge" type="text" placeholder="Badge Text (e.g. VIP JACKPOT)" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs text-white">
            <input id="bn-title" type="text" placeholder="Banner Title" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs text-white">
            <input id="bn-sub" type="text" placeholder="Subtitle Description" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs text-white">
            <select id="bn-gradient" class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs text-white">
                <option value="from-[#171e31] via-[#111625] to-amber-950/50">Royal Gold & Navy</option>
                <option value="from-emerald-950/75 via-[#111625] to-slate-900">Emerald VIP</option>
                <option value="from-violet-950/75 via-[#111625] to-rose-950/45">Violet & Crimson</option>
            </select>
            <div class="grid grid-cols-2 gap-2 pt-1">
                <button type="button" onclick="document.getElementById('add-banner-modal').classList.add('hidden')" class="py-2.5 rounded-xl bg-slate-800 text-slate-300 text-xs font-bold">Cancel</button>
                <button type="submit" class="py-2.5 rounded-xl gold-gradient text-slate-950 font-extrabold text-xs">Save Banner</button>
            </div>
        </form>
    </div>

    <div id="add-admin-modal" class="hidden fixed inset-0 z-[120] bg-black/80 flex items-center justify-center p-4">
        <form onsubmit="createNewAdminStaff(event)" class="w-full max-w-[380px] bg-[#131826] border border-amber-500/35 rounded-3xl p-5 space-y-3">
            <h3 class="text-base font-extrabold text-white">Add Staff Admin</h3>
            <input id="adm-new-user" type="text" placeholder="Username (e.g. finance_pro)" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs font-mono text-white">
            <input id="adm-new-pass" type="text" placeholder="Password" required class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs font-mono text-white">
            <select id="adm-new-role" class="w-full bg-slate-950 border border-white/15 rounded-xl px-3 py-2 text-xs text-white">
                <option value="Super Admin">Super Admin</option>
                <option value="Finance Manager">Finance Manager</option>
                <option value="Support Agent">Support Agent</option>
                <option value="Game Operator">Game Operator</option>
            </select>
            <div class="grid grid-cols-2 gap-2 pt-1">
                <button type="button" onclick="document.getElementById('add-admin-modal').classList.add('hidden')" class="py-2.5 rounded-xl bg-slate-800 text-slate-300 text-xs font-bold">Cancel</button>
                <button type="submit" class="py-2.5 rounded-xl gold-gradient text-slate-950 font-extrabold text-xs">Add Admin</button>
            </div>
        </form>
    </div>

    <script>
        // =====================================================================
        // UNIFIED MASTER STATE ('cashflow_master_v1') & SVG SAMPLE QR DATA
        // =====================================================================
        const MASTER_STORAGE_KEY = 'cashflow_master_v1';

        // Crisp inline SVG QR code data URI for pre-seeded gateways
        const SAMPLE_QR_SVG = 'data:image/svg+xml;utf8,' + encodeURIComponent(
            `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120" fill="none">
                <rect width="120" height="120" rx="8" fill="#ffffff"/>
                <rect x="12" y="12" width="32" height="32" stroke="#090c14" stroke-width="6"/>
                <rect x="21" y="21" width="14" height="14" fill="#090c14"/>
                <rect x="76" y="12" width="32" height="32" stroke="#090c14" stroke-width="6"/>
                <rect x="85" y="21" width="14" height="14" fill="#090c14"/>
                <rect x="12" y="76" width="32" height="32" stroke="#090c14" stroke-width="6"/>
                <rect x="21" y="85" width="14" height="14" fill="#090c14"/>
                <rect x="52" y="16" width="8" height="8" fill="#090c14"/>
                <rect x="52" y="32" width="14" height="8" fill="#090c14"/>
                <rect x="16" y="54" width="16" height="8" fill="#090c14"/>
                <rect x="44" y="48" width="16" height="16" rx="3" fill="#d97706"/>
                <rect x="68" y="52" width="12" height="12" fill="#090c14"/>
                <rect x="88" y="52" width="18" height="8" fill="#090c14"/>
                <rect x="54" y="74" width="10" height="18" fill="#090c14"/>
                <rect x="74" y="76" width="14" height="10" fill="#090c14"/>
                <rect x="94" y="84" width="12" height="22" fill="#090c14"/>
                <rect x="70" y="96" width="18" height="10" fill="#090c14"/>
            </svg>`
        );

        const SAMPLE_RECEIPT_SVG = 'data:image/svg+xml;utf8,' + encodeURIComponent(
            `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 260 160">
                <rect width="260" height="160" rx="12" fill="#0f172a"/>
                <circle cx="130" cy="46" r="18" fill="#10b981"/>
                <text x="130" y="52" font-family="sans-serif" font-size="18" font-weight="bold" fill="#05070c" text-anchor="middle">✓</text>
                <text x="130" y="88" font-family="sans-serif" font-size="13" font-weight="bold" fill="#f8fafc" text-anchor="middle">UPI Payment Successful</text>
                <text x="130" y="112" font-family="monospace" font-size="12" fill="#fbbf24" text-anchor="middle">UTR: 432918472910</text>
                <text x="130" y="134" font-family="sans-serif" font-size="10" fill="#94a3b8" text-anchor="middle">Verified Digital Receipt</text>
            </svg>`
        );

        const INITIAL_MASTER_STATE = {
            activeUserNumber: null,
            users: {
                '9876543210': {
                    uid: 'CF882910',
                    name: 'VIP Demo Player',
                    number: '9876543210',
                    password: '123456',
                    balance: 10000,
                    banned: false,
                    checkinDay: 2,
                    claimedToday: false,
                    claimedEvents: {},
                    transactions: [
                        { title: 'Sign-Up Welcome Bonus', amount: 10000, type: 'credit', status: 'Completed', time: 'Welcome' }
                    ]
                },
                '9123456789': {
                    uid: 'CF882942',
                    name: 'Aarav Verma',
                    number: '9123456789',
                    password: 'pass123',
                    balance: 15400,
                    banned: false,
                    checkinDay: 4,
                    claimedToday: true,
                    claimedEvents: { streak3: true },
                    transactions: [
                        { title: 'Sign-Up Welcome Bonus', amount: 10000, type: 'credit', status: 'Completed', time: 'Yesterday' },
                        { title: 'Win Go 30s Payout (#2026120110000)', amount: 5400, type: 'credit', status: 'Won', time: '10 mins ago' }
                    ]
                }
            },
            usdtRate: 92,
            gateways: [
                {
                    id: 'GW-101',
                    type: 'UPI ID',
                    label: 'CashFlow Fast UPI #1',
                    value: 'cashflow.vip@ybl',
                    extra: 'Instant Auto-Verify • Scan QR or Pay via GPay/PhonePe/Paytm',
                    qrImage: SAMPLE_QR_SVG,
                    active: true
                },
                {
                    id: 'GW-102',
                    type: 'Bank Transfer',
                    label: 'HDFC VIP Current A/C',
                    value: '50200084920194',
                    extra: 'IFSC: HDFC0001248 • A/C Name: CashFlow Gaming Pvt Ltd',
                    qrImage: '',
                    active: true
                },
                {
                    id: 'GW-103',
                    type: 'USDT Crypto',
                    label: 'USDT TRC20 Official',
                    value: 'TQn9Y2khEsLJW1ChVWFMSMeRDow5KcbLSE',
                    extra: 'Network: TRON (TRC20) • 0% Deposit Fee',
                    qrImage: SAMPLE_QR_SVG,
                    active: true
                }
            ],
            deposits: [
                {
                    id: 'DEP-9002',
                    userNumber: '9876543210',
                    userName: 'VIP Demo Player',
                    gatewayLabel: 'CashFlow Fast UPI #1',
                    amount: 2000,
                    utr: '432918472910',
                    proofImg: SAMPLE_RECEIPT_SVG,
                    status: 'Pending',
                    time: '2 mins ago'
                },
                {
                    id: 'DEP-9001',
                    userNumber: '9123456789',
                    userName: 'Aarav Verma',
                    gatewayLabel: 'USDT TRC20 Official',
                    amount: 5000,
                    utr: '0x9f2c881a4e71b209',
                    proofImg: SAMPLE_RECEIPT_SVG,
                    status: 'Pending',
                    time: '14 mins ago'
                }
            ],
            withdraws: [
                {
                    id: 'WD-7001',
                    userNumber: '9123456789',
                    userName: 'Aarav Verma',
                    method: 'UPI',
                    address: 'aarav.verma@okaxis',
                    amount: 1500,
                    status: 'Pending',
                    time: '6 mins ago'
                }
            ],
            betOrders: [
                {
                    id: 'BET-4002',
                    period: '2026120110000',
                    userNumber: '9123456789',
                    userName: 'Aarav Verma',
                    game: 'Win Go 30s',
                    selection: 'Green (2x)',
                    amount: 2700,
                    status: 'Won',
                    payout: 5400,
                    time: '10 mins ago'
                },
                {
                    id: 'BET-4001',
                    period: '2026120109999',
                    userNumber: '9876543210',
                    userName: 'VIP Demo Player',
                    game: 'Win Go 30s',
                    selection: 'Big (2x)',
                    amount: 500,
                    status: 'Lost',
                    payout: 0,
                    time: '15 mins ago'
                }
            ],
            wingoPeriod: 2026120110001,
            wingoHistory: [
                { period: '2026120110000', num: 7 },
                { period: '2026120109999', num: 2 },
                { period: '2026120109998', num: 5 },
                { period: '2026120109997', num: 0 },
                { period: '2026120109996', num: 8 },
                { period: '2026120109995', num: 3 },
                { period: '2026120109994', num: 6 },
                { period: '2026120109993', num: 1 },
                { period: '2026120109992', num: 9 },
                { period: '2026120109991', num: 4 }
            ],
            banners: [
                { id: 'BN-1', badge: 'LIVE ARENA', title: 'Predict Colors & Win Up To 9X Instantly!', subtitle: '30s Fast Rounds • Instant Wallet Settlement', gradient: 'from-[#171e31] via-[#111625] to-amber-950/50', active: true },
                { id: 'BN-2', badge: 'CRYPTO & UPI', title: 'Instant QR & USDT TRC20 Deposits Live', subtitle: 'Zero Gateway Fees • Fast Admin Approval', gradient: 'from-emerald-950/75 via-[#111625] to-slate-900', active: true },
                { id: 'BN-3', badge: 'AGENT REBATE', title: 'Invite Friends & Earn 3.5% Lifetime Commission', subtitle: 'Multi-Tier Partner Rewards Paid Daily', gradient: 'from-violet-950/75 via-[#111625] to-rose-950/45', active: true }
            ],
            marquee: '🔥 Player ***210 won ₹4,500 on Win Go 30s • Instant UPI QR, Bank & USDT Deposits Active 24/7 • Welcome to CashFlow VIP!',
            announcements: [
                { id: 'AN-1', title: 'Welcome to CashFlow VIP', body: 'Play Win Go 30s Color Prediction, Aviator Rocket Crash, and 4x4 Treasure Mines with instant demo wallet payouts.', time: 'Today' }
            ],
            settings: {
                appName: 'CashFlow',
                welcomeBonus: 10000,
                referralComm: 3.5,
                maintenanceMode: false,
                nextWinGoOverride: null
            },
            admins: [
                { username: 'admin', password: 'admin123', role: 'Super Admin' },
                { username: 'finance01', password: 'fin123', role: 'Finance Manager' }
            ]
        };

        // =====================================================================
        // UNIFIED STORAGE ACCESSORS
        // =====================================================================
        function loadMasterState() {
            try {
                const raw = localStorage.getItem(MASTER_STORAGE_KEY);
                if (!raw) {
                    localStorage.setItem(MASTER_STORAGE_KEY, JSON.stringify(INITIAL_MASTER_STATE));
                    return JSON.parse(JSON.stringify(INITIAL_MASTER_STATE));
                }
                return JSON.parse(raw);
            } catch (e) {
                return JSON.parse(JSON.stringify(INITIAL_MASTER_STATE));
            }
        }

        function saveMasterState(state) {
            try {
                localStorage.setItem(MASTER_STORAGE_KEY, JSON.stringify(state));
            } catch (e) {
                showToast('Storage quota warning: use smaller proof/QR images.', 'error');
            }
        }

        function fmtINR(val) {
            return '₹' + Number(val || 0).toLocaleString('en-IN', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
        }

        function showToast(message, type = 'info') {
            const box = document.getElementById('toast-container');
            const styles = {
                success: 'bg-emerald-950/95 border-emerald-500/60 text-emerald-200',
                error: 'bg-rose-950/95 border-rose-500/60 text-rose-200',
                info: 'bg-slate-900/95 border-amber-500/60 text-amber-200'
            };
            const el = document.createElement('div');
            el.className = `px-4 py-2.5 rounded-2xl border shadow-2xl text-xs font-bold transition-all ${styles[type] || styles.info}`;
            el.textContent = message;
            box.appendChild(el);
            setTimeout(() => { el.style.opacity = '0'; setTimeout(() => el.remove(), 300); }, 3200);
        }

        // =====================================================================
        // 1. VIP AUTHENTICATION GATE LOGIC
        // =====================================================================
        function switchAuthTab(tab) {
            const isLogin = tab === 'login';
            document.getElementById('login-form').classList.toggle('hidden', !isLogin);
            document.getElementById('signup-form').classList.toggle('hidden', isLogin);
            document.getElementById('auth-tab-login').className = isLogin
                ? 'py-2.5 rounded-xl gold-gradient text-slate-950 font-extrabold text-xs transition'
                : 'py-2.5 rounded-xl text-slate-400 hover:text-white font-bold text-xs transition';
            document.getElementById('auth-tab-signup').className = !isLogin
                ? 'py-2.5 rounded-xl gold-gradient text-slate-950 font-extrabold text-xs transition'
                : 'py-2.5 rounded-xl text-slate-400 hover:text-white font-bold text-xs transition';
        }

        function togglePassVisibility(inputId, btn) {
            const inp = document.getElementById(inputId);
            const show = inp.type === 'password';
            inp.type = show ? 'text' : 'password';
            btn.innerHTML = show ? '<i data-lucide="eye-off" class="w-4 h-4"></i>' : '<i data-lucide="eye" class="w-4 h-4"></i>';
            lucide.createIcons();
        }

        function autoFillDemoUser() {
            switchAuthTab('login');
            document.getElementById('login-number').value = '9876543210';
            document.getElementById('login-password').value = '123456';
            showToast('Demo User credentials filled!', 'info');
        }

        function handleUserSignup(e) {
            e.preventDefault();
            const name = document.getElementById('signup-name').value.trim();
            const number = document.getElementById('signup-number').value.replace(/\D/g, '');
            const password = document.getElementById('signup-password').value.trim();

            if (number.length !== 10) {
                showToast('Enter a valid 10-digit mobile number.', 'error');
                return;
            }
            const state = loadMasterState();
            if (state.users[number]) {
                showToast('Mobile number already exists! Please Log In.', 'error');
                switchAuthTab('login');
                document.getElementById('login-number').value = number;
                return;
            }

            const bonus = Number(state.settings.welcomeBonus || 10000);
            const uid = 'CF' + Math.floor(100000 + Math.random() * 900000);
            state.users[number] = {
                uid,
                name,
                number,
                password,
                balance: bonus,
                banned: false,
                checkinDay: 1,
                claimedToday: false,
                claimedEvents: {},
                transactions: [
                    { title: 'Sign-Up Welcome Bonus', amount: bonus, type: 'credit', status: 'Completed', time: 'Just now' }
                ]
            };
            state.activeUserNumber = number;
            saveMasterState(state);
            showToast(`Welcome ${name}! ${fmtINR(bonus)} bonus credited.`, 'success');
            enterUserApp();
        }

        function handleUserLogin(e) {
            e.preventDefault();
            const number = document.getElementById('login-number').value.replace(/\D/g, '');
            const password = document.getElementById('login-password').value.trim();
            const state = loadMasterState();
            const user = state.users[number];

            if (!user) {
                showToast('Account not found! Please Sign Up first.', 'error');
                return;
            }
            if (user.banned) {
                showToast('Account is suspended by Admin.', 'error');
                return;
            }
            if (user.password !== password) {
                showToast('Incorrect User Password!', 'error');
                return;
            }

            state.activeUserNumber = number;
            saveMasterState(state);
            showToast(`Logged in as ${user.name}!`, 'success');
            enterUserApp();
        }

        function enterUserApp() {
            document.getElementById('auth-screen').classList.add('hidden');
            document.getElementById('admin-screen').classList.add('hidden');
            document.getElementById('user-app').classList.remove('hidden');
            syncAndRenderUserApp();
            initMinesBoard();
            lucide.createIcons();
        }

        function handleUserLogout() {
            const state = loadMasterState();
            state.activeUserNumber = null;
            saveMasterState(state);
            document.getElementById('user-app').classList.add('hidden');
            document.getElementById('auth-screen').classList.remove('hidden');
            showToast('Logged out successfully.', 'info');
        }

        // =====================================================================
        // 2. USER GAMING APP RENDERING & INTERACTIONS
        // =====================================================================
        let currentBannerIndex = 0;
        let currentWinGoRecordTab = 'history';

        function syncAndRenderUserApp() {
            const state = loadMasterState();
            const brand = state.settings.appName || 'CashFlow';
            document.getElementById('auth-brand-title').textContent = brand;
            document.getElementById('header-brand-title').textContent = brand;
            document.getElementById('auth-signup-bonus-label').textContent = fmtINR(state.settings.welcomeBonus || 10000);
            document.getElementById('promo-commission-display').textContent = `${state.settings.referralComm || 3.5}%`;
            document.getElementById('home-marquee-strip').textContent = state.marquee;
            document.getElementById('user-maintenance-banner').classList.toggle('hidden', !state.settings.maintenanceMode);

            // Render Active Banners
            const activeBanners = state.banners.filter(b => b.active);
            if (activeBanners.length > 0) {
                if (currentBannerIndex >= activeBanners.length) currentBannerIndex = 0;
                const b = activeBanners[currentBannerIndex];
                document.getElementById('home-banner-box').className = `relative rounded-2xl overflow-hidden bg-gradient-to-br ${b.gradient} border border-amber-500/30 p-4 shadow-xl transition-all`;
                document.getElementById('home-banner-badge').innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-ping"></span> ${b.badge}`;
                document.getElementById('home-banner-title').textContent = b.title;
                document.getElementById('home-banner-sub').textContent = b.subtitle;
                document.getElementById('home-banner-dots').innerHTML = activeBanners.map((_, i) => `
                    <button onclick="currentBannerIndex=${i}; syncAndRenderUserApp()" class="h-1.5 rounded-full transition-all ${i === currentBannerIndex ? 'w-5 bg-amber-400' : 'w-1.5 bg-white/30'}"></button>
                `).join('');
            }

            const user = state.activeUserNumber ? state.users[state.activeUserNumber] : null;
            if (!user) return;
            if (user.banned) {
                handleUserLogout();
                showToast('Your account has been suspended by Admin.', 'error');
                return;
            }

            document.getElementById('header-user-meta').textContent = `${user.name} • ${user.uid}`;
            document.getElementById('header-wallet-balance').textContent = fmtINR(user.balance);
            document.getElementById('wallet-main-balance').textContent = fmtINR(user.balance);

            // Account Tab
            document.getElementById('account-avatar-char').textContent = user.name.charAt(0).toUpperCase();
            document.getElementById('account-user-name').textContent = user.name;
            document.getElementById('account-user-number').textContent = user.number;
            document.getElementById('account-user-uid').textContent = user.uid;

            const userBets = state.betOrders.filter(o => o.userNumber === user.number);
            const userWins = userBets.filter(o => o.status === 'Won');
            document.getElementById('account-stat-bets').textContent = userBets.length;
            document.getElementById('account-stat-wins').textContent = userWins.length;
            document.getElementById('wg-my-orders-count').textContent = userBets.length;

            // Promotion Tab
            document.getElementById('promo-uid-code').textContent = user.uid;
            document.getElementById('promo-ref-link').textContent = `https://cashflow.vip/signup?ref=${user.uid}`;

            // Wallet Transaction Ledger
            document.getElementById('wallet-transactions-list').innerHTML = user.transactions.length
                ? user.transactions.map(t => `
                    <div class="px-3.5 py-2.5 flex items-center justify-between text-xs">
                        <div>
                            <div class="font-bold text-white">${t.title}</div>
                            <div class="text-[10px] text-slate-400">${t.time} • <span class="text-amber-400">${t.status}</span></div>
                        </div>
                        <div class="font-mono font-extrabold ${t.type === 'credit' ? 'text-emerald-400' : 'text-rose-400'}">
                            ${t.type === 'credit' ? '+' : '-'}${fmtINR(t.amount)}
                        </div>
                    </div>
                `).join('')
                : `<div class="p-6 text-center text-xs text-slate-500">No transactions yet.</div>`;

            // Win Go History & My Orders
            renderWinGoTables(state, userBets);

            // Activity 7-Day Check-In Grid
            renderActivityCheckIn(user);
        }

        function switchUserTab(tab) {
            document.querySelectorAll('.user-tab-view').forEach(v => v.classList.add('hidden'));
            document.getElementById(`tab-${tab}`).classList.remove('hidden');
            document.querySelectorAll('.user-bottom-btn').forEach(btn => {
                btn.className = 'user-bottom-btn flex flex-col items-center justify-center py-1 text-slate-400 hover:text-white';
            });
            document.getElementById(`bottom-nav-${tab}`).className = 'user-bottom-btn flex flex-col items-center justify-center py-1 text-amber-400 font-bold';
            syncAndRenderUserApp();
            lucide.createIcons();
        }

        function selectGameLobby(game) {
            ['wingo', 'crash', 'mines'].forEach(g => {
                document.getElementById(`lobby-game-${g}`).classList.toggle('hidden', g !== game);
                document.getElementById(`lobby-pill-${g}`).className = g === game
                    ? 'p-2.5 rounded-2xl bg-gradient-to-b from-amber-500/25 to-slate-900 border border-amber-500/50 text-left transition'
                    : 'p-2.5 rounded-2xl bg-slate-900/80 border border-white/10 text-left hover:border-white/25 transition';
            });
            if (game === 'crash') drawIdleCrashCurve();
        }

        function openAnnouncementsModal() {
            const state = loadMasterState();
            document.getElementById('announcements-modal-list').innerHTML = state.announcements.map(a => `
                <div class="bg-slate-950/90 border border-white/10 rounded-2xl p-3 space-y-1">
                    <div class="flex justify-between items-center">
                        <span class="text-xs font-extrabold text-amber-400">${a.title}</span>
                        <span class="text-[10px] text-slate-500">${a.time}</span>
                    </div>
                    <p class="text-xs text-slate-300 leading-relaxed">${a.body}</p>
                </div>
            `).join('');
            document.getElementById('announcements-modal').classList.remove('hidden');
            lucide.createIcons();
        }

        // -------------------- GAME A: WIN GO 30S ENGINE --------------------
        let wgCountdown = 30;
        let activeSlip = { category: 'Color', selection: 'Green', odds: 2, base: 10, mult: 1 };

        function describeWinGoNumber(n) {
            const size = n >= 5 ? 'Big' : 'Small';
            if (n === 0) return { colors: ['Red', 'Violet'], ball: 'ball-red-violet', dots: ['bg-rose-500', 'bg-violet-500'], size };
            if (n === 5) return { colors: ['Green', 'Violet'], ball: 'ball-green-violet', dots: ['bg-emerald-500', 'bg-violet-500'], size };
            if ([1, 3, 7, 9].includes(n)) return { colors: ['Green'], ball: 'ball-green', dots: ['bg-emerald-500'], size };
            return { colors: ['Red'], ball: 'ball-red', dots: ['bg-rose-500'], size };
        }

        function switchWinGoRecordTab(tab) {
            currentWinGoRecordTab = tab;
            document.getElementById('wg-panel-history').classList.toggle('hidden', tab !== 'history');
            document.getElementById('wg-panel-orders').classList.toggle('hidden', tab !== 'orders');
            document.getElementById('wg-rec-tab-history').className = tab === 'history'
                ? 'py-2 rounded-xl bg-amber-500 text-slate-950 font-extrabold text-xs transition'
                : 'py-2 rounded-xl text-slate-400 hover:text-white font-bold text-xs transition';
            document.getElementById('wg-rec-tab-orders').className = tab === 'orders'
                ? 'py-2 rounded-xl bg-amber-500 text-slate-950 font-extrabold text-xs transition'
                : 'py-2 rounded-xl text-slate-400 hover:text-white font-bold text-xs transition';
        }

        function renderWinGoTables(state, userBets) {
            document.getElementById('wingo-period-display').textContent = String(state.wingoPeriod);
            document.getElementById('wingo-history-tbody').innerHTML = state.wingoHistory.slice(0, 10).map(row => {
                const info = describeWinGoNumber(row.num);
                return `
                    <tr>
                        <td class="py-2 px-3 text-slate-300">${row.period}</td>
                        <td class="py-2 px-3 text-center">
                            <span class="inline-flex w-6 h-6 rounded-full ${info.ball} text-white font-black items-center justify-center text-xs">${row.num}</span>
                        </td>
                        <td class="py-2 px-3 text-center font-sans font-bold ${info.size === 'Big' ? 'text-amber-400' : 'text-sky-400'}">${info.size}</td>
                        <td class="py-2 px-3 text-right">
                            <span class="inline-flex items-center justify-end gap-1">
                                ${info.dots.map(c => `<span class="w-2.5 h-2.5 rounded-full ${c}"></span>`).join('')}
                            </span>
                        </td>
                    </tr>
                `;
            }).join('');

            document.getElementById('wg-panel-orders').innerHTML = userBets.length
                ? userBets.map(o => `
                    <div class="px-3.5 py-2.5 flex items-center justify-between text-xs">
                        <div>
                            <div class="font-bold text-white">${o.game} • <span class="text-amber-400">${o.selection}</span></div>
                            <div class="text-[10px] font-mono text-slate-400">#${o.period} • Stake: ${fmtINR(o.amount)}</div>
                        </div>
                        <div class="text-right font-mono font-extrabold ${o.status === 'Won' ? 'text-emerald-400' : o.status === 'Pending' ? 'text-amber-400' : 'text-rose-400'}">
                            ${o.status === 'Won' ? '+' + fmtINR(o.payout) : o.status === 'Pending' ? 'Pending' : '-' + fmtINR(o.amount)}
                        </div>
                    </div>
                `).join('')
                : `<div class="p-6 text-center text-xs text-slate-500">No orders placed yet.</div>`;
        }

        function openBetSlip(category, selection, odds) {
            const state = loadMasterState();
            if (state.settings.maintenanceMode) {
                showToast('Platform is currently in Maintenance Mode.', 'error');
                return;
            }
            if (wgCountdown <= 5) {
                showToast('Betting is locked during the last 5 seconds!', 'error');
                return;
            }
            activeSlip = { category, selection, odds, base: 10, mult: 1 };
            document.getElementById('betslip-header-text').textContent = `Join ${selection} (${odds}x)`;
            selectBetBase(10);
            selectBetMult(1);
            document.getElementById('betslip-drawer').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeBetSlip() {
            document.getElementById('betslip-drawer').classList.add('hidden');
        }

        function selectBetBase(val) {
            activeSlip.base = val;
            [10, 50, 100, 500, 1000].forEach(v => {
                document.getElementById(`bs-base-${v}`).className = v === val
                    ? 'bs-base-btn py-2 rounded-xl bg-amber-500 text-slate-950 font-mono font-extrabold text-xs'
                    : 'bs-base-btn py-2 rounded-xl bg-slate-800 text-white font-mono font-bold text-xs';
            });
            document.getElementById('betslip-total-display').textContent = fmtINR(activeSlip.base * activeSlip.mult);
        }

        function selectBetMult(val) {
            activeSlip.mult = val;
            [1, 2, 5, 10, 20].forEach(v => {
                document.getElementById(`bs-mult-${v}`).className = v === val
                    ? 'bs-mult-btn py-2 rounded-xl bg-amber-500 text-slate-950 font-mono font-extrabold text-xs'
                    : 'bs-mult-btn py-2 rounded-xl bg-slate-800 text-white font-mono font-bold text-xs';
            });
            document.getElementById('betslip-total-display').textContent = fmtINR(activeSlip.base * activeSlip.mult);
        }

        function placeWinGoBet() {
            const state = loadMasterState();
            const user = state.users[state.activeUserNumber];
            if (!user) return;
            const totalStake = activeSlip.base * activeSlip.mult;

            if (totalStake > user.balance) {
                showToast('Insufficient wallet balance!', 'error');
                return;
            }
            if (wgCountdown <= 5) {
                showToast('Round locked! Wait for next period.', 'error');
                closeBetSlip();
                return;
            }

            user.balance -= totalStake;
            user.transactions.unshift({
                title: `Win Go 30s Bet (${activeSlip.selection})`,
                amount: totalStake,
                type: 'debit',
                status: 'Pending',
                time: 'Just now'
            });

            state.betOrders.unshift({
                id: 'BET-' + Math.floor(1000 + Math.random() * 9000),
                period: String(state.wingoPeriod),
                userNumber: user.number,
                userName: user.name,
                game: 'Win Go 30s',
                category: activeSlip.category,
                target: activeSlip.selection,
                odds: activeSlip.odds,
                selection: `${activeSlip.selection} (${activeSlip.odds}x)`,
                amount: totalStake,
                status: 'Pending',
                payout: 0,
                time: 'Just now'
            });

            saveMasterState(state);
            syncAndRenderUserApp();
            closeBetSlip();
            showToast(`Bet Confirmed: ${fmtINR(totalStake)} on ${activeSlip.selection}!`, 'success');
        }

        function resolveWinGoPeriod() {
            const state = loadMasterState();
            let winningNum;
            if (state.settings.nextWinGoOverride !== null && state.settings.nextWinGoOverride !== undefined) {
                winningNum = Number(state.settings.nextWinGoOverride);
                state.settings.nextWinGoOverride = null;
            } else {
                winningNum = Math.floor(Math.random() * 10);
            }

            const currentPeriodStr = String(state.wingoPeriod);
            const outcome = describeWinGoNumber(winningNum);
            state.wingoHistory.unshift({ period: currentPeriodStr, num: winningNum });

            // Settle all Pending bets for this period
            state.betOrders.forEach(order => {
                if (order.period === currentPeriodStr && order.status === 'Pending') {
                    let won = false;
                    if (order.category === 'Number' && Number(order.target) === winningNum) won = true;
                    if (order.category === 'Size' && order.target === outcome.size) won = true;
                    if (order.category === 'Color' && outcome.colors.includes(order.target)) won = true;

                    let finalOdds = Number(order.odds);
                    if (order.category === 'Color' && (order.target === 'Green' || order.target === 'Red') && (winningNum === 0 || winningNum === 5)) {
                        finalOdds = 1.5;
                    }

                    const payout = won ? Math.round(order.amount * finalOdds) : 0;
                    order.status = won ? 'Won' : 'Lost';
                    order.payout = payout;

                    const u = state.users[order.userNumber];
                    if (u && won) {
                        u.balance += payout;
                        u.transactions.unshift({
                            title: `Win Go 30s Win (#${currentPeriodStr})`,
                            amount: payout,
                            type: 'credit',
                            status: 'Won',
                            time: 'Just now'
                        });
                    }
                    if (order.userNumber === state.activeUserNumber) {
                        showToast(
                            won ? `🎉 Result #${winningNum} (${outcome.colors.join('+')})! You WON ${fmtINR(payout)}!` : `Result #${winningNum} (${outcome.colors.join('+')}). Better luck next round!`,
                            won ? 'success' : 'info'
                        );
                    }
                }
            });

            state.wingoPeriod = Number(state.wingoPeriod) + 1;
            saveMasterState(state);
            syncAndRenderUserApp();
            if (!document.getElementById('admin-screen').classList.contains('hidden')) {
                refreshAdminPanel();
            }
        }

        function startWinGoEngine() {
            setInterval(() => {
                wgCountdown--;
                if (wgCountdown <= 0) {
                    resolveWinGoPeriod();
                    wgCountdown = 30;
                }
                document.getElementById('wingo-sec-tens').textContent = Math.floor(wgCountdown / 10);
                document.getElementById('wingo-sec-ones').textContent = wgCountdown % 10;

                const admClock = document.getElementById('adm-live-timer-pill');
                if (admClock) admClock.textContent = `${wgCountdown}s`;

                const lockBox = document.getElementById('wingo-lock-screen');
                if (wgCountdown <= 5) {
                    lockBox.classList.remove('hidden');
                    document.getElementById('wingo-lock-num').textContent = wgCountdown;
                    closeBetSlip();
                } else {
                    lockBox.classList.add('hidden');
                }
            }, 1000);
        }

        // -------------------- GAME B: AVIATOR / CRASH --------------------
        let crashSim = { active: false, mult: 1.0, crashAt: 2.0, stake: 0, interval: null };

        function drawIdleCrashCurve() {
            const c = document.getElementById('crash-canvas');
            if (!c) return;
            c.width = c.offsetWidth || 360;
            c.height = c.offsetHeight || 176;
            const ctx = c.getContext('2d');
            ctx.clearRect(0, 0, c.width, c.height);
            ctx.strokeStyle = 'rgba(245, 158, 11, 0.3)';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(20, c.height - 20);
            ctx.quadraticCurveTo(c.width * 0.5, c.height - 25, c.width - 25, 25);
            ctx.stroke();
        }

        function toggleCrashRound() {
            const state = loadMasterState();
            const user = state.users[state.activeUserNumber];
            if (!user) return;
            const btn = document.getElementById('crash-btn');

            if (!crashSim.active) {
                const stake = Number(document.getElementById('crash-stake-input').value);
                if (stake < 10 || stake > user.balance) {
                    showToast('Invalid stake or insufficient balance!', 'error');
                    return;
                }
                user.balance -= stake;
                user.transactions.unshift({ title: 'Aviator Flight Bet', amount: stake, type: 'debit', status: 'In Flight', time: 'Just now' });
                saveMasterState(state);
                syncAndRenderUserApp();

                crashSim.active = true;
                crashSim.mult = 1.00;
                crashSim.stake = stake;
                crashSim.crashAt = Number((1.15 + Math.random() * 4.5).toFixed(2));
                btn.textContent = `CASH OUT (${fmtINR(stake)})`;
                btn.className = 'py-2.5 rounded-xl gold-gradient text-slate-950 font-black text-xs shadow-lg transition active:scale-95';
                document.getElementById('crash-sub-text').textContent = 'Airborne! Tap Cash Out before crash!';

                const c = document.getElementById('crash-canvas');
                c.width = c.offsetWidth || 360;
                c.height = c.offsetHeight || 176;
                const ctx = c.getContext('2d');

                crashSim.interval = setInterval(() => {
                    crashSim.mult = Number((crashSim.mult + 0.04 * crashSim.mult).toFixed(2));
                    document.getElementById('crash-mult-text').textContent = crashSim.mult.toFixed(2) + 'x';
                    btn.textContent = `CASH OUT (${fmtINR(crashSim.stake * crashSim.mult)})`;

                    ctx.clearRect(0, 0, c.width, c.height);
                    const p = Math.min(1, (crashSim.mult - 1) / 4);
                    const ex = 20 + p * (c.width - 45);
                    const ey = (c.height - 20) - p * (c.height - 45);
                    ctx.strokeStyle = '#f59e0b';
                    ctx.lineWidth = 3;
                    ctx.beginPath();
                    ctx.moveTo(20, c.height - 20);
                    ctx.quadraticCurveTo(ex * 0.5, c.height - 20, ex, ey);
                    ctx.stroke();

                    if (crashSim.mult >= crashSim.crashAt) {
                        clearInterval(crashSim.interval);
                        crashSim.active = false;
                        document.getElementById('crash-mult-text').className = 'text-4xl font-mono font-black text-rose-500';
                        document.getElementById('crash-sub-text').textContent = `FLEW AWAY AT ${crashSim.crashAt.toFixed(2)}x!`;
                        btn.textContent = 'PLACE BET & FLY';
                        btn.className = 'py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-slate-950 font-black text-xs shadow-lg transition';

                        const st = loadMasterState();
                        st.betOrders.unshift({
                            id: 'BET-' + Math.floor(1000 + Math.random() * 9000),
                            period: 'Aviator',
                            userNumber: user.number,
                            userName: user.name,
                            game: 'Aviator',
                            selection: `Crashed @ ${crashSim.crashAt}x`,
                            amount: crashSim.stake,
                            status: 'Lost',
                            payout: 0,
                            time: 'Just now'
                        });
                        saveMasterState(st);
                        syncAndRenderUserApp();
                        setTimeout(() => { document.getElementById('crash-mult-text').className = 'text-4xl font-mono font-black text-white'; }, 1500);
                    }
                }, 90);
            } else {
                clearInterval(crashSim.interval);
                crashSim.active = false;
                const winAmt = Math.round(crashSim.stake * crashSim.mult);
                const st = loadMasterState();
                const u = st.users[st.activeUserNumber];
                u.balance += winAmt;
                u.transactions.unshift({ title: `Aviator Cash Out (${crashSim.mult}x)`, amount: winAmt, type: 'credit', status: 'Won', time: 'Just now' });
                st.betOrders.unshift({
                    id: 'BET-' + Math.floor(1000 + Math.random() * 9000),
                    period: 'Aviator',
                    userNumber: u.number,
                    userName: u.name,
                    game: 'Aviator',
                    selection: `Cashed @ ${crashSim.mult}x`,
                    amount: crashSim.stake,
                    status: 'Won',
                    payout: winAmt,
                    time: 'Just now'
                });
                saveMasterState(st);
                syncAndRenderUserApp();

                document.getElementById('crash-sub-text').textContent = `CASHED OUT @ ${crashSim.mult.toFixed(2)}x!`;
                btn.textContent = 'PLACE BET & FLY';
                btn.className = 'py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-slate-950 font-black text-xs shadow-lg transition';
                showToast(`🚀 Cashed out ${fmtINR(winAmt)} at ${crashSim.mult.toFixed(2)}x!`, 'success');
            }
        }

        // -------------------- GAME C: TREASURE MINES --------------------
        let minesGame = { active: false, stake: 0, bombs: new Set(), opened: new Set(), mult: 1.0 };

        function initMinesBoard() {
            const board = document.getElementById('mines-board');
            if (!board) return;
            board.innerHTML = Array.from({ length: 16 }, (_, i) => `
                <button type="button" onclick="clickMineCell(${i})" id="mine-cell-${i}" class="h-14 rounded-xl bg-slate-900 hover:bg-slate-800 border border-white/10 flex items-center justify-center text-lg font-bold transition active:scale-90">
                    <span class="w-2 h-2 rounded-full bg-white/15"></span>
                </button>
            `).join('');
        }

        function toggleMinesRound() {
            const state = loadMasterState();
            const user = state.users[state.activeUserNumber];
            if (!user) return;
            const btn = document.getElementById('mines-btn');

            if (!minesGame.active) {
                const stake = Number(document.getElementById('mines-stake-input').value);
                const bombCount = Number(document.getElementById('mines-bombs-select').value);
                if (stake < 10 || stake > user.balance) {
                    showToast('Invalid stake or insufficient balance!', 'error');
                    return;
                }
                user.balance -= stake;
                user.transactions.unshift({ title: `Treasure Mines (${bombCount} Mines)`, amount: stake, type: 'debit', status: 'Active', time: 'Just now' });
                saveMasterState(state);
                syncAndRenderUserApp();

                const bombs = new Set();
                while (bombs.size < bombCount) bombs.add(Math.floor(Math.random() * 16));
                minesGame = { active: true, stake, bombs, opened: new Set(), mult: 1.0 };
                initMinesBoard();
                document.getElementById('mines-payout-text').textContent = fmtINR(stake);
                btn.textContent = 'CASH OUT';
                btn.className = 'py-2.5 rounded-xl bg-emerald-500 text-slate-950 font-black text-xs shadow transition';
            } else {
                const winAmt = Math.round(minesGame.stake * minesGame.mult);
                minesGame.active = false;
                const st = loadMasterState();
                const u = st.users[st.activeUserNumber];
                u.balance += winAmt;
                u.transactions.unshift({ title: `Treasure Mines Cash Out (${minesGame.mult.toFixed(2)}x)`, amount: winAmt, type: 'credit', status: 'Won', time: 'Just now' });
                st.betOrders.unshift({
                    id: 'BET-' + Math.floor(1000 + Math.random() * 9000),
                    period: 'Mines 4x4',
                    userNumber: u.number,
                    userName: u.name,
                    game: 'Mines',
                    selection: `${minesGame.opened.size} Gems (${minesGame.mult.toFixed(2)}x)`,
                    amount: minesGame.stake,
                    status: 'Won',
                    payout: winAmt,
                    time: 'Just now'
                });
                saveMasterState(st);
                syncAndRenderUserApp();

                btn.textContent = 'START GAME';
                btn.className = 'py-2.5 rounded-xl gold-gradient text-slate-950 font-black text-xs shadow transition';
                showToast(`💎 Cashed out ${fmtINR(winAmt)} from Treasure Mines!`, 'success');
            }
        }

        function clickMineCell(idx) {
            if (!minesGame.active || minesGame.opened.has(idx)) return;
            const cell = document.getElementById(`mine-cell-${idx}`);
            if (minesGame.bombs.has(idx)) {
                minesGame.active = false;
                cell.className = 'h-14 rounded-xl bg-rose-600/30 border border-rose-500 flex items-center justify-center text-xl';
                cell.innerHTML = '💣';
                document.getElementById('mines-payout-text').textContent = '₹0.00';
                const btn = document.getElementById('mines-btn');
                btn.textContent = 'START GAME';
                btn.className = 'py-2.5 rounded-xl gold-gradient text-slate-950 font-black text-xs shadow transition';
                showToast('💥 Boom! You hit a hidden mine!', 'error');
            } else {
                minesGame.opened.add(idx);
                minesGame.mult = Number((minesGame.mult * (1.2 + minesGame.bombs.size * 0.06)).toFixed(2));
                cell.className = 'h-14 rounded-xl bg-emerald-500/20 border border-emerald-500/50 flex items-center justify-center text-xl';
                cell.innerHTML = '💎';
                document.getElementById('mines-payout-text').textContent = fmtINR(minesGame.stake * minesGame.mult);
            }
        }

        // -------------------- ACTIVITY & PROMOTION HELPERS --------------------
        function renderActivityCheckIn(user) {
            const rewards = [50, 100, 150, 200, 300, 400, 500];
            document.getElementById('activity-checkin-grid').innerHTML = rewards.map((amt, i) => {
                const day = i + 1;
                const claimed = day < user.checkinDay || (day === user.checkinDay && user.claimedToday);
                return `
                    <div class="rounded-xl p-2.5 text-center border ${claimed ? 'bg-emerald-500/15 border-emerald-500/40' : day === user.checkinDay ? 'bg-amber-500/20 border-amber-500' : 'bg-slate-950/80 border-white/10'}">
                        <div class="text-[10px] font-bold text-slate-400">Day ${day}</div>
                        <div class="text-xs font-mono font-extrabold text-white mt-0.5">₹${amt}</div>
                        <div class="text-[9px] mt-0.5 ${claimed ? 'text-emerald-400' : 'text-amber-400'}">${claimed ? 'Claimed' : 'Reward'}</div>
                    </div>
                `;
            }).join('');
        }

        function claimDailyAttendance() {
            const state = loadMasterState();
            const user = state.users[state.activeUserNumber];
            if (!user) return;
            if (user.claimedToday) {
                showToast('Today’s check-in reward is already claimed!', 'info');
                return;
            }
            const rewards = [50, 100, 150, 200, 300, 400, 500];
            const amt = rewards[(user.checkinDay - 1) % 7];
            user.balance += amt;
            user.claimedToday = true;
            user.transactions.unshift({ title: `Day ${user.checkinDay} Check-In Bonus`, amount: amt, type: 'credit', status: 'Completed', time: 'Just now' });
            saveMasterState(state);
            syncAndRenderUserApp();
            showToast(`Claimed ${fmtINR(amt)} Daily Check-In Reward!`, 'success');
        }

        function claimEventBonus(key, amt) {
            const state = loadMasterState();
            const user = state.users[state.activeUserNumber];
            if (!user) return;
            if (user.claimedEvents && user.claimedEvents[key]) {
                showToast('Event bonus already claimed!', 'info');
                return;
            }
            if (!user.claimedEvents) user.claimedEvents = {};
            user.claimedEvents[key] = true;
            user.balance += amt;
            user.transactions.unshift({ title: 'VIP Event Bonus Reward', amount: amt, type: 'credit', status: 'Completed', time: 'Just now' });
            saveMasterState(state);
            syncAndRenderUserApp();
            showToast(`Event Bonus ${fmtINR(amt)} added to wallet!`, 'success');
        }

        function copyToClipboard(elementId, label) {
            const txt = document.getElementById(elementId).textContent;
            const ta = document.createElement('textarea');
            ta.value = txt;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand('copy');
            ta.remove();
            showToast(`${label} copied to clipboard!`, 'success');
        }

        // -------------------- DEPOSIT & WITHDRAW (MULTI-GATEWAY + QR) --------------------
        let selectedGatewayId = null;
        let uploadedDepositProofDataUrl = SAMPLE_RECEIPT_SVG;

        function openDepositModal() {
            const state = loadMasterState();
            const activeGateways = state.gateways.filter(g => g.active);
            if (activeGateways.length > 0 && (!selectedGatewayId || !activeGateways.some(g => g.id === selectedGatewayId))) {
                selectedGatewayId = activeGateways[0].id;
            }
            renderDepositGateways(state);
            document.getElementById('deposit-modal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeDepositModal() {
            document.getElementById('deposit-modal').classList.add('hidden');
        }

        function renderDepositGateways(state) {
            const activeGateways = state.gateways.filter(g => g.active);
            const tabsEl = document.getElementById('dep-gateway-tabs');
            const cardEl = document.getElementById('dep-selected-gateway-card');

            if (!activeGateways.length) {
                tabsEl.innerHTML = '';
                cardEl.innerHTML = `<div class="text-center text-rose-400 py-4 font-bold">No active payment gateways configured by Admin.</div>`;
                return;
            }

            tabsEl.innerHTML = activeGateways.map(g => `
                <button type="button" onclick="selectedGatewayId='${g.id}'; renderDepositGateways(loadMasterState())" class="px-3 py-2 rounded-xl text-xs font-extrabold whitespace-nowrap transition ${g.id === selectedGatewayId ? 'gold-gradient text-slate-950' : 'bg-slate-900 text-slate-300 border border-white/10'}">
                    ${g.label}
                </button>
            `).join('');

            const gw = activeGateways.find(g => g.id === selectedGatewayId) || activeGateways[0];
            const isUsdt = gw.type.toLowerCase().includes('usdt');
            document.getElementById('dep-usdt-note').classList.toggle('hidden', !isUsdt);
            if (isUsdt) updateDepositConversionNote();

            cardEl.innerHTML = `
                <div class="flex items-center justify-between">
                    <span class="px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 text-[10px] font-extrabold">${gw.type}</span>
                    <span class="text-[11px] font-bold text-slate-300">${gw.label}</span>
                </div>
                ${gw.qrImage ? `
                    <div class="flex flex-col items-center py-2">
                        <img src="${gw.qrImage}" alt="Payment QR" class="w-36 h-36 rounded-2xl bg-white p-2 object-contain shadow-lg border border-amber-500/40">
                        <span class="text-[10px] text-slate-400 mt-1.5">Scan QR Code using any Payment App</span>
                    </div>
                ` : ''}
                <div class="bg-slate-900 border border-white/10 rounded-xl p-2.5 flex items-center justify-between gap-2">
                    <span id="active-gw-copy-val" class="font-mono text-xs font-bold text-emerald-300 break-all">${gw.value}</span>
                    <button type="button" onclick="copyToClipboard('active-gw-copy-val', '${gw.type}')" class="px-2.5 py-1 rounded-lg bg-amber-500/20 text-amber-300 text-[10px] font-extrabold shrink-0">Copy</button>
                </div>
                ${gw.extra ? `<div class="text-[11px] text-slate-400">${gw.extra}</div>` : ''}
            `;
        }

        function setDepositQuickAmount(val) {
            document.getElementById('dep-amount-input').value = val;
            updateDepositConversionNote();
        }

        function updateDepositConversionNote() {
            const state = loadMasterState();
            const amt = Number(document.getElementById('dep-amount-input').value || 0);
            const rate = Number(state.usdtRate || 92);
            document.getElementById('dep-usdt-note').textContent = `≈ ${(amt / rate).toFixed(2)} USDT payable (1 USDT = ₹${rate})`;
        }

        function handleDepositScreenshotUpload(input) {
            if (input.files && input.files[0]) {
                const reader = new FileReader();
                reader.onload = (ev) => {
                    uploadedDepositProofDataUrl = ev.target.result;
                    document.getElementById('dep-proof-preview-img').src = uploadedDepositProofDataUrl;
                    document.getElementById('dep-proof-preview-wrap').classList.remove('hidden');
                };
                reader.readAsDataURL(input.files[0]);
            }
        }

        function submitUserDeposit(e) {
            e.preventDefault();
            const state = loadMasterState();
            const user = state.users[state.activeUserNumber];
            if (!user) return;

            const gw = state.gateways.find(g => g.id === selectedGatewayId) || state.gateways[0];
            const amount = Number(document.getElementById('dep-amount-input').value);
            const utr = document.getElementById('dep-utr-input').value.trim();

            if (!amount || amount < 100) {
                showToast('Minimum deposit amount is ₹100.', 'error');
                return;
            }

            const depId = 'DEP-' + Math.floor(1000 + Math.random() * 9000);
            state.deposits.unshift({
                id: depId,
                userNumber: user.number,
                userName: user.name,
                gatewayLabel: gw ? gw.label : 'UPI Gateway',
                amount,
                utr,
                proofImg: uploadedDepositProofDataUrl || SAMPLE_RECEIPT_SVG,
                status: 'Pending',
                time: 'Just now'
            });

            user.transactions.unshift({
                title: `Deposit Request (${depId})`,
                amount,
                type: 'credit',
                status: 'Pending Approval',
                time: 'Just now'
            });

            saveMasterState(state);
            syncAndRenderUserApp();
            document.getElementById('dep-utr-input').value = '';
            closeDepositModal();
            showToast(`Deposit ${depId} & Proof submitted to Admin Panel!`, 'success');
        }

        function openWithdrawModal() {
            document.getElementById('withdraw-modal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeWithdrawModal() {
            document.getElementById('withdraw-modal').classList.add('hidden');
        }

        function submitUserWithdraw(e) {
            e.preventDefault();
            const state = loadMasterState();
            const user = state.users[state.activeUserNumber];
            if (!user) return;

            const method = document.getElementById('wd-method-select').value;
            const address = document.getElementById('wd-address-input').value.trim();
            const amount = Number(document.getElementById('wd-amount-input').value);

            if (amount < 100 || amount > user.balance) {
                showToast('Invalid withdrawal amount or insufficient balance!', 'error');
                return;
            }

            const wdId = 'WD-' + Math.floor(1000 + Math.random() * 9000);
            user.balance -= amount;
            user.transactions.unshift({
                title: `Withdraw Request (${wdId})`,
                amount,
                type: 'debit',
                status: 'Pending Payout',
                time: 'Just now'
            });

            state.withdraws.unshift({
                id: wdId,
                userNumber: user.number,
                userName: user.name,
                method,
                address,
                amount,
                status: 'Pending',
                time: 'Just now'
            });

            saveMasterState(state);
            syncAndRenderUserApp();
            closeWithdrawModal();
            showToast(`Withdrawal ${wdId} submitted to Admin Panel!`, 'info');
        }

        // =====================================================================
        // 3. FULL 9-MODULE ADMIN CONTROL PANEL (#admin-screen)
        // =====================================================================
        let currentAdminStaff = null;
        let adminOrdersFilter = 'all';
        let adminDepositsFilter = 'All';
        let adminWithdrawsFilter = 'All';
        let pendingNewGatewayQrDataUrl = '';

        function openAdminLoginModal() {
            document.getElementById('admin-login-modal').classList.remove('hidden');
            lucide.createIcons();
        }

        function autoFillAdminLogin() {
            document.getElementById('adm-login-user').value = 'admin';
            document.getElementById('adm-login-pass').value = 'admin123';
            showToast('Super Admin credentials filled!', 'info');
        }

        function handleAdminLogin(e) {
            e.preventDefault();
            const u = document.getElementById('adm-login-user').value.trim();
            const p = document.getElementById('adm-login-pass').value.trim();
            const state = loadMasterState();
            const found = state.admins.find(a => a.username === u && a.password === p);
            if (!found) {
                showToast('Invalid Admin Username or Password!', 'error');
                return;
            }
            currentAdminStaff = found;
            document.getElementById('admin-login-modal').classList.add('hidden');
            document.getElementById('auth-screen').classList.add('hidden');
            document.getElementById('user-app').classList.add('hidden');
            document.getElementById('admin-screen').classList.remove('hidden');

            document.getElementById('adm-sidebar-username').textContent = found.username;
            document.getElementById('adm-sidebar-role').textContent = found.role;
            document.getElementById('adm-mob-role').textContent = found.role;

            switchAdminSection('users');
            showToast(`Welcome to Admin Control Panel, ${found.username}!`, 'success');
        }

        function returnToUserApp() {
            const state = loadMasterState();
            document.getElementById('admin-screen').classList.add('hidden');
            if (state.activeUserNumber && state.users[state.activeUserNumber] && !state.users[state.activeUserNumber].banned) {
                enterUserApp();
            } else {
                document.getElementById('auth-screen').classList.remove('hidden');
                syncAndRenderUserApp();
            }
            lucide.createIcons();
        }

        function toggleAdminMobileMenu() {
            const sb = document.getElementById('admin-sidebar-drawer');
            sb.classList.toggle('hidden');
            sb.classList.toggle('flex');
        }

        function switchAdminSection(sec) {
            document.querySelectorAll('.adm-section-panel').forEach(p => p.classList.add('hidden'));
            document.getElementById(`adm-sec-${sec}`).classList.remove('hidden');

            document.querySelectorAll('.adm-sidebar-btn').forEach(b => {
                b.className = 'adm-sidebar-btn w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-slate-400 hover:bg-white/5 hover:text-white font-semibold text-xs transition';
            });
            document.getElementById(`adm-tab-${sec}`).className = 'adm-sidebar-btn w-full flex items-center justify-between px-3 py-2.5 rounded-xl bg-amber-500/15 text-amber-400 border border-amber-500/30 font-bold text-xs transition';

            if (window.innerWidth < 1024) {
                const sb = document.getElementById('admin-sidebar-drawer');
                sb.classList.add('hidden');
                sb.classList.remove('flex');
            }
            refreshAdminPanel();
            lucide.createIcons();
        }

        function refreshAdminPanel() {
            const state = loadMasterState();
            const userList = Object.values(state.users);
            const totalUserBal = userList.reduce((sum, u) => sum + Number(u.balance || 0), 0);
            const pendingDeps = state.deposits.filter(d => d.status === 'Pending');
            const pendingWds = state.withdraws.filter(w => w.status === 'Pending');

            document.getElementById('kpi-total-users').textContent = userList.length;
            document.getElementById('kpi-total-balance').textContent = fmtINR(totalUserBal);
            document.getElementById('kpi-pending-deps').textContent = pendingDeps.length;
            document.getElementById('kpi-pending-wds').textContent = pendingWds.length;
            document.getElementById('kpi-total-bets').textContent = state.betOrders.length;
            document.getElementById('adm-count-dep').textContent = pendingDeps.length;
            document.getElementById('adm-count-wd').textContent = pendingWds.length;

            renderAdminUsers();
            renderAdminOrdersAndProofs();
            renderAdminDeposits();
            renderAdminWithdraws();
            renderAdminGateways();
            renderAdminBanners();
            renderAdminAnnouncements();
            renderAdminSettings();
            renderAdminStaff();
        }

        // MODULE 1: USER DETAILS
        function renderAdminUsers() {
            const q = (document.getElementById('adm-search-users').value || '').toLowerCase();
            const users = Object.values(loadMasterState().users).filter(u =>
                u.uid.toLowerCase().includes(q) || u.name.toLowerCase().includes(q) || u.number.includes(q)
            );
            document.getElementById('adm-users-table').innerHTML = users.map(u => `
                <tr class="hover:bg-white/[0.02]">
                    <td class="py-3 px-4">
                        <div class="font-bold text-white">${u.name}</div>
                        <div class="text-[10px] font-mono text-amber-400">${u.uid}</div>
                    </td>
                    <td class="py-3 px-4 font-mono text-slate-200">+91 ${u.number}</td>
                    <td class="py-3 px-4 font-mono text-slate-300">${u.password}</td>
                    <td class="py-3 px-4 font-mono font-extrabold text-emerald-400">${fmtINR(u.balance)}</td>
                    <td class="py-3 px-4">
                        <span class="px-2 py-0.5 rounded text-[10px] font-bold ${u.banned ? 'bg-rose-500/20 text-rose-400' : 'bg-emerald-500/20 text-emerald-400'}">${u.banned ? 'Banned' : 'Active'}</span>
                    </td>
                    <td class="py-3 px-4 text-right space-x-1 whitespace-nowrap">
                        <button onclick="quickAdjustUserBalance('${u.number}', 500)" class="px-2 py-1 rounded-lg bg-emerald-500/20 text-emerald-300 font-mono font-bold text-[11px]">+₹500</button>
                        <button onclick="quickAdjustUserBalance('${u.number}', -500)" class="px-2 py-1 rounded-lg bg-amber-500/20 text-amber-300 font-mono font-bold text-[11px]">-₹500</button>
                        <button onclick="toggleBanUser('${u.number}')" class="px-2.5 py-1 rounded-lg ${u.banned ? 'bg-sky-500/20 text-sky-300' : 'bg-rose-500/20 text-rose-400'} font-bold text-[11px]">${u.banned ? 'Unban' : 'Ban'}</button>
                    </td>
                </tr>
            `).join('');
        }

        function quickAdjustUserBalance(number, delta) {
            const state = loadMasterState();
            const u = state.users[number];
            if (!u) return;
            u.balance = Math.max(0, Number(u.balance) + delta);
            u.transactions.unshift({
                title: delta > 0 ? 'Admin Balance Credit (+₹500)' : 'Admin Balance Deduction (-₹500)',
                amount: Math.abs(delta),
                type: delta > 0 ? 'credit' : 'debit',
                status: 'Completed',
                time: 'Just now'
            });
            saveMasterState(state);
            refreshAdminPanel();
            showToast(`Updated ${u.name}'s wallet to ${fmtINR(u.balance)}`, 'success');
        }

        function toggleBanUser(number) {
            const state = loadMasterState();
            const u = state.users[number];
            if (!u) return;
            u.banned = !u.banned;
            saveMasterState(state);
            refreshAdminPanel();
            showToast(`${u.name} is now ${u.banned ? 'BANNED' : 'ACTIVE'}.`, 'info');
        }

        // MODULE 2: ORDER & PROOF
        function filterAdminOrders(f) {
            adminOrdersFilter = f;
            ['all', 'proof', 'bet'].forEach(k => {
                document.getElementById(`ord-btn-${k}`).className = k === f
                    ? 'px-3 py-1.5 rounded-xl bg-amber-500 text-slate-950 font-bold text-xs'
                    : 'px-3 py-1.5 rounded-xl bg-slate-900 text-slate-300 font-bold text-xs';
            });
            renderAdminOrdersAndProofs();
        }

        function renderAdminOrdersAndProofs() {
            const state = loadMasterState();
            const rows = [];

            if (adminOrdersFilter === 'all' || adminOrdersFilter === 'proof') {
                state.deposits.forEach(d => {
                    rows.push(`
                        <tr class="hover:bg-white/[0.02]">
                            <td class="py-3 px-4 font-mono font-bold text-sky-400">${d.id}</td>
                            <td class="py-3 px-4"><div class="font-bold text-white">${d.userName}</div><div class="text-[10px] font-mono text-slate-400">${d.userNumber}</div></td>
                            <td class="py-3 px-4"><span class="px-2 py-0.5 rounded bg-sky-500/15 text-sky-300 text-[10px] font-bold">Deposit Proof</span></td>
                            <td class="py-3 px-4 font-mono text-xs text-slate-200">UTR: ${d.utr}</td>
                            <td class="py-3 px-4 font-mono font-extrabold text-emerald-400">${fmtINR(d.amount)}</td>
                            <td class="py-3 px-4">
                                <button onclick="openProofViewer('${d.utr}', '${d.id}')" class="inline-flex items-center gap-1.5 px-2 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-amber-300 text-[10px] font-bold">
                                    <img src="${d.proofImg}" class="w-5 h-5 rounded object-cover"> View Proof
                                </button>
                            </td>
                            <td class="py-3 px-4 text-right space-x-1 whitespace-nowrap">
                                ${d.status === 'Pending' ? `
                                    <button onclick="processDepositDecision('${d.id}', 'Approved')" class="px-2.5 py-1 rounded-lg bg-emerald-500 text-slate-950 font-extrabold text-[11px]">Approve</button>
                                    <button onclick="processDepositDecision('${d.id}', 'Rejected')" class="px-2.5 py-1 rounded-lg bg-rose-500/20 text-rose-400 font-bold text-[11px]">Reject</button>
                                ` : `<span class="px-2 py-0.5 rounded text-[10px] font-bold ${d.status === 'Approved' ? 'bg-emerald-500/20 text-emerald-400' : 'bg-rose-500/20 text-rose-400'}">${d.status}</span>`}
                            </td>
                        </tr>
                    `);
                });
            }

            if (adminOrdersFilter === 'all' || adminOrdersFilter === 'bet') {
                state.betOrders.forEach(b => {
                    rows.push(`
                        <tr class="hover:bg-white/[0.02]">
                            <td class="py-3 px-4 font-mono font-bold text-amber-400">${b.id}<div class="text-[10px] text-slate-500">#${b.period}</div></td>
                            <td class="py-3 px-4"><div class="font-bold text-white">${b.userName}</div><div class="text-[10px] font-mono text-slate-400">${b.userNumber}</div></td>
                            <td class="py-3 px-4"><span class="px-2 py-0.5 rounded bg-violet-500/15 text-violet-300 text-[10px] font-bold">${b.game}</span></td>
                            <td class="py-3 px-4 font-bold text-slate-200">${b.selection}</td>
                            <td class="py-3 px-4 font-mono font-bold text-white">${fmtINR(b.amount)}</td>
                            <td class="py-3 px-4 font-mono text-xs ${b.status === 'Won' ? 'text-emerald-400 font-bold' : 'text-slate-400'}">${b.status === 'Won' ? 'Payout: ' + fmtINR(b.payout) : b.time}</td>
                            <td class="py-3 px-4 text-right">
                                <span class="px-2 py-0.5 rounded text-[10px] font-bold ${b.status === 'Won' ? 'bg-emerald-500/20 text-emerald-400' : b.status === 'Pending' ? 'bg-amber-500/20 text-amber-400' : 'bg-rose-500/20 text-rose-400'}">${b.status}</span>
                            </td>
                        </tr>
                    `);
                });
            }

            document.getElementById('adm-orders-table').innerHTML = rows.join('') || `<tr><td colspan="7" class="py-8 text-center text-slate-500">No records found.</td></tr>`;
        }

        function openProofViewer(utr, id) {
            const state = loadMasterState();
            const dep = state.deposits.find(d => d.id === id);
            document.getElementById('proof-viewer-meta').textContent = `${id} • UTR: ${utr}`;
            document.getElementById('proof-viewer-img').src = (dep && dep.proofImg) ? dep.proofImg : SAMPLE_RECEIPT_SVG;
            document.getElementById('proof-viewer-modal').classList.remove('hidden');
            lucide.createIcons();
        }

        // MODULE 3: DEPOSIT
        function filterAdminDeposits(f) {
            adminDepositsFilter = f;
            ['All', 'Pending', 'Approved', 'Rejected'].forEach(k => {
                document.getElementById(`dep-btn-${k}`).className = k === f
                    ? 'px-3 py-1.5 rounded-xl bg-amber-500 text-slate-950 font-bold text-xs'
                    : 'px-3 py-1.5 rounded-xl bg-slate-900 text-slate-300 font-bold text-xs';
            });
            renderAdminDeposits();
        }

        function renderAdminDeposits() {
            const list = loadMasterState().deposits.filter(d => adminDepositsFilter === 'All' || d.status === adminDepositsFilter);
            document.getElementById('adm-deposits-table').innerHTML = list.length
                ? list.map(d => `
                    <tr class="hover:bg-white/[0.02]">
                        <td class="py-3 px-4 font-mono font-bold text-amber-400">${d.id}</td>
                        <td class="py-3 px-4"><div class="font-bold text-white">${d.userName}</div><div class="text-[10px] font-mono text-slate-400">+91 ${d.userNumber}</div></td>
                        <td class="py-3 px-4"><span class="px-2 py-0.5 rounded bg-slate-800 text-[10px] font-bold">${d.gatewayLabel}</span></td>
                        <td class="py-3 px-4 font-mono font-extrabold text-emerald-400">${fmtINR(d.amount)}</td>
                        <td class="py-3 px-4">
                            <div class="font-mono text-xs text-white">${d.utr}</div>
                            <button onclick="openProofViewer('${d.utr}', '${d.id}')" class="text-[10px] text-sky-400 underline mt-0.5">View Screenshot</button>
                        </td>
                        <td class="py-3 px-4">
                            <span class="px-2 py-0.5 rounded text-[10px] font-bold ${d.status === 'Approved' ? 'bg-emerald-500/20 text-emerald-400' : d.status === 'Rejected' ? 'bg-rose-500/20 text-rose-400' : 'bg-amber-500/20 text-amber-400'}">${d.status}</span>
                        </td>
                        <td class="py-3 px-4 text-right space-x-1 whitespace-nowrap">
                            ${d.status === 'Pending' ? `
                                <button onclick="processDepositDecision('${d.id}', 'Approved')" class="px-2.5 py-1 rounded-lg bg-emerald-500 text-slate-950 font-extrabold text-[11px]">Approve & Credit</button>
                                <button onclick="processDepositDecision('${d.id}', 'Rejected')" class="px-2.5 py-1 rounded-lg bg-rose-500/20 text-rose-400 font-bold text-[11px]">Reject</button>
                            ` : `<span class="text-[11px] text-slate-500">${d.time}</span>`}
                        </td>
                    </tr>
                `).join('')
                : `<tr><td colspan="7" class="py-8 text-center text-slate-500">No deposits found.</td></tr>`;
        }

        function processDepositDecision(depId, status) {
            const state = loadMasterState();
            const dep = state.deposits.find(d => d.id === depId);
            if (!dep || dep.status !== 'Pending') return;
            dep.status = status;

            const u = state.users[dep.userNumber];
            if (u) {
                if (status === 'Approved') {
                    u.balance = Number(u.balance) + Number(dep.amount);
                    u.transactions.unshift({ title: `Deposit Approved (${dep.id})`, amount: dep.amount, type: 'credit', status: 'Approved', time: 'Just now' });
                } else {
                    u.transactions.unshift({ title: `Deposit Rejected (${dep.id})`, amount: dep.amount, type: 'debit', status: 'Rejected', time: 'Just now' });
                }
            }
            saveMasterState(state);
            refreshAdminPanel();
            showToast(`Deposit ${depId} ${status}!`, status === 'Approved' ? 'success' : 'error');
        }

        // MODULE 4: WITHDRAW
        function filterAdminWithdraws(f) {
            adminWithdrawsFilter = f;
            ['All', 'Pending', 'Paid', 'Rejected'].forEach(k => {
                document.getElementById(`wd-btn-${k}`).className = k === f
                    ? 'px-3 py-1.5 rounded-xl bg-amber-500 text-slate-950 font-bold text-xs'
                    : 'px-3 py-1.5 rounded-xl bg-slate-900 text-slate-300 font-bold text-xs';
            });
            renderAdminWithdraws();
        }

        function renderAdminWithdraws() {
            const list = loadMasterState().withdraws.filter(w => adminWithdrawsFilter === 'All' || w.status === adminWithdrawsFilter);
            document.getElementById('adm-withdraws-table').innerHTML = list.length
                ? list.map(w => `
                    <tr class="hover:bg-white/[0.02]">
                        <td class="py-3 px-4 font-mono font-bold text-amber-400">${w.id}</td>
                        <td class="py-3 px-4"><div class="font-bold text-white">${w.userName}</div><div class="text-[10px] font-mono text-slate-400">+91 ${w.userNumber}</div></td>
                        <td class="py-3 px-4 font-mono text-xs text-slate-200"><span class="text-amber-400 font-bold">[${w.method}]</span> ${w.address}</td>
                        <td class="py-3 px-4 font-mono font-extrabold text-white">${fmtINR(w.amount)}</td>
                        <td class="py-3 px-4">
                            <span class="px-2 py-0.5 rounded text-[10px] font-bold ${w.status === 'Paid' ? 'bg-emerald-500/20 text-emerald-400' : w.status === 'Rejected' ? 'bg-rose-500/20 text-rose-400' : 'bg-amber-500/20 text-amber-400'}">${w.status}</span>
                        </td>
                        <td class="py-3 px-4 text-right space-x-1 whitespace-nowrap">
                            ${w.status === 'Pending' ? `
                                <button onclick="processWithdrawDecision('${w.id}', 'Paid')" class="px-2.5 py-1 rounded-lg bg-emerald-500 text-slate-950 font-extrabold text-[11px]">Mark Paid</button>
                                <button onclick="processWithdrawDecision('${w.id}', 'Rejected')" class="px-2.5 py-1 rounded-lg bg-rose-500/20 text-rose-400 font-bold text-[11px]">Reject & Refund</button>
                            ` : `<span class="text-[11px] text-slate-500">${w.time}</span>`}
                        </td>
                    </tr>
                `).join('')
                : `<tr><td colspan="6" class="py-8 text-center text-slate-500">No withdrawals found.</td></tr>`;
        }

        function processWithdrawDecision(wdId, status) {
            const state = loadMasterState();
            const wd = state.withdraws.find(w => w.id === wdId);
            if (!wd || wd.status !== 'Pending') return;
            wd.status = status;

            const u = state.users[wd.userNumber];
            if (u) {
                if (status === 'Rejected') {
                    u.balance = Number(u.balance) + Number(wd.amount);
                    u.transactions.unshift({ title: `Withdraw Refunded (${wd.id})`, amount: wd.amount, type: 'credit', status: 'Refunded', time: 'Just now' });
                } else {
                    u.transactions.unshift({ title: `Withdraw Paid (${wd.id})`, amount: wd.amount, type: 'debit', status: 'Paid', time: 'Just now' });
                }
            }
            saveMasterState(state);
            refreshAdminPanel();
            showToast(`Withdrawal ${wdId} marked ${status}!`, status === 'Paid' ? 'success' : 'info');
        }

        // MODULE 5: MULTI-PAYMENT GATEWAY & CUSTOM QR CODE MANAGER
        function previewNewGatewayQr(input) {
            if (input.files && input.files[0]) {
                const reader = new FileReader();
                reader.onload = (ev) => {
                    pendingNewGatewayQrDataUrl = ev.target.result;
                    document.getElementById('gw-qr-preview-img').src = pendingNewGatewayQrDataUrl;
                    document.getElementById('gw-qr-preview-box').classList.remove('hidden');
                };
                reader.readAsDataURL(input.files[0]);
            }
        }

        function addPaymentGatewayMethod(e) {
            e.preventDefault();
            const state = loadMasterState();
            const type = document.getElementById('gw-new-type').value;
            const label = document.getElementById('gw-new-label').value.trim();
            const value = document.getElementById('gw-new-value').value.trim();
            const extra = document.getElementById('gw-new-extra').value.trim();

            state.gateways.unshift({
                id: 'GW-' + Math.floor(100 + Math.random() * 900),
                type,
                label,
                value,
                extra,
                qrImage: pendingNewGatewayQrDataUrl,
                active: true
            });
            saveMasterState(state);

            // Reset form
            document.getElementById('gw-new-label').value = '';
            document.getElementById('gw-new-value').value = '';
            document.getElementById('gw-new-extra').value = '';
            document.getElementById('gw-new-qr-file').value = '';
            pendingNewGatewayQrDataUrl = '';
            document.getElementById('gw-qr-preview-box').classList.add('hidden');

            refreshAdminPanel();
            showToast(`Payment method "${label}" added & synced to User Deposit!`, 'success');
        }

        function saveGlobalUsdtRate() {
            const rate = Number(document.getElementById('adm-usdt-rate-input').value);
            if (!rate || rate <= 0) return;
            const state = loadMasterState();
            state.usdtRate = rate;
            saveMasterState(state);
            showToast(`Global USDT Rate saved: 1 USDT = ₹${rate}`, 'success');
        }

        function renderAdminGateways() {
            const state = loadMasterState();
            document.getElementById('adm-usdt-rate-input').value = state.usdtRate || 92;
            document.getElementById('adm-gateways-list').innerHTML = state.gateways.map(g => `
                <div class="glass-panel rounded-2xl p-3.5 border ${g.active ? 'border-amber-500/35' : 'border-white/10 opacity-60'} flex flex-col justify-between gap-2.5">
                    <div class="flex items-start justify-between gap-2">
                        <div>
                            <span class="px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 text-[10px] font-extrabold">${g.type}</span>
                            <h4 class="text-sm font-extrabold text-white mt-1">${g.label}</h4>
                        </div>
                        ${g.qrImage ? `<img src="${g.qrImage}" alt="QR" class="w-12 h-12 rounded-lg bg-white p-1 object-contain shrink-0">` : ''}
                    </div>
                    <div class="bg-slate-950/90 border border-white/10 rounded-xl p-2 font-mono text-[11px] text-emerald-300 break-all">${g.value}</div>
                    ${g.extra ? `<div class="text-[10px] text-slate-400">${g.extra}</div>` : ''}
                    <div class="flex items-center justify-between pt-2 border-t border-white/10">
                        <button onclick="toggleGatewayActive('${g.id}')" class="px-2.5 py-1 rounded-lg text-[10px] font-extrabold ${g.active ? 'bg-emerald-500/20 text-emerald-400' : 'bg-slate-800 text-slate-400'}">
                            ${g.active ? '● Active (Shown in User App)' : '○ Inactive'}
                        </button>
                        <button onclick="deleteGatewayMethod('${g.id}')" class="px-2.5 py-1 rounded-lg bg-rose-500/20 text-rose-400 text-[10px] font-bold">Delete</button>
                    </div>
                </div>
            `).join('');
        }

        function toggleGatewayActive(id) {
            const state = loadMasterState();
            const g = state.gateways.find(x => x.id === id);
            if (g) g.active = !g.active;
            saveMasterState(state);
            refreshAdminPanel();
        }

        function deleteGatewayMethod(id) {
            const state = loadMasterState();
            state.gateways = state.gateways.filter(x => x.id !== id);
            saveMasterState(state);
            refreshAdminPanel();
            showToast('Payment method deleted.', 'info');
        }

        // MODULE 6: BANNER
        function renderAdminBanners() {
            const banners = loadMasterState().banners;
            document.getElementById('adm-banners-grid').innerHTML = banners.map(b => `
                <div class="glass-panel rounded-2xl p-4 border ${b.active ? 'border-amber-500/35' : 'border-white/10 opacity-60'} space-y-2">
                    <div class="flex items-center justify-between">
                        <span class="px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 text-[10px] font-extrabold">${b.badge}</span>
                        <div class="space-x-1">
                            <button onclick="toggleBannerActive('${b.id}')" class="px-2 py-0.5 rounded text-[10px] font-bold ${b.active ? 'bg-emerald-500/20 text-emerald-400' : 'bg-slate-800 text-slate-400'}">${b.active ? 'Active' : 'Hidden'}</button>
                            <button onclick="deleteBanner('${b.id}')" class="px-2 py-0.5 rounded bg-rose-500/20 text-rose-400 text-[10px] font-bold">Delete</button>
                        </div>
                    </div>
                    <h4 class="text-sm font-extrabold text-white">${b.title}</h4>
                    <p class="text-xs text-slate-400">${b.subtitle}</p>
                </div>
            `).join('');
        }

        function createNewBanner(e) {
            e.preventDefault();
            const state = loadMasterState();
            state.banners.unshift({
                id: 'BN-' + Math.floor(100 + Math.random() * 900),
                badge: document.getElementById('bn-badge').value.trim(),
                title: document.getElementById('bn-title').value.trim(),
                subtitle: document.getElementById('bn-sub').value.trim(),
                gradient: document.getElementById('bn-gradient').value,
                active: true
            });
            saveMasterState(state);
            document.getElementById('add-banner-modal').classList.add('hidden');
            refreshAdminPanel();
            showToast('New Home banner added!', 'success');
        }

        function toggleBannerActive(id) {
            const state = loadMasterState();
            const b = state.banners.find(x => x.id === id);
            if (b) b.active = !b.active;
            saveMasterState(state);
            refreshAdminPanel();
        }

        function deleteBanner(id) {
            const state = loadMasterState();
            state.banners = state.banners.filter(x => x.id !== id);
            saveMasterState(state);
            refreshAdminPanel();
            showToast('Banner deleted.', 'info');
        }

        // MODULE 7: ANNOUNCEMENT
        function renderAdminAnnouncements() {
            const state = loadMasterState();
            document.getElementById('adm-marquee-editor').value = state.marquee;
            document.getElementById('adm-notices-list').innerHTML = state.announcements.map(a => `
                <div class="bg-slate-950/90 border border-white/10 rounded-xl p-3 flex items-center justify-between">
                    <div>
                        <div class="text-xs font-extrabold text-amber-400">${a.title} <span class="text-[10px] text-slate-500 font-normal">• ${a.time}</span></div>
                        <div class="text-xs text-slate-300 mt-0.5">${a.body}</div>
                    </div>
                    <button onclick="deleteSystemNotice('${a.id}')" class="px-2.5 py-1 rounded-lg bg-rose-500/20 text-rose-400 text-[11px] font-bold">Delete</button>
                </div>
            `).join('');
        }

        function updateLiveMarquee() {
            const state = loadMasterState();
            state.marquee = document.getElementById('adm-marquee-editor').value.trim();
            saveMasterState(state);
            showToast('Live Home Marquee updated!', 'success');
        }

        function publishSystemNotice(e) {
            e.preventDefault();
            const state = loadMasterState();
            state.announcements.unshift({
                id: 'AN-' + Math.floor(100 + Math.random() * 900),
                title: document.getElementById('adm-notice-title').value.trim(),
                body: document.getElementById('adm-notice-body').value.trim(),
                time: 'Just now'
            });
            saveMasterState(state);
            document.getElementById('adm-notice-title').value = '';
            document.getElementById('adm-notice-body').value = '';
            refreshAdminPanel();
            showToast('System notice published!', 'success');
        }

        function deleteSystemNotice(id) {
            const state = loadMasterState();
            state.announcements = state.announcements.filter(a => a.id !== id);
            saveMasterState(state);
            refreshAdminPanel();
        }

        // MODULE 8: SETTING & WIN GO 30S OVERRIDE
        function renderAdminSettings() {
            const s = loadMasterState().settings;
            document.getElementById('set-app-name').value = s.appName;
            document.getElementById('set-signup-bonus').value = s.welcomeBonus;
            document.getElementById('set-ref-comm').value = s.referralComm;
            document.getElementById('set-maint-checkbox').checked = s.maintenanceMode;
            document.getElementById('adm-override-label').textContent = (s.nextWinGoOverride !== null && s.nextWinGoOverride !== undefined)
                ? `FORCED NEXT: #${s.nextWinGoOverride}`
                : 'AUTO RANDOM';
        }

        function saveAppSettings(e) {
            e.preventDefault();
            const state = loadMasterState();
            state.settings.appName = document.getElementById('set-app-name').value.trim() || 'CashFlow';
            state.settings.welcomeBonus = Number(document.getElementById('set-signup-bonus').value) || 10000;
            state.settings.referralComm = Number(document.getElementById('set-ref-comm').value) || 3.5;
            state.settings.maintenanceMode = document.getElementById('set-maint-checkbox').checked;
            saveMasterState(state);
            showToast('App settings saved & synced!', 'success');
        }

        function forceNextWinGoNumber(num) {
            const state = loadMasterState();
            state.settings.nextWinGoOverride = num;
            saveMasterState(state);
            renderAdminSettings();
            showToast(num !== null ? `Next Win Go 30s period forced to #${num}!` : 'Win Go reset to Auto Random.', 'info');
        }

        // MODULE 9: ADMINS AND ROLE
        const ROLE_DESCRIPTIONS = {
            'Super Admin': 'Full Control • All 9 Modules & Staff Management',
            'Finance Manager': 'Deposit, Withdraw, Proofs & Payment Gateways',
            'Support Agent': 'User Details, Balances & Announcements',
            'Game Operator': 'Banners, Announcements & Win Go Result Override'
        };

        function renderAdminStaff() {
            const staff = loadMasterState().admins;
            document.getElementById('adm-staff-table').innerHTML = staff.map(s => `
                <tr class="hover:bg-white/[0.02]">
                    <td class="py-3 px-4 font-mono font-bold text-white">${s.username}</td>
                    <td class="py-3 px-4 font-mono text-amber-300">${s.password}</td>
                    <td class="py-3 px-4"><span class="px-2 py-0.5 rounded bg-violet-500/20 text-violet-300 font-bold text-[10px]">${s.role}</span></td>
                    <td class="py-3 px-4 text-[11px] text-slate-400">${ROLE_DESCRIPTIONS[s.role] || 'Staff Access'}</td>
                    <td class="py-3 px-4 text-right">
                        ${s.username !== 'admin'
                            ? `<button onclick="deleteAdminStaff('${s.username}')" class="px-2.5 py-1 rounded-lg bg-rose-500/20 text-rose-400 font-bold text-[11px]">Delete</button>`
                            : `<span class="text-[11px] text-slate-500">Root Super Admin</span>`}
                    </td>
                </tr>
            `).join('');
        }

        function createNewAdminStaff(e) {
            e.preventDefault();
            const state = loadMasterState();
            const username = document.getElementById('adm-new-user').value.trim();
            if (state.admins.some(a => a.username === username)) {
                showToast('Username already exists!', 'error');
                return;
            }
            state.admins.push({
                username,
                password: document.getElementById('adm-new-pass').value.trim(),
                role: document.getElementById('adm-new-role').value
            });
            saveMasterState(state);
            document.getElementById('add-admin-modal').classList.add('hidden');
            refreshAdminPanel();
            showToast(`Admin staff "${username}" created!`, 'success');
        }

        function deleteAdminStaff(username) {
            const state = loadMasterState();
            state.admins = state.admins.filter(a => a.username !== username);
            saveMasterState(state);
            refreshAdminPanel();
            showToast('Admin staff removed.', 'info');
        }

        // =====================================================================
        // APPLICATION BOOTSTRAP
        // =====================================================================
        window.onload = () => {
            const state = loadMasterState();
            syncAndRenderUserApp();
            startWinGoEngine();

            // Auto-cycle banners every 5 seconds
            setInterval(() => {
                const activeBanners = loadMasterState().banners.filter(b => b.active);
                if (activeBanners.length > 1) {
                    currentBannerIndex = (currentBannerIndex + 1) % activeBanners.length;
                    syncAndRenderUserApp();
                }
            }, 5000);

            if (state.activeUserNumber && state.users[state.activeUserNumber] && !state.users[state.activeUserNumber].banned) {
                enterUserApp();
            } else {
                document.getElementById('auth-screen').classList.remove('hidden');
            }
            lucide.createIcons();
        };
    </script>
</body>
</html>
