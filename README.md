<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#FCE7F3">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="default">
    <meta name="apple-mobile-web-app-title" content="هویج‌پلن">
    <title>هویج‌پلن | برنامه‌ریز روزانه، هفتگی و ماهانه</title>

    <!-- فونت وزیرمتن برای نمایش استاندارد و زیبای فارسی -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- تنظیمات پالت رنگی اختصاصی در Tailwind -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Vazirmatn', 'sans-serif'],
                    },
                    colors: {
                        pinkSoft: {
                            50: '#FFF0F5',
                            100: '#FCE7F3',
                            200: '#FFB6C1',
                            300: '#F9A8D4',
                            400: '#FF6B9D',
                            500: '#EC4899',
                            600: '#DB2777',
                        },
                        navyDeep: {
                            800: '#1B2A4A',
                            900: '#0F172A',
                        },
                        slateGray: {
                            50: '#F4F5F7',
                            100: '#F1F5F9',
                            200: '#E2E8F0',
                            400: '#94A3B8',
                            600: '#64748B',
                        }
                    },
                    boxShadow: {
                        'soft': '0 10px 25px -5px rgba(255, 107, 157, 0.14), 0 8px 10px -6px rgba(15, 23, 42, 0.04)',
                        'card': '0 4px 16px rgba(15, 23, 42, 0.04)',
                        'navy': '0 8px 20px -4px rgba(27, 42, 74, 0.28)',
                    }
                }
            }
        }
    </script>

    <style>
        /* بهینه‌سازی عملکرد و حذف لگ در موبایل */
        * {
            -webkit-tap-highlight-color: transparent;
            box-sizing: border-box;
        }
        body {
            font-family: 'Vazirmatn', sans-serif;
            background-color: #FFF0F5;
            color: #0F172A;
            overflow-x: hidden;
            user-select: none;
        }
        input, textarea, select {
            user-select: text;
        }
        /* اسکرول‌بار مخفی برای تب‌ها و لیست‌های افقی */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        /* انیمیشن نرم برای تکه‌های هویج */
        .carrot-piece {
            transition: opacity 0.45s cubic-bezier(0.34, 1.56, 0.64, 1), transform 0.45s cubic-bezier(0.34, 1.56, 0.64, 1);
            transform-origin: center;
        }
        .carrot-eaten {
            opacity: 0;
            transform: scale(0.75) translateY(-6px);
            pointer-events: none;
        }
        @keyframes floatBounce {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-4px) rotate(2deg); }
        }
        .carrot-float {
            animation: floatBounce 3.5s ease-in-out infinite;
        }
        /* خط خوردن روزهای گذشته در تقویم */
        .day-crossed {
            position: relative;
            color: #94A3B8;
            background-color: #F1F5F9;
        }
        .day-crossed::after {
            content: '';
            position: absolute;
            width: 72%;
            height: 2px;
            background-color: #FF6B9D;
            opacity: 0.75;
            transform: rotate(-32deg);
            border-radius: 2px;
            pointer-events: none;
        }
        /* انیمیشن مودال */
        @keyframes slideUp {
            from { transform: translateY(100%); opacity: 0.5; }
            to { transform: translateY(0); opacity: 1; }
        }
        .modal-slide-up {
            animation: slideUp 0.28s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
    </style>
</head>
<body class="min-h-screen flex justify-center bg-gradient-to-b from-pinkSoft-100 via-pinkSoft-50 to-slateGray-50">

    <!-- کانتینر اصلی شبیه‌ساز اپلیکیشن موبایل -->
    <div class="w-full max-w-md min-h-screen bg-slateGray-50/95 shadow-2xl relative flex flex-col pb-28">

        <!-- بنر اعلان درون‌برنامه‌ای (Toast Notification) -->
        <div id="inAppToast" class="fixed top-4 left-1/2 -translate-x-1/2 z-50 w-[92%] max-w-sm bg-navyDeep-900 text-white px-4 py-3.5 rounded-2xl shadow-navy border border-pinkSoft-400/40 flex items-center gap-3 transition-all duration-300 opacity-0 -translate-y-10 pointer-events-none">
            <div id="toastIcon" class="w-10 h-10 rounded-xl bg-pinkSoft-400/20 flex items-center justify-center text-xl shrink-0">
                🥕
            </div>
            <div class="flex-1 min-w-0">
                <p id="toastTitle" class="text-xs font-bold text-pinkSoft-300">یادآور زمان کار</p>
                <p id="toastMessage" class="text-sm font-medium mt-0.5 leading-snug">وقت انجام کار رسیده!</p>
            </div>
            <button onclick="hideToast()" class="text-slate-400 hover:text-white p-1 text-lg">&times;</button>
        </div>

        <!-- هدر اپلیکیشن -->
        <header class="sticky top-0 z-30 bg-pinkSoft-100/90 backdrop-blur-md px-5 pt-4 pb-3.5 rounded-b-3xl border-b border-pinkSoft-200/70">
            <div class="flex items-center justify-between">
                <div>
                    <div class="flex items-center gap-2">
                        <span class="text-xl">🐰</span>
                        <h1 class="text-lg font-extrabold text-navyDeep-900 tracking-tight">هویج‌پلن</h1>
                    </div>
                    <p id="currentDateText" class="text-xs text-slateGray-600 font-medium mt-0.5">در حال بارگذاری تاریخ...</p>
                </div>

                <!-- دکمه وضعیت نوتیفیکیشن و نصب PWA -->
                <div class="flex items-center gap-2">
                    <button id="installPwaBtn" onclick="installPWA()" class="hidden px-2.5 py-2 rounded-xl bg-white text-navyDeep-800 text-xs font-bold shadow-sm border border-pinkSoft-200 active:scale-95 transition">
                        نصب اپ 📲
                    </button>
                    <button id="notifBtn" onclick="openNotifSettingsModal()" class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-white text-navyDeep-900 text-xs font-bold shadow-sm border border-pinkSoft-200 active:scale-95 transition">
                        <span id="notifDot" class="w-2 h-2 rounded-full bg-pinkSoft-400 animate-pulse"></span>
                        <span id="notifBtnText">اعلان خارجی</span>
                        <svg class="w-4 h-4 text-pinkSoft-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"/>
                        </svg>
                    </button>
                </div>
            </div>
        </header>

        <!-- محتوای اصلی صفحات -->
        <main class="flex-1 px-4 pt-4 space-y-4">

            <!-- ================= نمای روزانه (بخش اصلی) ================= -->
            <section id="view-daily" class="space-y-4">

                <!-- کارت تعاملی هویج (Gamification) -->
                <div class="bg-gradient-to-br from-white via-pinkSoft-50 to-pinkSoft-100/80 rounded-3xl p-4 border border-pinkSoft-200 shadow-soft relative overflow-hidden">
                    <div class="flex items-center justify-between gap-3">
                        <!-- متن وضعیت هویج -->
                        <div class="flex-1 space-y-1.5">
                            <div class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-pinkSoft-200/70 text-navyDeep-900 text-[11px] font-bold">
                                <span>چالش هویج روزانه</span>
                                <span id="carrotPercentBadge" class="text-pinkSoft-600">۰٪</span>
                            </div>
                            <h2 id="carrotStatusTitle" class="text-sm font-extrabold text-navyDeep-900 leading-snug">
                                هویجت آماده‌ست! کاراتو تیک بزن تا خورده بشه 🥕
                            </h2>
                            <p id="carrotStatusSub" class="text-xs text-slateGray-600">
                                هر کاری که انجام بدی، یه گاز خوشمزه به هویج زده می‌شه!
                            </p>

                            <!-- نوار پیشرفت لطیف -->
                            <div class="w-full h-2.5 bg-slateGray-200/80 rounded-full overflow-hidden mt-2">
                                <div id="dailyProgressBar" class="h-full bg-gradient-to-l from-pinkSoft-400 to-pinkSoft-500 rounded-full transition-all duration-500" style="width: 0%"></div>
                            </div>
                        </div>

                        <!-- تصویر وکتور (SVG) هویج چندتکه با قابلیت گاز زده شدن -->
                        <div class="w-24 h-24 shrink-0 bg-white/95 rounded-2xl border border-pinkSoft-200/80 flex items-center justify-center shadow-sm relative">
                            <svg id="carrotSvg" viewBox="0 0 120 120" class="w-20 h-20 carrot-float overflow-visible">
                                <ellipse cx="60" cy="108" rx="22" ry="4" fill="#FFB6C1" opacity="0.6"/>
                                <g id="carrot-leaves" class="transition-opacity duration-500">
                                    <path d="M58 34 C50 16, 36 16, 44 32 C48 36, 55 36, 58 34 Z" fill="#22C55E"/>
                                    <path d="M60 34 C60 10, 72 10, 66 32 C64 36, 61 36, 60 34 Z" fill="#16A34A"/>
                                    <path d="M62 34 C74 18, 86 22, 72 34 C68 37, 64 36, 62 34 Z" fill="#4ADE80"/>
                                </g>
                                <g id="biteMarks" opacity="0" class="transition-opacity duration-300">
                                    <circle cx="48" cy="48" r="5" fill="#FFF0F5"/>
                                    <circle cx="60" cy="50" r="6" fill="#FFF0F5"/>
                                    <circle cx="72" cy="48" r="5" fill="#FFF0F5"/>
                                </g>
                                <g id="carrot-part-5" class="carrot-piece">
                                    <path d="M40 44 C40 35, 80 35, 80 44 L77 54 C66 51, 54 51, 43 54 Z" fill="#FB923C"/>
                                    <path d="M46 42 H56" stroke="#EA580C" stroke-width="2" stroke-linecap="round" opacity="0.6"/>
                                </g>
                                <g id="carrot-part-4" class="carrot-piece">
                                    <path d="M43 53 C54 50, 66 50, 77 53 L74 65 C65 62, 55 62, 46 65 Z" fill="#F97316"/>
                                    <path d="M60 58 H70" stroke="#C2410C" stroke-width="2" stroke-linecap="round" opacity="0.5"/>
                                </g>
                                <g id="carrot-part-3" class="carrot-piece">
                                    <path d="M46 64 C55 61, 65 61, 74 64 L70 76 C63 73, 57 73, 50 76 Z" fill="#FB923C"/>
                                    <path d="M50 69 H59" stroke="#EA580C" stroke-width="2" stroke-linecap="round" opacity="0.6"/>
                                </g>
                                <g id="carrot-part-2" class="carrot-piece">
                                    <path d="M50 75 C57 72, 63 72, 70 75 L66 88 C62 86, 58 86, 54 88 Z" fill="#F97316"/>
                                    <path d="M58 81 H64" stroke="#C2410C" stroke-width="2" stroke-linecap="round" opacity="0.5"/>
                                </g>
                                <g id="carrot-part-1" class="carrot-piece">
                                    <path d="M54 87 C58 85, 62 85, 66 87 L61.5 101 C60.5 103, 59.5 103, 58.5 101 Z" fill="#EA580C"/>
                                </g>
                                <g id="carrot-complete-badge" class="opacity-0 transition-opacity duration-500">
                                    <circle cx="60" cy="72" r="18" fill="#FCE7F3" stroke="#FF6B9D" stroke-width="2"/>
                                    <text x="60" y="78" text-anchor="middle" font-size="18">😍</text>
                                </g>
                            </svg>
                        </div>
                    </div>
                </div>

                <!-- کارت دسترسی سریع به یادداشت امروز -->
                <div onclick="openTodayNoteQuick()" class="cursor-pointer bg-white rounded-2xl p-3.5 border border-pinkSoft-200/80 shadow-card flex items-center justify-between gap-3 active:scale-[0.99] transition">
                    <div class="flex items-center gap-3 min-w-0">
                        <div class="w-10 h-10 rounded-xl bg-pinkSoft-100 text-pinkSoft-600 flex items-center justify-center text-lg shrink-0">
                            📔
                        </div>
                        <div class="min-w-0">
                            <p class="text-xs font-extrabold text-navyDeep-900">یادداشت امروز من</p>
                            <p id="todayNotePreview" class="text-[11px] text-slateGray-600 truncate mt-0.5">
                                برای ثبت حس‌وحال یا نکات امروزت اینجا بزن...
                            </p>
                        </div>
                    </div>
                    <span class="text-xs font-bold text-pinkSoft-500 shrink-0 bg-pinkSoft-50 px-2.5 py-1 rounded-lg">نوشتن ✏️</span>
                </div>

                <!-- نوار عنوان لیست روزانه -->
                <div class="flex items-center justify-between px-1 gap-2">
                    <div class="flex items-center gap-2">
                        <h3 class="text-base font-extrabold text-navyDeep-900">کارهای امروز</h3>
                        <span id="dailyCountBadge" class="px-2 py-0.5 rounded-lg bg-navyDeep-800 text-white text-[11px] font-bold">۰/۰</span>
                    </div>
                    <div class="flex items-center gap-1.5">
                        <button onclick="exportAllTasksToICS()" title="ارسال همه کارهای زمان‌دار به تقویم گوشی" class="text-[11px] font-bold text-navyDeep-800 bg-white hover:bg-pinkSoft-100 border border-pinkSoft-200 flex items-center gap-1 px-2.5 py-1.5 rounded-xl shadow-xs active:scale-95 transition">
                            <span>📅 تقویم گوشی</span>
                        </button>
                        <button onclick="openTaskModal('daily')" class="text-xs font-bold text-white bg-navyDeep-800 hover:bg-navyDeep-900 flex items-center gap-1 px-3 py-1.5 rounded-xl shadow-sm active:scale-95 transition">
                            <span>+ افزودن</span>
                        </button>
                    </div>
                </div>

                <!-- لیست تسک‌های روزانه -->
                <div id="dailyTaskList" class="space-y-2.5 pb-4">
                    <!-- آیتم‌ها با جاوااسکریپت رندر می‌شوند -->
                </div>
            </section>

            <!-- ================= نمای هفتگی ================= -->
            <section id="view-weekly" class="hidden space-y-4">
                <div class="bg-navyDeep-800 text-white rounded-3xl p-4 shadow-navy relative overflow-hidden">
                    <div class="flex items-center justify-between">
                        <div>
                            <span class="text-[11px] text-pinkSoft-300 font-bold">برنامه‌ریزی هوشمند هفته</span>
                            <h2 class="text-base font-extrabold mt-0.5">کارهای کلیدی این هفته ✨</h2>
                            <p class="text-xs text-slate-300 mt-1">برنامه‌های مهم هفته‌ات رو منظم بچین و ویرایش کن</p>
                        </div>
                        <div class="w-12 h-12 rounded-2xl bg-white/10 flex items-center justify-center text-2xl">
                            📅
                        </div>
                    </div>

                    <!-- فیلتر روزهای هفته -->
                    <div id="weekDaysFilter" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar mt-4 pb-1">
                        <!-- دکمه‌های روز هفته -->
                    </div>
                </div>

                <div class="flex items-center justify-between px-1">
                    <h3 class="text-base font-extrabold text-navyDeep-900">لیست برنامه‌های هفتگی</h3>
                    <button onclick="openTaskModal('weekly')" class="text-xs font-bold text-white bg-navyDeep-800 px-3 py-1.5 rounded-xl active:scale-95 transition">
                        + برنامه هفتگی
                    </button>
                </div>

                <div id="weeklyTaskList" class="space-y-2.5 pb-4">
                    <!-- تسک‌های هفتگی -->
                </div>
            </section>

            <!-- ================= نمای ماهانه ================= -->
            <section id="view-monthly" class="hidden space-y-4">
                <div class="bg-gradient-to-l from-navyDeep-800 to-navyDeep-900 text-white rounded-3xl p-4 shadow-navy">
                    <div class="flex items-center justify-between">
                        <div>
                            <span class="text-[11px] text-pinkSoft-300 font-bold">چشم‌انداز و عادت‌های ماهانه</span>
                            <h2 class="text-base font-extrabold mt-0.5">اهداف بزرگ این ماه 🎯</h2>
                            <p class="text-xs text-slate-300 mt-1">قدم‌های بزرگت رو اینجا ثبت و مدیریت کن</p>
                        </div>
                        <div class="w-12 h-12 rounded-2xl bg-pinkSoft-400/20 border border-pinkSoft-300/30 flex items-center justify-center text-2xl">
                            🌙
                        </div>
                    </div>
                </div>

                <div class="flex items-center justify-between px-1">
                    <h3 class="text-base font-extrabold text-navyDeep-900">لیست اهداف ماهانه</h3>
                    <button onclick="openTaskModal('monthly')" class="text-xs font-bold text-white bg-navyDeep-800 px-3 py-1.5 rounded-xl active:scale-95 transition">
                        + هدف ماهانه
                    </button>
                </div>

                <div id="monthlyTaskList" class="space-y-2.5 pb-4">
                    <!-- تسک‌های ماهانه -->
                </div>
            </section>

            <!-- ================= نمای دفترچه یادداشت روزانه ================= -->
            <section id="view-notes" class="hidden space-y-4">
                <div class="bg-gradient-to-br from-pinkSoft-100 via-white to-pinkSoft-50 rounded-3xl p-4 border border-pinkSoft-200 shadow-soft">
                    <div class="flex items-center justify-between mb-3">
                        <div>
                            <span class="text-[11px] font-bold text-pinkSoft-600">دفترچه دل‌نوشته و برنامه‌ریزی</span>
                            <h2 class="text-base font-extrabold text-navyDeep-900 mt-0.5">یادداشت روزانه من 📔</h2>
                        </div>
                        <span id="noteSelectedDateBadge" class="px-2.5 py-1 rounded-xl bg-navyDeep-800 text-white text-[11px] font-bold">
                            امروز
                        </span>
                    </div>

                    <!-- انتخابگر تاریخ یادداشت -->
                    <div class="flex items-center justify-between bg-slateGray-50 p-2 rounded-2xl border border-slateGray-200 mb-3">
                        <button onclick="changeNoteDate(-1)" class="px-2.5 py-1.5 rounded-xl bg-white text-navyDeep-900 text-xs font-bold shadow-xs hover:bg-pinkSoft-100 transition">
                            روز قبل
                        </button>
                        <span id="noteFullPersianDate" class="text-xs font-bold text-navyDeep-800">
                            تاریخ انتخابی
                        </span>
                        <button onclick="changeNoteDate(1)" class="px-2.5 py-1.5 rounded-xl bg-white text-navyDeep-900 text-xs font-bold shadow-xs hover:bg-pinkSoft-100 transition">
                            روز بعد
                        </button>
                    </div>

                    <!-- فرم ویرایش یادداشت روز انتخابی -->
                    <div class="space-y-2.5">
                        <input type="text" id="dailyNoteTitle" placeholder="عنوان یادداشت (مثلاً: حس و حال امروز، شکرگزاری...)"
                            class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-pinkSoft-200 text-xs font-bold text-navyDeep-900 focus:outline-none focus:border-pinkSoft-400">

                        <textarea id="dailyNoteContent" rows="5" placeholder="اینجا هرچی دوست داری برای این روز بنویس... اتفاقات قشنگ، ایده‌ها یا کارهایی که یادت نره 🌸"
                            class="w-full p-3.5 rounded-2xl bg-white border border-pinkSoft-200 text-xs leading-relaxed text-navyDeep-900 focus:outline-none focus:border-pinkSoft-400 resize-none"></textarea>

                        <div class="flex items-center gap-2">
                            <button onclick="saveCurrentDayNote()" class="flex-1 py-2.5 rounded-xl bg-navyDeep-800 hover:bg-navyDeep-900 text-white text-xs font-bold shadow-navy active:scale-98 transition">
                                ذخیره یادداشت این روز ✨
                            </button>
                            <button onclick="clearCurrentDayNote()" class="px-3.5 py-2.5 rounded-xl bg-slateGray-100 text-slateGray-600 text-xs font-bold hover:bg-rose-50 hover:text-rose-600 transition">
                                پاک کردن
                            </button>
                        </div>
                    </div>
                </div>

                <!-- لیست یادداشت‌های ثبت‌شده قبلی -->
                <div class="space-y-2.5">
                    <h3 class="text-sm font-extrabold text-navyDeep-900 px-1">یادداشت‌های ثبت‌شده اخیر</h3>
                    <div id="savedNotesList" class="space-y-2.5 pb-4">
                        <!-- لیست یادداشت‌ها -->
                    </div>
                </div>
            </section>

            <!-- ================= نمای تقویم شمسی و روزهای مهم ================= -->
            <section id="view-calendar" class="hidden space-y-4">
                <!-- کارت تقویم ماهانه شمسی -->
                <div class="bg-white rounded-3xl p-4 border border-pinkSoft-200 shadow-soft">
                    <!-- هدر کنترل ماه تقویم -->
                    <div class="flex items-center justify-between mb-4">
                        <button onclick="changeCalendarMonth(-1)" aria-label="ماه قبل" class="w-9 h-9 rounded-xl bg-pinkSoft-50 text-navyDeep-900 flex items-center justify-center font-bold hover:bg-pinkSoft-100 active:scale-95 transition">
                            ‹
                        </button>
                        <div class="text-center">
                            <h2 id="calendarMonthTitle" class="text-base font-extrabold text-navyDeep-900">آذر ۱۴۰۵</h2>
                            <button onclick="resetCalendarToToday()" class="text-[11px] font-bold text-pinkSoft-500 hover:underline mt-0.5">
                                بازگشت به امروز
                            </button>
                        </div>
                        <button onclick="changeCalendarMonth(1)" aria-label="ماه بعد" class="w-9 h-9 rounded-xl bg-pinkSoft-50 text-navyDeep-900 flex items-center justify-center font-bold hover:bg-pinkSoft-100 active:scale-95 transition">
                            ›
                        </button>
                    </div>

                    <!-- نام روزهای هفته -->
                    <div class="grid grid-cols-7 gap-1 text-center mb-2">
                        <span class="text-[11px] font-bold text-slateGray-600">ش</span>
                        <span class="text-[11px] font-bold text-slateGray-600">ی</span>
                        <span class="text-[11px] font-bold text-slateGray-600">د</span>
                        <span class="text-[11px] font-bold text-slateGray-600">س</span>
                        <span class="text-[11px] font-bold text-slateGray-600">چ</span>
                        <span class="text-[11px] font-bold text-slateGray-600">پ</span>
                        <span class="text-[11px] font-bold text-pinkSoft-500">ج</span>
                    </div>

                    <!-- شبکه روزهای ماه -->
                    <div id="calendarDaysGrid" class="grid grid-cols-7 gap-1.5 text-center">
                        <!-- روزها با جاوااسکریپت رندر می‌شوند -->
                    </div>

                    <!-- راهنمای رنگ‌های تقویم -->
                    <div class="flex items-center justify-center gap-4 mt-4 pt-3 border-t border-slateGray-100 text-[11px] text-slateGray-600">
                        <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-full bg-navyDeep-800 inline-block"></span> امروز</span>
                        <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-full bg-pinkSoft-400 inline-block"></span> روز مهم</span>
                        <span class="flex items-center gap-1 line-through text-slateGray-400">روز گذشته</span>
                    </div>
                </div>

                <!-- بخش مدیریت روزهای مهم برای تاریخ انتخابی و کل ماه -->
                <div class="bg-white rounded-3xl p-4 border border-slateGray-200/80 shadow-card space-y-3">
                    <div class="flex items-center justify-between">
                        <div>
                            <h3 class="text-sm font-extrabold text-navyDeep-900">روزهای مهم و مناسبت‌ها 🌟</h3>
                            <p id="selectedCalDateLabel" class="text-[11px] text-pinkSoft-600 font-bold mt-0.5">تاریخ انتخاب‌شده: امروز</p>
                        </div>
                        <button onclick="openEventModal()" class="text-xs font-bold text-white bg-navyDeep-800 px-3 py-1.5 rounded-xl active:scale-95 transition">
                            + روز مهم
                        </button>
                    </div>

                    <div id="importantEventsList" class="space-y-2">
                        <!-- لیست رویدادها -->
                    </div>
                </div>
            </section>

        </main>

        <!-- نوار ناوبری پایین موبایل (۵ تب اصلی) -->
        <nav class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-md bg-white/95 backdrop-blur-md border-t border-pinkSoft-200/80 px-2 py-2 z-40 shadow-[0_-6px_20px_rgba(15,23,42,0.06)]">
            <div class="grid grid-cols-5 gap-1">
                <button onclick="switchTab('daily')" id="nav-daily" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl bg-navyDeep-800 text-white transition-all">
                    <span class="text-base leading-none">🥕</span>
                    <span class="text-[10px] font-bold mt-1">روزانه</span>
                </button>
                <button onclick="switchTab('weekly')" id="nav-weekly" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl text-slateGray-600 hover:bg-pinkSoft-50 transition-all">
                    <span class="text-base leading-none">📋</span>
                    <span class="text-[10px] font-bold mt-1">هفتگی</span>
                </button>
                <button onclick="switchTab('monthly')" id="nav-monthly" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl text-slateGray-600 hover:bg-pinkSoft-50 transition-all">
                    <span class="text-base leading-none">🌙</span>
                    <span class="text-[10px] font-bold mt-1">ماهانه</span>
                </button>
                <button onclick="switchTab('notes')" id="nav-notes" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl text-slateGray-600 hover:bg-pinkSoft-50 transition-all">
                    <span class="text-base leading-none">📔</span>
                    <span class="text-[10px] font-bold mt-1">یادداشت</span>
                </button>
                <button onclick="switchTab('calendar')" id="nav-calendar" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl text-slateGray-600 hover:bg-pinkSoft-50 transition-all">
                    <span class="text-base leading-none">🗓️</span>
                    <span class="text-[10px] font-bold mt-1">تقویم</span>
                </button>
            </div>
        </nav>

    </div>

    <!-- ================= مودال افزودن و ویرایش تسک ================= -->
    <div id="taskModal" class="fixed inset-0 z-50 hidden bg-navyDeep-900/50 backdrop-blur-xs flex items-end sm:items-center justify-center">
        <div class="w-full max-w-md bg-white rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl border-t border-pinkSoft-200 modal-slide-up">
            <div class="w-12 h-1.5 bg-slateGray-200 rounded-full mx-auto mb-4 sm:hidden"></div>

            <div class="flex items-center justify-between mb-4">
                <h3 id="modalTitle" class="text-base font-extrabold text-navyDeep-900">افزودن برنامه جدید</h3>
                <button onclick="closeTaskModal()" class="w-8 h-8 rounded-xl bg-slateGray-100 text-slateGray-600 flex items-center justify-center font-bold hover:bg-pinkSoft-100 hover:text-pinkSoft-600">
                    &times;
                </button>
            </div>

            <form id="taskForm" onsubmit="saveTask(event)" class="space-y-3.5">
                <input type="hidden" id="editTaskId">
                <input type="hidden" id="taskSection">

                <div>
                    <label class="block text-xs font-bold text-navyDeep-800 mb-1">عنوان کار یا هدف *</label>
                    <input type="text" id="taskTitleInput" required placeholder="مثلاً: مطالعه کتاب، ورزش، نوشیدن آب..."
                        class="w-full px-3.5 py-2.5 rounded-xl bg-slateGray-50 border border-slateGray-200 text-sm text-navyDeep-900 focus:outline-none focus:border-pinkSoft-400 focus:bg-white transition">
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <div id="timeFieldWrapper">
                        <label id="timeFieldLabel" class="block text-xs font-bold text-navyDeep-800 mb-1">ساعت یادآور</label>
                        <input type="time" id="taskTimeInput"
                            class="w-full px-3 py-2.5 rounded-xl bg-slateGray-50 border border-slateGray-200 text-sm text-navyDeep-900 focus:outline-none focus:border-pinkSoft-400 focus:bg-white transition">
                    </div>

                    <div id="weekDayWrapper" class="hidden">
                        <label class="block text-xs font-bold text-navyDeep-800 mb-1">روز هفته</label>
                        <select id="taskWeekDayInput" class="w-full px-3 py-2.5 rounded-xl bg-slateGray-50 border border-slateGray-200 text-sm text-navyDeep-900 focus:outline-none focus:border-pinkSoft-400">
                            <option value="شنبه">شنبه</option>
                            <option value="یکشنبه">یکشنبه</option>
                            <option value="دوشنبه">دوشنبه</option>
                            <option value="سه‌شنبه">سه‌شنبه</option>
                            <option value="چهارشنبه">چهارشنبه</option>
                            <option value="پنج‌شنبه">پنج‌شنبه</option>
                            <option value="جمعه">جمعه</option>
                        </select>
                    </div>

                    <div id="monthWeekWrapper" class="hidden">
                        <label class="block text-xs font-bold text-navyDeep-800 mb-1">بازه زمانی ماه</label>
                        <select id="taskMonthPeriodInput" class="w-full px-3 py-2.5 rounded-xl bg-slateGray-50 border border-slateGray-200 text-sm text-navyDeep-900 focus:outline-none focus:border-pinkSoft-400">
                            <option value="هفته اول ماه">هفته اول ماه</option>
                            <option value="هفته دوم ماه">هفته دوم ماه</option>
                            <option value="هفته سوم ماه">هفته سوم ماه</option>
                            <option value="هفته چهارم ماه">هفته چهارم ماه</option>
                            <option value="کل ماه">کل ماه</option>
                        </select>
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-navyDeep-800 mb-1">دسته‌بندی</label>
                        <select id="taskCategoryInput" class="w-full px-3 py-2.5 rounded-xl bg-slateGray-50 border border-slateGray-200 text-sm text-navyDeep-900 focus:outline-none focus:border-pinkSoft-400">
                            <option value="شخصی 🌸">شخصی 🌸</option>
                            <option value="درسی و کاری 📚">درسی و کاری 📚</option>
                            <option value="سلامتی و ورزش 🧘‍♀️">سلامتی و ورزش 🧘‍♀️</option>
                            <option value="روتین و زیبایی ✨">روتین و زیبایی ✨</option>
                            <option value="مهم و فوری 🔥">مهم و فوری 🔥</option>
                        </select>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-navyDeep-800 mb-1">توضیحات کوتاه (اختیاری)</label>
                    <input type="text" id="taskNoteInput" placeholder="جزئیات بیشتر..."
                        class="w-full px-3.5 py-2 rounded-xl bg-slateGray-50 border border-slateGray-200 text-xs text-navyDeep-900 focus:outline-none focus:border-pinkSoft-400 focus:bg-white transition">
                </div>

                <div class="flex items-center gap-2.5 pt-2">
                    <button type="submit" class="flex-1 py-3 rounded-xl bg-navyDeep-800 hover:bg-navyDeep-900 text-white text-sm font-bold shadow-navy active:scale-98 transition">
                        ذخیره برنامه ✨
                    </button>
                    <button type="button" onclick="closeTaskModal()" class="px-4 py-3 rounded-xl bg-slateGray-100 text-slateGray-600 text-sm font-bold hover:bg-slateGray-200 transition">
                        انصراف
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- ================= مودال افزودن/ویرایش روز مهم در تقویم ================= -->
    <div id="eventModal" class="fixed inset-0 z-50 hidden bg-navyDeep-900/50 backdrop-blur-xs flex items-end sm:items-center justify-center">
        <div class="w-full max-w-md bg-white rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl border-t border-pinkSoft-200 modal-slide-up">
            <div class="flex items-center justify-between mb-4">
                <h3 id="eventModalTitle" class="text-base font-extrabold text-navyDeep-900">ثبت روز مهم 🌟</h3>
                <button onclick="closeEventModal()" class="w-8 h-8 rounded-xl bg-slateGray-100 text-slateGray-600 flex items-center justify-center font-bold">
                    &times;
                </button>
            </div>
            <form onsubmit="saveCalendarEvent(event)" class="space-y-3.5">
                <input type="hidden" id="editEventId">
                <div>
                    <label class="block text-xs font-bold text-navyDeep-800 mb-1">عنوان مناسبت یا قرار مهم *</label>
                    <input type="text" id="eventTitleInput" required placeholder="مثلاً: تولد بهترین دوستم، امتحان، قرار مهم..."
                        class="w-full px-3.5 py-2.5 rounded-xl bg-slateGray-50 border border-slateGray-200 text-sm text-navyDeep-900 focus:outline-none focus:border-pinkSoft-400">
                </div>
                <div>
                    <label class="block text-xs font-bold text-navyDeep-800 mb-1">برچسب رنگی</label>
                    <select id="eventTagInput" class="w-full px-3.5 py-2.5 rounded-xl bg-slateGray-50 border border-slateGray-200 text-sm text-navyDeep-900 focus:outline-none focus:border-pinkSoft-400">
                        <option value="جشن و شادی 🎂">جشن و شادی 🎂</option>
                        <option value="قرار مهم 💖">قرار مهم 💖</option>
                        <option value="امتحان و کار 📚">امتحان و کار 📚</option>
                        <option value="یادآوری خاص ✨">یادآوری خاص ✨</option>
                    </select>
                </div>
                <div class="flex items-center gap-2.5 pt-2">
                    <button type="submit" class="flex-1 py-3 rounded-xl bg-navyDeep-800 text-white text-sm font-bold shadow-navy">
                        ذخیره در تقویم 🌟
                    </button>
                    <button type="button" onclick="closeEventModal()" class="px-4 py-3 rounded-xl bg-slateGray-100 text-slateGray-600 text-sm font-bold">
                        انصراف
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- ================= مودال تنظیمات و تست اعلان‌های خارجی ================= -->
    <div id="notifSettingsModal" class="fixed inset-0 z-50 hidden bg-navyDeep-900/55 backdrop-blur-xs flex items-end sm:items-center justify-center">
        <div class="w-full max-w-md bg-white rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl border-t border-pinkSoft-200 modal-slide-up max-h-[90vh] overflow-y-auto">
            <div class="w-12 h-1.5 bg-slateGray-200 rounded-full mx-auto mb-3 sm:hidden"></div>

            <div class="flex items-center justify-between mb-4">
                <div class="flex items-center gap-2">
                    <span class="text-xl">🔔</span>
                    <h3 class="text-base font-extrabold text-navyDeep-900">تنظیمات اعلان‌های خارجی</h3>
                </div>
                <button onclick="closeNotifSettingsModal()" class="w-8 h-8 rounded-xl bg-slateGray-100 text-slateGray-600 flex items-center justify-center font-bold hover:bg-pinkSoft-100">
                    &times;
                </button>
            </div>

            <div class="space-y-3.5">
                <!-- وضعیت مجوز و سرویس‌ورکر -->
                <div class="p-3.5 rounded-2xl bg-pinkSoft-50 border border-pinkSoft-200 space-y-2">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-bold text-navyDeep-900">وضعیت مجوز سیستم‌عامل:</span>
                        <span id="modalPermStatus" class="px-2.5 py-0.5 rounded-lg text-[11px] font-extrabold bg-white text-navyDeep-800 border border-pinkSoft-200">
                            در حال بررسی...
                        </span>
                    </div>
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-bold text-navyDeep-900">سرویس اعلان پس‌زمینه:</span>
                        <span id="modalSwStatus" class="px-2.5 py-0.5 rounded-lg text-[11px] font-bold bg-white text-emerald-700 border border-emerald-200">
                            آماده ✅
                        </span>
                    </div>
                    <button onclick="requestNotificationPermission(true)" class="w-full mt-1 py-2.5 rounded-xl bg-navyDeep-800 hover:bg-navyDeep-900 text-white text-xs font-bold shadow-sm active:scale-98 transition">
                        فعال‌سازی / دریافت مجوز اعلان گوشی 🔓
                    </button>
                </div>

                <!-- دکمه تست واقعی اعلان خارجی -->
                <div class="p-3.5 rounded-2xl bg-slateGray-50 border border-slateGray-200 space-y-2">
                    <p class="text-xs font-extrabold text-navyDeep-900">تست نوتیفیکیشن در نوار بالای گوشی 📲</p>
                    <p class="text-[11px] text-slateGray-600 leading-relaxed">
                        با زدن دکمه زیر، یک اعلان واقعی به نوار بالای گوشی ارسال می‌شود تا مطمئن شوی درست کار می‌کند:
                    </p>
                    <button onclick="sendTestExternalNotification()" class="w-full py-2.5 rounded-xl bg-pinkSoft-500 hover:bg-pinkSoft-600 text-white text-xs font-bold shadow-soft active:scale-98 transition">
                        ارسال اعلان تستی همین الان 🚀
                    </button>
                </div>

                <!-- تنظیمات صدا، لرزش و یادآور شبانه هویج -->
                <div class="p-3.5 rounded-2xl bg-white border border-slateGray-200 space-y-3">
                    <div class="flex items-center justify-between">
                        <div>
                            <p class="text-xs font-bold text-navyDeep-900">صدای ملایم و ویبره اعلان</p>
                            <p class="text-[10px] text-slateGray-600">پخش زنگ و لرزش هنگام رسیدن زمان کار</p>
                        </div>
                        <input type="checkbox" id="soundToggleInput" onchange="toggleSoundSetting()" class="w-5 h-5 accent-pinkSoft-500 rounded-lg cursor-pointer">
                    </div>

                    <div class="pt-2 border-t border-slateGray-100 flex items-center justify-between gap-2">
                        <div>
                            <p class="text-xs font-bold text-navyDeep-900">یادآور شبانه هویج 🥕</p>
                            <p class="text-[10px] text-slateGray-600">هشدار برای تکمیل کارهای باقی‌مانده</p>
                        </div>
                        <input type="time" id="eveningReminderInput" onchange="saveEveningReminder()" class="px-2.5 py-1.5 rounded-xl bg-slateGray-50 border border-slateGray-200 text-xs font-bold text-navyDeep-900">
                    </div>
                </div>

                <!-- خروجی تقویم گوشی (.ics) برای تضمین ۱۰۰٪ هنگام بسته بودن مرورگر -->
                <div class="p-3.5 rounded-2xl bg-gradient-to-l from-navyDeep-800 to-navyDeep-900 text-white space-y-2">
                    <div class="flex items-center justify-between">
                        <p class="text-xs font-extrabold text-pinkSoft-300">تضمین هشدار حتی وقتی مرورگر بسته است 🔒</p>
                        <span class="text-base">📅</span>
                    </div>
                    <p class="text-[11px] text-slate-300 leading-relaxed">
                        اگر می‌خواهی حتی وقتی کل مرورگر را بستی زنگ گوشی به صدا درآید، کارهای زمان‌دار امروز را با یک کلیک وارد تقویم اصلی گوشی کن:
                    </p>
                    <button onclick="exportAllTasksToICS()" class="w-full py-2.5 rounded-xl bg-white text-navyDeep-900 text-xs font-extrabold active:scale-98 transition">
                        افزودن خودکار کارهای امروز به تقویم گوشی 📲
                    </button>
                </div>

                <!-- راهنمای سریع iOS و Android -->
                <details class="p-3 rounded-2xl bg-slateGray-50 border border-slateGray-200 text-[11px] text-slateGray-600">
                    <summary class="font-bold text-navyDeep-900 cursor-pointer">راهنمای دریافت اعلان در آیفون و اندروید 📖</summary>
                    <ul class="mt-2 space-y-1.5 list-disc pr-4 leading-relaxed">
                        <li><strong>آیفون (iOS):</strong> دکمه Share در پایین سافاری را بزن و گزینه <em>Add to Home Screen</em> را انتخاب کن؛ سپس اپ را از صفحه اصلی باز کن تا اعلان‌های خارجی فعال شوند.</li>
                        <li><strong>اندروید:</strong> از منوی کروم گزینه <em>نصب برنامه (Install App)</em> را بزن تا نوتیفیکیشن‌ها با آیکون هویج‌پلن در نوار بالا ظاهر شوند.</li>
                    </ul>
                </details>
            </div>
        </div>
    </div>

    <!-- اسکریپت اصلی اپلیکیشن -->
    <script>
        // ==========================================
        // ۱. تنظیمات PWA، ثبت Service Worker و تبدیل تاریخ شمسی
        // ==========================================
        let swRegistration = null;

        const CARROT_ICON_DATA_URI = "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 128 128'%3E%3Crect width='128' height='128' rx='32' fill='%23FCE7F3'/%3E%3Ctext x='64' y='88' font-size='76' text-anchor='middle'%3E%F0%9F%A5%95%3C/text%3E%3C/svg%3E";

        (function setupPWAAndServiceWorker() {
            const manifest = {
                name: "هویج‌پلن - برنامه‌ریز دخترانه",
                short_name: "هویج‌پلن",
                start_url: ".",
                display: "standalone",
                background_color: "#FFF0F5",
                theme_color: "#FCE7F3",
                dir: "rtl",
                lang: "fa",
                icons: [{
                    src: CARROT_ICON_DATA_URI,
                    sizes: "192x192",
                    type: "image/svg+xml"
                }]
            };
            const blob = new Blob([JSON.stringify(manifest)], { type: 'application/json' });
            const link = document.createElement('link');
            link.rel = 'manifest';
            link.href = URL.createObjectURL(blob);
            document.head.appendChild(link);

            // ثبت سرویس‌ورکر درون‌خطی برای پشتیبانی از اعلان‌های خارجی سیستم‌عامل و دکمه‌های تعاملی
            if ('serviceWorker' in navigator) {
                const swCode = `
                    self.addEventListener('install', (e) => {
                        self.skipWaiting();
                    });
                    self.addEventListener('activate', (e) => {
                        e.waitUntil(self.clients.claim());
                    });
                    self.addEventListener('notificationclick', (event) => {
                        const action = event.action;
                        const data = event.notification.data || {};
                        event.notification.close();

                        event.waitUntil(
                            self.clients.matchAll({ type: 'window', includeUncontrolled: true }).then((clientList) => {
                                if (clientList.length > 0) {
                                    const client = clientList[0];
                                    client.focus();
                                    client.postMessage({
                                        type: 'NOTIFICATION_ACTION',
                                        action: action || 'open',
                                        taskId: data.taskId || null
                                    });
                                } else if (self.clients.openWindow) {
                                    return self.clients.openWindow('./');
                                }
                            })
                        );
                    });
                `;
                try {
                    const swBlob = new Blob([swCode], { type: 'application/javascript' });
                    const swUrl = URL.createObjectURL(swBlob);
                    navigator.serviceWorker.register(swUrl).then((reg) => {
                        swRegistration = reg;
                        updateNotificationUI();
                    }).catch(() => {
                        // در محیط‌های sandboxed ممکن است Blob SW محدود شود؛ از Notification API استاندارد استفاده می‌شود
                        updateNotificationUI();
                    });

                    // دریافت کلیک روی دکمه‌های نوتیفیکیشن خارجی (مثلاً «انجام شد ✅» یا «۱۰ دقیقه بعد»)
                    navigator.serviceWorker.addEventListener('message', (event) => {
                        if (event.data && event.data.type === 'NOTIFICATION_ACTION' && event.data.taskId) {
                            handleExternalNotificationAction(event.data.action, event.data.taskId);
                        }
                    });
                } catch (e) {}
            }
        })();

        let deferredPrompt = null;
        window.addEventListener('beforeinstallprompt', (e) => {
            e.preventDefault();
            deferredPrompt = e;
            const installBtn = document.getElementById('installPwaBtn');
            if (installBtn) installBtn.classList.remove('hidden');
        });

        async function installPWA() {
            if (!deferredPrompt) return;
            deferredPrompt.prompt();
            const { outcome } = await deferredPrompt.userChoice;
            if (outcome === 'accepted') document.getElementById('installPwaBtn').classList.add('hidden');
            deferredPrompt = null;
        }

        // الگوریتم دقیق تبدیل میلادی به جلالی (شمسی) و برعکس
        function gregorianToJalali(gy, gm, gd) {
            const g_d_m = [0, 31, 59, 90, 120, 151, 181, 212, 243, 273, 304, 334];
            let gy2 = (gm > 2) ? (gy + 1) : gy;
            let days = 355666 + (365 * gy) + Math.floor((gy2 + 3) / 4) - Math.floor((gy2 + 99) / 100) + Math.floor((gy2 + 399) / 400) + gd + g_d_m[gm - 1];
            let jy = -1595 + (33 * Math.floor(days / 12053));
            days %= 12053;
            jy += 4 * Math.floor(days / 1461);
            days %= 1461;
            if (days > 365) {
                jy += Math.floor((days - 1) / 365);
                days = (days - 1) % 365;
            }
            let jm = (days < 186) ? 1 + Math.floor(days / 31) : 7 + Math.floor((days - 186) / 30);
            let jd = 1 + ((days < 186) ? (days % 31) : ((days - 186) % 30));
            return { jy, jm, jd };
        }

        function jalaliToGregorian(jy, jm, jd) {
            jy += 1595;
            let days = -355668 + (365 * jy) + (Math.floor(jy / 33) * 8) + Math.floor(((jy % 33) + 3) / 4) + jd + ((jm < 7) ? (jm - 1) * 31 : ((jm - 7) * 30) + 186);
            let gy = 400 * Math.floor(days / 146097);
            days %= 146097;
            if (days > 36524) {
                gy += 100 * Math.floor(--days / 36524);
                days %= 36524;
                if (days >= 365) days++;
            }
            gy += 4 * Math.floor(days / 1461);
            days %= 1461;
            if (days > 365) {
                gy += Math.floor((days - 1) / 365);
                days = (days - 1) % 365;
            }
            let gd = days + 1;
            const sal_a = [0, 31, ((gy % 4 === 0 && gy % 100 !== 0) || (gy % 400 === 0)) ? 29 : 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31];
            let gm = 0;
            for (gm = 1; gm <= 12 && gd > sal_a[gm]; gm++) gd -= sal_a[gm];
            return new Date(gy, gm - 1, gd);
        }

        function isJalaliLeap(jy) {
            const breaks = [-61, 9, 38, 199, 426, 686, 756, 818, 1111, 1181, 1210, 1635, 2060, 2097, 2192, 2262, 2324, 2394, 2456, 3178];
            let jp = breaks[0], jump = 0;
            for (let i = 1; i < breaks.length; i++) {
                const jm = breaks[i];
                jump = jm - jp;
                if (jy < jm) break;
                jp = jm;
            }
            let n = jy - jp;
            if (jump - n < 6) n = n - jump + Math.floor((jump + 4) / 33) * 33;
            let leap = (((n + 1) % 33) - 1) % 4;
            if (leap === -1) leap = 4;
            return leap === 0;
        }

        function getJalaliMonthLength(jy, jm) {
            if (jm <= 6) return 31;
            if (jm <= 11) return 30;
            return isJalaliLeap(jy) ? 30 : 29;
        }

        const JALALI_MONTHS = ['', 'فروردین', 'اردیبهشت', 'خرداد', 'تیر', 'مرداد', 'شهریور', 'مهر', 'آبان', 'آذر', 'دی', 'بهمن', 'اسفند'];

        function formatJalaliKey(jy, jm, jd) {
            return `${jy}-${String(jm).padStart(2, '0')}-${String(jd).padStart(2, '0')}`;
        }

        function getTodayJalali() {
            const now = new Date();
            return gregorianToJalali(now.getFullYear(), now.getMonth() + 1, now.getDate());
        }

        // ==========================================
        // ۲. مدیریت وضعیت (State) و داده‌های پیش‌فرض
        // ==========================================
        const STORAGE_KEY = 'havijplan_data_v2';
        let currentTab = 'daily';
        let selectedWeekDay = 'همه';

        const todayJ = getTodayJalali();
        const todayKey = formatJalaliKey(todayJ.jy, todayJ.jm, todayJ.jd);

        // متغیرهای تقویم و دفترچه یادداشت
        let calViewYear = todayJ.jy;
        let calViewMonth = todayJ.jm;
        let selectedCalKey = todayKey;
        let selectedNoteDateObj = new Date();

        function getSampleUpcomingTime(minsToAdd) {
            const d = new Date(Date.now() + minsToAdd * 60000);
            return String(d.getHours()).padStart(2, '0') + ':' + String(d.getMinutes()).padStart(2, '0');
        }

        // تاریخ نمونه چند روز آینده برای تقویم
        const futureSampleDay = Math.min(todayJ.jd + 3, getJalaliMonthLength(todayJ.jy, todayJ.jm));
        const futureSampleKey = formatJalaliKey(todayJ.jy, todayJ.jm, futureSampleDay);

        const defaultData = {
            lastDate: new Date().toDateString(),
            notifiedIds: [],
            soundEnabled: true,
            eveningReminderTime: '21:00',
            eveningNotifiedToday: false,
            daily: [
                {
                    id: 'd1',
                    title: 'روتین پوستی صبحگاهی و ضدآفتاب ✨',
                    time: '08:30',
                    category: 'روتین و زیبایی ✨',
                    note: 'شستشو + آبرسان + ضدآفتاب',
                    completed: true
                },
                {
                    id: 'd2',
                    title: 'مرور جزوه و برنامه‌ریزی درسی',
                    time: getSampleUpcomingTime(2),
                    category: 'درسی و کاری 📚',
                    note: '۴۵ دقیقه تمرکز عمیق بدون گوشی',
                    completed: true
                },
                {
                    id: 'd3',
                    title: '۳۰ دقیقه پیاده‌روی یا یوگا عصرگاهی (آخرین کار امروز!)',
                    time: '18:30',
                    category: 'سلامتی و ورزش 🧘‍♀️',
                    note: 'اینو تیک بزنی کل هویج خورده می‌شه 🥕',
                    completed: false
                }
            ],
            weekly: [
                {
                    id: 'w1',
                    title: 'مرتب‌سازی میز مطالعه و اتاق',
                    weekDay: 'شنبه',
                    category: 'شخصی 🌸',
                    note: 'شروع هفته با انرژی مثبت',
                    completed: true
                },
                {
                    id: 'w2',
                    title: 'کلاس زبان / تمرین مکالمه',
                    weekDay: 'دوشنبه',
                    category: 'درسی و کاری 📚',
                    note: 'مرور لغات جدید',
                    completed: false
                }
            ],
            monthly: [
                {
                    id: 'm1',
                    title: 'تمام کردن ۲ کتاب غیر درسی',
                    monthPeriod: 'کل ماه',
                    category: 'شخصی 🌸',
                    note: 'روزی ۲۰ صفحه مطالعه قبل از خواب',
                    completed: false
                }
            ],
            notes: {
                [todayKey]: {
                    title: 'شروع یک روز پرانرژی 🌸',
                    content: 'امروز تصمیم گرفتم همه کارهام رو سر وقت انجام بدم و به خودم افتخار کنم!',
                    updatedAt: 'امروز'
                }
            },
            events: [
                {
                    id: 'ev1',
                    dateKey: todayKey,
                    title: 'روز شروع برنامه‌ریزی منظم با هویج‌پلن 🥕',
                    tag: 'یادآوری خاص ✨'
                },
                {
                    id: 'ev2',
                    dateKey: futureSampleKey,
                    title: 'دورهمی و کافه با دوستان 💖',
                    tag: 'جشن و شادی 🎂'
                }
            ]
        };

        let appData = loadData();

        function loadData() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) return JSON.parse(JSON.stringify(defaultData));
                const parsed = JSON.parse(raw);
                const todayStr = new Date().toDateString();
                if (parsed.lastDate !== todayStr) {
                    parsed.lastDate = todayStr;
                    parsed.notifiedIds = [];
                    parsed.eveningNotifiedToday = false;
                }
                if (typeof parsed.soundEnabled === 'undefined') parsed.soundEnabled = true;
                if (!parsed.eveningReminderTime) parsed.eveningReminderTime = '21:00';
                if (!parsed.notes) parsed.notes = {};
                if (!parsed.events) parsed.events = [];
                return parsed;
            } catch (e) {
                return JSON.parse(JSON.stringify(defaultData));
            }
        }

        function saveData() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(appData));
            } catch (e) {}
        }

        function toPersianDigits(str) {
            const persianDigits = ['۰', '۱', '۲', '۳', '۴', '۵', '۶', '۷', '۸', '۹'];
            return String(str).replace(/\d/g, (d) => persianDigits[d]);
        }

        function renderPersianDate() {
            try {
                const now = new Date();
                const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
                const formatted = new Intl.DateTimeFormat('fa-IR', options).format(now);
                document.getElementById('currentDateText').textContent = formatted;
            } catch (e) {
                document.getElementById('currentDateText').textContent = `${toPersianDigits(todayJ.jd)} ${JALALI_MONTHS[todayJ.jm]} ${toPersianDigits(todayJ.jy)}`;
            }
        }

        // ==========================================
        // ۳. منطق تعاملی هویج (Carrot Gamification)
        // ==========================================
        function updateCarrotProgress() {
            const tasks = appData.daily;
            const total = tasks.length;
            const completed = tasks.filter(t => t.completed).length;
            const percent = total === 0 ? 0 : Math.round((completed / total) * 100);

            document.getElementById('dailyProgressBar').style.width = `${percent}%`;
            document.getElementById('carrotPercentBadge').textContent = toPersianDigits(`${percent}٪`);
            document.getElementById('dailyCountBadge').textContent = toPersianDigits(`${completed}/${total}`);

            const partsToEat = total === 0 ? 0 : Math.floor((completed / total) * 5);

            for (let i = 1; i <= 5; i++) {
                const partEl = document.getElementById(`carrot-part-${i}`);
                if (!partEl) continue;
                if (i <= partsToEat) {
                    partEl.classList.add('carrot-eaten');
                } else {
                    partEl.classList.remove('carrot-eaten');
                }
            }

            const titleEl = document.getElementById('carrotStatusTitle');
            const subEl = document.getElementById('carrotStatusSub');
            const completeBadge = document.getElementById('carrot-complete-badge');
            const biteMarks = document.getElementById('biteMarks');

            if (total === 0) {
                titleEl.textContent = 'هنوز کاری برای امروز ثبت نکردی! 📝';
                subEl.textContent = 'اولین کار امروزت رو اضافه کن تا هویجت ظاهر بشه.';
                completeBadge.style.opacity = '0';
                biteMarks.style.opacity = '0';
            } else if (percent === 100) {
                titleEl.textContent = 'بابایی ازت راضیه 😍 کل هویج خورده شد!';
                subEl.textContent = 'فوق‌العاده بودی! همه کارهای امروزت با موفقیت کامل خط خورد.';
                completeBadge.style.opacity = '1';
                biteMarks.style.opacity = '0';
            } else if (percent > 0) {
                titleEl.textContent = `آفرین! ${toPersianDigits(partsToEat)} تکه از هویج خورده شد 😋`;
                subEl.textContent = `فقط ${toPersianDigits(total - completed)} کار دیگه مونده تا کل هویج تموم بشه!`;
                completeBadge.style.opacity = '0';
                biteMarks.style.opacity = '0.8';
            } else {
                titleEl.textContent = 'هویجت آماده‌ست! کاراتو تیک بزن 🥕';
                subEl.textContent = 'انجام هر کار = خورده شدن یه تکه خوشمزه از هویج!';
                completeBadge.style.opacity = '0';
                biteMarks.style.opacity = '0';
            }
        }

        // ==========================================
        // ۴. مدیریت تب‌ها (نوار ناوبری پایین)
        // ==========================================
        function switchTab(tabName) {
            currentTab = tabName;
            ['daily', 'weekly', 'monthly', 'notes', 'calendar'].forEach(t => {
                const navBtn = document.getElementById(`nav-${t}`);
                const view = document.getElementById(`view-${t}`);
                if (t === tabName) {
                    navBtn.className = 'nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl bg-navyDeep-800 text-white shadow-sm transition-all';
                    view.classList.remove('hidden');
                } else {
                    navBtn.className = 'nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl text-slateGray-600 hover:bg-pinkSoft-50 transition-all';
                    view.classList.add('hidden');
                }
            });

            if (tabName === 'notes') renderNoteEditor();
            if (tabName === 'calendar') renderCalendar();
            renderAll();
        }

        function renderWeekFilter() {
            const days = ['همه', 'شنبه', 'یکشنبه', 'دوشنبه', 'سه‌شنبه', 'چهارشنبه', 'پنج‌شنبه', 'جمعه'];
            const container = document.getElementById('weekDaysFilter');
            container.innerHTML = days.map(day => {
                const active = selectedWeekDay === day;
                return `
                    <button onclick="filterByWeekDay('${day}')"
                        class="px-3 py-1.5 rounded-xl text-xs font-bold shrink-0 transition ${active ? 'bg-pinkSoft-400 text-white shadow-sm' : 'bg-white/10 text-slate-300 hover:bg-white/20'}">
                        ${day}
                    </button>
                `;
            }).join('');
        }

        function filterByWeekDay(day) {
            selectedWeekDay = day;
            renderWeekFilter();
            renderTasks('weekly');
        }

        function renderTasks(section) {
            const container = document.getElementById(`${section}TaskList`);
            if (!container) return;
            let list = appData[section] || [];

            if (section === 'weekly' && selectedWeekDay !== 'همه') {
                list = list.filter(item => item.weekDay === selectedWeekDay);
            }

            if (section === 'daily') {
                list = [...list].sort((a, b) => (a.time || '23:59').localeCompare(b.time || '23:59'));
            }

            if (list.length === 0) {
                container.innerHTML = `
                    <div class="bg-white/85 rounded-3xl p-7 text-center border border-dashed border-pinkSoft-300">
                        <div class="text-3xl mb-2">🌸</div>
                        <p class="text-sm font-bold text-navyDeep-900">اینجا هنوز خالیه!</p>
                        <p class="text-xs text-slateGray-600 mt-1">روی دکمه افزودن بزن و اولین برنامه‌ات رو ثبت کن.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = list.map(task => {
                const metaBadge = section === 'daily'
                    ? (task.time ? `<span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-lg bg-navyDeep-800/5 text-navyDeep-800 text-[11px] font-bold">⏰ ${toPersianDigits(task.time)}</span>` : '')
                    : section === 'weekly'
                    ? `<span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-lg bg-pinkSoft-100 text-pinkSoft-600 text-[11px] font-bold">📅 ${task.weekDay || 'هفتگی'}</span>`
                    : `<span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-lg bg-navyDeep-800/10 text-navyDeep-900 text-[11px] font-bold">🗓️ ${task.monthPeriod || 'ماهانه'}</span>`;

                return `
                    <div class="group bg-white rounded-2xl p-3.5 border ${task.completed ? 'border-pinkSoft-200/80 bg-pinkSoft-50/40' : 'border-slateGray-200/80'} shadow-card transition-all duration-200 flex items-start gap-3">
                        <button onclick="toggleTask('${section}', '${task.id}')" aria-label="تکمیل کار"
                            class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all active:scale-90 ${task.completed ? 'bg-pinkSoft-400 border-pinkSoft-400 text-white' : 'border-pinkSoft-300 bg-pinkSoft-50/50 hover:border-pinkSoft-400'}">
                            ${task.completed ? '<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>' : ''}
                        </button>

                        <div class="flex-1 min-w-0 cursor-pointer" onclick="toggleTask('${section}', '${task.id}')">
                            <p class="text-sm font-bold leading-snug break-words transition-all ${task.completed ? 'line-through text-slateGray-400' : 'text-navyDeep-900'}">
                                ${escapeHTML(task.title)}
                            </p>
                            ${task.note ? `<p class="text-xs text-slateGray-600 mt-1 line-clamp-2">${escapeHTML(task.note)}</p>` : ''}
                            <div class="flex flex-wrap items-center gap-1.5 mt-2">
                                ${metaBadge}
                                <span class="px-2 py-0.5 rounded-lg bg-slateGray-100 text-slateGray-600 text-[11px] font-medium">
                                    ${escapeHTML(task.category || 'شخصی 🌸')}
                                </span>
                                ${section === 'daily' && task.time && !task.completed ? `
                                    <button type="button" onclick="event.stopPropagation(); exportSingleTaskToICS('${task.id}')" title="افزودن به تقویم و آلارم گوشی"
                                        class="inline-flex items-center gap-1 px-2 py-0.5 rounded-lg bg-pinkSoft-100 hover:bg-pinkSoft-200 text-pinkSoft-600 text-[10px] font-bold transition active:scale-95">
                                        📅 زنگ تقویم
                                    </button>
                                ` : ''}
                            </div>
                        </div>

                        <div class="flex items-center gap-1 shrink-0">
                            <button onclick="openEditModal('${section}', '${task.id}')" aria-label="ویرایش"
                                class="p-2 rounded-xl text-slateGray-400 hover:text-navyDeep-900 hover:bg-slateGray-100 active:scale-90 transition">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M16.862 4.487l1.687-1.688a1.875 1.875 0 112.652 2.652L10.582 16.07a4.5 4.5 0 01-1.897 1.13L6 18l.8-2.685a4.5 4.5 0 011.13-1.897l8.932-8.931z"/>
                                </svg>
                            </button>
                            <button onclick="deleteTask('${section}', '${task.id}')" aria-label="حذف"
                                class="p-2 rounded-xl text-slateGray-400 hover:text-rose-600 hover:bg-rose-50 active:scale-90 transition">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.74 9l-.346 9m-4.788 0L9.26 9m9.968-3.21c.342.052.682.107 1.022.166m-1.022-.165L18.16 19.673a2.25 2.25 0 01-2.244 2.077H8.084a2.25 2.25 0 01-2.244-2.077L4.772 5.79m14.456 0a48.108 48.108 0 00-3.478-.397m-12 .562c.34-.059.68-.114 1.022-.165m0 0a48.11 48.11 0 013.478-.397m7.5 0v-.916c0-1.18-.91-2.164-2.09-2.201a51.964 51.964 0 00-3.32 0c-1.18.037-2.09 1.022-2.09 2.201v.916m7.5 0a48.667 48.667 0 00-7.5 0"/>
                                </svg>
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function escapeHTML(str) {
            return String(str).replace(/[&<>"']/g, (m) => ({
                '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
            }[m]));
        }

        function renderAll() {
            renderTasks('daily');
            renderTasks('weekly');
            renderTasks('monthly');
            updateCarrotProgress();
            updateTodayNotePreview();
        }

        // ==========================================
        // ۵. عملیات افزودن، ویرایش، تیک زدن و نوتیف اتمام کارها
        // ==========================================
        function toggleTask(section, id) {
            const list = appData[section];
            const item = list.find(t => t.id === id);
            if (!item) return;

            const wasAllCompleted = section === 'daily' && list.length > 0 && list.every(t => t.completed);
            item.completed = !item.completed;
            saveData();
            renderAll();

            if (section === 'daily' && item.completed) {
                const isNowAllCompleted = list.length > 0 && list.every(t => t.completed);
                if (isNowAllCompleted && !wasAllCompleted) {
                    // اجرای جشن و ارسال نوتیفیکیشن ویژه اتمام آخرین کار
                    triggerAllTasksCompletedCelebration();
                } else {
                    playSoftChime(620);
                }
            }
        }

        function triggerAllTasksCompletedCelebration() {
            playCelebrationMelody();
            const msg = 'بابایی ازت راضیه 😍';
            showToast('آفرین به دختر من! 🎉🥕', msg, '😍');

            dispatchExternalNotification(msg, {
                body: 'همه کارهای امروزت خط خورد و کل هویج رو با موفقیت خوردی! 🥕✨',
                tag: 'daily-all-done'
            });
        }

        function handleExternalNotificationAction(action, taskId) {
            const task = appData.daily.find(t => t.id === taskId);
            if (!task) return;

            if (action === 'complete') {
                if (!task.completed) {
                    toggleTask('daily', taskId);
                }
            } else if (action === 'snooze') {
                // به تعویق انداختن یادآور به ۱۰ دقیقه بعد
                const snoozeDate = new Date(Date.now() + 10 * 60000);
                const newHHMM = String(snoozeDate.getHours()).padStart(2, '0') + ':' + String(snoozeDate.getMinutes()).padStart(2, '0');
                task.time = newHHMM;
                appData.notifiedIds = appData.notifiedIds.filter(id => id !== taskId);
                saveData();
                renderAll();
                showToast('یادآور تنظیم شد ⏰', `کار «${task.title}» ساعت ${toPersianDigits(newHHMM)} دوباره یادآوری می‌شود.`);
            }
        }

        function deleteTask(section, id) {
            appData[section] = appData[section].filter(t => t.id !== id);
            saveData();
            renderAll();
            showToast('حذف شد 🗑️', 'آیتم مورد نظر از لیست پاک شد.', '🗑️');
        }

        function openTaskModal(section) {
            document.getElementById('taskForm').reset();
            document.getElementById('editTaskId').value = '';
            document.getElementById('taskSection').value = section;

            const titles = {
                daily: 'افزودن کار روزانه 🥕',
                weekly: 'افزودن برنامه هفتگی 📅',
                monthly: 'افزودن هدف ماهانه 🌙'
            };
            document.getElementById('modalTitle').textContent = titles[section];
            configureModalFields(section);
            document.getElementById('taskModal').classList.remove('hidden');
            setTimeout(() => document.getElementById('taskTitleInput').focus(), 100);
        }

        function openEditModal(section, id) {
            const item = appData[section].find(t => t.id === id);
            if (!item) return;

            document.getElementById('editTaskId').value = item.id;
            document.getElementById('taskSection').value = section;
            document.getElementById('modalTitle').textContent = 'ویرایش برنامه ✏️';
            configureModalFields(section);

            document.getElementById('taskTitleInput').value = item.title;
            document.getElementById('taskCategoryInput').value = item.category || 'شخصی 🌸';
            document.getElementById('taskNoteInput').value = item.note || '';

            if (section === 'daily') {
                document.getElementById('taskTimeInput').value = item.time || '';
            } else if (section === 'weekly') {
                document.getElementById('taskWeekDayInput').value = item.weekDay || 'شنبه';
            } else if (section === 'monthly') {
                document.getElementById('taskMonthPeriodInput').value = item.monthPeriod || 'کل ماه';
            }

            document.getElementById('taskModal').classList.remove('hidden');
        }

        function configureModalFields(section) {
            const timeWrap = document.getElementById('timeFieldWrapper');
            const weekWrap = document.getElementById('weekDayWrapper');
            const monthWrap = document.getElementById('monthWeekWrapper');

            timeWrap.classList.add('hidden');
            weekWrap.classList.add('hidden');
            monthWrap.classList.add('hidden');

            if (section === 'daily') timeWrap.classList.remove('hidden');
            if (section === 'weekly') weekWrap.classList.remove('hidden');
            if (section === 'monthly') monthWrap.classList.remove('hidden');
        }

        function closeTaskModal() {
            document.getElementById('taskModal').classList.add('hidden');
        }

        function saveTask(e) {
            e.preventDefault();
            const id = document.getElementById('editTaskId').value;
            const section = document.getElementById('taskSection').value;
            const title = document.getElementById('taskTitleInput').value.trim();
            const category = document.getElementById('taskCategoryInput').value;
            const note = document.getElementById('taskNoteInput').value.trim();

            if (!title) return;

            const extraData = {};
            if (section === 'daily') extraData.time = document.getElementById('taskTimeInput').value;
            else if (section === 'weekly') extraData.weekDay = document.getElementById('taskWeekDayInput').value;
            else if (section === 'monthly') extraData.monthPeriod = document.getElementById('taskMonthPeriodInput').value;

            if (id) {
                const idx = appData[section].findIndex(t => t.id === id);
                if (idx !== -1) {
                    appData[section][idx] = { ...appData[section][idx], title, category, note, ...extraData };
                    appData.notifiedIds = appData.notifiedIds.filter(nid => nid !== id);
                }
                showToast('ویرایش انجام شد ✨', 'تغییرات با موفقیت ذخیره شد.');
            } else {
                appData[section].unshift({
                    id: 'task_' + Date.now(),
                    title,
                    category,
                    note,
                    completed: false,
                    ...extraData
                });
                showToast('اضافه شد 🌸', 'برنامه جدید به لیست اضافه شد.');
            }

            saveData();
            closeTaskModal();
            renderAll();
        }

        // ==========================================
        // ۶. منطق دفترچه یادداشت روزانه (Daily Notebook)
        // ==========================================
        function getDateJalaliKey(dateObj) {
            const j = gregorianToJalali(dateObj.getFullYear(), dateObj.getMonth() + 1, dateObj.getDate());
            return formatJalaliKey(j.jy, j.jm, j.jd);
        }

        function formatJalaliReadable(key) {
            const [jy, jm, jd] = key.split('-').map(Number);
            const gDate = jalaliToGregorian(jy, jm, jd);
            const weekDaysFa = ['یکشنبه', 'دوشنبه', 'سه‌شنبه', 'چهارشنبه', 'پنج‌شنبه', 'جمعه', 'شنبه'];
            const wName = weekDaysFa[gDate.getDay()];
            return `${wName} ${toPersianDigits(jd)} ${JALALI_MONTHS[jm]} ${toPersianDigits(jy)}`;
        }

        function updateTodayNotePreview() {
            const previewEl = document.getElementById('todayNotePreview');
            if (!previewEl) return;
            const todayNote = appData.notes[todayKey];
            if (todayNote && (todayNote.title || todayNote.content)) {
                previewEl.textContent = `${todayNote.title ? todayNote.title + ': ' : ''}${todayNote.content || ''}`;
            } else {
                previewEl.textContent = 'برای ثبت حس‌وحال یا نکات امروزت اینجا بزن...';
            }
        }

        function openTodayNoteQuick() {
            selectedNoteDateObj = new Date();
            switchTab('notes');
        }

        function changeNoteDate(offsetDays) {
            selectedNoteDateObj.setDate(selectedNoteDateObj.getDate() + offsetDays);
            renderNoteEditor();
        }

        function renderNoteEditor() {
            const key = getDateJalaliKey(selectedNoteDateObj);
            const badgeEl = document.getElementById('noteSelectedDateBadge');
            const fullDateEl = document.getElementById('noteFullPersianDate');
            const titleInput = document.getElementById('dailyNoteTitle');
            const contentInput = document.getElementById('dailyNoteContent');

            if (!badgeEl || !fullDateEl) return;

            badgeEl.textContent = key === todayKey ? 'امروز 🌸' : toPersianDigits(key.replace(/-/g, '/'));
            fullDateEl.textContent = formatJalaliReadable(key);

            const noteObj = appData.notes[key] || { title: '', content: '' };
            titleInput.value = noteObj.title || '';
            contentInput.value = noteObj.content || '';

            renderSavedNotesList();
        }

        function saveCurrentDayNote() {
            const key = getDateJalaliKey(selectedNoteDateObj);
            const title = document.getElementById('dailyNoteTitle').value.trim();
            const content = document.getElementById('dailyNoteContent').value.trim();

            if (!title && !content) {
                showToast('یادداشت خالی است 📝', 'ابتدا عنوان یا متن یادداشت را بنویسید.');
                return;
            }

            appData.notes[key] = {
                title,
                content,
                updatedAt: formatJalaliReadable(key)
            };
            saveData();
            updateTodayNotePreview();
            renderSavedNotesList();
            playSoftChime(650);
            showToast('یادداشت ذخیره شد 📔', 'دل‌نوشته این روز با موفقیت ثبت شد.');
        }

        function clearCurrentDayNote() {
            const key = getDateJalaliKey(selectedNoteDateObj);
            delete appData.notes[key];
            document.getElementById('dailyNoteTitle').value = '';
            document.getElementById('dailyNoteContent').value = '';
            saveData();
            updateTodayNotePreview();
            renderSavedNotesList();
            showToast('پاک شد 🗑️', 'یادداشت این روز حذف شد.', '🗑️');
        }

        function selectSavedNote(key) {
            const [jy, jm, jd] = key.split('-').map(Number);
            selectedNoteDateObj = jalaliToGregorian(jy, jm, jd);
            renderNoteEditor();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function renderSavedNotesList() {
            const container = document.getElementById('savedNotesList');
            if (!container) return;

            const keys = Object.keys(appData.notes).sort((a, b) => b.localeCompare(a));
            if (keys.length === 0) {
                container.innerHTML = `
                    <div class="bg-white/80 rounded-2xl p-5 text-center border border-dashed border-pinkSoft-300">
                        <p class="text-xs font-bold text-slateGray-600">هنوز هیچ یادداشتی ثبت نشده است 🌸</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = keys.map(key => {
                const item = appData.notes[key];
                return `
                    <div onclick="selectSavedNote('${key}')" class="cursor-pointer bg-white rounded-2xl p-3.5 border border-pinkSoft-200/70 shadow-card hover:border-pinkSoft-400 transition">
                        <div class="flex items-center justify-between gap-2 mb-1">
                            <span class="text-xs font-extrabold text-navyDeep-900 truncate">${escapeHTML(item.title || 'یادداشت بدون عنوان')}</span>
                            <span class="text-[10px] font-bold px-2 py-0.5 rounded-lg bg-pinkSoft-50 text-pinkSoft-600 shrink-0">${toPersianDigits(key.replace(/-/g, '/'))}</span>
                        </div>
                        <p class="text-xs text-slateGray-600 line-clamp-2 leading-relaxed">${escapeHTML(item.content || '')}</p>
                    </div>
                `;
            }).join('');
        }

        // ==========================================
        // ۷. منطق تقویم شمسی هوشمند و روزهای مهم
        // ==========================================
        function changeCalendarMonth(delta) {
            calViewMonth += delta;
            if (calViewMonth > 12) {
                calViewMonth = 1;
                calViewYear += 1;
            } else if (calViewMonth < 1) {
                calViewMonth = 12;
                calViewYear -= 1;
            }
            renderCalendar();
        }

        function resetCalendarToToday() {
            const freshToday = getTodayJalali();
            calViewYear = freshToday.jy;
            calViewMonth = freshToday.jm;
            selectedCalKey = formatJalaliKey(freshToday.jy, freshToday.jm, freshToday.jd);
            renderCalendar();
        }

        function selectCalendarDay(dateKey) {
            selectedCalKey = dateKey;
            renderCalendar();
        }

        function renderCalendar() {
            const titleEl = document.getElementById('calendarMonthTitle');
            const gridEl = document.getElementById('calendarDaysGrid');
            if (!titleEl || !gridEl) return;

            titleEl.textContent = `${JALALI_MONTHS[calViewMonth]} ${toPersianDigits(calViewYear)}`;

            const freshToday = getTodayJalali();
            const currentTodayKey = formatJalaliKey(freshToday.jy, freshToday.jm, freshToday.jd);

            // محاسبه روز هفته اولین روز ماه شمسی (۰ = شنبه ... ۶ = جمعه)
            const firstDayGregorian = jalaliToGregorian(calViewYear, calViewMonth, 1);
            const jsDay = firstDayGregorian.getDay(); // 0=Sunday ... 6=Saturday
            const startOffset = (jsDay + 1) % 7;

            const daysInMonth = getJalaliMonthLength(calViewYear, calViewMonth);

            // جمع‌آوری تاریخ‌هایی که رویداد مهم دارند
            const eventDateSet = new Set((appData.events || []).map(ev => ev.dateKey));

            let cellsHTML = '';

            // سلول‌های خالی ابتدای ماه برای تراز دقیق ستون‌های شنبه تا جمعه
            for (let i = 0; i < startOffset; i++) {
                cellsHTML += `<div class="h-11 rounded-xl"></div>`;
            }

            // رندر روزهای ماه
            for (let day = 1; day <= daysInMonth; day++) {
                const dateKey = formatJalaliKey(calViewYear, calViewMonth, day);
                const isPast = dateKey < currentTodayKey;
                const isToday = dateKey === currentTodayKey;
                const isSelected = dateKey === selectedCalKey;
                const hasEvent = eventDateSet.has(dateKey);

                let cellClasses = 'relative h-11 rounded-xl flex flex-col items-center justify-center text-xs font-bold transition active:scale-90 select-none ';

                if (isToday) {
                    cellClasses += 'bg-navyDeep-800 text-white shadow-navy ring-2 ring-pinkSoft-400 ';
                } else if (isPast) {
                    cellClasses += 'day-crossed ';
                } else {
                    cellClasses += 'bg-slateGray-50/80 text-navyDeep-900 hover:bg-pinkSoft-100 ';
                }

                if (isSelected && !isToday) {
                    cellClasses += 'ring-2 ring-pinkSoft-500 bg-pinkSoft-100/80 ';
                }

                cellsHTML += `
                    <button type="button" onclick="selectCalendarDay('${dateKey}')" class="${cellClasses}">
                        <span>${toPersianDigits(day)}</span>
                        ${hasEvent ? `<span class="w-1.5 h-1.5 rounded-full ${isToday ? 'bg-pinkSoft-300' : 'bg-pinkSoft-500'} mt-0.5"></span>` : ''}
                    </button>
                `;
            }

            gridEl.innerHTML = cellsHTML;
            renderImportantEvents();
        }

        function renderImportantEvents() {
            const labelEl = document.getElementById('selectedCalDateLabel');
            const listEl = document.getElementById('importantEventsList');
            if (!labelEl || !listEl) return;

            const freshToday = getTodayJalali();
            const currentTodayKey = formatJalaliKey(freshToday.jy, freshToday.jm, freshToday.jd);

            labelEl.textContent = selectedCalKey === currentTodayKey
                ? `تاریخ انتخاب‌شده: امروز (${formatJalaliReadable(selectedCalKey)})`
                : `تاریخ انتخاب‌شده: ${formatJalaliReadable(selectedCalKey)}`;

            const allEvents = appData.events || [];
            // نمایش رویدادهای تاریخ انتخابی در اولویت + سایر رویدادهای مهم این ماه
            const currentMonthPrefix = `${calViewYear}-${String(calViewMonth).padStart(2, '0')}-`;
            const selectedDayEvents = allEvents.filter(e => e.dateKey === selectedCalKey);
            const otherMonthEvents = allEvents
                .filter(e => e.dateKey !== selectedCalKey && e.dateKey.startsWith(currentMonthPrefix))
                .sort((a, b) => a.dateKey.localeCompare(b.dateKey));

            const combined = [...selectedDayEvents, ...otherMonthEvents];

            if (combined.length === 0) {
                listEl.innerHTML = `
                    <div class="p-4 rounded-2xl bg-slateGray-50 border border-dashed border-slateGray-200 text-center">
                        <p class="text-xs text-slateGray-600 font-medium">برای این تاریخ یا این ماه هنوز روز مهمی ثبت نشده است 🌟</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = combined.map(ev => {
                const isForSelected = ev.dateKey === selectedCalKey;
                return `
                    <div class="p-3 rounded-2xl border ${isForSelected ? 'bg-pinkSoft-50/70 border-pinkSoft-300' : 'bg-slateGray-50 border-slateGray-200'} flex items-center justify-between gap-2">
                        <div class="min-w-0 flex-1" onclick="selectCalendarDay('${ev.dateKey}')">
                            <div class="flex items-center gap-1.5 flex-wrap">
                                <span class="text-[10px] font-extrabold px-2 py-0.5 rounded-lg bg-navyDeep-800 text-white">
                                    ${toPersianDigits(ev.dateKey.replace(/-/g, '/'))}
                                </span>
                                <span class="text-[10px] font-bold px-2 py-0.5 rounded-lg bg-white text-pinkSoft-600 border border-pinkSoft-200">
                                    ${escapeHTML(ev.tag || 'یادآوری خاص ✨')}
                                </span>
                            </div>
                            <p class="text-xs font-extrabold text-navyDeep-900 mt-1.5 break-words">${escapeHTML(ev.title)}</p>
                        </div>
                        <div class="flex items-center gap-1 shrink-0">
                            <button type="button" onclick="openEditEventModal('${ev.id}')" aria-label="ویرایش رویداد"
                                class="p-1.5 rounded-xl text-slateGray-500 hover:text-navyDeep-900 hover:bg-white transition">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M16.862 4.487l1.687-1.688a1.875 1.875 0 112.652 2.652L10.582 16.07a4.5 4.5 0 01-1.897 1.13L6 18l.8-2.685a4.5 4.5 0 011.13-1.897l8.932-8.931z"/>
                                </svg>
                            </button>
                            <button type="button" onclick="deleteCalendarEvent('${ev.id}')" aria-label="حذف رویداد"
                                class="p-1.5 rounded-xl text-slateGray-500 hover:text-rose-600 hover:bg-white transition">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.74 9l-.346 9m-4.788 0L9.26 9m9.968-3.21c.342.052.682.107 1.022.166m-1.022-.165L18.16 19.673a2.25 2.25 0 01-2.244 2.077H8.084a2.25 2.25 0 01-2.244-2.077L4.772 5.79m14.456 0a48.108 48.108 0 00-3.478-.397m-12 .562c.34-.059.68-.114 1.022-.165m0 0a48.11 48.11 0 013.478-.397m7.5 0v-.916c0-1.18-.91-2.164-2.09-2.201a51.964 51.964 0 00-3.32 0c-1.18.037-2.09 1.022-2.09 2.201v.916m7.5 0a48.667 48.667 0 00-7.5 0"/>
                                </svg>
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function openEventModal() {
            document.getElementById('editEventId').value = '';
            document.getElementById('eventModalTitle').textContent = `ثبت روز مهم (${toPersianDigits(selectedCalKey.replace(/-/g, '/'))}) 🌟`;
            document.getElementById('eventTitleInput').value = '';
            document.getElementById('eventTagInput').value = 'جشن و شادی 🎂';
            document.getElementById('eventModal').classList.remove('hidden');
            setTimeout(() => document.getElementById('eventTitleInput').focus(), 100);
        }

        function openEditEventModal(eventId) {
            const ev = (appData.events || []).find(item => item.id === eventId);
            if (!ev) return;
            selectedCalKey = ev.dateKey;
            document.getElementById('editEventId').value = ev.id;
            document.getElementById('eventModalTitle').textContent = 'ویرایش روز مهم ✏️';
            document.getElementById('eventTitleInput').value = ev.title;
            document.getElementById('eventTagInput').value = ev.tag || 'یادآوری خاص ✨';
            document.getElementById('eventModal').classList.remove('hidden');
        }

        function closeEventModal() {
            document.getElementById('eventModal').classList.add('hidden');
        }

        function saveCalendarEvent(e) {
            e.preventDefault();
            const editId = document.getElementById('editEventId').value;
            const title = document.getElementById('eventTitleInput').value.trim();
            const tag = document.getElementById('eventTagInput').value;

            if (!title) return;

            if (!appData.events) appData.events = [];

            if (editId) {
                const idx = appData.events.findIndex(item => item.id === editId);
                if (idx !== -1) {
                    appData.events[idx] = { ...appData.events[idx], title, tag };
                }
                showToast('ویرایش شد 🌟', 'مناسبت تقویم به‌روزرسانی شد.');
            } else {
                appData.events.push({
                    id: 'ev_' + Date.now(),
                    dateKey: selectedCalKey,
                    title,
                    tag
                });
                showToast('روز مهم ثبت شد 🌟', 'در تقویم علامت‌گذاری شد.');
            }

            saveData();
            closeEventModal();
            renderCalendar();
        }

        function deleteCalendarEvent(eventId) {
            appData.events = (appData.events || []).filter(item => item.id !== eventId);
            saveData();
            renderCalendar();
            showToast('حذف شد 🗑️', 'مناسبت از تقویم پاک شد.', '🗑️');
        }

        // ==========================================
        // ۸. سیستم اعلان خارجی سیستم‌عامل + تقویم گوشی (.ics)
        // ==========================================
        async function dispatchExternalNotification(title, options = {}) {
            if (!('Notification' in window) || Notification.permission !== 'granted') {
                return false;
            }

            const notifOptions = {
                body: options.body || '',
                icon: CARROT_ICON_DATA_URI,
                badge: CARROT_ICON_DATA_URI,
                dir: 'rtl',
                lang: 'fa',
                vibrate: [200, 100, 200, 100, 250],
                requireInteraction: true,
                tag: options.tag || ('havij_' + Date.now()),
                data: options.data || {},
                actions: options.actions || []
            };

            try {
                // اولویت با Service Worker برای نمایش نوتیفیکیشن بومی در نوار بالای گوشی و پشتیبانی از دکمه‌ها
                const reg = swRegistration || (navigator.serviceWorker ? await navigator.serviceWorker.getRegistration() : null);
                if (reg && reg.showNotification) {
                    await reg.showNotification(title, notifOptions);
                    return true;
                }
            } catch (e) {}

            try {
                // روش جایگزین استاندارد مرورگر
                const n = new Notification(title, {
                    body: notifOptions.body,
                    icon: notifOptions.icon,
                    dir: 'rtl',
                    lang: 'fa',
                    tag: notifOptions.tag
                });
                n.onclick = () => {
                    window.focus();
                    n.close();
                };
                return true;
            } catch (err) {
                return false;
            }
        }

        function openNotifSettingsModal() {
            updateNotificationUI();
            document.getElementById('soundToggleInput').checked = appData.soundEnabled !== false;
            document.getElementById('eveningReminderInput').value = appData.eveningReminderTime || '21:00';
            document.getElementById('notifSettingsModal').classList.remove('hidden');
        }

        function closeNotifSettingsModal() {
            document.getElementById('notifSettingsModal').classList.add('hidden');
        }

        function toggleSoundSetting() {
            appData.soundEnabled = document.getElementById('soundToggleInput').checked;
            saveData();
            if (appData.soundEnabled) playSoftChime(600);
        }

        function saveEveningReminder() {
            appData.eveningReminderTime = document.getElementById('eveningReminderInput').value || '21:00';
            appData.eveningNotifiedToday = false;
            saveData();
            showToast('ذخیره شد ⏰', `یادآور شبانه هویج برای ساعت ${toPersianDigits(appData.eveningReminderTime)} تنظیم شد.`);
        }

        async function sendTestExternalNotification() {
            if ('Notification' in window && Notification.permission !== 'granted') {
                await requestNotificationPermission(true);
            }
            playCelebrationMelody();
            const sent = await dispatchExternalNotification('تست اعلان خارجی هویج‌پلن 🥕✨', {
                body: 'هورا! اعلان‌های خارجی روی گوشی شما فعال و آماده هستند 😍',
                tag: 'test-external-notif',
                actions: [
                    { action: 'open', title: 'ورود به برنامه 🌸' }
                ]
            });

            if (sent) {
                showToast('اعلان خارجی ارسال شد 📲', 'نوار اعلان‌های بالای گوشی خودت را چک کن!');
            } else {
                showToast('مجوز اعلان نیاز است 🔔', 'لطفاً ابتدا مجوز اعلان مرورگر را تایید کنید یا اپ را روی صفحه اصلی نصب کنید.');
            }
        }

        // ساخت فایل استاندارد تقویم گوشی (.ics) با زنگ هشدار بومی سیستم‌عامل (VALARM)
        function buildICSContent(tasksList) {
            const now = new Date();
            const pad = (n) => String(n).padStart(2, '0');
            const formatICSDate = (d) => `${d.getFullYear()}${pad(d.getMonth() + 1)}${pad(d.getDate())}T${pad(d.getHours())}${pad(d.getMinutes())}00`;

            let eventsBlock = '';
            tasksList.forEach(task => {
                if (!task.time) return;
                const [hh, mm] = task.time.split(':').map(Number);
                const start = new Date(now.getFullYear(), now.getMonth(), now.getDate(), hh, mm, 0);
                const end = new Date(start.getTime() + 30 * 60000);

                eventsBlock += [
                    'BEGIN:VEVENT',
                    `UID:${task.id}@havijplan.app`,
                    `DTSTAMP:${formatICSDate(now)}`,
                    `DTSTART:${formatICSDate(start)}`,
                    `DTEND:${formatICSDate(end)}`,
                    `SUMMARY:🥕 ${task.title}`,
                    `DESCRIPTION:${(task.note || 'برنامه روزانه در هویج‌پلن').replace(/\n/g, ' ')}`,
                    'BEGIN:VALARM',
                    'TRIGGER:-PT0M',
                    'ACTION:DISPLAY',
                    `DESCRIPTION:وقت انجام کار رسیده: ${task.title}`,
                    'END:VALARM',
                    'END:VEVENT'
                ].join('\r\n') + '\r\n';
            });

            return [
                'BEGIN:VCALENDAR',
                'VERSION:2.0',
                'PRODID:-//HavijPlan//Daily Planner//FA',
                'CALSCALE:GREGORIAN',
                eventsBlock.trim(),
                'END:VCALENDAR'
            ].join('\r\n');
        }

        function downloadICSFile(icsContent, filename) {
            const blob = new Blob([icsContent], { type: 'text/calendar;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            setTimeout(() => URL.revokeObjectURL(url), 1000);
        }

        function exportSingleTaskToICS(taskId) {
            const task = appData.daily.find(t => t.id === taskId);
            if (!task || !task.time) {
                showToast('ساعت مشخص نشده ⏰', 'ابتدا برای این کار یک ساعت انتخاب کن.');
                return;
            }
            const ics = buildICSContent([task]);
            downloadICSFile(ics, `havijplan-${task.id}.ics`);
            showToast('فایل تقویم گوشی آماده شد 📅', 'فایل دانلود شده را باز کن تا زنگ هشدار گوشی فعال شود!');
        }

        function exportAllTasksToICS() {
            const timedTasks = appData.daily.filter(t => !t.completed && t.time);
            if (timedTasks.length === 0) {
                showToast('کار زمان‌داری یافت نشد ⏰', 'کارهای انجام‌نشده امروزت باید ساعت داشته باشند.');
                return;
            }
            const ics = buildICSContent(timedTasks);
            downloadICSFile(ics, 'havijplan-today.ics');
            showToast('خروجی تقویم گوشی ساخته شد 📅', `${toPersianDigits(timedTasks.length)} کار زمان‌دار به تقویم گوشی اضافه می‌شود.`);
        }

        function updateNotificationUI() {
            const dot = document.getElementById('notifDot');
            const text = document.getElementById('notifBtnText');
            const modalPerm = document.getElementById('modalPermStatus');
            const modalSw = document.getElementById('modalSwStatus');

            if (modalSw) {
                modalSw.textContent = swRegistration ? 'سرویس‌ورکر فعال ✅' : 'حالت مرورگر فعال ⚡';
            }

            if (!('Notification' in window)) {
                text.textContent = 'تقویم و اعلان';
                dot.className = 'w-2 h-2 rounded-full bg-emerald-500';
                if (modalPerm) modalPerm.textContent = 'پشتیبانی از تقویم گوشی';
                return;
            }
            if (Notification.permission === 'granted') {
                text.textContent = 'اعلان فعال';
                dot.className = 'w-2 h-2 rounded-full bg-emerald-500';
                if (modalPerm) modalPerm.textContent = 'فعال و مجاز ✅';
            } else if (Notification.permission === 'denied') {
                text.textContent = 'اعلان مسدود';
                dot.className = 'w-2 h-2 rounded-full bg-rose-500';
                if (modalPerm) modalPerm.textContent = 'مسدود در تنظیمات ❌';
            } else {
                text.textContent = 'فعال‌سازی اعلان';
                dot.className = 'w-2 h-2 rounded-full bg-pinkSoft-400 animate-pulse';
                if (modalPerm) modalPerm.textContent = 'در انتظار تایید شما ⏳';
            }
        }

        async function requestNotificationPermission(isUserClick = false) {
            if (isUserClick) playSoftChime(520);
            if (!('Notification' in window)) {
                if (isUserClick) showToast('اعلان و تقویم آماده است 🔔', 'می‌توانید از خروجی تقویم گوشی برای زنگ هشدار استفاده کنید.');
                return;
            }
            if (Notification.permission === 'granted') {
                updateNotificationUI();
                if (isUserClick) showToast('اعلان‌های خارجی فعال هستند ✅', 'وقتی زمان هر کار برسه در نوار بالای گوشی پیام میاد!');
                return;
            }
            if (Notification.permission === 'default') {
                try {
                    const permission = await Notification.requestPermission();
                    updateNotificationUI();
                    if (permission === 'granted') {
                        showToast('هورا! اعلان خارجی فعال شد 🎉', 'نوتیفیکیشن‌ها در نوار بالای گوشی نمایش داده می‌شوند.');
                        dispatchExternalNotification('خوش اومدی به هویج‌پلن 🥕', {
                            body: 'اعلان‌های خارجی گوشی با موفقیت فعال شدند! ✨',
                            tag: 'welcome-notif'
                        });
                    }
                } catch (err) {}
            } else if (isUserClick && Notification.permission === 'denied') {
                showToast('اعلان در مرورگر مسدود است', 'از تنظیمات مرورگر (Site Settings > Notifications) اجازه ارسال اعلان را بدهید.');
            }
        }

        function playSoftChime(freq = 587.33) {
            if (appData && appData.soundEnabled === false) return;
            try {
                const AudioCtx = window.AudioContext || window.webkitAudioContext;
                if (!AudioCtx) return;
                const ctx = new AudioCtx();
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq, ctx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(freq * 1.25, ctx.currentTime + 0.18);
                gain.gain.setValueAtTime(0.08, ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.45);
                osc.connect(gain);
                gain.connect(ctx.destination);
                osc.start();
                osc.stop(ctx.currentTime + 0.45);
            } catch (e) {}
        }

        function playCelebrationMelody() {
            if (appData && appData.soundEnabled === false) return;
            const notes = [523.25, 659.25, 783.99, 1046.5];
            notes.forEach((n, idx) => {
                setTimeout(() => playSoftChime(n), idx * 140);
            });
        }

        let toastTimer = null;
        function showToast(title, message, icon = '🥕') {
            const toast = document.getElementById('inAppToast');
            document.getElementById('toastTitle').textContent = title;
            document.getElementById('toastMessage').textContent = message;
            document.getElementById('toastIcon').textContent = icon;
            toast.classList.remove('opacity-0', '-translate-y-10', 'pointer-events-none');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(hideToast, 5000);
        }

        function hideToast() {
            const toast = document.getElementById('inAppToast');
            toast.classList.add('opacity-0', '-translate-y-10', 'pointer-events-none');
        }

        function checkScheduledTasks() {
            const now = new Date();
            const currentHHMM = String(now.getHours()).padStart(2, '0') + ':' + String(now.getMinutes()).padStart(2, '0');

            appData.daily.forEach(task => {
                if (!task.completed && task.time === currentHHMM && !appData.notifiedIds.includes(task.id)) {
                    appData.notifiedIds.push(task.id);
                    saveData();

                    playSoftChime(659.25);
                    showToast(`⏰ یادآور ساعت ${toPersianDigits(task.time)}`, task.title, '⏰');

                    // ارسال اعلان خارجی به نوار بالای گوشی با دکمه‌های «انجام شد» و «۱۰ دقیقه بعد»
                    dispatchExternalNotification(`⏰ وقت کار رسیده (${toPersianDigits(task.time)})`, {
                        body: `${task.title}${task.note ? ' — ' + task.note : ''}`,
                        tag: 'task_' + task.id,
                        data: { taskId: task.id },
                        actions: [
                            { action: 'complete', title: 'انجام شد ✅' },
                            { action: 'snooze', title: '۱۰ دقیقه بعد ⏰' }
                        ]
                    });
                }
            });

            // بررسی یادآور شبانه هویج برای کارهای باقی‌مانده
            const eveningTime = appData.eveningReminderTime || '21:00';
            if (currentHHMM === eveningTime && !appData.eveningNotifiedToday) {
                const remaining = appData.daily.filter(t => !t.completed).length;
                if (remaining > 0) {
                    appData.eveningNotifiedToday = true;
                    saveData();
                    playSoftChime(523.25);
                    const msg = `هنوز ${toPersianDigits(remaining)} کار تا خورده شدن کامل هویج باقی مونده 🥕`;
                    showToast('یادآور شبانه هویج 🌙', msg, '🥕');
                    dispatchExternalNotification('یادآور شبانه هویج‌پلن 🥕🌙', {
                        body: msg,
                        tag: 'evening-carrot-reminder'
                    });
                }
            }
        }

        // ==========================================
        // ۹. راه‌اندازی اولیه صفحه
        // ==========================================
        window.addEventListener('DOMContentLoaded', () => {
            renderPersianDate();
            renderWeekFilter();
            updateNotificationUI();
            renderCalendar();
            renderNoteEditor();
            renderAll();

            // درخواست خودکار اجازه نوتیفیکیشن در همان ابتدای ورود کاربر
            setTimeout(() => {
                requestNotificationPermission(false);
            }, 600);

            checkScheduledTasks();
            setInterval(checkScheduledTasks, 10000);

            // بررسی مجدد زمان‌بندی به محض بازگشت کاربر به برنامه
            document.addEventListener('visibilitychange', () => {
                if (document.visibilityState === 'visible') {
                    checkScheduledTasks();
                }
            });
        });
    </script>
</body>
</html>
