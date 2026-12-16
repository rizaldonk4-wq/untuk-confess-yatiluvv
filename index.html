<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Pesan Kecil Untuk Yati 💌</title>
    <!-- Library QRCode Generator murni (ringan, tanpa dependensi eksternal tambahan) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcode-generator/1.4.4/qrcode.min.js"></script>
    <style>
        /* =========================================================
           1. RESET & DESIGN TOKENS (100% SELF-CONTAINED CSS)
        ========================================================= */
        :root {
            --bg-start: #fff1f2;
            --bg-end: #ffe4e6;
            --card-bg: #ffffff;
            --text-main: #2d1b22;
            --text-muted: #6b4c57;
            --text-soft: #9d7583;
            --rose-primary: #e11d48;
            --rose-dark: #be123c;
            --rose-light: #ffe4e6;
            --rose-border: #fecdd3;
            --shadow-card: 0 20px 45px -12px rgba(190, 18, 60, 0.14), 0 4px 16px -4px rgba(45, 27, 34, 0.05);
            --radius-card: 24px;
            --radius-btn: 16px;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            width: 100%;
            min-height: 100vh;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background: linear-gradient(155deg, var(--bg-start) 0%, #fff7f8 48%, var(--bg-end) 100%);
            color: var(--text-main);
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* =========================================================
           2. DEKORASI LATAR (POINTER-EVENTS: NONE AGAR TIDAK BLOK KLIK)
        ========================================================= */
        .bg-decor {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .bg-blob-1 {
            position: absolute;
            top: -80px;
            right: -60px;
            width: 260px;
            height: 260px;
            border-radius: 50%;
            background: radial-gradient(circle, rgba(251, 113, 133, 0.18) 0%, rgba(255, 241, 242, 0) 70%);
        }

        .bg-blob-2 {
            position: absolute;
            bottom: -90px;
            left: -70px;
            width: 280px;
            height: 280px;
            border-radius: 50%;
            background: radial-gradient(circle, rgba(244, 63, 94, 0.14) 0%, rgba(255, 228, 230, 0) 70%);
        }

        /* =========================================================
           3. LAYOUT UTAMA & HEADER ATAS
        ========================================================= */
        .app-wrapper {
            position: relative;
            z-index: 10;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 76px 18px 28px;
        }

        .top-bar {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 50;
            display: flex;
            align-items: center;
            justify-content: space-between;
            max-width: 460px;
            margin: 0 auto;
            padding: 14px 18px;
            pointer-events: none;
        }

        .step-dots {
            pointer-events: auto;
            display: flex;
            align-items: center;
            gap: 6px;
            background: rgba(255, 255, 255, 0.92);
            padding: 8px 12px;
            border-radius: 999px;
            border: 1px solid var(--rose-border);
            box-shadow: 0 4px 12px rgba(190, 18, 60, 0.06);
        }

        .dot {
            height: 6px;
            width: 6px;
            border-radius: 999px;
            background: #fda4af;
            transition: all 0.3s ease;
        }

        .dot.active {
            width: 22px;
            background: var(--rose-primary);
        }

        .dot.passed {
            width: 10px;
            background: #fb7185;
        }

        .top-actions {
            pointer-events: auto;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .btn-pill {
            appearance: none;
            border: 1px solid var(--rose-border);
            background: rgba(255, 255, 255, 0.96);
            color: var(--text-main);
            font-size: 12px;
            font-weight: 600;
            padding: 8px 12px;
            border-radius: 999px;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 5px;
            box-shadow: 0 4px 12px rgba(190, 18, 60, 0.07);
            transition: transform 0.15s ease, background-color 0.2s ease;
        }

        .btn-pill:active {
            transform: scale(0.95);
        }

        .btn-pill.highlight {
            color: var(--rose-primary);
            border-color: #fda4af;
        }

        /* =========================================================
           4. KARTU STEP WIZARD (HANYA 1 AKTIF PADA SATU WAKTU)
        ========================================================= */
        .card-container {
            width: 100%;
            max-width: 420px;
            position: relative;
            z-index: 20;
        }

        .step-card {
            display: none;
            background: var(--card-bg);
            border-radius: var(--radius-card);
            padding: 32px 24px 28px;
            box-shadow: var(--shadow-card);
            border: 1px solid rgba(254, 205, 211, 0.75);
            text-align: center;
            animation: cardSlideIn 0.35s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        .step-card.active {
            display: block;
        }

        @keyframes cardSlideIn {
            from {
                opacity: 0;
                transform: translateY(14px) scale(0.985);
            }
            to {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }

        .icon-badge {
            width: 64px;
            height: 64px;
            margin: 0 auto 18px;
            border-radius: 20px;
            background: linear-gradient(135deg, #fff1f2 0%, #ffe4e6 100%);
            border: 1px solid var(--rose-border);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 30px;
            animation: gentleFloat 3s ease-in-out infinite;
        }

        @keyframes gentleFloat {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-5px); }
        }

        .step-tag {
            display: inline-block;
            font-size: 11px;
            font-weight: 700;
            letter-spacing: 0.08em;
            text-transform: uppercase;
            color: var(--rose-primary);
            background: var(--rose-light);
            padding: 5px 12px;
            border-radius: 999px;
            margin-bottom: 14px;
        }

        .card-title {
            font-family: Georgia, "Times New Roman", serif;
            font-size: 27px;
            font-weight: 700;
            color: var(--text-main);
            line-height: 1.28;
            margin-bottom: 14px;
        }

        .card-title span {
            color: var(--rose-primary);
        }

        .card-message {
            font-size: 15px;
            color: var(--text-muted);
            line-height: 1.7;
            margin-bottom: 26px;
        }

        .message-box {
            background: #fff9fa;
            border: 1px solid #ffe4e6;
            border-radius: 18px;
            padding: 18px 16px;
            font-size: 15px;
            color: var(--text-main);
            line-height: 1.72;
            margin-bottom: 26px;
            text-align: center;
        }

        .message-box.left-align {
            text-align: left;
        }

        .signature {
            display: block;
            margin-top: 12px;
            text-align: right;
            font-family: Georgia, serif;
            font-weight: 700;
            font-size: 14px;
            color: var(--rose-primary);
        }

        /* =========================================================
           5. TOMBOL NAVIGASI & PILIHAN JAWABAN
        ========================================================= */
        .btn-row {
            display: flex;
            align-items: center;
            gap: 10px;
            width: 100%;
        }

        .btn {
            appearance: none;
            border: none;
            border-radius: var(--radius-btn);
            font-size: 15px;
            font-weight: 600;
            padding: 14px 20px;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            transition: transform 0.14s ease, background-color 0.2s ease, box-shadow 0.2s ease;
            min-height: 50px;
        }

        .btn:active {
            transform: scale(0.97);
        }

        .btn-primary {
            flex: 1;
            width: 100%;
            background: linear-gradient(135deg, #f43f5e 0%, #e11d48 100%);
            color: #ffffff;
            box-shadow: 0 10px 22px -6px rgba(225, 29, 72, 0.42);
        }

        .btn-primary:hover {
            background: linear-gradient(135deg, #e11d48 0%, #be123c 100%);
        }

        .btn-secondary {
            background: #fff5f6;
            color: var(--text-muted);
            border: 1px solid var(--rose-border);
            padding: 14px 16px;
        }

        .btn-secondary:hover {
            background: #ffe4e6;
        }

        .btn-whatsapp {
            width: 100%;
            background: linear-gradient(135deg, #16a34a 0%, #15803d 100%);
            color: #ffffff;
            box-shadow: 0 10px 22px -6px rgba(22, 163, 74, 0.38);
            margin-bottom: 10px;
        }

        .btn-outline {
            width: 100%;
            background: #ffffff;
            color: var(--text-main);
            border: 1px solid var(--rose-border);
            font-size: 14px;
        }

        .choice-list {
            display: flex;
            flex-direction: column;
            gap: 11px;
            margin-bottom: 18px;
            text-align: left;
        }

        .choice-btn {
            appearance: none;
            width: 100%;
            border-radius: 18px;
            padding: 15px 18px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            text-align: left;
            transition: transform 0.14s ease, box-shadow 0.2s ease;
        }

        .choice-btn:active {
            transform: scale(0.98);
        }

        .choice-yes {
            border: none;
            background: linear-gradient(135deg, #f43f5e 0%, #be123c 100%);
            color: #ffffff;
            box-shadow: 0 10px 24px -6px rgba(225, 29, 72, 0.4);
        }

        .choice-time {
            background: #fff9fa;
            border: 1.5px solid #fda4af;
            color: var(--text-main);
        }

        .choice-no {
            background: #fafafa;
            border: 1px solid #e5e7eb;
            color: var(--text-muted);
        }

        .choice-title {
            font-size: 15px;
            font-weight: 700;
            display: block;
            margin-bottom: 2px;
        }

        .choice-sub {
            font-size: 12px;
            opacity: 0.86;
            display: block;
        }

        .choice-arrow {
            font-size: 18px;
            font-weight: 700;
            flex-shrink: 0;
        }

        .helper-note {
            font-size: 12px;
            color: var(--text-soft);
            margin-bottom: 16px;
        }

        .link-btn {
            background: none;
            border: none;
            color: var(--text-soft);
            font-size: 12px;
            text-decoration: underline;
            cursor: pointer;
            padding: 6px 10px;
            margin-top: 6px;
        }

        /* =========================================================
           6. MODAL QR LOVE & PENGATURAN (TERSEMBUNYI DEFAULT)
        ========================================================= */
        .modal-backdrop {
            display: none;
            position: fixed;
            inset: 0;
            z-index: 100;
            background: rgba(45, 27, 34, 0.55);
            backdrop-filter: blur(4px);
            align-items: center;
            justify-content: center;
            padding: 18px;
        }

        .modal-backdrop.open {
            display: flex;
        }

        .modal-box {
            background: #ffffff;
            width: 100%;
            max-width: 400px;
            max-height: 90vh;
            overflow-y: auto;
            border-radius: 24px;
            padding: 22px 20px;
            box-shadow: 0 24px 50px rgba(0, 0, 0, 0.25);
            border: 1px solid var(--rose-border);
            animation: cardSlideIn 0.25s ease forwards;
        }

        .modal-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 12px;
        }

        .modal-title {
            font-family: Georgia, serif;
            font-size: 19px;
            font-weight: 700;
            color: var(--text-main);
        }

        .btn-close-modal {
            width: 34px;
            height: 34px;
            border-radius: 50%;
            border: 1px solid #f3f4f6;
            background: #f9fafb;
            color: var(--text-muted);
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .qr-preview-wrap {
            background: linear-gradient(180deg, #fff1f2 0%, #ffe4e6 100%);
            border: 1px solid var(--rose-border);
            border-radius: 18px;
            padding: 14px;
            margin: 12px 0 16px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }

        #loveQrCanvas {
            width: 100%;
            max-width: 265px;
            height: auto;
            border-radius: 14px;
            box-shadow: 0 8px 20px rgba(190, 18, 60, 0.12);
        }

        /* Form Pengaturan */
        .form-group {
            margin-bottom: 12px;
            text-align: left;
        }

        .form-label {
            display: block;
            font-size: 12px;
            font-weight: 700;
            color: var(--text-main);
            margin-bottom: 4px;
        }

        .form-hint {
            display: block;
            font-size: 11px;
            color: var(--text-soft);
            margin-bottom: 5px;
        }

        .form-control {
            width: 100%;
            border: 1px solid #fecdd3;
            border-radius: 12px;
            padding: 10px 12px;
            font-size: 13px;
            font-family: inherit;
            color: var(--text-main);
            background: #fffafb;
            outline: none;
        }

        .form-control:focus {
            border-color: var(--rose-primary);
            background: #ffffff;
        }

        textarea.form-control {
            resize: vertical;
            min-height: 68px;
        }

        .form-grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }

        /* Toast Notifikasi */
        .toast {
            position: fixed;
            bottom: 24px;
            left: 50%;
            transform: translateX(-50%) translateY(20px);
            background: #2d1b22;
            color: #ffffff;
            font-size: 13px;
            font-weight: 600;
            padding: 10px 18px;
            border-radius: 999px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
            opacity: 0;
            pointer-events: none;
            z-index: 200;
            transition: all 0.25s ease;
        }

        .toast.show {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }
    </style>
</head>
<body>

    <!-- Dekorasi Latar Belakang (Tidak Menghalangi Sentuhan) -->
    <div class="bg-decor" aria-hidden="true">
        <div class="bg-blob-1"></div>
        <div class="bg-blob-2"></div>
    </div>

    <!-- Header Atas: Indikator Langkah & Tombol Pengaturan / QR Love -->
    <header class="top-bar">
        <div class="step-dots" aria-label="Progres Halaman">
            <span class="dot active" id="dot-0"></span>
            <span class="dot" id="dot-1"></span>
            <span class="dot" id="dot-2"></span>
            <span class="dot" id="dot-3"></span>
        </div>

        <div class="top-actions">
            <button type="button" class="btn-pill" onclick="openSettingsModal()">
                <span>⚙️</span>
                <span>Pengaturan</span>
            </button>
            <button type="button" class="btn-pill highlight" onclick="openQRModal()">
                <span>❤️</span>
                <span>QR Love</span>
            </button>
        </div>
    </header>

    <!-- Wadah Utama Kartu Step Wizard -->
    <main class="app-wrapper">
        <div class="card-container">

            <!-- ==========================================
                 LANGKAH 0: PEMBUKA
            =========================================== -->
            <section id="step-0" class="step-card active">
                <div class="icon-badge">💌</div>
                <span class="step-tag">Pesan Kecil Untukmu</span>
                <h1 class="card-title">Hai <span id="display-to-0">Yati</span>,</h1>
                <p id="display-msg-0" class="card-message">
                    Aku mau bilang sesuatu, coba pencet tombol selanjutnya
                </p>
                <div class="btn-row">
                    <button type="button" class="btn btn-primary" onclick="goToStep(1)">
                        <span>Selanjutnya -&gt;</span>
                    </button>
                </div>
            </section>

            <!-- ==========================================
                 LANGKAH 1: KAGUM PERTAMA (AWAL CERITA 1/2)
            =========================================== -->
            <section id="step-1" class="step-card">
                <div class="icon-badge">✨</div>
                <span class="step-tag">Awal Cerita • 1 / 2</span>
                <h2 class="card-title">Awal Cerita Kita</h2>
                <div id="display-msg-1" class="message-box">
                    Kamu tau engga? Aku itu suka kamu dari awal kita ketemu, kamu tau kan dimana? Iya di sekolah waktu pertama kali aku pindah
                </div>
                <div class="btn-row">
                    <button type="button" class="btn btn-secondary" onclick="goToStep(0)">
                        <span>&lt;- Kembali</span>
                    </button>
                    <button type="button" class="btn btn-primary" onclick="goToStep(2)">
                        <span>Selanjutnya -&gt;</span>
                    </button>
                </div>
            </section>

            <!-- ==========================================
                 LANGKAH 2: KAGUM KEDUA (TENTANG KAMU 2/2)
            =========================================== -->
            <section id="step-2" class="step-card">
                <div class="icon-badge">🌷</div>
                <span class="step-tag">T
