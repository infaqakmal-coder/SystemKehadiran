# SystemKehadiran
Sistem Kehadiran Majlis Haflah Takrimi
<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kehadiran Iftar Jamaie Akmal HQ</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap');
        
        body { 
            font-family: 'Plus Jakarta Sans', sans-serif; 
            background-color: #f8fafc;
            background-image: radial-gradient(#10b981 0.4px, transparent 0.4px);
            background-size: 20px 20px;
        }

        .glass-panel {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.3);
        }

        .status-selected-hadir {
            border-color: #10b981 !important;
            background-color: #f0fdf4 !important;
            color: #065f46 !important;
            transform: scale(1.02);
        }

        .status-selected-tiada {
            border-color: #f43f5e !important;
            background-color: #fff1f2 !important;
            color: #9f1239 !important;
            transform: scale(1.02);
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-fade { animation: fadeIn 0.4s ease-out forwards; }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center p-4 pb-20">

    <!-- Header & Clock -->
    <div class="w-full max-w-lg text-center mt-8 mb-8 animate-fade">
        <h1 class="text-4xl font-black text-emerald-950 tracking-tighter">AKMAL HQ</h1>
        <p class="text-emerald-600 font-bold tracking-widest text-xs uppercase mb-4">Iftar Jamaie Terengganu</p>
        
        <div class="glass-panel rounded-3xl py-4 px-8 inline-flex flex-col items-center shadow-xl shadow-emerald-900/5">
            <span id="live-time" class="text-4xl font-black text-gray-900 tabular-nums">00:00:00</span>
            <span id="live-date" class="text-[10px] font-bold text-emerald-500 uppercase tracking-[0.2em] mt-1">Rabu, 11 Mac 2026</span>
        </div>
    </div>

    <!-- Navigation Tabs -->
    <div class="w-full max-w-md flex bg-white/50 rounded-2xl p-1 mb-8 shadow-inner">
        <button onclick="switchTab('reg')" id="tab-reg" class="flex-1 py-3 rounded-xl font-bold text-sm transition-all bg-white shadow-sm text-emerald-700">Pendaftaran</button>
        <button onclick="switchTab('list')" id="tab-list" class="flex-1 py-3 rounded-xl font-bold text-sm transition-all text-gray-400">Senarai</button>
    </div>

    <!-- SECTION: REGISTRATION -->
    <div id="section-reg" class="w-full max-w-md space-y-6 animate-fade">
        
        <!-- Step 1: Input Code -->
        <div id="card-input" class="glass-panel rounded-[2.5rem] p-8 shadow-2xl border-white">
            <div class="text-center mb-8">
                <h2 class="text-xl font-extrabold text-gray-800">Siapa di sana?</h2>
                <p class="text-sm text-gray-500 mt-1">Sila masukkan 4 angka giliran anda</p>
            </div>

            <div class="flex justify-center gap-3">
                <input type="number" maxlength="1" oninput="handleInput(this, 0)" class="pin-box w-14 h-20 text-center text-3xl font-black bg-gray-50 border-2 border-gray-100 rounded-2xl focus:border-emerald-500 outline-none transition-all">
                <input type="number" maxlength="1" oninput="handleInput(this, 1)" class="pin-box w-14 h-20 text-center text-3xl font-black bg-gray-50 border-2 border-gray-100 rounded-2xl focus:border-emerald-500 outline-none transition-all">
                <input type="number" maxlength="1" oninput="handleInput(this, 2)" class="pin-box w-14 h-20 text-center text-3xl font-black bg-gray-50 border-2 border-gray-100 rounded-2xl focus:border-emerald-500 outline-none transition-all">
                <input type="number" maxlength="1" oninput="handleInput(this, 3)" class="pin-box w-14 h-20 text-center text-3xl font-black bg-gray-50 border-2 border-gray-100 rounded-2xl focus:border-emerald-500 outline-none transition-all">
            </div>
            
            <p id="error-msg" class="text-center text-rose-500 text-xs font-bold mt-6 hidden">Kod tidak dijumpai dalam sistem.</p>
        </div>

        <!-- Step 2: Confirmation UI -->
        <div id="card-confirm" class="hidden glass-panel rounded-[2.5rem] p-8 shadow-2xl animate-fade">
            <div class="text-center mb-8">
                <div id="conf-avatar" class="text-5xl mb-4"></div>
                <h3 id="conf-name" class="text-2xl font-black text-gray-900 uppercase leading-none"></h3>
                <p id="conf-code" class="text-[10px] font-black text-emerald-600 tracking-[0.4em] mt-3 bg-emerald-50 inline-block px-4 py-1 rounded-full uppercase"></p>
            </div>

            <div class="space-y-4">
                <div class="grid grid-cols-2 gap-4">
                    <button onclick="pickStatus('HADIR')" id="opt-hadir" class="flex flex-col items-center justify-center p-5 rounded-3xl border-2 border-gray-100 transition-all">
                        <span class="text-lg font-black">HADIR</span>
                        <span class="text-[10px] opacity-60">Sertai Majlis</span>
                    </button>
                    <button onclick="pickStatus('TIDAK HADIR')" id="opt-tiada" class="flex flex-col items-center justify-center p-5 rounded-3xl border-2 border-gray-100 transition-all">
                        <span class="text-lg font-black">TIADA</span>
                        <span class="text-[10px] opacity-60">Berhalangan</span>
                    </button>
                </div>

                <div id="submit-area" class="hidden pt-4 animate-fade">
                    <button onclick="submitFinal()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-black py-5 rounded-3xl shadow-xl shadow-emerald-600/20 transition-all active:scale-95 text-lg">
                        SAHKAN KEHADIRAN
                    </button>
                </div>
                
                <button onclick="resetUI()" class="w-full text-[10px] font-bold text-gray-400 tracking-widest mt-4 uppercase hover:text-rose-500 transition-colors">
                    Kembali & Padam
                </button>
            </div>
        </div>
    </div>

    <!-- SECTION: MONITORING LIST -->
    <div id="section-list" class="hidden w-full max-w-2xl space-y-6 animate-fade">
        <div class="grid grid-cols-3 gap-4">
            <div class="bg-white p-6 rounded-3xl shadow-sm border border-gray-100 text-center">
                <p class="text-[10px] font-bold text-gray-400 uppercase tracking-widest">Guru Sah</p>
                <p id="stat-done" class="text-3xl font-black text-emerald-600">0</p>
            </div>
            <div class="bg-white p-6 rounded-3xl shadow-sm border border-gray-100 text-center">
                <p class="text-[10px] font-bold text-gray-400 uppercase tracking-widest">Hadir</p>
                <p id="stat-hadir" class="text-3xl font-black text-emerald-500">0</p>
            </div>
            <div class="bg-white p-6 rounded-3xl shadow-sm border border-gray-100 text-center">
                <p class="text-[10px] font-bold text-gray-400 uppercase tracking-widest">Baki</p>
                <p id="stat-left" class="text-3xl font-black text-rose-500">0</p>
            </div>
        </div>

        <div class="grid md:grid-cols-2 gap-8">
            <div class="space-y-4">
                <h4 class="text-xs font-black text-gray-800 uppercase tracking-widest px-2">Rekod Masuk</h4>
                <div id="list-checked" class="space-y-3 max-h-[400px] overflow-y-auto pr-2"></div>
            </div>
            <div class="space-y-4">
                <h4 class="text-xs font-black text-gray-400 uppercase tracking-widest px-2">Belum Daftar</h4>
                <div id="list-waiting" class="space-y-3 max-h-[400px] overflow-y-auto pr-2"></div>
            </div>
        </div>
    </div>

    <!-- AI Modal -->
    <div id="ai-modal" class="fixed inset-0 bg-emerald-950/80 backdrop-blur-md hidden z-50 flex items-center justify-center p-6">
        <div class="bg-white rounded-[3rem] p-10 max-w-sm w-full text-center shadow-2xl scale-in animate-fade">
            <div class="w-20 h-20 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center mx-auto mb-8">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 13l4 4L19 7" /></svg>
            </div>
            <h2 class="text-2xl font-black text-gray-900 mb-2">Berjaya Disahkan!</h2>
            <div class="bg-emerald-50 border border-emerald-100 rounded-3xl p-6 mb-8 text-left">
                <div class="text-[8px] font-black text-emerald-600 uppercase tracking-widest mb-2 opacity-50">Tazkirah Ramadhan AI</div>
                <p id="ai-msg" class="text-emerald-900 italic text-sm leading-relaxed">Menjana pesanan khas untuk anda...</p>
            </div>
            <button onclick="location.reload()" class="w-full bg-gray-900 text-white font-bold py-5 rounded-3xl">Tutup</button>
        </div>
    </div>

    <script>
        const apiKey = "";
        const teachers = {
            "1037": { name: "ASY SYAIMA' BINTI SHAFIEE", gender: "P" },
            "2845": { name: "CHE WAN NORMAYATIMI BINTI CHE WAN ZUL KAFLE", gender: "P" },
            "3912": { name: "FATIMAH BINTI ABDUL KARIM", gender: "P" },
            "4768": { name: "FATIMAH HIDAYAH BINTI HARUN", gender: "P" },
            "5821": { name: "JAMILAH BINTI ZULKIFLI", gender: "P" },
            "6493": { name: "NOOR SALSABILA BINTI DERAMAN", gender: "P" },
            "7184": { name: "NORLIZA BT CHE MAT DALI", gender: "P" },
            "8260": { name: "NUR ATIKAH HANIS BINTI MUSA", gender: "P" },
            "9035": { name: "NUR SYUHADA BT MAD ISA", gender: "P" },
            "1579": { name: "NURUL IZZAH BINTI JUSOH", gender: "P" },
            "2648": { name: "WAN NUR SABILA BINTI MUHAMMAD FARID", gender: "P" },
            "3726": { name: "MOHAMMAD IQBAL BIN HUSSIN", gender: "L" },
            "4189": { name: "MOHAMMAD ZULQARNAIN BIN HUSSIN", gender: "L" },
            "5394": { name: "MOHD FAKHRURRAZI BIN HUSSIN", gender: "L" },
            "6072": { name: "MOHD HANIF BIN HARUN", gender: "L" },
            "7348": { name: "MOHD SAIFULIAH BIN HUSSIN", gender: "L" },
            "8451": { name: "MOHD SHAMIL IZWAN BIN SHAPIEE", gender: "L" },
            "9163": { name: "MUHAMAMAD NAQIUDDIN BIN MUSTAFA", gender: "L" },
            "1287": { name: "MUHAMMAD ARASH AL-JUFRI BIN MOHD KAMARUZAMA", gender: "L" },
            "2954": { name: "MUHAMMAD DANIAL BIN HUSSIN", gender: "L" },
            "3640": { name: "MUHAMMAD IDHAM BIN MOHD NAJID @ ZAKARIA", gender: "L" },
            "4896": { name: "MUHAMMAD KHAIDHIR BIN HUSSIN", gender: "L" }
        };

        let selectedID = null;
        let selectedStatus = null;

        // Clock
        setInterval(() => {
            const now = new Date();
            document.getElementById('live-time').textContent = now.toLocaleTimeString('ms-MY', { hour12: false });
            document.getElementById('live-date').textContent = now.toLocaleDateString('ms-MY', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' });
        }, 1000);

        // Input Logic
        function handleInput(el, idx) {
            const boxes = document.querySelectorAll('.pin-box');
            if (el.value.length > 1) el.value = el.value.slice(0, 1);
            if (el.value && idx < 3) boxes[idx + 1].focus();
            
            const code = Array.from(boxes).map(b => b.value).join('');
            if (code.length === 4) {
                if (teachers[code]) {
                    selectedID = code;
                    showConfirmation();
                } else {
                    document.getElementById('error-msg').classList.remove('hidden');
                    setTimeout(() => {
                        boxes.forEach(b => b.value = '');
                        boxes[0].focus();
                        document.getElementById('error-msg').classList.add('hidden');
                    }, 1000);
                }
            }
        }

        function showConfirmation() {
            const staff = teachers[selectedID];
            document.getElementById('card-input').classList.add('hidden');
            document.getElementById('card-confirm').classList.remove('hidden');
            document.getElementById('conf-avatar').textContent = staff.gender === 'P' ? '👧' : '👦';
            document.getElementById('conf-name').textContent = staff.name;
            document.getElementById('conf-code').textContent = `KOD GURU: ${selectedID}`;
        }

        function pickStatus(status) {
            selectedStatus = status;
            document.getElementById('submit-area').classList.remove('hidden');
            document.getElementById('opt-hadir').className = `flex flex-col items-center justify-center p-5 rounded-3xl border-2 transition-all ${status === 'HADIR' ? 'status-selected-hadir' : 'border-gray-100 bg-white'}`;
            document.getElementById('opt-tiada').className = `flex flex-col items-center justify-center p-5 rounded-3xl border-2 transition-all ${status === 'TIDAK HADIR' ? 'status-selected-tiada' : 'border-gray-100 bg-white'}`;
        }

        async function submitFinal() {
            document.getElementById('ai-modal').classList.remove('hidden');
            
            // Local Storage
            const logs = JSON.parse(localStorage.getItem('iftar_logs_v3') || '{}');
            logs[selectedID] = { status: selectedStatus, time: new Date().toLocaleTimeString('ms-MY', { hour: '2-digit', minute: '2-digit' }) };
            localStorage.setItem('iftar_logs_v3', JSON.stringify(logs));

            // Gemini API
            try {
                const prompt = `Berikan satu tazkirah ramadhan atau pesanan motivasi pendek (1-2 ayat) untuk guru bernama ${teachers[selectedID].name} yang telah mengesahkan status ${selectedStatus}. Jika hadir, alu-alukan dengan mesra. Jika tidak hadir, berikan kata semangat. Gunakan Bahasa Melayu.`;
                const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ contents: [{ parts: [{ text: prompt }] }] })
                });
                const data = await res.json();
                document.getElementById('ai-msg').textContent = data.candidates?.[0]?.content?.parts?.[0]?.text || "Selamat berbuka puasa dan semoga ramadhan ini membawa keberkatan.";
            } catch (e) {
                document.getElementById('ai-msg').textContent = "Semoga hari anda diberkati dan ukhuwah kita diredhai Allah.";
            }
        }

        function switchTab(tab) {
            const reg = document.getElementById('section-reg');
            const list = document.getElementById('section-list');
            const tReg = document.getElementById('tab-reg');
            const tList = document.getElementById('tab-list');

            if (tab === 'reg') {
                reg.classList.remove('hidden');
                list.classList.add('hidden');
                tReg.className = "flex-1 py-3 rounded-xl font-bold text-sm transition-all bg-white shadow-sm text-emerald-700";
                tList.className = "flex-1 py-3 rounded-xl font-bold text-sm transition-all text-gray-400";
            } else {
                reg.classList.add('hidden');
                list.classList.remove('hidden');
                tList.className = "flex-1 py-3 rounded-xl font-bold text-sm transition-all bg-white shadow-sm text-emerald-700";
                tReg.className = "flex-1 py-3 rounded-xl font-bold text-sm transition-all text-gray-400";
                renderLists();
            }
        }

        function renderLists() {
            const logs = JSON.parse(localStorage.getItem('iftar_logs_v3') || '{}');
            const checkedDiv = document.getElementById('list-checked');
            const waitingDiv = document.getElementById('list-waiting');
            
            let checkedHTML = "";
            let waitingHTML = "";
            let counts = { done: 0, hadir: 0 };

            Object.keys(teachers).forEach(id => {
                const log = logs[id];
                if (log) {
                    counts.done++;
                    if (log.status === 'HADIR') counts.hadir++;
                    checkedHTML += `
                        <div class="bg-white p-4 rounded-2xl border border-gray-100 flex items-center justify-between shadow-sm">
                            <div class="overflow-hidden">
                                <p class="text-[10px] font-black text-gray-800 uppercase truncate">${teachers[id].name}</p>
                                <p class="text-[8px] text-gray-400 font-bold">${log.time} • Kod: ${id}</p>
                            </div>
                            <span class="text-[8px] font-black px-2 py-1 rounded-lg ${log.status === 'HADIR' ? 'bg-emerald-100 text-emerald-700' : 'bg-rose-100 text-rose-700'}">${log.status}</span>
                        </div>`;
                } else {
                    waitingHTML += `
                        <div class="bg-white/40 p-3 rounded-xl border border-dashed border-gray-200 flex items-center gap-3">
                            <span class="text-xs opacity-40">${teachers[id].gender === 'P' ? '👧' : '👦'}</span>
                            <p class="text-[9px] font-bold text-gray-400 uppercase truncate">${teachers[id].name}</p>
                        </div>`;
                }
            });

            checkedDiv.innerHTML = checkedHTML || "<p class='text-[10px] text-center py-10 italic text-gray-300'>Belum ada rekod...</p>";
            waitingDiv.innerHTML = waitingHTML || "<p class='text-[10px] text-center py-10 font-bold text-emerald-500'>Semua telah daftar! 🎉</p>";
            
            document.getElementById('stat-done').textContent = counts.done;
            document.getElementById('stat-hadir').textContent = counts.hadir;
            document.getElementById('stat-left').textContent = Object.keys(teachers).length - counts.done;
        }

        function resetUI() {
            selectedID = null;
            selectedStatus = null;
            document.querySelectorAll('.pin-box').forEach(b => b.value = '');
            document.getElementById('card-confirm').classList.add('hidden');
            document.getElementById('card-input').classList.remove('hidden');
            document.getElementById('submit-area').classList.add('hidden');
            document.querySelectorAll('.pin-box')[0].focus();
        }

        window.onload = () => {
            document.querySelectorAll('.pin-box')[0].focus();
            renderLists();
        };
    </script>
</body>
</html>
