<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>تحدي الأذكياء</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Tajawal:wght@400;700;900&display=swap');
        
        body {
            font-family: 'Tajawal', sans-serif;
            background-color: #f1f5f9;
            touch-action: manipulation;
            -webkit-tap-highlight-color: transparent;
            margin: 0;
            padding: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
        }

        .neo-brutalism {
            border: 4px solid #000;
            box-shadow: 6px 6px 0px 0px #000;
        }

        /* لعبة الخطوط */
        .dot { width: 12px; height: 12px; background: #000; border-radius: 50%; z-index: 20; position: absolute; }
        .line { position: absolute; background: #cbd5e1; cursor: pointer; transition: all 0.2s; z-index: 10; border-radius: 4px; }
        .line.active { z-index: 11; cursor: default; }
        .line-h { height: 10px; width: 45px; transform: translateY(-5px); }
        .line-v { width: 10px; height: 45px; transform: translateX(-5px); }
        
        .box-fill { 
            position: absolute; 
            display: flex; 
            align-items: center; 
            justify-content: center; 
            font-weight: 900; 
            font-size: 1rem; 
            z-index: 5; 
            transition: transform 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275); 
            transform: scale(0); 
            border-radius: 8px; 
        }
        .box-fill.show { transform: scale(1); }

        /* لعبة XO */
        .xo-cell { 
            aspect-ratio: 1/1; 
            display: flex; 
            align-items: center; 
            justify-content: center; 
            font-size: 3rem; 
            font-weight: 900; 
            background: #fff; 
            border: 4px solid #000; 
            cursor: pointer; 
            border-radius: 12px;
        }

        .screen { display: none; }
        .screen.active { display: block; }

        #settings-menu { transition: transform 0.4s ease-in-out; transform: translateY(100%); }
        #settings-menu.open { transform: translateY(0); }
    </style>
</head>
<body>

    <div class="max-w-md w-full relative">
        <!-- شريط التنقل العلوي -->
        <div class="flex justify-center gap-3 mb-6">
            <button onclick="switchGame('dots')" id="tab-dots" class="flex-1 py-4 bg-black text-white border-2 border-black font-black rounded-2xl shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] active:translate-y-1">الخطوط</button>
            <button onclick="switchGame('xo')" id="tab-xo" class="flex-1 py-4 bg-white text-black border-2 border-black font-black rounded-2xl shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] active:translate-y-1">X-O</button>
            <button onclick="toggleSettings()" class="p-4 bg-yellow-400 border-2 border-black rounded-2xl shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]">⚙️</button>
        </div>

        <!-- لعبة الخطوط -->
        <div id="dots-screen" class="screen active neo-brutalism bg-white rounded-[40px] p-6">
            <h2 class="text-xl font-black text-center mb-6">تحدي النقاط والخطوط</h2>
            <div class="grid grid-cols-2 gap-4 mb-6">
                <div id="p1-card" class="p-3 border-2 border-black rounded-2xl bg-blue-50 text-center">
                    <p id="p1-label" class="text-[10px] font-bold">أنت</p>
                    <p id="p1-score" class="text-3xl font-black text-blue-600">0</p>
                </div>
                <div id="p2-card" class="p-3 border-2 border-black rounded-2xl bg-white text-center">
                    <p id="p2-label" class="text-[10px] font-bold">الروبوت</p>
                    <p id="p2-score" class="text-3xl font-black text-red-600">0</p>
                </div>
            </div>
            <div id="dots-status" class="text-center font-bold text-xs mb-4 py-2 bg-slate-100 border-2 border-black rounded-full italic">دورك الآن</div>
            <div class="flex justify-center mb-8">
                <div id="dots-container" class="relative bg-white border-2 border-black p-2 rounded-xl" style="width: 280px; height: 280px;"></div>
            </div>
            <button onclick="initDots()" class="w-full bg-black text-white font-black py-4 rounded-xl border-2 border-black shadow-[4px_4px_0px_0px_rgba(37,99,235,1)]">إعادة البدء</button>
        </div>

        <!-- لعبة XO -->
        <div id="xo-screen" class="screen neo-brutalism bg-white rounded-[40px] p-8">
            <h2 class="text-2xl font-black text-center mb-6">تحدي X - O</h2>
            <div id="xo-status" class="text-center font-bold mb-6 py-2 bg-slate-100 border-2 border-black rounded-full">دورك (X)</div>
            <div id="xo-board" class="grid grid-cols-3 gap-4 mb-8"></div>
            <button onclick="initXO()" class="w-full bg-black text-white font-black py-4 rounded-xl border-2 border-black shadow-[4px_4px_0px_0px_rgba(239,68,68,1)]">إعادة البدء</button>
        </div>

        <!-- القائمة المنبثقة للإعدادات -->
        <div id="settings-overlay" onclick="toggleSettings()" class="hidden fixed inset-0 bg-black/60 z-40"></div>
        <div id="settings-menu" class="fixed bottom-0 left-0 right-0 bg-white border-t-4 border-black p-8 rounded-t-[40px] z-50">
            <h3 class="text-xl font-black mb-6 text-center">إعدادات اللاعبين</h3>
            <div class="space-y-6">
                <div class="flex gap-4">
                    <button id="opt-ai" onclick="setMode('ai')" class="flex-1 py-4 border-2 border-black rounded-2xl font-bold bg-black text-white">ضد الروبوت (ذكي) 🤖</button>
                    <button id="opt-friend" onclick="setMode('friend')" class="flex-1 py-4 border-2 border-black rounded-2xl font-bold bg-white">ضد صديق 👥</button>
                </div>
                <div class="space-y-3">
                    <input type="text" id="name1" placeholder="اسمك" class="w-full p-4 border-2 border-black rounded-2xl font-bold outline-none">
                    <div id="friend-name-container" class="hidden">
                        <input type="text" id="name2" placeholder="اسم الخصم" class="w-full p-4 border-2 border-black rounded-2xl font-bold outline-none">
                    </div>
                </div>
                <button onclick="saveSettings()" class="w-full bg-blue-600 text-white py-5 rounded-3xl font-black text-xl border-2 border-black shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]">حفظ وتطبيق</button>
            </div>
        </div>
    </div>

    <!-- نافذة النتيجة النهائية -->
    <div id="modal" class="hidden fixed inset-0 bg-black/90 flex items-center justify-center z-[100] p-6">
        <div class="bg-white border-4 border-black p-10 rounded-[50px] max-w-sm w-full text-center">
            <div id="result-text" class="text-3xl font-black mb-10 leading-tight"></div>
            <button onclick="closeModalAndRestart()" class="w-full bg-black text-white py-5 rounded-3xl font-black text-xl border-2 border-black">لعب مرة أخرى</button>
        </div>
    </div>

    <script>
        let gameMode = 'ai';
        let playerNames = { p1: "أنت", p2: "الروبوت" };
        let currentApp = 'dots';

        function switchGame(app) {
            currentApp = app;
            document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
            document.getElementById(app + '-screen').classList.add('active');
            
            const bDots = document.getElementById('tab-dots');
            const bXO = document.getElementById('tab-xo');
            
            bDots.className = app === 'dots' ? "flex-1 py-4 bg-black text-white border-2 border-black font-black rounded-2xl shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]" : "flex-1 py-4 bg-white text-black border-2 border-black font-black rounded-2xl shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]";
            bXO.className = app === 'xo' ? "flex-1 py-4 bg-black text-white border-2 border-black font-black rounded-2xl shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]" : "flex-1 py-4 bg-white text-black border-2 border-black font-black rounded-2xl shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]";
            
            app === 'dots' ? initDots() : initXO();
        }

        function toggleSettings() {
            document.getElementById('settings-menu').classList.toggle('open');
            document.getElementById('settings-overlay').classList.toggle('hidden');
        }

        function setMode(m) {
            gameMode = m;
            document.getElementById('opt-ai').className = m === 'ai' ? 'flex-1 py-4 border-2 border-black rounded-2xl font-bold bg-black text-white' : 'flex-1 py-4 border-2 border-black rounded-2xl font-bold bg-white';
            document.getElementById('opt-friend').className = m === 'friend' ? 'flex-1 py-4 border-2 border-black rounded-2xl font-bold bg-black text-white' : 'flex-1 py-4 border-2 border-black rounded-2xl font-bold bg-white';
            document.getElementById('friend-name-container').style.display = m === 'friend' ? 'block' : 'none';
        }

        function saveSettings() {
            const n1 = document.getElementById('name1').value.trim();
            const n2 = document.getElementById('name2').value.trim();
            playerNames.p1 = n1 || "اللاعب 1";
            playerNames.p2 = gameMode === 'ai' ? "الروبوت" : (n2 || "اللاعب 2");
            toggleSettings();
            currentApp === 'dots' ? initDots() : initXO();
        }

        function closeModalAndRestart() {
            document.getElementById('modal').classList.add('hidden');
            currentApp === 'dots' ? initDots() : initXO();
        }

        // --- الخطوط (ذكاء مطور) ---
        let dLines = {}, dBoxes = {}, dScores = [0,0], dTurn = 1;
        const G = 6;

        function initDots() {
            dLines = {}; dBoxes = {}; dScores = [0,0]; dTurn = 1;
            document.getElementById('p1-score').innerText = "0";
            document.getElementById('p2-score').innerText = "0";
            document.getElementById('p1-label').innerText = playerNames.p1;
            document.getElementById('p2-label').innerText = playerNames.p2;
            const container = document.getElementById('dots-container');
            container.innerHTML = '';

            for(let r=0; r<G; r++) for(let c=0; c<G; c++) {
                const dot = document.createElement('div'); dot.className = 'dot';
                dot.style.top = (r*45+25)+'px'; dot.style.left = (c*45+25)+'px';
                container.appendChild(dot);
            }

            const makeL = (r,c,t) => {
                const id = `${t}-${r}-${c}`;
                const l = document.createElement('div'); l.className = `line line-${t}`; l.id = id;
                l.style.top = (r*45+30)+'px'; l.style.left = (c*45+30)+'px';
                l.onclick = () => { if(!dLines[id] && (gameMode==='friend' || dTurn===1)) moveD(id); };
                container.appendChild(l);
            }
            for(let r=0; r<G; r++) for(let c=0; c<G-1; c++) makeL(r,c,'h');
            for(let r=0; r<G-1; r++) for(let c=0; c<G; c++) makeL(r,c,'v');
            updateUI();
        }

        function moveD(id) {
            if(dLines[id]) return;
            dLines[id] = dTurn;
            document.getElementById(id).classList.add('active');
            document.getElementById(id).style.backgroundColor = dTurn === 1 ? '#2563eb' : '#dc2626';
            
            let scored = false;
            for(let r=0; r<G-1; r++) for(let c=0; c<G-1; c++) {
                if(!dBoxes[`${r}-${c}`] && dLines[`h-${r}-${c}`] && dLines[`h-${r+1}-${c}`] && dLines[`v-${r}-${c}`] && dLines[`v-${r}-${c+1}`]) {
                    dBoxes[`${r}-${c}`] = dTurn; dScores[dTurn-1]++; scored = true;
                    fillBox(r,c,dTurn);
                }
            }
            document.getElementById('p1-score').innerText = dScores[0];
            document.getElementById('p2-score').innerText = dScores[1];
            if(!scored) dTurn = dTurn === 1 ? 2 : 1;
            updateUI();
            if(dScores[0]+dScores[1] === 25) {
                const win = dScores[0]>dScores[1]?playerNames.p1:playerNames.p2;
                document.getElementById('result-text').innerText = `انتهى التحدي!\nالفائز: ${win}`;
                document.getElementById('modal').classList.remove('hidden');
            } else if(dTurn===2 && gameMode==='ai') setTimeout(smartAI, 500);
        }

        function fillBox(r,c,p) {
            const f = document.createElement('div'); f.className = 'box-fill';
            f.style.top = (r*45+34)+'px'; f.style.left = (c*45+34)+'px'; f.style.width='38px'; f.style.height='38px';
            f.style.backgroundColor = p === 1 ? '#dbeafe' : '#fee2e2';
            f.innerText = (p === 2 && gameMode === 'ai') ? '🤖' : playerNames['p'+p][0];
            document.getElementById('dots-container').appendChild(f);
            setTimeout(() => f.classList.add('show'), 50);
        }

        function updateUI() {
            document.getElementById('dots-status').innerText = `دور: ${dTurn===1?playerNames.p1:playerNames.p2}`;
            document.getElementById('p1-card').style.opacity = dTurn===1?'1':'0.5';
            document.getElementById('p2-card').style.opacity = dTurn===2?'1':'0.5';
        }

        function smartAI() {
            const av = [];
            for(let r=0; r<G; r++) for(let c=0; c<G-1; c++) if(!dLines[`h-${r}-${c}`]) av.push(`h-${r}-${c}`);
            for(let r=0; r<G-1; r++) for(let c=0; c<G; c++) if(!dLines[`v-${r}-${c}`]) av.push(`v-${r}-${c}`);
            
            // اقتناص المربعات
            for(let m of av) if(checkWin(m)) { moveD(m); return; }
            // تجنب الحركات الخطرة
            const safe = av.filter(m => !isDanger(m));
            moveD(safe.length?safe[Math.floor(Math.random()*safe.length)]:av[Math.floor(Math.random()*av.length)]);
        }

        function checkWin(m) {
            const [t,r,c] = m.split('-').map((v,i)=>i>0?parseInt(v):v);
            const chk = (br,bc) => {
                if(br<0||br>=G-1||bc<0||bc>=G-1) return false;
                let cn = 0;
                if(dLines[`h-${br}-${bc}`] || m === `h-${br}-${bc}`) cn++;
                if(dLines[`h-${br+1}-${bc}`] || m === `h-${br+1}-${bc}`) cn++;
                if(dLines[`v-${br}-${bc}`] || m === `v-${br}-${bc}`) cn++;
                if(dLines[`v-${br}-${bc+1}`] || m === `v-${br}-${bc+1}`) cn++;
                return cn === 4;
            };
            return t==='h'?(chk(r-1,c)||chk(r,c)):(chk(r,c-1)||chk(r,c));
        }

        function isDanger(m) {
            const [t,r,c] = m.split('-').map((v,i)=>i>0?parseInt(v):v);
            const chk = (br,bc) => {
                if(br<0||br>=G-1||bc<0||bc>=G-1) return false;
                let cn = 0;
                if(dLines[`h-${br}-${bc}`] || m === `h-${br}-${bc}`) cn++;
                if(dLines[`h-${br+1}-${bc}`] || m === `h-${br+1}-${bc}`) cn++;
                if(dLines[`v-${br}-${bc}`] || m === `v-${br}-${bc}`) cn++;
                if(dLines[`v-${br}-${bc+1}`] || m === `v-${br}-${bc+1}`) cn++;
                return cn === 3;
            };
            return t==='h'?(chk(r-1,c)||chk(r,c)):(chk(r,c-1)||chk(r,c));
        }

        // --- XO (Minimax) ---
        let xoB = Array(9).fill(''), xoT = 'X', xoA = true;
        function initXO() {
            xoB = Array(9).fill(''); xoT = 'X'; xoA = true;
            document.getElementById('xo-status').innerText = `دور: ${playerNames.p1}`;
            const container = document.getElementById('xo-board');
            container.innerHTML = '';
            for(let i=0; i<9; i++) {
                const c = document.createElement('div'); c.className = 'xo-cell';
                c.onclick = () => { if(xoA && !xoB[i] && (gameMode==='friend' || xoT==='X')) playX(i); };
                container.appendChild(c);
            }
        }
        function playX(i) {
            xoB[i] = xoT; drawX();
            if(!checkX()) {
                xoT = xoT === 'X' ? 'O' : 'X';
                document.getElementById('xo-status').innerText = `دور: ${xoT === 'X' ? playerNames.p1 : playerNames.p2}`;
                if(gameMode === 'ai' && xoT === 'O') { xoA = false; setTimeout(aiX, 500); }
            }
        }
        function drawX() {
            const cs = document.getElementById('xo-board').children;
            xoB.forEach((v, i) => { cs[i].innerText = v; cs[i].style.color = v === 'X' ? '#2563eb' : '#dc2626'; });
        }
        function checkX() {
            const w = [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
            for(let s of w) if(xoB[s[0]] && xoB[s[0]]===xoB[s[1]] && xoB[s[0]]===xoB[s[2]]) {
                document.getElementById('result-text').innerText = `الفائز: ${xoB[s[0]]==='X'?playerNames.p1:playerNames.p2}`;
                document.getElementById('modal').classList.remove('hidden');
                xoA = false; return true;
            }
            if(!xoB.includes('')) { document.getElementById('result-text').innerText = "تعادل!"; document.getElementById('modal').classList.remove('hidden'); return true; }
            return false;
        }
        function aiX() {
            let best = -Infinity, move;
            for(let i=0; i<9; i++) if(!xoB[i]) {
                xoB[i] = 'O'; let s = minimax(xoB, 0, false); xoB[i] = '';
                if(s > best) { best = s; move = i; }
            }
            xoB[move] = 'O'; drawX(); if(!checkX()) { xoT = 'X'; xoA = true; }
        }
        function minimax(b, d, m) {
            const w = [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
            for(let s of w) if(b[s[0]] && b[s[0]]===b[s[1]] && b[s[0]]===b[s[2]]) return b[s[0]]==='O'?10-d:d-10;
            if(!b.includes('')) return 0;
            if(m) {
                let s = -Infinity;
                for(let i=0; i<9; i++) if(!b[i]){ b[i]='O'; s=Math.max(s, minimax(b, d+1, false)); b[i]=''; }
                return s;
            } else {
                let s = Infinity;
                for(let i=0; i<9; i++) if(!b[i]){ b[i]='X'; s=Math.min(s, minimax(b, d+1, true)); b[i]=''; }
                return s;
            }
        }

        window.onload = () => switchGame('dots');
    </script>
</body>
</html>

