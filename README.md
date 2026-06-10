<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Jelajah Rahasia - Ultimate Popup Dice Edition</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fredoka+One&family=Nunito:wght@400;700;900&display=swap');
        
        body {
            font-family: 'Nunito', sans-serif;
            background: linear-gradient(135deg, #0f172a, #1e293b, #0f172a);
            background-attachment: fixed;
            color: #fff;
            text-align: center;
            margin: 0;
            padding: 2vw;
            overflow-x: hidden;
            transition: background 1.5s ease-in-out;
        }

        /* --- TEMA --- */
        body.theme-pasangan { background: linear-gradient(135deg, #4c1d95, #be185d, #4c1d95); }
        body.theme-pasangan #board { background: rgba(253, 164, 175, 0.1); border: 2px solid rgba(244, 114, 182, 0.5); box-shadow: 0 10px 50px rgba(225, 29, 72, 0.4); }
        body.theme-pasangan h1 { color: #fecdd3; text-shadow: 0 4px 20px rgba(244, 63, 94, 0.6); }

        body.theme-teman { background: linear-gradient(135deg, #0f766e, #0369a1, #0f766e); }
        body.theme-teman #board { background: rgba(56, 189, 248, 0.1); border: 2px solid rgba(56, 189, 248, 0.5); box-shadow: 0 10px 50px rgba(2, 132, 199, 0.4); }
        body.theme-teman h1 { color: #bae6fd; text-shadow: 0 4px 20px rgba(14, 165, 233, 0.6); }

        h1 { font-family: 'Fredoka One', cursive; font-size: clamp(28px, 6vw, 40px); margin-bottom: 5px; transition: color 1s; }
        
        /* Tombol Musik Float */
        #music-btn {
            position: fixed; top: 20px; right: 20px; z-index: 1000;
            background: rgba(255,255,255,0.2); border: 2px solid rgba(255,255,255,0.5);
            color: white; border-radius: 50%; width: 50px; height: 50px;
            font-size: 24px; cursor: pointer; backdrop-filter: blur(10px);
            display: flex; align-items: center; justify-content: center;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3); transition: all 0.3s;
        }
        #music-btn:hover { transform: scale(1.1); background: rgba(255,255,255,0.3); }

        #setup-screen {
            background: rgba(15, 23, 42, 0.85); backdrop-filter: blur(20px);
            padding: clamp(20px, 5vw, 40px); border-radius: 30px; 
            width: 100%; max-width: 450px; box-sizing: border-box;
            margin: 5vh auto; box-shadow: 0 20px 60px rgba(0,0,0,0.7);
            border: 1px solid rgba(255,255,255,0.1);
        }
        .input-group { margin-bottom: 20px; text-align: left; display: flex; gap: 10px; align-items: center; }
        .input-group label { width: 100%; display: block; margin-bottom: 8px; font-weight: bold; color: #cbd5e1; font-size: clamp(13px, 3vw, 15px);}
        select, input[type="text"] {
            padding: 15px; border-radius: 12px; border: none; box-sizing: border-box;
            background: rgba(0,0,0,0.4); color: white; font-family: 'Nunito', sans-serif; outline: none;
            font-size: clamp(14px, 4vw, 16px); border: 2px solid transparent; transition: all 0.3s;
        }
        select { flex: 0 0 clamp(60px, 15vw, 70px); text-align: center; font-size: 20px; cursor: pointer; padding: 15px 5px; }
        input[type="text"] { flex: 1; width: 100%; }
        select:focus, input[type="text"]:focus { border: 2px solid #fb7185; }

        #game-screen { display: none; }
        .info-panel { 
            background: rgba(0,0,0,0.6); padding: 15px clamp(15px, 5vw, 40px); border-radius: 25px; 
            display: flex; flex-direction: column; align-items: center; margin-bottom: 20px; border: 1px solid rgba(255,255,255,0.08);
            backdrop-filter: blur(10px); width: 100%; max-width: 600px; box-sizing: border-box; margin-left: auto; margin-right: auto;
        }

        /* --- DADU 3D --- */
        .scene { width: 100px; height: 100px; perspective: 1200px; margin: 30px auto; cursor: pointer; -webkit-tap-highlight-color: transparent; transition: transform 0.2s; }
        .scene:active { transform: scale(0.9); } 
        .cube { width: 100%; height: 100%; position: relative; transform-style: preserve-3d; transform: translateZ(-50px) rotateX(-20deg) rotateY(-20deg); will-change: transform; }
        .face { position: absolute; width: 100px; height: 100px; background: radial-gradient(circle, #ffffff 0%, #f1f5f9 100%); border: 3px solid #cbd5e1; border-radius: 20px; box-shadow: inset 0 0 10px rgba(0,0,0,0.1), 0 5px 15px rgba(0,0,0,0.3); display: grid; grid-template-columns: repeat(3, 1fr); grid-template-rows: repeat(3, 1fr); gap: 2px; padding: 15px; box-sizing: border-box; backface-visibility: hidden; }
        .pip { display: block; width: 18px; height: 18px; background-color: #1e293b; border-radius: 50%; box-shadow: inset 0 2px 4px rgba(0,0,0,0.5); align-self: center; justify-self: center; }
        .face-1 .pip { width: 28px; height: 28px; background-color: #e11d48; }

        .front  { transform: rotateY(  0deg) translateZ(50px); grid-template-areas: ". . ." ". a ." ". . ."; }
        .right  { transform: rotateY( 90deg) translateZ(50px); grid-template-areas: "a . ." ". . ." ". . b"; }
        .bottom { transform: rotateX(-90deg) translateZ(50px); grid-template-areas: "a . ." ". b ." ". . c"; }
        .top    { transform: rotateX( 90deg) translateZ(50px); grid-template-areas: "a . b" ". . ." "c . d"; }
        .back   { transform: rotateY(180deg) translateZ(50px); grid-template-areas: "a . b" ". c ." "d . e"; }
        .left   { transform: rotateY(-90deg) translateZ(50px); grid-template-areas: "a . b" "c . d" "e . f"; }
        .p-a { grid-area: a; } .p-b { grid-area: b; } .p-c { grid-area: c; } .p-d { grid-area: d; } .p-e { grid-area: e; } .p-f { grid-area: f; }

        /* --- PAPAN ZIG-ZAG --- */
        #board-container { display: flex; justify-content: center; margin-top: 10px; padding-bottom: 40px; width: 100%; }
        #board {
            display: grid; grid-template-columns: repeat(8, 1fr); gap: clamp(3px, 1vw, 8px); 
            width: 100%; max-width: 850px; box-sizing: border-box;
            background: rgba(255,255,255,0.05); padding: clamp(8px, 2vw, 15px); border-radius: 20px; transition: all 1s ease;
        }
        .cell {
            background: rgba(0,0,0,0.3); border-radius: clamp(5px, 2vw, 15px); aspect-ratio: 1 / 1; 
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            position: relative; transition: all 0.3s; border: 1px solid transparent; font-size: clamp(14px, 4vw, 30px);
        }
        .cell span { position: absolute; top: 4px; left: 4px; font-size: clamp(8px, 2vw, 12px); opacity: 0.6; font-weight: bold; }
        .cell small { font-size: clamp(6px, 1.5vw, 10px); display: block; line-height: 1; margin-top: 2px;}
        
        @keyframes pulse-trap { 0% { box-shadow: 0 0 0 rgba(244, 63, 94, 0); } 50% { box-shadow: 0 0 10px rgba(244, 63, 94, 0.6); } 100% { box-shadow: 0 0 0 rgba(244, 63, 94, 0); } }
        @keyframes hover-rocket { 0% { transform: translateY(0); } 50% { transform: translateY(-3px); } 100% { transform: translateY(0); } }
        @keyframes glow-shield { 0% { border-color: #2dd4bf; } 50% { border-color: #ccfbf1; box-shadow: 0 0 15px rgba(45, 212, 191, 0.8); } 100% { border-color: #2dd4bf; } }

        .cell.safe { background: rgba(16, 185, 129, 0.2); border: 1px solid rgba(16, 185, 129, 0.5); color: #6ee7b7; } 
        .cell.mystery { background: rgba(139, 92, 246, 0.2); border: 1px solid rgba(139, 92, 246, 0.5); color: #c4b5fd; } 
        .cell.shield { background: rgba(45, 212, 191, 0.2); border: 2px solid #2dd4bf; color: #5eead4; animation: glow-shield 2s infinite; } 
        .cell.teleport-up { background: rgba(56, 189, 248, 0.2); border: 1px solid rgba(56, 189, 248, 0.5); color: #7dd3fc; animation: hover-rocket 2s infinite ease-in-out; } 
        .cell.teleport-down { background: rgba(244, 63, 94, 0.2); border: 1px solid rgba(244, 63, 94, 0.5); color: #fca5a5; animation: pulse-trap 2s infinite; } 
        .cell.finish { background: rgba(251, 191, 36, 0.3); border: 2px solid #fbbf24; box-shadow: 0 0 15px rgba(251, 191, 36, 0.4); }

        .token-container { position: absolute; bottom: 2%; display: flex; gap: 1px; flex-wrap: wrap; justify-content: center; width: 100%; }
        .token { font-size: clamp(14px, 3.5vw, 26px); filter: drop-shadow(0 2px 4px rgba(0,0,0,0.8)); animation: bounce 1s infinite alternate; transition: all 0.3s ease; position: relative; }
        .token.has-shield::after { content: '💠'; position: absolute; top: -5px; right: -5px; font-size: clamp(8px, 2vw, 14px); animation: spin 3s linear infinite; }
        
        @keyframes bounce { from { transform: translateY(0); } to { transform: translateY(-3px); } }
        @keyframes spin { 100% { transform: rotate(360deg); } }

        #game-log { margin: 15px auto; font-size: clamp(14px, 4vw, 16px); min-height: 25px; font-weight: bold; color: #e2e8f0; max-width: 650px; line-height: 1.4; padding: 0 10px; box-sizing: border-box; }

        /* --- SEMUA MODAL & OVERLAY --- */
        .overlay { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.85); justify-content: center; align-items: center; z-index: 2000; backdrop-filter: blur(8px); padding: 20px; box-sizing: border-box;}
        
        .modal-content { background: white; color: #1e293b; padding: clamp(20px, 5vw, 40px); border-radius: 30px; width: 100%; max-width: 380px; text-align: center; box-shadow: 0 0 60px rgba(0,0,0,0.5); transform: scale(0.5); opacity: 0; transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275); border: 6px solid #cbd5e1; box-sizing: border-box;}
        .modal-content.show { transform: scale(1); opacity: 1; }
        
        .modal-content h2 { font-family: 'Fredoka One', cursive; font-size: clamp(24px, 6vw, 32px); margin-top: 0; margin-bottom: 10px; color: #1e293b; line-height: 1.2;}
        #modal-target { font-weight: 900; background: #f1f5f9; padding: 5px 12px; border-radius: 8px; font-size: clamp(16px, 4vw, 18px); border: 2px solid #cbd5e1;}
        .modal-content p#card-text { font-size: clamp(16px, 4.5vw, 20px); line-height: 1.5; margin-top: 20px; font-style: italic; color: #0f172a; font-weight: 700; word-wrap: break-word;}
        
        .tutorial-text { font-size: clamp(14px, 4vw, 18px); line-height: 1.6; text-align: left; margin: 20px 0; font-weight: bold; color: #334155; }
        .tutorial-text span { font-size: clamp(18px, 5vw, 24px); vertical-align: middle; display: inline-block; width: 30px; text-align: center;}

        button.main-btn { background: linear-gradient(to right, #3b82f6, #8b5cf6); color: white; border: none; padding: 15px 25px; font-size: clamp(16px, 4vw, 18px); font-family: 'Fredoka One', cursive; border-radius: 12px; cursor: pointer; width: 100%; margin-top: 20px; transition: all 0.2s; box-shadow: 0 4px 15px rgba(59, 130, 246, 0.4); }
        button.main-btn:hover { transform: translateY(-3px); box-shadow: 0 8px 25px rgba(59, 130, 246, 0.6); }

        .confetti { position: fixed; top: -10px; width: 10px; height: 10px; z-index: 9999; animation: fall linear forwards; }
        @keyframes fall { to { transform: translateY(110vh) rotate(720deg); } }
    </style>
</head>
<body>

    <audio id="bgm-player" loop>
        <source src="https://cdn.pixabay.com/download/audio/2022/05/27/audio_1808fbf07a.mp3?filename=lofi-study-112191.mp3" type="audio/mpeg">
    </audio>
    <button id="music-btn" onclick="toggleMusic()" title="Nyalakan/Matikan Musik">🔈</button>

    <div id="setup-screen">
        <h1 style="color: #fff; text-shadow: none;">Jelajah Rahasia</h1>
        <p style="color: #94a3b8; margin-bottom: 30px; font-size: clamp(14px, 3.5vw, 16px);">Pilih avatar & nama pemain!</p>
        
        <div style="margin-bottom: 20px; text-align: left;">
            <label style="display: block; margin-bottom: 8px; font-weight: bold; color: #cbd5e1; font-size: clamp(13px, 3vw, 15px);">Pilih Suasana Game</label>
            <select id="game-mode" style="width: 100%; font-size: clamp(14px, 4vw, 16px); text-align: left; padding: 15px;">
                <option value="pasangan">💕 Pasangan (Kejutan & Intim)</option>
                <option value="teman">🍻 Teman (Jebakan Mundur & Rusuh)</option>
            </select>
        </div>

        <div class="input-group">
            <select id="p1-avatar"><option value="🦊">🦊</option><option value="🐶">🐶</option><option value="🦁">🦁</option><option value="👽">👽</option></select>
            <input type="text" id="p1-name" value="Nu'man" placeholder="Pemain 1">
        </div>
        <div class="input-group">
            <select id="p2-avatar"><option value="🐰" selected>🐰</option><option value="🐱">🐱</option><option value="🐻">🐻</option><option value="🦄">🦄</option></select>
            <input type="text" id="p2-name" value="Sarah" placeholder="Pemain 2">
        </div>
        <div class="input-group">
            <select id="p3-avatar"><option value="🐯">🐯</option><option value="🐸">🐸</option><option value="🐼">🐼</option><option value="🐙">🐙</option></select>
            <input type="text" id="p3-name" placeholder="Pemain 3 (Opsional)">
        </div>
        <div class="input-group">
            <select id="p4-avatar"><option value="🐼">🐼</option><option value="🐵">🐵</option><option value="🐷">🐷</option><option value="👻">👻</option></select>
            <input type="text" id="p4-name" placeholder="Pemain 4 (Opsional)">
        </div>

        <button class="main-btn" onclick="startGame()">Mulai Petualangan</button>
    </div>

    <div class="overlay" id="tutorial-modal">
        <div class="modal-content" id="tutorial-box" style="border-color: #3b82f6;">
            <h2 style="color: #3b82f6;">CARA BERMAIN</h2>
            <div class="tutorial-text">
                👉 Klik <b style="color:#e11d48">Kocok Dadu</b> lalu sentuh dadunya.<br><br>
                <span>🚀</span> Terbang cepat ke depan!<br>
                <span>🕳️</span> Awas jebakan mundur!<br>
                <span>❓</span> Bersiap terima Kartu Rahasia!<br>
                <span>💠</span> <b>Tameng Pelindung.</b> Jika diinjak, kamu kebal 1x dari tendangan pemain lain!
            </div>
            <button class="main-btn" style="background: linear-gradient(to right, #3b82f6, #0ea5e9);" onclick="closeTutorial()">Paham, Ayo Main!</button>
        </div>
    </div>

    <div id="game-screen">
        <h1>Jelajah Rahasia</h1>
        
        <div class="info-panel">
            <h3 id="turn-info" style="margin: 0 0 10px 0; font-size: clamp(18px, 5vw, 22px);">Giliran: -</h3>
            <button class="main-btn" id="open-dice-btn" style="width: auto; padding: 10px 30px; margin-top: 5px; font-size: 16px; box-shadow: 0 4px 15px rgba(225, 29, 72, 0.4); background: linear-gradient(to right, #f43f5e, #e11d48);" onclick="openDiceModal()">🎲 Kocok Dadu</button>
        </div>
        
        <div id="game-log">Papan siap. Giliran pertama akan segera dimulai!</div>

        <div id="board-container">
            <div id="board"></div>
        </div>
    </div>

    <div class="overlay" id="dice-modal">
        <div class="modal-content" id="dice-box" style="background: rgba(255,255,255,0.95); border: none;">
            <h2 style="color: #1e293b; font-size: 24px;" id="dice-title">Giliranmu!</h2>
            <p style="color: #64748b; font-weight: bold; margin-top: -5px;" id="dice-subtitle">Sentuh dadu untuk memutar</p>
            
            <div class="scene" onclick="rollDice()" id="popup-dice-btn">
                <div class="cube" id="cube">
                    <div class="face front face-1"><span class="pip p-a"></span></div>
                    <div class="face right"><span class="pip p-a"></span><span class="pip p-b"></span></div>
                    <div class="face bottom"><span class="pip p-a"></span><span class="pip p-b"></span><span class="pip p-c"></span></div>
                    <div class="face top"><span class="pip p-a"></span><span class="pip p-b"></span><span class="pip p-c"></span><span class="pip p-d"></span></div>
                    <div class="face back"><span class="pip p-a"></span><span class="pip p-b"></span><span class="pip p-c"></span><span class="pip p-d"></span><span class="pip p-e"></span></div>
                    <div class="face left"><span class="pip p-a"></span><span class="pip p-b"></span><span class="pip p-c"></span><span class="pip p-d"></span><span class="pip p-e"></span><span class="pip p-f"></span></div>
                </div>
            </div>
            
            <h1 id="dice-result-text" style="color: #e11d48; margin-top: 10px; display: none; font-size: 40px;">-</h1>
        </div>
    </div>

    <div class="overlay" id="card-modal">
        <div class="modal-content" id="modal-box"> <h2 id="modal-title-text">KARTU HUKUMAN!</h2>
            <div style="margin-top: 10px; font-weight: 700; font-size: clamp(14px, 4vw, 16px);">Target: <span id="modal-target">Pemain</span></div>
            <p id="card-text">Isi tantangan.</p>
            <button class="main-btn" id="modal-btn" onclick="closeModal()">Selesai & Lanjut</button>
        </div>
    </div>

    <script>
        const kartuPasangan = [
            "[Nama], jujur padanya: Apa satu hal yang paling kamu inginkan darinya tapi belum pernah tersampaikan?",
            "[Nama], sebutkan satu sifat atau kebiasaan pasanganmu yang paling sering bikin kamu geregetan.",
            "[Nama], ceritakan satu momen spesifik di mana kamu ngerasa paling mencintai pasanganmu.",
            "[Nama], tatap mata pasanganmu tanpa berkedip selama 30 detik. Yang tertawa duluan kalah!",
            "Pijatan Rahasia: [Nama], berikan pijatan lembut di pundak pasanganmu selama 2 menit.",
            "Sentuhan Manis: [Nama], genggam tangan pasanganmu dan jangan dilepas sampai giliranmu yang selanjutnya selesai.",
            "[Nama], apa panggilan sayang yang paling kamu suka kalau pasanganmu yang ngucapin?",
            "Kejutan Manis: [Nama], kamu harus mencium pipi kanan dan kiri pasanganmu sekarang juga!",
            "[Nama], jika kalian bisa pergi liburan ke mana saja besok berdua, ke mana kamu akan membawanya?",
            "Kejutan: [Nama], peluk pasanganmu dari belakang/samping sambil main game ini selama 2 menit.",
            "[Nama], jujur di hadapannya: apa ketakutan terbesarmu dalam hubungan kalian?",
            "Kejutan Intim: [Nama], belai rambut pasanganmu atau usap punggungnya dengan lembut selama 1 menit penuh.",
            "[Nama], sebutkan 3 hal fisik yang paling kamu suka dari penampilan pasanganmu hari ini.",
            "[Nama], ceritakan kesan pertamamu saat pertama kali melihat atau kenal dengan pasanganmu.",
            "[Nama], mainkan jari-jemari pasanganmu sambil menceritakan satu hal yang bikin kamu bersyukur memilikinya.",
            "Tantangan: [Nama], kamu harus menyanyikan reff lagu romantis favorit kalian untuk pasanganmu.",
            "[Nama], apa satu hal kecil yang sering dilakukan pasanganmu, tapi selalu berhasil bikin kamu tersenyum?",
            "Kejutan Fisik: [Nama], biarkan pasanganmu bersandar di bahumu sampai giliranmu selanjutnya tiba.",
            "[Nama], jika hubungan kalian diibaratkan sebuah film, genre apa yang cocok dan apa judulnya?",
            "[Nama], sebutkan satu impian masa depan yang paling ingin kamu wujudkan bersamanya."
        ];

        const kartuTeman = [
            "[Nama], siapa orang yang paling tidak kamu sukai di ruangan ini? Jelaskan alasannya jujur.",
            "[Nama], serahkan HP-mu dan biarkan pemain di sebelah kananmu melihat 5 history pencarian YouTube terakhirmu.",
            "[Nama], sebutkan satu rahasia memalukanmu yang belum pernah kamu ceritakan ke siapa pun di sini.",
            "[Nama], kamu harus bicara menggunakan aksen bayi atau logat daerah lain sampai giliranmu berikutnya tiba.",
            "[Nama], apa kebohongan terbesar yang pernah kamu katakan kepada orang tuamu?",
            "Tantangan: [Nama], kamu harus selfie dengan ekspresi paling jelek sekarang dan kirim ke grup chat atau status WA!",
            "[Nama], sebutkan 3 hal positif dari teman yang duduk tepat di sebelah kirimu.",
            "[Nama], jujur saja, siapa di ruangan ini yang menurutmu paling pintar?",
            "Fisik: [Nama], kamu harus melakukan push-up atau squat 10 kali sekarang juga!",
            "[Nama], ceritakan kisah cinta paling absurd atau memalukan yang pernah kamu alami.",
            "[Nama], biarkan pemain lain memilih satu foto dari galeri HP-mu (tanpa kamu lihat) untuk ditunjukkan ke semua orang.",
            "[Nama], apa hal terbodoh yang pernah kamu lakukan demi mendapatkan perhatian gebetan?"
        ];

        let players = [];
        let currentTurn = 0;
        let mode = "pasangan";
        const totalCells = 64; 
        let isRolling = false;
        
        let specialCells = { mystery: [], hiddenMystery: [], safe: [], shield: [], teleportUp: {}, teleportDown: {} };
        let cellOrder = [];

        // --- SISTEM BGM ---
        let bgmPlaying = false;
        function toggleMusic() {
            let bgm = document.getElementById("bgm-player");
            let btn = document.getElementById("music-btn");
            if (bgmPlaying) { bgm.pause(); btn.innerHTML = "🔈"; bgmPlaying = false; } 
            else { bgm.volume = 0.4; bgm.play().catch(e=>console.log("Autoplay blocked")); btn.innerHTML = "🔊"; bgmPlaying = true; }
        }

        // --- SISTEM AUDIO EFEK ---
        let audioCtx;
        function initAudio() {
            if(!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            if(audioCtx.state === 'suspended') audioCtx.resume();
        }

        function playUiSound() {
            if(!audioCtx) return;
            let osc = audioCtx.createOscillator(); let gain = audioCtx.createGain();
            osc.connect(gain); gain.connect(audioCtx.destination);
            osc.type = 'sine'; osc.frequency.setValueAtTime(800, audioCtx.currentTime);
            gain.gain.setValueAtTime(0.1, audioCtx.currentTime);
            gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.1);
            osc.start(); osc.stop(audioCtx.currentTime + 0.1);
        }

        function playSound(type) {
            if(!audioCtx) return;
            let osc = audioCtx.createOscillator(); let gain = audioCtx.createGain();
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
            else if(type === 'kick') { 
                osc.type = 'sawtooth'; osc.frequency.setValueAtTime(150, audioCtx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(30, audioCtx.currentTime + 0.4);
                gain.gain.setValueAtTime(0.4, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.4);
                osc.start(); osc.stop(audioCtx.currentTime + 0.4);
            }
            else if(type === 'fall') { 
                osc.type = 'triangle'; osc.frequency.setValueAtTime(800, audioCtx.currentTime);
                osc.frequency.linearRampToValueAtTime(200, audioCtx.currentTime + 0.5);
                gain.gain.setValueAtTime(0.3, audioCtx.currentTime);
                gain.gain.linearRampToValueAtTime(0, audioCtx.currentTime + 0.5);
                osc.start(); osc.stop(audioCtx.currentTime + 0.5);
            }
            else if(type === 'shield-break') { 
                osc.type = 'square'; osc.frequency.setValueAtTime(600, audioCtx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(100, audioCtx.currentTime + 0.2);
                gain.gain.setValueAtTime(0.4, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.2);
                osc.start(); osc.stop(audioCtx.currentTime + 0.2);
            }
        }

        let rollingInterval;
        function playRollingSound() {
            if(!audioCtx) return;
            let count = 0;
            rollingInterval = setInterval(() => {
                if(count >= 24) { clearInterval(rollingInterval); return; }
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

        function fireConfetti() {
            const colors = ['#f43f5e', '#38bdf8', '#fbbf24', '#a78bfa', '#34d399'];
            for(let i=0; i<100; i++) {
                let conf = document.createElement('div');
                conf.className = 'confetti';
                conf.style.left = (Math.random() * 100) + 'vw';
                conf.style.animationDuration = (Math.random() * 2 + 2) + 's';
                conf.style.animationDelay = (Math.random() * 1) + 's';
                conf.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                document.body.appendChild(conf);
            }
        }

        // --- FUNGSI GAME UTAMA ---
        function startGame() {
            initAudio(); playUiSound();
            mode = document.getElementById("game-mode").value;
            players = []; 

            for (let i = 1; i <= 4; i++) {
                const name = document.getElementById(`p${i}-name`).value.trim();
                const avatar = document.getElementById(`p${i}-avatar`).value;
                if (name === "" && i <= 2) { alert(`Pemain 1 dan Pemain 2 wajib diisi ya!`); return; }
                if(name !== "") { players.push({ id: i-1, name: name, position: 1, avatar: avatar, hasShield: false }); }
            }

            document.body.className = (mode === "pasangan") ? "theme-pasangan" : "theme-teman";
            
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
            
            generateSpecialCells(); 
            createBoard(); 
            updateBoard(); 
            updateTurnInfo();
            
            let tutorialOverlay = document.getElementById("tutorial-modal");
            let tutorialBox = document.getElementById("tutorial-box");
            tutorialOverlay.style.display = "flex";
            setTimeout(() => { tutorialBox.classList.add("show"); }, 50);
        }

        function closeTutorial() {
            playUiSound();
            let tutorialBox = document.getElementById("tutorial-box");
            tutorialBox.classList.remove("show");
            setTimeout(() => { document.getElementById("tutorial-modal").style.display = "none"; }, 300);
        }

        function generateSpecialCells() {
            let available = [];
            for(let i = 2; i < totalCells; i++) available.push(i);
            available.sort(() => Math.random() - 0.5);

            specialCells.shield = available.splice(0, 3); 
            
            if (mode === "pasangan") {
                specialCells.mystery = available.splice(0, 10); 
                specialCells.hiddenMystery = available.splice(0, 18); 
                specialCells.safe = available.splice(0, 5);
                for(let i=0; i<4; i++) { let start = available.pop(); let end = start + Math.floor(Math.random()*12)+4; if(end >= totalCells) end = totalCells - 1; specialCells.teleportUp[start] = end; }
                for(let i=0; i<3; i++) { let start = available.pop(); let end = start - Math.floor(Math.random()*12)-4; if(end < 2) end = 2; specialCells.teleportDown[start] = end; }
            } else { 
                specialCells.mystery = available.splice(0, 12);
                specialCells.hiddenMystery = available.splice(0, 5);
                specialCells.safe = available.splice(0, 4);
                for(let i=0; i<3; i++) { let start = available.pop(); let end = start + Math.floor(Math.random()*12)+4; if(end >= totalCells) end = totalCells - 1; specialCells.teleportUp[start] = end; }
                for(let i=0; i<12; i++) { let start = available.pop(); let end = start - Math.floor(Math.random()*15)-5; if(end < 2) end = 2; specialCells.teleportDown[start] = end; }
            }
        }

        function createBoard() {
            const boardDiv = document.getElementById("board");
            boardDiv.innerHTML = "";
            cellOrder = [];

            for (let r = 7; r >= 0; r--) {
                let rowStart = r * 8 + 1;
                let rowArr = [];
                for (let c = 0; c < 8; c++) rowArr.push(rowStart + c);
                if (r % 2 !== 0) { rowArr.reverse(); } 
                cellOrder.push(...rowArr);
            }

            cellOrder.forEach(i => {
                let cell = document.createElement("div");
                cell.className = "cell"; cell.id = "cell-" + i;
                let label = `<span>${i}</span>`;
                
                if(i === 1) cell.innerHTML = `${label}🏠<br><small style="font-size: clamp(6px, 1.5vw, 10px);">Base</small>`;
                else if(i === totalCells) { cell.classList.add("finish"); cell.innerHTML = `${label}👑<br><small style="font-size: clamp(6px, 1.5vw, 10px);">Finish</small>`; }
                else if(specialCells.shield.includes(i)) { cell.classList.add("shield"); cell.innerHTML = `${label}💠`; }
                else if(specialCells.mystery.includes(i)) { cell.classList.add("mystery"); cell.innerHTML = `${label}❓`; }
                else if(specialCells.safe.includes(i)) { cell.classList.add("safe"); cell.innerHTML = `${label}🛡️`; }
                else if(specialCells.teleportUp[i]) { cell.classList.add("teleport-up"); cell.innerHTML = `${label}🚀<br><small>ke ${specialCells.teleportUp[i]}</small>`; }
                else if(specialCells.teleportDown[i]) { cell.classList.add("teleport-down"); cell.innerHTML = `${label}🕳️<br><small>ke ${specialCells.teleportDown[i]}</small>`; }
                else cell.innerHTML = `${label}`;

                let tokenContainer = document.createElement("div");
                tokenContainer.className = "token-container"; tokenContainer.id = "tokens-" + i;
                cell.appendChild(tokenContainer); boardDiv.appendChild(cell);
            });
        }

        function updateBoard() {
            for(let i = 1; i <= totalCells; i++) document.getElementById("tokens-" + i).innerHTML = "";
            players.forEach(player => {
                let pos = player.position > totalCells ? totalCells : player.position;
                let token = document.createElement("div");
                token.className = "token" + (player.hasShield ? " has-shield" : ""); 
                token.innerHTML = player.avatar;
                document.getElementById("tokens-" + pos).appendChild(token);
            });
        }

        function updateTurnInfo() {
            let cp = players[currentTurn];
            document.getElementById("turn-info").innerHTML = `Giliran: ${cp.avatar} <b>${cp.name}</b> ${cp.hasShield ? '💠' : ''}`;
        }

        function logGame(msg) { document.getElementById("game-log").innerHTML = msg; }

        // --- SISTEM DADU POPUP DENGAN PERBAIKAN ANIMASI ---
        function openDiceModal() {
            initAudio(); playUiSound();
            const player = players[currentTurn];
            document.getElementById("dice-title").innerHTML = `Giliran ${player.avatar} ${player.name}!`;
            document.getElementById("dice-subtitle").style.display = "block";
            document.getElementById("dice-result-text").style.display = "none";
            
            // PERBAIKAN BUG VISUAL DADU: Matikan transisi saat direset ke awal
            let cube = document.getElementById("cube");
            cube.style.transition = "none";
            cube.style.transform = `translateZ(-50px) rotateX(-20deg) rotateY(-20deg)`; 

            let modal = document.getElementById("dice-modal");
            let box = document.getElementById("dice-box");
            modal.style.display = "flex";
            setTimeout(() => { box.classList.add("show"); }, 50);
        }

        function rollDice() {
            if(isRolling) return;
            isRolling = true; initAudio();
            const player = players[currentTurn];
            
            document.getElementById("dice-subtitle").style.display = "none";
            document.getElementById("dice-result-text").style.display = "block";
            document.getElementById("dice-result-text").innerHTML = "Memutar...";
            
            playRollingSound();

            let roll = Math.floor(Math.random() * 6) + 1;
            let cube = document.getElementById("cube");
            
            // Kembalikan transisi dengan timeout sangat singkat agar efek CSS reset diterapkan dulu
            setTimeout(() => {
                cube.style.transition = "transform 3.5s cubic-bezier(0.1, 1, 0.1, 1)";
                
                let spinX = (Math.floor(Math.random() * 3) + 4) * 360; 
                let spinY = (Math.floor(Math.random() * 3) + 4) * 360;

                let finalX = 0, finalY = 0;
                if(roll === 1) { finalX = 0; finalY = 0; }
                else if(roll === 2) { finalX = 0; finalY = -90; }
                else if(roll === 3) { finalX = 90; finalY = 0; }
                else if(roll === 4) { finalX = -90; finalY = 0; }
                else if(roll === 5) { finalX = 0; finalY = 180; }
                else if(roll === 6) { finalX = 0; finalY = 90; }

                cube.style.transform = `translateZ(-50px) rotateX(${spinX + finalX}deg) rotateY(${spinY + finalY}deg)`;
            }, 10);

            setTimeout(() => {
                playSound('step'); 
                document.getElementById("dice-result-text").innerHTML = `Dapat ${roll}!`;
                
                setTimeout(() => {
                    let box = document.getElementById("dice-box");
                    box.classList.remove("show");
                    setTimeout(() => { 
                        document.getElementById("dice-modal").style.display = "none";
                        movePlayerStepByStep(player, roll);
                    }, 300);
                }, 1000);

            }, 3500); 
        }

        async function movePlayerStepByStep(player, steps) {
            logGame(`${player.avatar} <b>${player.name}</b> mendapat angka ${steps}. Mulai melangkah...`);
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
                fireConfetti(); playSound('card'); 
                logGame(`🎉 SELAMAT! ${player.avatar} <b>${player.name}</b> mencapai Finish dan Menang!`);
                setTimeout(() => { alert(`🎉 YAY! Pemenangnya adalah ${player.name}!`); location.reload(); }, 2500);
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
                player.position = target; updateBoard(); playSound('fall');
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
                        if (victim.hasShield) {
                            victim.hasShield = false; collision = true; playSound('shield-break');
                            logGame(`💥 BOOM! ${player.avatar} menendang, tapi ${victim.avatar} <b>${victim.name}</b> punya TAMENG KEBAL!`);
                            updateBoard();
                        } else {
                            victim.position = 1; collision = true; playSound('kick'); 
                            logGame(`⚔️ BRAWL! ${player.avatar} <b>${player.name}</b> menendang ${victim.avatar} <b>${victim.name}</b> kembali ke Base!`);
                            updateBoard();
                        }
                    }
                }
            } else if (specialCells.safe.includes(cp)) {
                logGame(`🛡️ ${player.avatar} <b>${player.name}</b> aman di Zona Pelindung.`);
            }

            if (specialCells.shield.includes(cp)) {
                player.hasShield = true; playSound('card'); updateBoard(); updateTurnInfo();
                logGame(`💠 KEREN! ${player.avatar} <b>${player.name}</b> mendapatkan POWER-UP TAMENG! (Kebal 1x tendangan)`);
                setTimeout(nextTurn, 1500);
                return;
            }

            if(specialCells.mystery.includes(cp)) {
                setTimeout(() => showCard(player, false), collision ? 1200 : 500);
            } else if(specialCells.hiddenMystery.includes(cp)) {
                setTimeout(() => showCard(player, true), collision ? 1200 : 500);
            } else {
                if (!collision && !specialCells.shield.includes(cp)) logGame(`${player.avatar} <b>${player.name}</b> mendarat di kotak ${cp}.`);
                setTimeout(nextTurn, collision ? 1500 : 800);
            }
        }

        // PERBAIKAN BUG MODAL KARTU MACET
        function showCard(player, isHidden) {
            playSound('card'); 
            let deck = (mode === "pasangan") ? kartuPasangan : kartuTeman;
            let rawText = deck[Math.floor(Math.random() * deck.length)];
            let finalCardText = rawText.replace(/\[Nama\]/g, `<span style="text-decoration: underline; color: #f43f5e;">${player.name}</span>`);
            
            if (isHidden) {
                document.getElementById("modal-title-text").innerHTML = "👻 KEJUTAN RAHASIA!";
                logGame(`👻 KEJUTAN! ${player.avatar} <b>${player.name}</b> menginjak jebakan rahasia!`);
            } else {
                document.getElementById("modal-title-text").innerHTML = "KARTU HUKUMAN!";
                logGame(`⚠️ HUKUMAN! ${player.avatar} <b>${player.name}</b> mendarat di Kotak Misteri!`);
            }
            
            document.getElementById("modal-target").innerHTML = `${player.avatar} ${player.name}`;
            document.getElementById("card-text").style.color = (mode === "pasangan") ? "#9d174d" : "#0c4a6e";
            document.getElementById("card-text").innerHTML = `"${finalCardText}"`;
            
            let modal = document.getElementById("card-modal");
            let box = document.getElementById("modal-box"); // Ini sudah diperbaiki agar sesuai HTML
            modal.style.display = "flex";
            setTimeout(() => { box.classList.add("show"); }, 50);
        }

        function closeModal() {
            playUiSound();
            const player = players[currentTurn];
            let box = document.getElementById("modal-box");
            box.classList.remove("show");
            setTimeout(() => { 
                document.getElementById("card-modal").style.display = "none";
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
