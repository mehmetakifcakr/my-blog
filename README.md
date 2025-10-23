<!DOCTYPE html>
<html lang="tr" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mehmet Akif ÇAKIR | Kişisel Blog</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@latest"></script>

    <style>
        :root {
            --background-light: #ffffff;
            --text-light: #111827;
            --primary-light: #8B5CF6;
            --secondary-light: #EC4899;
            --card-light: #f9fafb;
            --border-light: #e5e7eb;

            --background-dark: #111827;
            --text-dark: #f9fafb;
            --primary-dark: #A78BFA;
            --secondary-dark: #F472B6;
            --card-dark: #1f2937;
            --border-dark: #374151;

            --gradient-start: #6D28D9;
            --gradient-mid: #BE185D;
            --gradient-end: #4F46E5;
        }

        html.light {
            --bg-color: var(--background-light);
            --text-color: var(--text-light);
            --primary-color: var(--primary-light);
            --secondary-color: var(--secondary-light);
            --card-color: var(--card-light);
            --border-color: var(--border-light);
        }

        html.dark {
            --bg-color: var(--background-dark);
            --text-color: var(--text-dark);
            --primary-color: var(--primary-dark);
            --secondary-color: var(--secondary-dark);
            --card-color: var(--card-dark);
            --border-color: var(--border-dark);
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            transition: background-color 0.5s ease, color 0.5s ease;
        }
        
        .section-card {
            background-color: var(--card-color);
            border: 1px solid var(--border-color);
            transition: transform 0.3s ease;
        }

        .section-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
        }

        .animated-gradient-bg {
            background: linear-gradient(300deg, var(--gradient-start), var(--gradient-mid), var(--gradient-end));
            background-size: 400% 400%;
            animation: gradient-animation 20s ease infinite;
            position: absolute;
            inset: 0;
            z-index: -2;
            opacity: 0.2;
        }

        @keyframes gradient-animation {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .scroll-animation {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.8s ease-out, transform 0.8s ease-out;
        }

        .scroll-animation.animate {
            opacity: 1;
            transform: translateY(0);
        }

        .video-aspect { position: relative; width: 100%; padding-bottom: 56.25%; background-color: #000; }
        .video-aspect video, .video-aspect img { position: absolute; top: 0; left: 0; width: 100%; height: 100%; object-fit: cover; }

        .sidebar-nav { position: fixed; top: 50%; left: 1rem; transform: translateY(-50%); z-index: 50; }
        .sidebar-nav a { display: block; padding: 0.75rem; margin-bottom: 0.5rem; border-radius: 50%; background-color: var(--card-color); color: var(--text-color); opacity: 0.5; transition: all 0.3s ease; position: relative; }

        .sidebar-nav a:hover, .sidebar-nav a.active {
            opacity: 1;
            background-color: var(--primary-color);
            color: white;
        }

        #preloader { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background-color: var(--bg-color); z-index: 99999; display: flex; justify-content: center; align-items: center; }

        .preloader-text span { display: inline-block; opacity: 0; transform: translateY(20px); animation: fadeInOut 1.2s forwards; font-size: 2rem; font-weight: 800; color: var(--primary-color); }

        @keyframes fadeInOut {
            0% { opacity: 0; transform: translateY(20px); }
            50% { opacity: 1; transform: translateY(0); }
            100% { opacity: 0; transform: translateY(-20px); }
        }
    </style>
</head>
<body class="antialiased overflow-x-hidden loading">

    <!-- Preloader -->
    <div id="preloader">
        <div class="preloader-text text-4xl font-extrabold"></div>
    </div>

    <!-- Sidebar Nav -->
    <nav class="sidebar-nav hidden lg:block">
        <a href="#home" data-section="home" class="active">Ana Sayfa</a>
        <a href="#resume" data-section="resume">Yolculuğum</a>
        <a href="#projects" data-section="projects">Projelerim</a>
        <a href="#education" data-section="education">Eğitim</a>
        <a href="#contact" data-section="contact">İletişim</a>
    </nav>

    <!-- Header -->
    <header class="fixed top-0 left-0 right-0 z-40 transition-all duration-300 backdrop-blur-md" id="header">
        <div class="container mx-auto px-6 py-4 flex justify-between items-center">
            <a href="#home" class="text-2xl font-bold tracking-wider text-gradient"> MAC </a>
        </div>
    </header>

    <main class="container mx-auto px-6 pt-24">

        <!-- Ana Sayfa (Hero) Bölümü -->
        <section id="home" class="min-h-screen flex items-center justify-center relative -mt-24 overflow-hidden">
            <div class="animated-gradient-bg"></div>
            <div class="text-center relative z-10">
                <h1 class="text-5xl md:text-7xl font-extrabold mb-4 scroll-animation" style="transition-delay: 100ms;">İnovasyonla Geleceği</h1>
                <h2 class="text-3xl md:text-5xl font-bold mb-6 scroll-animation" style="transition-delay: 200ms;">Şekillendiren Mekatronik Tutkunu</h2>
                <p class="max-w-3xl mx-auto text-lg md:text-xl opacity-80 mb-10 scroll-animation" style="transition-delay: 300ms;">
                    Teknoloji tutkusu, inovasyon anlayışı ve iş dünyasına yönelik sağlam adımlarla karşınızdayım.
                </p>
                <a href="#projects" class="inline-block bg-gradient-to-r from-[var(--primary-color)] to-[var(--secondary-color)] text-white font-bold py-3 px-8 rounded-lg text-lg hover:opacity-90 transform hover:scale-105 transition-transform scroll-animation" style="transition-delay: 400ms;">
                    Projelerimi Keşfedin
                </a>
            </div>
        </section>

        <!-- Özgeçmiş Bölümü -->
        <section id="resume" class="py-24">
            <div class="text-center mb-16">
                <h2 class="text-4xl font-bold mb-2 scroll-animation text-gradient">Yolculuğum</h2>
            </div>
        </section>

        <!-- Footer -->
        <footer class="text-center py-8 border-t border-[var(--border-color)]">
            <p>&copy; 2025 Mehmet Akif ÇAKIR. Tüm Hakları Saklıdır.</p>
        </footer>

    </main>

    <!-- Google Translate Script -->
    <script type="text/javascript">
        function googleTranslateElementInit() {
            new google.translate.TranslateElement({pageLanguage: 'tr', layout: google.translate.TranslateElement.InlineLayout.SIMPLE}, 'google_translate_element');
        }
    </script>
    <script type="text/javascript" src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const preloader = document.getElementById('preloader');
            setTimeout(() => {
                preloader.style.opacity = '0';
                document.body.classList.remove('loading');
                setTimeout(() => preloader.style.display = 'none', 500);
            }, 1500);
        });
    </script>
</body>
</html>
