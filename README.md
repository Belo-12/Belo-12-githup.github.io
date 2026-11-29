# Belo-12-githup.github.io<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Rita Natercia Belo — Profil Pribadi & Akademik</title>
  <!-- Memuat Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Memuat Google Font: Inter & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet" />

  <script>
    // Konfigurasi kustom Tailwind CSS untuk font dan palet warna elegan
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'sans-serif'],
          },
          colors: {
            brand: {
              50: '#fdf2f8',
              100: '#fce7f3',
              500: '#ec4899',
              600: '#db2777',
              700: '#be185d',
              900: '#831843',
            },
            accent: {
              500: '#f59e0b',
              600: '#d97706',
            }
          },
          boxShadow: {
            'soft': '0 10px 30px -10px rgba(15, 23, 42, 0.08)',
            'glow': '0 0 25px rgba(236, 72, 153, 0.25)',
          }
        }
      }
    };
  </script>

  <style>
    /* Animasi halus saat muncul dan efek latar belakang dekoratif */
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-8px); }
    }
    .animate-float-slow {
      animation: floatSlow 5s ease-in-out infinite;
    }
    .glass-card {
      background: rgba(255, 255, 255, 0.88);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased selection:bg-brand-100 selection:text-brand-700 overflow-x-hidden">

  <!-- Dekorasi Latar Belakang Halus -->
  <div class="fixed inset-0 -z-10 overflow-hidden pointer-events-none">
    <div class="absolute -top-24 -right-24 w-80 h-80 sm:w-96 sm:h-96 rounded-full bg-brand-100/70 blur-3xl"></div>
    <div class="absolute top-1/3 -left-24 w-72 h-72 sm:w-96 sm:h-96 rounded-full bg-amber-100/60 blur-3xl"></div>
    <div class="absolute bottom-0 right-1/4 w-80 h-80 rounded-full bg-rose-100/50 blur-3xl"></div>
  </div>

  <!-- Navigasi Atas Responsif -->
  <header class="sticky top-0 z-40 glass-card border-b border-slate-200/70">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <a href="#beranda" class="flex items-center gap-2.5 group focus:outline-none">
        <span class="w-9 h-9 rounded-xl bg-gradient-to-br from-brand-600 to-accent-500 text-white font-display font-bold flex items-center justify-center shadow-sm group-hover:scale-105 transition-transform">
          R
        </span>
        <span class="font-display font-bold text-slate-900 tracking-tight text-base sm:text-lg">
          Rita N. Belo
        </span>
      </a>

      <!-- Menu Navigasi Desktop -->
      <nav class="hidden md:flex items-center gap-6 text-sm font-medium text-slate-600">
        <a href="#biodata" class="hover:text-brand-600 transition-colors py-2">Biodata</a>
        <a href="#pendidikan" class="hover:text-brand-600 transition-colors py-2">Pendidikan</a>
        <a href="#perjalanan" class="hover:text-brand-600 transition-colors py-2">Perjalanan</a>
        <a href="#kontak" class="px-4 py-2 rounded-xl bg-slate-900 text-white hover:bg-brand-600 transition-colors shadow-sm">
          Sapa Rita
        </a>
      </nav>

      <!-- Tombol Menu Mobile -->
      <button
        id="mobile-menu-btn"
        type="button"
        aria-label="Buka menu navigasi"
        class="md:hidden p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 active:scale-95 transition"
      >
        <svg id="menu-icon-open" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
        <svg id="menu-icon-close" class="w-6 h-6 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Menu Dropdown Mobile -->
    <div id="mobile-menu" class="hidden md:hidden border-t border-slate-200/70 bg-white/95 backdrop-blur-md">
      <div class="px-4 py-3 space-y-1 text-sm font-medium text-slate-700">
        <a href="#biodata" class="mobile-link block px-3 py-2.5 rounded-xl hover:bg-brand-50 hover:text-brand-700 transition">Biodata Lengkap</a>
        <a href="#pendidikan" class="mobile-link block px-3 py-2.5 rounded-xl hover:bg-brand-50 hover:text-brand-700 transition">Pendidikan</a>
        <a href="#perjalanan" class="mobile-link block px-3 py-2.5 rounded-xl hover:bg-brand-50 hover:text-brand-700 transition">Perjalanan Singkat</a>
        <a href="#kontak" class="mobile-link block px-3 py-2.5 rounded-xl bg-brand-600 text-white text-center font-semibold hover:bg-brand-700 transition">Sapa Rita</a>
      </div>
    </div>
  </header>

  <!-- Kotak Pesan / Notifikasi Kustom (Pengganti alert) -->
  <div
    id="toast-box"
    role="status"
    aria-live="polite"
    class="fixed bottom-5 right-5 z-50 max-w-sm w-full sm:w-auto transform translate-y-24 opacity-0 pointer-events-none transition-all duration-300"
  >
    <div class="bg-slate-900 text-white px-4 py-3.5 rounded-2xl shadow-xl border border-slate-700/80 flex items-center gap-3">
      <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 shrink-0"></span>
      <p id="toast-message" class="text-sm font-medium leading-snug"></p>
    </div>
  </div>

  <!-- Bagian Utama (Hero) -->
  <main class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-12 space-y-12 sm:space-y-16">
    <section id="beranda" class="glass-card rounded-3xl border border-white shadow-soft p-6 sm:p-10">
      <div class="grid grid-cols-1 md:grid-cols-12 gap-8 md:gap-10 items-center">
        <!-- Kolom Foto Profil -->
        <div class="md:col-span-5 flex flex-col items-center">
          <div class="relative animate-float-slow">
            <div class="absolute -inset-1.5 rounded-[2rem] bg-gradient-to-tr from-brand-500 via-amber-400 to-rose-400 opacity-75 blur-sm"></div>
            <div class="relative w-56 h-72 sm:w-64 sm:h-80 rounded-[1.85rem] overflow-hidden bg-slate-200 border-4 border-white shadow-lg">
              <img
                id="profile-photo"
                src="IMG_3072.jpeg"
                alt="Foto profil Rita Natercia Belo"
                class="w-full h-full object-cover object-center"
              />
            </div>

            <!-- Badge Zodiak Mengambang -->
            <div class="mt-4 md:mt-0 md:absolute md:-bottom-3 md:-right-3 bg-white px-3.5 py-2 rounded-2xl shadow-md border border-slate-100 flex items-center gap-2">
              <span class="text-lg" aria-hidden="true">🏹</span>
              <div class="text-left">
                <p class="text-[11px] uppercase tracking-wider text-slate-400 font-semibold leading-none">Zodiak</p>
                <p class="text-xs sm:text-sm font-bold text-slate-800 leading-tight">Sagitarius</p>
              </div>
            </div>
          </div>

          <!-- Tombol Ganti / Unggah Foto Lokal -->
          <div class="mt-6 flex flex-wrap items-center justify-center gap-2">
            <label for="photo-upload" class="cursor-pointer inline-flex items-center gap-1.5 text-xs font-medium text-slate-600 hover:text-brand-600 bg-slate-100 hover:bg-brand-50 px-3.5 py-2 rounded-xl transition">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />
              </svg>
              Ganti Foto
            </label>
            <input id="photo-upload" type="file" accept="image/*" class="hidden" />
          </div>
        </div>

        <!-- Kolom Perkenalan -->
        <div class="md:col-span-7 text-center md:text-left space-y-5">
          <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-brand-50 text-brand-700 border border-brand-100 text-xs sm:text-sm font-medium">
            <span>🇹🇱</span>
            <span>Asal Timor-Leste • Mahasiswi Manajemen UNSRAT</span>
          </div>

          <h1 class="font-display text-3xl sm:text-4xl lg:text-5xl font-extrabold text-slate-900 tracking-tight leading-tight">
            Rita Natercia Belo
          </h1>

          <p class="text-slate-600 text-sm sm:text-base leading-relaxed max-w-2xl mx-auto md:mx-0">
            Halo! Saya lahir di <span class="font-semibold text-slate-800">Vemasse, Timor-Leste</span>, dan saat ini menempuh studi di
            <span class="font-semibold text-slate-800">Program Studi Manajemen, Fakultas Ekonomi dan Bisnis, Universitas Sam Ratulangi (UNSRAT)</span>,
            serta berdomisili di <span class="font-semibold text-slate-800">Malalayang, Bahu, Manado, Sulawesi Utara</span>.
          </p>

          <!-- Ringkasan Kartu Kecil -->
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 pt-1">
            <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/70 text-left">
              <p class="text-xs text-slate-400 font-medium">Lahir</p>
              <p class="text-sm font-semibold text-slate-800 mt-0.5">19 Desember 2006</p>
              <p id="age-display" class="text-xs text-brand-600 font-medium mt-0.5">Menghitung usia...</p>
            </div>

            <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/70 text-left">
              <p class="text-xs text-slate-400 font-medium">Asal Negara</p>
              <p class="text-sm font-semibold text-slate-800 mt-0.5">Timor-Leste</p>
              <p class="text-xs text-slate-500 mt-0.5">Lahir di Vemasse</p>
            </div>

            <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/70 text-left">
              <p class="text-xs text-slate-400 font-medium">Domisili Saat Ini</p>
              <p class="text-sm font-semibold text-slate-800 mt-0.5">Manado, Sulut</p>
              <p class="text-xs text-slate-500 mt-0.5">Malalayang, Bahu</p>
            </div>
          </div>

          <!-- Tombol Aksi -->
          <div class="flex flex-wrap items-center justify-center md:justify-start gap-3 pt-2">
            <a href="#biodata" class="px-5 py-3 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-semibold shadow-sm transition active:scale-[0.99]">
              Lihat Biodata Lengkap
            </a>
            <button
              id="copy-summary-btn"
              type="button"
              class="px-5 py-3 rounded-xl bg-white hover:bg-slate-100 text-slate-700 border border-slate-200 text-sm font-semibold transition active:scale-[0.99]"
            >
              Salin Ringkasan Profil
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- Bagian Biodata Lengkap -->
    <section id="biodata" class="space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-brand-600">Informasi Pribadi</span>
          <h2 class="font-display text-2xl sm:text-3xl font-bold text-slate-900 mt-1">Biodata Rita Natercia Belo</h2>
        </div>
        <p class="text-xs sm:text-sm text-slate-500">Data identitas, asal, dan domisili terkini</p>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-5">
        <!-- Item 1: Nama -->
        <div class="glass-card p-5 rounded-2xl border border-slate-200/80 shadow-soft hover:border-brand-200 transition">
          <p class="text-xs font-semibold uppercase tracking-wider text-slate-400">Nama Lengkap</p>
          <p class="font-display text-lg font-bold text-slate-900 mt-1.5">Rita Natercia Belo</p>
        </div>

        <!-- Item 2: Tempat, Tanggal Lahir -->
        <div class="glass-card p-5 rounded-2xl border border-slate-200/80 shadow-soft hover:border-brand-200 transition">
          <p class="text-xs font-semibold uppercase tracking-wider text-slate-400">Tempat, Tanggal Lahir</p>
          <p class="font-display text-lg font-bold text-slate-900 mt-1.5">Vemasse, 19-12-2006</p>
        </div>

        <!-- Item 3: Asal Negara -->
        <div class="glass-card p-5 rounded-2xl border border-slate-200/80 shadow-soft hover:border-brand-200 transition">
          <p class="text-xs font-semibold uppercase tracking-wider text-slate-400">Asal Negara</p>
          <p class="font-display text-lg font-bold text-slate-900 mt-1.5">Timor-Leste</p>
        </div>

        <!-- Item 4: Zodiak -->
        <div class="glass-card p-5 rounded-2xl border border-slate-200/80 shadow-soft hover:border-brand-200 transition">
          <p class="text-xs font-semibold uppercase tracking-wider text-slate-400">Zodiak</p>
          <p class="font-display text-lg font-bold text-slate-900 mt-1.5">Sagitarius</p>
          <p class="text-xs text-slate-500 mt-1">22 November – 21 Desember</p>
        </div>

        <!-- Item 5: Alamat Sekarang -->
        <div class="glass-card p-5 rounded-2xl border border-slate-200/80 shadow-soft hover:border-brand-200 transition sm:col-span-2">
          <p class="text-xs font-semibold uppercase tracking-wider text-slate-400">Alamat Sekarang</p>
          <p class="font-display text-lg font-bold text-slate-900 mt-1.5">
            Manado, Sulawesi Utara (Malalayang, Bahu)
          </p>
        </div>
      </div>
    </section>

    <!-- Bagian Pendidikan -->
    <section id="pendidikan" class="space-y-6">
      <div>
        <span class="text-xs font-bold uppercase tracking-wider text-brand-600">Latar Belakang Akademik</span>
        <h2 class="font-display text-2xl sm:text-3xl font-bold text-slate-900 mt-1">Pendidikan Tinggi</h2>
      </div>

      <div class="glass-card rounded-3xl border border-slate-200/80 shadow-soft p-6 sm:p-8">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-6">
          <div class="space-y-3">
            <span class="inline-block px-3 py-1 rounded-full text-xs font-semibold bg-amber-50 text-amber-700 border border-amber-200/80">
              Sedang Menempuh Pendidikan
            </span>
            <h3 class="font-display text-xl sm:text-2xl font-bold text-slate-900">
              Universitas Sam Ratulangi (UNSRAT)
            </h3>
            <div class="space-y-1.5 text-sm sm:text-base text-slate-600">
              <p><span class="font-semibold text-slate-800">Fakultas:</span> Ekonomi dan Bisnis</p>
              <p><span class="font-semibold text-slate-800">Program Studi:</span> Manajemen</p>
              <p><span class="font-semibold text-slate-800">Lokasi Kampus:</span> Manado, Sulawesi Utara</p>
            </div>
          </div>

          <div class="md:text-right bg-slate-50 p-5 rounded-2xl border border-slate-200/70 shrink-0">
            <p class="text-xs uppercase tracking-wider text-slate-400 font-semibold">Fokus Studi</p>
            <p class="font-display text-base font-bold text-slate-800 mt-1">Manajemen & Bisnis</p>
            <p class="text-xs text-slate-500 mt-1">FEB • UNSRAT</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Bagian Perjalanan Singkat -->
    <section id="perjalanan" class="space-y-6">
      <div>
        <span class="text-xs font-bold uppercase tracking-wider text-brand-600">Jejak Langkah</span>
        <h2 class="font-display text-2xl sm:text-3xl font-bold text-slate-900 mt-1">Perjalanan Singkat</h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-6">
        <div class="glass-card p-6 rounded-2xl border border-slate-200/80 shadow-soft">
          <span class="text-xs font-bold text-brand-600">19 Desember 2006</span>
          <h3 class="font-display text-lg font-bold text-slate-900 mt-1">Lahir di Vemasse</h3>
          <p class="text-sm text-slate-600 mt-2 leading-relaxed">
            Lahir di Vemasse, Timor-Leste, dengan zodiak Sagitarius.
          </p>
        </div>

        <div class="glass-card p-6 rounded-2xl border border-slate-200/80 shadow-soft">
          <span class="text-xs font-bold text-brand-600">Pendidikan Akademik</span>
          <h3 class="font-display text-lg font-bold text-slate-900 mt-1">Fakultas Ekonomi dan Bisnis</h3>
          <p class="text-sm text-slate-600 mt-2 leading-relaxed">
            Menjalani perkuliahan pada Program Studi Manajemen di Universitas Sam Ratulangi (UNSRAT).
          </p>
        </div>

        <div class="glass-card p-6 rounded-2xl border border-slate-200/80 shadow-soft">
          <span class="text-xs font-bold text-brand-600">Domisili Saat Ini</span>
          <h3 class="font-display text-lg font-bold text-slate-900 mt-1">Malalayang, Bahu — Manado</h3>
          <p class="text-sm text-slate-600 mt-2 leading-relaxed">
            Tinggal di kawasan Malalayang, Bahu, Kota Manado, Sulawesi Utara.
          </p>
        </div>
      </div>
    </section>

    <!-- Bagian Pesan / Sapaan Interaktif -->
    <section id="kontak" class="glass-card rounded-3xl border border-slate-200/80 shadow-soft p-6 sm:p-8">
      <div class="max-w-2xl mx-auto">
        <div class="text-center mb-6">
          <span class="text-xs font-bold uppercase tracking-wider text-brand-600">Buku Tamu</span>
          <h2 class="font-display text-2xl sm:text-3xl font-bold text-slate-900 mt-1">Kirim Pesan atau Sapaan</h2>
          <p class="text-sm text-slate-500 mt-1.5">
            Tinggalkan sapaan atau catatan singkat untuk Rita Natercia Belo.
          </p>
        </div>

        <form id="greeting-form" class="space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label for="sender-name" class="block text-xs font-semibold text-slate-700 mb-1.5">Nama Anda</label>
              <input
                id="sender-name"
                type="text"
                required
                placeholder="Contoh: Maria"
                class="w-full px-4 py-2.5 rounded-xl bg-white border border-slate-200 text-sm text-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500/40 focus:border-brand-500 transition"
              />
            </div>
            <div>
              <label for="sender-origin" class="block text-xs font-semibold text-slate-700 mb-1.5">Asal / Kota</label>
              <input
                id="sender-origin"
                type="text"
                placeholder="Contoh: Manado"
                class="w-full px-4 py-2.5 rounded-xl bg-white border border-slate-200 text-sm text-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500/40 focus:border-brand-500 transition"
              />
            </div>
          </div>

          <div>
            <label for="sender-message" class="block text-xs font-semibold text-slate-700 mb-1.5">Pesan</label>
            <textarea
              id="sender-message"
              rows="3"
              required
              placeholder="Tulis pesan Anda di sini..."
              class="w-full px-4 py-2.5 rounded-xl bg-white border border-slate-200 text-sm text-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500/40 focus:border-brand-500 transition"
            ></textarea>
          </div>

          <button
            type="submit"
            class="w-full sm:w-auto px-6 py-3 rounded-xl bg-slate-900 hover:bg-brand-600 text-white text-sm font-semibold transition active:scale-[0.99]"
          >
            Kirim Sapaan
          </button>
        </form>

        <!-- Daftar Sapaan Terbaru -->
        <div id="greeting-list" class="mt-6 space-y-3"></div>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer class="border-t border-slate-200/80 bg-white/70 backdrop-blur-sm py-6 px-4 text-center text-xs sm:text-sm text-slate-500">
    <p>Profil <span class="font-semibold text-slate-700">Rita Natercia Belo</span> • Manajemen, FEB UNSRAT • Manado, Sulawesi Utara</p>
  </footer>

  <script>
    /**
     * Menampilkan pesan notifikasi melayang di pojok kanan bawah
     * tanpa menggunakan alert().
     */
    function showToast(message) {
      try {
        const toastBox = document.getElementById('toast-box');
        const toastMessage = document.getElementById('toast-message');
        if (!toastBox || !toastMessage) return;

        toastMessage.textContent = message;
        toastBox.classList.remove('translate-y-24', 'opacity-0', 'pointer-events-none');
        toastBox.classList.add('translate-y-0', 'opacity-100');

        clearTimeout(window.__toastTimer);
        window.__toastTimer = setTimeout(() => {
          toastBox.classList.remove('translate-y-0', 'opacity-100');
          toastBox.classList.add('translate-y-24', 'opacity-0', 'pointer-events-none');
        }, 3200);
      } catch (err) {
        console.error('Gagal menampilkan notifikasi:', err);
      }
    }

    /**
     * Menghitung usia berdasarkan tanggal lahir 19 Desember 2006.
     */
    function updateAgeDisplay() {
      try {
        const ageEl = document.getElementById('age-display');
        if (!ageEl) return;

        const birthDate = new Date(2006, 11, 19); // Bulan 11 = Desember (0-indexed)
        const today = new Date();

        let age = today.getFullYear() - birthDate.getFullYear();
        const monthDiff = today.getMonth() - birthDate.getMonth();
        const dayDiff = today.getDate() - birthDate.getDate();

        if (monthDiff < 0 || (monthDiff === 0 && dayDiff < 0)) {
          age--;
        }

        ageEl.textContent = `Usia ${Math.max(age, 0)} tahun`;
      } catch (err) {
        console.error('Gagal menghitung usia:', err);
      }
    }

    /**
     * Mengatur menu navigasi responsif pada perangkat mobile.
     */
    function initMobileMenu() {
      try {
        const btn = document.getElementById('mobile-menu-btn');
        const menu = document.getElementById('mobile-menu');
        const iconOpen = document.getElementById('menu-icon-open');
        const iconClose = document.getElementById('menu-icon-close');
        const links = document.querySelectorAll('.mobile-link');

        if (!btn || !menu) return;

        const toggleMenu = (forceClose = false) => {
          const isHidden = menu.classList.contains('hidden');
          const shouldOpen = forceClose ? false : isHidden;

          menu.classList.toggle('hidden', !shouldOpen);
          iconOpen?.classList.toggle('hidden', shouldOpen);
          iconClose?.classList.toggle('hidden', !shouldOpen);
        };

        btn.addEventListener('click', () => toggleMenu());
        links.forEach((link) => {
          link.addEventListener('click', () => toggleMenu(true));
        });
      } catch (err) {
        console.error('Gagal menginisialisasi menu mobile:', err);
      }
    }

    /**
     * Menangani penggantian foto profil secara lokal oleh pengguna
     * serta fallback jika gambar utama belum tersedia di folder preview.
     */
    function initProfilePhotoHandler() {
      try {
        const imgEl = document.getElementById('profile-photo');
        const uploadInput = document.getElementById('photo-upload');

        if (imgEl) {
          imgEl.addEventListener('error', () => {
            const fallbackUrl =
              'https://placehold.co/500x625/fce7f3/831843?text=Rita+Natercia+Belo';
            if (imgEl.src !== fallbackUrl) {
              imgEl.src = fallbackUrl;
            }
          });
        }

        if (uploadInput && imgEl) {
          uploadInput.addEventListener('change', (event) => {
            const file = event.target.files && event.target.files[0];
            if (!file) return;

            if (!file.type.startsWith('image/')) {
              showToast('Silakan pilih file gambar yang valid.');
              return;
            }

            const reader = new FileReader();
            reader.onload = (e) => {
              if (e.target && typeof e.target.result === 'string') {
                imgEl.src = e.target.result;
                showToast('Foto profil berhasil diperbarui.');
              }
            };
            reader.readAsDataURL(file);
          });
        }
      } catch (err) {
        console.error('Gagal mengatur foto profil:', err);
      }
    }

    /**
     * Menyalin ringkasan biodata ke clipboard menggunakan execCommand
     * agar kompatibel di dalam iFrame.
     */
    function initCopySummary() {
      try {
        const copyBtn = document.getElementById('copy-summary-btn');
        if (!copyBtn) return;

        copyBtn.addEventListener('click', () => {
          const summaryText = [
            'Nama: Rita Natercia Belo',
            'Tempat, Tanggal Lahir: Vemasse, 19-12-2006',
            'Asal Negara: Timor-Leste',
            'Zodiak: Sagitarius',
            'Alamat Sekarang: Manado, Sulawesi Utara (Malalayang, Bahu)',
            'Pendidikan: Universitas Sam Ratulangi (UNSRAT)',
            'Fakultas: Ekonomi dan Bisnis',
            'Program Studi: Manajemen'
          ].join('\n');

          const tempTextarea = document.createElement('textarea');
          tempTextarea.value = summaryText;
          tempTextarea.setAttribute('readonly', '');
          tempTextarea.style.position = 'fixed';
          tempTextarea.style.opacity = '0';
          document.body.appendChild(tempTextarea);
          tempTextarea.select();

          const copied = document.execCommand('copy');
          document.body.removeChild(tempTextarea);

          if (copied) {
            showToast('Ringkasan profil berhasil disalin ke clipboard.');
          } else {
            showToast('Tidak dapat menyalin teks secara otomatis.');
          }
        });
      } catch (err) {
        console.error('Gagal menyalin ringkasan:', err);
      }
    }

    /**
     * Mengelola formulir sapaan / buku tamu di halaman.
     */
    function initGreetingForm() {
      try {
        const form = document.getElementById('greeting-form');
        const list = document.getElementById('greeting-list');
        if (!form || !list) return;

        form.addEventListener('submit', (e) => {
          e.preventDefault();

          const nameInput = document.getElementById('sender-name');
          const originInput = document.getElementById('sender-origin');
          const messageInput = document.getElementById('sender-message');

          const name = nameInput?.value.trim() || '';
          const origin = originInput?.value.trim() || '';
          const message = messageInput?.value.trim() || '';

          if (!name || !message) {
            showToast('Mohon lengkapi nama dan pesan terlebih dahulu.');
            return;
          }

          const card = document.createElement('div');
          card.className = 'p-4 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-1';

          const header = document.createElement('div');
          header.className = 'flex items-center justify-between gap-2';

          const author = document.createElement('span');
          author.className = 'text-sm font-bold text-slate-900';
          author.textContent = origin ? `${name} (${origin})` : name;

          const timeLabel = document.createElement('span');
          timeLabel.className = 'text-xs text-slate-400';
          timeLabel.textContent = 'Baru saja';

          const body = document.createElement('p');
          body.className = 'text-sm text-slate-600 leading-relaxed';
          body.textContent = message;

          header.appendChild(author);
          header.appendChild(timeLabel);
          card.appendChild(header);
          card.appendChild(body);

          list.prepend(card);
          form.reset();
          showToast('Sapaan Anda telah ditambahkan.');
        });
      } catch (err) {
        console.error('Gagal mengirim sapaan:', err);
      }
    }

    document.addEventListener('DOMContentLoaded', () => {
      updateAgeDisplay();
      initMobileMenu();
      initProfilePhotoHandler();
      initCopySummary();
      initGreetingForm();
    });
  </script>
</body>
</html>
