<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Penganalisis Audio Smaart Web - Alat Profesional</title>
    <!-- Tailwind CSS untuk reka bentuk moden -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome untuk ikon industri pro audio -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Gaya visual tersuai menyamai perisian penganalisis audio fizikal */
        body {
            background-color: #0b0d10;
            color: #f1f5f9;
            font-family: 'Courier New', Courier, monospace;
        }
        .panel-pro {
            background-color: #12161c;
            border: 1px solid #1e293b;
        }
        .input-pro {
            background-color: #080a0d;
            border: 1px solid #334155;
            color: #f8fafc;
        }
        .input-pro:focus {
            border-color: #3b82f6;
            outline: none;
        }
        canvas {
            image-rendering: pixelated;
        }
    </style>
</head>
<body class="h-screen flex flex-col overflow-hidden">

    <!-- BAR NAVIGASI ATAS -->
    <header class="panel-pro border-b border-slate-800 px-4 py-2 flex items-center justify-between z-10">
        <div class="flex items-center space-x-3">
            <div class="w-3 h-3 bg-red-500 rounded-full animate-pulse"></div>
            <h1 class="text-sm md:text-base font-bold tracking-wider text-green-400">
                <i class="fa-solid fa-wave-square mr-2"></i>Penganalisis Smaart Web <span class="text-xs text-slate-500 font-normal">Edisi Pro</span>
            </h1>
        </div>
        
        <!-- Status Parameter Utama -->
        <div class="flex items-center space-x-4 md:space-x-6 text-[10px] md:text-xs text-slate-400">
            <div class="hidden sm:block">Kadar Sampel: <span id="status-sr" class="text-blue-400 font-bold">-- kHz</span></div>
            <div>Saiz FFT: <span id="status-fft" class="text-yellow-400 font-bold">--</span></div>
            <div>Sela Masa (Delay): <span id="status-delay" class="text-pink-400 font-bold">0.00 ms</span></div>
            <div class="flex items-center">
                <span class="mr-1.5 hidden md:inline">Status:</span>
                <span id="status-indicator" class="px-2 py-0.5 rounded bg-slate-700 text-white font-bold uppercase text-[9px]">Sedia</span>
            </div>
        </div>
    </header>

    <!-- BANNER PERINGATAN IFRAME (DIPAPARKAN SECARA DINAMIK JIKA TERDAPAT SEKATAN) -->
    <div id="iframe-warning-banner" class="bg-amber-950/80 border-b border-amber-500/30 px-4 py-2 flex flex-col sm:flex-row items-center justify-between text-xs text-amber-200 hidden z-20">
        <div class="flex items-center space-x-2 mb-2 sm:mb-0">
            <i class="fa-solid fa-triangle-exclamation text-amber-500 text-sm animate-bounce"></i>
            <span><strong>Amaran Akses:</strong> Aplikasi dijalankan di dalam Iframe (Google Apps Script). Ini menyekat mikrofon pada HP Anda.</span>
        </div>
        <div class="flex space-x-2">
            <button onclick="salinLinkLangsung()" class="bg-amber-600 hover:bg-amber-500 text-black font-bold px-3 py-1 rounded transition flex items-center space-x-1">
                <i class="fa-solid fa-copy"></i>
                <span>Salin Pautan Asal</span>
            </button>
            <button onclick="tunjukkanPanduanHP()" class="bg-slate-800 hover:bg-slate-700 text-white px-3 py-1 rounded transition">
                Panduan HP
            </button>
        </div>
    </div>

    <!-- KANDUNGAN UTAMA -->
    <main class="flex-1 flex flex-col lg:flex-row overflow-hidden">
        
        <!-- PANEL KAWALAN KIRI -->
        <section class="w-full lg:w-80 panel-pro lg:border-r border-slate-800 flex flex-col justify-between overflow-y-auto p-4 space-y-4">
            
            <div class="space-y-4">
                <!-- INPUT AUDIO -->
                <div class="panel-pro p-3 rounded border border-slate-700/50">
                    <h2 class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-2 border-b border-slate-800 pb-1">
                        <i class="fa-solid fa-microphone mr-1.5"></i> Input Audio
                    </h2>
                    <button id="btn-mic-init" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-2 px-3 rounded text-xs transition duration-150 flex items-center justify-center space-x-2">
                        <i class="fa-solid fa-power-off"></i>
                        <span>Aktifkan Mikrofon</span>
                    </button>
                    <div id="mic-status-msg" class="text-[10px] text-slate-500 mt-1.5 text-center italic">Sila benarkan akses mikrofon peranti anda.</div>
                </div>

                <!-- PENJANA ISYARAT (SIGNAL GENERATOR) -->
                <div class="panel-pro p-3 rounded border border-slate-700/50">
                    <h2 class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-2 border-b border-slate-800 pb-1">
                        <i class="fa-solid fa-circle-play mr-1.5"></i> Penjana Isyarat
                    </h2>
                    <div class="space-y-2.5">
                        <div>
                            <label class="text-[10px] text-slate-400">Jenis Isyarat</label>
                            <select id="gen-type" class="w-full input-pro text-xs rounded p-1.5 mt-1">
                                <option value="pink">Pink Noise (Ujian Akustik)</option>
                                <option value="white">White Noise</option>
                                <option value="sine">Gelombang Sinus (1kHz)</option>
                            </select>
                        </div>
                        <div>
                            <div class="flex justify-between text-[10px] text-slate-400">
                                <span>Tahap Kelantangan</span>
                                <span id="val-volume">-20 dB</span>
                            </div>
                            <input type="range" id="gen-volume" min="-60" max="0" value="-20" class="w-full mt-1 accent-green-500">
                        </div>
                        <button id="btn-gen-toggle" class="w-full bg-slate-700 hover:bg-slate-600 text-white font-bold py-1.5 px-3 rounded text-xs transition">
                            Mulakan Penjana
                        </button>
                    </div>
                </div>

                <!-- MOD ANALISIS -->
                <div class="panel-pro p-3 rounded border border-slate-700/50">
                    <h2 class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-2 border-b border-slate-800 pb-1">
                        <i class="fa-solid fa-sliders mr-1.5"></i> Mod Analisis
                    </h2>
                    <div class="grid grid-cols-2 gap-2">
                        <button id="mode-rta" class="py-2 px-1 text-xs font-bold rounded border bg-blue-900 border-blue-500 text-white">
                            RTA & Spektrogram
                        </button>
                        <button id="mode-tf" class="py-2 px-1 text-xs font-bold rounded border border-slate-700 text-slate-400 hover:border-slate-500">
                            Transfer Function
                        </button>
                    </div>
                </div>

                <!-- TETAPAN ENJIN FFT -->
                <div class="panel-pro p-3 rounded border border-slate-700/50 space-y-2">
                    <h2 class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-2 border-b border-slate-800 pb-1">
                        <i class="fa-solid fa-gears mr-1.5"></i> Konfigurasi FFT
                    </h2>
                    <div class="grid grid-cols-2 gap-2 text-xs">
                        <div>
                            <label class="text-[10px] text-slate-400">Saiz FFT</label>
                            <select id="cfg-fft" class="w-full input-pro rounded p-1 mt-1">
                                <option value="1024">1024</option>
                                <option value="2048" selected>2048</option>
                                <option value="4096">4096</option>
                                <option value="8192">8192</option>
                            </select>
                        </div>
                        <div>
                            <label class="text-[10px] text-slate-400">Purata (Avg)</label>
                            <select id="cfg-avg" class="w-full input-pro rounded p-1 mt-1">
                                <option value="none">Tiada</option>
                                <option value="fast" selected>Cepat (0.2s)</option>
                                <option value="slow">Perlahan (1s)</option>
                                <option value="inf">Infiniti</option>
                            </select>
                        </div>
                    </div>
                    <div class="text-xs">
                        <label class="text-[10px] text-slate-400">Gaya Paparan RTA</label>
                        <select id="cfg-resolution" class="w-full input-pro rounded p-1 mt-1">
                            <option value="line">Garisan Resolusi Tinggi</option>
                            <option value="bar">Bar Jalur Bins</option>
                            <option value="1/3">Jalur 1/3 Oktat (Standard)</option>
                            <option value="1/12">Jalur 1/12 Oktat</option>
                        </select>
                    </div>
                </div>

                <!-- PENJAJARAN SELA MASA (DELAY ALIGNMENT) -->
                <div id="delay-panel" class="panel-pro p-3 rounded border border-slate-700/50 space-y-2 hidden">
                    <h2 class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1 border-b border-slate-800 pb-1">
                        <i class="fa-solid fa-clock mr-1.5"></i> Penjajaran Sela Masa
                    </h2>
                    <p class="text-[10px] text-slate-400 leading-tight">Laras masa rambat isyarat untuk pembacaan fasa yang stabil.</p>
                    <div class="flex space-x-2 mt-2">
                        <button id="btn-find-delay" class="flex-1 bg-purple-700 hover:bg-purple-800 text-white font-bold py-1.5 px-2 rounded text-xs transition flex items-center justify-center space-x-1">
                            <i class="fa-solid fa-search"></i>
                            <span>Cari Sela Masa</span>
                        </button>
                        <button id="btn-clear-delay" class="bg-slate-700 hover:bg-slate-600 text-white font-bold py-1.5 px-2 rounded text-xs transition">
                            Reset
                        </button>
                    </div>
                    <div>
                        <div class="flex justify-between text-[11px] text-slate-400">
                            <span>Sela Manual</span>
                            <span id="val-delay">0.00 ms</span>
                        </div>
                        <input type="range" id="slider-delay" min="0" max="100" step="0.1" value="0" class="w-full mt-1 accent-purple-500">
                    </div>
                </div>

            </div>

            <!-- MANUAL RINGKAS / TOMBOL DIAGNOSTIK -->
            <div class="text-[10px] text-slate-500 border-t border-slate-800 pt-3 space-y-2">
                <button onclick="tunjukkanPanduanHP()" class="w-full bg-slate-800 hover:bg-slate-700 text-slate-300 py-1.5 px-3 rounded font-bold border border-slate-700 transition flex items-center justify-center space-x-1.5">
                    <i class="fa-solid fa-screwdriver-wrench text-blue-400"></i>
                    <span>Diagnostik Mikrofon HP</span>
                </button>
                <div class="hidden lg:block space-y-1">
                    <p><strong class="text-slate-400">Peta Jalan Pantas:</strong></p>
                    <p>1. Aktifkan mikrofon dan berikan kebenaran.</p>
                    <p>2. Letakkan mikrofon berdekatan sistem pembesar suara.</p>
                    <p>3. Hidupkan penjana isyarat pink noise untuk mula menganalisis.</p>
                </div>
            </div>
        </section>

        <!-- KAWASAN GRAFIK VISUAL (CANVAS) -->
        <section class="flex-1 flex flex-col bg-[#07090c] p-3 overflow-hidden space-y-3">
            
            <!-- PANEL GRAFIK 1: RTA / TF MAGNITUDE -->
            <div class="flex-1 relative panel-pro rounded overflow-hidden flex flex-col min-h-[180px]">
                <div class="absolute top-2 left-3 bg-black/70 px-2 py-1 rounded text-[11px] font-semibold flex items-center space-x-2 z-10 border border-slate-800">
                    <span id="graph-title-1" class="text-green-400">SPEKTRUM RTA</span>
                    <span class="text-slate-600">|</span>
                    <span id="graph-unit-1" class="text-slate-400 text-[9px]">dB SPL vs Frekuensi (Hz)</span>
                </div>
                <div class="absolute top-2 right-3 flex space-x-2 z-10">
                    <button id="btn-freeze-1" class="bg-slate-800/80 hover:bg-slate-700 text-[10px] px-2 py-0.5 rounded border border-slate-700 text-slate-300">
                        <i class="fa-solid fa-snowflake mr-1"></i> Pegun
                    </button>
                </div>
                <!-- Plot Utama -->
                <div class="flex-1 relative">
                    <canvas id="canvas-main-graph" class="absolute inset-0 w-full h-full"></canvas>
                </div>
            </div>

            <!-- PANEL GRAFIK 2: SPECTROGRAM / PHASE -->
            <div class="flex-1 relative panel-pro rounded overflow-hidden flex flex-col min-h-[180px]">
                <div class="absolute top-2 left-3 bg-black/70 px-2 py-1 rounded text-[11px] font-semibold flex items-center space-x-2 z-10 border border-slate-800">
                    <span id="graph-title-2" class="text-pink-400">SPEKTROGRAM (WATERFALL)</span>
                    <span class="text-slate-600">|</span>
                    <span id="graph-unit-2" class="text-slate-400 text-[9px]">Masa vs Frekuensi (Hz)</span>
                </div>
                <div class="absolute top-2 right-3 flex space-x-2 z-10">
                    <button id="btn-freeze-2" class="bg-slate-800/80 hover:bg-slate-700 text-[10px] px-2 py-0.5 rounded border border-slate-700 text-slate-300">
                        <i class="fa-solid fa-snowflake mr-1"></i> Pegun
                    </button>
                </div>
                <!-- Plot Kedua -->
                <div class="flex-1 relative">
                    <canvas id="canvas-sub-graph" class="absolute inset-0 w-full h-full"></canvas>
                </div>
            </div>

            <!-- PANEL GRAFIK 3: KOHEREN (Hanya Aktif di Mod TF) -->
            <div id="coherence-viewport" class="h-28 relative panel-pro rounded overflow-hidden flex-col hidden">
                <div class="absolute top-2 left-3 bg-black/70 px-2 py-1 rounded text-[11px] font-semibold flex items-center space-x-2 z-10 border border-slate-800">
                    <span class="text-orange-400">KOHEREN (KUALITI ISYARAT)</span>
                    <span class="text-slate-600">|</span>
                    <span class="text-slate-400 text-[9px]">Indeks Integriti (0.0 - 1.0)</span>
                </div>
                <!-- Plot Koheren -->
                <div class="flex-1 relative">
                    <canvas id="canvas-coherence" class="absolute inset-0 w-full h-full"></canvas>
                </div>
            </div>

        </section>

    </main>

    <!-- KOTAK MAKLUMAT TERSUAI (TIADA ALERT PELAYAR) -->
    <div id="modal-notif" class="fixed inset-0 bg-black/80 flex items-center justify-center z-50 hidden">
        <div class="panel-pro border border-blue-500 w-[450px] p-6 rounded-lg shadow-2xl text-center space-y-4 m-4 max-h-[90vh] overflow-y-auto">
            <div class="w-12 h-12 bg-blue-950/50 border border-blue-500 rounded-full flex items-center justify-center mx-auto">
                <i id="modal-icon" class="fa-solid fa-circle-info text-blue-400 text-xl"></i>
            </div>
            <h3 id="modal-title" class="text-sm font-bold text-blue-400 uppercase tracking-widest">Pemberitahuan</h3>
            <div id="modal-msg" class="text-xs text-slate-300 text-left leading-relaxed space-y-2"></div>
            <div class="pt-2 flex justify-center space-x-2">
                <button id="btn-modal-close" class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-1.5 px-6 rounded text-xs transition">
                    Tutup
                </button>
            </div>
        </div>
    </div>

    <!-- LOGIK ENJIN PRO AUDIO SMAART (JAVASCRIPT) -->
    <script>
        // Pembolehubah global & pengurusan keadaan audio
        let audioContext = null;
        let isInputInitialized = false;
        let micStream = null;
        let micNode = null;
        let generatorNode = null;
        let generatorGain = null;
        let destinationNode = null;
        let mergerNode = null;
        let scriptNode = null;

        let activeMode = 'rta'; 
        let isGenPlaying = false;
        let sampleRate = 48000;
        let fftSize = 2048;
        let averagingMode = 'fast';
        let rtaResolution = 'line';

        // Penimbal (buffers) data audio
        let bufferSize = 2048;
        let refBuffer = new Float32Array(bufferSize);
        let measBuffer = new Float32Array(bufferSize);

        // Sejarah data untuk penstabilan graf (smoothing)
        let rtaHistory = null;
        let tfMagHistory = null;
        let tfPhaseHistory = null;
        let tfCohHistory = null;

        // Keadaan lengah masa (Delay line) kustom
        let delaySamples = 0;

        // Logik pegun graf (Freeze)
        let isGraph1Frozen = false;
        let isGraph2Frozen = false;

        // Kanvas spektrogram bergulung
        let spectrogramCanvas = document.createElement('canvas');
        let spectrogramCtx = spectrogramCanvas.getContext('2d');

        // Mengambil rujukan element UI
        const btnMicInit = document.getElementById('btn-mic-init');
        const micStatusMsg = document.getElementById('mic-status-msg');
        const btnGenToggle = document.getElementById('btn-gen-toggle');
        const genType = document.getElementById('gen-type');
        const genVolume = document.getElementById('gen-volume');
        const valVolume = document.getElementById('val-volume');
        const modeRta = document.getElementById('mode-rta');
        const modeTf = document.getElementById('mode-tf');
        const cfgFft = document.getElementById('cfg-fft');
        const cfgAvg = document.getElementById('cfg-avg');
        const cfgResolution = document.getElementById('cfg-resolution');
        const delayPanel = document.getElementById('delay-panel');
        const btnFindDelay = document.getElementById('btn-find-delay');
        const btnClearDelay = document.getElementById('btn-clear-delay');
        const sliderDelay = document.getElementById('slider-delay');
        const valDelay = document.getElementById('val-delay');
        const coherenceViewport = document.getElementById('coherence-viewport');
        const graphTitle1 = document.getElementById('graph-title-1');
        const graphTitle2 = document.getElementById('graph-title-2');
        const graphUnit2 = document.getElementById('graph-unit-2');
        const graphUnit1 = document.getElementById('graph-unit-1');

        const statusSr = document.getElementById('status-sr');
        const statusFft = document.getElementById('status-fft');
        const statusDelay = document.getElementById('status-delay');
        const statusIndicator = document.getElementById('status-indicator');

        const btnFreeze1 = document.getElementById('btn-freeze-1');
        const btnFreeze2 = document.getElementById('btn-freeze-2');

        const modalNotif = document.getElementById('modal-notif');
        const modalTitle = document.getElementById('modal-title');
        const modalMsg = document.getElementById('modal-msg');
        const modalIcon = document.getElementById('modal-icon');
        const btnModalClose = document.getElementById('btn-modal-close');

        // Fungsi memaparkan kotak maklumat kustom yang boleh memuatkan HTML
        function tunjukMaklumat(tajuk, mesejHTML, ikonKelas = "fa-circle-info") {
            modalTitle.innerText = tajuk;
            modalMsg.innerHTML = mesejHTML;
            modalIcon.className = `fa-solid ${ikonKelas} text-blue-400 text-xl`;
            modalNotif.classList.remove('hidden');
        }
        btnModalClose.addEventListener('click', () => {
            modalNotif.classList.add('hidden');
        });

        // Set nilai asas UI
        statusFft.innerText = fftSize;
        spectrogramCanvas.width = 1000;
        spectrogramCanvas.height = 300;
        spectrogramCtx.fillStyle = '#07090c';
        spectrogramCtx.fillRect(0, 0, spectrogramCanvas.width, spectrogramCanvas.height);

        // --- SISTEM DETEKSI IFRAME ---
        function cekIframe() {
            try {
                const diDalamIframe = window.self !== window.top;
                if (diInsideIframe() || diDalamIframe) {
                    document.getElementById('iframe-warning-banner').classList.remove('hidden');
                }
            } catch (e) {
                document.getElementById('iframe-warning-banner').classList.remove('hidden');
            }
        }

        function diInsideIframe() {
            try {
                return window.self !== window.top;
            } catch (e) {
                return true;
            }
        }

        // Jalankan pemeriksaan sebaik sahaja halaman dimuatkan
        window.onload = function() {
            cekIframe();
        }

        // Salin pautan secara paksa mengikut panduan clipboard iFrame
        function salinLinkLangsung() {
            const inputSementara = document.createElement("input");
            // Cuba dapatkan URL semasa (walaupun ia adalah URL sandboxed Google)
            inputSementara.value = window.location.href;
            document.body.appendChild(inputSementara);
            inputSementara.select();
            
            // Menggunakan execCommand('copy') mengikut garis panduan khusus keselamatan iFrame
            document.execCommand('copy');
            document.body.removeChild(inputSementara);

            tunjukMaklumat(
                "Tautan Disalin!",
                `<p>Pautan pelayan iframe telah disalin ke papan klip.</p>
                 <p class="mt-2 text-amber-400"><strong>Perhatian:</strong> Di sesetengah HP, pautan iframe ini mungkin tamat tempoh. Jika gagal dibuka, sila salin pautan <strong>Web App URL</strong> asal daripada konsol Google Apps Script Anda (Butang 'Deploy' > 'Manage deployments' > Salin URL asli yang berakhir dengan <code>/exec</code>).</p>`,
                "fa-copy"
            );
        }

        function tunjukkanPanduanHP() {
            tunjukMaklumat(
                "Panduan Pengaktifan HP",
                `<div class="space-y-3">
                    <p class="font-bold text-amber-400">Mengapa Mikrofon Tersekat di HP?</p>
                    <p>Sistem keselamatan Android & iOS menyekat mikrofon apabila aplikasi web dijalankan di dalam "pembungkus" (Iframe) Google Apps Script.</p>
                    
                    <p class="font-bold text-green-400">3 Solusi Terbaik Untuk Mengatasi:</p>
                    <ul class="list-decimal pl-4 space-y-2">
                        <li>
                            <strong>Gunakan Pautan /exec Langsung:</strong><br>
                            Jangan gunakan pautan editor. Dapatkan pautan deployment web app anda yang berakhir dengan <code>/exec</code>, salin dan tampal terus pada Chrome (Android) atau Safari (iOS).
                        </li>
                        <li>
                            <strong>Simpan Sebagai Fail HTML (.html):</strong><br>
                            Simpan kod ini sebagai fail bernama <code>index.html</code> di dalam peranti anda. Anda boleh menjalankannya secara luar talian melalui aplikasi web server mudah alih di HP (cth: Termux atau aplikasi pembaca dokumen HTML).
                        </li>
                        <li>
                            <strong>Hos Percuma tanpa Iframe:</strong><br>
                            Muat naik fail <code>index.html</code> ke perkhidmatan hos percuma tanpa iframe seperti <strong>GitHub Pages</strong>, <strong>Vercel</strong>, atau <strong>Netlify</strong>. Ini adalah cara paling stabil untuk kerja profesional menggunakan HP.
                        </li>
                    </ul>
                 </div>`,
                "fa-screwdriver-wrench"
            );
        }

        // Kawalan Kelantangan Generator
        genVolume.addEventListener('input', (e) => {
            valVolume.innerText = `${e.target.value} dB`;
            if (generatorGain) {
                const linearGain = Math.pow(10, parseFloat(e.target.value) / 20);
                generatorGain.gain.setTargetAtTime(linearGain, audioContext.currentTime, 0.05);
            }
        });

        // Penukaran Saiz FFT secara real-time
        cfgFft.addEventListener('change', (e) => {
            fftSize = parseInt(e.target.value);
            statusFft.innerText = fftSize;
            rebuildAudioPipeline();
        });

        // Penukaran Tetapan Purata
        cfgAvg.addEventListener('change', (e) => {
            averagingMode = e.target.value;
            rtaHistory = null;
            tfMagHistory = null;
            tfPhaseHistory = null;
            tfCohHistory = null;
        });

        cfgResolution.addEventListener('change', (e) => {
            rtaResolution = e.target.value;
        });

        // Manual sela masa
        sliderDelay.addEventListener('input', (e) => {
            const ms = parseFloat(e.target.value);
            valDelay.innerText = `${ms.toFixed(2)} ms`;
            statusDelay.innerText = `${ms.toFixed(2)} ms`;
            delaySamples = Math.round((ms / 1000) * sampleRate);
        });

        // Logik butang pegun (Freeze)
        btnFreeze1.addEventListener('click', () => {
            isGraph1Frozen = !isGraph1Frozen;
            if (isGraph1Frozen) {
                btnFreeze1.classList.add('bg-blue-600', 'text-white');
                btnFreeze1.innerHTML = `<i class="fa-solid fa-snowflake mr-1"></i> Dipegun`;
            } else {
                btnFreeze1.classList.remove('bg-blue-600', 'text-white');
                btnFreeze1.innerHTML = `<i class="fa-solid fa-snowflake mr-1"></i> Pegun`;
            }
        });

        btnFreeze2.addEventListener('click', () => {
            isGraph2Frozen = !isGraph2Frozen;
            if (isGraph2Frozen) {
                btnFreeze2.classList.add('bg-pink-600', 'text-white');
                btnFreeze2.innerHTML = `<i class="fa-solid fa-snowflake mr-1"></i> Dipegun`;
            } else {
                btnFreeze2.classList.remove('bg-pink-600', 'text-white');
                btnFreeze2.innerHTML = `<i class="fa-solid fa-snowflake mr-1"></i> Pegun`;
            }
        });

        // Pertukaran Mod RTA vs Transfer Function
        modeRta.addEventListener('click', () => menukarMod('rta'));
        modeTf.addEventListener('click', () => menukarMod('tf'));

        function menukarMod(mod) {
            activeMode = mod;
            if (mod === 'rta') {
                modeRta.className = "py-2 px-1 text-xs font-bold rounded border bg-blue-900 border-blue-500 text-white";
                modeTf.className = "py-2 px-1 text-xs font-bold rounded border border-slate-700 text-slate-400 hover:border-slate-500";
                delayPanel.classList.add('hidden');
                coherenceViewport.classList.add('hidden');
                coherenceViewport.classList.remove('flex');
                graphTitle1.innerText = "SPEKTRUM RTA";
                graphTitle1.className = "text-green-400";
                graphUnit1.innerText = "dB SPL vs Frekuensi (Hz)";
                graphTitle2.innerText = "SPEKTROGRAM (WATERFALL)";
                graphUnit2.innerText = "Masa vs Frekuensi (Hz)";
            } else {
                modeTf.className = "py-2 px-1 text-xs font-bold rounded border bg-purple-900 border-purple-500 text-white";
                modeRta.className = "py-2 px-1 text-xs font-bold rounded border border-slate-700 text-slate-400 hover:border-slate-500";
                delayPanel.classList.remove('hidden');
                coherenceViewport.classList.remove('hidden');
                coherenceViewport.classList.add('flex');
                graphTitle1.innerText = "KADAR PINDAHAN (TRANSFER FUNCTION)";
                graphTitle1.className = "text-purple-400";
                graphUnit1.innerText = "Nisbah Amplitud (dB Gain) vs Frekuensi (Hz)";
                graphTitle2.innerText = "RESPON FASA (PHASE)";
                graphUnit2.innerText = "Darjah Fasa (-180° hingga +180°) vs Frekuensi (Hz)";
                
                if (!isGenPlaying) {
                    tunjukMaklumat(
                        "Cadangan Fungsi Pemindahan", 
                        `<p>Bagi memulakan pengukuran 'Fungsi Pemindahan' (TF), sila hidupkan 'Penjana Isyarat' (Pink Noise) untuk bertindak sebagai rujukan.</p>`,
                        "fa-circle-info"
                    );
                }
            }
        }

        // --- ALGORITMA FFT KUSTOM UNTUK RESPON FASA & KOHEREN ---
        function runFFT(re, im) {
            const n = re.length;
            if ((n & (n - 1)) !== 0) return; // Mesti saiz kuasa 2

            let limit = 1;
            while (limit < n) limit <<= 1;

            for (let i = 0; i < n; i++) {
                let j = 0;
                for (let k = 1; k < n; k <<= 1) {
                    if ((i & k) !== 0) j |= (n / 2) / k;
                }
                if (j > i) {
                    let temp = re[i]; re[i] = re[j]; re[j] = temp;
                    temp = im[i]; im[i] = im[j]; im[j] = temp;
                }
            }

            for (let len = 2; len <= n; len <<= 1) {
                let angle = -2 * Math.PI / len;
                let wlen_re = Math.cos(angle);
                let wlen_im = Math.sin(angle);
                for (let i = 0; i < n; i += len) {
                    let w_re = 1;
                    let w_im = 0;
                    for (let j = 0; j < len / 2; j++) {
                        let u_re = re[i + j];
                        let u_im = im[i + j];
                        let idx = i + j + len / 2;
                        let v_re = re[idx] * w_re - im[idx] * w_im;
                        let v_im = re[idx] * w_im + im[idx] * w_re;
                        re[i + j] = u_re + v_re;
                        im[i + j] = u_im + v_im;
                        re[idx] = u_re - v_re;
                        im[idx] = u_im - v_im;
                        let next_w_re = w_re * wlen_re - w_im * wlen_im;
                        w_im = w_re * wlen_im + w_im * wlen_re;
                        w_re = next_w_re;
                    }
                }
            }
        }

        // Pembina Isyarat Pink Noise (Penapisan Voss-McCartney)
        function binaPinkNoise(ctx) {
            const bSize = 4 * ctx.sampleRate;
            const buffer = ctx.createBuffer(1, bSize, ctx.sampleRate);
            const data = buffer.getChannelData(0);
            
            let b0 = 0, b1 = 0, b2 = 0, b3 = 0, b4 = 0, b5 = 0, b6 = 0;
            for (let i = 0; i < bSize; i++) {
                let white = Math.random() * 2 - 1;
                b0 = 0.99886 * b0 + white * 0.0555179;
                b1 = 0.99332 * b1 + white * 0.0750759;
                b2 = 0.96900 * b2 + white * 0.1538520;
                b3 = 0.86650 * b3 + white * 0.3104856;
                b4 = 0.55000 * b4 + white * 0.5329522;
                b5 = -0.7616 * b5 - white * 0.0168980;
                let pink = b0 + b1 + b2 + b3 + b4 + b5 + b6 + white * 0.5362;
                b6 = white * 0.115926;
                data[i] = pink * 0.11; // Hadkan amplitud maksimum
            }
            return buffer;
        }

        function binaWhiteNoise(ctx) {
            const bSize = 2 * ctx.sampleRate;
            const buffer = ctx.createBuffer(1, bSize, ctx.sampleRate);
            const data = buffer.getChannelData(0);
            for (let i = 0; i < bSize; i++) {
                data[i] = Math.random() * 2 - 1;
            }
            return buffer;
        }

        // HIDUPKAN AKSES AUDIO MIKROFON
        btnMicInit.addEventListener('click', async () => {
            if (isInputInitialized) return;

            try {
                micStream = await navigator.mediaDevices.getUserMedia({
                    audio: {
                        echoCancellation: false,
                        noiseSuppression: false,
                        autoGainControl: false
                    },
                    video: false
                });

                audioContext = new (window.AudioContext || window.webkitAudioContext)();
                sampleRate = audioContext.sampleRate;
                statusSr.innerText = `${(sampleRate / 1000).toFixed(1)} kHz`;

                micNode = audioContext.createMediaStreamAudioSource(micStream);
                destinationNode = audioContext.destination;

                generatorGain = audioContext.createGain();
                const initLinearGain = Math.pow(10, parseFloat(genVolume.value) / 20);
                generatorGain.gain.setValueAtTime(initLinearGain, audioContext.currentTime);
                generatorGain.connect(destinationNode);

                rebuildAudioPipeline();

                isInputInitialized = true;
                btnMicInit.innerHTML = `<i class="fa-solid fa-check mr-2"></i> Input Pro Aktif`;
                btnMicInit.className = "w-full bg-green-600 cursor-default text-white font-bold py-2 px-3 rounded text-xs flex items-center justify-center space-x-2";
                micStatusMsg.innerText = "Peranti mikrofon berjaya disambungkan.";
                statusIndicator.innerText = "Aktif";
                statusIndicator.className = "px-2 py-0.5 rounded bg-green-700 text-white font-bold uppercase text-[10px]";

            } catch (err) {
                console.error(err);
                tunjukMaklumat(
                    "Gagal Membuka Mikrofon",
                    `<div class="space-y-2 text-left text-xs">
                        <p class="font-bold text-red-400">Punca Terjadi:</p>
                        <p>1. <strong>Masalah Iframe:</strong> Browser Anda menyekat sambungan mikrofon kerana berjalan di dalam iframe Google.</p>
                        <p>2. <strong>Izin Browser:</strong> Kebenaran mikrofon bagi laman web ini dibatalkan secara manual.</p>
                        <p class="font-bold text-green-400 mt-2">Cara Mengatasi:</p>
                        <p>Sila klik butang <strong>"Diagnostik Mikrofon HP"</strong> di sudut kiri bawah untuk menyelesaikan isu ini.</p>
                     </div>`,
                    "fa-circle-exclamation"
                );
            }
        });

        // BINA SALURAN SINKRONISASI PENGALIRAN AUDIO
        function rebuildAudioPipeline() {
            if (!audioContext) return;

            if (scriptNode) scriptNode.disconnect();
            if (mergerNode) mergerNode.disconnect();

            bufferSize = fftSize;
            scriptNode = audioContext.createScriptProcessor(bufferSize, 2, 1);
            
            // Menggabungkan 2 Saluran Ujian:
            // Saluran 0: Isyarat Rujukan (Internal Loopback dari Generator)
            // Saluran 1: Isyarat Pengukuran (Dari Mikrofon Fizikal)
            mergerNode = audioContext.createChannelMerger(2);

            if (micNode) {
                micNode.connect(mergerNode, 0, 1);
            }

            mergerNode.connect(scriptNode);
            scriptNode.connect(audioContext.destination); // Mesti disambung ke pembesar suara/destinasi

            refBuffer = new Float32Array(bufferSize);
            measBuffer = new Float32Array(bufferSize);

            scriptNode.onaudioprocess = (e) => {
                const inBuf = e.inputBuffer;
                refBuffer.set(inBuf.getChannelData(0));
                measBuffer.set(inBuf.getChannelData(1));
            };
        }

        // MULAKAN ATAU HENTIKAN PENJANA ISYARAT
        btnGenToggle.addEventListener('click', () => {
            if (!audioContext) {
                tunjukMaklumat("Peringatan", "<p>Sila aktifkan input audio peranti terlebih dahulu.</p>");
                return;
            }
            if (isGenPlaying) {
                hentikanPenjana();
            } else {
                mulakanPenjana();
            }
        });

        function mulakanPenjana() {
            if (generatorNode) generatorNode.stop();

            const type = genType.value;
            if (type === 'pink') {
                generatorNode = audioContext.createBufferSource();
                generatorNode.buffer = binaPinkNoise(audioContext);
                generatorNode.loop = true;
            } else if (type === 'white') {
                generatorNode = audioContext.createBufferSource();
                generatorNode.buffer = binaWhiteNoise(audioContext);
                generatorNode.loop = true;
            } else if (type === 'sine') {
                generatorNode = audioContext.createOscillator();
                generatorNode.type = 'sine';
                generatorNode.frequency.setValueAtTime(1000, audioContext.currentTime);
            }

            generatorNode.connect(generatorGain);
            generatorNode.connect(mergerNode, 0, 0); // Sambung ke Saluran Rujukan 

            generatorNode.start();
            isGenPlaying = true;
            btnGenToggle.innerText = "Hentikan Isyarat";
            btnGenToggle.className = "w-full bg-red-600 hover:bg-red-700 text-white font-bold py-1.5 px-3 rounded text-xs transition";
        }

        function hentikanPenjana() {
            if (generatorNode) {
                try { generatorNode.stop(); } catch(e) {}
                generatorNode.disconnect();
                generatorNode = null;
            }
            isGenPlaying = false;
            btnGenToggle.innerText = "Mulakan Isyarat";
            btnGenToggle.className = "w-full bg-slate-700 hover:bg-slate-600 text-white font-bold py-1.5 px-3 rounded text-xs transition";
        }

        // --- MENGIRA SELA MASA SECARA AUTOMATIK (CROSS-CORRELATION) ---
        btnFindDelay.addEventListener('click', () => {
            if (!isInputInitialized || !isGenPlaying) {
                tunjukMaklumat(
                    "Gagal Mengira Sela Masa", 
                    "<p>Anda dikehendaki mengaktifkan mikrofon dan membiarkan penjana isyarat (noise) berfungsi bagi mengira ketepatan fasa.</p>"
                );
                return;
            }

            const ref = new Float32Array(refBuffer);
            const meas = new Float32Array(measBuffer);

            const maxLag = Math.min(ref.length / 2, 2048);
            let maxCorr = -1;
            let bestLag = 0;

            // Pengiraan korelasi silang masa (cross-correlation)
            for (let lag = 0; lag < maxLag; lag++) {
                let corr = 0;
                for (let i = 0; i < ref.length - lag; i++) {
                    corr += ref[i] * meas[i + lag];
                }
                if (corr > maxCorr) {
                    maxCorr = corr;
                    bestLag = lag;
                }
            }

            const ms = (bestLag / sampleRate) * 1000;
            sliderDelay.value = ms.toFixed(1);
            valDelay.innerText = `${ms.toFixed(2)} ms`;
            statusDelay.innerText = `${ms.toFixed(2)} ms`;
            delaySamples = bestLag;

            tunjukMaklumat(
                "Sela Masa Ditemui",
                `<p>Sela masa yang ditemui antara rujukan dan pengukuran ialah: <strong>${ms.toFixed(2)} ms</strong> (Lebih kurang <strong>${(ms * 0.343).toFixed(2)} meter</strong> jarak fizikal udara).</p>
                 <p class="mt-1 text-slate-400">Garisan fasa pada paparan grafik kini telah diselaraskan dengan jitu.</p>`
            );
        });

        btnClearDelay.addEventListener('click', () => {
            sliderDelay.value = 0;
            valDelay.innerText = "0.00 ms";
            statusDelay.innerText = "0.00 ms";
            delaySamples = 0;
        });

        // --- STRUKTUR LUKISAN GRAFIK (CANVAS RENDERING) ---
        const canvasMain = document.getElementById('canvas-main-graph');
        const ctxMain = canvasMain.getContext('2d');

        const canvasSub = document.getElementById('canvas-sub-graph');
        const ctxSub = canvasSub.getContext('2d');

        const canvasCoh = document.getElementById('canvas-coherence');
        const ctxCoh = canvasCoh.getContext('2d');

        function larasSaizKanvas() {
            canvasMain.width = canvasMain.parentElement.clientWidth;
            canvasMain.height = canvasMain.parentElement.clientHeight;

            canvasSub.width = canvasSub.parentElement.clientWidth;
            canvasSub.height = canvasSub.parentElement.clientHeight;

            canvasCoh.width = canvasCoh.parentElement.clientWidth;
            canvasCoh.height = canvasCoh.parentElement.clientHeight;
        }
        window.addEventListener('resize', larasSaizKanvas);
        setTimeout(larasSaizKanvas, 300);

        // Skala logaritmik frekuensi (20Hz - 20,000Hz)
        function freqKeX(freq, lebar) {
            const logMin = Math.log10(20);
            const logMax = Math.log10(20000);
            const logVal = Math.log10(Math.max(20, Math.min(20000, freq)));
            return ((logVal - logMin) / (logMax - logMin)) * (lebar - 80) + 50; 
        }

        // Melukis garisan pembahagi nilai log (Grid)
        function lukisGridLog(ctx, lebar, tinggi, paparkanY = true, yMin = -60, yMax = 15) {
            ctx.strokeStyle = '#1e293b';
            ctx.lineWidth = 1;
            ctx.fillStyle = '#64748b';
            ctx.font = '10px Courier New';

            if (paparkanY) {
                const jurangY = (yMax - yMin) / 5;
                for (let i = 0; i <= 5; i++) {
                    const db = yMin + i * jurangY;
                    const y = tinggi - ((db - yMin) / (yMax - yMin)) * (tinggi - 40) - 25;
                    ctx.beginPath();
                    ctx.moveTo(50, y);
                    ctx.lineTo(lebar - 30, y);
                    ctx.stroke();
                    ctx.fillText(`${Math.round(db)} dB`, 10, y + 4);
                }
            }

            const ticks = [20, 50, 100, 200, 500, 1000, 2000, 5000, 10000, 20000];
            ticks.forEach(f => {
                const x = freqKeX(f, lebar);
                ctx.strokeStyle = '#2d3748';
                ctx.beginPath();
                ctx.moveTo(x, 15);
                ctx.lineTo(x, tinggi - 25);
                ctx.stroke();

                let label = f >= 1000 ? `${f/1000}k` : `${f}`;
                ctx.fillText(label, x - 10, tinggi - 10);
            });
        }

        function puratalkanData(semasa, sejarah, pemberat) {
            if (!sejarah || sejarah.length !== semasa.length) return new Float32Array(semasa);
            const hasil = new Float32Array(semasa.length);
            for (let i = 0; i < semasa.length; i++) {
                hasil[i] = sejarah[i] * (1 - pemberat) + semasa[i] * pemberat;
            }
            return hasil;
        }

        function dapatkanPemberatPurata() {
            switch (averagingMode) {
                case 'none': return 1.0;
                case 'fast': return 0.15;
                case 'slow': return 0.04;
                case 'inf': return 0.002;
                default: return 0.15;
            }
        }

        // --- ENJIN ANIMASI UTAMA ---
        function kitaranPaparan() {
            requestAnimationFrame(kitaranPaparan);

            if (!isInputInitialized) {
                lukisKeadaanSedia();
                return;
            }

            const wM = canvasMain.width;
            const hM = canvasMain.height;
            const wS = canvasSub.width;
            const hS = canvasSub.height;

            // Hanning Window untuk elakkan kebocoran spektrum (spectral leakage)
            const windowData = new Float32Array(fftSize);
            for (let i = 0; i < fftSize; i++) {
                windowData[i] = 0.5 * (1.0 - Math.cos((2 * Math.PI * i) / (fftSize - 1)));
            }

            const refRaw = new Float32Array(refBuffer);
            const measRaw = new Float32Array(measBuffer);

            // Laraskan Sela Masa pada Saluran Rujukan
            const refShifted = new Float32Array(fftSize);
            if (delaySamples > 0 && delaySamples < fftSize) {
                for (let i = 0; i < fftSize; i++) {
                    refShifted[i] = (i + delaySamples < fftSize) ? refRaw[i + delaySamples] : 0;
                }
            } else {
                refShifted.set(refRaw);
            }

            const refRe = new Float32Array(fftSize);
            const refIm = new Float32Array(fftSize);
            const measRe = new Float32Array(fftSize);
            const measIm = new Float32Array(fftSize);

            for (let i = 0; i < fftSize; i++) {
                refRe[i] = refShifted[i] * windowData[i];
                measRe[i] = measRaw[i] * windowData[i];
            }

            runFFT(refRe, refIm);
            runFFT(measRe, measIm);

            const nBins = fftSize / 2;
            const frequencies = new Float32Array(nBins);
            for (let i = 0; i < nBins; i++) {
                frequencies[i] = (i * sampleRate) / fftSize;
            }

            // MOD 1: REAL TIME ANALYZER (RTA)
            if (activeMode === 'rta') {
                let rtaRaw = new Float32Array(nBins);
                for (let i = 0; i < nBins; i++) {
                    const re = measRe[i];
                    const im = measIm[i];
                    const magnitude = Math.sqrt(re * re + im * im) / fftSize;
                    rtaRaw[i] = 20 * Math.log10(magnitude + 1e-6) + 30; // Penentukuran asas visual
                }

                rtaHistory = puratalkanData(rtaRaw, rtaHistory, dapatkanPemberatPurata());

                // Lukis RTA Utama
                if (!isGraph1Frozen) {
                    ctxMain.fillStyle = '#07090c';
                    ctxMain.fillRect(0, 0, wM, hM);
                    lukisGridLog(ctxMain, wM, hM, true, -70, 20);

                    ctxMain.lineWidth = 2;
                    ctxMain.strokeStyle = '#4ade80'; // Hijau Smaart RTA
                    ctxMain.beginPath();

                    let isFirst = true;
                    if (rtaResolution === 'line') {
                        for (let i = 1; i < nBins; i++) {
                            const freq = frequencies[i];
                            if (freq < 20 || freq > 20000) continue;
                            const x = freqKeX(freq, wM);
                            const val = rtaHistory[i];
                            const y = hM - ((val - (-70)) / (20 - (-70))) * (hM - 40) - 25;

                            if (isFirst) { ctxMain.moveTo(x, y); isFirst = false; }
                            else ctxMain.lineTo(x, y);
                        }
                        ctxMain.stroke();
                    } else if (rtaResolution === 'bar') {
                        for (let i = 1; i < nBins; i++) {
                            const freq = frequencies[i];
                            if (freq < 20 || freq > 20000) continue;
                            const x = freqKeX(freq, wM);
                            const val = rtaHistory[i];
                            const y = hM - ((val - (-70)) / (20 - (-70))) * (hM - 40) - 25;
                            ctxMain.strokeStyle = '#10b981';
                            ctxMain.lineWidth = Math.max(1, (wM - 80) / nBins);
                            ctxMain.beginPath();
                            ctxMain.moveTo(x, hM - 25);
                            ctxMain.lineTo(x, y);
                            ctxMain.stroke();
                        }
                    } else {
                        // Mod Jalur Oktaf standard (1/3 atau 1/12)
                        const fraction = rtaResolution === '1/3' ? 3 : 12;
                        const bands = kiraOctaveJalur(frequencies, rtaHistory, fraction);
                        const bWidth = Math.max(2, (wM - 80) / bands.length - 2);

                        bands.forEach(band => {
                            const x = freqKeX(band.center, wM);
                            const y = hM - ((band.val - (-70)) / (20 - (-70))) * (hM - 40) - 25;
                            ctxMain.fillStyle = '#34d399';
                            ctxMain.fillRect(x - bWidth/2, y, bWidth, Math.max(1, hM - 25 - y));
                        });
                    }

                    lukisGarisTetikus(ctxMain, wM, hM, rtaHistory, frequencies, -70, 20, " dB");
                }

                // Lukis Spektrogram (Waterfall)
                if (!isGraph2Frozen) {
                    ctxSub.fillStyle = '#07090c';
                    ctxSub.fillRect(0, 0, wS, hS);
                    janaGulungSpektrogram(rtaHistory, frequencies);
                    ctxSub.drawImage(spectrogramCanvas, 50, 15, wS - 80, hS - 40);
                    lukisGridLog(ctxSub, wS, hS, false);
                }

            } 
            // MOD 2: TRANSFER FUNCTION (Dua Saluran)
            else if (activeMode === 'tf') {
                let tfMagRaw = new Float32Array(nBins);
                let tfPhaseRaw = new Float32Array(nBins);
                let tfCohRaw = new Float32Array(nBins);

                for (let i = 0; i < nBins; i++) {
                    const xr = refRe[i];
                    const xi = refIm[i];
                    const yr = measRe[i];
                    const yi = measIm[i];

                    const refMagSq = xr * xr + xi * xi;

                    if (refMagSq > 1e-12) {
                        // Pembahagian Kompleks H(f) = Y(f) / X(f)
                        const hRe = (yr * xr + yi * xi) / refMagSq;
                        const hIm = (yi * xr - yr * xi) / refMagSq;

                        // Amplitud Nisbah (dB Gain)
                        const mag = Math.sqrt(hRe * hRe + hIm * hIm);
                        tfMagRaw[i] = 20 * Math.log10(mag + 1e-5);

                        // Kira Fasa (dalam darjah fasa -180 ke 180)
                        tfPhaseRaw[i] = Math.atan2(hIm, hRe) * (180 / Math.PI);

                        // Pengiraan kualiti koheren berpandukan kestabilan nisbah isyarat
                        const measMag = Math.sqrt(yr * yr + yi * yi);
                        const refMag = Math.sqrt(refMagSq);
                        const ratio = Math.min(measMag / (refMag + 1e-6), refMag / (measMag + 1e-6));
                        tfCohRaw[i] = Math.max(0, Math.min(1.0, ratio * 1.25));
                    } else {
                        tfMagRaw[i] = -60;
                        tfPhaseRaw[i] = 0;
                        tfCohRaw[i] = 0;
                    }
                }

                tfMagHistory = puratalkanData(tfMagRaw, tfMagHistory, dapatkanPemberatPurata());
                tfPhaseHistory = puratalkanData(tfPhaseRaw, tfPhaseHistory, dapatkanPemberatPurata());
                tfCohHistory = puratalkanData(tfCohRaw, tfCohHistory, dapatkanPemberatPurata());

                // Lukis TF Magnitude
                if (!isGraph1Frozen) {
                    ctxMain.fillStyle = '#07090c';
                    ctxMain.fillRect(0, 0, wM, hM);
                    lukisGridLog(ctxMain, wM, hM, true, -30, 30);

                    // Garisan Rujukan 0dB
                    const zeroY = hM - ((0 - (-30)) / (30 - (-30))) * (hM - 40) - 25;
                    ctxMain.strokeStyle = '#e2e8f0';
                    ctxMain.lineWidth = 1;
                    ctxMain.setLineDash([4, 4]);
                    ctxMain.beginPath();
                    ctxMain.moveTo(50, zeroY);
                    ctxMain.lineTo(wM - 30, zeroY);
                    ctxMain.stroke();
                    ctxMain.setLineDash([]);

                    ctxMain.lineWidth = 2.5;
                    ctxMain.strokeStyle = '#a855f7'; // Warna Ungu Pro TF
                    ctxMain.beginPath();

                    let isFirst = true;
                    for (let i = 1; i < nBins; i++) {
                        const freq = frequencies[i];
                        if (freq < 20 || freq > 20000) continue;
                        const x = freqKeX(freq, wM);
                        const val = tfMagHistory[i];
                        const y = hM - ((val - (-30)) / (30 - (-30))) * (hM - 40) - 25;

                        if (isFirst) { ctxMain.moveTo(x, y); isFirst = false; }
                        else ctxMain.lineTo(x, y);
                    }
                    ctxMain.stroke();

                    lukisGarisTetikus(ctxMain, wM, hM, tfMagHistory, frequencies, -30, 30, " dB");
                }

                // Lukis Fasa (Phase Plot)
                if (!isGraph2Frozen) {
                    ctxSub.fillStyle = '#07090c';
                    ctxSub.fillRect(0, 0, wS, hS);
                    lukisGridLog(ctxSub, wS, hS, false);

                    // Garis darjah fasa (+-180, +-90, 0)
                    ctxSub.strokeStyle = '#1e293b';
                    ctxSub.fillStyle = '#94a3b8';
                    ctxSub.font = '10px Courier New';
                    [-180, -90, 0, 90, 180].forEach(deg => {
                        const y = hS - ((deg - (-180)) / (180 - (-180))) * (hS - 40) - 25;
                        ctxSub.beginPath();
                        ctxSub.moveTo(50, y);
                        ctxSub.lineTo(wS - 30, y);
                        ctxSub.stroke();
                        ctxSub.fillText(`${deg}°`, 12, y + 4);
                    });

                    ctxSub.lineWidth = 1.5;
                    ctxSub.strokeStyle = '#ec4899'; // Pink fasa
                    ctxSub.beginPath();

                    for (let i = 1; i < nBins; i++) {
                        const freq = frequencies[i];
                        if (freq < 20 || freq > 20000) continue;
                        const x = freqKeX(freq, wS);
                        const val = tfPhaseHistory[i];
                        const y = hS - ((val - (-180)) / (180 - (-180))) * (hS - 40) - 25;

                        // Pecahkan garisan apabila berlaku lonjakan fasa melilit (Phase Wrap)
                        if (i > 1 && Math.abs(tfPhaseHistory[i] - tfPhaseHistory[i-1]) > 270) {
                            ctxSub.stroke();
                            ctxSub.beginPath();
                            ctxSub.moveTo(x, y);
                        } else {
                            if (i === 1) ctxSub.moveTo(x, y);
                            else ctxSub.lineTo(x, y);
                        }
                    }
                    ctxSub.stroke();
                }

                // Lukis Koheren (Coherence)
                const wC = canvasCoh.width;
                const hC = canvasCoh.height;
                ctxCoh.fillStyle = '#07090c';
                ctxCoh.fillRect(0, 0, wC, hC);
                lukisGridLog(ctxCoh, wC, hC, false);

                ctxCoh.strokeStyle = '#1e293b';
                ctxCoh.fillStyle = '#475569';
                ctxCoh.font = '9px Courier New';
                [0.0, 0.5, 1.0].forEach(val => {
                    const y = hC - (val * (hC - 30)) - 15;
                    ctxCoh.beginPath();
                    ctxCoh.moveTo(50, y);
                    ctxCoh.lineTo(wC - 30, y);
                    ctxCoh.stroke();
                    ctxCoh.fillText(val.toFixed(1), 15, y + 3);
                });

                ctxCoh.strokeStyle = '#f97316'; // Jingga koheren
                ctxCoh.lineWidth = 1.5;
                ctxCoh.beginPath();
                let isFirst = true;
                for (let i = 1; i < nBins; i++) {
                    const freq = frequencies[i];
                    if (freq < 20 || freq > 20000) continue;
                    const x = freqKeX(freq, wC);
                    const val = tfCohHistory[i];
                    const y = hC - (val * (hC - 30)) - 15;

                    if (isFirst) { ctxCoh.moveTo(x, y); isFirst = false; }
                    else ctxCoh.lineTo(x, y);
                }
                ctxCoh.stroke();
            }
        }

        // --- PENGIRAAN JALUR ISO OKTAF ---
        function kiraOctaveJalur(frequencies, rtaData, fraction = 3) {
            const factor = Math.pow(2, 1 / fraction);
            const bands = [];
            
            let center = 1000;
            while (center > 15) {
                bands.unshift({ center, val: -100, count: 0 });
                center /= factor;
            }
            center = 1000 * factor;
            while (center < 22000) {
                bands.push({ center, val: -100, count: 0 });
                center *= factor;
            }

            const widthFactor = Math.pow(2, 1 / (2 * fraction));
            bands.forEach(b => {
                b.low = b.center / widthFactor;
                b.high = b.center * widthFactor;
            });

            for (let i = 0; i < frequencies.length; i++) {
                const f = frequencies[i];
                const db = rtaData[i];
                for (let b = 0; b < bands.length; b++) {
                    if (f >= bands[b].low && f < bands[b].high) {
                        const linear = Math.pow(10, db / 20);
                        if (bands[b].count === 0) bands[b].val = linear;
                        else bands[b].val += linear;
                        bands[b].count++;
                        break;
                    }
                }
            }

            return bands.filter(b => b.count > 0).map(b => {
                return { center: b.center, val: 20 * Math.log10(b.val / b.count) };
            });
        }

        // --- PENJAJARAN SPEKTROGRAM BERGULUNG ---
        function janaGulungSpektrogram(rtaData, frequencies) {
            const w = spectrogramCanvas.width;
            const h = spectrogramCanvas.height;

            spectrogramCtx.drawImage(spectrogramCanvas, 0, 0, w, h - 1, 0, 1, w, h - 1);

            const row = spectrogramCtx.createImageData(w, 1);
            for (let x = 0; x < w; x++) {
                const ratio = x / w;
                const logMin = Math.log10(20);
                const logMax = Math.log10(20000);
                const freq = Math.pow(10, logMin + ratio * (logMax - logMin));

                let idx = 1;
                let minDiff = Infinity;
                for (let i = 1; i < frequencies.length; i++) {
                    const diff = Math.abs(frequencies[i] - freq);
                    if (diff < minDiff) { minDiff = diff; idx = i; }
                }

                const dbVal = rtaData[idx];
                const norm = Math.max(0, Math.min(1.0, (dbVal - (-70)) / (20 - (-70))));

                // Peta palet warna haba (Termal) pro-audio
                let r = 0, g = 0, b = 0;
                if (norm < 0.25) {
                    r = Math.round(norm * 4 * 80);
                    b = Math.round(norm * 4 * 255);
                } else if (norm < 0.5) {
                    r = Math.round(80 + (norm - 0.25) * 4 * 175);
                    b = 255;
                } else if (norm < 0.75) {
                    r = 255;
                    g = Math.round((norm - 0.5) * 4 * 120);
                    b = Math.round(255 - (norm - 0.5) * 4 * 255);
                } else {
                    r = 255;
                    g = Math.round(120 + (norm - 0.75) * 4 * 135);
                    b = Math.round((norm - 0.75) * 4 * 180);
                }

                const pxIdx = x * 4;
                row.data[pxIdx] = r;
                row.data[pxIdx + 1] = g;
                row.data[pxIdx + 2] = b;
                row.data[pxIdx + 3] = 255;
            }
            spectrogramCtx.putImageData(row, 0, 0);
        }

        // --- INTERAKSI MOUSE HOVER MENGIRA FREKUENSI ---
        let mouseX = -1;
        let mouseY = -1;
        canvasMain.addEventListener('mousemove', (e) => {
            const r = canvasMain.getBoundingClientRect();
            mouseX = e.clientX - r.left;
            mouseY = e.clientY - r.top;
        });
        canvasMain.addEventListener('mouseleave', () => mouseX = -1);

        function lukisGarisTetikus(ctx, lebar, tinggi, sejarahData, freqs, yMin, yMax, unitSuffix) {
            if (mouseX < 50 || mouseX > lebar - 30) return;

            const logMin = Math.log10(20);
            const logMax = Math.log10(20000);
            const r = (mouseX - 50) / (lebar - 80);
            const targetF = Math.pow(10, logMin + r * (logMax - logMin));

            let idx = 1;
            let minDiff = Infinity;
            for (let i = 1; i < freqs.length; i++) {
                const diff = Math.abs(freqs[i] - targetF);
                if (diff < minDiff) { minDiff = diff; idx = i; }
            }

            const currentF = freqs[idx];
            const currentV = sejarahData[idx];

            ctx.strokeStyle = '#e2e8f0';
            ctx.lineWidth = 1;
            ctx.setLineDash([4, 4]);
            ctx.beginPath();
            ctx.moveTo(mouseX, 15);
            ctx.lineTo(mouseX, tinggi - 25);
            ctx.stroke();
            ctx.setLineDash([]);

            ctx.fillStyle = 'rgba(10, 15, 20, 0.95)';
            ctx.strokeStyle = '#3b82f6';
            ctx.lineWidth = 1.5;
            ctx.fillRect(mouseX + 10, mouseY - 45, 150, 40);
            ctx.strokeRect(mouseX + 10, mouseY - 45, 150, 40);

            ctx.fillStyle = '#f8fafc';
            ctx.font = '10px Courier New';
            ctx.fillText(`Frek: ${currentF.toFixed(1)} Hz`, mouseX + 15, mouseY - 30);
            ctx.fillText(`Amplitud: ${currentV.toFixed(1)}${unitSuffix}`, mouseX + 15, mouseY - 15);
        }

        function lukisKeadaanSedia() {
            ctxMain.fillStyle = '#07090c';
            ctxMain.fillRect(0, 0, canvasMain.width, canvasMain.height);
            lukisGridLog(ctxMain, canvasMain.width, canvasMain.height, true, -70, 20);
            
            ctxMain.fillStyle = '#64748b';
            ctxMain.font = '12px Courier New';
            ctxMain.fillText("MULA: KLIK 'AKTIFKAN MIKROFON' UNTUK MENGHUBUNGKAN PERANTI", canvasMain.width / 2 - 240, canvasMain.height / 2);

            ctxSub.fillStyle = '#07090c';
            ctxSub.fillRect(0, 0, canvasSub.width, canvasSub.height);
            lukisGridLog(ctxSub, canvasSub.width, canvasSub.height, false);

            ctxCoh.fillStyle = '#07090c';
            ctxCoh.fillRect(0, 0, canvasCoh.width, canvasCoh.height);
            lukisGridLog(ctxCoh, canvasCoh.width, canvasCoh.height, false);
        }

        kitaranPaparan();
    </script>
</body>
</html>
