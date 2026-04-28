<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PNK - Perlindungan Nusantara Komunitas</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <style>
        /* RESET & BASE */
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            background-color: #000;
            color: #0ff;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            height: 100vh;
        }

        /* ANIMASI LATAR BELAKANG LUAR ANGKASA */
        .space-bg {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: radial-gradient(ellipse at bottom, #1B2735 0%, #090A0F 100%);
            z-index: -1;
        }
        .stars {
            width: 1px; height: 1px; background: transparent;
            box-shadow: 100px 200px #FFF, 500px 600px #FFF, 800px 100px #FFF, 300px 800px #FFF, 900px 400px #FFF;
            animation: animStar 50s linear infinite;
        }
        @keyframes animStar {
            from { transform: translateY(0px); }
            to { transform: translateY(-1000px); }
        }

        /* CONTAINER UTAMA */
        .app-container {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            perspective: 1000px;
        }

        section {
            display: none;
            width: 90%;
            max-width: 450px;
            background: rgba(0, 0, 0, 0.85);
            padding: 30px;
            border-radius: 15px;
            border: 1px solid #0ff;
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.3);
            text-align: center;
            animation: fadeIn 0.5s ease;
        }
        section.active { display: block; }

        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.9); }
            to { opacity: 1; transform: scale(1); }
        }

        /* TYPOGRAPHY */
        h1, h2 { text-transform: uppercase; letter-spacing: 3px; margin-bottom: 20px; text-shadow: 0 0 10px #0ff; }
        .gold-text { color: #ffd700; text-shadow: 0 0 10px #ffd700; }

        /* FORM & INPUT */
        input, select, textarea {
            width: 100%;
            padding: 12px;
            margin-bottom: 15px;
            background: rgba(0, 255, 255, 0.05);
            border: 1px solid #0ff;
            color: #fff;
            border-radius: 5px;
        }

        /* TOMBOL ANIMASI */
        .btn-pnk {
            width: 100%;
            padding: 15px;
            background: transparent;
            border: 2px solid #0ff;
            color: #0ff;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
            margin-bottom: 10px;
        }
        .btn-pnk:hover {
            background: #0ff;
            color: #000;
            box-shadow: 0 0 25px #0ff;
            transform: translateY(-3px);
        }

        /* KARTU VIP MEMBER */
        .kta-card {
            background: linear-gradient(135deg, #0f0f0f 0%, #222 100%);
            border: 2px solid #ffd700;
            padding: 20px;
            border-radius: 10px;
            text-align: left;
            margin-bottom: 20px;
            position: relative;
        }
        .kta-header { font-weight: bold; border-bottom: 1px solid #ffd700; margin-bottom: 10px; padding-bottom: 5px; }

        /* FITUR TERSEMBUNYI (Security AI) */
        .security-overlay { display: none; }
    </style>
</head>
<body>

    <div class="space-bg"><div class="stars"></div></div>

    <div class="app-container">
        
        <section id="page-login" class="active">
            <h1>PNK LOGIN</h1>
            <p style="font-size: 0.8rem; margin-bottom: 15px;">System Security v3.0 (Encrypted)</p>
            <input type="text" id="user" placeholder="Username">
            <input type="password" id="pass" placeholder="Password">
            <button class="btn-pnk" onclick="navigate('page-menu')">LOGIN SEKARANG</button>
        </section>

        <section id="page-menu">
            <h2>PNK ECOSYSTEM</h2>
            <button class="btn-pnk" onclick="startRegister(1)">KOMUNITAS 1</button>
            <button class="btn-pnk" onclick="startRegister(2)">KOMUNITAS 2</button>
            <button class="btn-pnk" onclick="window.open('https://www.tiktok.com/@satriaofficial170')">TIKTOK OWNER</button>
            <button class="btn-pnk" onclick="
            
