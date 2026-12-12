<!DOCTYPE html>
<html lang="zh-Hant-HK" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#0B0D11">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>Thomas Wong (@1024.thomas_) | 私人健身教練 1對1 體態評估與預約</title>
    <!-- 動態 PWA Manifest，支援加到手機主畫面 -->
    <link rel="manifest" id="pwa-manifest">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Noto Sans TC -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800;900&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'Noto Sans TC', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            bg: '#0B0D11',
                            card: '#14171F',
                            cardHover: '#1B202C',
                            border: '#252A38',
                            lime: '#C8F904',
                            limeHover: '#B6E400',
                        }
                    },
                    animation: {
                        'fade-in': 'fadeIn 0.25s ease-out forwards',
                        'slide-up': 'slideUp 0.32s cubic-bezier(0.16, 1, 0.3, 1) forwards',
                    },
                    keyframes: {
                        fadeIn: {
                            '0%': { opacity: '0' },
                            '100%': { opacity: '1' },
                        },
                        slideUp: {
                            '0%': { opacity: '0', transform: 'translateY(12px)' },
                            '100%': { opacity: '1', transform: 'translateY(0)' },
                        }
                    }
                }
            }
        };
    </script>

    <style>
        body {
            background-color: #0B0D11;
            color: #F8FAFC;
            -webkit-tap-highlight-color: transparent;
            overflow-x: hidden;
        }
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #0B0D11;
        }
        ::-webkit-scrollbar-thumb {
            background: #252A38;
            border-radius: 9999px;
        }
        .goal-chip.selected {
            border-color: #C8F904;
            background: linear-gradient(145deg, rgba(200, 249, 4, 0.16) 0%, rgba(20, 23, 31, 0.98) 100%);
            box-shadow: 0 0 0 1px #C8F904, 0 8px 24px -10px rgba(200, 249, 4, 0.45);
        }
        .goal-chip.selected .chip-check {
            color: #C8F904;
            transform: scale(1.08);
        }
        .exp-chip.selected {
            background-color: #C8F904;
            border-color: #C8F904;
            color: #0B0D11;
            font-weight: 800;
            box-shadow: 0 4px 14px rgba(200, 249, 4, 0.3);
        }
    </style>
</head>
<body class="min-h-screen antialiased selection:bg-brand-lime selection:text-slate-950 pb-20">

    <!-- 頂部通知提示框（取代 alert/confirm） -->
    <div id="toast" class="fixed top-5 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 transition-all duration-300 -translate-y-2 w-[92%] max-w-sm">
        <div class="bg-[#1C212D] border border-brand-lime/50 text-white px-4 py-3 rounded-2xl shadow-2xl flex items-center justify-center gap-2.5 text-xs sm:text-sm font-semibold backdrop-blur-md">
            <i id="toast-icon" class="fa-solid fa-circle-check text-brand-lime text-base shrink-0"></i>
            <span id="toast-msg">操作已完成</span>
        </div>
    </div>

    <!-- 主容器 -->
    <div class="max-w-md mx-auto px-4 pt-4 sm:pt-7">

        <!-- 頂部導覽列：左上角圓形教練相片徽章 + 右上角後台與設定 -->
        <div class="flex items-center justify-between gap-2 mb-4">
            <div class="flex items-center gap-2.5 min-w-0">
                <!-- 左上角圓形教練相片徽章（點擊可直接上載更換相片） -->
                <button type="button" onclick="openSettingsModal(true)" title="點擊更換教練相片" class="relative group w-12 h-12 rounded-full p-0.5 bg-gradient-to-tr from-brand-lime via-lime-300 to-emerald-400 shadow-[0_0_18px_rgba(200,249,4,0.35)] shrink-0 transition active:scale-95">
                    <div class="w-full h-full rounded-full overflow-hidden bg-[#14171F] flex items-center justify-center relative">
                        <img id="top-coach-photo" src="GEM_PHOTO_CDA634B1-CD9E-44BB-95BD-89D5017E8115_L0_001_373A0708-6F5F-40F7-852D-A45A2A3D6221_IMG_0271.png" alt="Thomas Wong" class="w-full h-full object-cover object-[52%_38%] scale-125">
                        <span id="top-coach-monogram" class="hidden text-xs font-black tracking-tight text-brand-lime">TW</span>
                        <div class="absolute inset-0 bg-black/55 opacity-0 group-hover:opacity-100 transition flex items-center justify-center">
                            <i class="fa-solid fa-camera text-white text-xs"></i>
                        </div>
                    </div>
                    <span class="absolute -bottom-0.5 -right-0.5 w-4 h-4 rounded-full bg-brand-lime border-2 border-[#0B0D11] flex items-center justify-center shadow">
                        <i class="fa-solid fa-camera text-[8px] text-slate-950"></i>
                    </span>
                </button>

                <div class="min-w-0">
                    <div id="top-coach-name" class="text-sm font-black text-white truncate">Thomas Wong</div>
                    <div class="flex items-center gap-1.5 mt-0.5">
                        <span class="inline-block w-2 h-2 rounded-full bg-brand-lime animate-pulse shrink-0"></span>
                        <span class="text-[11px] font-bold tracking-wide text-slate-400 truncate">1對1 體態評估 · 開放預約中</span>
                    </div>
                </div>
            </div>

            <div class="flex items-center gap-1.5 shrink-0">
                <button id="toggle-admin-btn" type="button" onclick="toggleAdminView()" class="bg-brand-card hover:bg-brand-cardHover border border-brand-border text-slate-200 px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 transition active:scale-95">
                    <i class="fa-solid fa-inbox text-brand-lime"></i>
                    <span id="admin-btn-text">教練後台</span>
                    <span id="lead-badge" class="bg-brand-lime text-slate-950 text-[10px] font-black px-1.5 py-0.5 rounded-full">0</span>
                </button>
                <button type="button" onclick="openSettingsModal(false)" aria-label="教練設定" class="bg-brand-card hover:bg-brand-cardHover border border-brand-border text-slate-300 w-9 h-9 rounded-xl flex items-center justify-center transition active:scale-95">
                    <i class="fa-solid fa-gear text-sm"></i>
                </button>
            </div>
        </div>

        <!-- ===================================================== -->
        <!-- 視圖 1：潛在客戶前台                                   -->
        <!-- ===================================================== -->
        <div id="client-front-view">

            <!-- 教練個人品牌卡片 + 直接私訊快捷按鈕 -->
            <header class="bg-brand-card border border-brand-border rounded-3xl p-5 mb-4 shadow-2xl relative overflow-hidden">
                <div class="absolute -right-12 -top-12 w-40 h-40 bg-brand-lime/15 rounded-full blur-3xl pointer-events-none"></div>

                <div class="flex items-center gap-4 relative z-10">
                    <div class="relative shrink-0 cursor-pointer" onclick="openSettingsModal(true)" title="點擊更換相片">
                        <div class="w-16 h-16 sm:w-20 sm:h-20 rounded-2xl bg-gradient-to-br from-[#232936] to-[#12151C] border-2 border-brand-lime flex items-center justify-center shadow-lg shadow-brand-lime/15 overflow-hidden">
                            <img id="hero-coach-photo" src="GEM_PHOTO_CDA634B1-CD9E-44BB-95BD-89D5017E8115_L0_001_373A0708-6F5F-40F7-852D-A45A2A3D6221_IMG_0271.png" alt="Thomas Wong" class="w-full h-full object-cover object-[52%_38%] scale-115">
                            <span id="display-avatar-text" class="hidden text-xl sm:text-2xl font-black tracking-tight text-brand-lime">TW</span>
                        </div>
                    </div>

                    <div class="flex-1 min-w-0">
                        <div class="flex items-center gap-1.5">
                            <h1 id="display-name" class="text-lg sm:text-xl font-black text-white truncate">Thomas Wong</h1>
                            <i class="fa-solid fa-circle-check text-brand-lime text-sm shrink-0"></i>
                        </div>
                        <p id="display-title" class="text-xs sm:text-sm text-brand-lime font-bold mt-0.5 leading-snug">私人健身教練 | 增肌減脂與體態重塑</p>
                        <p id="display-bio" class="text-[11px] text-slate-400 mt-1 line-clamp-2">科學化訓練 · 無硬銷承諾 · 15 秒留低資料或直接私訊我傾傾</p>
                    </div>
                </div>

                <!-- 專業方向標籤 -->
                <div id="display-tags" class="flex flex-wrap gap-1.5 mt-4 pt-3.5 border-t border-brand-border/80">
                    <span class="bg-[#1B202C] text-slate-200 text-[11px] font-medium px-2.5 py-1 rounded-lg border border-slate-700/60">💪 增肌塑形</span>
                    <span class="bg-[#1B202C] text-slate-200 text-[11px] font-medium px-2.5 py-1 rounded-lg border border-slate-700/60">🔥 減脂降體脂</span>
                    <span class="bg-[#1B202C] text-slate-200 text-[11px] font-medium px-2.5 py-1 rounded-lg border border-slate-700/60">🦴 動作控制與肩頸改善</span>
                </div>

                <!-- 直接私訊快捷按鈕（WhatsApp & IG DM） -->
                <div class="mt-4 pt-3.5 border-t border-brand-border/80">
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-[11px] font-bold text-slate-300 flex items-center gap-1.5">
                            <i class="fa-solid fa-comments text-brand-lime"></i>
                            <span>直接私訊聯絡 Thomas：</span>
                        </span>
                        <span id="header-ig-badge" class="text-[11px] font-bold text-brand-lime">@1024.thomas_</span>
                    </div>
                    <div class="grid grid-cols-2 gap-2.5">
                        <a id="hero-wa-btn" href="#" target="_blank" rel="noopener noreferrer" class="py-3 px-3 bg-[#25D366] hover:bg-[#20BD5A] text-slate-950 font-black rounded-2xl text-xs flex items-center justify-center gap-1.5 shadow-lg shadow-emerald-500/20 transition active:scale-95">
                            <i class="fa-brands fa-whatsapp text-base"></i>
                            <span>直接 WhatsApp</span>
                        </a>
                        <button type="button" onclick="openDirectIG()" class="py-3 px-3 bg-gradient-to-r from-purple-600 via-pink-600 to-orange-500 hover:opacity-95 text-white font-extrabold rounded-2xl text-xs flex items-center justify-center gap-1.5 shadow-lg shadow-pink-500/20 transition active:scale-95">
                            <i class="fa-brands fa-instagram text-base"></i>
                            <span>IG DM 私訊</span>
                        </button>
                    </div>
                </div>
            </header>

            <!-- 功能分頁切換：15秒留資料 vs TDEE 計算機 -->
            <div class="grid grid-cols-2 gap-2 bg-brand-card p-1.5 rounded-2xl border border-brand-border mb-4">
                <button id="tab-form-btn" type="button" onclick="switchMainTab('form')" class="py-2.5 px-3 rounded-xl text-xs sm:text-sm font-black transition flex items-center justify-center gap-1.5 bg-brand-lime text-slate-950 shadow">
                    <i class="fa-solid fa-bolt"></i>
                    <span>15秒快速留資料</span>
                </button>
                <button id="tab-tdee-btn" type="button" onclick="switchMainTab('tdee')" class="py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-1.5 text-slate-400 hover:text-white">
                    <i class="fa-solid fa-calculator"></i>
                    <span>TDEE & 蛋白質計算</span>
                </button>
            </div>

            <!-- ===================================================== -->
            <!-- 區塊 A：15秒兩步潛在客戶評估表單（不設上堂地點欄位）      -->
            <!-- ===================================================== -->
            <main id="section-form" class="bg-brand-card border border-brand-border rounded-3xl p-5 sm:p-6 shadow-2xl">
                <!-- 進度指示 -->
                <div id="wizard-progress-header" class="mb-5">
                    <div class="flex items-center justify-between text-xs font-bold mb-2">
                        <span id="step-label" class="text-brand-lime">步驟 1 / 2：訓練目標與經驗</span>
                        <span id="step-percent" class="text-slate-400">50%</span>
                    </div>
                    <div class="w-full h-2 bg-[#0B0D11] rounded-full overflow-hidden">
                        <div id="progress-bar" class="h-full bg-gradient-to-r from-brand-lime to-emerald-400 rounded-full transition-all duration-300" style="width: 50%"></div>
                    </div>
                </div>

                <!-- STEP 1: 多選訓練目標 + 單選目前訓練經驗 -->
                <div id="step-1" class="animate-fade-in">
                    <h2 class="text-base sm:text-lg font-black text-white mb-1">1. 選擇訓練目標（可複選）</h2>
                    <p class="text-xs text-slate-400 mb-3">揀選你現階段最想重點改善嘅方向</p>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 mb-5">
                        <button type="button" onclick="toggleGoal(this, '增肌塑形')" class="goal-chip text-left p-3 rounded-2xl border border-brand-border bg-[#0F1218] hover:bg-brand-cardHover transition flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <span class="text-base shrink-0">💪</span>
                                <span class="font-bold text-white text-xs sm:text-sm truncate">增肌塑形</span>
                            </div>
                            <i class="fa-solid fa-circle-check text-slate-700 chip-check text-base transition shrink-0"></i>
                        </button>

                        <button type="button" onclick="toggleGoal(this, '減脂降體脂')" class="goal-chip text-left p-3 rounded-2xl border border-brand-border bg-[#0F1218] hover:bg-brand-cardHover transition flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <span class="text-base shrink-0">🔥</span>
                                <span class="font-bold text-white text-xs sm:text-sm truncate">減脂降體脂</span>
                            </div>
                            <i class="fa-solid fa-circle-check text-slate-700 chip-check text-base transition shrink-0"></i>
                        </button>

                        <button type="button" onclick="toggleGoal(this, '體態線條調整')" class="goal-chip text-left p-3 rounded-2xl border border-brand-border bg-[#0F1218] hover:bg-brand-cardHover transition flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <span class="text-base shrink-0">✨</span>
                                <span class="font-bold text-white text-xs sm:text-sm truncate">體態線條調整</span>
                            </div>
                            <i class="fa-solid fa-circle-check text-slate-700 chip-check text-base transition shrink-0"></i>
                        </button>

                        <button type="button" onclick="toggleGoal(this, '動作控制與肩頸改善')" class="goal-chip text-left p-3 rounded-2xl border border-brand-border bg-[#0F1218] hover:bg-brand-cardHover transition flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <span class="text-base shrink-0">🦴</span>
                                <span class="font-bold text-white text-xs sm:text-sm truncate">動作控制與肩頸改善</span>
                            </div>
                            <i class="fa-solid fa-circle-check text-slate-700 chip-check text-base transition shrink-0"></i>
                        </button>

                        <button type="button" onclick="toggleGoal(this, '備賽/階段突破')" class="goal-chip sm:col-span-2 text-left p-3 rounded-2xl border border-brand-border bg-[#0F1218] hover:bg-brand-cardHover transition flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <span class="text-base shrink-0">🏆</span>
                                <span class="font-bold text-white text-xs sm:text-sm truncate">備賽/階段突破</span>
                            </div>
                            <i class="fa-solid fa-circle-check text-slate-700 chip-check text-base transition shrink-0"></i>
                        </button>
                    </div>

                    <!-- 單選目前訓練經驗 -->
                    <div class="mb-6">
                        <label class="block text-xs font-bold text-slate-300 mb-2">2. 目前訓練經驗（單選）</label>
                        <div class="grid grid-cols-2 gap-2">
                            <button type="button" onclick="selectExpOption(this, '零基礎新手')" class="exp-chip selected py-3 px-3 rounded-xl border border-brand-border bg-[#0F1218] text-xs text-slate-300 transition text-center">零基礎新手</button>
                            <button type="button" onclick="selectExpOption(this, '偶爾運動/健身房新手')" class="exp-chip py-3 px-3 rounded-xl border border-brand-border bg-[#0F1218] text-xs text-slate-300 transition text-center">偶爾運動/健身房新手</button>
                            <button type="button" onclick="selectExpOption(this, '有固定訓練經驗')" class="exp-chip py-3 px-3 rounded-xl border border-brand-border bg-[#0F1218] text-xs text-slate-300 transition text-center">有固定訓練經驗</button>
                            <button type="button" onclick="selectExpOption(this, '進階/平台期突破')" class="exp-chip py-3 px-3 rounded-xl border border-brand-border bg-[#0F1218] text-xs text-slate-300 transition text-center">進階/平台期突破</button>
                        </div>
                    </div>

                    <button type="button" onclick="goToStep(2)" class="w-full py-3.5 px-5 bg-brand-lime hover:bg-brand-limeHover text-slate-950 font-black rounded-2xl shadow-lg shadow-brand-lime/20 transition flex items-center justify-center gap-2 text-sm active:scale-[0.98]">
                        <span>下一步：填寫聯絡與時間</span>
                        <i class="fa-solid fa-arrow-right"></i>
                    </button>
                </div>

                <!-- STEP 2: 稱呼、聯絡方式、希望上堂時間 -->
                <div id="step-2" class="hidden animate-fade-in">
                    <h2 class="text-base sm:text-lg font-black text-white mb-1">留低聯絡資料，即刻私訊安排</h2>
                    <p class="text-xs text-slate-400 mb-4">填寫後可一鍵帶入摘要發送 WhatsApp 或 IG DM</p>

                    <form id="lead-form" onsubmit="submitLeadForm(event)" class="space-y-4">
                        <!-- 稱呼 -->
                        <div>
                            <label for="client-name" class="block text-xs font-bold text-slate-300 mb-1.5">稱呼 <span class="text-brand-lime">*</span></label>
                            <input type="text" id="client-name" required placeholder="例如：阿朗 / Christy / 陳先生" class="w-full bg-[#0F1218] border border-brand-border focus:border-brand-lime focus:outline-none rounded-xl px-4 py-3 text-sm text-white placeholder-slate-500 transition">
                        </div>

                        <!-- 聯絡方式 -->
                        <div>
                            <label class="block text-xs font-bold text-slate-300 mb-1.5">聯絡方式 <span class="text-brand-lime">*</span></label>
                            <div class="grid grid-cols-2 gap-2 mb-2.5">
                                <button type="button" id="method-wa-btn" onclick="setContactMethod('WhatsApp')" class="py-2.5 px-3 rounded-xl border border-brand-lime bg-brand-lime/15 text-brand-lime font-bold text-xs flex items-center justify-center gap-1.5 transition">
                                    <i class="fa-brands fa-whatsapp text-base"></i>
                                    <span>WhatsApp</span>
                                </button>
                                <button type="button" id="method-ig-btn" onclick="setContactMethod('Instagram')" class="py-2.5 px-3 rounded-xl border border-brand-border bg-[#0F1218] text-slate-400 font-bold text-xs flex items-center justify-center gap-1.5 transition">
                                    <i class="fa-brands fa-instagram text-base"></i>
                                    <span>IG 帳號</span>
                                </button>
                            </div>
                            <div class="relative">
                                <span id="contact-prefix" class="absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm font-semibold">+852</span>
                                <input type="text" id="client-contact" required placeholder="輸入 8 位電話號碼 (例如: 91234567)" class="w-full bg-[#0F1218] border border-brand-border focus:border-brand-lime focus:outline-none rounded-xl pl-14 pr-4 py-3 text-sm text-white placeholder-slate-500 transition">
                            </div>
                        </div>

                        <!-- 希望上堂時間（自由填寫，留空預設為「待私訊協調」） -->
                        <div>
                            <label for="client-time" class="block text-xs font-bold text-slate-300 mb-1.5">希望上堂時間 <span class="text-slate-500 font-normal">(選填，留空則為待私訊協調)</span></label>
                            <input type="text" id="client-time" placeholder="例如：平日晚上7點後、週末下午、彈性安排" class="w-full bg-[#0F1218] border border-brand-border focus:border-brand-lime focus:outline-none rounded-xl px-4 py-3 text-sm text-white placeholder-slate-500 transition">
                        </div>

                        <!-- 補充備註 / TDEE 數據 -->
                        <div>
                            <label for="client-note" class="block text-xs font-bold text-slate-300 mb-1.5">補充備註或 TDEE 數據 <span class="text-slate-500 font-normal">(選填)</span></label>
                            <input type="text" id="client-note" placeholder="例如：想了解試堂安排 / 曾有肩頸不適" class="w-full bg-[#0F1218] border border-brand-border focus:border-brand-lime focus:outline-none rounded-xl px-4 py-3 text-sm text-white placeholder-slate-500 transition">
                        </div>

                        <div class="flex gap-2.5 pt-1">
                            <button type="button" onclick="goToStep(1)" class="w-1/3 py-3.5 px-4 bg-[#0F1218] hover:bg-brand-cardHover border border-brand-border text-slate-300 font-bold rounded-2xl transition text-sm">
                                上一步
                            </button>
                            <button type="submit" class="w-2/3 py-3.5 px-5 bg-brand-lime hover:bg-brand-limeHover text-slate-950 font-black rounded-2xl shadow-lg shadow-brand-lime/25 transition flex items-center justify-center gap-2 text-sm active:scale-[0.98]">
                                <i class="fa-solid fa-paper-plane"></i>
                                <span>提交並產生私訊</span>
                            </button>
                        </div>
                    </form>
                </div>

                <!-- STEP 3: 提交成功摘要與一鍵私訊 -->
                <div id="step-success" class="hidden animate-slide-up text-center py-1">
                    <div class="w-14 h-14 rounded-full bg-brand-lime/20 border border-brand-lime/50 text-brand-lime flex items-center justify-center text-2xl mx-auto mb-3 shadow-lg shadow-brand-lime/15">
                        <i class="fa-solid fa-check"></i>
                    </div>
                    <h2 class="text-xl font-black text-white">已儲存資料！即刻發送私訊</h2>
                    <p class="text-xs text-slate-400 mt-1 mb-4">以下為你嘅評估摘要，點擊下方按鈕即可帶入訊息聯絡：</p>

                    <div class="bg-[#0F1218] border border-brand-border rounded-2xl p-4 text-left text-xs space-y-2 mb-5">
                        <div class="flex justify-between gap-2">
                            <span class="text-slate-400 shrink-0">稱呼及聯絡：</span>
                            <span id="summary-name" class="text-white font-bold text-right">-</span>
                        </div>
                        <div class="flex justify-between gap-2">
                            <span class="text-slate-400 shrink-0">訓練目標：</span>
                            <span id="summary-goals" class="text-brand-lime font-bold text-right">-</span>
                        </div>
                        <div class="flex justify-between gap-2">
                            <span class="text-slate-400 shrink-0">訓練經驗：</span>
                            <span id="summary-exp" class="text-slate-200 font-medium text-right">-</span>
                        </div>
                        <div class="flex justify-between gap-2">
                            <span class="text-slate-400 shrink-0">希望上堂時間：</span>
                            <span id="summary-time" class="text-slate-200 font-medium text-right">-</span>
                        </div>
                        <div class="flex justify-between gap-2">
                            <span class="text-slate-400 shrink-0">補充備註：</span>
                            <span id="summary-note" class="text-slate-300 font-medium text-right">-</span>
                        </div>
                    </div>

                    <div class="space-y-3">
                        <a id="wa-direct-link" href="#" target="_blank" rel="noopener noreferrer" class="w-full py-4 px-5 bg-[#25D366] hover:bg-[#20BD5A] text-slate-950 font-black rounded-2xl shadow-xl shadow-emerald-500/25 transition flex items-center justify-center gap-2 text-sm sm:text-base active:scale-[0.98]">
                            <i class="fa-brands fa-whatsapp text-xl"></i>
                            <span>一鍵發送 WhatsApp 給 Thomas</span>
                        </a>

                        <button type="button" onclick="copyAndOpenIG()" class="w-full py-3.5 px-5 bg-gradient-to-r from-purple-600 via-pink-600 to-orange-500 hover:opacity-95 text-white font-extrabold rounded-2xl shadow-lg shadow-pink-500/20 text-xs sm:text-sm flex items-center justify-center gap-2 transition active:scale-[0.98]">
                            <i class="fa-brands fa-instagram text-lg"></i>
                            <span>複製摘要並開啟 IG 私訊 (<span id="btn-ig-handle">@1024.thomas_</span>)</span>
                        </button>
                    </div>

                    <button type="button" onclick="resetWizard()" class="mt-5 text-xs text-slate-400 hover:text-white underline underline-offset-4">
                        重新填寫評估表單
                    </button>
                </div>
            </main>

            <!-- ===================================================== -->
            <!-- 區塊 B：TDEE 與每日蛋白質計算機（輸入即時自動計算）     -->
            <!-- ===================================================== -->
            <section id="section-tdee" class="hidden bg-brand-card border border-brand-border rounded-3xl p-5 sm:p-6 shadow-2xl animate-fade-in">
                <div class="flex items-center gap-2.5 mb-3">
                    <div class="w-9 h-9 rounded-xl bg-brand-lime/15 text-brand-lime flex items-center justify-center">
                        <i class="fa-solid fa-fire-flame-curved"></i>
                    </div>
                    <div>
                        <h2 class="text-base sm:text-lg font-black text-white">TDEE 與每日蛋白質計算機</h2>
                        <p class="text-[11px] text-slate-400">修改任何數值都會即時自動計算 BMR、TDEE 同蛋白質</p>
                    </div>
                </div>

                <div id="tdee-inputs" class="space-y-3.5 mt-4">
                    <div class="grid grid-cols-2 gap-3">
                        <div>
                            <label for="tdee-gender" class="block text-xs font-bold text-slate-300 mb-1">性別</label>
                            <select id="tdee-gender" class="tdee-watch w-full bg-[#0F1218] border border-brand-border rounded-xl px-3 py-2.5 text-sm text-white focus:border-brand-lime focus:outline-none">
                                <option value="male">男性</option>
                                <option value="female">女性</option>
                            </select>
                        </div>
                        <div>
                            <label for="tdee-age" class="block text-xs font-bold text-slate-300 mb-1">年齡</label>
                            <input type="number" id="tdee-age" value="28" min="14" max="90" class="tdee-watch w-full bg-[#0F1218] border border-brand-border rounded-xl px-3 py-2.5 text-sm text-white focus:border-brand-lime focus:outline-none">
                        </div>
                    </div>

                    <div class="grid grid-cols-2 gap-3">
                        <div>
                            <label for="tdee-height" class="block text-xs font-bold text-slate-300 mb-1">身高 (cm)</label>
                            <input type="number" id="tdee-height" value="175" min="120" max="230" class="tdee-watch w-full bg-[#0F1218] border border-brand-border rounded-xl px-3 py-2.5 text-sm text-white focus:border-brand-lime focus:outline-none">
                        </div>
                        <div>
                            <label for="tdee-weight" class="block text-xs font-bold text-slate-300 mb-1">體重 (kg)</label>
                            <input type="number" id="tdee-weight" value="72" min="30" max="220" step="0.1" class="tdee-watch w-full bg-[#0F1218] border border-brand-border rounded-xl px-3 py-2.5 text-sm text-white focus:border-brand-lime focus:outline-none">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label for="tdee-activity" class="block text-xs font-bold text-slate-300 mb-1">每週活動量</label>
                            <select id="tdee-activity" class="tdee-watch w-full bg-[#0F1218] border border-brand-border rounded-xl px-3 py-2.5 text-sm text-white focus:border-brand-lime focus:outline-none">
                                <option value="1.2">久坐少動 (每週 0-1 日)</option>
                                <option value="1.375" selected>輕量運動 (每週 1-3 日)</option>
                                <option value="1.55">中等訓練 (每週 3-5 日)</option>
                                <option value="1.725">高強度訓練 (每週 6-7 日)</option>
                            </select>
                        </div>
                        <div>
                            <label for="tdee-goal-type" class="block text-xs font-bold text-slate-300 mb-1">目標方向</label>
                            <select id="tdee-goal-type" class="tdee-watch w-full bg-[#0F1218] border border-brand-border rounded-xl px-3 py-2.5 text-sm text-white focus:border-brand-lime focus:outline-none">
                                <option value="cut" selected>減脂降體脂 (-400 kcal)</option>
                                <option value="maintain">維持體重 (TDEE)</option>
                                <option value="bulk">增肌塑形 (+300 kcal)</option>
                            </select>
                        </div>
                    </div>
                </div>

                <!-- TDEE 計算結果卡 -->
                <div id="tdee-result-box" class="mt-5 pt-4 border-t border-brand-border">
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-center mb-4">
                        <div class="bg-[#0F1218] border border-brand-border p-2.5 rounded-2xl">
                            <div class="text-[10px] text-slate-400">基礎代謝 BMR</div>
                            <div id="res-bmr" class="text-base font-black text-slate-200 mt-0.5">1,688</div>
                            <div class="text-[10px] text-slate-500">kcal</div>
                        </div>
                        <div class="bg-[#0F1218] border border-brand-border p-2.5 rounded-2xl">
                            <div class="text-[10px] text-slate-400">每日消耗 TDEE</div>
                            <div id="res-tdee" class="text-base font-black text-white mt-0.5">2,321</div>
                            <div class="text-[10px] text-slate-500">kcal</div>
                        </div>
                        <div class="bg-brand-lime/10 border border-brand-lime/40 p-2.5 rounded-2xl">
                            <div id="res-target-label" class="text-[10px] text-brand-lime font-bold">目標熱量</div>
                            <div id="res-target-cal" class="text-base font-black text-brand-lime mt-0.5">1,921</div>
                            <div class="text-[10px] text-brand-lime/75">kcal / 日</div>
                        </div>
                        <div class="bg-emerald-500/10 border border-emerald-500/30 p-2.5 rounded-2xl">
                            <div class="text-[10px] text-emerald-400 font-bold">建議蛋白質</div>
                            <div id="res-protein" class="text-base font-black text-emerald-400 mt-0.5">144g</div>
                            <div class="text-[10px] text-emerald-300/75">每日攝取</div>
                        </div>
                    </div>

                    <div class="bg-[#0F1218] border border-brand-lime/30 rounded-2xl p-3.5 space-y-2.5">
                        <p class="text-xs text-slate-200 leading-relaxed">
                            💡 想將 <span id="res-summary-inline" class="text-brand-lime font-bold">TDEE 2,321 kcal / 蛋白質 144g</span> 帶入查詢表單或直接問 Thomas？
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                            <button type="button" onclick="applyTdeeToForm()" class="py-2.5 px-3 bg-brand-lime hover:bg-brand-limeHover text-slate-950 font-black rounded-xl text-xs flex items-center justify-center gap-1.5 transition active:scale-95">
                                <span>帶入查詢表單</span>
                                <i class="fa-solid fa-arrow-right"></i>
                            </button>
                            <a id="tdee-direct-wa" href="#" target="_blank" rel="noopener noreferrer" class="py-2.5 px-3 bg-[#25D366] hover:bg-[#20BD5A] text-slate-950 font-black rounded-xl text-xs flex items-center justify-center gap-1.5 transition active:scale-95">
                                <i class="fa-brands fa-whatsapp text-sm"></i>
                                <span>帶數據發送 WhatsApp</span>
                            </a>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 底部直接私訊聯絡列 -->
            <section class="mt-5 bg-brand-card border border-brand-border rounded-3xl p-4 sm:p-5 text-center shadow-xl">
                <p class="text-xs font-bold text-slate-300 mb-3">有問題想直接問？隨時私訊聯絡：</p>
                <div class="grid grid-cols-2 gap-2.5 mb-2.5">
                    <a id="footer-wa-btn" href="#" target="_blank" rel="noopener noreferrer" class="py-3 px-3 bg-[#162820] hover:bg-[#1D352B] border border-emerald-500/40 text-emerald-300 font-extrabold rounded-2xl text-xs flex items-center justify-center gap-1.5 transition active:scale-95">
                        <i class="fa-brands fa-whatsapp text-base text-[#25D366]"></i>
                        <span>WhatsApp 私訊</span>
                    </a>
                    <button type="button" onclick="openDirectIG()" class="py-3 px-3 bg-[#231926] hover:bg-[#2E2033] border border-pink-500/40 text-pink-300 font-extrabold rounded-2xl text-xs flex items-center justify-center gap-1.5 transition active:scale-95">
                        <i class="fa-brands fa-instagram text-base text-pink-400"></i>
                        <span id="footer-ig-text">@1024.thomas_</span>
                    </button>
                </div>
                <p class="text-[11px] text-slate-500">1對1 個人化指導 · 歡迎查詢時間與訓練方案</p>
            </section>
        </div>

        <!-- ===================================================== -->
        <!-- 視圖 2：教練後台名單管理（教練專屬）                    -->
        <!-- ===================================================== -->
        <section id="admin-dashboard-view" class="hidden animate-fade-in space-y-4">
            <div class="bg-brand-card border border-brand-border rounded-3xl p-5 shadow-xl">
                <div class="flex items-center justify-between gap-2 mb-4">
                    <div>
                        <h2 class="text-lg font-black text-white flex items-center gap-2">
                            <i class="fa-solid fa-users-viewfinder text-brand-lime"></i>
                            <span>教練後台名單</span>
                        </h2>
                        <p class="text-xs text-slate-400 mt-0.5">管理潛在學生、切換跟進狀態、一鍵 WhatsApp 或匯出 CSV</p>
                    </div>
                    <button type="button" onclick="exportLeadsCSV()" class="bg-brand-lime hover:bg-brand-limeHover text-slate-950 px-3.5 py-2 rounded-xl text-xs font-black flex items-center gap-1.5 shadow transition active:scale-95 shrink-0">
                        <i class="fa-solid fa-file-csv"></i>
                        <span>匯出 CSV</span>
                    </button>
                </div>

                <!-- 統計數據 -->
                <div class="grid grid-cols-3 gap-2 text-center">
                    <div class="bg-[#0F1218] border border-brand-border p-3 rounded-2xl">
                        <div class="text-[11px] text-slate-400">全部名單</div>
                        <div id="stat-total" class="text-xl font-black text-white mt-0.5">0</div>
                    </div>
                    <div class="bg-amber-500/10 border border-amber-500/30 p-3 rounded-2xl">
                        <div class="text-[11px] text-amber-400 font-bold">待跟進</div>
                        <div id="stat-pending" class="text-xl font-black text-amber-400 mt-0.5">0</div>
                    </div>
                    <div class="bg-brand-lime/10 border border-brand-lime/30 p-3 rounded-2xl">
                        <div class="text-[11px] text-brand-lime font-bold">已約試堂 / 報名</div>
                        <div id="stat-booked" class="text-xl font-black text-brand-lime mt-0.5">0</div>
                    </div>
                </div>

                <!-- 篩選列 -->
                <div class="flex gap-1.5 mt-4 pt-3.5 border-t border-brand-border overflow-x-auto pb-0.5">
                    <button type="button" onclick="setAdminFilter('全部')" id="filter-btn-全部" class="admin-filter-btn px-3 py-1.5 rounded-xl text-xs font-black bg-brand-lime text-slate-950 transition shrink-0">全部</button>
                    <button type="button" onclick="setAdminFilter('待跟進')" id="filter-btn-待跟進" class="admin-filter-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-[#0F1218] text-slate-400 hover:text-white border border-brand-border transition shrink-0">待跟進</button>
                    <button type="button" onclick="setAdminFilter('已約試堂')" id="filter-btn-已約試堂" class="admin-filter-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-[#0F1218] text-slate-400 hover:text-white border border-brand-border transition shrink-0">已約試堂</button>
                    <button type="button" onclick="setAdminFilter('已報名')" id="filter-btn-已報名" class="admin-filter-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-[#0F1218] text-slate-400 hover:text-white border border-brand-border transition shrink-0">已報名</button>
                </div>
            </div>

            <!-- 名單卡片容器 -->
            <div id="leads-list-container" class="space-y-3"></div>

            <button type="button" onclick="toggleAdminView()" class="w-full py-3.5 bg-brand-card hover:bg-brand-cardHover border border-brand-border text-slate-300 font-bold rounded-2xl text-xs flex items-center justify-center gap-2 transition">
                <i class="fa-solid fa-arrow-left"></i>
                <span>返回潛在客戶前台</span>
            </button>
        </section>
    </div>

    <!-- ===================================================== -->
    <!-- MODAL：教練設定與相片上載視窗                          -->
    <!-- ===================================================== -->
    <div id="settings-modal" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
        <div class="bg-brand-card border-t sm:border border-brand-border w-full max-w-md rounded-t-3xl sm:rounded-3xl max-h-[92vh] flex flex-col shadow-2xl animate-slide-up">
            <div class="p-5 border-b border-brand-border flex items-center justify-between">
                <div>
                    <h3 class="text-base font-black text-white">⚙️ 教練品牌與聯絡設定</h3>
                    <p class="text-xs text-slate-400">自訂相片、名稱、WhatsApp 號碼及 IG 帳號</p>
                </div>
                <button type="button" onclick="closeSettingsModal()" class="w-8 h-8 rounded-xl bg-[#1E232E] text-slate-400 hover:text-white flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <form onsubmit="saveCoachSettings(event)" class="p-5 overflow-y-auto space-y-3.5">
                <!-- 教練相片上載 -->
                <div class="bg-[#0F1218] border border-brand-border rounded-2xl p-3.5">
                    <label class="block text-xs font-bold text-slate-300 mb-2">📸 教練頭像相片（左上角與名片同步）</label>
                    <div class="flex items-center gap-3">
                        <div class="w-14 h-14 rounded-full border-2 border-brand-lime bg-[#14171F] overflow-hidden flex items-center justify-center shrink-0">
                            <img id="set-photo-preview" src="GEM_PHOTO_CDA634B1-CD9E-44BB-95BD-89D5017E8115_L0_001_373A0708-6F5F-40F7-852D-A45A2A3D6221_IMG_0271.png" alt="Preview" class="w-full h-full object-cover object-[52%_38%] scale-125">
                            <span id="set-photo-fallback" class="hidden text-sm font-black text-brand-lime">TW</span>
                        </div>
                        <div class="flex-1 space-y-1.5">
                            <div class="flex flex-wrap gap-1.5">
                                <label for="set-photo-file" class="cursor-pointer bg-brand-lime hover:bg-brand-limeHover text-slate-950 font-black text-xs px-3 py-1.5 rounded-xl inline-flex items-center gap-1.5 transition active:scale-95">
                                    <i class="fa-solid fa-upload"></i>
                                    <span>上載相片</span>
                                </label>
                                <button type="button" id="remove-photo-btn" onclick="removeCoachPhoto()" class="hidden bg-red-500/15 hover:bg-red-500/25 border border-red-500/30 text-red-400 font-bold text-xs px-2.5 py-1.5 rounded-xl transition">
                                    移除相片
                                </button>
                            </div>
                            <input type="file" id="set-photo-file" accept="image/*" onchange="handlePhotoUpload(event)" class="hidden">
                            <p class="text-[10px] text-slate-500">自動裁切壓縮成 320x320 正方頭像並存入本機</p>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-3 gap-2.5">
                    <div class="col-span-2">
                        <label for="set-name" class="block text-xs font-bold text-slate-300 mb-1">教練名稱</label>
                        <input type="text" id="set-name" required class="w-full bg-[#0F1218] border border-brand-border rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-brand-lime focus:outline-none">
                    </div>
                    <div>
                        <label for="set-avatar-text" class="block text-xs font-bold text-slate-300 mb-1">文字縮寫</label>
                        <input type="text" id="set-avatar-text" maxlength="4" required class="w-full bg-[#0F1218] border border-brand-border rounded-xl px-3 py-2.5 text-sm text-white text-center font-black uppercase focus:border-brand-lime focus:outline-none">
                    </div>
                </div>

                <div>
                    <label for="set-title" class="block text-xs font-bold text-slate-300 mb-1">專業頭銜</label>
                    <input type="text" id="set-title" required class="w-full bg-[#0F1218] border border-brand-border rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-brand-lime focus:outline-none">
                </div>

                <div>
                    <label for="set-bio" class="block text-xs font-bold text-slate-300 mb-1">簡介說明</label>
                    <input type="text" id="set-bio" required class="w-full bg-[#0F1218] border border-brand-border rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-brand-lime focus:outline-none">
                </div>

                <div>
                    <label for="set-wa" class="block text-xs font-bold text-slate-300 mb-1">WhatsApp 號碼（含區號，例如 85291234567）</label>
                    <input type="text" id="set-wa" required placeholder="85291234567" class="w-full bg-[#0F1218] border border-brand-border rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-brand-lime focus:outline-none">
                </div>

                <div>
                    <label for="set-ig" class="block text-xs font-bold text-slate-300 mb-1">Instagram 帳號</label>
                    <input type="text" id="set-ig" required placeholder="@1024.thomas_" class="w-full bg-[#0F1218] border border-brand-border rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-brand-lime focus:outline-none">
                </div>

                <div>
                    <label for="set-tags" class="block text-xs font-bold text-slate-300 mb-1">專長標籤（以逗號分隔）</label>
                    <input type="text" id="set-tags" class="w-full bg-[#0F1218] border border-brand-border rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-brand-lime focus:outline-none">
                </div>

                <div class="pt-2 flex gap-2">
                    <button type="button" onclick="closeSettingsModal()" class="w-1/3 py-3 bg-[#0F1218] text-slate-300 font-bold rounded-xl text-xs">取消</button>
                    <button type="submit" class="w-2/3 py-3 bg-brand-lime hover:bg-brand-limeHover text-slate-950 font-black rounded-xl text-xs shadow-lg">儲存設定</button>
                </div>
            </form>
        </div>
    </div>

    <script>
        // =====================================================
        // 1. 動態 PWA Manifest 設定
        // =====================================================
        (function initManifest() {
            try {
                const manifest = {
                    name: "Thomas Wong 私人健身教練預約",
                    short_name: "Thomas PT",
                    start_url: ".",
                    display: "standalone",
                    background_color: "#0B0D11",
                    theme_color: "#0B0D11"
                };
                const blob = new Blob([JSON.stringify(manifest)], { type: 'application/json' });
                document.getElementById('pwa-manifest').setAttribute('href', URL.createObjectURL(blob));
            } catch (e) {
                console.warn('Manifest 初始化略過:', e);
            }
        })();

        // =====================================================
        // 2. 儲存鍵與預設資料
        // =====================================================
        const DEFAULT_STAGE_PHOTO = 'GEM_PHOTO_CDA634B1-CD9E-44BB-95BD-89D5017E8115_L0_001_373A0708-6F5F-40F7-852D-A45A2A3D6221_IMG_0271.png';
        const PROFILE_STORAGE_KEY = 'thomas_pt_profile_v1';
        const LEADS_STORAGE_KEY = 'thomas_pt_leads_v1';

        const DEFAULT_PROFILE = {
            name: 'Thomas Wong',
            avatarText: 'TW',
            photoDataUrl: DEFAULT_STAGE_PHOTO,
            title: '私人健身教練 | 增肌減脂與體態重塑',
            bio: '科學化訓練 · 無硬銷承諾 · 15 秒留低資料或直接私訊我傾傾',
            wa: '85291234567',
            ig: '@1024.thomas_',
            tags: '💪 增肌塑形, 🔥 減脂降體脂, 🦴 動作控制與肩頸改善'
        };

        const SEED_LEADS = [
            {
                id: 1733900001,
                name: '阿朗',
                contactMethod: 'WhatsApp',
                contactValue: '+852 98765432',
                goals: ['增肌塑形', '體態線條調整'],
                experience: '偶爾運動/健身房新手',
                preferredTime: '平日晚上7點後',
                note: '想改善身形線條並建立穩定訓練習慣',
                status: '待跟進',
                createdAt: '今天 18:20'
            },
            {
                id: 1733900002,
                name: 'Christy',
                contactMethod: 'Instagram',
                contactValue: '@christy.hk',
                goals: ['減脂降體脂', '動作控制與肩頸改善'],
                experience: '零基礎新手',
                preferredTime: '週末下午',
                note: '長期對電腦肩頸緊繃，想學正確發力',
                status: '已約試堂',
                createdAt: '昨天 21:05'
            }
        ];

        function loadProfile() {
            try {
                const raw = localStorage.getItem(PROFILE_STORAGE_KEY);
                if (!raw) return { ...DEFAULT_PROFILE };
                const parsed = JSON.parse(raw);
                return {
                    ...DEFAULT_PROFILE,
                    ...parsed,
                    photoDataUrl: parsed.photoDataUrl !== undefined ? parsed.photoDataUrl : DEFAULT_STAGE_PHOTO
                };
            } catch (e) {
                return { ...DEFAULT_PROFILE };
            }
        }

        function loadLeads() {
            try {
                const raw = localStorage.getItem(LEADS_STORAGE_KEY);
                if (!raw) {
                    localStorage.setItem(LEADS_STORAGE_KEY, JSON.stringify(SEED_LEADS));
                    return [...SEED_LEADS];
                }
                const parsed = JSON.parse(raw);
                return Array.isArray(parsed) ? parsed : [...SEED_LEADS];
            } catch (e) {
                return [...SEED_LEADS];
            }
        }

        let coachProfile = loadProfile();
        let leadsData = loadLeads();
        let isAdminView = false;
        let currentAdminFilter = '全部';
        let tempPhotoDataUrl = coachProfile.photoDataUrl || '';
        let latestTdeeData = {
            bmr: 1688,
            tdee: 2321,
            targetCal: 1921,
            protein: 144,
            goalLabel: '減脂降體脂'
        };

        // 表單狀態
        let selectedGoals = [];
        let selectedExp = '零基礎新手';
        let contactMethod = 'WhatsApp';
        let lastSubmittedLead = null;

        // =====================================================
        // 3. 通知與工具函式
        // =====================================================
        let toastTimer = null;
        function showToast(msg, type = 'success') {
            const toast = document.getElementById('toast');
            const toastMsg = document.getElementById('toast-msg');
            const toastIcon = document.getElementById('toast-icon');

            toastMsg.textContent = msg;
            toastIcon.className = type === 'warning'
                ? 'fa-solid fa-triangle-exclamation text-amber-400 text-base shrink-0'
                : 'fa-solid fa-circle-check text-brand-lime text-base shrink-0';

            toast.classList.remove('opacity-0', '-translate-y-2');
            toast.classList.add('opacity-100', 'translate-y-0');

            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.remove('opacity-100', 'translate-y-0');
                toast.classList.add('opacity-0', '-translate-y-2');
            }, 2600);
        }

        function cleanWaPhone(rawPhone) {
            return String(rawPhone || '').replace(/[^\d]/g, '');
        }

        function cleanIgHandle(rawIg) {
            return String(rawIg || '').trim().replace(/^@+/, '') || '1024.thomas_';
        }

        function formatIgDisplay(rawIg) {
            return '@' + cleanIgHandle(rawIg);
        }

        function buildWaUrl(message) {
            const phone = cleanWaPhone(coachProfile.wa);
            const encoded = encodeURIComponent(message);
            return phone ? `https://wa.me/${phone}?text=${encoded}` : `https://wa.me/?text=${encoded}`;
        }

        function copyTextFallback(text) {
            if (navigator.clipboard && window.isSecureContext) {
                navigator.clipboard.writeText(text).catch(() => {});
            }
            const ta = document.createElement('textarea');
            ta.value = text;
            ta.style.position = 'fixed';
            ta.style.left = '-9999px';
            document.body.appendChild(ta);
            ta.select();
            try {
                document.execCommand('copy');
            } catch (e) {}
            document.body.removeChild(ta);
        }

        function openDirectIG() {
            const handle = cleanIgHandle(coachProfile.ig);
            showToast(`正在前往 @${handle} IG 私訊...`);
            window.open(`https://ig.me/m/${handle}`, '_blank', 'noopener,noreferrer');
        }

        // =====================================================
        // 4. 渲染教練資料與頭像（左上角圓形徽章 + 名片 + 連結）
        // =====================================================
        function applyAvatarImage(imgEl, url, zoomClass) {
            const isDefaultStage = (url === DEFAULT_STAGE_PHOTO);
            imgEl.src = url;
            imgEl.className = isDefaultStage
                ? `w-full h-full object-cover object-[52%_38%] ${zoomClass}`
                : 'w-full h-full object-cover';
        }

        function renderCoachProfile() {
            const igDisplay = formatIgDisplay(coachProfile.ig);
            const mono = (coachProfile.avatarText || 'TW').toUpperCase();

            document.getElementById('top-coach-name').textContent = coachProfile.name;
            document.getElementById('display-name').textContent = coachProfile.name;
            document.getElementById('display-title').textContent = coachProfile.title;
            document.getElementById('display-bio').textContent = coachProfile.bio;
            document.getElementById('header-ig-badge').textContent = igDisplay;
            document.getElementById('btn-ig-handle').textContent = igDisplay;
            document.getElementById('footer-ig-text').textContent = igDisplay;
            document.getElementById('display-avatar-text').textContent = mono;
            document.getElementById('top-coach-monogram').textContent = mono;

            // 同步左上角圓形頭像與 Hero 頭像
            const topImg = document.getElementById('top-coach-photo');
            const topMono = document.getElementById('top-coach-monogram');
            const heroImg = document.getElementById('hero-coach-photo');
            const heroMono = document.getElementById('display-avatar-text');

            if (coachProfile.photoDataUrl) {
                applyAvatarImage(topImg, coachProfile.photoDataUrl, 'scale-125');
                topImg.classList.remove('hidden');
                topMono.classList.add('hidden');

                applyAvatarImage(heroImg, coachProfile.photoDataUrl, 'scale-115');
                heroImg.classList.remove('hidden');
                heroMono.classList.add('hidden');
            } else {
                topImg.classList.add('hidden');
                topMono.classList.remove('hidden');
                heroImg.classList.add('hidden');
                heroMono.classList.remove('hidden');
            }

            // 專長標籤
            const tagsContainer = document.getElementById('display-tags');
            const tagList = String(coachProfile.tags || '')
                .split(',')
                .map(t => t.trim())
                .filter(Boolean);
            tagsContainer.innerHTML = tagList
                .map(tag => `<span class="bg-[#1B202C] text-slate-200 text-[11px] font-medium px-2.5 py-1 rounded-lg border border-slate-700/60">${escapeHtml(tag)}</span>`)
                .join('');

            // 直接 WhatsApp 捷徑
            const quickMsg = `你好 ${coachProfile.name}，我想查詢 1對1 健身訓練與體態評估安排。`;
            const waUrl = buildWaUrl(quickMsg);
            document.getElementById('hero-wa-btn').href = waUrl;
            document.getElementById('footer-wa-btn').href = waUrl;

            updateTdeeWhatsAppLink();
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        // =====================================================
        // 5. 分頁切換（15秒留資料 vs TDEE 計算機）
        // =====================================================
        function switchMainTab(tab) {
            const formTab = document.getElementById('tab-form-btn');
            const tdeeTab = document.getElementById('tab-tdee-btn');
            const formSec = document.getElementById('section-form');
            const tdeeSec = document.getElementById('section-tdee');

            if (tab === 'form') {
                formTab.className = 'py-2.5 px-3 rounded-xl text-xs sm:text-sm font-black transition flex items-center justify-center gap-1.5 bg-brand-lime text-slate-950 shadow';
                tdeeTab.className = 'py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-1.5 text-slate-400 hover:text-white';
                formSec.classList.remove('hidden');
                tdeeSec.classList.add('hidden');
            } else {
                tdeeTab.className = 'py-2.5 px-3 rounded-xl text-xs sm:text-sm font-black transition flex items-center justify-center gap-1.5 bg-brand-lime text-slate-950 shadow';
                formTab.className = 'py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-1.5 text-slate-400 hover:text-white';
                tdeeSec.classList.remove('hidden');
                formSec.classList.add('hidden');
                calculateTDEE();
            }
        }

        // =====================================================
        // 6. 15秒兩步評估表單邏輯（不含上堂地點）
        // =====================================================
        function toggleGoal(btnEl, goalName) {
            btnEl.classList.toggle('selected');
            const idx = selectedGoals.indexOf(goalName);
            if (idx > -1) {
                selectedGoals.splice(idx, 1);
            } else {
                selectedGoals.push(goalName);
            }
        }

        function selectExpOption(btnEl, expLabel) {
            document.querySelectorAll('.exp-chip').forEach(el => el.classList.remove('selected'));
            btnEl.classList.add('selected');
            selectedExp = expLabel;
        }

        function goToStep(stepNum) {
            const step1 = document.getElementById('step-1');
            const step2 = document.getElementById('step-2');
            const stepSuccess = document.getElementById('step-success');
            const progressHeader = document.getElementById('wizard-progress-header');
            const stepLabel = document.getElementById('step-label');
            const stepPercent = document.getElementById('step-percent');
            const progressBar = document.getElementById('progress-bar');

            step1.classList.add('hidden');
            step2.classList.add('hidden');
            stepSuccess.classList.add('hidden');
            progressHeader.classList.remove('hidden');

            if (stepNum === 1) {
                step1.classList.remove('hidden');
                stepLabel.textContent = '步驟 1 / 2：訓練目標與經驗';
                stepPercent.textContent = '50%';
                progressBar.style.width = '50%';
            } else if (stepNum === 2) {
                step2.classList.remove('hidden');
                stepLabel.textContent = '步驟 2 / 2：聯絡方式與希望時間';
                stepPercent.textContent = '100%';
                progressBar.style.width = '100%';
                document.getElementById('client-name').focus();
            } else if (stepNum === 3) {
                progressHeader.classList.add('hidden');
                stepSuccess.classList.remove('hidden');
            }
        }

        function setContactMethod(method) {
            contactMethod = method;
            const waBtn = document.getElementById('method-wa-btn');
            const igBtn = document.getElementById('method-ig-btn');
            const prefix = document.getElementById('contact-prefix');
            const input = document.getElementById('client-contact');

            if (method === 'WhatsApp') {
                waBtn.className = 'py-2.5 px-3 rounded-xl border border-brand-lime bg-brand-lime/15 text-brand-lime font-bold text-xs flex items-center justify-center gap-1.5 transition';
                igBtn.className = 'py-2.5 px-3 rounded-xl border border-brand-border bg-[#0F1218] text-slate-400 font-bold text-xs flex items-center justify-center gap-1.5 transition';
                prefix.textContent = '+852';
                prefix.classList.remove('hidden');
                input.classList.remove('pl-4');
                input.classList.add('pl-14');
                input.placeholder = '輸入 8 位電話號碼 (例如: 91234567)';
            } else {
                igBtn.className = 'py-2.5 px-3 rounded-xl border border-brand-lime bg-brand-lime/15 text-brand-lime font-bold text-xs flex items-center justify-center gap-1.5 transition';
                waBtn.className = 'py-2.5 px-3 rounded-xl border border-brand-border bg-[#0F1218] text-slate-400 font-bold text-xs flex items-center justify-center gap-1.5 transition';
                prefix.classList.add('hidden');
                input.classList.remove('pl-14');
                input.classList.add('pl-4');
                input.placeholder = '輸入你的 IG 帳號 (例如: @your_ig)';
            }
            input.focus();
        }

        function formatLeadMessage(lead) {
            const goalsText = lead.goals.length ? lead.goals.join('、') : '1對1 體態評估';
            return [
                `你好 ${coachProfile.name}！我啱啱喺你網頁留咗資料，想查詢 1對1 訓練：`,
                `• 稱呼：${lead.name}`,
                `• 聯絡方式：${lead.contactMethod}（${lead.contactValue}）`,
                `• 訓練目標：${goalsText}`,
                `• 訓練經驗：${lead.experience}`,
                `• 希望上堂時間：${lead.preferredTime}`,
                `• 補充備註：${lead.note || '無'}`
            ].join('\n');
        }

        function submitLeadForm(e) {
            e.preventDefault();

            const name = document.getElementById('client-name').value.trim();
            const rawContact = document.getElementById('client-contact').value.trim();
            const rawTime = document.getElementById('client-time').value.trim();
            const note = document.getElementById('client-note').value.trim();

            if (!name || !rawContact) {
                showToast('請填寫稱呼及聯絡方式', 'warning');
                return;
            }

            const formattedContact = contactMethod === 'WhatsApp'
                ? (rawContact.startsWith('+') ? rawContact : `+852 ${rawContact}`)
                : (rawContact.startsWith('@') ? rawContact : `@${rawContact}`);

            const newLead = {
                id: Date.now(),
                name,
                contactMethod,
                contactValue: formattedContact,
                goals: selectedGoals.length ? [...selectedGoals] : ['1對1 體態評估'],
                experience: selectedExp,
                preferredTime: rawTime || '待私訊協調',
                note,
                status: '待跟進',
                createdAt: new Date().toLocaleTimeString('zh-HK', { hour: '2-digit', minute: '2-digit' })
            };

            leadsData.unshift(newLead);
            saveLeads();
            lastSubmittedLead = newLead;

            // 填入摘要畫面
            document.getElementById('summary-name').textContent = `${newLead.name} (${newLead.contactValue})`;
            document.getElementById('summary-goals').textContent = newLead.goals.join('、');
            document.getElementById('summary-exp').textContent = newLead.experience;
            document.getElementById('summary-time').textContent = newLead.preferredTime;
            document.getElementById('summary-note').textContent = newLead.note || '無';

            const msgText = formatLeadMessage(newLead);
            document.getElementById('wa-direct-link').href = buildWaUrl(msgText);

            goToStep(3);
            renderAdminDashboard();
            showToast('資料已儲存，可一鍵發送私訊！');
        }

        function copyAndOpenIG() {
            const msgText = lastSubmittedLead
                ? formatLeadMessage(lastSubmittedLead)
                : `你好 ${coachProfile.name}，我想查詢 1對1 健身訓練安排！`;
            copyTextFallback(msgText);
            const handle = cleanIgHandle(coachProfile.ig);
            showToast(`已複製摘要，正在開啟 @${handle} IG 私訊...`);
            window.open(`https://ig.me/m/${handle}`, '_blank', 'noopener,noreferrer');
        }

        function resetWizard() {
            document.getElementById('lead-form').reset();
            selectedGoals = [];
            document.querySelectorAll('.goal-chip').forEach(el => el.classList.remove('selected'));
            setContactMethod('WhatsApp');
            goToStep(1);
        }

        // =====================================================
        // 7. TDEE 與每日蛋白質計算機（即時自動計算）
        // =====================================================
        function calculateTDEE() {
            const gender = document.getElementById('tdee-gender').value;
            const age = Math.max(10, Math.min(100, parseFloat(document.getElementById('tdee-age').value) || 28));
            const height = Math.max(100, Math.min(240, parseFloat(document.getElementById('tdee-height').value) || 175));
            const weight = Math.max(25, Math.min(250, parseFloat(document.getElementById('tdee-weight').value) || 72));
            const activity = parseFloat(document.getElementById('tdee-activity').value) || 1.375;
            const goalType = document.getElementById('tdee-goal-type').value;

            // Mifflin-St Jeor 公式
            const bmr = gender === 'male'
                ? (10 * weight) + (6.25 * height) - (5 * age) + 5
                : (10 * weight) + (6.25 * height) - (5 * age) - 161;

            const tdee = bmr * activity;

            let targetCal = tdee;
            let goalLabel = '維持體重';
            let proteinFactor = 1.8;

            if (goalType === 'cut') {
                targetCal = Math.max(1200, tdee - 400);
                goalLabel = '減脂建議';
                proteinFactor = 2.0;
            } else if (goalType === 'bulk') {
                targetCal = tdee + 300;
                goalLabel = '增肌建議';
                proteinFactor = 2.0;
            }

            const proteinGrams = Math.round(weight * proteinFactor);
            const roundedBmr = Math.round(bmr);
            const roundedTdee = Math.round(tdee);
            const roundedTarget = Math.round(targetCal);

            latestTdeeData = {
                bmr: roundedBmr,
                tdee: roundedTdee,
                targetCal: roundedTarget,
                protein: proteinGrams,
                goalLabel
            };

            document.getElementById('res-bmr').textContent = roundedBmr.toLocaleString();
            document.getElementById('res-tdee').textContent = roundedTdee.toLocaleString();
            document.getElementById('res-target-label').textContent = goalLabel;
            document.getElementById('res-target-cal').textContent = roundedTarget.toLocaleString();
            document.getElementById('res-protein').textContent = `${proteinGrams}g`;
            document.getElementById('res-summary-inline').textContent = `TDEE ${roundedTdee.toLocaleString()} kcal / 蛋白質 ${proteinGrams}g`;

            updateTdeeWhatsAppLink();
        }

        function updateTdeeWhatsAppLink() {
            const linkEl = document.getElementById('tdee-direct-wa');
            if (!linkEl) return;
            const msg = `你好 ${coachProfile.name}！我啱啱用 TDEE 計算機計到：\n• BMR：${latestTdeeData.bmr} kcal\n• TDEE：${latestTdeeData.tdee} kcal\n• ${latestTdeeData.goalLabel}：${latestTdeeData.targetCal} kcal\n• 建議每日蛋白質：${latestTdeeData.protein}g\n想向你查詢訓練與飲食方向！`;
            linkEl.href = buildWaUrl(msg);
        }

        function applyTdeeToForm() {
            const noteInput = document.getElementById('client-note');
            const summaryText = `TDEE ${latestTdeeData.tdee} kcal / ${latestTdeeData.goalLabel} ${latestTdeeData.targetCal} kcal / 蛋白質 ${latestTdeeData.protein}g`;
            noteInput.value = noteInput.value.trim()
                ? `${noteInput.value.trim()} | ${summaryText}`
                : summaryText;

            switchMainTab('form');
            goToStep(2);
            showToast('已帶入 TDEE 與蛋白質數據到表單');
        }

        // =====================================================
        // 8. 教練後台名單管理、狀態切換、刪除與匯出 CSV
        // =====================================================
        function saveLeads() {
            try {
                localStorage.setItem(LEADS_STORAGE_KEY, JSON.stringify(leadsData));
            } catch (e) {
                console.warn('儲存名單失敗:', e);
            }
        }

        function toggleAdminView() {
            isAdminView = !isAdminView;
            const frontView = document.getElementById('client-front-view');
            const adminView = document.getElementById('admin-dashboard-view');
            const btnText = document.getElementById('admin-btn-text');

            if (isAdminView) {
                frontView.classList.add('hidden');
                adminView.classList.remove('hidden');
                btnText.textContent = '返回前台';
                renderAdminDashboard();
            } else {
                adminView.classList.add('hidden');
                frontView.classList.remove('hidden');
                btnText.textContent = '教練後台';
            }
        }

        function setAdminFilter(filterName) {
            currentAdminFilter = filterName;
            document.querySelectorAll('.admin-filter-btn').forEach(btn => {
                btn.className = 'admin-filter-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-[#0F1218] text-slate-400 hover:text-white border border-brand-border transition shrink-0';
            });
            const activeBtn = document.getElementById(`filter-btn-${filterName}`);
            if (activeBtn) {
                activeBtn.className = 'admin-filter-btn px-3 py-1.5 rounded-xl text-xs font-black bg-brand-lime text-slate-950 transition shrink-0';
            }
            renderAdminDashboard();
        }

        function cycleLeadStatus(id) {
            const order = ['待跟進', '已約試堂', '已報名'];
            const lead = leadsData.find(item => item.id === id);
            if (!lead) return;
            const nextIdx = (order.indexOf(lead.status) + 1) % order.length;
            lead.status = order[nextIdx];
            saveLeads();
            renderAdminDashboard();
            showToast(`已更新為「${lead.status}」`);
        }

        function deleteLead(id) {
            leadsData = leadsData.filter(item => item.id !== id);
            saveLeads();
            renderAdminDashboard();
            showToast('已刪除該筆名單');
        }

        function getStatusBadgeClass(status) {
            if (status === '已報名') return 'bg-brand-lime/20 text-brand-lime border-brand-lime/40';
            if (status === '已約試堂') return 'bg-emerald-500/20 text-emerald-300 border-emerald-500/40';
            return 'bg-amber-500/20 text-amber-300 border-amber-500/40';
        }

        function renderAdminDashboard() {
            const total = leadsData.length;
            const pending = leadsData.filter(l => l.status === '待跟進').length;
            const bookedOrEnrolled = leadsData.filter(l => l.status === '已約試堂' || l.status === '已報名').length;

            document.getElementById('lead-badge').textContent = total;
            document.getElementById('stat-total').textContent = total;
            document.getElementById('stat-pending').textContent = pending;
            document.getElementById('stat-booked').textContent = bookedOrEnrolled;

            const container = document.getElementById('leads-list-container');
            const filtered = currentAdminFilter === '全部'
                ? leadsData
                : leadsData.filter(l => l.status === currentAdminFilter);

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="bg-brand-card border border-brand-border rounded-3xl p-8 text-center">
                        <i class="fa-regular fa-folder-open text-3xl text-slate-600 mb-2"></i>
                        <p class="text-sm font-bold text-slate-400">目前沒有「${escapeHtml(currentAdminFilter)}」名單</p>
                    </div>`;
                return;
            }

            container.innerHTML = filtered.map(lead => {
                const digitsOnly = cleanWaPhone(lead.contactValue);
                const followUpMsg = encodeURIComponent(`你好 ${lead.name}！我是健身教練 ${coachProfile.name}，收到你嘅訓練查詢（目標：${lead.goals.join('、')}，希望時間：${lead.preferredTime}），方便傾下詳情嗎？`);
                const waFollowUrl = lead.contactMethod === 'WhatsApp' && digitsOnly
                    ? `https://wa.me/${digitsOnly}?text=${followUpMsg}`
                    : buildWaUrl(`你好 ${coachProfile.name}，跟進學生 ${lead.name} (${lead.contactValue}) 查詢。`);

                return `
                    <div class="bg-brand-card border border-brand-border rounded-2xl p-4 shadow-lg space-y-2.5">
                        <div class="flex items-start justify-between gap-2">
                            <div class="min-w-0">
                                <div class="flex items-center gap-2 flex-wrap">
                                    <span class="font-black text-white text-sm">${escapeHtml(lead.name)}</span>
                                    <button type="button" onclick="cycleLeadStatus(${lead.id})" title="點擊切換狀態" class="text-[10px] font-black px-2 py-0.5 rounded-full border transition ${getStatusBadgeClass(lead.status)}">
                                        ${escapeHtml(lead.status)} ↻
                                    </button>
                                </div>
                                <div class="text-xs text-slate-400 mt-1 flex items-center gap-1.5 flex-wrap">
                                    <i class="fa-solid fa-address-card text-brand-lime"></i>
                                    <span>${escapeHtml(lead.contactMethod)}：${escapeHtml(lead.contactValue)}</span>
                                    <span>·</span>
                                    <span>${escapeHtml(lead.createdAt)}</span>
                                </div>
                            </div>
                            <button type="button" onclick="deleteLead(${lead.id})" aria-label="刪除名單" class="text-slate-500 hover:text-red-400 p-1.5 rounded-lg transition">
                                <i class="fa-regular fa-trash-can text-xs"></i>
                            </button>
                        </div>

                        <div class="flex flex-wrap gap-1">
                            ${lead.goals.map(g => `<span class="bg-[#0F1218] text-brand-lime border border-brand-lime/30 text-[11px] font-bold px-2 py-0.5 rounded-md">${escapeHtml(g)}</span>`).join('')}
                            <span class="bg-[#0F1218] text-slate-300 border border-brand-border text-[11px] px-2 py-0.5 rounded-md">${escapeHtml(lead.experience)}</span>
                        </div>

                        <div class="text-xs text-slate-300 bg-[#0F1218] rounded-xl p-2.5 border border-brand-border/80 space-y-1">
                            <div><span class="text-slate-500">希望上堂時間：</span><span class="font-semibold text-white">${escapeHtml(lead.preferredTime || '待私訊協調')}</span></div>
                            ${lead.note ? `<div><span class="text-slate-500">備註/數據：</span><span>${escapeHtml(lead.note)}</span></div>` : ''}
                        </div>

                        <div class="flex gap-2 pt-0.5">
                            <a href="${waFollowUrl}" target="_blank" rel="noopener noreferrer" class="flex-1 py-2 px-3 bg-[#25D366] hover:bg-[#20BD5A] text-slate-950 font-black rounded-xl text-xs flex items-center justify-center gap-1.5 transition active:scale-95">
                                <i class="fa-brands fa-whatsapp text-sm"></i>
                                <span>一鍵 WhatsApp 跟進</span>
                            </a>
                            <button type="button" onclick="cycleLeadStatus(${lead.id})" class="py-2 px-3 bg-[#0F1218] hover:bg-brand-cardHover border border-brand-border text-slate-200 font-bold rounded-xl text-xs transition">
                                切換狀態
                            </button>
                        </div>
                    </div>`;
            }).join('');
        }

        function exportLeadsCSV() {
            if (!leadsData.length) {
                showToast('目前沒有名單可匯出', 'warning');
                return;
            }
            const headers = ['稱呼', '聯絡方式', '聯絡資料', '訓練目標', '訓練經驗', '希望上堂時間', '補充備註', '跟進狀態', '提交時間'];
            const rows = leadsData.map(l => [
                l.name,
                l.contactMethod,
                l.contactValue,
                l.goals.join(' / '),
                l.experience,
                l.preferredTime || '待私訊協調',
                l.note || '',
                l.status,
                l.createdAt
            ]);

            const csvContent = '\uFEFF' + [headers, ...rows]
                .map(row => row.map(cell => `"${String(cell || '').replace(/"/g, '""')}"`).join(','))
                .join('\n');

            const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `thomas-wong-leads-${new Date().toISOString().slice(0, 10)}.csv`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast('已匯出 CSV 名單檔案');
        }

        // =====================================================
        // 9. 教練設定與頭像上載壓縮
        // =====================================================
        function updateSettingsPhotoPreview(url, monoText) {
            const previewImg = document.getElementById('set-photo-preview');
            const fallbackSpan = document.getElementById('set-photo-fallback');
            const removeBtn = document.getElementById('remove-photo-btn');

            fallbackSpan.textContent = (monoText || 'TW').toUpperCase();
            if (url) {
                applyAvatarImage(previewImg, url, 'scale-125');
                previewImg.classList.remove('hidden');
                fallbackSpan.classList.add('hidden');
                removeBtn.classList.remove('hidden');
            } else {
                previewImg.classList.add('hidden');
                fallbackSpan.classList.remove('hidden');
                removeBtn.classList.add('hidden');
            }
        }

        function handlePhotoUpload(event) {
            const file = event.target.files && event.target.files[0];
            if (!file) return;

            if (!file.type.startsWith('image/')) {
                showToast('請選擇圖片檔案', 'warning');
                return;
            }

            const reader = new FileReader();
            reader.onload = function (e) {
                const img = new Image();
                img.onload = function () {
                    const size = 320;
                    const canvas = document.createElement('canvas');
                    canvas.width = size;
                    canvas.height = size;
                    const ctx = canvas.getContext('2d');

                    const minSide = Math.min(img.width, img.height);
                    const sx = (img.width - minSide) / 2;
                    const sy = (img.height - minSide) / 2;

                    ctx.drawImage(img, sx, sy, minSide, minSide, 0, 0, size, size);
                    tempPhotoDataUrl = canvas.toDataURL('image/jpeg', 0.85);
                    updateSettingsPhotoPreview(tempPhotoDataUrl, document.getElementById('set-avatar-text').value);
                    showToast('相片已裁切並預覽，按「儲存設定」即可套用');
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        function removeCoachPhoto() {
            tempPhotoDataUrl = '';
            document.getElementById('set-photo-file').value = '';
            updateSettingsPhotoPreview('', document.getElementById('set-avatar-text').value);
            showToast('已移除相片，將改用文字縮寫');
        }

        function openSettingsModal(triggerFilePicker = false) {
            tempPhotoDataUrl = coachProfile.photoDataUrl || '';
            document.getElementById('set-name').value = coachProfile.name;
            document.getElementById('set-avatar-text').value = coachProfile.avatarText || 'TW';
            document.getElementById('set-title').value = coachProfile.title;
            document.getElementById('set-bio').value = coachProfile.bio;
            document.getElementById('set-wa').value = coachProfile.wa;
            document.getElementById('set-ig').value = coachProfile.ig;
            document.getElementById('set-tags').value = coachProfile.tags;

            updateSettingsPhotoPreview(tempPhotoDataUrl, coachProfile.avatarText || 'TW');
            document.getElementById('settings-modal').classList.remove('hidden');

            if (triggerFilePicker) {
                setTimeout(() => {
                    const picker = document.getElementById('set-photo-file');
                    if (picker) picker.click();
                }, 140);
            }
        }

        function closeSettingsModal() {
            document.getElementById('settings-modal').classList.add('hidden');
        }

        function saveCoachSettings(e) {
            e.preventDefault();
            coachProfile = {
                name: document.getElementById('set-name').value.trim() || DEFAULT_PROFILE.name,
                avatarText: (document.getElementById('set-avatar-text').value.trim() || 'TW').toUpperCase(),
                photoDataUrl: tempPhotoDataUrl,
                title: document.getElementById('set-title').value.trim() || DEFAULT_PROFILE.title,
                bio: document.getElementById('set-bio').value.trim() || DEFAULT_PROFILE.bio,
                wa: document.getElementById('set-wa').value.trim(),
                ig: formatIgDisplay(document.getElementById('set-ig').value.trim()),
                tags: document.getElementById('set-tags').value.trim()
            };

            try {
                localStorage.setItem(PROFILE_STORAGE_KEY, JSON.stringify(coachProfile));
                renderCoachProfile();
                closeSettingsModal();
                showToast('教練品牌與聯絡設定已儲存');
            } catch (err) {
                showToast('儲存空間已滿，請改用較細嘅相片', 'warning');
            }
        }

        // =====================================================
        // 10. 初始化
        // =====================================================
        document.addEventListener('DOMContentLoaded', () => {
            renderCoachProfile();
            renderAdminDashboard();
            calculateTDEE();

            // TDEE 輸入框即時自動計算
            document.querySelectorAll('.tdee-watch').forEach(el => {
                el.addEventListener('input', calculateTDEE);
                el.addEventListener('change', calculateTDEE);
            });
        });
    </script>
</body>
</html>
