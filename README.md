# landing-page
Aktivasi Otak WBA (Whole Brain Activation) CTO INA CONSULTANCY adalah Jalan Tol menuju Genius
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Landing Page Modern</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', sans-serif; background: #f5f7fa; color: #333; }

        /* HEADER */
        header {
            background: linear-gradient(120deg, #4facfe, #00f2fe);
            color: white;
            text-align: center;
            padding: 80px 20px;
            animation: fadeIn 1.5s ease-in-out;
        }
        header h1 { font-size: 2.8em; margin-bottom: 15px; }
        header p { font-size: 1.2em; margin-bottom: 25px; }
        header a {
            display: inline-block;
            background: white;
            color: #333;
            padding: 12px 30px;
            border-radius: 30px;
            font-weight: bold;
            text-decoration: none;
            transition: 0.3s;
        }
        header a:hover { background: #eee; transform: scale(1.05); }

        /* FITUR */
        section {
            padding: 60px 20px;
            text-align: center;
        }
        h2 { font-size: 2em; margin-bottom: 40px; }
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            max-width: 1000px;
            margin: auto;
        }
        .feature {
            background: white;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 6px 15px rgba(0,0,0,0.1);
            transition: 0.3s;
            animation: fadeUp 1s ease-in-out;
        }
        .feature:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0,0,0,0.15);
        }
        .feature h3 { margin-bottom: 15px; font-size: 1.3em; }
        .feature p { font-size: 0.95em; line-height: 1.5; }

        /* FOOTER */
        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 20px;
            font-size: 0.9em;
        }

        /* ANIMASI */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <!-- HEADER -->
    <header>
        <h1>Selamat Datang di Produk Kami</h1>
        <p>Tingkatkan bisnis Anda dengan solusi modern yang efektif</p>
        <a href="#fitur">Pelajari Lebih Lanjut</a>
    </header>

    <!-- FITUR -->
    <section id="fitur">
        <h2>Kenapa Memilih Kami?</h2>
        <div class="features">
            <div class="feature">
                <h3>🚀 Cepat & Efisien</h3>
                <p>Teknologi modern untuk hasil maksimal tanpa ribet.</p>
            </div>
            <div class="feature">
                <h3>🔒 Aman & Terpercaya</h3>
                <p>Keamanan data Anda adalah prioritas utama kami.</p>
            </div>
            <div class="feature">
                <h3>📞 Dukungan 24/7</h3>
                <p>Tim profesional siap membantu kapan saja.</p>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        &copy; 2025 Perusahaan Anda. Semua Hak Dilindungi.
    </footer>

</body>
</html>
