<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Long ❤️ Nhung - Hành Trình Yêu Thương</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Dancing+Script:wght@500;700&family=Quicksand:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,700;1,500&family=Be+Vietnam+Pro:wght@400;500;600;700&family=Pacifico&display=swap" rel="stylesheet">
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            'heart': ['"Great Vibes"', 'cursive'],
            'script': ['"Dancing Script"', 'cursive'],
            'body': ['"Quicksand"', 'sans-serif'],
            'serif-romantic': ['"Playfair Display"', 'serif'],
            'vn-clean': ['"Be Vietnam Pro"', 'sans-serif'],
            'pacifico': ['"Pacifico"', 'cursive'],
          }
        }
      }
    }
  </script>

  <style>
    :root {
      --bg-grad-start: #f0f9ff;
      --bg-grad-mid: #e0f2fe;
      --bg-grad-end: #cde9fc;
      --accent-main: #0284c7;
      --accent-mid: #0ea5e9;
      --accent-soft: #7dd3fc;
      --accent-bg-soft: #e0f2fe;
      --accent-border: #bae6fd;
      --btn-from: #0ea5e9;
      --btn-to: #2563eb;
      --font-body: 'Quicksand', sans-serif;
      --font-heading: 'Great Vibes', cursive;
      --font-script: 'Dancing Script', cursive;
    }

    body {
      font-family: var(--font-body);
      background: linear-gradient(135deg, var(--bg-grad-start) 0%, var(--bg-grad-mid) 50%, var(--bg-grad-end) 100%);
      min-height: 100vh;
      overflow-x: hidden;
      transition: background 0.4s ease, font-family 0.25s ease;
    }

    .theme-heading {
      font-family: var(--font-heading);
      color: var(--accent-main);
    }

    .theme-script {
      font-family: var(--font-script);
    }

    .theme-accent-text {
      color: var(--accent-main);
    }

    .theme-accent-mid {
      color: var(--accent-mid);
    }

    .theme-btn-primary {
      background: linear-gradient(to right, var(--btn-from), var(--btn-to));
      color: #ffffff;
    }

    .theme-btn-primary:hover {
      filter: brightness(0.95);
    }

    .theme-soft-badge {
      background-color: var(--accent-bg-soft);
      color: var(--accent-main);
      border-color: var(--accent-border);
    }

    @keyframes heartbeat {
      0%, 100% { transform: scale(1); }
      25% { transform: scale(1.18); }
      40% { transform: scale(1); }
      60% { transform: scale(1.12); }
    }
    .animate-heartbeat {
      animation: heartbeat 1.8s ease-in-out infinite;
    }

    @keyframes spin-slow {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    .animate-spin-slow {
      animation: spin-slow 6s linear infinite;
    }

    .glass-card {
      background: rgba(255, 255, 255, 0.8);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.92);
      box-shadow: 0 10px 30px -5px color-mix(in srgb, var(--accent-mid) 16%, transparent), 0 4px 15px -5px rgba(15, 23, 42, 0.06);
    }

    .bg-decoration {
      position: fixed;
      pointer-events: none;
      z-index: 0;
      opacity: 0.12;
      font-size: 16rem;
      color: var(--accent-main);
      filter: blur(1px);
      transition: color 0.4s ease;
    }

    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: var(--bg-grad-mid);
    }
    ::-webkit-scrollbar-thumb {
      background: var(--accent-soft);
      border-radius: 9999px;
    }
  </style>
</head>
<body class="text-slate-800 relative">

  <!-- MÀN HÌNH KHÓA MẬT KHẨU -->
  <div id="lock-screen" class="fixed inset-0 z-[100] flex items-center justify-center p-4" style="background: linear-gradient(135deg, var(--bg-grad-start) 0%, var(--bg-grad-mid) 50%, var(--bg-grad-end) 100%);">
    <div class="glass-card rounded-3xl p-8 w-full max-w-sm text-center shadow-2xl">
      <div class="w-16 h-16 mx-auto mb-4 rounded-full theme-soft-badge border flex items-center justify-center text-2xl shadow-inner">
        <i class="fa-solid fa-lock animate-heartbeat"></i>
      </div>
      <h2 id="lock-screen-title" class="theme-heading text-4xl mb-1">Long & Nhung</h2>
      <p class="text-sm text-slate-500 mb-6">Nhập mật khẩu account để mở dữ liệu riêng</p>

      <form onsubmit="unlockApp(event)" class="space-y-4">
        <input type="password" id="password-input" required placeholder="Nhập mật khẩu account..." class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-sky-400 text-center text-lg tracking-widest bg-white/90">
        <p id="password-error" class="text-xs text-rose-500 font-semibold hidden">Không tìm thấy account nào khớp mật khẩu này!</p>
        <button type="submit" class="w-full py-3 rounded-xl font-semibold theme-btn-primary shadow-lg transition">
          <i class="fa-solid fa-heart mr-2"></i>Đăng Nhập
        </button>
      </form>

      <div class="mt-4 pt-4 border-t border-slate-200/70">
        <button type="button" onclick="openCreateAccountModal(false)" class="w-full py-2.5 rounded-xl text-xs font-bold theme-soft-badge border hover:brightness-95 transition">
          <i class="fa-solid fa-user-plus mr-1.5"></i>Tạo Account Mới (Mật khẩu riêng)
        </button>
      </div>

      <p class="text-[11px] text-slate-400 mt-4">Account mặc định: <strong class="text-slate-600">Long & Nhung</strong> • Mật khẩu: <strong class="text-slate-600">1402</strong></p>
    </div>
  </div>

  <!-- Trang trí góc nền -->
  <div class="bg-decoration -top-20 -left-20 rotate-12"><i class="fa-solid fa-heart"></i></div>
  <div class="bg-decoration -bottom-24 -right-20 -rotate-12"><i class="fa-solid fa-heart"></i></div>

  <!-- Canvas hiệu ứng trái tim bay -->
  <canvas id="blue-hearts-canvas" class="fixed inset-0 w-full h-full pointer-events-none z-0"></canvas>

  <!-- Âm thanh nhạc nền -->
  <audio id="bg-music" loop preload="auto"></audio>

  <!-- Cụm trình phát nhạc góc phải dưới -->
  <div class="fixed bottom-6 right-6 z-40 flex flex-col items-end gap-2 max-w-[92vw]">
    <div id="lyrics-box" class="bg-white/92 backdrop-blur-md border border-white shadow-xl rounded-2xl px-4 py-2.5 text-right max-w-sm">
      <div class="flex items-center justify-between gap-3 mb-1">
        <span class="text-[10px] font-bold uppercase tracking-wider theme-accent-text">
          <i class="fa-solid fa-microphone-lines mr-1"></i>Lời bài hát tình yêu
        </span>
        <button onclick="toggleLyricsBox()" class="text-[10px] text-slate-400 hover:text-slate-600" title="Ẩn/Hiện lời nhạc">
          <i id="lyrics-toggle-icon" class="fa-solid fa-chevron-down"></i>
        </button>
      </div>
      <p id="lyric-line" class="theme-script text-lg sm:text-xl text-slate-700 leading-snug">
        "Nhấn nút phát để nghe giai điệu & lời yêu thương..."
      </p>
    </div>

    <div class="flex items-center gap-2 bg-white/92 backdrop-blur-md border border-white shadow-xl rounded-full pl-3.5 pr-1.5 py-1.5">
      <div class="text-left leading-tight min-w-0">
        <div id="track-title" class="text-[11px] font-bold theme-accent-text truncate">1. Nắng Ấm Bên Nhau (Vocal & Lyric VN - No Copyright)</div>
        <div id="music-status" class="text-[10px] text-slate-500 truncate">List nhạc có lời • Nhấn đĩa để phát</div>
      </div>
      <button onclick="openPlaylistModal()" class="w-8 h-8 rounded-full theme-soft-badge border flex items-center justify-center transition shrink-0" title="Mở danh sách nhạc có lời">
        <i class="fa-solid fa-list-ul text-xs"></i>
      </button>
      <button onclick="cycleTrack()" class="w-8 h-8 rounded-full theme-soft-badge border flex items-center justify-center transition shrink-0" title="Bài tiếp theo trong list">
        <i class="fa-solid fa-forward-step text-xs"></i>
      </button>
      <label for="custom-audio-upload" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center transition cursor-pointer shrink-0" title="Tải file nhạc MP3 riêng của bạn">
        <i class="fa-solid fa-music text-xs"></i>
      </label>
      <input type="file" id="custom-audio-upload" accept="audio/*" class="hidden" onchange="handleCustomAudio(event)">
      <button id="music-btn" onclick="toggleMusic()" class="w-10 h-10 rounded-full theme-btn-primary flex items-center justify-center transition shadow shrink-0" title="Bật/Tắt nhạc nền">
        <i id="music-icon" class="fa-solid fa-compact-disc text-xl"></i>
      </button>
    </div>
  </div>

  <!-- Nội dung chính -->
  <div id="main-content" class="relative z-10 max-w-5xl mx-auto px-4 py-8 md:py-12 hidden">

    <!-- Thanh nút phụ góc trên -->
    <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
      <div class="flex flex-wrap items-center gap-2">
        <div class="inline-flex items-center gap-2 text-xs bg-white/85 theme-accent-text px-3.5 py-1.5 rounded-full border border-white shadow-sm font-semibold">
          <i class="fa-solid fa-user-shield"></i>
          <span>Account: <strong id="active-account-label">Long & Nhung</strong></span>
        </div>
        <div id="cloud-sync-badge" class="inline-flex items-center gap-1.5 text-[11px] bg-white/80 text-slate-500 px-3 py-1.5 rounded-full border border-white shadow-sm font-semibold">
          <i class="fa-solid fa-cloud"></i>
          <span id="cloud-sync-text">Cloud: Chờ cấu hình</span>
        </div>
      </div>

      <div class="flex flex-wrap justify-end gap-2">
        <button onclick="openAccountModal()" class="text-xs bg-white/85 hover:bg-white theme-accent-text px-3.5 py-1.5 rounded-full border border-white shadow-sm transition font-semibold">
          <i class="fa-solid fa-users-gear mr-1"></i> Account & Mật khẩu
        </button>
        <button onclick="openAppearanceModal()" class="text-xs bg-white/85 hover:bg-white theme-accent-text px-3.5 py-1.5 rounded-full border border-white shadow-sm transition font-semibold">
          <i class="fa-solid fa-palette mr-1"></i> Màu & Font chữ
        </button>
        <button onclick="lockApp()" class="text-xs bg-white/85 hover:bg-rose-50 text-rose-500 px-3.5 py-1.5 rounded-full border border-rose-200 shadow-sm transition font-semibold">
          <i class="fa-solid fa-lock mr-1"></i> Khóa web
        </button>
      </div>
    </div>

    <!-- HEADER -->
    <header class="text-center mb-10">
      <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/90 theme-accent-text text-sm font-semibold shadow-sm mb-4 border border-white">
        <i class="fa-solid fa-heart text-xs theme-accent-mid animate-heartbeat"></i>
        <span>Chuyện Tình Của Chúng Mình</span>
        <i class="fa-solid fa-heart text-xs theme-accent-mid animate-heartbeat"></i>
      </div>

      <h1 id="hero-couple-title" class="theme-heading text-6xl sm:text-7xl md:text-8xl drop-shadow-sm flex items-center justify-center flex-wrap gap-3 sm:gap-6 my-2">
        <span>Long</span>
        <span class="theme-accent-mid text-4xl sm:text-5xl md:text-6xl animate-heartbeat drop-shadow-md">
          <i class="fa-solid fa-heart"></i>
        </span>
        <span>Nhung</span>
      </h1>

      <p class="theme-script text-2xl sm:text-3xl text-slate-600 mt-2">
        "Mỗi khoảnh khắc bên em đều là một trang nhật ký tuyệt đẹp"
      </p>

      <div class="mt-8 glass-card rounded-3xl p-6 max-w-2xl mx-auto">
        <div class="flex flex-col sm:flex-row items-center justify-between gap-4 border-b border-slate-200/70 pb-4 mb-4">
          <div class="flex items-center gap-2 theme-accent-text font-semibold">
            <i class="fa-regular fa-calendar-days text-lg"></i>
            <span>Chúng mình đã bên nhau từ: <strong id="start-date-display">14/02/2023</strong></span>
          </div>
          <button onclick="openDateModal()" class="text-xs theme-soft-badge border px-3 py-1.5 rounded-full transition font-semibold">
            <i class="fa-solid fa-pen mr-1"></i> Đổi ngày
          </button>
        </div>

        <div class="grid grid-cols-4 gap-3 text-center">
          <div class="bg-white/90 rounded-2xl p-3 shadow-sm border border-white">
            <div id="days-count" class="text-2xl sm:text-4xl font-bold theme-accent-text">0</div>
            <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Ngày</div>
          </div>
          <div class="bg-white/90 rounded-2xl p-3 shadow-sm border border-white">
            <div id="hours-count" class="text-2xl sm:text-4xl font-bold theme-accent-text">0</div>
            <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Giờ</div>
          </div>
          <div class="bg-white/90 rounded-2xl p-3 shadow-sm border border-white">
            <div id="minutes-count" class="text-2xl sm:text-4xl font-bold theme-accent-text">0</div>
            <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Phút</div>
          </div>
          <div class="bg-white/90 rounded-2xl p-3 shadow-sm border border-white">
            <div id="seconds-count" class="text-2xl sm:text-4xl font-bold theme-accent-text">0</div>
            <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Giây</div>
          </div>
        </div>
      </div>
    </header>

    <!-- Thanh công cụ -->
    <div class="flex flex-col sm:flex-row items-center justify-between gap-4 mb-10">
      <div class="glass-card p-1.5 rounded-full flex items-center gap-1">
        <button id="tab-timeline" onclick="switchView('timeline')" class="px-6 py-2 rounded-full font-semibold text-sm transition theme-btn-primary shadow-md">
          <i class="fa-solid fa-clock-rotate-left mr-2"></i>Dòng Thời Gian
        </button>
        <button id="tab-gallery" onclick="switchView('gallery')" class="px-6 py-2 rounded-full font-semibold text-sm transition theme-accent-text hover:bg-white/60">
          <i class="fa-solid fa-images mr-2"></i>Album Ảnh
        </button>
      </div>

      <button onclick="openAddModal()" class="theme-btn-primary font-semibold px-6 py-3 rounded-full shadow-lg transition transform hover:-translate-y-0.5 flex items-center gap-2">
        <i class="fa-solid fa-plus"></i>
        <span>Thêm Kỷ Niệm Mới</span>
      </button>
    </div>

    <!-- VIEW 1: TIMELINE -->
    <main id="timeline-view" class="relative">
      <div id="timeline-line" class="hidden md:block absolute left-1/2 transform -translate-x-1/2 w-1 h-full rounded-full" style="background: linear-gradient(to bottom, var(--accent-soft), var(--accent-mid), transparent);"></div>
      <div id="timeline-container" class="space-y-8 md:space-y-12"></div>
    </main>

    <!-- VIEW 2: GALLERY -->
    <main id="gallery-view" class="hidden">
      <div id="gallery-container" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6"></div>
    </main>

    <footer class="text-center mt-16 pb-28 sm:pb-16 text-slate-500 text-sm font-medium">
      <p class="theme-script text-2xl theme-accent-text mb-1">Forever & Always</p>
      <p><span id="footer-account-name">Long & Nhung</span> • Firebase Auth UID + Storage + Cache-Buster</p>
    </footer>
  </div>

  <!-- MODAL: Quản lý Account -->
  <div id="account-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/40 backdrop-blur-sm">
    <div class="glass-card bg-white/95 rounded-3xl w-full max-w-lg p-6 sm:p-7 shadow-2xl border border-white relative max-h-[90vh] overflow-y-auto">
      <button onclick="closeAccountModal()" class="absolute top-5 right-5 w-9 h-9 rounded-full theme-soft-badge border flex items-center justify-center transition">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>

      <h3 class="theme-script text-3xl font-bold theme-accent-text mb-1 flex items-center gap-2">
        <i class="fa-solid fa-users-gear text-xl"></i>
        <span>Quản Lý Account & Mật Khẩu</span>
      </h3>
      <p class="text-xs text-slate-500 mb-5">Mỗi account có mật khẩu riêng và kho kỷ niệm, ngày yêu, giao diện tách biệt.</p>

      <div class="mb-5">
        <div class="flex items-center justify-between mb-2">
          <label class="text-xs font-bold uppercase tracking-wider text-slate-500">Danh sách account</label>
          <button type="button" onclick="openCreateAccountModal(true)" class="text-xs font-bold theme-soft-badge border px-3 py-1 rounded-full transition">
            <i class="fa-solid fa-plus mr-1"></i>Tạo account mới
          </button>
        </div>
        <div id="account-list-container" class="space-y-2"></div>
      </div>

      <div class="p-4 rounded-2xl bg-slate-50/90 border border-slate-200/80 space-y-3">
        <div class="text-sm font-bold text-slate-700">
          Account hiện tại: <span id="modal-current-account-name" class="theme-accent-text">Long & Nhung</span>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-600 mb-1">Tên hiển thị của account</label>
          <div class="flex gap-2">
            <input type="text" id="rename-account-input" placeholder="VD: Long & Nhung" class="flex-1 px-3.5 py-2 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-sky-400 bg-white text-sm">
            <button type="button" onclick="saveAccountName()" class="px-4 py-2 rounded-xl text-xs font-semibold theme-soft-badge border transition shrink-0">Lưu tên</button>
          </div>
        </div>

        <div class="pt-2 border-t border-slate-200/70">
          <label class="block text-xs font-semibold text-slate-600 mb-1.5">Đổi mật khẩu cho account này</label>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 mb-2.5">
            <input type="password" id="old-pass-input" placeholder="Mật khẩu hiện tại" class="w-full px-3.5 py-2 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-sky-400 bg-white text-sm">
            <input type="password" id="new-pass-input" placeholder="Mật khẩu mới" class="w-full px-3.5 py-2 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-sky-400 bg-white text-sm">
          </div>
          <button type="button" onclick="saveNewPassword()" class="w-full py-2 rounded-xl text-xs font-semibold theme-btn-primary shadow transition">
            Cập nhật mật khẩu account
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL: Tạo Account Mới -->
  <div id="create-account-modal" class="fixed inset-0 z-[60] hidden items-center justify-center p-4 bg-slate-900/45 backdrop-blur-sm">
    <div class="glass-card bg-white/95 rounded-3xl w-full max-w-md p-6 sm:p-7 shadow-2xl border border-white relative">
      <button onclick="closeCreateAccountModal()" class="absolute top-5 right-5 w-9 h-9 rounded-full theme-soft-badge border flex items-center justify-center transition">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>

      <h3 class="theme-script text-3xl font-bold theme-accent-text mb-1">Tạo Account Mới</h3>
      <p class="text-xs text-slate-500 mb-4">Chỉ cần mật khẩu riêng là có thể đăng nhập và lưu dữ liệu độc lập.</p>

      <form onsubmit="createNewAccount(event)" class="space-y-3.5">
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Tên account / tên cặp đôi</label>
          <input type="text" id="new-acc-name" required placeholder="VD: Kỷ Niệm Gia Đình" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-sky-400 bg-white text-sm">
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Mật khẩu riêng cho account này</label>
          <input type="password" id="new-acc-password" required placeholder="Nhập mật khẩu riêng" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-sky-400 bg-white text-sm">
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Xác nhận mật khẩu</label>
          <input type="password" id="new-acc-password-confirm" required placeholder="Nhập lại mật khẩu" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-sky-400 bg-white text-sm">
        </div>
        <label class="flex items-center gap-2 text-xs text-slate-600 pt-1 cursor-pointer">
          <input type="checkbox" id="new-acc-copy-sample" class="rounded accent-sky-600">
          <span>Khởi tạo kèm 3 kỷ niệm mẫu (nếu bỏ chọn sẽ bắt đầu với kho trống)</span>
        </label>
        <p id="create-acc-error" class="text-xs text-rose-500 font-semibold hidden"></p>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeCreateAccountModal()" class="px-4 py-2 rounded-xl text-xs font-semibold text-slate-600 bg-slate-100 hover:bg-slate-200">Hủy</button>
          <button type="submit" class="px-5 py-2 rounded-xl text-xs font-semibold theme-btn-primary shadow">Tạo & Vào Account</button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: Playlist -->
  <div id="playlist-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/40 backdrop-blur-sm">
    <div class="glass-card bg-white/95 rounded-3xl w-full max-w-lg p-6 sm:p-7 shadow-2xl border border-white relative max-h-[88vh] overflow-y-auto">
      <button onclick="closePlaylistModal()" class="absolute top-5 right-5 w-9 h-9 rounded-full theme-soft-badge border flex items-center justify-center transition">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
      <h3 class="theme-script text-3xl font-bold theme-accent-text mb-2 flex items-center gap-2">
        <i class="fa-solid fa-music text-xl"></i>
        <span>List Nhạc Tình Yêu Có Lời</span>
      </h3>
      <div id="playlist-items" class="space-y-2.5 mb-5"></div>
      <div class="flex items-center justify-between gap-2 pt-3 border-t border-slate-200/70">
        <label for="custom-audio-upload" class="text-xs font-semibold theme-soft-badge border px-3.5 py-2 rounded-xl cursor-pointer transition">
          <i class="fa-solid fa-upload mr-1"></i> Chọn file nhạc MP3 riêng
        </label>
        <button onclick="closePlaylistModal()" class="px-5 py-2 rounded-xl text-xs font-semibold theme-btn-primary shadow transition">Đóng</button>
      </div>
    </div>
  </div>

  <!-- MODAL: Màu & Font -->
  <div id="appearance-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/40 backdrop-blur-sm">
    <div class="glass-card bg-white/95 rounded-3xl w-full max-w-lg p-6 sm:p-7 shadow-2xl border border-white relative max-h-[90vh] overflow-y-auto">
      <button onclick="closeAppearanceModal()" class="absolute top-5 right-5 w-9 h-9 rounded-full theme-soft-badge border flex items-center justify-center transition">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
      <h3 class="theme-script text-3xl font-bold theme-accent-text mb-5 flex items-center gap-2">
        <i class="fa-solid fa-palette text-xl"></i>
        <span>Tùy Chỉnh Màu Sắc & Font Chữ</span>
      </h3>
      <div class="mb-5">
        <label class="block text-sm font-bold text-slate-700 mb-2">Bảng màu có sẵn</label>
        <div id="color-palette-grid" class="grid grid-cols-2 sm:grid-cols-4 gap-2.5"></div>
      </div>
      <div class="mb-6 p-4 rounded-2xl bg-slate-50/90 border border-slate-200/80">
        <div class="flex items-center justify-between gap-2 mb-3">
          <label class="text-sm font-bold text-slate-700 flex items-center gap-1.5">
            <i class="fa-solid fa-sliders theme-accent-mid"></i>
            <span>Pha màu thủ công</span>
          </label>
          <button type="button" onclick="randomizeCustomColor()" class="text-xs font-semibold theme-soft-badge border px-2.5 py-1 rounded-lg transition">
            <i class="fa-solid fa-wand-magic-sparkles mr-1"></i>Pha ngẫu nhiên
          </button>
        </div>
        <div class="grid grid-cols-2 gap-3 mb-3">
          <label class="flex items-center justify-between gap-2 bg-white px-3 py-2 rounded-xl border border-slate-200 cursor-pointer">
            <span class="text-xs font-semibold text-slate-600">Màu chủ đạo</span>
            <input type="color" id="custom-accent-color" value="#0284c7" oninput="applyManualMix()" class="w-8 h-7 rounded cursor-pointer border-0 bg-transparent">
          </label>
          <label class="flex items-center justify-between gap-2 bg-white px-3 py-2 rounded-xl border border-slate-200 cursor-pointer">
            <span class="text-xs font-semibold text-slate-600">Màu nền dịu</span>
            <input type="color" id="custom-bg-color" value="#e0f2fe" oninput="applyManualMix()" class="w-8 h-7 rounded cursor-pointer border-0 bg-transparent">
          </label>
        </div>
        <div class="space-y-2">
          <div class="flex items-center justify-between text-xs text-slate-600 font-semibold">
            <span>Độ đậm nhạt dải nền</span>
            <span id="bg-mix-label">75%</span>
          </div>
          <input type="range" id="custom-bg-strength" min="35" max="95" value="75" oninput="applyManualMix()" class="w-full accent-sky-500 cursor-pointer">
        </div>
      </div>
      <div class="mb-5">
        <label class="block text-sm font-bold text-slate-700 mb-2">Font chữ nội dung</label>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
          <button type="button" data-body-font="'Quicksand', sans-serif" onclick="selectBodyFont(this)" class="body-font-btn px-3 py-2.5 rounded-xl border text-left text-sm bg-white hover:bg-slate-50 transition" style="font-family: 'Quicksand', sans-serif;"><span class="font-semibold block">Quicksand</span><span class="text-xs text-slate-400">Mềm mại, hiện đại</span></button>
          <button type="button" data-body-font="'Be Vietnam Pro', sans-serif" onclick="selectBodyFont(this)" class="body-font-btn px-3 py-2.5 rounded-xl border text-left text-sm bg-white hover:bg-slate-50 transition" style="font-family: 'Be Vietnam Pro', sans-serif;"><span class="font-semibold block">Be Vietnam Pro</span><span class="text-xs text-slate-400">Rõ nét, tinh tế</span></button>
          <button type="button" data-body-font="'Playfair Display', serif" onclick="selectBodyFont(this)" class="body-font-btn px-3 py-2.5 rounded-xl border text-left text-sm bg-white hover:bg-slate-50 transition" style="font-family: 'Playfair Display', serif;"><span class="font-semibold block">Playfair Display</span><span class="text-xs text-slate-400">Cổ điển, thơ mộng</span></button>
        </div>
      </div>
      <div class="mb-6">
        <label class="block text-sm font-bold text-slate-700 mb-2">Font chữ tiêu đề lãng mạn</label>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
          <button type="button" data-heading-font="'Great Vibes', cursive" data-script-font="'Dancing Script', cursive" onclick="selectHeadingFont(this)" class="heading-font-btn px-3 py-2.5 rounded-xl border text-left bg-white hover:bg-slate-50 transition"><span class="block text-xl" style="font-family: 'Great Vibes', cursive;">Long & Nhung</span><span class="text-[11px] text-slate-400">Thư pháp uyển chuyển</span></button>
          <button type="button" data-heading-font="'Dancing Script', cursive" data-script-font="'Dancing Script', cursive" onclick="selectHeadingFont(this)" class="heading-font-btn px-3 py-2.5 rounded-xl border text-left bg-white hover:bg-slate-50 transition"><span class="block text-lg font-bold" style="font-family: 'Dancing Script', cursive;">Long & Nhung</span><span class="text-[11px] text-slate-400">Nét viết tay gần gũi</span></button>
          <button type="button" data-heading-font="'Pacifico', cursive" data-script-font="'Playfair Display', serif" onclick="selectHeadingFont(this)" class="heading-font-btn px-3 py-2.5 rounded-xl border text-left bg-white hover:bg-slate-50 transition"><span class="block text-base" style="font-family: 'Pacifico', cursive;">Long & Nhung</span><span class="text-[11px] text-slate-400">Trẻ trung, ấm áp</span></button>
        </div>
      </div>
      <div class="flex justify-end">
        <button onclick="closeAppearanceModal()" class="px-6 py-2.5 rounded-xl font-semibold theme-btn-primary shadow transition">Xong</button>
      </div>
    </div>
  </div>

  <!-- MODAL: Thêm / Sửa kỷ niệm -->
  <div id="memory-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/40 backdrop-blur-sm">
    <div class="glass-card bg-white/95 rounded-3xl w-full max-w-lg p-6 sm:p-8 shadow-2xl border border-white relative max-h-[90vh] overflow-y-auto">
      <button onclick="closeAddModal()" class="absolute top-5 right-5 w-9 h-9 rounded-full theme-soft-badge border flex items-center justify-center transition">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
      <h2 id="memory-modal-title" class="theme-script text-3xl font-bold theme-accent-text mb-6 flex items-center gap-2">
        <i class="fa-solid fa-heart theme-accent-mid text-xl"></i>
        <span>Lưu Giữ Khoảnh Khắc</span>
      </h2>
      <form id="memory-form" onsubmit="saveMemory(event)" class="space-y-4">
        <input type="hidden" id="editing-memory-id" value="">
        <div>
          <label class="block text-sm font-semibold text-slate-700 mb-1.5">Hình ảnh kỷ niệm</label>
          <label for="image-upload" class="block w-full border-2 border-dashed border-slate-300 rounded-2xl p-4 text-center cursor-pointer hover:bg-white/70 transition relative overflow-hidden">
            <div id="upload-placeholder" class="py-4">
              <i class="fa-solid fa-cloud-arrow-up text-3xl theme-accent-mid mb-2"></i>
              <p class="text-sm font-medium theme-accent-text">Nhấn để chọn ảnh từ máy tính / điện thoại</p>
              <p class="text-xs text-slate-400 mt-1">Tự động nén & tải lên Firebase Storage</p>
            </div>
            <img id="image-preview" class="hidden w-full h-48 object-cover rounded-xl mx-auto" alt="Preview">
          </label>
          <p id="edit-image-hint" class="text-[11px] text-slate-500 mt-1 hidden">Đang giữ ảnh hiện tại — nhấn vào khung ảnh ở trên nếu muốn đổi ảnh mới.</p>
          <p id="compress-status" class="text-xs text-emerald-600 font-medium mt-1.5 hidden"></p>
          <input type="file" id="image-upload" accept="image/*" class="hidden" onchange="handleImageUpload(event)">
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-sm font-semibold text-slate-700 mb-1.5">Tiêu đề mốc thời gian</label>
            <input type="text" id="memory-title" required placeholder="VD: Buổi hẹn hò đầu tiên" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-sky-400 bg-white">
          </div>
          <div>
            <label class="block text-sm font-semibold text-slate-700 mb-1.5">Ngày diễn ra</label>
            <input type="date" id="memory-date" required class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-sky-400 bg-white">
          </div>
        </div>
        <div>
          <label class="block text-sm font-semibold text-slate-700 mb-1.5">Lời nhắn / Câu chuyện</label>
          <textarea id="memory-desc" rows="3" required placeholder="Viết vài dòng cảm xúc..." class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-sky-400 bg-white resize-none"></textarea>
        </div>
        <div class="flex justify-end gap-3 pt-2">
          <button type="button" onclick="closeAddModal()" class="px-5 py-2.5 rounded-xl font-semibold text-slate-600 bg-slate-100 hover:bg-slate-200 transition">Hủy</button>
          <button type="submit" id="save-memory-btn" class="px-6 py-2.5 rounded-xl font-semibold theme-btn-primary shadow-md transition">
            <i class="fa-solid fa-heart mr-1.5"></i> <span id="save-memory-btn-text">Lưu Kỷ Niệm</span>
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: Đổi ngày bắt đầu yêu -->
  <div id="date-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/40 backdrop-blur-sm">
    <div class="glass-card bg-white/95 rounded-3xl w-full max-w-sm p-6 shadow-2xl border border-white text-center">
      <h3 class="theme-script text-3xl font-bold theme-accent-text mb-4">Ngày Bắt Đầu Yêu</h3>
      <input type="date" id="start-date-input" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-sky-400 mb-5 text-center font-semibold text-slate-700">
      <div class="flex justify-center gap-3">
        <button onclick="closeDateModal()" class="px-5 py-2 rounded-xl font-semibold text-slate-600 bg-slate-100 hover:bg-slate-200">Đóng</button>
        <button onclick="saveStartDate()" class="px-5 py-2 rounded-xl font-semibold theme-btn-primary">Cập nhật</button>
      </div>
    </div>
  </div>

  <!-- MODAL: Lightbox -->
  <div id="lightbox" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/85 backdrop-blur-md" onclick="closeLightbox()">
    <button class="absolute top-6 right-6 text-white/80 hover:text-white text-3xl transition">
      <i class="fa-solid fa-xmark"></i>
    </button>
    <div class="max-w-4xl w-full text-center" onclick="event.stopPropagation()">
      <img id="lightbox-img" src="" class="max-h-[75vh] mx-auto rounded-2xl shadow-2xl border-4 border-white/20 object-contain">
      <h3 id="lightbox-title" class="theme-script text-3xl text-white mt-4"></h3>
      <p id="lightbox-date" class="text-white/70 text-sm mt-1"></p>
      <p id="lightbox-desc" class="text-white/90 mt-2 max-w-2xl mx-auto text-sm sm:text-base"></p>
    </div>
  </div>

  <script>
    const defaultMemories = [
      { id: 1, date: '2023-02-14', title: 'Ngày Mình Chính Thức Yêu Nhau', desc: 'Một buổi tối Valentine thật ấm áp. Từ giây phút ấy, thế giới của anh trở nên rực rỡ hơn bao giờ hết.', image: 'https://images.unsplash.com/photo-1518199266791-5375a83190b7?auto=format&fit=crop&w=800&q=80', updatedAt: 1707868800000 },
      { id: 2, date: '2023-06-20', title: 'Chuyến Du Lịch Đầu Tiên', desc: 'Cùng nhau đón bình minh bên bờ biển, lưu lại biết bao tiếng cười và những bức ảnh kỷ niệm thật đẹp của Long và Nhung.', image: 'https://images.unsplash.com/photo-1516589178581-6cd7833ae3b2?auto=format&fit=crop&w=800&q=80', updatedAt: 1718755200000 },
      { id: 3, date: '2024-02-14', title: 'Kỷ Niệm 1 Năm Yêu Thương', desc: '365 ngày bên nhau trôi qua thật nhanh. Cảm ơn em đã luôn dịu dàng, thấu hiểu và đồng hành cùng anh trên mọi chặng đường.', image: 'https://images.unsplash.com/photo-1494774157365-9e04c6720e47?auto=format&fit=crop&w=800&q=80', updatedAt: 1707868800000 }
    ];

    const colorThemes = [
      { id: 'sky-pastel', name: 'Xanh Pastel', swatch: '#7dd3fc', start: '#f0f9ff', mid: '#e0f2fe', end: '#cde9fc', main: '#0284c7', midColor: '#0ea5e9', soft: '#7dd3fc', bgSoft: '#e0f2fe', border: '#bae6fd', btnFrom: '#0ea5e9', btnTo: '#2563eb', hearts: ['rgba(14, 165, 233, 0.45)', 'rgba(56, 189, 248, 0.5)', 'rgba(2, 132, 199, 0.35)', 'rgba(125, 211, 252, 0.6)'] },
      { id: 'rose-pastel', name: 'Hồng Phấn', swatch: '#fda4af', start: '#fff1f2', mid: '#ffe4e6', end: '#fecdd3', main: '#e11d48', midColor: '#f43f5e', soft: '#fda4af', bgSoft: '#ffe4e6', border: '#fecdd3', btnFrom: '#f43f5e', btnTo: '#e11d48', hearts: ['rgba(244, 63, 94, 0.42)', 'rgba(251, 113, 133, 0.48)', 'rgba(225, 29, 72, 0.35)', 'rgba(253, 164, 175, 0.58)'] },
      { id: 'lavender', name: 'Tím Mộng Mơ', swatch: '#c4b5fd', start: '#f5f3ff', mid: '#ede9fe', end: '#ddd6fe', main: '#7c3aed', midColor: '#8b5cf6', soft: '#c4b5fd', bgSoft: '#ede9fe', border: '#ddd6fe', btnFrom: '#8b5cf6', btnTo: '#6d28d9', hearts: ['rgba(139, 92, 246, 0.42)', 'rgba(167, 139, 250, 0.48)', 'rgba(124, 58, 237, 0.35)', 'rgba(196, 181, 253, 0.58)'] },
      { id: 'mint', name: 'Xanh Bạc Hà', swatch: '#6ee7b7', start: '#ecfdf5', mid: '#d1fae5', end: '#a7f3d0', main: '#059669', midColor: '#10b981', soft: '#6ee7b7', bgSoft: '#d1fae5', border: '#a7f3d0', btnFrom: '#10b981', btnTo: '#0d9488', hearts: ['rgba(16, 185, 129, 0.42)', 'rgba(52, 211, 153, 0.48)', 'rgba(5, 150, 105, 0.35)', 'rgba(110, 231, 183, 0.58)'] },
      { id: 'peach', name: 'Cam Đào', swatch: '#fdba74', start: '#fff7ed', mid: '#ffedd5', end: '#fed7aa', main: '#ea580c', midColor: '#f97316', soft: '#fdba74', bgSoft: '#ffedd5', border: '#fed7aa', btnFrom: '#f97316', btnTo: '#ea580c', hearts: ['rgba(249, 115, 22, 0.42)', 'rgba(251, 146, 60, 0.48)', 'rgba(234, 88, 12, 0.35)', 'rgba(253, 186, 116, 0.58)'] },
      { id: 'ivory-gold', name: 'Vàng Kem', swatch: '#fcd34d', start: '#fffbeb', mid: '#fef3c7', end: '#fde68a', main: '#d97706', midColor: '#f59e0b', soft: '#fcd34d', bgSoft: '#fef3c7', border: '#fde68a', btnFrom: '#f59e0b', btnTo: '#d97706', hearts: ['rgba(245, 158, 11, 0.42)', 'rgba(251, 191, 36, 0.48)', 'rgba(217, 119, 6, 0.35)', 'rgba(252, 211, 77, 0.58)'] },
      { id: 'ruby', name: 'Đỏ Ruby', swatch: '#f87171', start: '#fef2f2', mid: '#fee2e2', end: '#fecaca', main: '#dc2626', midColor: '#ef4444', soft: '#f87171', bgSoft: '#fee2e2', border: '#fecaca', btnFrom: '#ef4444', btnTo: '#b91c1c', hearts: ['rgba(239, 68, 68, 0.42)', 'rgba(248, 113, 113, 0.48)', 'rgba(220, 38, 38, 0.35)', 'rgba(252, 165, 165, 0.58)'] },
      { id: 'ocean-deep', name: 'Xanh Dương', swatch: '#60a5fa', start: '#eff6ff', mid: '#dbeafe', end: '#bfdbfe', main: '#1d4ed8', midColor: '#2563eb', soft: '#60a5fa', bgSoft: '#dbeafe', border: '#bfdbfe', btnFrom: '#3b82f6', btnTo: '#1d4ed8', hearts: ['rgba(37, 99, 235, 0.42)', 'rgba(96, 165, 250, 0.48)', 'rgba(29, 78, 216, 0.35)', 'rgba(147, 197, 253, 0.58)'] }
    ];

    const vnLoveVocalTracks = [
      { title: '1. Nắng Ấm Bên Nhau (Vocal & Lyric VN - No Copyright)', subtitle: 'Tình yêu nhẹ nhàng • Có lời', tempo: 68, notes: [261.63, 329.63, 392.00, 440.00, 392.00, 329.63, 293.66, 329.63], lyrics: ['Nắng sớm mai khẽ chạm lên bờ vai em dịu dàng...', 'Từ ngày có em, phố nhỏ cũng hóa thành bản tình ca.', 'Dù tháng năm trôi qua bao mùa mưa nắng đổi dời,', 'Bàn tay anh vẫn giữ chặt tay em đi hết cuộc đời.'] },
      { title: '2. Lời Hứa Dưới Trời Xanh (Ballad Có Lời VN - No Copyright)', subtitle: 'Ngọt ngào sâu lắng • Có lời', tempo: 64, notes: [329.63, 392.00, 493.88, 523.25, 493.88, 440.00, 392.00, 329.63], lyrics: ['Giữa bầu trời xanh ngắt, anh viết tên em vào mây...', 'Từng nụ cười của Nhung làm dịu đi mọi mỏi mệt nơi đây.', 'Chẳng cần lời hoa mỹ, chỉ cần ta luôn cạnh bên,', 'Mỗi ngày trôi qua đều là một bình yên thật êm.'] },
      { title: '3. Mùa Yêu Đầu Tiên (Acoustic Có Lời VN - No Copyright)', subtitle: 'Trong trẻo mộng mơ • Có lời', tempo: 72, notes: [220.00, 261.63, 329.63, 392.00, 329.63, 261.63, 246.94, 293.66], lyrics: ['Nhớ lần đầu ánh mắt vô tình chạm nhau chiều thu...', 'Tim khẽ rung lên từng nhịp ngân nga như lời ru.', 'Long và Nhung, hai mảnh ghép thương nhau từ thuở ban đầu,', 'Nguyện cùng nhau đi qua muôn nẻo yêu thương về sau.'] }
    ];

    const ACCOUNTS_KEY = 'long_nhung_accounts_v1';
    const ACTIVE_ACC_KEY = 'long_nhung_active_account_v1';

    function accountStorageKey(accId, field) {
      return `long_nhung_acc_${accId}_${field}`;
    }

    function createAccountDataBundle(accId, {
      memoriesData = defaultMemories,
      startDate = '2023-02-14',
      themeId = 'sky-pastel',
      customMix = { accent: '#0284c7', bg: '#e0f2fe', strength: 75 },
      bodyFont = "'Quicksand', sans-serif",
      headingFont = "'Great Vibes', cursive",
      scriptFont = "'Dancing Script', cursive"
    } = {}) {
      localStorage.setItem(accountStorageKey(accId, 'memories'), JSON.stringify(memoriesData));
      localStorage.setItem(accountStorageKey(accId, 'start_date'), startDate);
      localStorage.setItem(accountStorageKey(accId, 'theme'), themeId);
      localStorage.setItem(accountStorageKey(accId, 'custom_mix'), JSON.stringify(customMix));
      localStorage.setItem(accountStorageKey(accId, 'body_font'), bodyFont);
      localStorage.setItem(accountStorageKey(accId, 'heading_font'), headingFont);
      localStorage.setItem(accountStorageKey(accId, 'script_font'), scriptFont);
    }

    function initAccountsSystem() {
      let savedAccounts = null;
      try { savedAccounts = JSON.parse(localStorage.getItem(ACCOUNTS_KEY)); } catch { savedAccounts = null; }
      if (!Array.isArray(savedAccounts) || savedAccounts.length === 0) {
        const defaultAccId = 'acc_default_long_nhung';
        savedAccounts = [{ id: defaultAccId, name: 'Long & Nhung', password: '1402' }];
        createAccountDataBundle(defaultAccId, {});
        localStorage.setItem(ACCOUNTS_KEY, JSON.stringify(savedAccounts));
      }
      const activeId = localStorage.getItem(ACTIVE_ACC_KEY) || savedAccounts[0].id;
      const found = savedAccounts.find(a => a.id === activeId) || savedAccounts[0];
      return { accounts: savedAccounts, activeAccount: found };
    }

    const initialState = initAccountsSystem();
    window.accounts = initialState.accounts;
    window.activeAccount = initialState.activeAccount;
    window.memories = [];
    window.startDateStr = '2023-02-14';
    window.currentThemeId = 'sky-pastel';
    window.customMixConfig = { accent: '#0284c7', bg: '#e0f2fe', strength: 75 };
    window.currentBodyFont = "'Quicksand', sans-serif";
    window.currentHeadingFont = "'Great Vibes', cursive";
    window.currentScriptFont = "'Dancing Script', cursive";
    window.activeHeartColors = colorThemes[0].hearts;
    window._pendingEditMemoryBackup = null;

    function escapeHTML(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function getDisplayImageUrl(item) {
      if (!item || !item.image) return '';
      const url = item.image;
      if (url.startsWith('data:')) return url;
      const isFirebaseStorage =
        url.includes('firebasestorage.googleapis.com') ||
        url.includes('firebasestorage.app') ||
        Boolean(item.storagePath);
      if (!isFirebaseStorage || !item.updatedAt) return url;
      const sep = url.includes('?') ? '&' : '?';
      return `${url}${sep}v=${encodeURIComponent(item.updatedAt)}`;
    }

    function loadAccountState(acc) {
      window.activeAccount = acc;
      localStorage.setItem(ACTIVE_ACC_KEY, acc.id);
      window.memories = JSON.parse(localStorage.getItem(accountStorageKey(acc.id, 'memories'))) || [];
      window.startDateStr = localStorage.getItem(accountStorageKey(acc.id, 'start_date')) || '2023-02-14';
      window.currentThemeId = localStorage.getItem(accountStorageKey(acc.id, 'theme')) || 'sky-pastel';
      window.customMixConfig = JSON.parse(localStorage.getItem(accountStorageKey(acc.id, 'custom_mix'))) || { accent: '#0284c7', bg: '#e0f2fe', strength: 75 };
      window.currentBodyFont = localStorage.getItem(accountStorageKey(acc.id, 'body_font')) || "'Quicksand', sans-serif";
      window.currentHeadingFont = localStorage.getItem(accountStorageKey(acc.id, 'heading_font')) || "'Great Vibes', cursive";
      window.currentScriptFont = localStorage.getItem(accountStorageKey(acc.id, 'script_font')) || "'Dancing Script', cursive";
      updateAccountLabels();
      applyTheme(window.currentThemeId, false);
      applyFonts(false);
      updateLoveCounter();
      renderAll();
    }
    window.loadAccountState = loadAccountState;

    function updateAccountLabels() {
      const labelEl = document.getElementById('active-account-label');
      const footerEl = document.getElementById('footer-account-name');
      const lockTitleEl = document.getElementById('lock-screen-title');
      const modalNameEl = document.getElementById('modal-current-account-name');
      const renameInputEl = document.getElementById('rename-account-input');
      const heroTitleEl = document.getElementById('hero-couple-title');

      if (labelEl) labelEl.textContent = window.activeAccount.name;
      if (footerEl) footerEl.textContent = window.activeAccount.name;
      if (lockTitleEl) lockTitleEl.textContent = window.activeAccount.name;
      if (modalNameEl) modalNameEl.textContent = window.activeAccount.name;
      if (renameInputEl) renameInputEl.value = window.activeAccount.name;

      if (heroTitleEl) {
        const parts = window.activeAccount.name.split(/\s*(?:&|\+|❤️|x|vs)\s*/i).map(p => p.trim()).filter(Boolean);
        heroTitleEl.innerHTML = parts.length === 2
          ? `<span>${escapeHTML(parts[0])}</span><span class="theme-accent-mid text-4xl sm:text-5xl md:text-6xl animate-heartbeat drop-shadow-md"><i class="fa-solid fa-heart"></i></span><span>${escapeHTML(parts[1])}</span>`
          : `<span>${escapeHTML(window.activeAccount.name)}</span>`;
      }
    }
    window.updateAccountLabels = updateAccountLabels;

    function hexToRgb(hex) {
      const clean = hex.replace('#', '');
      const full = clean.length === 3 ? clean.split('').map(c => c + c).join('') : clean;
      const num = parseInt(full, 16);
      return { r: (num >> 16) & 255, g: (num >> 8) & 255, b: num & 255 };
    }
    function rgbToHex(r, g, b) {
      const clamp = v => Math.max(0, Math.min(255, Math.round(v)));
      return '#' + [clamp(r), clamp(g), clamp(b)].map(v => v.toString(16).padStart(2, '0')).join('');
    }
    function mixHex(hexA, hexB, ratioA) {
      const a = hexToRgb(hexA), b = hexToRgb(hexB);
      return rgbToHex(a.r * ratioA + b.r * (1 - ratioA), a.g * ratioA + b.g * (1 - ratioA), a.b * ratioA + b.b * (1 - ratioA));
    }

    function applyTheme(themeId, persist = true) {
      const root = document.documentElement;
      if (themeId === 'custom-mix') {
        window.currentThemeId = 'custom-mix';
        if (persist) {
          localStorage.setItem(accountStorageKey(window.activeAccount.id, 'theme'), 'custom-mix');
          localStorage.setItem(accountStorageKey(window.activeAccount.id, 'custom_mix'), JSON.stringify(window.customMixConfig));
        }
        const accent = window.customMixConfig.accent, bgBase = window.customMixConfig.bg, str = window.customMixConfig.strength / 100;
        root.style.setProperty('--bg-grad-start', mixHex('#ffffff', bgBase, 0.35 + str * 0.25));
        root.style.setProperty('--bg-grad-mid', mixHex('#ffffff', bgBase, 0.55 + str * 0.35));
        root.style.setProperty('--bg-grad-end', mixHex(bgBase, accent, 0.14 * str));
        root.style.setProperty('--accent-main', accent);
        root.style.setProperty('--accent-mid', accent);
        root.style.setProperty('--accent-soft', mixHex('#ffffff', accent, 0.45));
        root.style.setProperty('--accent-bg-soft', mixHex('#ffffff', accent, 0.14));
        root.style.setProperty('--accent-border', mixHex('#ffffff', accent, 0.28));
        root.style.setProperty('--btn-from', accent);
        root.style.setProperty('--btn-to', mixHex('#000000', accent, 0.82));
        const rgb = hexToRgb(accent);
        window.activeHeartColors = [`rgba(${rgb.r}, ${rgb.g}, ${rgb.b}, 0.45)`, `rgba(${rgb.r}, ${rgb.g}, ${rgb.b}, 0.32)`, `rgba(${rgb.r}, ${rgb.g}, ${rgb.b}, 0.58)`, `rgba(${rgb.r}, ${rgb.g}, ${rgb.b}, 0.24)`];
      } else {
        const theme = colorThemes.find(t => t.id === themeId) || colorThemes[0];
        window.currentThemeId = theme.id;
        if (persist) localStorage.setItem(accountStorageKey(window.activeAccount.id, 'theme'), window.currentThemeId);
        root.style.setProperty('--bg-grad-start', theme.start); root.style.setProperty('--bg-grad-mid', theme.mid); root.style.setProperty('--bg-grad-end', theme.end);
        root.style.setProperty('--accent-main', theme.main); root.style.setProperty('--accent-mid', theme.midColor); root.style.setProperty('--accent-soft', theme.soft);
        root.style.setProperty('--accent-bg-soft', theme.bgSoft); root.style.setProperty('--accent-border', theme.border);
        root.style.setProperty('--btn-from', theme.btnFrom); root.style.setProperty('--btn-to', theme.btnTo);
        window.customMixConfig.accent = theme.main; window.customMixConfig.bg = theme.mid; window.activeHeartColors = theme.hearts;
      }
      syncMixInputs(); renderColorPalette();
    }
    window.applyTheme = applyTheme;

    function syncMixInputs() {
      const a = document.getElementById('custom-accent-color'), b = document.getElementById('custom-bg-color'), r = document.getElementById('custom-bg-strength'), l = document.getElementById('bg-mix-label');
      if (a) a.value = window.customMixConfig.accent;
      if (b) b.value = window.customMixConfig.bg;
      if (r) r.value = window.customMixConfig.strength;
      if (l) l.textContent = `${window.customMixConfig.strength}%`;
    }

    function applyManualMix() {
      window.customMixConfig = { accent: document.getElementById('custom-accent-color').value, bg: document.getElementById('custom-bg-color').value, strength: Number(document.getElementById('custom-bg-strength').value) };
      document.getElementById('bg-mix-label').textContent = `${window.customMixConfig.strength}%`;
      applyTheme('custom-mix');
    }

    function randomizeCustomColor() {
      const hue = Math.floor(Math.random() * 360);
      const hslToHex = (h, s, l) => { s /= 100; l /= 100; const k = n => (n + h / 30) % 12; const a = s * Math.min(l, 1 - l); const f = n => l - a * Math.max(-1, Math.min(k(n) - 3, 9 - k(n), 1)); return rgbToHex(f(0) * 255, f(8) * 255, f(4) * 255); };
      window.customMixConfig = { accent: hslToHex(hue, 72, 42), bg: hslToHex(hue, 75, 90), strength: 75 };
      applyTheme('custom-mix');
    }

    function applyFonts(persist = true) {
      const root = document.documentElement;
      root.style.setProperty('--font-body', window.currentBodyFont);
      root.style.setProperty('--font-heading', window.currentHeadingFont);
      root.style.setProperty('--font-script', window.currentScriptFont);
      if (persist) {
        localStorage.setItem(accountStorageKey(window.activeAccount.id, 'body_font'), window.currentBodyFont);
        localStorage.setItem(accountStorageKey(window.activeAccount.id, 'heading_font'), window.currentHeadingFont);
        localStorage.setItem(accountStorageKey(window.activeAccount.id, 'script_font'), window.currentScriptFont);
      }
      highlightFontButtons();
    }
    window.applyFonts = applyFonts;

    function renderColorPalette() {
      const grid = document.getElementById('color-palette-grid');
      if (!grid) return;
      grid.innerHTML = colorThemes.map(t => `<button type="button" onclick="applyTheme('${t.id}')" class="flex items-center gap-2 p-2 rounded-xl border ${t.id === window.currentThemeId ? 'ring-2 ring-slate-800 border-slate-800 bg-white' : 'border-slate-200 bg-white/80 hover:bg-white'} transition text-left"><span class="w-5 h-5 rounded-full shrink-0 border border-black/10" style="background:${t.swatch};"></span><span class="text-xs font-semibold text-slate-700 truncate">${t.name}</span></button>`).join('');
    }
    function highlightFontButtons() {
      document.querySelectorAll('.body-font-btn').forEach(btn => { const m = btn.getAttribute('data-body-font') === window.currentBodyFont; btn.classList.toggle('ring-2', m); btn.classList.toggle('ring-slate-800', m); btn.classList.toggle('border-slate-800', m); });
      document.querySelectorAll('.heading-font-btn').forEach(btn => { const m = btn.getAttribute('data-heading-font') === window.currentHeadingFont; btn.classList.toggle('ring-2', m); btn.classList.toggle('ring-slate-800', m); btn.classList.toggle('border-slate-800', m); });
    }
    function selectBodyFont(btn) { window.currentBodyFont = btn.getAttribute('data-body-font'); applyFonts(); }
    function selectHeadingFont(btn) { window.currentHeadingFont = btn.getAttribute('data-heading-font'); window.currentScriptFont = btn.getAttribute('data-script-font'); applyFonts(); }
    function openAppearanceModal() { syncMixInputs(); renderColorPalette(); highlightFontButtons(); const m = document.getElementById('appearance-modal'); m.classList.remove('hidden'); m.classList.add('flex'); }
    function closeAppearanceModal() { const m = document.getElementById('appearance-modal'); m.classList.add('hidden'); m.classList.remove('flex'); }

    function unlockApp(event) {
      event.preventDefault();
      const input = document.getElementById('password-input').value;
      const err = document.getElementById('password-error');
      const matched = window.accounts.find(a => a.password === input);
      if (matched) {
        err.classList.add('hidden');
        document.getElementById('password-input').value = '';
        loadAccountState(matched);
        document.getElementById('lock-screen').classList.add('hidden');
        document.getElementById('main-content').classList.remove('hidden');
        startMusic();
      } else {
        err.classList.remove('hidden');
      }
    }
    window.unlockApp = unlockApp;

    function lockApp() {
      document.getElementById('password-input').value = '';
      document.getElementById('password-error').classList.add('hidden');
      document.getElementById('main-content').classList.add('hidden');
      document.getElementById('lock-screen').classList.remove('hidden');
    }

    function openAccountModal() {
      document.getElementById('old-pass-input').value = '';
      document.getElementById('new-pass-input').value = '';
      document.getElementById('rename-account-input').value = window.activeAccount.name;
      renderAccountList();
      const m = document.getElementById('account-modal'); m.classList.remove('hidden'); m.classList.add('flex');
    }
    function closeAccountModal() { const m = document.getElementById('account-modal'); m.classList.add('hidden'); m.classList.remove('flex'); }

    function renderAccountList() {
      const container = document.getElementById('account-list-container');
      if (!container) return;
      container.innerHTML = window.accounts.map(acc => {
        const isCurrent = acc.id === window.activeAccount.id;
        const count = (JSON.parse(localStorage.getItem(accountStorageKey(acc.id, 'memories'))) || []).length;
        return `<div class="flex items-center justify-between gap-2 p-3 rounded-2xl border ${isCurrent ? 'theme-soft-badge border-current font-semibold' : 'bg-white/80 border-slate-200'}"><div class="min-w-0"><div class="text-sm truncate">${escapeHTML(acc.name)} ${isCurrent ? '<span class="text-[11px] opacity-80">(Đang mở)</span>' : ''}</div><div class="text-[11px] text-slate-500">${count} kỷ niệm • Dữ liệu riêng</div></div>${isCurrent ? '<span class="text-xs px-2.5 py-1 rounded-full bg-white/80 shrink-0">Active</span>' : `<button type="button" onclick="promptSwitchAccount('${acc.id}')" class="text-xs font-semibold theme-btn-primary px-3 py-1.5 rounded-xl shrink-0">Nhập MK để mở</button>`}</div>`;
      }).join('');
    }

    function promptSwitchAccount(targetId) {
      const target = window.accounts.find(a => a.id === targetId);
      if (!target) return;
      const entered = prompt(`Nhập mật khẩu của account "${target.name}":`);
      if (entered === null) return;
      if (entered === target.password) { loadAccountState(target); renderAccountList(); alert(`Đã chuyển sang account "${target.name}"!`); }
      else alert('Mật khẩu không đúng!');
    }

    function saveAccountName() {
      const newName = document.getElementById('rename-account-input').value.trim();
      if (!newName) return alert('Tên account không được để trống!');
      window.activeAccount.name = newName;
      window.accounts = window.accounts.map(a => a.id === window.activeAccount.id ? window.activeAccount : a);
      localStorage.setItem(ACCOUNTS_KEY, JSON.stringify(window.accounts));
      updateAccountLabels(); renderAccountList(); alert('Đã cập nhật tên account!');
    }
    window.saveAccountName = saveAccountName;

    function saveNewPassword() {
      const oldPass = document.getElementById('old-pass-input').value;
      const newPass = document.getElementById('new-pass-input').value.trim();
      if (oldPass !== window.activeAccount.password) return alert('Mật khẩu hiện tại của account không đúng!');
      if (!newPass) return alert('Vui lòng nhập mật khẩu mới!');
      if (window.accounts.some(a => a.id !== window.activeAccount.id && a.password === newPass)) return alert('Mật khẩu này đã được account khác sử dụng!');
      window.activeAccount.password = newPass;
      window.accounts = window.accounts.map(a => a.id === window.activeAccount.id ? window.activeAccount : a);
      localStorage.setItem(ACCOUNTS_KEY, JSON.stringify(window.accounts));
      document.getElementById('old-pass-input').value = ''; document.getElementById('new-pass-input').value = '';
      alert('Đã đổi mật khẩu cho account hiện tại thành công!');
    }
    window.saveNewPassword = saveNewPassword;

    function openCreateAccountModal(fromInsideApp = false) {
      document.getElementById('new-acc-name').value = ''; document.getElementById('new-acc-password').value = ''; document.getElementById('new-acc-password-confirm').value = '';
      document.getElementById('new-acc-copy-sample').checked = !fromInsideApp; document.getElementById('create-acc-error').classList.add('hidden');
      const m = document.getElementById('create-account-modal'); m.classList.remove('hidden'); m.classList.add('flex');
    }
    function closeCreateAccountModal() { const m = document.getElementById('create-account-modal'); m.classList.add('hidden'); m.classList.remove('flex'); }

    function createNewAccount(event) {
      event.preventDefault();
      const nameVal = document.getElementById('new-acc-name').value.trim(), passVal = document.getElementById('new-acc-password').value, confirmVal = document.getElementById('new-acc-password-confirm').value, withSample = document.getElementById('new-acc-copy-sample').checked, errEl = document.getElementById('create-acc-error');
      if (!nameVal || !passVal) { errEl.textContent = 'Vui lòng nhập đầy đủ tên account và mật khẩu.'; return errEl.classList.remove('hidden'); }
      if (passVal !== confirmVal) { errEl.textContent = 'Mật khẩu xác nhận không khớp.'; return errEl.classList.remove('hidden'); }
      if (window.accounts.some(a => a.password === passVal)) { errEl.textContent = 'Mật khẩu này đã thuộc về account khác!'; return errEl.classList.remove('hidden'); }
      const newId = 'acc_' + Date.now();
      const newAcc = { id: newId, name: nameVal, password: passVal };
      window.accounts.push(newAcc);
      localStorage.setItem(ACCOUNTS_KEY, JSON.stringify(window.accounts));
      createAccountDataBundle(newId, { memoriesData: withSample ? defaultMemories : [], startDate: new Date().toISOString().split('T')[0], themeId: 'sky-pastel' });
      closeCreateAccountModal(); closeAccountModal(); loadAccountState(newAcc);
      document.getElementById('lock-screen').classList.add('hidden'); document.getElementById('main-content').classList.remove('hidden');
      startMusic();
    }
    window.createNewAccount = createNewAccount;

    // Nhạc
    let isMusicPlaying = false, currentTrackIndex = 0, customAudioUrl = '', audioCtx = null, synthInterval = null, noteStep = 0, isLyricsCollapsed = false;
    function playVocalMelodyNote(freq, duration = 1.35) {
      if (!audioCtx) return;
      const now = audioCtx.currentTime, osc = audioCtx.createOscillator(), gain = audioCtx.createGain();
      osc.type = 'sine'; osc.frequency.setValueAtTime(freq, now);
      gain.gain.setValueAtTime(0.001, now); gain.gain.exponentialRampToValueAtTime(0.09, now + 0.08); gain.gain.exponentialRampToValueAtTime(0.0008, now + duration);
      osc.connect(gain); gain.connect(audioCtx.destination); osc.start(now); osc.stop(now + duration + 0.05);
    }
    function updateLyricDisplay() {
      const el = document.getElementById('lyric-line'); if (!el) return;
      if (customAudioUrl) { el.textContent = '"Đang phát bản nhạc riêng của bạn..."'; return; }
      const t = vnLoveVocalTracks[currentTrackIndex];
      el.textContent = `"${t.lyrics[Math.floor(noteStep / 2) % t.lyrics.length]}"`;
    }
    function startSynthTrack() {
      if (synthInterval) clearInterval(synthInterval);
      const AC = window.AudioContext || window.webkitAudioContext; if (!AC) return;
      if (!audioCtx) audioCtx = new AC(); if (audioCtx.state === 'suspended') audioCtx.resume();
      const t = vnLoveVocalTracks[currentTrackIndex];
      updateLyricDisplay(); playVocalMelodyNote(t.notes[noteStep % t.notes.length], 1.5); noteStep++;
      synthInterval = setInterval(() => {
        if (!isMusicPlaying || customAudioUrl) return;
        const cur = vnLoveVocalTracks[currentTrackIndex];
        updateLyricDisplay(); playVocalMelodyNote(cur.notes[noteStep % cur.notes.length], 1.5); noteStep++;
      }, Math.round((60 / t.tempo) * 1000));
    }
    function updateMusicUI() {
      const icon = document.getElementById('music-icon'), status = document.getElementById('music-status'), title = document.getElementById('track-title');
      title.textContent = customAudioUrl ? 'Nhạc riêng của bạn (Đã tải lên)' : vnLoveVocalTracks[currentTrackIndex].title;
      icon.classList.toggle('animate-spin-slow', isMusicPlaying);
      status.textContent = isMusicPlaying ? 'Đang phát • List nhạc có lời' : 'Đã tạm dừng • Nhấn đĩa để phát';
      renderPlaylistModal();
    }
    function startMusic() {
      const audio = document.getElementById('bg-music');
      if (customAudioUrl) { audio.src = customAudioUrl; audio.volume = 0.5; audio.play().then(() => { isMusicPlaying = true; updateMusicUI(); }).catch(() => { isMusicPlaying = false; updateMusicUI(); }); }
      else { isMusicPlaying = true; startSynthTrack(); updateMusicUI(); }
    }
    function pauseMusic() { document.getElementById('bg-music').pause(); if (synthInterval) clearInterval(synthInterval); isMusicPlaying = false; updateMusicUI(); }
    function toggleMusic() { isMusicPlaying ? pauseMusic() : startMusic(); }
    function selectTrack(idx) { customAudioUrl = ''; document.getElementById('bg-music').removeAttribute('src'); currentTrackIndex = idx % vnLoveVocalTracks.length; noteStep = 0; isMusicPlaying ? startSynthTrack() : updateLyricDisplay(); updateMusicUI(); }
    function cycleTrack() { selectTrack(currentTrackIndex + 1); }
    function handleCustomAudio(e) { const f = e.target.files[0]; if (!f) return; if (synthInterval) clearInterval(synthInterval); customAudioUrl = URL.createObjectURL(f); startMusic(); }
    function toggleLyricsBox() { isLyricsCollapsed = !isLyricsCollapsed; document.getElementById('lyric-line').classList.toggle('hidden', isLyricsCollapsed); document.getElementById('lyrics-toggle-icon').className = isLyricsCollapsed ? 'fa-solid fa-chevron-up' : 'fa-solid fa-chevron-down'; }
    function renderPlaylistModal() {
      const c = document.getElementById('playlist-items'); if (!c) return;
      c.innerHTML = vnLoveVocalTracks.map((t, i) => `<button type="button" onclick="selectTrack(${i})" class="w-full text-left p-3 rounded-2xl border transition flex items-center justify-between gap-3 ${!customAudioUrl && i === currentTrackIndex ? 'theme-soft-badge border-current font-semibold' : 'bg-white/80 border-slate-200 hover:bg-white'}"><div class="min-w-0"><div class="text-sm truncate">${escapeHTML(t.title)}</div><div class="text-[11px] text-slate-500 truncate">${escapeHTML(t.subtitle)} • ${escapeHTML(t.lyrics[0])}</div></div><i class="fa-solid ${!customAudioUrl && i === currentTrackIndex && isMusicPlaying ? 'fa-volume-high animate-pulse' : 'fa-play'} text-sm shrink-0"></i></button>`).join('');
    }
    function openPlaylistModal() { renderPlaylistModal(); const m = document.getElementById('playlist-modal'); m.classList.remove('hidden'); m.classList.add('flex'); }
    function closePlaylistModal() { const m = document.getElementById('playlist-modal'); m.classList.add('hidden'); m.classList.remove('flex'); }

    // Canvas trái tim
    function initBlueHearts() {
      const canvas = document.getElementById('blue-hearts-canvas'), ctx = canvas.getContext('2d');
      let w = canvas.width = window.innerWidth, h = canvas.height = window.innerHeight;
      window.addEventListener('resize', () => { w = canvas.width = window.innerWidth; h = canvas.height = window.innerHeight; });
      class BlueHeart {
        constructor() { this.reset(true); }
        reset(init = false) { this.x = Math.random() * w; this.y = init ? Math.random() * h : h + 20 + Math.random() * 40; this.size = 8 + Math.random() * 14; this.speedY = 0.6 + Math.random() * 1.1; this.speedX = (Math.random() - 0.5) * 0.6; this.swayAmp = 0.4 + Math.random() * 1.0; this.swayFreq = 0.01 + Math.random() * 0.015; this.angle = (Math.random() - 0.5) * 0.3; this.ci = Math.floor(Math.random() * 4); }
        update() { this.y -= this.speedY; this.x += this.speedX + Math.sin(this.y * this.swayFreq) * this.swayAmp; if (this.y < -30 || this.x < -40 || this.x > w + 40) this.reset(); }
        draw() { ctx.save(); ctx.translate(this.x, this.y); ctx.rotate(this.angle); ctx.fillStyle = window.activeHeartColors[this.ci % window.activeHeartColors.length]; const s = this.size / 2; ctx.beginPath(); ctx.moveTo(0, s * 0.6); ctx.bezierCurveTo(-s * 1.5, -s * 0.6, -s * 0.8, -s * 1.8, 0, -s * 0.7); ctx.bezierCurveTo(s * 0.8, -s * 1.8, s * 1.5, -s * 0.6, 0, s * 0.6); ctx.fill(); ctx.restore(); }
      }
      const hearts = Array.from({ length: window.innerWidth < 768 ? 22 : 38 }, () => new BlueHeart());
      (function loop() { ctx.clearRect(0, 0, w, h); hearts.forEach(h => { h.update(); h.draw(); }); requestAnimationFrame(loop); })();
    }

    // Nén ảnh
    let uploadedImageBase64 = '';
    function compressImage(file, maxWidth = 800, quality = 0.7) {
      return new Promise((resolve, reject) => {
        const r = new FileReader();
        r.onload = ev => {
          const img = new Image();
          img.onload = () => {
            const c = document.createElement('canvas');
            let w = img.width, h = img.height;
            if (w > maxWidth) { h = Math.round((h * maxWidth) / w); w = maxWidth; }
            c.width = w; c.height = h;
            c.getContext('2d').drawImage(img, 0, 0, w, h);
            const dataUrl = c.toDataURL('image/jpeg', quality);
            resolve({ dataUrl, originalSize: (file.size / 1024).toFixed(0), compressedSize: Math.round((dataUrl.length * 3) / 4 / 1024) });
          };
          img.onerror = reject; img.src = ev.target.result;
        };
        r.onerror = reject; r.readAsDataURL(file);
      });
    }

    async function handleImageUpload(e) {
      const file = e.target.files[0]; if (!file) return;
      const status = document.getElementById('compress-status'), btn = document.getElementById('save-memory-btn');
      status.classList.remove('hidden'); status.textContent = 'Đang nén ảnh để tối ưu dung lượng...'; btn.disabled = true;
      try {
        const res = await compressImage(file, 800, 0.7);
        uploadedImageBase64 = res.dataUrl;
        const p = document.getElementById('image-preview'); p.src = uploadedImageBase64; p.classList.remove('hidden');
        document.getElementById('upload-placeholder').classList.add('hidden');
        status.textContent = `Đã nén ảnh thành công: ${res.originalSize} KB → ${res.compressedSize} KB`;
      } catch {
        status.textContent = 'Không thể xử lý ảnh này, vui lòng thử ảnh khác.';
        status.classList.replace('text-emerald-600', 'text-rose-500');
      } finally { btn.disabled = false; }
    }

    function updateLoveCounter() {
      const diff = Math.max(0, new Date() - new Date(window.startDateStr + 'T00:00:00'));
      document.getElementById('days-count').textContent = Math.floor(diff / 86400000);
      document.getElementById('hours-count').textContent = Math.floor((diff / 3600000) % 24).toString().padStart(2, '0');
      document.getElementById('minutes-count').textContent = Math.floor((diff / 60000) % 60).toString().padStart(2, '0');
      document.getElementById('seconds-count').textContent = Math.floor((diff / 1000) % 60).toString().padStart(2, '0');
      const [y, m, d] = window.startDateStr.split('-');
      document.getElementById('start-date-display').textContent = `${d}/${m}/${y}`;
    }
    window.updateLoveCounter = updateLoveCounter;

    function formatDateVN(s) { if (!s) return ''; const [y, m, d] = s.split('-'); return `${d}/${m}/${y}`; }

    function renderAll() {
      const sorted = [...window.memories].sort((a, b) => new Date(a.date) - new Date(b.date));
      const tEl = document.getElementById('timeline-container'), gEl = document.getElementById('gallery-container');
      if (sorted.length === 0) {
        const empty = `<div class="glass-card rounded-3xl p-12 text-center col-span-full"><i class="fa-solid fa-heart text-5xl theme-accent-mid opacity-40 mb-3"></i><p class="theme-accent-text font-semibold text-lg">Chưa có kỷ niệm nào trong account này.</p><p class="text-slate-400 text-sm mt-1">Hãy nhấn nút "Thêm Kỷ Niệm Mới" để bắt đầu nhé!</p></div>`;
        tEl.innerHTML = empty; gEl.innerHTML = empty; return;
      }
      tEl.innerHTML = sorted.map((item, idx) => {
        const isEven = idx % 2 === 0, safeTitle = escapeHTML(item.title), safeDesc = escapeHTML(item.desc), imgSrc = escapeHTML(getDisplayImageUrl(item));
        return `<div class="relative flex flex-col md:flex-row items-center ${isEven ? 'md:flex-row-reverse' : ''} gap-6 md:gap-0"><div class="hidden md:flex absolute left-1/2 transform -translate-x-1/2 w-10 h-10 rounded-full theme-btn-primary items-center justify-center shadow-lg border-4 border-white z-10"><i class="fa-solid fa-heart text-sm"></i></div><div class="hidden md:block md:w-1/2"></div><div class="w-full md:w-1/2 ${isEven ? 'md:pl-12' : 'md:pr-12'}"><div class="glass-card rounded-3xl overflow-hidden transition transform hover:-translate-y-1 hover:shadow-xl group"><div class="relative overflow-hidden cursor-pointer" onclick="openLightbox(${item.id})"><img src="${imgSrc}" alt="${safeTitle}" class="w-full h-60 object-cover transition duration-500 group-hover:scale-105"><div class="absolute top-3 left-3 bg-white/95 backdrop-blur-sm theme-accent-text text-xs font-bold px-3 py-1.5 rounded-full shadow-sm"><i class="fa-regular fa-calendar mr-1"></i>${formatDateVN(item.date)}</div><div class="absolute top-3 right-3 flex items-center gap-1.5 opacity-0 group-hover:opacity-100 transition"><button onclick="event.stopPropagation(); openEditModal(${item.id})" class="w-8 h-8 rounded-full bg-white/95 hover:bg-sky-500 hover:text-white theme-accent-text flex items-center justify-center transition shadow-sm" title="Sửa kỷ niệm"><i class="fa-solid fa-pen text-xs"></i></button><button onclick="event.stopPropagation(); deleteMemory(${item.id})" class="w-8 h-8 rounded-full bg-white/95 hover:bg-rose-500 hover:text-white text-rose-500 flex items-center justify-center transition shadow-sm" title="Xóa kỷ niệm"><i class="fa-solid fa-trash text-xs"></i></button></div></div><div class="p-5 sm:p-6"><h3 class="theme-script text-2xl sm:text-3xl font-bold theme-accent-text mb-2">${safeTitle}</h3><p class="text-slate-600 text-sm sm:text-base leading-relaxed">${safeDesc}</p></div></div></div></div>`;
      }).join('');
      gEl.innerHTML = sorted.map(item => {
        const safeTitle = escapeHTML(item.title), imgSrc = escapeHTML(getDisplayImageUrl(item));
        return `<div class="glass-card rounded-2xl overflow-hidden group cursor-pointer transition hover:-translate-y-1 hover:shadow-xl" onclick="openLightbox(${item.id})"><div class="relative aspect-square overflow-hidden"><img src="${imgSrc}" alt="${safeTitle}" class="w-full h-full object-cover transition duration-500 group-hover:scale-110"><div class="absolute inset-0 bg-gradient-to-t from-slate-900/75 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition duration-300 flex flex-col justify-end p-4"><p class="text-white/80 text-xs font-semibold">${formatDateVN(item.date)}</p><h3 class="theme-script text-2xl text-white font-bold">${safeTitle}</h3></div><div class="absolute top-3 right-3 flex items-center gap-1.5 opacity-0 group-hover:opacity-100 transition"><button onclick="event.stopPropagation(); openEditModal(${item.id})" class="w-8 h-8 rounded-full bg-white/95 hover:bg-sky-500 hover:text-white theme-accent-text flex items-center justify-center transition shadow-sm" title="Sửa kỷ niệm"><i class="fa-solid fa-pen text-xs"></i></button><button onclick="event.stopPropagation(); deleteMemory(${item.id})" class="w-8 h-8 rounded-full bg-white/95 hover:bg-rose-500 hover:text-white text-rose-500 flex items-center justify-center transition shadow-sm" title="Xóa ảnh"><i class="fa-solid fa-trash text-xs"></i></button></div></div></div>`;
      }).join('');
    }
    window.renderAll = renderAll;

    function switchView(view) {
      const tV = document.getElementById('timeline-view'), gV = document.getElementById('gallery-view'), tB = document.getElementById('tab-timeline'), gB = document.getElementById('tab-gallery');
      if (view === 'timeline') { tV.classList.remove('hidden'); gV.classList.add('hidden'); tB.className = 'px-6 py-2 rounded-full font-semibold text-sm transition theme-btn-primary shadow-md'; gB.className = 'px-6 py-2 rounded-full font-semibold text-sm transition theme-accent-text hover:bg-white/60'; }
      else { tV.classList.add('hidden'); gV.classList.remove('hidden'); gB.className = 'px-6 py-2 rounded-full font-semibold text-sm transition theme-btn-primary shadow-md'; tB.className = 'px-6 py-2 rounded-full font-semibold text-sm transition theme-accent-text hover:bg-white/60'; }
    }

    function saveMemory(event) {
      event.preventDefault();
      const editingIdStr = document.getElementById('editing-memory-id').value, isEditing = Boolean(editingIdStr);
      if (!uploadedImageBase64) return alert('Bạn hãy chọn một bức ảnh kỷ niệm nhé!');
      const titleVal = document.getElementById('memory-title').value.trim(), dateVal = document.getElementById('memory-date').value, descVal = document.getElementById('memory-desc').value.trim();
      const memKey = accountStorageKey(window.activeAccount.id, 'memories');
      const nowTs = Date.now();

      if (isEditing) {
        const targetId = Number(editingIdStr), idx = window.memories.findIndex(m => m.id === targetId);
        if (idx === -1) return;
        const backup = { ...window.memories[idx] };
        window.memories[idx] = { ...window.memories[idx], title: titleVal, date: dateVal, desc: descVal, image: uploadedImageBase64, updatedAt: nowTs };
        try { localStorage.setItem(memKey, JSON.stringify(window.memories)); renderAll(); closeAddModal(); }
        catch { window.memories[idx] = backup; alert('Bộ nhớ trình duyệt đã đầy!'); }
      } else {
        const newMemory = { id: nowTs, title: titleVal, date: dateVal, desc: descVal, image: uploadedImageBase64, storagePath: '', updatedAt: nowTs };
        window.memories.push(newMemory);
        try { localStorage.setItem(memKey, JSON.stringify(window.memories)); renderAll(); closeAddModal(); }
        catch { window.memories.pop(); alert('Bộ nhớ trình duyệt đã đầy!'); }
      }
    }
    window.saveMemory = saveMemory;

    function deleteMemory(id) {
      if (confirm('Bạn có chắc chắn muốn xóa kỷ niệm này không?')) {
        window.memories = window.memories.filter(m => m.id !== id);
        localStorage.setItem(accountStorageKey(window.activeAccount.id, 'memories'), JSON.stringify(window.memories));
        renderAll();
      }
    }
    window.deleteMemory = deleteMemory;

    function openAddModal() {
      window._pendingEditMemoryBackup = null;
      document.getElementById('memory-form').reset(); document.getElementById('editing-memory-id').value = '';
      document.querySelector('#memory-modal-title span').textContent = 'Lưu Giữ Khoảnh Khắc';
      document.getElementById('save-memory-btn-text').textContent = 'Lưu Kỷ Niệm';
      document.getElementById('edit-image-hint').classList.add('hidden');
      uploadedImageBase64 = '';
      document.getElementById('image-preview').classList.add('hidden'); document.getElementById('upload-placeholder').classList.remove('hidden'); document.getElementById('compress-status').classList.add('hidden');
      document.getElementById('memory-date').value = new Date().toISOString().split('T')[0];
      const m = document.getElementById('memory-modal'); m.classList.remove('hidden'); m.classList.add('flex');
    }

    function openEditModal(id) {
      const item = window.memories.find(m => m.id === id); if (!item) return;
      window._pendingEditMemoryBackup = { id: item.id, image: item.image, storagePath: item.storagePath || '' };
      document.getElementById('memory-form').reset(); document.getElementById('editing-memory-id').value = String(item.id);
      document.querySelector('#memory-modal-title span').textContent = 'Chỉnh Sửa Kỷ Niệm';
      document.getElementById('save-memory-btn-text').textContent = 'Cập Nhật Kỷ Niệm';
      document.getElementById('memory-title').value = item.title; document.getElementById('memory-date').value = item.date; document.getElementById('memory-desc').value = item.desc;
      uploadedImageBase64 = item.image;
      const p = document.getElementById('image-preview'); p.src = getDisplayImageUrl(item); p.classList.remove('hidden');
      document.getElementById('upload-placeholder').classList.add('hidden'); document.getElementById('edit-image-hint').classList.remove('hidden'); document.getElementById('compress-status').classList.add('hidden');
      const m = document.getElementById('memory-modal'); m.classList.remove('hidden'); m.classList.add('flex');
    }

    function closeAddModal() { const m = document.getElementById('memory-modal'); m.classList.add('hidden'); m.classList.remove('flex'); }
    function openDateModal() { document.getElementById('start-date-input').value = window.startDateStr; const m = document.getElementById('date-modal'); m.classList.remove('hidden'); m.classList.add('flex'); }
    function closeDateModal() { const m = document.getElementById('date-modal'); m.classList.add('hidden'); m.classList.remove('flex'); }
    function saveStartDate() { const d = document.getElementById('start-date-input').value; if (d) { window.startDateStr = d; localStorage.setItem(accountStorageKey(window.activeAccount.id, 'start_date'), window.startDateStr); updateLoveCounter(); } closeDateModal(); }
    window.saveStartDate = saveStartDate;

    function openLightbox(id) {
      const item = window.memories.find(m => m.id === id); if (!item) return;
      document.getElementById('lightbox-img').src = getDisplayImageUrl(item);
      document.getElementById('lightbox-title').textContent = item.title;
      document.getElementById('lightbox-date').textContent = formatDateVN(item.date);
      document.getElementById('lightbox-desc').textContent = item.desc;
      const lb = document.getElementById('lightbox'); lb.classList.remove('hidden'); lb.classList.add('flex');
    }
    function closeLightbox() { const lb = document.getElementById('lightbox'); lb.classList.add('hidden'); lb.classList.remove('flex'); }

    loadAccountState(window.activeAccount);
    updateMusicUI();
    initBlueHearts();
    setInterval(updateLoveCounter, 1000);
  </script>

  <!-- FIREBASE AUTH UID + FIRESTORE + STORAGE (XOÁ/GHI ĐÈ + CACHE-BUSTER) -->
  <script type="module">
    import { initializeApp } from 'https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js';
    import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword, updatePassword, onAuthStateChanged } from 'https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js';
    import { getFirestore, doc, getDoc, setDoc, collection, getDocs, deleteDoc, onSnapshot } from 'https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js';
    import { getStorage, ref, uploadBytes, getDownloadURL, deleteObject } from 'https://www.gstatic.com/firebasejs/10.12.2/firebase-storage.js';

    const firebaseConfig = {
      apiKey: 'YOUR_API_KEY',
      authDomain: 'YOUR_PROJECT.firebaseapp.com',
      projectId: 'YOUR_PROJECT_ID',
      storageBucket: 'YOUR_PROJECT.appspot.com',
      messagingSenderId: 'YOUR_SENDER_ID',
      appId: 'YOUR_APP_ID'
    };

    const badgeEl = document.getElementById('cloud-sync-badge');
    const badgeTextEl = document.getElementById('cloud-sync-text');
    const AUTH_INDEX_KEY = 'long_nhung_auth_index_v1';

    function setSyncStatus(text, tone = 'neutral') {
      if (!badgeEl || !badgeTextEl) return;
      badgeTextEl.textContent = text;
      badgeEl.className = 'inline-flex items-center gap-1.5 text-[11px] px-3 py-1.5 rounded-full border border-white shadow-sm font-semibold ' + (tone === 'ok' ? 'bg-emerald-50/90 text-emerald-700' : tone === 'busy' ? 'bg-sky-50/90 text-sky-700' : tone === 'warn' ? 'bg-amber-50/90 text-amber-700' : 'bg-white/80 text-slate-500');
    }

    if (!firebaseConfig.apiKey || firebaseConfig.apiKey.startsWith('YOUR_')) {
      setSyncStatus('Cloud: Chờ điền firebaseConfig', 'warn');
    } else {
      const app = initializeApp(firebaseConfig);
      const auth = getAuth(app);
      const db = getFirestore(app);
      const storage = getStorage(app);

      let unsubscribeUser = null;
      let isApplyingRemote = false;

      const getAuthIndex = () => { try { return JSON.parse(localStorage.getItem(AUTH_INDEX_KEY)) || []; } catch { return []; } };
      const saveAuthIndex = list => localStorage.setItem(AUTH_INDEX_KEY, JSON.stringify(list));
      const buildInternalEmail = accId => `${accId.toLowerCase().replace(/[^a-z0-9_]/g, '')}@love-sync.local`;

      function dataUrlToBlob(dataUrl) {
        const [header, base64] = dataUrl.split(',');
        const mime = (header.match(/data:(.*?);base64/) || [])[1] || 'image/jpeg';
        const bin = atob(base64), bytes = new Uint8Array(bin.length);
        for (let i = 0; i < bin.length; i++) bytes[i] = bin.charCodeAt(i);
        return new Blob([bytes], { type: mime });
      }

      async function deleteStoragePathSafely(storagePath) {
        if (!storagePath) return;
        try { await deleteObject(ref(storage, storagePath)); }
        catch (err) { if (err?.code !== 'storage/object-not-found') console.warn('Storage delete warning:', err); }
      }

      async function uploadMemoryImageIfNeeded(uid, memory, prevBackup = null) {
        const defaultPath = `users/${uid}/memories/${memory.id}.jpg`;
        const prevPath = prevBackup?.storagePath || '';
        const nowTs = Date.now();

        if (memory?.image && memory.image.startsWith('data:')) {
          const blob = dataUrlToBlob(memory.image);
          await uploadBytes(ref(storage, defaultPath), blob, { contentType: blob.type || 'image/jpeg' });
          const downloadUrl = await getDownloadURL(ref(storage, defaultPath));
          if (prevPath && prevPath !== defaultPath) await deleteStoragePathSafely(prevPath);
          return { ...memory, image: downloadUrl, storagePath: defaultPath, updatedAt: nowTs };
        }

        const isSameStorageUrl = Boolean(prevBackup?.image) && memory?.image === prevBackup.image && prevPath.startsWith(`users/${uid}/memories/`);
        if (prevPath && !isSameStorageUrl) {
          await deleteStoragePathSafely(prevPath);
          return { ...memory, storagePath: '', updatedAt: nowTs };
        }

        return { ...memory, updatedAt: memory.updatedAt || nowTs };
      }

      async function pullUserCloudData(uid, accMeta) {
        const snap = await getDoc(doc(db, 'users', uid));
        const memSnap = await getDocs(collection(db, 'users', uid, 'memories'));
        const cloudMems = [];
        memSnap.forEach(d => {
          const data = d.data();
          cloudMems.push({ ...data, updatedAt: data.updatedAt || Date.now() });
        });

        const p = snap.exists() ? snap.data() : {};
        const acc = { id: uid, name: p.name || accMeta?.name || 'Account', password: accMeta?.password || '' };

        localStorage.setItem(`long_nhung_acc_${uid}_memories`, JSON.stringify(cloudMems));
        localStorage.setItem(`long_nhung_acc_${uid}_start_date`, p.startDate || '2023-02-14');
        localStorage.setItem(`long_nhung_acc_${uid}_theme`, p.themeId || 'sky-pastel');
        localStorage.setItem(`long_nhung_acc_${uid}_custom_mix`, JSON.stringify(p.customMix || { accent: '#0284c7', bg: '#e0f2fe', strength: 75 }));
        localStorage.setItem(`long_nhung_acc_${uid}_body_font`, p.bodyFont || "'Quicksand', sans-serif");
        localStorage.setItem(`long_nhung_acc_${uid}_heading_font`, p.headingFont || "'Great Vibes', cursive");
        localStorage.setItem(`long_nhung_acc_${uid}_script_font`, p.scriptFont || "'Dancing Script', cursive");

        window.accounts = [acc];
        localStorage.setItem('long_nhung_accounts_v1', JSON.stringify(window.accounts));
        window.loadAccountState?.(acc);
      }

      async function syncUserToCloud(editingId = 0, prevBackup = null) {
        const user = auth.currentUser;
        if (!user || isApplyingRemote || !window.activeAccount) return;
        setSyncStatus('Cloud: Đang đồng bộ Storage...', 'busy');
        try {
          const uid = user.uid;
          await setDoc(doc(db, 'users', uid), {
            uid, name: window.activeAccount.name, startDate: window.startDateStr, themeId: window.currentThemeId,
            customMix: window.customMixConfig, bodyFont: window.currentBodyFont, headingFont: window.currentHeadingFont, scriptFont: window.currentScriptFont,
            updatedAt: Date.now()
          }, { merge: true });

          const memColRef = collection(db, 'users', uid, 'memories');
          const updated = [];
          for (const m of (window.memories || [])) {
            const up = await uploadMemoryImageIfNeeded(uid, m, editingId && m.id === editingId ? prevBackup : null);
            updated.push(up);
            await setDoc(doc(memColRef, String(m.id)), { ...up, image: up.image, storagePath: up.storagePath || '', updatedAt: up.updatedAt || Date.now() });
          }

          window.memories = updated;
          localStorage.setItem(`long_nhung_acc_${uid}_memories`, JSON.stringify(updated));
          window.renderAll?.();
          setSyncStatus('Cloud: Đã đồng bộ (Storage)', 'ok');
        } catch { setSyncStatus('Cloud: Lỗi Storage / Rules', 'warn'); }
      }

      function subscribeUserRealtime(uid) {
        if (unsubscribeUser) unsubscribeUser();
        const unsubProfile = onSnapshot(doc(db, 'users', uid), snap => {
          if (!snap.exists() || !auth.currentUser || auth.currentUser.uid !== uid) return;
          const p = snap.data();
          isApplyingRemote = true;
          try {
            if (p.name && window.activeAccount) window.activeAccount.name = p.name;
            if (p.startDate) window.startDateStr = p.startDate;
            if (p.themeId) window.currentThemeId = p.themeId;
            if (p.customMix) window.customMixConfig = p.customMix;
            if (p.bodyFont) window.currentBodyFont = p.bodyFont;
            if (p.headingFont) window.currentHeadingFont = p.headingFont;
            if (p.scriptFont) window.currentScriptFont = p.scriptFont;
            window.updateAccountLabels?.(); window.applyTheme?.(window.currentThemeId, false); window.applyFonts?.(false); window.updateLoveCounter?.();
            setSyncStatus('Cloud: Đã đồng bộ (Storage)', 'ok');
          } finally { isApplyingRemote = false; }
        });

        const unsubMems = onSnapshot(collection(db, 'users', uid, 'memories'), qSnap => {
          if (!auth.currentUser || auth.currentUser.uid !== uid) return;
          isApplyingRemote = true;
          try {
            const list = [];
            qSnap.forEach(d => { const data = d.data(); list.push({ ...data, updatedAt: data.updatedAt || Date.now() }); });
            window.memories = list;
            localStorage.setItem(`long_nhung_acc_${uid}_memories`, JSON.stringify(list));
            window.renderAll?.();
            setSyncStatus('Cloud: Đã đồng bộ (Storage)', 'ok');
          } finally { isApplyingRemote = false; }
        });

        unsubscribeUser = () => { unsubProfile(); unsubMems(); };
      }

      const origUnlock = window.unlockApp;
      window.unlockApp = async function (event) {
        event.preventDefault();
        const passInput = document.getElementById('password-input'), errEl = document.getElementById('password-error'), password = passInput.value;
        const matched = getAuthIndex().find(i => i.password === password);
        if (matched) {
          try {
            setSyncStatus('Cloud: Đang xác thực...', 'busy');
            const cred = await signInWithEmailAndPassword(auth, matched.email, password);
            await pullUserCloudData(cred.user.uid, { ...matched, id: cred.user.uid });
            subscribeUserRealtime(cred.user.uid);
            errEl.classList.add('hidden'); passInput.value = '';
            document.getElementById('lock-screen').classList.add('hidden'); document.getElementById('main-content').classList.remove('hidden');
            return;
          } catch {}
        }
        origUnlock(event);
        if (auth.currentUser) { subscribeUserRealtime(auth.currentUser.uid); await syncUserToCloud(); }
      };

      const origCreate = window.createNewAccount;
      window.createNewAccount = async function (event) {
        event.preventDefault();
        const nameVal = document.getElementById('new-acc-name').value.trim(), passVal = document.getElementById('new-acc-password').value, confirmVal = document.getElementById('new-acc-password-confirm').value, errEl = document.getElementById('create-acc-error');
        if (!nameVal || !passVal || passVal !== confirmVal) { origCreate(event); return; }
        try {
          setSyncStatus('Cloud: Đang tạo Auth UID...', 'busy');
          const email = buildInternalEmail(`acc_${Date.now()}_${Math.floor(Math.random() * 1000)}`);
          const cred = await createUserWithEmailAndPassword(auth, email, passVal);
          const uid = cred.user.uid;
          const idx = getAuthIndex().filter(i => i.uid !== uid); idx.push({ uid, email, name: nameVal, password: passVal }); saveAuthIndex(idx);
          const newAcc = { id: uid, name: nameVal, password: passVal };
          window.accounts = [newAcc]; localStorage.setItem('long_nhung_accounts_v1', JSON.stringify(window.accounts));
          window.loadAccountState?.(newAcc);
          await syncUserToCloud(); subscribeUserRealtime(uid);
          document.getElementById('create-account-modal')?.classList.add('hidden'); document.getElementById('account-modal')?.classList.add('hidden');
          document.getElementById('lock-screen')?.classList.add('hidden'); document.getElementById('main-content')?.classList.remove('hidden');
        } catch (e) { errEl.textContent = e?.message || 'Không tạo được Firebase Auth account.'; errEl.classList.remove('hidden'); }
      };

      const origSavePass = window.saveNewPassword;
      window.saveNewPassword = async function () {
        const newPass = document.getElementById('new-pass-input').value.trim();
        origSavePass();
        if (auth.currentUser && newPass) {
          try { await updatePassword(auth.currentUser, newPass); saveAuthIndex(getAuthIndex().map(i => i.uid === auth.currentUser.uid ? { ...i, password: newPass } : i)); setSyncStatus('Cloud: Đã cập nhật MK Auth', 'ok'); }
          catch { setSyncStatus('Cloud: Cần đăng nhập lại để đổi MK', 'warn'); }
        }
      };

      const origSaveName = window.saveAccountName;
      window.saveAccountName = async function () {
        origSaveName();
        if (auth.currentUser) { saveAuthIndex(getAuthIndex().map(i => i.uid === auth.currentUser.uid ? { ...i, name: window.activeAccount.name } : i)); await syncUserToCloud(); }
      };

      const origSaveMem = window.saveMemory;
      window.saveMemory = async function (event) {
        const editingId = Number(document.getElementById('editing-memory-id')?.value || 0);
        const prevBackup = editingId && window._pendingEditMemoryBackup?.id === editingId ? { ...window._pendingEditMemoryBackup } : null;
        origSaveMem(event);
        await syncUserToCloud(editingId, prevBackup);
        window._pendingEditMemoryBackup = null;
      };

      const origDeleteMem = window.deleteMemory;
      window.deleteMemory = async function (id) {
        const target = (window.memories || []).find(m => m.id === id);
        const prevLen = window.memories?.length ?? 0;
        origDeleteMem(id);
        if (auth.currentUser && (window.memories?.length ?? 0) < prevLen) {
          const uid = auth.currentUser.uid;
          await deleteDoc(doc(db, 'users', uid, 'memories', String(id)));
          await deleteStoragePathSafely(target?.storagePath || `users/${uid}/memories/${id}.jpg`);
          await syncUserToCloud();
        }
      };

      const origSaveDate = window.saveStartDate;
      window.saveStartDate = async function () { origSaveDate(); await syncUserToCloud(); };

      onAuthStateChanged(auth, user => {
        if (user) { subscribeUserRealtime(user.uid); setSyncStatus('Cloud: Sẵn sàng (Storage)', 'ok'); }
        else setSyncStatus('Cloud: Chờ đăng nhập Auth', 'neutral');
      });
    }
  </script>
</body>
</html>