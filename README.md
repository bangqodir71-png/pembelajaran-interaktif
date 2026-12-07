<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Petualangan Bahasa bersama Pak Guru - Kalimat Transitif & Intransitif</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font-Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts: Fredoka & Nunito -->
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;600;700&family=Nunito:wght@400;700;800&display=swap" rel="stylesheet">
    <!-- Canvas Confetti -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'fun-yellow': '#FFD166',
                        'fun-orange': '#FF9F1C',
                        'fun-pink': '#FF4081',
                        'fun-purple': '#7209B7',
                        'fun-blue': '#4CC9F0',
                        'fun-green': '#06D6A0',
                        'fun-light-bg': '#FFFDF0'
                    },
                    fontFamily: {
                        'fredoka': ['Fredoka', 'sans-serif'],
                        'nunito': ['Nunito', 'sans-serif']
                    }
                }
            }
        }
    </script>

    <style>
        body {
            font-family: 'Nunito', sans-serif;
            background-color: #FFFDF0;
            user-select: none;
        }

        h1, h2, h3, h4, .font-fredoka {
            font-family: 'Fredoka', cursive;
        }

        /* Animations */
        @keyframes bounce-slow {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-12px); }
        }

        @keyframes wave {
            0%, 100% { transform: rotate(0deg); }
            25% { transform: rotate(-15deg); }
            75% { transform: rotate(15deg); }
        }

        @keyframes pulse-grow {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .animate-bounce-slow {
            animation: bounce-slow 3s infinite ease-in-out;
        }

        .animate-wave {
            animation: wave 1.5s infinite ease-in-out;
            transform-origin: bottom center;
        }

        .animate-pulse-grow {
            animation: pulse-grow 2s infinite ease-in-out;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 10px;
        }
        ::-webkit-scrollbar-track {
            background: #FFF3C4;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb {
            background: #FF9F1C;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #E88900;
        }

        /* Card Shadow Styling */
        .card-pop {
            box-shadow: 0 8px 0px rgba(0,0,0,0.15);
            transition: all 0.2s ease;
        }
        .card-pop:hover {
            transform: translateY(-4px);
            box-shadow: 0 12px 0px rgba(0,0,0,0.15);
        }
        .card-pop:active {
            transform: translateY(2px);
            box-shadow: 0 4px 0px rgba(0,0,0,0.15);
        }

        .btn-orange {
            background-color: #FF9F1C;
            color: white;
            box-shadow: 0 5px 0 #D97A00;
        }
        .btn-orange:active {
            transform: translateY(4px);
            box-shadow: 0 1px 0 #D97A00;
        }

        .btn-green {
            background-color: #06D6A0;
            color: white;
            box-shadow: 0 5px 0 #049A73;
        }
        .btn-green:active {
            transform: translateY(4px);
            box-shadow: 0 1px 0 #049A73;
        }

        .btn-blue {
            background-color: #4CC9F0;
            color: white;
            box-shadow: 0 5px 0 #2899C1;
        }
        .btn-blue:active {
            transform: translateY(4px);
            box-shadow: 0 1px 0 #2899C1;
        }

        .btn-purple {
            background-color: #7209B7;
            color: white;
            box-shadow: 0 5px 0 #4C037D;
        }
        .btn-purple:active {
            transform: translateY(4px);
            box-shadow: 0 1px 0 #4C037D;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between overflow-x-hidden text-slate-800">

    <!-- HEADER / NAVIGATION BAR -->
    <header class="bg-fun-yellow border-b-4 border-amber-400 p-4 sticky top-0 z-50 shadow-md">
        <div class="max-w-6xl mx-auto flex flex-wrap justify-between items-center gap-3">
            <!-- Logo & Title -->
            <div class="flex items-center space-x-3 cursor-pointer" onclick="showTab('home')">
                <div class="bg-white p-2 rounded-2xl shadow border-2 border-amber-500 text-3xl">
                    ✏️
                </div>
                <div>
                    <h1 class="text-2xl md:text-3xl font-extrabold text-fun-purple tracking-wide drop-shadow-sm">
                        DUNIA KALIMAT
                    </h1>
                    <p class="text-xs md:text-sm font-bold text-amber-900">Belajar Bahasa Indonesia Ceria (MI/SD)</p>
                </div>
            </div>

            <!-- Navigation Buttons -->
            <nav class="flex flex-wrap gap-2 text-sm md:text-base">
                <button onclick="showTab('home')" id="nav-home" class="nav-btn bg-white hover:bg-amber-100 text-amber-900 font-bold py-2 px-4 rounded-xl border-2 border-amber-400 transition-all flex items-center gap-2">
                    <i class="fa-solid fa-house"></i> Beranda
                </button>
                <button onclick="showTab('materi')" id="nav-materi" class="nav-btn bg-white hover:bg-amber-100 text-amber-900 font-bold py-2 px-4 rounded-xl border-2 border-amber-400 transition-all flex items-center gap-2">
                    <i class="fa-solid fa-book-open"></i> Modul Ajar
                </button>
                <button onclick="showTab('game')" id="nav-game" class="nav-btn bg-white hover:bg-amber-100 text-amber-900 font-bold py-2 px-4 rounded-xl border-2 border-amber-400 transition-all flex items-center gap-2">
                    <i class="fa-solid fa-gamepad"></i> Mini Game
                </button>
                <button onclick="showTab('kuis')" id="nav-kuis" class="nav-btn bg-white hover:bg-amber-100 text-amber-900 font-bold py-2 px-4 rounded-xl border-2 border-amber-400 transition-all flex items-center gap-2">
                    <i class="fa-solid fa-star"></i> Kuis Interaktif
                </button>
            </nav>
        </div>
    </header>

    <!-- MAIN CONTAINER -->
    <main class="max-w-6xl mx-auto w-full p-4 md:p-6 flex-grow">

        <!-- PAK GURU BANNER / DIALOG BOX (ALWAYS AVAILABLE AT TOP) -->
        <section class="bg-white border-4 border-fun-blue rounded-3xl p-4 md:p-6 mb-6 shadow-xl relative overflow-hidden flex flex-col md:flex-row items-center gap-4">
            <div class="absolute -right-6 -bottom-6 w-32 h-32 bg-blue-100 rounded-full opacity-50 -z-0"></div>
            
            <!-- Mascot Pak Guru Container -->
            <div class="relative z-10 flex-shrink-0 text-center">
                <div class="w-28 h-28 md:w-32 md:h-32 bg-fun-yellow rounded-full border-4 border-fun-orange flex items-center justify-center shadow-md animate-bounce-slow mx-auto relative cursor-pointer" onclick="pakGuruSpeak('Halo anak pinter! Klik aku untuk mendengarkan sapaan dari Pak Guru Yaqin!')">
                    <!-- SVG Pak Guru Character -->
                    <svg class="w-24 h-24" viewBox="0 0 100 100">
                        <!-- Head -->
                        <circle cx="50" cy="45" r="30" fill="#FFDCB1" />
                        <!-- Hair -->
                        <path d="M 20 40 Q 50 10 80 40 Q 50 25 20 40" fill="#4A2E10" />
                        <!-- Glasses -->
                        <circle cx="38" cy="42" r="9" fill="none" stroke="#333" stroke-width="2.5" />
                        <circle cx="62" cy="42" r="9" fill="none" stroke="#333" stroke-width="2.5" />
                        <line x1="47" y1="42" x2="53" y2="42" stroke="#333" stroke-width="2.5" />
                        <!-- Eyes -->
                        <circle cx="38" cy="42" r="3" fill="#222" />
                        <circle cx="62" cy="42" r="3" fill="#222" />
                        <!-- Smile -->
                        <path d="M 40 58 Q 50 68 60 58" fill="none" stroke="#D32F2F" stroke-width="3" stroke-linecap="round" />
                        <!-- Peci / Songkok -->
                        <rect x="26" y="12" width="48" height="20" rx="4" fill="#222" />
                        <!-- Shirt Collar -->
                        <path d="M 35 75 L 50 85 L 65 75" fill="#FFF" stroke="#CCC" />
                        <path d="M 25 75 L 50 95 L 75 75" fill="#06D6A0" />
                        <!-- Tie -->
                        <polygon points="50,80 46,95 50,100 54,95" fill="#FF4081" />
                    </svg>
                    <!-- Animated hand waving -->
                    <div class="absolute -right-2 top-10 text-2xl animate-wave">👋</div>
                </div>
                <span class="inline-block bg-fun-purple text-white text-xs font-black px-3 py-1 rounded-full mt-2 shadow">Pak Guru Yaqin</span>
            </div>

            <!-- Dialogue Speech Bubble -->
            <div class="relative z-10 flex-grow bg-blue-50 border-2 border-fun-blue p-4 rounded-2xl shadow-inner w-full">
                <div class="flex justify-between items-center mb-1">
                    <h2 class="text-fun-purple font-extrabold text-lg flex items-center gap-2">
                        <i class="fa-solid fa-comment-dots text-fun-orange"></i> Pesan Pak Guru Yaqin:
                    </h2>
                    <button onclick="playGuruAudio()" class="text-xs bg-fun-blue hover:bg-blue-500 text-white font-bold py-1 px-3 rounded-full flex items-center gap-1 shadow transition-all">
                        <i class="fa-solid fa-volume-high"></i> Buka Suara
                    </button>
                </div>
                <p id="guru-text" class="text-slate-700 text-base md:text-lg font-bold leading-relaxed">
                    "Assalamu'alaikum anak-anak sholeh dan sholehah! Bersama Pak Guru Yaqin di Dunia Kalimat, yuk kita belajar tentang Kalimat Transitif dan Intransitif dengan gembira!"
                </p>
            </div>
        </section>

        <!-- TAB 1: HOME PAGE -->
        <section id="tab-home" class="tab-content space-y-6">
            <!-- Hero Welcome Card -->
            <div class="bg-gradient-to-r from-fun-yellow via-orange-300 to-fun-pink p-6 md:p-10 rounded-3xl text-center shadow-lg border-4 border-white relative overflow-hidden">
                <h2 class="text-3xl md:text-5xl font-extrabold text-white drop-shadow-md mb-4">
                    Pintar Bahasa Indonesia! 🌟
                </h2>
                <p class="text-white text-lg md:text-xl font-bold max-w-2xl mx-auto mb-6 drop-shadow">
                    Mengenal Objek dalam Kalimat: Kalimat Transitif (Butuh Objek) dan Intransitif (Tidak Butuh Objek).
                </p>
                <div class="flex flex-wrap justify-center gap-4">
                    <button onclick="showTab('materi')" class="btn-orange text-lg font-extrabold py-3 px-8 rounded-2xl transition-all flex items-center gap-2 card-pop">
                        <i class="fa-solid fa-rocket"></i> Mulai Belajar!
                    </button>
                    <button onclick="showTab('game')" class="btn-green text-lg font-extrabold py-3 px-8 rounded-2xl transition-all flex items-center gap-2 card-pop">
                        <i class="fa-solid fa-gamepad"></i> Main Game Kalimat
                    </button>
                </div>
            </div>

            <!-- Features Grid -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Modul -->
                <div onclick="showTab('materi')" class="bg-white border-4 border-fun-green rounded-3xl p-6 text-center card-pop cursor-pointer">
                    <div class="w-16 h-16 bg-emerald-100 text-fun-green rounded-2xl flex items-center justify-center text-3xl mx-auto mb-4 border-2 border-fun-green">
                        📖
                    </div>
                    <h3 class="text-2xl font-bold text-slate-800 mb-2">Modul Ajar Lengkap</h3>
                    <p class="text-slate-600 text-sm font-semibold">Materi mudah dipahami bersama Pak Guru Yaqin lengkap dengan struktur SPOK dan contoh kalimat!</p>
                </div>

                <!-- Mini Game -->
                <div onclick="showTab('game')" class="bg-white border-4 border-fun-orange rounded-3xl p-6 text-center card-pop cursor-pointer">
                    <div class="w-16 h-16 bg-amber-100 text-fun-orange rounded-2xl flex items-center justify-center text-3xl mx-auto mb-4 border-2 border-fun-orange">
                        🎮
                    </div>
                    <h3 class="text-2xl font-bold text-slate-800 mb-2">Game Sorot Objek</h3>
                    <p class="text-slate-600 text-sm font-semibold">Bantu Pak Guru Yaqin memisahkan kalimat yang membutuhkan objek dan yang tidak!</p>
                </div>

                <!-- Kuis -->
                <div onclick="showTab('kuis')" class="bg-white border-4 border-fun-purple rounded-3xl p-6 text-center card-pop cursor-pointer">
                    <div class="w-16 h-16 bg-purple-100 text-fun-purple rounded-2xl flex items-center justify-center text-3xl mx-auto mb-4 border-2 border-fun-purple">
                        🏆
                    </div>
                    <h3 class="text-2xl font-bold text-slate-800 mb-2">Kuis & Bintang</h3>
                    <p class="text-slate-600 text-sm font-semibold">Uji kemampuanmu, kumpulkan bintang emas, dan dapatkan piala keberhasilan!</p>
                </div>
            </div>
        </section>

        <!-- TAB 2: MODUL AJAR (MATERI LENGKAP) -->
        <section id="tab-materi" class="tab-content hidden space-y-6">
            <!-- Navigation Sub-Tabs -->
            <div class="flex flex-wrap gap-2 justify-center bg-amber-100 p-2 rounded-2xl border-2 border-amber-300">
                <button onclick="showSubMateri('sub-pengertian')" id="btn-sub-pengertian" class="sub-materi-btn bg-fun-orange text-white font-bold py-2 px-5 rounded-xl transition-all shadow">
                    1. Pengertian Dasar
                </button>
                <button onclick="showSubMateri('sub-transitif')" id="btn-sub-transitif" class="sub-materi-btn bg-white text-slate-700 font-bold py-2 px-5 rounded-xl transition-all hover:bg-orange-50">
                    2. Kalimat Transitif
                </button>
                <button onclick="showSubMateri('sub-intransitif')" id="btn-sub-intransitif" class="sub-materi-btn bg-white text-slate-700 font-bold py-2 px-5 rounded-xl transition-all hover:bg-orange-50">
                    3. Kalimat Intransitif
                </button>
                <button onclick="showSubMateri('sub-perbandingan')" id="btn-sub-perbandingan" class="sub-materi-btn bg-white text-slate-700 font-bold py-2 px-5 rounded-xl transition-all hover:bg-orange-50">
                    4. Tabel Beda & Ciri
                </button>
            </div>

            <!-- SUB MATERI 1: PENGERTIAN -->
            <div id="sub-pengertian" class="sub-materi-content bg-white border-4 border-fun-yellow rounded-3xl p-6 md:p-8 shadow-lg space-y-6">
                <div class="border-b-4 border-fun-yellow pb-4 flex items-center gap-3">
                    <span class="text-4xl">💡</span>
                    <div>
                        <h2 class="text-2xl md:text-3xl font-extrabold text-fun-purple">Unsur-Unsur Kalimat (S-P-O-K)</h2>
                        <p class="text-slate-600 font-bold">Sebelum mengenal Transitif & Intransitif, yuk ingat rumus ajaib ini!</p>
                    </div>
                </div>

                <p class="text-base md:text-lg text-slate-700 leading-relaxed font-semibold">
                    Kalimat yang lengkap biasanya memiliki susunan struktur. Yuk kenalan dengan kawan-kawan struktur kalimat:
                </p>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                    <div class="bg-red-50 border-3 border-red-400 p-4 rounded-2xl text-center">
                        <div class="bg-red-500 text-white font-black text-xl w-10 h-10 rounded-full flex items-center justify-center mx-auto mb-2">S</div>
                        <h4 class="font-bold text-red-700 text-lg">Subjek (S)</h4>
                        <p class="text-xs text-slate-600 mt-1 font-semibold">Pelaku atau orang yang melakukan kegiatan.<br><i>(Contoh: Budi, Ani, Kucing)</i></p>
                    </div>
                    <div class="bg-blue-50 border-3 border-blue-400 p-4 rounded-2xl text-center">
                        <div class="bg-blue-500 text-white font-black text-xl w-10 h-10 rounded-full flex items-center justify-center mx-auto mb-2">P</div>
                        <h4 class="font-bold text-blue-700 text-lg">Predikat (P)</h4>
                        <p class="text-xs text-slate-600 mt-1 font-semibold">Kata kerja / kegiatan yang dilakukan.<br><i>(Contoh: Membaca, Menulis, Tidur)</i></p>
                    </div>
                    <div class="bg-green-50 border-3 border-green-400 p-4 rounded-2xl text-center">
                        <div class="bg-green-500 text-white font-black text-xl w-10 h-10 rounded-full flex items-center justify-center mx-auto mb-2">O</div>
                        <h4 class="font-bold text-green-700 text-lg">Objek (O)</h4>
                        <p class="text-xs text-slate-600 mt-1 font-semibold">Benda / hal yang dikenai pekerjaan.<br><i>(Contoh: Buku, Roti, Bola)</i></p>
                    </div>
                    <div class="bg-purple-50 border-3 border-purple-400 p-4 rounded-2xl text-center">
                        <div class="bg-purple-500 text-white font-black text-xl w-10 h-10 rounded-full flex items-center justify-center mx-auto mb-2">K</div>
                        <h4 class="font-bold text-purple-700 text-lg">Keterangan (K)</h4>
                        <p class="text-xs text-slate-600 mt-1 font-semibold">Keterangan tempat atau waktu.<br><i>(Contoh: Di kelas, Pagi hari)</i></p>
                    </div>
                </div>

                <div class="bg-amber-50 border-2 border-amber-300 p-4 rounded-2xl flex items-center gap-4">
                    <span class="text-3xl">🔑</span>
                    <p class="text-amber-900 font-bold text-sm md:text-base">
                        <b>Kunci Utama:</b> Perbedaan Kalimat Transitif dan Intransitif terletak pada keberadaan <span class="text-green-600 underline decoration-2">OBJEK (O)</span>!
                    </p>
                </div>
            </div>

            <!-- SUB MATERI 2: TRANSITIF -->
            <div id="sub-transitif" class="sub-materi-content bg-white border-4 border-fun-green rounded-3xl p-6 md:p-8 shadow-lg space-y-6 hidden">
                <div class="border-b-4 border-fun-green pb-4 flex items-center gap-3">
                    <span class="text-4xl">🔴</span>
                    <div>
                        <h2 class="text-2xl md:text-3xl font-extrabold text-fun-green">Apa itu Kalimat Transitif?</h2>
                        <p class="text-slate-600 font-bold">Kalimat yang Wajib Memiliki Objek!</p>
                    </div>
                </div>

                <div class="bg-emerald-50 border-2 border-emerald-300 p-5 rounded-2xl space-y-3">
                    <h3 class="text-xl font-bold text-emerald-800 flex items-center gap-2">
                        <i class="fa-solid fa-circle-check"></i> Pengertian:
                    </h3>
                    <p class="text-slate-700 text-base md:text-lg font-medium leading-relaxed">
                        <b>Kalimat Transitif</b> adalah kalimat yang <b>memerlukan Objek (O)</b>. Jika objeknya dihilangkan, kalimat tersebut terasa menggantung atau kurang jelas artinya.
                    </p>
                </div>

                <!-- Interactive Examples -->
                <div class="space-y-4">
                    <h3 class="text-xl font-bold text-slate-800">Contoh-Contoh Kalimat Transitif:</h3>
                    
                    <!-- Example 1 -->
                    <div class="bg-slate-50 border-2 border-slate-200 p-4 rounded-2xl flex flex-col md:flex-row items-center justify-between gap-4 hover:border-fun-green transition-all">
                        <div class="space-y-1 text-center md:text-left">
                            <span class="text-2xl font-black text-emerald-600">"Ahmad membaca buku."</span>
                            <div class="flex flex-wrap gap-2 justify-center md:justify-start text-xs font-bold mt-2">
                                <span class="bg-red-100 text-red-700 px-3 py-1 rounded-full border border-red-300">S = Ahmad</span>
                                <span class="bg-blue-100 text-blue-700 px-3 py-1 rounded-full border border-blue-300">P = membaca</span>
                                <span class="bg-green-100 text-green-700 px-3 py-1 rounded-full border border-green-300">O = buku</span>
                            </div>
                        </div>
                        <button onclick="playTTS('Ahmad membaca buku')" class="btn-green text-sm font-bold py-2 px-4 rounded-xl flex items-center gap-2">
                            <i class="fa-solid fa-volume-high"></i> Dengar
                        </button>
                    </div>

                    <!-- Example 2 -->
                    <div class="bg-slate-50 border-2 border-slate-200 p-4 rounded-2xl flex flex-col md:flex-row items-center justify-between gap-4 hover:border-fun-green transition-all">
                        <div class="space-y-1 text-center md:text-left">
                            <span class="text-2xl font-black text-emerald-600">"Ibu memasak rendang di dapur."</span>
                            <div class="flex flex-wrap gap-2 justify-center md:justify-start text-xs font-bold mt-2">
                                <span class="bg-red-100 text-red-700 px-3 py-1 rounded-full border border-red-300">S = Ibu</span>
                                <span class="bg-blue-100 text-blue-700 px-3 py-1 rounded-full border border-blue-300">P = memasak</span>
                                <span class="bg-green-100 text-green-700 px-3 py-1 rounded-full border border-green-300">O = rendang</span>
                                <span class="bg-purple-100 text-purple-700 px-3 py-1 rounded-full border border-purple-300">K = di dapur</span>
                            </div>
                        </div>
                        <button onclick="playTTS('Ibu memasak rendang di dapur')" class="btn-green text-sm font-bold py-2 px-4 rounded-xl flex items-center gap-2">
                            <i class="fa-solid fa-volume-high"></i> Dengar
                        </button>
                    </div>
                </div>

                <!-- Tips -->
                <div class="bg-yellow-100 border-l-8 border-fun-orange p-4 rounded-r-2xl">
                    <p class="text-amber-900 font-bold text-sm">
                        💡 <b>Ciri Khas Predikat Transitif:</b> Biasanya menggunakan kata kerja berawalan <b>me-</b> (seperti: <i>memakan, menulis, menyapu, mencuci</i>).
                    </p>
                </div>
            </div>

            <!-- SUB MATERI 3: INTRANSITIF -->
            <div id="sub-intransitif" class="sub-materi-content bg-white border-4 border-fun-blue rounded-3xl p-6 md:p-8 shadow-lg space-y-6 hidden">
                <div class="border-b-4 border-fun-blue pb-4 flex items-center gap-3">
                    <span class="text-4xl">🔵</span>
                    <div>
                        <h2 class="text-2xl md:text-3xl font-extrabold text-fun-blue">Apa itu Kalimat Intransitif?</h2>
                        <p class="text-slate-600 font-bold">Kalimat yang Mandiri (Tanpa Objek!)</p>
                    </div>
                </div>

                <div class="bg-sky-50 border-2 border-sky-300 p-5 rounded-2xl space-y-3">
                    <h3 class="text-xl font-bold text-sky-800 flex items-center gap-2">
                        <i class="fa-solid fa-circle-check"></i> Pengertian:
                    </h3>
                    <p class="text-slate-700 text-base md:text-lg font-medium leading-relaxed">
                        <b>Kalimat Intransitif</b> adalah kalimat yang <b>TIDAK membutuhkan Objek (O)</b>. Kalimat ini sudah lengkap dan memiliki arti yang jelas meskipun hanya terdiri dari Subjek dan Predikat (S - P).
                    </p>
                </div>

                <!-- Interactive Examples -->
                <div class="space-y-4">
                    <h3 class="text-xl font-bold text-slate-800">Contoh-Contoh Kalimat Intransitif:</h3>
                    
                    <!-- Example 1 -->
                    <div class="bg-slate-50 border-2 border-slate-200 p-4 rounded-2xl flex flex-col md:flex-row items-center justify-between gap-4 hover:border-fun-blue transition-all">
                        <div class="space-y-1 text-center md:text-left">
                            <span class="text-2xl font-black text-sky-600">"Adik menangis."</span>
                            <div class="flex flex-wrap gap-2 justify-center md:justify-start text-xs font-bold mt-2">
                                <span class="bg-red-100 text-red-700 px-3 py-1 rounded-full border border-red-300">S = Adik</span>
                                <span class="bg-blue-100 text-blue-700 px-3 py-1 rounded-full border border-blue-300">P = menangis</span>
                                <span class="bg-gray-200 text-gray-600 px-3 py-1 rounded-full border border-gray-400">Tanpa Objek</span>
                            </div>
                        </div>
                        <button onclick="playTTS('Adik menangis')" class="btn-blue text-sm font-bold py-2 px-4 rounded-xl flex items-center gap-2">
                            <i class="fa-solid fa-volume-high"></i> Dengar
                        </button>
                    </div>

                    <!-- Example 2 -->
                    <div class="bg-slate-50 border-2 border-slate-200 p-4 rounded-2xl flex flex-col md:flex-row items-center justify-between gap-4 hover:border-fun-blue transition-all">
                        <div class="space-y-1 text-center md:text-left">
                            <span class="text-2xl font-black text-sky-600">"Burung terbang tinggi di udara."</span>
                            <div class="flex flex-wrap gap-2 justify-center md:justify-start text-xs font-bold mt-2">
                                <span class="bg-red-100 text-red-700 px-3 py-1 rounded-full border border-red-300">S = Burung</span>
                                <span class="bg-blue-100 text-blue-700 px-3 py-1 rounded-full border border-blue-300">P = terbang</span>
                                <span class="bg-purple-100 text-purple-700 px-3 py-1 rounded-full border border-purple-300">K = tinggi di udara</span>
                            </div>
                        </div>
                        <button onclick="playTTS('Burung terbang tinggi di udara')" class="btn-blue text-sm font-bold py-2 px-4 rounded-xl flex items-center gap-2">
                            <i class="fa-solid fa-volume-high"></i> Dengar
                        </button>
                    </div>
                </div>

                <!-- Tips -->
                <div class="bg-blue-100 border-l-8 border-fun-blue p-4 rounded-r-2xl">
                    <p class="text-blue-900 font-bold text-sm">
                        💡 <b>Ciri Khas Predikat Intransitif:</b> Biasanya menggunakan kata kerja berawalan <b>ber-</b> atau kata kerja asal (seperti: <i>berlari, tertawa, tidur, duduk, terbang</i>).
                    </p>
                </div>
            </div>

            <!-- SUB MATERI 4: TABEL BEDA -->
            <div id="sub-perbandingan" class="sub-materi-content bg-white border-4 border-fun-purple rounded-3xl p-6 md:p-8 shadow-lg space-y-6 hidden">
                <div class="border-b-4 border-fun-purple pb-4 flex items-center gap-3">
                    <span class="text-4xl">📊</span>
                    <div>
                        <h2 class="text-2xl md:text-3xl font-extrabold text-fun-purple">Ringkasan & Perbedaan Utama</h2>
                        <p class="text-slate-600 font-bold">Sekilas paham perbedaan kedua jenis kalimat!</p>
                    </div>
                </div>

                <!-- Table Comparison -->
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse rounded-2xl overflow-hidden shadow">
                        <thead>
                            <tr class="bg-fun-purple text-white text-base md:text-lg font-bold">
                                <th class="p-4">Pembeda</th>
                                <th class="p-4 bg-emerald-600">Kalimat Transitif</th>
                                <th class="p-4 bg-sky-600">Kalimat Intransitif</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200 text-sm md:text-base font-semibold text-slate-700">
                            <tr class="hover:bg-purple-50">
                                <td class="p-4 font-bold bg-slate-100">Kehadiran Objek</td>
                                <td class="p-4 text-emerald-700 font-bold">✅ WAJIB ADA OBJEK</td>
                                <td class="p-4 text-sky-700 font-bold">❌ TIDAK BISA DIPAKAIKAN OBJEK</td>
                            </tr>
                            <tr class="hover:bg-purple-50">
                                <td class="p-4 font-bold bg-slate-100">Pola Minimal</td>
                                <td class="p-4">Subjek + Predikat + Objek (S-P-O)</td>
                                <td class="p-4">Subjek + Predikat (S-P)</td>
                            </tr>
                            <tr class="hover:bg-purple-50">
                                <td class="p-4 font-bold bg-slate-100">Awalan Kata Kerja</td>
                                <td class="p-4">Sering berawalan <b>me-</b> (memukul, meminum)</td>
                                <td class="p-4">Sering berawalan <b>ber-</b>, <b>ter-</b>, atau tanpa awalan (berenang, tertawa, mandi)</td>
                            </tr>
                            <tr class="hover:bg-purple-50">
                                <td class="p-4 font-bold bg-slate-100">Contoh Sederhana</td>
                                <td class="p-4 bg-emerald-50">"Siti <u class="font-black">menulis surat</u>."</td>
                                <td class="p-4 bg-sky-50">"Siti <u class="font-black">tersenyum</u>."</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- TAB 3: MINI GAME INTERAKTIF -->
        <section id="tab-game" class="tab-content hidden space-y-6">
            <div class="bg-white border-4 border-fun-orange rounded-3xl p-6 shadow-lg text-center space-y-4">
                <div class="flex justify-between items-center bg-amber-100 p-4 rounded-2xl border-2 border-amber-300">
                    <div class="text-left">
                        <span class="text-xs font-bold text-amber-800 uppercase tracking-wider">Skor Game Anda</span>
                        <div id="game-score" class="text-3xl font-black text-fun-orange">0</div>
                    </div>
                    <div class="text-right">
                        <span class="text-xs font-bold text-amber-800 uppercase tracking-wider">Tingkat / Soal</span>
                        <div id="game-level" class="text-2xl font-black text-fun-purple">1 / 5</div>
                    </div>
                </div>

                <div class="py-4">
                    <span class="bg-amber-200 text-amber-900 font-extrabold text-sm px-4 py-1.5 rounded-full inline-block mb-3">
                        🎯 Misi Game: Tentukan Jenis Kalimat
                    </span>
                    <p class="text-slate-600 font-bold text-sm">Apakah kalimat di bawah ini membutuhkan Objek (Transitif) atau Tidak (Intransitif)?</p>
                </div>

                <!-- Display Sentence Card -->
                <div class="bg-amber-50 border-4 border-fun-orange p-8 rounded-3xl my-4 shadow-inner min-h-[140px] flex items-center justify-center">
                    <h3 id="game-sentence" class="text-2xl md:text-4xl font-black text-slate-800 leading-snug">
                        "Loading Soal..."
                    </h3>
                </div>

                <!-- Answer Choice Buttons -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 max-w-xl mx-auto pt-2">
                    <button onclick="checkGameAnswer('transitif')" class="btn-green p-5 rounded-2xl text-xl font-black flex items-center justify-center gap-3 card-pop">
                        <i class="fa-solid fa-link text-2xl"></i> TRANSITIF<br><span class="text-xs font-semibold">(Butuh Objek)</span>
                    </button>
                    <button onclick="checkGameAnswer('intransitif')" class="btn-blue p-5 rounded-2xl text-xl font-black flex items-center justify-center gap-3 card-pop">
                        <i class="fa-solid fa-unlink text-2xl"></i> INTRANSITIF<br><span class="text-xs font-semibold">(Tanpa Objek)</span>
                    </button>
                </div>

                <!-- Game Feedback area -->
                <div id="game-feedback" class="hidden p-4 rounded-2xl font-bold text-lg animate-bounce-slow"></div>
            </div>
        </section>

        <!-- TAB 4: KUIS INTERAKTIF & EVALUASI -->
        <section id="tab-kuis" class="tab-content hidden space-y-6">
            <div class="bg-white border-4 border-fun-purple rounded-3xl p-6 md:p-8 shadow-lg space-y-6">
                <!-- Quiz Header -->
                <div class="flex flex-wrap justify-between items-center border-b-4 border-purple-100 pb-4 gap-2">
                    <div>
                        <h2 class="text-2xl md:text-3xl font-extrabold text-fun-purple">Kuis Evaluasi Pintar</h2>
                        <p class="text-slate-600 font-bold text-sm">Uji pemahamanmu tentang Kalimat Transitif & Intransitif</p>
                    </div>
                    <div class="bg-purple-100 px-4 py-2 rounded-2xl border border-purple-300 text-center">
                        <span class="text-xs font-bold text-purple-700">Soal Ke</span>
                        <div id="quiz-progress" class="text-xl font-black text-fun-purple">1 dari 5</div>
                    </div>
                </div>

                <!-- Quiz Container -->
                <div id="quiz-container" class="space-y-6">
                    <!-- Question Box -->
                    <div class="bg-purple-50 border-2 border-purple-200 p-6 rounded-2xl">
                        <h3 id="quiz-question" class="text-xl md:text-2xl font-bold text-slate-800 leading-snug">
                            Loading pertanyaan...
                        </h3>
                    </div>

                    <!-- Options Grid -->
                    <div id="quiz-options" class="grid grid-cols-1 gap-3">
                        <!-- Options generated dynamically -->
                    </div>
                </div>

                <!-- Quiz Result Screen (Hidden by default) -->
                <div id="quiz-result" class="hidden text-center space-y-6 py-6">
                    <div class="w-28 h-28 bg-yellow-100 text-fun-yellow rounded-full flex items-center justify-center text-6xl mx-auto border-4 border-fun-yellow shadow-lg animate-pulse-grow">
                        🏆
                    </div>
                    <div>
                        <h2 class="text-3xl font-extrabold text-fun-purple">Selamat! Kuis Selesai!</h2>
                        <p class="text-slate-600 font-bold mt-1">Inilah hasil perjuangan belajarmu hari ini:</p>
                    </div>
                    
                    <div class="bg-amber-50 border-2 border-amber-300 max-w-sm mx-auto p-6 rounded-3xl shadow-inner space-y-2">
                        <span class="text-slate-500 font-bold text-sm">SKOR AKHIR</span>
                        <div id="quiz-final-score" class="text-5xl font-black text-fun-orange">100</div>
                        <p id="quiz-message" class="text-fun-green font-extrabold text-lg pt-2">Hebat Sekali! Kamu Master Kalimat!</p>
                    </div>

                    <button onclick="resetQuiz()" class="btn-purple text-lg font-bold py-3 px-8 rounded-2xl transition-all card-pop">
                        <i class="fa-solid fa-rotate-right"></i> Coba Kuis Lagi
                    </button>
                </div>
            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-amber-200 border-t-4 border-amber-400 py-4 px-6 text-center text-amber-900 font-bold text-xs md:text-sm mt-8">
        <p>Aplikasi Edukasi Madrasah Ibtidaiyah (MI) - Bahasa Indonesia Kelas 4</p>
        <p class="text-amber-800 font-semibold mt-1">Dirancang Ceria, Ramah Anak, dan Interaktif 🚀</p>
    </footer>

    <!-- JAVASCRIPT LOGIC -->
    <script>
        /* ==========================================================================
           AUDIO SYNTHESIZER (WEB AUDIO API)
           ========================================================================== */
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        let audioCtx = null;

        function initAudio() {
            if (!audioCtx) {
                audioCtx = new AudioContext();
            }
        }

        // Play pleasant sound effect
        function playSound(type) {
            try {
                initAudio();
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.connect(gain);
                gain.connect(audioCtx.destination);

                const now = audioCtx.currentTime;

                if (type === 'correct') {
                    // Happy chord melody
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(523.25, now); // C5
                    osc.frequency.setValueAtTime(659.25, now + 0.1); // E5
                    osc.frequency.setValueAtTime(783.99, now + 0.2); // G5
                    gain.gain.setValueAtTime(0.3, now);
                    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.5);
                    osc.start(now);
                    osc.stop(now + 0.5);
                } else if (type === 'wrong') {
                    // Low error buzz
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(180, now);
                    osc.frequency.setValueAtTime(130, now + 0.15);
                    gain.gain.setValueAtTime(0.3, now);
                    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.4);
                    osc.start(now);
                    osc.stop(now + 0.4);
                } else if (type === 'click') {
                    // Pop click sound
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(400, now);
                    gain.gain.setValueAtTime(0.2, now);
                    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.1);
                    osc.start(now);
                    osc.stop(now + 0.1);
                } else if (type === 'win') {
                    // Fanfare sound
                    const freqs = [400, 500, 600, 800];
                    freqs.forEach((f, index) => {
                        const o = audioCtx.createOscillator();
                        const g = audioCtx.createGain();
                        o.connect(g);
                        g.connect(audioCtx.destination);
                        o.frequency.setValueAtTime(f, now + index * 0.12);
                        g.gain.setValueAtTime(0.2, now + index * 0.12);
                        g.gain.exponentialRampToValueAtTime(0.01, now + index * 0.12 + 0.25);
                        o.start(now + index * 0.12);
                        o.stop(now + index * 0.12 + 0.25);
                    });
                }
            } catch (e) {
                console.log("Audio Web API Error:", e);
            }
        }

        /* ==========================================================================
           SPEECH SYNTHESIS (TTS) FOR PAK GURU
           ========================================================================== */
        function pakGuruSpeak(text) {
            playSound('click');
            document.getElementById('guru-text').innerText = `"${text}"`;
            
            if ('speechSynthesis' in window) {
                window.speechSynthesis.cancel(); // Stop any active speech
                const utterance = new SpeechSynthesisUtterance(text);
                utterance.lang = 'id-ID';
                utterance.rate = 0.9; // Slightly slower for primary kids
                utterance.pitch = 1.1; // Friendly warm pitch
                window.speechSynthesis.speak(utterance);
            }
        }

        function playGuruAudio() {
            const currentText = document.getElementById('guru-text').innerText;
            pakGuruSpeak(currentText.replace(/"/g, ''));
        }

        function playTTS(text) {
            playSound('click');
            if ('speechSynthesis' in window) {
                window.speechSynthesis.cancel();
                const utterance = new SpeechSynthesisUtterance(text);
                utterance.lang = 'id-ID';
                utterance.rate = 0.85;
                window.speechSynthesis.speak(utterance);
            }
        }

        /* ==========================================================================
           NAVIGATION & TABS
           ========================================================================== */
        function showTab(tabId) {
            playSound('click');
            // Hide all tabs
            document.querySelectorAll('.tab-content').forEach(tab => {
                tab.classList.add('hidden');
            });

            // Show selected tab
            document.getElementById(`tab-${tabId}`).classList.remove('hidden');

            // Update Nav buttons styling
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('bg-fun-orange', 'text-white');
                btn.classList.add('bg-white', 'text-amber-900');
            });
            const activeBtn = document.getElementById(`nav-${tabId}`);
            if (activeBtn) {
                activeBtn.classList.remove('bg-white', 'text-amber-900');
                activeBtn.classList.add('bg-fun-orange', 'text-white');
            }

            // Update Pak Guru Greeting based on tab
            if (tabId === 'home') {
                pakGuruSpeak("Assalamu'alaikum! Selamat datang di Dunia Kalimat bersama Pak Guru Yaqin. Pilih menu di atas untuk berpetualang ya!");
            } else if (tabId === 'materi') {
                pakGuruSpeak("Di Modul Ajar ini, Pak Guru Yaqin akan mengajakmu mempelajari rahasia Kalimat Transitif dan Intransitif!");
            } else if (tabId === 'game') {
                pakGuruSpeak("Ayo bermain Mini Game! Bantu Pak Guru Yaqin menebak mana kalimat yang butuh Objek dan yang tidak!");
                initGame();
            } else if (tabId === 'kuis') {
                pakGuruSpeak("Saatnya Uji Kemampuanmu! Kerjakan Kuis dan dapatkan Skor Emas!");
                initQuiz();
            }
        }

        function showSubMateri(subId) {
            playSound('click');
            document.querySelectorAll('.sub-materi-content').forEach(sub => sub.classList.add('hidden'));
            document.querySelectorAll('.sub-materi-btn').forEach(btn => {
                btn.classList.remove('bg-fun-orange', 'text-white');
                btn.classList.add('bg-white', 'text-slate-700');
            });

            document.getElementById(subId).classList.remove('hidden');
            const activeBtn = document.getElementById(`btn-${subId}`);
            activeBtn.classList.remove('bg-white', 'text-slate-700');
            activeBtn.classList.add('bg-fun-orange', 'text-white');
        }

        /* ==========================================================================
           MINI GAME LOGIC
           ========================================================================== */
        const gameData = [
            { sentence: "Rani menyapu halaman rumah.", type: "transitif", detail: "Ada Objek: 'halaman rumah'" },
            { sentence: "Burung gereja berkicau gembira.", type: "intransitif", detail: "Tanpa Objek! ('gembira' adalah keterangan)" },
            { sentence: "Budi meminum susu hangat.", type: "transitif", detail: "Ada Objek: 'susu hangat'" },
            { sentence: "Adik tertawa terbahak-bahak.", type: "intransitif", detail: "Tanpa Objek! (Hanya Subjek & Predikat)" },
            { sentence: "Ibu memotong sayur kangkung.", type: "transitif", detail: "Ada Objek: 'sayur kangkung'" },
            { sentence: "Ikan berenang di kolam.", type: "intransitif", detail: "Tanpa Objek! ('di kolam' adalah keterangan tempat)" }
        ];

        let gameCurrentIndex = 0;
        let gameScore = 0;

        function initGame() {
            gameCurrentIndex = 0;
            gameScore = 0;
            document.getElementById('game-score').innerText = gameScore;
            loadGameQuestion();
        }

        function loadGameQuestion() {
            if (gameCurrentIndex >= gameData.length) {
                // Game Finished
                playSound('win');
                confetti({ particleCount: 100, spread: 70, origin: { y: 0.6 } });
                pakGuruSpeak(`Hebat sekali! Game selesai dengan skor total ${gameScore}! Kamu anak yang cerdas!`);
                document.getElementById('game-sentence').innerText = "🎉 Game Selesai! Kamu Luar Biasa!";
                document.getElementById('game-feedback').className = "p-4 rounded-2xl font-bold text-lg bg-emerald-100 text-emerald-800 text-center";
                document.getElementById('game-feedback').innerText = `Skor Akhir: ${gameScore} / ${gameData.length * 20}`;
                document.getElementById('game-feedback').classList.remove('hidden');
                return;
            }

            document.getElementById('game-feedback').classList.add('hidden');
            const current = gameData[gameCurrentIndex];
            document.getElementById('game-sentence').innerText = `"${current.sentence}"`;
            document.getElementById('game-level').innerText = `${gameCurrentIndex + 1} / ${gameData.length}`;
        }

        function checkGameAnswer(userChoice) {
            const current = gameData[gameCurrentIndex];
            const feedbackEl = document.getElementById('game-feedback');
            feedbackEl.classList.remove('hidden');

            if (userChoice === current.type) {
                playSound('correct');
                gameScore += 20;
                document.getElementById('game-score').innerText = gameScore;
                feedbackEl.className = "p-4 rounded-2xl font-bold text-lg bg-emerald-100 text-emerald-800 text-center border-2 border-emerald-400";
                feedbackEl.innerHTML = `✅ <b>BENAR!</b> ${current.detail}`;
                pakGuruSpeak("Jawabanmu tepat sekali! Pak Guru Yaqin bangga padamu!");
            } else {
                playSound('wrong');
                feedbackEl.className = "p-4 rounded-2xl font-bold text-lg bg-rose-100 text-rose-800 text-center border-2 border-rose-400";
                feedbackEl.innerHTML = `❌ <b>KURANG TEPAT!</b> Kalimat ini adalah <b>${current.type.toUpperCase()}</b>. (${current.detail})`;
                pakGuruSpeak("Sabar ya, mari perhatikan lagi bersama Pak Guru Yaqin apakah ada objeknya!");
            }

            // Move to next question after delay
            setTimeout(() => {
                gameCurrentIndex++;
                loadGameQuestion();
            }, 2500);
        }

        /* ==========================================================================
           KUIS INTERAKTIF LOGIC
           ========================================================================== */
        const quizQuestions = [
            {
                q: "Kalimat yang MEMBUTHUKAN Objek disebut kalimat...",
                options: ["Kalimat Transitif", "Kalimat Intransitif", "Kalimat Pasif", "Kalimat Tanya"],
                answer: 0,
                explain: "Kalimat Transitif wajib memiliki Objek agar maknanya lengkap."
            },
            {
                q: "Manakah di bawah ini yang merupakan contoh Kalimat Transitif?",
                options: ["Adik tidur nyenyak.", "Ibu mencuci piring.", "Kucing berlari cepat.", "Bapak tertawa."],
                answer: 1,
                explain: "'Ibu mencuci piring' memiliki Objek yaitu 'piring'."
            },
            {
                q: "Kalimat 'Ahmad menangis di kamar' termasuk jenis kalimat...",
                options: ["Transitif", "Intransitif", "Perintah", "Majemuk"],
                answer: 1,
                explain: "Kalimat tersebut Intransitif karena tidak ada Objek ('di kamar' adalah Keterangan Tempat)."
            },
            {
                q: "Predikat pada kalimat Transitif umumnya menggunakan kata kerja berawalan...",
                options: ["ber-", "ter-", "me-", "di-"],
                answer: 2,
                explain: "Kata kerja Transitif biasanya berawalan 'me-' seperti membaca, memakan, menulis."
            },
            {
                q: "Struktur kalimat 'Siti membaca buku di perpustakaan' adalah...",
                options: ["S - P", "S - P - K", "S - P - O - K", "S - O - P"],
                answer: 2,
                explain: "Siti (S), membaca (P), buku (O), di perpustakaan (K)."
            }
        ];

        let quizCurrentIndex = 0;
        let quizScore = 0;

        function initQuiz() {
            quizCurrentIndex = 0;
            quizScore = 0;
            document.getElementById('quiz-container').classList.remove('hidden');
            document.getElementById('quiz-result').classList.add('hidden');
            loadQuizQuestion();
        }

        function loadQuizQuestion() {
            const q = quizQuestions[quizCurrentIndex];
            document.getElementById('quiz-progress').innerText = `${quizCurrentIndex + 1} dari ${quizQuestions.length}`;
            document.getElementById('quiz-question').innerText = `${quizCurrentIndex + 1}. ${q.q}`;

            const optionsContainer = document.getElementById('quiz-options');
            optionsContainer.innerHTML = '';

            q.options.forEach((opt, idx) => {
                const btn = document.createElement('button');
                btn.className = "w-full text-left p-4 rounded-2xl border-2 border-slate-200 hover:border-fun-purple bg-white hover:bg-purple-50 font-bold text-slate-700 transition-all card-pop text-base md:text-lg flex items-center justify-between";
                btn.innerHTML = `<span>${opt}</span> <i class="fa-regular fa-circle text-purple-300"></i>`;
                btn.onclick = () => checkQuizAnswer(idx, btn);
                optionsContainer.appendChild(btn);
            });
        }

        function checkQuizAnswer(selectedIdx, btnEl) {
            const q = quizQuestions[quizCurrentIndex];
            const allBtns = document.getElementById('quiz-options').children;

            // Disable all option buttons
            for (let b of allBtns) {
                b.disabled = true;
                b.classList.remove('hover:bg-purple-50', 'card-pop');
            }

            if (selectedIdx === q.answer) {
                playSound('correct');
                quizScore += 20;
                btnEl.className = "w-full text-left p-4 rounded-2xl border-2 border-emerald-500 bg-emerald-100 font-bold text-emerald-800 text-base md:text-lg flex items-center justify-between";
                btnEl.innerHTML = `<span>${q.options[selectedIdx]}</span> <i class="fa-solid fa-circle-check text-emerald-600 text-xl"></i>`;
                pakGuruSpeak("Jawaban kuis kamu Benar! Luar biasa pintar!");
            } else {
                playSound('wrong');
                btnEl.className = "w-full text-left p-4 rounded-2xl border-2 border-rose-500 bg-rose-100 font-bold text-rose-800 text-base md:text-lg flex items-center justify-between";
                btnEl.innerHTML = `<span>${q.options[selectedIdx]}</span> <i class="fa-solid fa-circle-xmark text-rose-600 text-xl"></i>`;
                
                // Highlight correct answer
                const correctBtn = allBtns[q.answer];
                correctBtn.className = "w-full text-left p-4 rounded-2xl border-2 border-emerald-500 bg-emerald-50 font-bold text-emerald-800 text-base md:text-lg flex items-center justify-between";
                pakGuruSpeak("Jawabanmu belum tepat, tapi tidak apa-apa! Belajar lagi bersama Pak Guru Yaqin ya!");
            }

            setTimeout(() => {
                quizCurrentIndex++;
                if (quizCurrentIndex < quizQuestions.length) {
                    loadQuizQuestion();
                } else {
                    finishQuiz();
                }
            }, 2000);
        }

        function finishQuiz() {
            playSound('win');
            confetti({ particleCount: 150, spread: 80, origin: { y: 0.5 } });

            document.getElementById('quiz-container').classList.add('hidden');
            document.getElementById('quiz-result').classList.remove('hidden');

            document.getElementById('quiz-final-score').innerText = quizScore;

            const msgEl = document.getElementById('quiz-message');
            if (quizScore >= 80) {
                msgEl.innerText = "🌟 Bintang Tiga! Kamu Sangat Cerdas & Memahami Materi!";
                pakGuruSpeak(`Selamat! Skor kamu ${quizScore}! Kamu mendapatkan predikat Bintang Tiga dari Pak Guru Yaqin!`);
            } else if (quizScore >= 60) {
                msgEl.innerText = "👍 Bagus Sekali! Teruskan Belajarmu!";
                pakGuruSpeak(`Skor kamu ${quizScore}. Sudah bagus, yuk pelajari lagi supaya dapat nilai 100!`);
            } else {
                msgEl.innerText = "💪 Jangan Patah Semangat! Mari Baca Modul dan Coba Lagi!";
                pakGuruSpeak("Jangan berkecil hati ya. Mari baca modulnya lagi bersama Pak Guru Yaqin!");
            }
        }

        function resetQuiz() {
            initQuiz();
        }

        // Initialize App on Window Load
        window.onload = function() {
            showTab('home');
        };
    </script>
</body>
</html>
