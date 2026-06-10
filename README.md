<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jelajah Rahasia - Ultimate Traps & Surprises</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fredoka+One&family=Nunito:wght@400;700;900&display=swap');
        
        body {
            font-family: 'Nunito', sans-serif;
            background: linear-gradient(135deg, #0f172a, #1e293b, #0f172a);
            background-attachment: fixed;
            color: #fff;
            text-align: center;
            margin: 0;
            padding: 20px;
            overflow-x: hidden;
            transition: background 1.5s ease-in-out;
        }

        /* --- TEMA PASANGAN --- */
        body.theme-pasangan {
            background: linear-gradient(135deg, #4c1d95, #be185d, #4c1d95);
        }
        body.theme-pasangan #board {
            background: rgba(253, 164, 175, 0.1);
            border: 2px solid rgba(244, 114, 182, 0.5);
            box-shadow: 0 10px 50px rgba(225, 29, 72, 0.4);
        }
        body.theme-pasangan h1 { color: #fecdd3; text-shadow: 0 4px 20px rgba(244, 63, 94, 0.6); }

        /* --- TEMA TEMAN --- */
        body.theme-teman {
            background: linear-gradient(135deg, #0f766e, #0369a1, #0f766e);
        }
        body.theme-teman #board {
            background: rgba(56, 189, 248, 0.1);
            border: 2px solid rgba(56, 189, 248, 0.5);
            box-shadow: 0 10px 50px rgba(2, 132, 199, 0.4);
        }
        body.theme-teman h1 { color: #bae6fd; text-shadow: 0 4px 20px rgba(14, 165, 233, 0.6); }

        h1 { font-family: 'Fredoka One', cursive; font-size: 40px; margin-bottom: 5px; transition: color 1s; }
        
        #setup-screen {
            background: rgba(15, 23, 42, 0.85); backdrop-filter: blur(20px);
            padding: 40px; border-radius: 30px; max-width: 450px;
            margin: 50px auto; box-shadow: 0 20px 60px rgba(0,0,0,0.7);
            border: 1px solid rgba(255,255,255,0.1);
        }
        .input-group { margin-bottom: 20px; text-align: left; }
        .input-group label { display: block; margin-bottom: 8px; font-weight: bold; color: #cbd5e1; font-size: 15px;}
        select, input[type="text"] {
            width: 100%; padding: 15px; border-radius: 12px; border: none; box-sizing: border-box;
            background: rgba(0,0,0,0.4); color: white; font-family: 'Nunito', sans-serif; outline: none;
            font-size: 16px; border: 2px solid transparent; transition: all 0.3s;
        }
        select:focus, input[type="text"]:focus { border: 2px solid #fb7185; }
        ::placeholder { color: rgba(255,255,255,0.2); }

        #game-screen { display: none; }
        .info-panel { 
            background: rgba(0,0,0,0.6); padding: 25px 50px; border-radius: 25px; 
            display: inline-block; margin-bottom: 20px; border: 1px solid rgba(255,255,255,0.08);
            backdrop-filter: blur(10px);
        }
        
        .scene {
            width: 90px; height: 90px; perspective: 1500px; margin: 30px auto; cursor: pointer;
            -webkit-tap-highlight-color: transparent;
        }
        .cube {
            width: 100%; height: 100%; position: relative; transform-style: preserve-3d;
            transform: translateZ(-45px) rotateX(-20deg) rotateY(-20deg);
            transition: transform 4.5s cubic-bezier(0.19, 1, 0.22, 1);
            will-change: transform;
        }
        
        .face {
            position: absolute; width: 90px; height: 90px;
            background: radial-gradient(circle, #ffffff 0%, #e2e8f0 100%);
            border: 2px solid #94a3b8; border-radius: 25px; 
            box-shadow: inset 0 0 15px rgba(0,0,0,0.2), 0 5px 20px rgba(0,0,0,0.4);
            display: grid; grid-template-columns: repeat(3, 1fr); grid-template-rows: repeat(3, 1fr);
            gap: 2px; padding: 12px; box-sizing: border-box; backface-visibility: hidden;
        }
        
        .pip {
            display: block; width: 16px; height: 16px; background-color: #1e293b;
            border-radius: 50%; box-shadow: inset 0 3px 5px rgba(0,0,0,0.6); align-self: center; justify-self: center;
        }
        .face-1 .pip { width: 24px; height: 24px; background-color: #e11d48; box-shadow: inset 0 4px 6px rgba(0,0,0,0.5); }

        .front  { transform: rotateY(  0deg) translateZ(45px); grid-template-areas: ". . ." ". a ." ". . ."; }
        .right  { transform: rotateY( 90deg) translateZ(45px); grid-template-areas: "a . ." ". . ." ". . b"; }
        .bottom { transform: rotateX(-90deg) translateZ(45px); grid-template-areas: "a . ." ". b ." ". . c"; }
        .top    { transform: rotateX( 90deg) translateZ(45px); grid-template-areas: "a . b" ". . ." "c . d"; }
        .back   { transform: rotateY(180deg) translateZ(45px); grid-template-areas: "a . b" ". c ." "d . e"; }
        .left   { transform: rotateY(-90deg) translateZ(45px); grid-template-areas: "a . b" "c . d" "e . f"; }

        .p-a { grid-area: a; } .p-b { grid-area: b; } .p-c { grid-area: c; }
        .p-d { grid-area: d; } .p-e { grid-area: e; } .p-f { grid-area: f; }

        #board-container { display: flex; justify-content: center; margin-top: 10px; padding-bottom: 40px; }
        #board {
            display: grid; grid-template-columns: repeat(8, 1fr); gap: 8px; width: 100%; max-width: 850px;
            background: rgba(255,255,255,0.05); padding: 15px; border-radius: 20px; transition: all 1s ease;
        }
        .cell {
            background: rgba(0,0,0,0.2); height: 85px; border-radius: 15px;
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            position: relative; transition: all 0.3s; border: 1px solid transparent;
        }
        .cell span { position: absolute; top: 4px; left: 6px; font-size: 11px; opacity: 0.6; font-weight: bold; }
        
        .cell.safe { background: rgba(16, 185, 129, 0.2); border: 1px solid rgba(16, 185, 129, 0.5); color: #6ee7b7; } 
        .cell.mystery { background: rgba(139, 92, 246, 0.2); border: 1px solid rgba(139, 92, 246, 0.5); color: #c4b5fd; } 
        .cell.teleport-up { background: rgba(56, 189, 248, 0.2); border: 1px solid rgba(56, 189, 248, 0.5); color: #7dd3fc; } 
        .cell.teleport-down { background: rgba(244, 63, 94, 0.2); border: 1px solid rgba(244, 63, 94, 0.5); color: #fca5a5; } 
        .cell.finish { background: rgba(251, 191, 36, 0.3); border: 2px solid #fbbf24; box-shadow: 0 0 15px rgba(251, 191, 36, 0.4); }

        .token-container {
            position: absolute; bottom: 5px; display: flex; gap: 2px; flex-wrap: wrap; justify-content: center; width: 100%;
        }
        .token {
            font-size: 26px; filter: drop-shadow(0 4px 6px rgba(0,0,0,0.8));
            animation: bounce 1s infinite alternate; transition: all 0.3s ease;
        }
        @keyframes bounce { from { transform: translateY(0); } to { transform: translateY(-5px); } }

        #game-log { margin: 15px auto; font-size: 16px; min-height: 25px; font-weight: bold; color: #e2e8f0; max-width: 650px; line-height: 1.4; }

        #modal {
            display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.85); justify-content: center; align-items: center; z-index: 100; backdrop-filter: blur(8px);
        }
        .modal-content {
            background: white; color: #1e293b; padding: 40px; border-radius: 30px; max-width: 380px; text-align: center;
            box-shadow: 0 0 60px rgba(0,0,0,0.5); transform: scale(0.5); opacity: 0; transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            border: 6px solid #cbd5e1;
        }
        .modal-content.show { transform: scale(1); opacity: 1; }
        .modal-content h2 { font-family: 'Fredoka One', cursive; font-size: 32px; margin-top: 0; margin-bottom: 10px; color: #1e293b; }
        #modal-target { font-weight: 900; background: #f1f5f9; padding: 5px 12px; border-radius: 8px; font-size: 18px; border: 2px solid #cbd5e1;}
        .modal-content p#card-text { font-size: 20px; line-height: 1.5; margin-top: 25px; font-style: italic; color: #0f172a; font-weight: 700; }
        
        button.main-btn {
            background: linear-gradient(to right, #3b82f6, #8b5cf6); color: white; border: none; padding: 15px 25px;
            font-size: 18px; font-family: 'Fredoka One', cursive; border-radius: 12px; cursor: pointer; width: 100%;
            margin-top: 25px; transition: all 0.2s; box-shadow: 0 4px 15px rgba(59, 130, 246, 0.4);
        }
        button.main-btn:hover { transform: translateY(-3px); box-shadow: 0 8px 25px rgba(59, 130, 246, 0.6); }
    </style>
</head>
<body>

    <div id="setup-screen">
        <h1 style="color: #fff; text-shadow: none;">Jelajah Rahasia</h1>
        <p style="color: #94a3b8; margin-bottom: 30px; font-size: 16px;">Isi nama pemain untuk memulai petualangan!</p>
        
        <div class="input-group">
            <label>Pilih Suasana Game</label>
            <select id="game-mode">
                <option value="pasangan">💕 Mode Pasangan (Banyak Kejutan Rahasia & Intim)</option>
                <option value="teman">🍻 Mode Teman (Banyak Jebakan Mundur & Rusuh)</option>
            </select>
        </div>

        <div class="input-group">
            <label>Pemain 1 (🦊)</label>
            <input type="text" id="p1-name" value="player 1">
        </div>
        <div class="input-group">
            <label>Pemain 2 (🐰)</label>
            <input type="text" id="p2-name" value="player 2">
        </div>
        <div class="input-group">
            <label>Pemain 3 (🐯) (Opsional)</label>
            <input type="text" id="p3-name" placeholder="player 3">
        </div>
        <div class="input-group">
            <label>Pemain 4 (🐼) (Opsional)</label>
            <input type="text" id="p4-name" placeholder="player 4">
        </div>

        <button class="main-btn" onclick="startGame()">Mulai Game</button>
    </div>

    <div id="game-screen">
        <h1>Jelajah Rahasia</h1>
        <div class="info-panel">
            <h3 id="turn-info" style="margin: 0 0 10px 0; font-size: 22px;">Giliran: -</h3>
            
            <div class="scene" onclick="rollDice()" id="dice-btn" title="Klik untuk mengocok">
                <div class="cube" id="cube">
                    <div class="face front face-1"><span class="pip p-a"></span></div>
                    <div class="face right"><span class="pip p-a"></span><span class="pip p-b"></span></div>
                    <div class="face bottom"><span class="pip p-a"></span><span class="pip p-b"></span><span class="pip p-c"></span></div>
                    <div class="face top"><span class="pip p-a"></span><span class="pip p-b"></span><span class="pip p-c"></span><span class="pip p-d"></span></div>
                    <div class="face back"><span class="pip p-a"></span><span class="pip p-b"></span><span class="pip p-c"></span><span class="pip p-d"></span><span class="pip p-e"></span></div>
                    <div class="face left"><span class="pip p-a"></span><span class="pip p-b"></span><span class="pip p-c"></span><span class="pip p-d"></span><span class="pip p-e"></span><span class="pip p-f"></span></div>
                </div>
            </div>
            
            <p id="dice-result" style="margin: 10px 0 0 0; color: #cbd5e1; font-weight: bold;">Klik dadu untuk mengocok!</p>
        </div>
        
        <div id="game-log">Menyiapkan Arena...</div>

        <div id="board-container">
            <div id="board"></div>
        </div>
    </div>

    <div id="modal">
        <div class="modal-content" id="modal-box">
            <h2 id="modal-title-text">KARTU HUKUMAN!</h2>
            <div style="margin-top: 15px; font-weight: 700; font-size: 16px;">Target: <span id="modal-target">Pemain</span></div>
            <p id="card-text">Isi tantangan.</p>
            <button class="main-btn" id="modal-btn" onclick="closeModal()">Selesai & Lanjut</button>
        </div>
    </div>

    <script>
        // Database Pasangan diperbanyak kejutan fisiknya
        const kartuPasangan = [
            "Apa satu hal yang paling kamu inginkan dari aku tapi belum pernah tersampaikan?",
            "Sebutkan satu sifat atau kebiasaanku yang paling sering bikin kamu geregetan.",
            "Ceritakan momen spesifik di mana kamu ngerasa paling mencintai aku.",
            "Tatap mataku tanpa berkedip selama 30 detik, yang tertawa duluan kalah.",
            "Pijatan Rahasia: Berikan pijatan lembut di kepala atau pundakku selama 2 menit.",
            "Sentuhan Manis: Genggam tanganku dan jangan dilepas sampai giliranmu yang selanjutnya selesai.",
            "Apa panggilan sayang yang paling kamu suka kalau aku yang ngucapin?",
            "Kejutan: Cium pipi kanan dan kiri lawan mainmu sekarang.",
            "Jika kita bisa pergi liburan ke mana saja besok berdua, ke mana kamu akan membawa aku?",
            "Kejutan: Peluk aku dari samping sambil terus main game ini selama 3 menit.",
            "Jujur, apa ketakutan terbesarmu dalam hubungan kita?",
            "Kejutan: Belai rambutku atau usap punggungku selama 1 menit penuh."
        ];

        const kartuTeman = [
            "Siapa orang yang paling tidak kamu sukai di ruangan ini dan jelaskan alasannya jujur.",
            "Biarkan pemain di sebelah kananmu melihat 5 history pencarian YouTube terakhirmu.",
            "Sebutkan satu rahasia memalukan yang belum pernah kamu ceritakan ke siapa pun.",
            "Bicara menggunakan aksen bayi atau logat daerah lain sampai giliranmu berikutnya.",
            "Apa kebohongan terbesar yang pernah kamu katakan kepada orang tuamu?",
            "Tantangan: Selfie dengan ekspresi paling jelek dan kirim ke grup chat.",
            "Sebutkan 3 hal positif dari teman di sebelah kirimu.",
            "Jujur, siapa di ruangan ini yang menurutmu paling pintar?",
            "Tantangan: Lakukan push-up 10 kali sekarang juga.",
            "Ceritakan kisah cinta paling absurd yang pernah kamu alami."
        ];

        let players = [];
        let currentTurn = 0;
        let mode = "pasangan";
        const totalCells = 64; 
        const avatars = ["🦊", "🐰", "🐯", "🐼"];
        let isRolling = false;
        
        // Tambahan array untuk kotak rahasia tak terlihat
        let specialCells = { mystery: [], hiddenMystery: [], safe: [], teleportUp: {}, teleportDown: {} };

        // --- SISTEM AUDIO ---
        let audioCtx;
        function initAudio() {
            if(!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            if(audioCtx.state === 'suspended') audioCtx.resume();
        }

        function playThemeSound(theme) {
            if(!audioCtx) return;
            let osc = audioCtx.createOscillator();
            let gain = audioCtx.createGain();
            osc.connect(gain); gain.connect(audioCtx.destination);

            if (theme === 'pasangan') {
                osc.type = 'sine';
                osc.frequency.setValueAtTime(261.63, audioCtx.currentTime); 
                osc.frequency.setValueAtTime(329.63, audioCtx.currentTime + 0.2); 
                osc.frequency.setValueAtTime(392.00, audioCtx.currentTime + 0.4); 
                osc.frequency.setValueAtTime(523.25, audioCtx.currentTime + 0.6); 
                gain.gain.setValueAtTime(0.2, audioCtx.currentTime);
                gain.gain.linearRampToValueAtTime(0, audioCtx.currentTime + 2);
                osc.start(); osc.stop(audioCtx.currentTime + 2);
            } else {
                osc.type = 'square';
                osc.frequency.setValueAtTime(440, audioCtx.currentTime); 
                osc.frequency.setValueAtTime(554.37, audioCtx.currentTime + 0.1); 
                osc.frequency.setValueAtTime(659.25, audioCtx.currentTime + 0.2); 
                gain.gain.setValueAtTime(0.1, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 1);
                osc.start(); osc.stop(audioCtx.currentTime + 1);
            }
        }

        function playSound(type) {
            if(!audioCtx) return;
            let osc = audioCtx.createOscillator();
            let gain = audioCtx.createGain();
            osc.connect(gain); gain.connect(audioCtx.destination);

            if(type === 'step') { 
                osc.type = 'sine'; osc.frequency.setValueAtTime(500, audioCtx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(700, audioCtx.currentTime + 0.08);
                gain.gain.setValueAtTime(0.15, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.08);
                osc.start(); osc.stop(audioCtx.currentTime + 0.08);
            } 
            else if(type === 'card') { 
                osc.type = 'triangle'; osc.frequency.setValueAtTime(350, audioCtx.currentTime);
                osc.frequency.setValueAtTime(450, audioCtx.currentTime + 0.08);
                osc.frequency.setValueAtTime(550, audioCtx.currentTime + 0.16);
                gain.gain.setValueAtTime(0.3, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.6);
                osc.start(); osc.stop(audioCtx.currentTime + 0.6);
            }
            else if(type === 'kick') { // Suara Efek Tendangan Baru
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(150, audioCtx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(30, audioCtx.currentTime + 0.4);
                gain.gain.setValueAtTime(0.4, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.4);
                osc.start(); osc.stop(audioCtx.currentTime + 0.4);
            }
        }

        let rollingInterval;
        function playRollingSound() {
            if(!audioCtx) return;
            let count = 0;
            rollingInterval = setInterval(() => {
                if(count > 28) { clearInterval(rollingInterval); return; }
                let osc = audioCtx.createOscillator(); let gain = audioCtx.createGain();
                osc.connect(gain); gain.connect(audioCtx.destination);
                osc.type = 'triangle';
                osc.frequency.setValueAtTime(800 + Math.random() * 200, audioCtx.currentTime);
                gain.gain.setValueAtTime(0.05, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.04);
                osc.start(); osc.stop(audioCtx.currentTime + 0.04);
                count++;
            }, 140);
        }

        // --- FUNGSI GAME UTAMA ---
        function startGame() {
            initAudio();
            mode = document.getElementById("game-mode").value;
            players = []; 

            for (let i = 1; i <= 4; i++) {
                const name = document.getElementById(`p${i}-name`).value.trim();
                if (name === "" && i <= 2) { alert(`Pemain 1 dan Pemain 2 wajib diisi ya!`); return; }
                if(name !== "") { players.push({ id: i-1, name: name, position: 1, avatar: avatars[i-1] }); }
            }

            document.body.className = (mode === "pasangan") ? "theme-pasangan" : "theme-teman";
            playThemeSound(mode);

            const modalBtn = document.getElementById("modal-btn");
            const modalTitle = document.getElementById("modal-title-text");
            if(mode === "pasangan") {
                modalBtn.style.background = "linear-gradient(to right, #be185d, #f43f5e)";
                modalTitle.style.color = "#be185d";
            } else {
                modalBtn.style.background = "linear-gradient(to right, #0369a1, #0ea5e9)";
                modalTitle.style.color = "#0369a1";
            }

            document.getElementById("setup-screen").style.display = "none";
            document.getElementById("game-screen").style.display = "block";
            
            generateSpecialCells(); createBoard(); updateBoard(); updateTurnInfo();
            logGame(`Game dimulai! Mode: ${mode === 'pasangan' ? '💕 Romantis' : '🍻 Party'}. Giliran ${players[0].avatar} <b>${players[0].name}</b>.`);
        }

        function generateSpecialCells() {
            let available = [];
            for(let i = 2; i < totalCells; i++) available.push(i);
            available.sort(() => Math.random() - 0.5);

            // LOGIKA PEMBAGIAN KOTAK BERDASARKAN TEMA
            if (mode === "pasangan") {
                specialCells.mystery = available.splice(0, 8); // Kotak ❓ yang terlihat
                specialCells.hiddenMystery = available.splice(0, 15); // Kotak kejutan TANPA TANDA
                specialCells.safe = available.splice(0, 6);
                
                for(let i=0; i<4; i++) {
                    let start = available.pop(); let end = start + Math.floor(Math.random()*12)+4;
                    if(end >= totalCells) end = totalCells - 1; specialCells.teleportUp[start] = end;
                }
                for(let i=0; i<3; i++) {
                    let start = available.pop(); let end = start - Math.floor(Math.random()*12)-4;
                    if(end < 2) end = 2; specialCells.teleportDown[start] = end;
                }
            } else { // Tema Teman
                specialCells.mystery = available.splice(0, 10);
                specialCells.hiddenMystery = available.splice(0, 3);
                specialCells.safe = available.splice(0, 4);
                
                for(let i=0; i<3; i++) { // Lebih sedikit teleportasi maju
                    let start = available.pop(); let end = start + Math.floor(Math.random()*12)+4;
                    if(end >= totalCells) end = totalCells - 1; specialCells.teleportUp[start] = end;
                }
                for(let i=0; i<12; i++) { // JAUH LEBIH BANYAK jebakan mundur
                    let start = available.pop(); let end = start - Math.floor(Math.random()*15)-5;
                    if(end < 2) end = 2; specialCells.teleportDown[start] = end;
                }
            }
        }

        function createBoard() {
            const boardDiv = document.getElementById("board");
            boardDiv.innerHTML = "";
            for(let i = 1; i <= totalCells; i++) {
                let cell = document.createElement("div");
                cell.className = "cell"; cell.id = "cell-" + i;
                let label = `<span>${i}</span>`;
                
                if(i === 1) cell.innerHTML = `${label}🏠<br><small style="font-size:10px">Base</small>`;
                else if(i === totalCells) { cell.classList.add("finish"); cell.innerHTML = `${label}👑<br><small style="font-size:10px">Finish</small>`; }
                else if(specialCells.mystery.includes(i)) { cell.classList.add("mystery"); cell.innerHTML = `${label}❓`; }
                else if(specialCells.safe.includes(i)) { cell.classList.add("safe"); cell.innerHTML = `${label}🛡️`; }
                else if(specialCells.teleportUp[i]) { cell.classList.add("teleport-up"); cell.innerHTML = `${label}🚀<br><small style="font-size:10px">ke ${specialCells.teleportUp[i]}</small>`; }
                else if(specialCells.teleportDown[i]) { cell.classList.add("teleport-down"); cell.innerHTML = `${label}🕳️<br><small style="font-size:10px">ke ${specialCells.teleportDown[i]}</small>`; }
                // KOTAK HIDDEN MYSTERY SENGAJA TIDAK DIBERI STYLING APA-APA AGAR TERLIHAT BIASA
                else cell.innerHTML = `${label}`;

                let tokenContainer = document.createElement("div");
                tokenContainer.className = "token-container"; tokenContainer.id = "tokens-" + i;
                cell.appendChild(tokenContainer); boardDiv.appendChild(cell);
            }
        }

        function updateBoard() {
            for(let i = 1; i <= totalCells; i++) document.getElementById("tokens-" + i).innerHTML = "";
            players.forEach(player => {
                let pos = player.position > totalCells ? totalCells : player.position;
                let token = document.createElement("div");
                token.className = "token"; token.innerHTML = player.avatar;
                document.getElementById("tokens-" + pos).appendChild(token);
            });
        }

        function updateTurnInfo() {
            let cp = players[currentTurn];
            document.getElementById("turn-info").innerHTML = `Giliran: ${cp.avatar} <b>${cp.name}</b>`;
        }

        function logGame(msg) { document.getElementById("game-log").innerHTML = msg; }

        function rollDice() {
            if(isRolling) return;
            isRolling = true; initAudio();
            const player = players[currentTurn];
            document.getElementById("dice-result").innerHTML = `Mengocok...`;
            logGame(`${player.avatar} <b>${player.name}</b> sedang mengocok dadu.`);
            
            playRollingSound();

            let roll = Math.floor(Math.random() * 6) + 1;
            let cube = document.getElementById("cube");
            
            let spinX = (Math.floor(Math.random() * 4) + 6) * 360; 
            let spinY = (Math.floor(Math.random() * 4) + 6) * 360;

            let finalX = 0, finalY = 0;
            if(roll === 1) { finalX = 0; finalY = 0; }
            if(roll === 2) { finalX = 0; finalY = -90; }
            if(roll === 3) { finalX = 90; finalY = 0; }
            if(roll === 4) { finalX = -90; finalY = 0; }
            if(roll === 5) { finalX = 0; finalY = -180; }
            if(roll === 6) { finalX = 0; finalY = 90; }

            let spinZ = Math.floor(Math.random() * 2) * 360; 

            cube.style.transform = `translateZ(-45px) rotateX(${spinX + finalX}deg) rotateY(${spinY + finalY}deg) rotateZ(${spinZ}deg)`;

            setTimeout(() => {
                document.getElementById("dice-result").innerHTML = `Angka Dadu: <b>${roll}</b>`;
                movePlayerStepByStep(player, roll);
            }, 4600); 
        }

        async function movePlayerStepByStep(player, steps) {
            logGame(`${player.avatar} <b>${player.name}</b> mendapatkan dadu ${steps}. Mulai melangkah...`);
            for(let i = 0; i < steps; i++) {
                if(player.position >= totalCells) break;
                player.position++;
                updateBoard();
                playSound('step'); 
                await new Promise(resolve => setTimeout(resolve, 350));
            }
            checkSquareEffects(player);
        }

        function checkSquareEffects(player) {
            let cp = player.position;

            if(cp >= totalCells) {
                logGame(`🎉 SELAMAT! ${player.avatar} <b>${player.name}</b> mencapai Finish dan Menang!`);
                setTimeout(() => { alert(`🎉 Game Selesai! Pemenangnya adalah ${player.name}!`); location.reload(); }, 1000);
                return;
            }

            if(specialCells.teleportUp[cp]) {
                let target = specialCells.teleportUp[cp];
                logGame(`🚀 WHOOSH! ${player.avatar} <b>${player.name}</b> terbang maju ke kotak ${target}!`);
                player.position = target; updateBoard(); playSound('step');
                setTimeout(() => resolveCollision(player), 800);
                return;
            }
            if(specialCells.teleportDown[cp]) {
                let target = specialCells.teleportDown[cp];
                logGame(`🕳️ AWAS JEBAKAN! ${player.avatar} <b>${player.name}</b> jatuh kembali ke kotak ${target}!`);
                player.position = target; updateBoard(); playSound('step');
                setTimeout(() => resolveCollision(player), 800);
                return;
            }

            resolveCollision(player);
        }

        function resolveCollision(player) {
            let cp = player.position;
            let collision = false;

            if(cp !== 1 && cp !== totalCells && !specialCells.safe.includes(cp)) {
                for(let i = 0; i < players.length; i++) {
                    if(i !== currentTurn && players[i].position === cp) {
                        let victim = players[i];
                        victim.position = 1; collision = true;
                        playSound('kick'); // Panggil efek suara tendangan
                        logGame(`⚔️ BRAWL! ${player.avatar} <b>${player.name}</b> menendang ${victim.avatar} <b>${victim.name}</b> kembali ke Base!`);
                        updateBoard();
                    }
                }
            } else if (specialCells.safe.includes(cp)) {
                logGame(`🛡️ ${player.avatar} <b>${player.name}</b> aman di Zona Pelindung.`);
            }

            // Cek Kotak Misteri Biasa ATAU Kotak Misteri Tersembunyi
            if(specialCells.mystery.includes(cp)) {
                setTimeout(() => showCard(player, false), collision ? 1200 : 500);
            } else if(specialCells.hiddenMystery.includes(cp)) {
                setTimeout(() => showCard(player, true), collision ? 1200 : 500);
            } else {
                if (!collision) logGame(`${player.avatar} <b>${player.name}</b> mendarat di kotak ${cp}.`);
                setTimeout(nextTurn, collision ? 1500 : 800);
            }
        }

        function showCard(player, isHidden) {
            playSound('card'); 
            let deck = (mode === "pasangan") ? kartuPasangan : kartuTeman;
            let randomText = deck[Math.floor(Math.random() * deck.length)];
            
            if (isHidden) {
                document.getElementById("modal-title-text").innerHTML = "👻 KEJUTAN RAHASIA!";
                logGame(`👻 KEJUTAN! ${player.avatar} <b>${player.name}</b> menginjak jebakan kartu tersembunyi!`);
            } else {
                document.getElementById("modal-title-text").innerHTML = "KARTU HUKUMAN!";
                logGame(`⚠️ HUKUMAN! ${player.avatar} <b>${player.name}</b> mendarat di Kotak Misteri!`);
            }
            
            document.getElementById("modal-target").innerHTML = `${player.avatar} ${player.name}`;
            document.getElementById("card-text").style.color = (mode === "pasangan") ? "#be185d" : "#0369a1";
            document.getElementById("card-text").innerHTML = `"${randomText}"`;
            
            let modal = document.getElementById("modal");
            let box = document.getElementById("modal-box");
            modal.style.display = "flex";
            setTimeout(() => { box.classList.add("show"); }, 50);
        }

        function closeModal() {
            const player = players[currentTurn];
            let box = document.getElementById("modal-box");
            box.classList.remove("show");
            setTimeout(() => { 
                document.getElementById("modal").style.display = "none";
                logGame(`${player.avatar} <b>${player.name}</b> selesai. Ganti giliran.`);
                nextTurn(); 
            }, 300);
        }

        function nextTurn() {
            currentTurn++;
            if(currentTurn >= players.length) currentTurn = 0;
            updateTurnInfo();
            isRolling = false;
        }
    </script>
</body>
</html>
