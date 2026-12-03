<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Garage Ô Tô Long An | Sửa Chữa &amp; Bảo Dưỡng Ô Tô Uy Tín Đà Nẵng - garalongan.com</title>
    <meta name="description" content="Garage Ô Tô Long An - 41 Thanh Tịnh, Hòa Khánh, Đà Nẵng. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ - hộp số, gầm - lái - phanh, điện - điện lạnh ô tô và cứu hộ 24/7. Hotline: 0905.507.597.">

    <!-- Ảnh thumbnail (Open Graph & Twitter Card) dùng Logo Garage Ô Tô Long An khi chia sẻ link -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="Garage Ô Tô Long An - garalongan.com">
    <meta property="og:title" content="Garage Ô Tô Long An | Bảo Dưỡng &amp; Sửa Chữa Ô Tô Chuyên Nghiệp Đà Nẵng">
    <meta property="og:description" content="Địa chỉ: 41 Thanh Tịnh, Hòa Khánh, Đà Nẵng. Hotline/Zalo: 0905.507.597. Bảo dưỡng định kỳ, sửa chữa máy - gầm - điện - điện lạnh, cứu hộ ô tô 24/7.">
    <meta property="og:url" content="https://garalongan.com">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1F6GQ50HE5ysmoFEbt6pcBwFbp8LuZTuV&sz=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1F6GQ50HE5ysmoFEbt6pcBwFbp8LuZTuV&sz=w1000">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1F6GQ50HE5ysmoFEbt6pcBwFbp8LuZTuV&sz=w256">

    <!-- Font Inter & Font Awesome Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            navy: '#0F2540',
                            navyDark: '#09182B',
                            red: '#C81E25',
                            redHover: '#A6161C',
                            light: '#F5F7FA',
                            border: '#E2E8F0',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Thiết lập chống tràn viền ngang và căn chuẩn giữa màn hình */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html {
            scroll-behavior: smooth;
            overflow-x: hidden;
            max-width: 100%;
        }
        body {
            font-family: 'Inter', sans-serif;
            color: #1E293B;
            background-color: #FFFFFF;
            margin: 0;
            padding: 0;
            overflow-x: hidden;
            max-width: 100%;
            -webkit-font-smoothing: antialiased;
        }

        /* Khung chuẩn Flatsome: 95% chiều ngang màn hình trên máy tính, 100% có lề gọn trên điện thoại */
        .fl-container {
            width: 100%;
            padding-left: 12px;
            padding-right: 12px;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 1024px) {
            .fl-container {
                width: 95%;
                max-width: 95%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Banner tự trượt: Điện thoại tỷ lệ 300x250 px, Máy tính tỷ lệ 1920x1000 px, 2 slide bằng nhau tuyệt đối */
        .hero-slider-box {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
            background-color: #0F2540;
        }
        @media (min-width: 768px) {
            .hero-slider-box {
                aspect-ratio: 1920 / 1000;
            }
        }
        .hero-slide {
            position: absolute;
            inset: 0;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.65s ease, visibility 0.65s ease;
        }
        .hero-slide.active {
            opacity: 1;
            visibility: visible;
            z-index: 2;
        }

        /* Dropdown menu phong cách Flatsome trên máy tính */
        .fl-nav-item {
            position: relative;
        }
        .fl-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 280px;
            background: #FFFFFF;
            border: 1px solid #E2E8F0;
            border-top: 3px solid #C81E25;
            box-shadow: 0 12px 28px rgba(15, 37, 64, 0.14);
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            z-index: 60;
        }
        .fl-nav-item:hover .fl-dropdown,
        .fl-nav-item:focus-within .fl-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Đảm bảo tên danh mục không bị xuống dòng bên trong từng mục */
        .nav-link-nowrap {
            white-space: nowrap;
        }

        /* Hiệu ứng nhịp nhẹ cho nút liên hệ nổi bật */
        @keyframes softPulse {
            0% { box-shadow: 0 0 0 0 rgba(200, 30, 37, 0.45); }
            70% { box-shadow: 0 0 0 12px rgba(200, 30, 37, 0); }
            100% { box-shadow: 0 0 0 0 rgba(200, 30, 37, 0); }
        }
        .btn-pulse-red {
            animation: softPulse 2.2s infinite;
        }

        /* Thanh cuộn ngang ẩn gọn cho thanh danh mục phụ nếu cần */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Khoảng đệm đáy trên điện thoại để thanh liên hệ cố định không che nội dung footer */
        @media (max-width: 767px) {
            body {
                padding-bottom: 64px;
            }
        }
    </style>

    <!-- Hàm xử lý tải ảnh Google Drive đa dự phòng để ảnh luôn hiển thị ổn định -->
    <script>
        function handleDriveImageError(imgEl, fileId, fallbackText) {
            var attempt = parseInt(imgEl.getAttribute('data-attempt') || '0', 10);
            if (attempt === 0) {
                imgEl.setAttribute('data-attempt', '1');
                imgEl.src = 'https://lh3.googleusercontent.com/d/' + fileId + '=w1200';
            } else if (attempt === 1) {
                imgEl.setAttribute('data-attempt', '2');
                imgEl.src = 'https://drive.google.com/uc?export=view&id=' + fileId;
            } else {
                imgEl.onerror = null;
                var safeLabel = encodeURIComponent(fallbackText || 'Garage O To Long An');
                imgEl.src = 'https://placehold.co/800x600/0F2540/FFFFFF?text=' + safeLabel;
            }
        }
    </script>
</head>
<body class="bg-white text-slate-800">

    <!-- ==================== HEADER CHUẨN FLATSOME (KHÔNG CÓ NÚT GỌI NGAY, KHÔNG CÓ THANH EDIT UXBUILDER) ==================== -->
    <header id="site-header" class="sticky top-0 z-50 bg-white border-b border-slate-200 shadow-sm w-full">
        <!-- Hàng trên: Logo gọn nhỏ + Tìm kiếm + Giỏ hàng -->
        <div class="border-b border-slate-100">
            <div class="fl-container py-2 md:py-2.5 flex items-center justify-between gap-2 md:gap-4">
                <!-- Nút mở menu điện thoại + Logo -->
                <div class="flex items-center gap-2 sm:gap-3 shrink-0">
                    <button id="mobile-menu-toggle" type="button" aria-label="Mở danh mục" class="lg:hidden w-10 h-10 flex items-center justify-center rounded-lg border border-slate-200 text-brand-navy hover:bg-slate-50 active:scale-95 transition">
                        <i class="fa-solid fa-bars text-lg"></i>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                        <img
                            src="https://drive.google.com/thumbnail?id=1F6GQ50HE5ysmoFEbt6pcBwFbp8LuZTuV&sz=w400"
                            alt="Logo Garage Ô Tô Long An"
                            onerror="handleDriveImageError(this, '1F6GQ50HE5ysmoFEbt6pcBwFbp8LuZTuV', 'LONG AN AUTO')"
                            class="h-9 sm:h-10 md:h-11 w-auto max-w-[130px] object-contain rounded-md"
                        >
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-sm md:text-base font-extrabold text-brand-navy tracking-tight group-hover:text-brand-red transition">GARAGE Ô TÔ LONG AN</span>
                            <span class="text-[11px] font-medium text-slate-500">garalongan.com • 41 Thanh Tịnh, Đà Nẵng</span>
                        </div>
                    </a>
                </div>

                <!-- Ô tìm kiếm trên máy tính & máy tính bảng -->
                <div class="hidden md:flex flex-1 max-w-md mx-2 lg:mx-6">
                    <form id="desktop-search-form" class="relative w-full flex items-center">
                        <input
                            id="desktop-search-input"
                            type="text"
                            placeholder="Tìm dịch vụ bảo dưỡng, sửa chữa, cứu hộ..."
                            class="w-full h-10 pl-4 pr-11 text-sm bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:border-brand-red focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1.5 w-8 h-8 flex items-center justify-center rounded-md bg-brand-navy text-white hover:bg-brand-red transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                </div>

                <!-- Cụm nút tìm kiếm (mobile) & Giỏ hàng (tất cả thiết bị) -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="mobile-search-toggle" type="button" aria-label="Tìm kiếm dịch vụ" class="md:hidden w-10 h-10 flex items-center justify-center rounded-lg bg-slate-50 border border-slate-200 text-brand-navy hover:text-brand-red transition">
                        <i class="fa-solid fa-magnifying-glass text-sm"></i>
                    </button>

                    <button id="cart-open-btn" type="button" aria-label="Giỏ dịch vụ báo giá" class="relative h-10 px-3 sm:px-4 flex items-center gap-2 rounded-lg bg-brand-navy text-white hover:bg-brand-red transition">
                        <i class="fa-solid fa-cart-shopping text-sm"></i>
                        <span class="hidden sm:inline text-xs font-semibold nav-link-nowrap">Giỏ hàng</span>
                        <span id="cart-count" class="min-w-[20px] h-5 px-1 flex items-center justify-center rounded-full bg-brand-red border border-white/20 text-[11px] font-bold text-white">0</span>
                    </button>
                </div>
            </div>

            <!-- Thanh tìm kiếm xổ xuống dành riêng cho điện thoại -->
            <div id="mobile-search-bar" class="hidden md:hidden px-3 pb-2.5 bg-white">
                <form id="mobile-search-form" class="relative w-full flex items-center">
                    <input
                        id="mobile-search-input"
                        type="text"
                        placeholder="Tìm dịch vụ bảo dưỡng, thay nhớt, cứu hộ..."
                        class="w-full h-10 pl-3.5 pr-11 text-sm bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:border-brand-red"
                    >
                    <button type="submit" aria-label="Tìm kiếm" class="absolute right-1.5 w-8 h-8 flex items-center justify-center rounded-md bg-brand-navy text-white">
                        <i class="fa-solid fa-magnifying-glass text-xs"></i>
                    </button>
                </form>
            </div>
        </div>

        <!-- Hàng dưới: Thanh danh mục máy tính (viết liền 1 hàng chữ nhỏ gọn, không xuống dòng tên danh mục) -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-navy text-white">
            <div class="fl-container">
                <ul class="flex flex-wrap items-center justify-center gap-x-5 xl:gap-x-7 py-2.5 text-[13px] font-semibold tracking-wide">
                    <li>
                        <a href="#trang-chu" class="nav-link-nowrap inline-block py-1 text-white hover:text-red-300 transition">Trang chủ</a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="nav-link-nowrap inline-block py-1 text-white hover:text-red-300 transition">Giới thiệu</a>
                    </li>
                    <li class="fl-nav-item">
                        <a href="#dich-vu" class="nav-link-nowrap inline-flex items-center gap-1.5 py-1 text-white hover:text-red-300 transition">
                            <span>Dịch vụ sửa chữa</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <div class="fl-dropdown rounded-b-lg py-1.5">
                            <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('bao-duong')" class="block px-4 py-2.5 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-red transition">Bảo dưỡng định kỳ</a>
                            <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('dong-co')" class="block px-4 py-2.5 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-red transition">Sửa chữa Động cơ – Hộp số</a>
                            <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('gam-lai-phanh')" class="block px-4 py-2.5 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-red transition">Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
                            <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('dien-lanh')" class="block px-4 py-2.5 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-red transition">Điện – Điện lạnh ô tô</a>
                            <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('cuu-ho')" class="block px-4 py-2.5 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-red transition">Cứu hộ ô tô 24/7</a>
                        </div>
                    </li>
                    <li>
                        <a href="#bang-gia" class="nav-link-nowrap inline-block py-1 text-white hover:text-red-300 transition">Bảng giá</a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="nav-link-nowrap inline-block py-1 text-white hover:text-red-300 transition">Tin tức</a>
                    </li>
                    <li>
                        <a href="#lien-he" class="nav-link-nowrap inline-block py-1 text-white hover:text-red-300 transition">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục gọn trên điện thoại (hiển thị đẹp, chạm dễ, không tràn viền) -->
        <div class="lg:hidden bg-brand-navy text-white border-t border-white/10">
            <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-3 py-2 text-[12px] font-semibold">
                <a href="#trang-chu" class="nav-link-nowrap px-2.5 py-1 rounded bg-white/10 text-white">Trang chủ</a>
                <a href="#gioi-thieu" class="nav-link-nowrap px-2.5 py-1 rounded hover:bg-white/10 text-white/95">Giới thiệu</a>
                <a href="#dich-vu" class="nav-link-nowrap px-2.5 py-1 rounded hover:bg-white/10 text-white/95">Dịch vụ sửa chữa</a>
                <a href="#bang-gia" class="nav-link-nowrap px-2.5 py-1 rounded hover:bg-white/10 text-white/95">Bảng giá</a>
                <a href="#tin-tuc" class="nav-link-nowrap px-2.5 py-1 rounded hover:bg-white/10 text-white/95">Tin tức</a>
                <a href="#lien-he" class="nav-link-nowrap px-2.5 py-1 rounded hover:bg-white/10 text-white/95">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MENU NGĂN KÉO TRÊN ĐIỆN THOẠI ==================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 bottom-0 w-[290px] max-w-[85vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-250 flex flex-col">
        <div class="p-4 border-b border-slate-200 flex items-center justify-between bg-brand-navy text-white">
            <div class="flex items-center gap-2">
                <img
                    src="https://drive.google.com/thumbnail?id=1F6GQ50HE5ysmoFEbt6pcBwFbp8LuZTuV&sz=w200"
                    alt="Logo Garage Ô Tô Long An"
                    onerror="handleDriveImageError(this, '1F6GQ50HE5ysmoFEbt6pcBwFbp8LuZTuV', 'LONG AN')"
                    class="h-8 w-auto bg-white p-0.5 rounded"
                >
                <span class="font-bold text-sm">GARAGE Ô TÔ LONG AN</span>
            </div>
            <button id="mobile-drawer-close" type="button" aria-label="Đóng menu" class="w-9 h-9 flex items-center justify-center rounded-lg hover:bg-white/10 text-white">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto py-2">
            <a href="#trang-chu" onclick="closeMobileDrawer()" class="block px-4 py-3 text-sm font-semibold text-brand-navy border-b border-slate-100 hover:bg-slate-50">Trang chủ</a>
            <a href="#gioi-thieu" onclick="closeMobileDrawer()" class="block px-4 py-3 text-sm font-semibold text-brand-navy border-b border-slate-100 hover:bg-slate-50">Giới thiệu</a>

            <!-- Nhóm dịch vụ sửa chữa có thể mở rộng -->
            <div class="border-b border-slate-100">
                <button id="mobile-subservice-btn" type="button" class="w-full px-4 py-3 flex items-center justify-between text-sm font-semibold text-brand-navy hover:bg-slate-50">
                    <span>Dịch vụ sửa chữa</span>
                    <i id="mobile-subservice-icon" class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div id="mobile-subservice-list" class="bg-slate-50 px-4 py-1 space-y-1">
                    <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('bao-duong'); closeMobileDrawer();" class="block py-2 pl-2 text-[13px] text-slate-700 hover:text-brand-red">• Bảo dưỡng định kỳ</a>
                    <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('dong-co'); closeMobileDrawer();" class="block py-2 pl-2 text-[13px] text-slate-700 hover:text-brand-red">• Sửa chữa Động cơ – Hộp số</a>
                    <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('gam-lai-phanh'); closeMobileDrawer();" class="block py-2 pl-2 text-[13px] text-slate-700 hover:text-brand-red">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
                    <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('dien-lanh'); closeMobileDrawer();" class="block py-2 pl-2 text-[13px] text-slate-700 hover:text-brand-red">• Điện – Điện lạnh ô tô</a>
                    <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('cuu-ho'); closeMobileDrawer();" class="block py-2 pl-2 text-[13px] text-slate-700 hover:text-brand-red">• Cứu hộ ô tô 24/7</a>
                </div>
            </div>

            <a href="#bang-gia" onclick="closeMobileDrawer()" class="block px-4 py-3 text-sm font-semibold text-brand-navy border-b border-slate-100 hover:bg-slate-50">Bảng giá</a>
            <a href="#tin-tuc" onclick="closeMobileDrawer()" class="block px-4 py-3 text-sm font-semibold text-brand-navy border-b border-slate-100 hover:bg-slate-50">Tin tức</a>
            <a href="#lien-he" onclick="closeMobileDrawer()" class="block px-4 py-3 text-sm font-semibold text-brand-navy border-b border-slate-100 hover:bg-slate-50">Liên hệ</a>
        </div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1.5">
            <p class="font-semibold text-brand-navy"><i class="fa-solid fa-location-dot text-brand-red mr-1.5"></i>41 Thanh Tịnh, Hòa Khánh, Đà Nẵng</p>
            <p><i class="fa-solid fa-phone text-brand-red mr-1.5"></i>Hotline: <a href="tel:0905507597" class="font-bold text-brand-red">0905.507.597</a></p>
            <p><i class="fa-solid fa-globe text-brand-red mr-1.5"></i>garalongan.com</p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG CHÍNH ==================== -->
    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- ==================== FLATSOME SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (PC 1920x1000 / MOBILE 300x250) ==================== -->
        <section aria-label="Banner giới thiệu" class="w-full bg-brand-navyDark">
            <div class="fl-container py-0 md:py-3">
                <div id="hero-slider" class="hero-slider-box rounded-none md:rounded-xl shadow-md select-none">

                    <!-- Slide 1: Ảnh thực tế gara 1 -->
                    <div class="hero-slide active">
                        <img
                            src="https://drive.google.com/thumbnail?id=1kBlpxsMylNL_GT6ZlUazsS7iIARLbdTd&sz=w1920"
                            alt="Xưởng sửa chữa Garage Ô Tô Long An Đà Nẵng"
                            onerror="handleDriveImageError(this, '1kBlpxsMylNL_GT6ZlUazsS7iIARLbdTd', 'GARAGE O TO LONG AN')"
                            class="w-full h-full object-cover object-center"
                        >
                        <!-- Lớp phủ tối tạo độ tương phản chữ rõ nét -->
                        <div class="absolute inset-0 bg-gradient-to-r from-[#09182B]/90 via-[#09182B]/70 to-[#09182B]/40"></div>

                        <!-- Vùng chữ nằm gọn hoàn toàn bên trong banner, cách xa viền ảnh trên cả điện thoại và máy tính -->
                        <div class="absolute inset-0 flex items-center justify-center md:justify-start">
                            <div class="w-full px-10 py-6 sm:px-16 sm:py-10 md:px-20 lg:px-28 max-w-4xl text-center md:text-left">
                                <p class="text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-red-400 mb-1.5 sm:mb-3">
                                    GARAGE Ô TÔ LONG AN • ĐÀ NẴNG
                                </p>
                                <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight mb-2 sm:mb-4">
                                    BẢO DƯỠNG &amp; SỬA CHỮA Ô TÔ CHUYÊN NGHIỆP
                                </h1>
                                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-200 leading-relaxed mb-3.5 sm:mb-6 max-w-2xl mx-auto md:mx-0">
                                    Chuyên Máy – Gầm – Hộp số – Điện lạnh chuẩn kỹ thuật, phụ tùng chính hãng, báo giá minh bạch tại 41 Thanh Tịnh, Hòa Khánh.
                                </p>
                                <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                                    <a href="#bao-gia-form" class="px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-xs sm:text-sm md:text-base font-bold transition shadow">
                                        Đặt lịch báo giá
                                    </a>
                                    <a href="#dich-vu" class="px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-xs sm:text-sm md:text-base font-semibold transition">
                                        Xem dịch vụ
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Slide 2: Ảnh thực tế gara 2 -->
                    <div class="hero-slide">
                        <img
                            src="https://drive.google.com/thumbnail?id=1du36-oVPAiY-0Nt2P3Y3xXyIHurmxJvW&sz=w1920"
                            alt="Cứu hộ và sửa chữa ô tô tại Garage Ô Tô Long An"
                            onerror="handleDriveImageError(this, '1du36-oVPAiY-0Nt2P3Y3xXyIHurmxJvW', 'CUU HO O TO 24/7')"
                            class="w-full h-full object-cover object-center"
                        >
                        <div class="absolute inset-0 bg-gradient-to-r from-[#09182B]/90 via-[#09182B]/70 to-[#09182B]/40"></div>

                        <div class="absolute inset-0 flex items-center justify-center md:justify-start">
                            <div class="w-full px-10 py-6 sm:px-16 sm:py-10 md:px-20 lg:px-28 max-w-4xl text-center md:text-left">
                                <p class="text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-red-400 mb-1.5 sm:mb-3">
                                    HỖ TRỢ KHẨN CẤP TẬN NƠI • GARALONGAN.COM
                                </p>
                                <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight mb-2 sm:mb-4">
                                    CỨU HỘ Ô TÔ 24/7 &amp; CHẨN ĐOÁN ECU CHÍNH XÁC
                                </h2>
                                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-200 leading-relaxed mb-3.5 sm:mb-6 max-w-2xl mx-auto md:mx-0">
                                    Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng tại Đà Nẵng. Gọi ngay 0905.507.597.
                                </p>
                                <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                                    <a href="tel:0905507597" class="px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-xs sm:text-sm md:text-base font-bold transition shadow">
                                        Gọi cứu hộ: 0905.507.597
                                    </a>
                                    <a href="#bang-gia" class="px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-xs sm:text-sm md:text-base font-semibold transition">
                                        Xem bảng giá
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Nút điều hướng slide đặt sát mép gọn gàng, không che chữ -->
                    <button id="slider-prev" type="button" aria-label="Banner trước" class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-10 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                    </button>
                    <button id="slider-next" type="button" aria-label="Banner sau" class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-10 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                    </button>

                    <!-- Dấu chấm chỉ báo slide -->
                    <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
                        <button type="button" onclick="goToSlide(0)" aria-label="Slide 1" class="slider-dot w-6 h-2 rounded-full bg-brand-red transition-all"></button>
                        <button type="button" onclick="goToSlide(1)" aria-label="Slide 2" class="slider-dot w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== FLATSOME SECTION 2: 4 CAM KẾT CỐT LÕI (PHONG CÁCH OTOBAOKHOA.COM - KHÔNG NHÃN DÁN) ==================== -->
        <section class="bg-brand-light border-b border-slate-200 py-5 md:py-7">
            <div class="fl-container">
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-5">
                    <div class="bg-white rounded-xl p-3.5 sm:p-4 border border-slate-200 flex items-start gap-3">
                        <div class="w-10 h-10 rounded-lg bg-brand-navy text-white flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-wrench text-sm"></i>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Kỹ thuật viên lành nghề</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Kinh nghiệm thực chiến đa dòng xe từ phổ thông đến xe sang.</p>
                        </div>
                    </div>
                    <div class="bg-white rounded-xl p-3.5 sm:p-4 border border-slate-200 flex items-start gap-3">
                        <div class="w-10 h-10 rounded-lg bg-brand-red text-white flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-file-invoice-dollar text-sm"></i>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Minh bạch giá cả</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Kiểm tra rõ lỗi, gửi báo giá chi tiết trước khi thực hiện.</p>
                        </div>
                    </div>
                    <div class="bg-white rounded-xl p-3.5 sm:p-4 border border-slate-200 flex items-start gap-3">
                        <div class="w-10 h-10 rounded-lg bg-brand-navy text-white flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-shield-halved text-sm"></i>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Phụ tùng chính hãng</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Dầu nhớt, linh kiện nguồn gốc rõ ràng, bảo hành chu đáo.</p>
                        </div>
                    </div>
                    <div class="bg-white rounded-xl p-3.5 sm:p-4 border border-slate-200 flex items-start gap-3">
                        <div class="w-10 h-10 rounded-lg bg-brand-red text-white flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-truck-pickup text-sm"></i>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Cứu hộ nhanh 24/7</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Hỗ trợ kích bình, thay lốp, cẩu kéo sự cố khắp Đà Nẵng.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== FLATSOME SECTION 3: 5 DANH MỤC DỊCH VỤ SỬA CHỮA CHÍNH ==================== -->
        <section id="dich-vu" class="py-10 md:py-14 bg-white">
            <div class="fl-container">
                <div class="text-center max-w-2xl mx-auto mb-7 md:mb-10">
                    <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
                        Dịch vụ sửa chữa tại Garage Ô Tô Long An
                    </h2>
                    <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3">
                        Đầy đủ các hạng mục bảo dưỡng, đại tu máy gầm, điện lạnh và cứu hộ ô tô 24/7 chuyên sâu tại Hòa Khánh, Đà Nẵng.
                    </p>
                </div>

                <!-- Lưới 5 danh mục dịch vụ: 2 cột trên điện thoại, 3 cột tablet, 5 cột trên máy tính -->
                <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3 md:gap-4">
                    <!-- Danh mục 1 -->
                    <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden hover:border-brand-red hover:shadow-md transition flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1a3CRD0OD18IqYnifu1aszKoBytwDypd0&sz=w800"
                                alt="Bảo dưỡng định kỳ ô tô"
                                onerror="handleDriveImageError(this, '1a3CRD0OD18IqYnifu1aszKoBytwDypd0', 'Bao Duong Dinh Ky')"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-3.5 flex flex-col flex-1">
                            <h3 class="text-[13px] sm:text-sm font-bold text-brand-navy leading-snug mb-1.5 group-hover:text-brand-red transition">
                                Bảo dưỡng định kỳ
                            </h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed flex-1">
                                Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...).
                            </p>
                            <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('bao-duong')" class="mt-2.5 inline-flex items-center gap-1 text-xs font-semibold text-brand-red hover:underline">
                                <span>Xem gói dịch vụ</span>
                                <i class="fa-solid fa-arrow-right text-[10px]"></i>
                            </a>
                        </div>
                    </article>

                    <!-- Danh mục 2 -->
                    <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden hover:border-brand-red hover:shadow-md transition flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX&sz=w800"
                                alt="Sửa chữa Động cơ - Hộp số"
                                onerror="handleDriveImageError(this, '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX', 'Dong Co - Hop So')"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-3.5 flex flex-col flex-1">
                            <h3 class="text-[13px] sm:text-sm font-bold text-brand-navy leading-snug mb-1.5 group-hover:text-brand-red transition">
                                Sửa chữa Động cơ – Hộp số
                            </h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed flex-1">
                                Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng.
                            </p>
                            <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('dong-co')" class="mt-2.5 inline-flex items-center gap-1 text-xs font-semibold text-brand-red hover:underline">
                                <span>Xem gói dịch vụ</span>
                                <i class="fa-solid fa-arrow-right text-[10px]"></i>
                            </a>
                        </div>
                    </article>

                    <!-- Danh mục 3 -->
                    <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden hover:border-brand-red hover:shadow-md transition flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0&sz=w800"
                                alt="Sửa chữa Hệ thống Gầm - Lái - Phanh"
                                onerror="handleDriveImageError(this, '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0', 'Gam - Lai - Phanh')"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-3.5 flex flex-col flex-1">
                            <h3 class="text-[13px] sm:text-sm font-bold text-brand-navy leading-snug mb-1.5 group-hover:text-brand-red transition">
                                Sửa chữa Hệ thống Gầm – Lái – Phanh
                            </h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed flex-1">
                                Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn.
                            </p>
                            <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('gam-lai-phanh')" class="mt-2.5 inline-flex items-center gap-1 text-xs font-semibold text-brand-red hover:underline">
                                <span>Xem gói dịch vụ</span>
                                <i class="fa-solid fa-arrow-right text-[10px]"></i>
                            </a>
                        </div>
                    </article>

                    <!-- Danh mục 4 -->
                    <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden hover:border-brand-red hover:shadow-md transition flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ&sz=w800"
                                alt="Điện - Điện lạnh ô tô"
                                onerror="handleDriveImageError(this, '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ', 'Dien - Dien Lanh')"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-3.5 flex flex-col flex-1">
                            <h3 class="text-[13px] sm:text-sm font-bold text-brand-navy leading-snug mb-1.5 group-hover:text-brand-red transition">
                                Điện – Điện lạnh ô tô
                            </h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed flex-1">
                                Sửa chữa điều hòa (bơm gas, vệ sinh dàn lạnh), chẩn đoán lỗi bằng máy đọc lỗi chuyên dụng, sửa khởi động/máy phát.
                            </p>
                            <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('dien-lanh')" class="mt-2.5 inline-flex items-center gap-1 text-xs font-semibold text-brand-red hover:underline">
                                <span>Xem gói dịch vụ</span>
                                <i class="fa-solid fa-arrow-right text-[10px]"></i>
                            </a>
                        </div>
                    </article>

                    <!-- Danh mục 5 -->
                    <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden hover:border-brand-red hover:shadow-md transition flex flex-col col-span-2 sm:col-span-1">
                        <div class="aspect-[16/9] sm:aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514&sz=w800"
                                alt="Cứu hộ ô tô 24/7"
                                onerror="handleDriveImageError(this, '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514', 'Cuu Ho 24/7')"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-3.5 flex flex-col flex-1">
                            <h3 class="text-[13px] sm:text-sm font-bold text-brand-navy leading-snug mb-1.5 group-hover:text-brand-red transition">
                                Cứu hộ ô tô 24/7
                            </h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed flex-1">
                                Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng tận nơi.
                            </p>
                            <a href="#san-pham-dich-vu" onclick="filterServicesByCategory('cuu-ho')" class="mt-2.5 inline-flex items-center gap-1 text-xs font-semibold text-brand-red hover:underline">
                                <span>Xem gói dịch vụ</span>
                                <i class="fa-solid fa-arrow-right text-[10px]"></i>
                            </a>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- ==================== FLATSOME SECTION 4: SẢN PHẨM & GÓI DỊCH VỤ (CHIA 2 CỘT ĐIỆN THOẠI, TÊN KHÔNG TRÀN/KHÔNG THIẾU CHỮ) ==================== -->
        <section id="san-pham-dich-vu" class="py-10 md:py-14 bg-brand-light border-y border-slate-200">
            <div class="fl-container">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
                    <div>
                        <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
                            Gói dịch vụ &amp; Hạng mục sửa chữa
                        </h2>
                        <div class="w-16 h-1 bg-brand-red mt-2 rounded-full"></div>
                    </div>

                    <!-- Bộ lọc danh mục chữ nhỏ gọn, không xuống dòng tên danh mục -->
                    <div id="service-filter-tabs" class="flex flex-wrap items-center gap-1.5 sm:gap-2">
                        <button type="button" data-cat="all" class="filter-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-navy text-white transition">Tất cả</button>
                        <button type="button" data-cat="bao-duong" class="filter-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red transition">Bảo dưỡng định kỳ</button>
                        <button type="button" data-cat="dong-co" class="filter-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red transition">Động cơ – Hộp số</button>
                        <button type="button" data-cat="gam-lai-phanh" class="filter-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red transition">Gầm – Lái – Phanh</button>
                        <button type="button" data-cat="dien-lanh" class="filter-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red transition">Điện – Điện lạnh</button>
                        <button type="button" data-cat="cuu-ho" class="filter-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red transition">Cứu hộ 24/7</button>
                    </div>
                </div>

                <!-- Thông báo trạng thái tìm kiếm (nếu người dùng gõ từ khóa) -->
                <div id="search-status-bar" class="hidden mb-4 p-3 rounded-lg bg-white border border-slate-200 flex items-center justify-between gap-2 text-xs sm:text-sm">
                    <span id="search-status-text" class="text-slate-700"></span>
                    <button type="button" onclick="resetServiceSearch()" class="text-brand-red font-semibold hover:underline nav-link-nowrap">Xóa lọc</button>
                </div>

                <!-- Lưới sản phẩm/dịch vụ: LUÔN 2 CỘT TRÊN ĐIỆN THOẠI (grid-cols-2), 3 cột tablet, 4 cột PC -->
                <div id="products-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4 md:gap-5">
                    <!-- Được render tự động bằng JavaScript từ dữ liệu thực tế -->
                </div>
            </div>
        </section>

        <!-- ==================== FLATSOME SECTION 5: GIỚI THIỆU GARAGE Ô TÔ LONG AN ==================== -->
        <section id="gioi-thieu" class="py-10 md:py-14 bg-white">
            <div class="fl-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
                    <!-- Cột ảnh gara thực tế -->
                    <div class="lg:col-span-6">
                        <div class="grid grid-cols-2 gap-3">
                            <div class="col-span-2 rounded-xl overflow-hidden border border-slate-200 shadow-sm aspect-[16/10] bg-slate-100">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1kBlpxsMylNL_GT6ZlUazsS7iIARLbdTd&sz=w1200"
                                    alt="Không gian xưởng Garage Ô Tô Long An Đà Nẵng"
                                    onerror="handleDriveImageError(this, '1kBlpxsMylNL_GT6ZlUazsS7iIARLbdTd', 'Garage Long An')"
                                    class="w-full h-full object-cover"
                                >
                            </div>
                            <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm aspect-[4/3] bg-slate-100">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1du36-oVPAiY-0Nt2P3Y3xXyIHurmxJvW&sz=w800"
                                    alt="Khu vực tiếp nhận và sửa chữa xe"
                                    onerror="handleDriveImageError(this, '1du36-oVPAiY-0Nt2P3Y3xXyIHurmxJvW', 'Xuong Sua Chua')"
                                    class="w-full h-full object-cover"
                                >
                            </div>
                            <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm aspect-[4/3] bg-slate-100">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1jExzF72wBtUtRnMLuPbChR_xIO2amiqy&sz=w800"
                                    alt="Kỹ thuật viên kiểm tra xe tại Garage Ô Tô Long An"
                                    onerror="handleDriveImageError(this, '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'Ky Thuat Vien')"
                                    class="w-full h-full object-cover"
                                >
                            </div>
                        </div>
                    </div>

                    <!-- Cột nội dung giới thiệu -->
                    <div class="lg:col-span-6 space-y-4">
                        <div>
                            <p class="text-xs font-bold uppercase tracking-wider text-brand-red">Về chúng tôi</p>
                            <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1 leading-tight">
                                Garage Ô Tô Long An – Địa chỉ sửa chữa &amp; bảo dưỡng ô tô tin cậy tại Đà Nẵng
                            </h2>
                            <div class="w-16 h-1 bg-brand-red mt-3 rounded-full"></div>
                        </div>

                        <p class="text-sm text-slate-600 leading-relaxed">
                            Hoạt động từ năm 2018 với pháp nhân <strong>Công ty TNHH TM DV Ô Tô Long An</strong> (MST: 0401914963), tọa lạc tại <strong>41 Thanh Tịnh, Hòa Khánh, Đà Nẵng</strong>, chúng tôi tự hào là xưởng dịch vụ uy tín đồng hành cùng hàng nghìn chủ xe tại khu vực Liên Chiểu, Hòa Khánh và toàn thành phố Đà Nẵng.
                        </p>
                        <p class="text-sm text-slate-600 leading-relaxed">
                            Xưởng được đầu tư đầy đủ cầu nâng thủy lực, máy chẩn đoán lỗi ECU chuyên dụng, thiết bị bảo dưỡng điều hòa và cân chỉnh thước lái. Chúng tôi luôn đặt chữ Tín lên hàng đầu: kiểm tra đúng bệnh, tư vấn trung thực, phụ tùng chuẩn nguồn gốc và bảo hành rõ ràng sau sửa chữa.
                        </p>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
                            <div class="p-3.5 rounded-xl bg-brand-light border border-slate-200">
                                <h4 class="text-sm font-bold text-brand-navy"><i class="fa-solid fa-check text-brand-red mr-2"></i>Thiết bị chẩn đoán hiện đại</h4>
                                <p class="text-xs text-slate-600 mt-1">Đọc xóa lỗi chính xác bằng máy chuyên dụng cho xe Nhật, Hàn, Mỹ, Đức.</p>
                            </div>
                            <div class="p-3.5 rounded-xl bg-brand-light border border-slate-200">
                                <h4 class="text-sm font-bold text-brand-navy"><i class="fa-solid fa-check text-brand-red mr-2"></i>Quy trình minh bạch</h4>
                                <p class="text-xs text-slate-600 mt-1">Chụp ảnh thực tế tình trạng xe, báo giá trước khi tiến hành tháo lắp.</p>
                            </div>
                        </div>

                        <div class="flex flex-wrap items-center gap-3 pt-2">
                            <a href="#bao-gia-form" class="px-5 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-sm font-bold transition">
                                Nhận tư vấn miễn phí
                            </a>
                            <a href="#lien-he" class="px-5 py-2.5 rounded-lg border border-brand-navy text-brand-navy hover:bg-brand-navy hover:text-white text-sm font-semibold transition">
                                Xem đường đi đến gara
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== FLATSOME SECTION 6: BẢNG GIÁ DỊCH VỤ THAM KHẢO ==================== -->
        <section id="bang-gia" class="py-10 md:py-14 bg-brand-light border-y border-slate-200">
            <div class="fl-container">
                <div class="text-center max-w-2xl mx-auto mb-7">
                    <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
                        Bảng giá dịch vụ tham khảo
                    </h2>
                    <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3">
                        Chi phí rõ ràng, cạnh tranh theo từng dòng xe 4 – 7 chỗ. Liên hệ <strong>0905.507.597</strong> để nhận báo giá chính xác theo đời xe.
                    </p>
                </div>

                <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="overflow-x-auto w-full">
                        <table class="w-full text-left border-collapse min-w-[560px]">
                            <thead>
                                <tr class="bg-brand-navy text-white text-xs sm:text-sm">
                                    <th class="py-3.5 px-4 font-semibold">Hạng mục dịch vụ</th>
                                    <th class="py-3.5 px-4 font-semibold">Nội dung công việc chính</th>
                                    <th class="py-3.5 px-4 font-semibold text-right">Giá tham khảo</th>
                                    <th class="py-3.5 px-4 font-semibold text-center">Đặt lịch</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200 text-xs sm:text-sm">
                                <tr class="hover:bg-slate-50 transition">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng cấp 5.000km</td>
                                    <td class="py-3.5 px-4 text-slate-600">Thay nhớt động cơ, kiểm tra lọc nhớt, vệ sinh lọc gió, kiểm tra phanh &amp; lốp</td>
                                    <td class="py-3.5 px-4 text-right font-bold text-brand-red whitespace-nowrap">Từ 650.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <a href="#bao-gia-form" onclick="selectServiceInForm('Bảo dưỡng định kỳ')" class="inline-block px-3 py-1.5 rounded-lg bg-brand-navy text-white text-xs font-semibold hover:bg-brand-red transition whitespace-nowrap">Báo giá</a>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50 transition">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng cấp 10.000km – 40.000km</td>
                                    <td class="py-3.5 px-4 text-slate-600">Thay nhớt, lọc nhớt, lọc gió động cơ/điều hòa, đảo lốp, vệ sinh họng ga, kiểm tra gầm</td>
                                    <td class="py-3.5 px-4 text-right font-bold text-brand-red whitespace-nowrap">Từ 1.350.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <a href="#bao-gia-form" onclick="selectServiceInForm('Bảo dưỡng định kỳ')" class="inline-block px-3 py-1.5 rounded-lg bg-brand-navy text-white text-xs font-semibold hover:bg-brand-red transition whitespace-nowrap">Báo giá</a>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50 transition">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Sửa chữa Động cơ – Hộp số</td>
                                    <td class="py-3.5 px-4 text-slate-600">Xử lý chảy nhớt, máy yếu, hao xăng, bảo dưỡng/sửa chữa hộp số tự động &amp; số sàn</td>
                                    <td class="py-3.5 px-4 text-right font-bold text-brand-red whitespace-nowrap">Kiểm tra báo giá</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <a href="#bao-gia-form" onclick="selectServiceInForm('Sửa chữa Động cơ – Hộp số')" class="inline-block px-3 py-1.5 rounded-lg bg-brand-navy text-white text-xs font-semibold hover:bg-brand-red transition whitespace-nowrap">Báo giá</a>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50 transition">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Hệ thống Gầm – Lái – Phanh</td>
                                    <td class="py-3.5 px-4 text-slate-600">Cân chỉnh thước lái, bảo dưỡng 4 cụm phanh, thay phuộc giảm xóc, thay rô-tuyn</td>
                                    <td class="py-3.5 px-4 text-right font-bold text-brand-red whitespace-nowrap">Từ 450.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <a href="#bao-gia-form" onclick="selectServiceInForm('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="inline-block px-3 py-1.5 rounded-lg bg-brand-navy text-white text-xs font-semibold hover:bg-brand-red transition whitespace-nowrap">Báo giá</a>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50 transition">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Điện – Điện lạnh ô tô</td>
                                    <td class="py-3.5 px-4 text-slate-600">Vệ sinh dàn lạnh nội soi, nạp gas lạnh R134a, đọc lỗi ECU, sửa máy phát &amp; củ đề</td>
                                    <td class="py-3.5 px-4 text-right font-bold text-brand-red whitespace-nowrap">Từ 500.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <a href="#bao-gia-form" onclick="selectServiceInForm('Điện – Điện lạnh ô tô')" class="inline-block px-3 py-1.5 rounded-lg bg-brand-navy text-white text-xs font-semibold hover:bg-brand-red transition whitespace-nowrap">Báo giá</a>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50 transition">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Cứu hộ ô tô 24/7 Đà Nẵng</td>
                                    <td class="py-3.5 px-4 text-slate-600">Kích bình ắc quy, thay lốp dự phòng tận nơi, cẩu kéo xe gặp sự cố về xưởng</td>
                                    <td class="py-3.5 px-4 text-right font-bold text-brand-red whitespace-nowrap">Từ 300.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <a href="#bao-gia-form" onclick="selectServiceInForm('Cứu hộ ô tô 24/7')" class="inline-block px-3 py-1.5 rounded-lg bg-brand-navy text-white text-xs font-semibold hover:bg-brand-red transition whitespace-nowrap">Báo giá</a>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== FLATSOME SECTION 7: HÌNH ẢNH THỰC TẾ TẠI GARAGE Ô TÔ LONG AN (9 ẢNH THỰC TẾ) ==================== -->
        <section id="hinh-anh-gara" class="py-10 md:py-14 bg-white">
            <div class="fl-container">
                <div class="text-center max-w-2xl mx-auto mb-7">
                    <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
                        Hình ảnh thực tế tại xưởng
                    </h2>
                    <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3">
                        Hoạt động bảo dưỡng, sửa chữa thực tế hằng ngày tại Garage Ô Tô Long An – 41 Thanh Tịnh, Hòa Khánh, Đà Nẵng.
                    </p>
                </div>

                <!-- Lưới ảnh thực tế: 2 cột điện thoại, 3 cột tablet/PC (đủ 9 ảnh thực tế) -->
                <div id="gallery-grid" class="grid grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-4">
                    <!-- Được render tự động từ danh sách 9 ảnh Drive thực tế -->
                </div>
            </div>
        </section>

        <!-- ==================== FLATSOME SECTION 8: DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ ==================== -->
        <section id="tin-tuc" class="py-10 md:py-14 bg-brand-light border-y border-slate-200">
            <div class="fl-container">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-7">
                    <div>
                        <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
                            Tin tức &amp; Cẩm nang chăm sóc xe
                        </h2>
                        <div class="w-16 h-1 bg-brand-red mt-2 rounded-full"></div>
                    </div>

                    <!-- Danh mục bài viết trang chủ (nhỏ gọn, không xuống dòng tên danh mục) -->
                    <div id="news-category-tabs" class="flex flex-wrap items-center gap-1.5 sm:gap-2">
                        <button type="button" data-news-cat="all" class="news-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-navy text-white transition">Tất cả bài viết</button>
                        <button type="button" data-news-cat="bao-duong" class="news-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red transition">Kinh nghiệm bảo dưỡng</button>
                        <button type="button" data-news-cat="ky-thuat" class="news-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red transition">Kỹ thuật sửa chữa</button>
                        <button type="button" data-news-cat="an-toan" class="news-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red transition">An toàn vận hành</button>
                    </div>
                </div>

                <!-- Danh sách 3 bài viết sử dụng 3 ảnh Tin tức người dùng cung cấp -->
                <div id="news-grid" class="grid grid-cols-1 md:grid-cols-3 gap-4 md:gap-6">
                    <!-- Được render tự động bằng JavaScript -->
                </div>
            </div>
        </section>

        <!-- ==================== FLATSOME SECTION 9: FORM YÊU CẦU TƯ VẤN & BÁO GIÁ TRANG CHỦ ==================== -->
        <section id="bao-gia-form" class="py-10 md:py-14 bg-white">
            <div class="fl-container">
                <div class="rounded-2xl bg-brand-navy text-white overflow-hidden shadow-lg">
                    <div class="grid grid-cols-1 lg:grid-cols-12">
                        <!-- Thông tin hỗ trợ bên trái -->
                        <div class="lg:col-span-5 p-6 sm:p-8 lg:p-10 flex flex-col justify-center bg-gradient-to-br from-brand-navy to-brand-navyDark border-b lg:border-b-0 lg:border-r border-white/10">
                            <p class="text-xs font-bold uppercase tracking-wider text-red-400">Hỗ trợ nhanh chóng</p>
                            <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold mt-1.5 leading-snug">
                                Gửi yêu cầu tư vấn &amp; nhận báo giá miễn phí
                            </h2>
                            <p class="text-xs sm:text-sm text-slate-300 mt-3 leading-relaxed">
                                Quý khách vui lòng để lại thông tin dòng xe và tình trạng gặp phải. Kỹ thuật trưởng Garage Ô Tô Long An sẽ liên hệ tư vấn và gửi bảng dự toán chi tiết trong thời gian sớm nhất.
                            </p>

                            <div class="mt-6 space-y-3 text-sm">
                                <div class="flex items-start gap-3">
                                    <i class="fa-solid fa-phone-volume text-brand-red mt-1"></i>
                                    <div>
                                        <p class="text-xs text-slate-400">Hotline / Zalo tư vấn &amp; cứu hộ 24/7</p>
                                        <a href="tel:0905507597" class="text-base font-extrabold text-white hover:text-red-300 transition">0905.507.597</a>
                                    </div>
                                </div>
                                <div class="flex items-start gap-3">
                                    <i class="fa-solid fa-location-dot text-brand-red mt-1"></i>
                                    <div>
                                        <p class="text-xs text-slate-400">Địa chỉ xưởng dịch vụ</p>
                                        <p class="text-sm font-medium text-white">41 Thanh Tịnh, Hòa Khánh, Đà Nẵng</p>
                                    </div>
                                </div>
                                <div class="flex items-start gap-3">
                                    <i class="fa-solid fa-clock text-brand-red mt-1"></i>
                                    <div>
                                        <p class="text-xs text-slate-400">Thời gian làm việc</p>
                                        <p class="text-sm font-medium text-white">Thứ 2 – Thứ 7: 08:00 – 18:00 (Cứu hộ 24/7)</p>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Form nhập liệu bên phải -->
                        <div class="lg:col-span-7 p-6 sm:p-8 lg:p-10 bg-white text-slate-800">
                            <form id="quote-request-form" class="space-y-4">
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                    <div>
                                        <label for="q-name" class="block text-xs font-semibold text-brand-navy mb-1.5">Họ và tên *</label>
                                        <input id="q-name" name="name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-11 px-3.5 text-sm bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:border-brand-red focus:bg-white transition">
                                    </div>
                                    <div>
                                        <label for="q-phone" class="block text-xs font-semibold text-brand-navy mb-1.5">Số điện thoại / Zalo *</label>
                                        <input id="q-phone" name="phone" type="tel" required placeholder="Ví dụ: 0905xxxxxx" class="w-full h-11 px-3.5 text-sm bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:border-brand-red focus:bg-white transition">
                                    </div>
                                </div>

                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                    <div>
                                        <label for="q-car" class="block text-xs font-semibold text-brand-navy mb-1.5">Dòng xe / Đời xe</label>
                                        <input id="q-car" name="car" type="text" placeholder="Ví dụ: Toyota Vios 2020, Mazda CX-5..." class="w-full h-11 px-3.5 text-sm bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:border-brand-red focus:bg-white transition">
                                    </div>
                                    <div>
                                        <label for="q-service" class="block text-xs font-semibold text-brand-navy mb-1.5">Dịch vụ cần báo giá *</label>
                                        <select id="q-service" name="service" required class="w-full h-11 px-3.5 text-sm bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:border-brand-red focus:bg-white transition">
                                            <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ</option>
                                            <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                                            <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                                            <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                                            <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                                            <option value="Tư vấn hạng mục khác">Tư vấn hạng mục khác</option>
                                        </select>
                                    </div>
                                </div>

                                <div>
                                    <label for="q-note" class="block text-xs font-semibold text-brand-navy mb-1.5">Mô tả tình trạng xe hoặc yêu cầu</label>
                                    <textarea id="q-note" name="note" rows="3" placeholder="Ví dụ: Xe đi được 40.000km cần bảo dưỡng lớn, điều hòa mát yếu..." class="w-full p-3.5 text-sm bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:border-brand-red focus:bg-white transition resize-none"></textarea>
                                </div>

                                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
                                    <p class="text-xs text-slate-500">Thông tin của quý khách được bảo mật tuyệt đối.</p>
                                    <button type="submit" class="px-6 py-3 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-sm font-bold transition shadow">
                                        <i class="fa-solid fa-paper-plane mr-2"></i>Gửi yêu cầu báo giá
                                    </button>
                                </div>
                            </form>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== FLATSOME SECTION 10: GOOGLE MAP & FANPAGE FACEBOOK ĐƯA RA NGOÀI TRANG CHỦ ==================== -->
        <section id="lien-he" class="py-10 md:py-14 bg-brand-light border-t border-slate-200">
            <div class="fl-container">
                <div class="text-center max-w-2xl mx-auto mb-7">
                    <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
                        Bản đồ đường đi &amp; Fanpage chính thức
                    </h2>
                    <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3">
                        41 Thanh Tịnh, Hòa Khánh, Đà Nẵng • Hotline/Zalo: 0905.507.597
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-6">
                    <!-- Bản đồ Google Map hiển thị trực tiếp ngoài trang chủ -->
                    <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col">
                        <div class="p-4 border-b border-slate-100 flex flex-wrap items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <i class="fa-solid fa-map-location-dot text-brand-red text-lg"></i>
                                <h3 class="text-sm sm:text-base font-bold text-brand-navy">Bản đồ Garage Ô Tô Long An</h3>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=Garage+O+To+Long+An+41+Thanh+Tinh+Hoa+Khanh+Da+Nang" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-brand-red hover:underline nav-link-nowrap">
                                Mở Google Maps <i class="fa-solid fa-up-right-from-square ml-1 text-[10px]"></i>
                            </a>
                        </div>
                        <div class="w-full h-[320px] sm:h-[380px] bg-slate-100">
                            <iframe
                                title="Bản đồ Garage Ô Tô Long An - 41 Thanh Tịnh, Hòa Khánh, Đà Nẵng"
                                src="https://maps.google.com/maps?q=41%20Thanh%20T%E1%BB%8Bnh,%20H%C3%B2a%20Kh%C3%A1nh,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                width="100%"
                                height="100%"
                                style="border:0;"
                                allowfullscreen=""
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                            ></iframe>
                        </div>
                        <div class="p-3.5 bg-slate-50 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600">
                            <span><i class="fa-solid fa-location-dot text-brand-red mr-1.5"></i>41 Thanh Tịnh, Hòa Khánh, Đà Nẵng</span>
                            <a href="tel:0905507597" class="font-bold text-brand-navy hover:text-brand-red">SĐT: 0905.507.597</a>
                        </div>
                    </div>

                    <!-- Fanpage Facebook đưa trực tiếp ra ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col">
                        <div class="p-4 border-b border-slate-100 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <i class="fa-brands fa-facebook text-[#1877F2] text-lg"></i>
                                <h3 class="text-sm sm:text-base font-bold text-brand-navy">Fanpage Garage Ô Tô Long An</h3>
                            </div>
                            <a href="https://www.facebook.com/profile.php?id=100070553345675" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-[#1877F2] hover:underline nav-link-nowrap">
                                Theo dõi trang
                            </a>
                        </div>

                        <!-- Khung nhúng Fanpage Facebook + Thẻ giao diện đồng bộ trực quan -->
                        <div class="p-4 flex-1 flex flex-col justify-between gap-4">
                            <!-- Thẻ nhận diện Fanpage hiển thị rõ ràng mọi trình duyệt -->
                            <div class="rounded-xl border border-slate-200 overflow-hidden bg-slate-50">
                                <div class="relative h-32 sm:h-36 w-full overflow-hidden">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=1du36-oVPAiY-0Nt2P3Y3xXyIHurmxJvW&sz=w800"
                                        alt="Ảnh bìa Fanpage Garage Ô Tô Long An"
                                        onerror="handleDriveImageError(this, '1du36-oVPAiY-0Nt2P3Y3xXyIHurmxJvW', 'Fanpage Long An')"
                                        class="w-full h-full object-cover"
                                    >
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/30 to-transparent"></div>
                                    <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1F6GQ50HE5ysmoFEbt6pcBwFbp8LuZTuV&sz=w200"
                                            alt="Avatar Fanpage"
                                            onerror="handleDriveImageError(this, '1F6GQ50HE5ysmoFEbt6pcBwFbp8LuZTuV', 'LONG AN')"
                                            class="w-12 h-12 rounded-lg bg-white p-1 object-contain border border-white shadow shrink-0"
                                        >
                                        <div class="min-w-0 text-white">
                                            <h4 class="text-sm font-bold leading-tight">Garage Ô Tô Long An</h4>
                                            <p class="text-[11px] text-slate-200 mt-0.5">Sửa chữa &amp; Bảo dưỡng ô tô Đà Nẵng</p>
                                        </div>
                                    </div>
                                </div>
                                <div class="p-3 bg-white flex flex-wrap items-center justify-between gap-2">
                                    <span class="text-xs text-slate-600"><i class="fa-solid fa-thumbs-up text-[#1877F2] mr-1"></i>Cập nhật hình ảnh sửa chữa hằng ngày</span>
                                    <a href="https://www.facebook.com/profile.php?id=100070553345675" target="_blank" rel="noopener noreferrer" class="px-3.5 py-1.5 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold transition">
                                        <i class="fa-brands fa-facebook-f mr-1.5"></i>Vào Fanpage
                                    </a>
                                </div>
                            </div>

                            <!-- Plugin nhúng trực tiếp Facebook Page -->
                            <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-white">
                                <iframe
                                    title="Facebook Fanpage Garage Ô Tô Long An"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100070553345675&tabs=timeline&width=420&height=180&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    width="100%"
                                    height="180"
                                    style="border:none;overflow:hidden;"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                ></iframe>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUYÊN NGHIỆP CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-navyDark text-slate-300 pt-10 pb-6 border-t-4 border-brand-red">
        <div class="fl-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/10">
                <!-- Cột 1: Thông tin gara -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://drive.google.com/thumbnail?id=1F6GQ50HE5ysmoFEbt6pcBwFbp8LuZTuV&sz=w300"
                            alt="Logo Garage Ô Tô Long An"
                            onerror="handleDriveImageError(this, '1F6GQ50HE5ysmoFEbt6pcBwFbp8LuZTuV', 'LONG AN')"
                            class="h-10 w-auto bg-white p-1 rounded-md object-contain"
                        >
                        <div>
                            <h3 class="text-sm font-extrabold text-white">GARAGE Ô TÔ LONG AN</h3>
                            <p class="text-[11px] text-slate-400">garalongan.com</p>
                        </div>
                    </div>
                    <p class="text-xs text-slate-400 leading-relaxed">
                        Công ty TNHH TM DV Ô Tô Long An (MST: 0401914963) – Trung tâm bảo dưỡng định kỳ, sửa chữa máy gầm, điện lạnh ô tô và cứu hộ 24/7 uy tín tại Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3">Dịch vụ sửa chữa</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#san-pham-dich-vu" onclick="filterServicesByCategory('bao-duong')" class="hover:text-white transition">Bảo dưỡng định kỳ</a></li>
                        <li><a href="#san-pham-dich-vu" onclick="filterServicesByCategory('dong-co')" class="hover:text-white transition">Sửa chữa Động cơ – Hộp số</a></li>
                        <li><a href="#san-pham-dich-vu" onclick="filterServicesByCategory('gam-lai-phanh')" class="hover:text-white transition">Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
                        <li><a href="#san-pham-dich-vu" onclick="filterServicesByCategory('dien-lanh')" class="hover:text-white transition">Điện – Điện lạnh ô tô</a></li>
                        <li><a href="#san-pham-dich-vu" onclick="filterServicesByCategory('cuu-ho')" class="hover:text-white transition">Cứu hộ ô tô 24/7</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Liên kết nhanh -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3">Danh mục trang web</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#trang-chu" class="hover:text-white transition">Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu</a></li>
                        <li><a href="#bang-gia" class="hover:text-white transition">Bảng giá tham khảo</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; Cẩm nang xe</a></li>
                        <li><a href="#bao-gia-form" class="hover:text-white transition">Đặt lịch &amp; Báo giá</a></li>
                        <li><a href="#lien-he" class="hover:text-white transition">Liên hệ &amp; Bản đồ</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Thông tin liên hệ -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3">Thông tin liên hệ</h4>
                    <ul class="space-y-2.5 text-xs">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-location-dot text-brand-red mt-0.5"></i>
                            <span>41 Thanh Tịnh, Hòa Khánh, Đà Nẵng</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-phone text-brand-red"></i>
                            <a href="tel:0905507597" class="font-bold text-white hover:text-red-300">0905.507.597</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-globe text-brand-red"></i>
                            <span>Website: garalongan.com</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-clock text-brand-red"></i>
                            <span>T2 – T7: 08:00 – 18:00 (Cứu hộ 24/7)</span>
                        </li>
                        <li class="pt-1 flex items-center gap-2.5">
                            <a href="https://www.facebook.com/profile.php?id=100070553345675" target="_blank" rel="noopener noreferrer" aria-label="Facebook Garage Ô Tô Long An" class="w-8 h-8 rounded-lg bg-[#1877F2] text-white flex items-center justify-center hover:opacity-90 transition">
                                <i class="fa-brands fa-facebook-f text-xs"></i>
                            </a>
                            <a href="https://zalo.me/0905507597" target="_blank" rel="noopener noreferrer" aria-label="Zalo Garage Ô Tô Long An" class="w-8 h-8 rounded-lg bg-[#0068FF] text-white flex items-center justify-center font-bold text-[10px] hover:opacity-90 transition">
                                Zalo
                            </a>
                            <a href="tel:0905507597" aria-label="Gọi Hotline" class="w-8 h-8 rounded-lg bg-brand-red text-white flex items-center justify-center hover:opacity-90 transition">
                                <i class="fa-solid fa-phone text-xs"></i>
                            </a>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
                <p>&copy; 2026 Garage Ô Tô Long An (garalongan.com). Đã đăng ký bản quyền.</p>
                <p>41 Thanh Tịnh, Hòa Khánh, Đà Nẵng • Hotline: 0905.507.597</p>
            </div>
        </div>
    </footer>

    <!-- ==================== NÚT LIÊN HỆ NỔI BẬT ZALO – FACEBOOK – HOTLINE (MÁY TÍNH) ==================== -->
    <div class="hidden md:flex fixed right-4 bottom-6 z-40 flex-col items-end gap-2.5">
        <a href="https://zalo.me/0905507597" target="_blank" rel="noopener noreferrer" class="group flex items-center gap-2.5 bg-[#0068FF] hover:bg-blue-700 text-white px-4 py-2.5 rounded-full shadow-lg transition">
            <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] flex items-center justify-center font-extrabold text-[10px]">Zalo</span>
            <span class="text-xs font-bold nav-link-nowrap">Chat Zalo</span>
        </a>
        <a href="https://www.facebook.com/profile.php?id=100070553345675" target="_blank" rel="noopener noreferrer" class="group flex items-center gap-2.5 bg-[#1877F2] hover:bg-blue-800 text-white px-4 py-2.5 rounded-full shadow-lg transition">
            <span class="w-6 h-6 rounded-full bg-white text-[#1877F2] flex items-center justify-center"><i class="fa-brands fa-facebook-f text-xs"></i></span>
            <span class="text-xs font-bold nav-link-nowrap">Facebook</span>
        </a>
        <a href="tel:0905507597" class="btn-pulse-red flex items-center gap-2.5 bg-brand-red hover:bg-brand-redHover text-white px-4 py-2.5 rounded-full shadow-lg transition">
            <span class="w-6 h-6 rounded-full bg-white text-brand-red flex items-center justify-center"><i class="fa-solid fa-phone text-xs"></i></span>
            <span class="text-xs font-extrabold nav-link-nowrap">0905.507.597</span>
        </a>
    </div>

    <!-- ==================== THANH LIÊN HỆ NỔI BẬT CỐ ĐỊNH TRÊN ĐIỆN THOẠI ==================== -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_14px_rgba(0,0,0,0.08)] px-2 py-2 grid grid-cols-3 gap-2">
        <a href="tel:0905507597" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-brand-red text-white text-xs font-bold active:scale-95 transition">
            <i class="fa-solid fa-phone text-xs"></i>
            <span>Hotline</span>
        </a>
        <a href="https://zalo.me/0905507597" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#0068FF] text-white text-xs font-bold active:scale-95 transition">
            <span class="font-extrabold">Zalo</span>
            <span>Nhắn tin</span>
        </a>
        <a href="https://www.facebook.com/profile.php?id=100070553345675" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#1877F2] text-white text-xs font-bold active:scale-95 transition">
            <i class="fa-brands fa-facebook-f text-xs"></i>
            <span>Facebook</span>
        </a>
    </div>

    <!-- ==================== NGĂN KÉO GIỎ HÀNG / DANH SÁCH DỊCH VỤ BÁO GIÁ ==================== -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-[340px] max-w-[92vw] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-250 flex flex-col">
        <div class="p-4 border-b border-slate-200 bg-brand-navy text-white flex items-center justify-between">
            <h3 class="text-sm font-bold flex items-center gap-2">
                <i class="fa-solid fa-cart-shopping"></i>
                <span>Giỏ dịch vụ cần báo giá</span>
            </h3>
            <button id="cart-close-btn" type="button" aria-label="Đóng giỏ hàng" class="w-9 h-9 flex items-center justify-center rounded-lg hover:bg-white/10">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>

        <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Danh sách sản phẩm/dịch vụ trong giỏ -->
        </div>

        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-medium text-slate-600">Ước tính tham khảo:</span>
                <span id="cart-total" class="text-base font-extrabold text-brand-red">0đ</span>
            </div>
            <button id="cart-checkout-btn" type="button" class="w-full py-3 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-sm font-bold transition">
                Gửi danh sách nhận báo giá
            </button>
        </div>
    </aside>

    <!-- ==================== HỘP THOẠI XEM CHI TIẾT BÀI VIẾT / ẢNH / THÔNG BÁO (THAY THẾ HOÀN TOÀN ALERT) ==================== -->
    <div id="modal-backdrop" class="fixed inset-0 bg-black/65 z-50 hidden items-center justify-center p-4">
        <div id="modal-box" class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-hidden shadow-2xl flex flex-col">
            <div class="px-5 py-3.5 border-b border-slate-200 flex items-center justify-between gap-3 bg-brand-navy text-white">
                <h3 id="modal-title" class="text-sm sm:text-base font-bold leading-snug"></h3>
                <button id="modal-close-btn" type="button" aria-label="Đóng cửa sổ" class="w-8 h-8 rounded-lg hover:bg-white/15 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="modal-body" class="p-5 overflow-y-auto text-sm text-slate-700 leading-relaxed"></div>
        </div>
    </div>

    <!-- Thông báo nhỏ (Toast) khi thêm vào giỏ -->
    <div id="toast-box" class="fixed top-20 right-4 z-50 bg-brand-navy text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-xl shadow-xl border border-white/10 hidden items-center gap-2.5 max-w-[90vw]">
        <i class="fa-solid fa-circle-check text-green-400"></i>
        <span id="toast-message"></span>
    </div>

    <!-- ==================== JAVASCRIPT ĐIỀU KHIỂN TOÀN BỘ WEBSITE ==================== -->
    <script>
        /* =========================================================================
           1. DỮ LIỆU GÓI DỊCH VỤ & SẢN PHẨM (SỬ DỤNG ĐÚNG ẢNH THỰC TẾ NGƯỜI DÙNG CUNG CẤP)
           ========================================================================= */
        const serviceProducts = [
            {
                id: 'dv-1',
                category: 'bao-duong',
                categoryLabel: 'Bảo dưỡng định kỳ',
                name: 'Bảo dưỡng định kỳ cấp 5.000km (Thay nhớt, lọc nhớt)',
                price: 650000,
                priceDisplay: '650.000đ',
                imgId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
                desc: 'Thay dầu nhớt chính hãng, thay lọc nhớt, vệ sinh lọc gió động cơ và kiểm tra 15 hạng mục an toàn gầm, phanh, lốp.'
            },
            {
                id: 'dv-2',
                category: 'bao-duong',
                categoryLabel: 'Bảo dưỡng định kỳ',
                name: 'Bảo dưỡng định kỳ cấp 10.000km – 40.000km toàn diện',
                price: 1350000,
                priceDisplay: '1.350.000đ',
                imgId: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu',
                desc: 'Bảo dưỡng tiêu chuẩn hãng theo mốc km: thay nhớt, lọc gió động cơ/điều hòa, vệ sinh kim phun họng ga, kiểm tra dầu phanh và nước làm mát.'
            },
            {
                id: 'dv-3',
                category: 'dong-co',
                categoryLabel: 'Động cơ – Hộp số',
                name: 'Đại tu động cơ & xử lý máy yếu, chảy nhớt, hao xăng',
                price: 0,
                priceDisplay: 'Liên hệ báo giá',
                imgId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
                desc: 'Kiểm tra áp suất buồng đốt, thay gioăng phớt chặn dầu, vệ sinh muội than, đại tu phục hồi công suất động cơ êm ái và tiết kiệm nhiên liệu.'
            },
            {
                id: 'dv-4',
                category: 'dong-co',
                categoryLabel: 'Động cơ – Hộp số',
                name: 'Sửa chữa hộp số tự động & số sàn chuyên sâu',
                price: 0,
                priceDisplay: 'Liên hệ báo giá',
                imgId: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby',
                desc: 'Thay dầu hộp số tuần hoàn, khắc phục lỗi giật số, trễ số, trượt côn cho hộp số tự động AT/CVT và hộp số sàn MT.'
            },
            {
                id: 'dv-5',
                category: 'gam-lai-phanh',
                categoryLabel: 'Gầm – Lái – Phanh',
                name: 'Cân chỉnh thước lái & thay rô-tuyn hệ thống gầm',
                price: 450000,
                priceDisplay: '450.000đ',
                imgId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
                desc: 'Xử lý xe nhao lái, vô lăng lệch, tiếng kêu lục cục dưới gầm; thay thế rô-tuyn lái, rô-tuyn cân bằng và cao su càng A.'
            },
            {
                id: 'dv-6',
                category: 'gam-lai-phanh',
                categoryLabel: 'Gầm – Lái – Phanh',
                name: 'Bảo dưỡng hệ thống phanh & thay phuộc giảm xóc',
                price: 550000,
                priceDisplay: '550.000đ',
                imgId: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB',
                desc: 'Vệ sinh tra mỡ 4 cụm phanh đĩa/tang trống, láng đĩa phanh, thay má phanh chính hãng và thay phuộc giảm xóc giúp xe đầm chắc.'
            },
            {
                id: 'dv-7',
                category: 'dien-lanh',
                categoryLabel: 'Điện – Điện lạnh',
                name: 'Vệ sinh dàn lạnh & bơm gas điều hòa ô tô',
                price: 500000,
                priceDisplay: '500.000đ',
                imgId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
                desc: 'Vệ sinh dàn lạnh khử mùi hôi, kiểm tra xì rò rỉ đường ống, thay lọc gió điều hòa và nạp gas lạnh R134a mát sâu.'
            },
            {
                id: 'dv-8',
                category: 'dien-lanh',
                categoryLabel: 'Điện – Điện lạnh',
                name: 'Chẩn đoán lỗi ECU & sửa máy phát, hệ thống khởi động',
                price: 350000,
                priceDisplay: '350.000đ',
                imgId: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r',
                desc: 'Đọc xóa lỗi động cơ bằng máy chẩn đoán chuyên dụng, sửa chữa củ đề, máy phát điện, hệ thống đèn chiếu sáng và điện thân xe.'
            },
            {
                id: 'dv-9',
                category: 'cuu-ho',
                categoryLabel: 'Cứu hộ 24/7',
                name: 'Cứu hộ ô tô 24/7 – Kích bình ắc quy, thay lốp dự phòng',
                price: 300000,
                priceDisplay: '300.000đ',
                imgId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
                desc: 'Có mặt nhanh chóng tại Đà Nẵng để kích bình ắc quy, thay bình mới tận nơi và hỗ trợ thay lốp dự phòng an toàn 24/7.'
            },
            {
                id: 'dv-10',
                category: 'cuu-ho',
                categoryLabel: 'Cứu hộ 24/7',
                name: 'Dịch vụ cẩu kéo xe gặp sự cố về xưởng 24/7',
                price: 0,
                priceDisplay: 'Báo giá theo km',
                imgId: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY',
                desc: 'Cứu hộ cẩu kéo xe chết máy giữa đường, ngập nước hoặc va chạm về Garage Ô Tô Long An an toàn, nhanh chóng.'
            }
        ];

        /* =========================================================================
           2. DỮ LIỆU 9 ẢNH THỰC TẾ TẠI GARA
           ========================================================================= */
        const workshopPhotos = [
            { id: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Kiểm tra và bảo dưỡng xe tại xưởng Garage Ô Tô Long An' },
            { id: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Thay nhớt và bảo dưỡng định kỳ chuẩn kỹ thuật' },
            { id: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Sửa chữa động cơ và hộp số chuyên sâu' },
            { id: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Kiểm tra hệ thống gầm, lái và phanh an toàn' },
            { id: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Chẩn đoán lỗi hệ thống điện và điều hòa ô tô' },
            { id: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Không gian cầu nâng và tiếp nhận nhiều dòng xe' },
            { id: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Đội ngũ kỹ thuật viên tận tâm kiểm tra từng chi tiết' },
            { id: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Thay thế phụ tùng chính hãng có nguồn gốc rõ ràng' },
            { id: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Bàn giao xe sạch sẽ, vận hành êm ái cho khách hàng' }
        ];

        /* =========================================================================
           3. DỮ LIỆU TIN TỨC & CẨM NANG (SỬ DỤNG ĐÚNG 3 ẢNH TIN TỨC NGƯỜI DÙNG CUNG CẤP)
           ========================================================================= */
        const newsArticles = [
            {
                id: 'tt-1',
                category: 'bao-duong',
                categoryName: 'Kinh nghiệm bảo dưỡng',
                date: '20/11/2026',
                title: 'Lịch bảo dưỡng ô tô định kỳ 5.000km – 10.000km – 40.000km cần làm gì?',
                imgId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
                excerpt: 'Nắm rõ các mốc bảo dưỡng định kỳ giúp động cơ bền bỉ, tiết kiệm nhiên liệu và tránh các hư hỏng lớn tốn kém chi phí.',
                content: `
                    <p class="mb-3">Bảo dưỡng định kỳ là cách tốt nhất để duy trì khả năng vận hành ổn định và kéo dài tuổi thọ động cơ ô tô. Tại <strong>Garage Ô Tô Long An</strong>, chúng tôi khuyến nghị chủ xe tuân thủ các mốc quan trọng sau:</p>
                    <ul class="list-disc pl-5 space-y-2 mb-3">
                        <li><strong>Cấp 5.000km (Bảo dưỡng nhỏ):</strong> Thay dầu nhớt máy, vệ sinh lọc gió động cơ và lọc gió điều hòa, kiểm tra mức nước làm mát, dầu phanh và áp suất lốp.</li>
                        <li><strong>Cấp 10.000km (Bảo dưỡng trung bình):</strong> Thay nhớt và lọc nhớt, đảo lốp định kỳ, kiểm tra độ mòn má phanh, rô-tuyn gầm và hệ thống đèn chiếu sáng.</li>
                        <li><strong>Cấp 40.000km (Bảo dưỡng lớn):</strong> Thay dầu hộp số, dầu phanh, nước làm mát, lọc nhiên liệu, bugi, kiểm tra dây curoa và cân chỉnh thước lái toàn diện.</li>
                    </ul>
                    <p>Quý khách cần kiểm tra xe miễn phí tại Đà Nẵng vui lòng ghé <strong>41 Thanh Tịnh, Hòa Khánh</strong> hoặc gọi <strong>0905.507.597</strong>.</p>
                `
            },
            {
                id: 'tt-2',
                category: 'ky-thuat',
                categoryName: 'Kỹ thuật sửa chữa',
                date: '12/11/2026',
                title: 'Dấu hiệu nhận biết hệ thống gầm, thước lái và phanh ô tô cần kiểm tra ngay',
                imgId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
                excerpt: 'Xe có tiếng kêu lục cục dưới gầm, vô lăng rung lắc hay phanh phát tiếng rít là những cảnh báo an toàn không nên bỏ qua.',
                content: `
                    <p class="mb-3">Hệ thống Gầm – Lái – Phanh trực tiếp quyết định độ an toàn khi di chuyển trên đường trường hay đèo dốc. Hãy đưa xe đến kiểm tra ngay nếu phát hiện các biểu hiện sau:</p>
                    <ul class="list-disc pl-5 space-y-2 mb-3">
                        <li><strong>Tiếng kêu bất thường dưới gầm:</strong> Thường xuất phát từ rô-tuyn bị rơ, cao su càng A nứt vỡ hoặc phuộc giảm xóc chảy dầu.</li>
                        <li><strong>Vô lăng bị lệch hoặc nhao lái:</strong> Lốp mòn không đều hai bên báo hiệu cần cân chỉnh thước lái kịp thời.</li>
                        <li><strong>Phanh kêu ken két hoặc hành trình đạp phanh sâu:</strong> Má phanh đã mòn sát giới hạn hoặc dầu phanh bị lẫn khí, cần bảo dưỡng cụm phanh ngay lập tức.</li>
                    </ul>
                    <p>Garage Ô Tô Long An hỗ trợ nâng cầu kiểm tra gầm và tư vấn phương án xử lý tiết kiệm nhất cho từng dòng xe.</p>
                `
            },
            {
                id: 'tt-3',
                category: 'an-toan',
                categoryName: 'An toàn vận hành',
                date: '05/11/2026',
                title: 'Cách sử dụng điều hòa ô tô mát sâu và xử lý nhanh khi xe hết bình ắc quy',
                imgId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
                excerpt: 'Hướng dẫn vệ sinh dàn lạnh đúng định kỳ để không khí trong xe luôn trong lành cùng lưu ý gọi cứu hộ 24/7 khi gặp sự cố.',
                content: `
                    <p class="mb-3">Khí hậu nắng nóng miền Trung khiến hệ thống điều hòa ô tô phải làm việc liên tục với cường độ cao. Để điều hòa luôn mát sâu và không có mùi ẩm mốc, chủ xe nên:</p>
                    <ul class="list-disc pl-5 space-y-2 mb-3">
                        <li>Thay lọc gió điều hòa sau mỗi 10.000 – 15.000km và vệ sinh dàn lạnh định kỳ 1 năm/lần.</li>
                        <li>Kiểm tra áp suất gas lạnh và quạt giải nhiệt dàn nóng trước mỗi mùa nắng nóng.</li>
                        <li>Kiểm tra sức khỏe bình ắc quy sau 1,5 – 2 năm sử dụng để tránh tình trạng xe không đề nổ được giữa đường.</li>
                    </ul>
                    <p>Nếu xe không khởi động được hoặc gặp sự cố bất ngờ, gọi ngay hotline cứu hộ 24/7 của Garage Ô Tô Long An: <strong>0905.507.597</strong>.</p>
                `
            }
        ];

        /* =========================================================================
           4. ĐIỀU KHIỂN SLIDER 2 BANNER TỰ TRƯỢT + HỖ TRỢ VUỐT TRÊN ĐIỆN THOẠI
           ========================================================================= */
        let currentSlide = 0;
        let sliderInterval = null;
        const slides = document.querySelectorAll('.hero-slide');
        const dots = document.querySelectorAll('.slider-dot');

        function showSlide(index) {
            currentSlide = (index + slides.length) % slides.length;
            slides.forEach((slide, i) => {
                slide.classList.toggle('active', i === currentSlide);
            });
            dots.forEach((dot, i) => {
                if (i === currentSlide) {
                    dot.classList.remove('w-2.5', 'bg-white/60');
                    dot.classList.add('w-6', 'bg-brand-red');
                } else {
                    dot.classList.remove('w-6', 'bg-brand-red');
                    dot.classList.add('w-2.5', 'bg-white/60');
                }
            });
        }

        function goToSlide(index) {
            showSlide(index);
            resetSliderTimer();
        }

        function resetSliderTimer() {
            clearInterval(sliderInterval);
            sliderInterval = setInterval(() => {
                showSlide(currentSlide + 1);
            }, 5000);
        }

        document.getElementById('slider-prev').addEventListener('click', () => goToSlide(currentSlide - 1));
        document.getElementById('slider-next').addEventListener('click', () => goToSlide(currentSlide + 1));

        // Hỗ trợ chạm vuốt trái/phải trên điện thoại
        const heroSliderEl = document.getElementById('hero-slider');
        let touchStartX = 0;
        heroSliderEl.addEventListener('touchstart', (e) => {
            touchStartX = e.changedTouches[0].screenX;
        }, { passive: true });
        heroSliderEl.addEventListener('touchend', (e) => {
            const diff = e.changedTouches[0].screenX - touchStartX;
            if (Math.abs(diff) > 40) {
                goToSlide(diff > 0 ? currentSlide - 1 : currentSlide + 1);
            }
        }, { passive: true });
        heroSliderEl.addEventListener('mouseenter', () => clearInterval(sliderInterval));
        heroSliderEl.addEventListener('mouseleave', () => resetSliderTimer());

        /* =========================================================================
           5. HIỂN THỊ & LỌC SẢN PHẨM/DỊCH VỤ (2 CỘT MOBILE, TÊN ĐẦY ĐỦ KHÔNG CẮT CHỮ)
           ========================================================================= */
        let activeCategory = 'all';
        let activeSearchQuery = '';

        function renderProducts() {
            const grid = document.getElementById('products-grid');
            const filtered = serviceProducts.filter((item) => {
                const matchCat = activeCategory === 'all' || item.category === activeCategory;
                const q = activeSearchQuery.trim().toLowerCase();
                const matchSearch = !q ||
                    item.name.toLowerCase().includes(q) ||
                    item.categoryLabel.toLowerCase().includes(q) ||
                    item.desc.toLowerCase().includes(q);
                return matchCat && matchSearch;
            });

            const statusBar = document.getElementById('search-status-bar');
            const statusText = document.getElementById('search-status-text');
            if (activeSearchQuery.trim()) {
                statusBar.classList.remove('hidden');
                statusText.textContent = `Tìm thấy ${filtered.length} dịch vụ cho từ khóa "${activeSearchQuery.trim()}".`;
            } else {
                statusBar.classList.add('hidden');
            }

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-2 md:col-span-3 lg:col-span-4 bg-white rounded-xl border border-slate-200 p-8 text-center">
                        <i class="fa-solid fa-magnifying-glass text-2xl text-slate-300 mb-2"></i>
                        <p class="text-sm font-semibold text-brand-navy">Không tìm thấy hạng mục phù hợp.</p>
                        <p class="text-xs text-slate-500 mt-1">Quý khách vui lòng thử từ khóa khác hoặc gọi 0905.507.597 để được tư vấn trực tiếp.</p>
                        <button type="button" onclick="resetServiceSearch()" class="mt-3 px-4 py-2 rounded-lg bg-brand-navy text-white text-xs font-semibold">Xem tất cả dịch vụ</button>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map((item) => `
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden hover:border-brand-red hover:shadow-md transition flex flex-col">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100 cursor-pointer" onclick="openServiceDetail('${item.id}')">
                        <img
                            src="https://drive.google.com/thumbnail?id=${item.imgId}&sz=w700"
                            alt="${item.name}"
                            onerror="handleDriveImageError(this, '${item.imgId}', 'Dich Vu O To')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                        >
                    </div>
                    <div class="p-2.5 sm:p-4 flex flex-col flex-1">
                        <p class="text-[11px] font-medium text-slate-500 mb-1">${item.categoryLabel}</p>
                        <h3 onclick="openServiceDetail('${item.id}')" class="text-[13px] sm:text-sm font-bold text-brand-navy leading-snug break-words cursor-pointer hover:text-brand-red transition mb-2 flex-1">
                            ${item.name}
                        </h3>
                        <p class="text-xs sm:text-sm font-extrabold text-brand-red mb-2.5">${item.priceDisplay}</p>
                        <div class="flex flex-col sm:flex-row gap-1.5">
                            <button type="button" onclick="addToCart('${item.id}')" class="w-full py-2 px-2.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-semibold transition">
                                <i class="fa-solid fa-cart-plus mr-1"></i>Thêm giỏ
                            </button>
                            <button type="button" onclick="openServiceDetail('${item.id}')" class="w-full py-2 px-2.5 rounded-lg border border-slate-200 hover:border-brand-navy text-brand-navy text-[11px] sm:text-xs font-semibold transition">
                                Chi tiết
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function filterServicesByCategory(cat) {
            activeCategory = cat;
            document.querySelectorAll('.filter-tab').forEach((btn) => {
                if (btn.getAttribute('data-cat') === cat) {
                    btn.className = 'filter-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-navy text-white transition';
                } else {
                    btn.className = 'filter-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red transition';
                }
            });
            renderProducts();
        }

        document.querySelectorAll('.filter-tab').forEach((btn) => {
            btn.addEventListener('click', () => filterServicesByCategory(btn.getAttribute('data-cat')));
        });

        function resetServiceSearch() {
            activeSearchQuery = '';
            document.getElementById('desktop-search-input').value = '';
            document.getElementById('mobile-search-input').value = '';
            filterServicesByCategory('all');
        }

        function performSearch(query) {
            activeSearchQuery = query || '';
            activeCategory = 'all';
            filterServicesByCategory('all');
            const target = document.getElementById('san-pham-dich-vu');
            if (target) target.scrollIntoView({ behavior: 'smooth' });
        }

        document.getElementById('desktop-search-form').addEventListener('submit', (e) => {
            e.preventDefault();
            performSearch(document.getElementById('desktop-search-input').value);
        });
        document.getElementById('mobile-search-form').addEventListener('submit', (e) => {
            e.preventDefault();
            performSearch(document.getElementById('mobile-search-input').value);
            document.getElementById('mobile-search-bar').classList.add('hidden');
        });

        /* =========================================================================
           6. HIỂN THỊ 9 ẢNH THỰC TẾ TẠI GARA + PHÓNG TO LIGHTBOX
           ========================================================================= */
        function renderGallery() {
            const grid = document.getElementById('gallery-grid');
            grid.innerHTML = workshopPhotos.map((photo, idx) => `
                <figure onclick="openPhotoLightbox(${idx})" class="group relative rounded-xl overflow-hidden border border-slate-200 bg-slate-100 aspect-[4/3] cursor-pointer">
                    <img
                        src="https://drive.google.com/thumbnail?id=${photo.id}&sz=w800"
                        alt="${photo.caption}"
                        onerror="handleDriveImageError(this, '${photo.id}', 'Hinh Anh Gara')"
                        class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                    >
                    <figcaption class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/75 via-black/35 to-transparent p-2.5 sm:p-3">
                        <p class="text-[11px] sm:text-xs font-medium text-white leading-snug">${photo.caption}</p>
                    </figcaption>
                </figure>
            `).join('');
        }

        function openPhotoLightbox(idx) {
            const photo = workshopPhotos[idx];
            if (!photo) return;
            openModal('Hình ảnh thực tế tại Garage Ô Tô Long An', `
                <div class="space-y-3">
                    <img
                        src="https://drive.google.com/thumbnail?id=${photo.id}&sz=w1400"
                        alt="${photo.caption}"
                        onerror="handleDriveImageError(this, '${photo.id}', 'Garage O To Long An')"
                        class="w-full max-h-[65vh] object-contain rounded-xl bg-slate-100"
                    >
                    <p class="text-sm font-semibold text-brand-navy text-center">${photo.caption}</p>
                </div>
            `);
        }

        /* =========================================================================
           7. HIỂN THỊ & LỌC DANH MỤC BÀI VIẾT TIN TỨC TRANG CHỦ
           ========================================================================= */
        function renderNews(cat = 'all') {
            const grid = document.getElementById('news-grid');
            const list = cat === 'all' ? newsArticles : newsArticles.filter(a => a.category === cat);
            grid.innerHTML = list.map((article) => `
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden hover:border-brand-red hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100 cursor-pointer" onclick="openArticleModal('${article.id}')">
                        <img
                            src="https://drive.google.com/thumbnail?id=${article.imgId}&sz=w800"
                            alt="${article.title}"
                            onerror="handleDriveImageError(this, '${article.imgId}', 'Tin Tuc O To')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                        >
                    </div>
                    <div class="p-4 flex flex-col flex-1">
                        <div class="flex items-center justify-between gap-2 text-[11px] text-slate-500 mb-2">
                            <span class="font-semibold text-brand-red">${article.categoryName}</span>
                            <span><i class="fa-regular fa-calendar mr-1"></i>${article.date}</span>
                        </div>
                        <h3 onclick="openArticleModal('${article.id}')" class="text-sm sm:text-base font-bold text-brand-navy leading-snug mb-2 cursor-pointer hover:text-brand-red transition">
                            ${article.title}
                        </h3>
                        <p class="text-xs text-slate-600 leading-relaxed flex-1 mb-3">
                            ${article.excerpt}
                        </p>
                        <button type="button" onclick="openArticleModal('${article.id}')" class="self-start inline-flex items-center gap-1.5 text-xs font-bold text-brand-navy hover:text-brand-red transition">
                            <span>Đọc bài viết</span>
                            <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </button>
                    </div>
                </article>
            `).join('');
        }

        document.querySelectorAll('.news-tab').forEach((tab) => {
            tab.addEventListener('click', () => {
                const selectedCat = tab.getAttribute('data-news-cat');
                document.querySelectorAll('.news-tab').forEach((t) => {
                    if (t.getAttribute('data-news-cat') === selectedCat) {
                        t.className = 'news-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-navy text-white transition';
                    } else {
                        t.className = 'news-tab nav-link-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red transition';
                    }
                });
                renderNews(selectedCat);
            });
        });

        function openArticleModal(id) {
            const art = newsArticles.find(a => a.id === id);
            if (!art) return;
            openModal(art.title, `
                <div class="space-y-4">
                    <div class="flex items-center gap-3 text-xs text-slate-500">
                        <span class="font-semibold text-brand-red">${art.categoryName}</span>
                        <span>•</span>
                        <span>${art.date}</span>
                        <span>•</span>
                        <span>Garage Ô Tô Long An</span>
                    </div>
                    <img
                        src="https://drive.google.com/thumbnail?id=${art.imgId}&sz=w1000"
                        alt="${art.title}"
                        onerror="handleDriveImageError(this, '${art.imgId}', 'Tin Tuc O To')"
                        class="w-full max-h-72 object-cover rounded-xl"
                    >
                    <div class="text-sm text-slate-700 leading-relaxed">${art.content}</div>
                </div>
            `);
        }

        function openServiceDetail(id) {
            const item = serviceProducts.find(p => p.id === id);
            if (!item) return;
            openModal(item.name, `
                <div class="space-y-4">
                    <img
                        src="https://drive.google.com/thumbnail?id=${item.imgId}&sz=w1000"
                        alt="${item.name}"
                        onerror="handleDriveImageError(this, '${item.imgId}', 'Dich Vu O To')"
                        class="w-full max-h-64 object-cover rounded-xl bg-slate-100"
                    >
                    <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-slate-100">
                        <span class="text-xs font-semibold text-slate-500">Danh mục: ${item.categoryLabel}</span>
                        <span class="text-base font-extrabold text-brand-red">${item.priceDisplay}</span>
                    </div>
                    <p class="text-sm text-slate-700 leading-relaxed">${item.desc}</p>
                    <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-xs text-slate-600 space-y-1">
                        <p><strong>Địa chỉ thực hiện:</strong> Garage Ô Tô Long An – 41 Thanh Tịnh, Hòa Khánh, Đà Nẵng</p>
                        <p><strong>Hotline / Zalo hỗ trợ:</strong> <a href="tel:0905507597" class="font-bold text-brand-red">0905.507.597</a></p>
                    </div>
                    <div class="flex flex-wrap gap-2.5 pt-1">
                        <button type="button" onclick="addToCart('${item.id}'); closeModal();" class="flex-1 py-2.5 px-4 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs sm:text-sm font-bold transition">
                            <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ báo giá
                        </button>
                        <a href="#bao-gia-form" onclick="selectServiceInForm('${item.categoryLabel}'); closeModal();" class="flex-1 py-2.5 px-4 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-xs sm:text-sm font-bold text-center transition">
                            Đặt lịch ngay
                        </a>
                    </div>
                </div>
            `);
        }

        /* =========================================================================
           8. GIỎ HÀNG DỊCH VỤ BÁO GIÁ
           ========================================================================= */
        let cart = [];

        function formatVND(num) {
            return num.toLocaleString('vi-VN') + 'đ';
        }

        function addToCart(productId) {
            const prod = serviceProducts.find(p => p.id === productId);
            if (!prod) return;
            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...prod, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${prod.name}" vào giỏ báo giá.`);
        }

        function changeCartQty(productId, delta) {
            const idx = cart.findIndex(c => c.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            document.getElementById('cart-count').textContent = totalQty;

            const container = document.getElementById('cart-items-container');
            const totalEl = document.getElementById('cart-total');

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="py-12 text-center text-slate-400">
                        <i class="fa-solid fa-cart-shopping text-3xl mb-3"></i>
                        <p class="text-sm font-medium text-slate-600">Chưa có dịch vụ nào trong giỏ.</p>
                        <p class="text-xs text-slate-400 mt-1">Chọn dịch vụ bạn quan tâm để nhận báo giá nhanh.</p>
                    </div>
                `;
                totalEl.textContent = '0đ';
                return;
            }

            let sumPrice = 0;
            let hasQuoteOnly = false;

            container.innerHTML = cart.map((item) => {
                if (item.price > 0) {
                    sumPrice += item.price * item.qty;
                } else {
                    hasQuoteOnly = true;
                }
                return `
                    <div class="flex gap-3 p-2.5 rounded-xl border border-slate-200 bg-white">
                        <img
                            src="https://drive.google.com/thumbnail?id=${item.imgId}&sz=w200"
                            alt="${item.name}"
                            onerror="handleDriveImageError(this, '${item.imgId}', 'DV')"
                            class="w-16 h-16 rounded-lg object-cover shrink-0 bg-slate-100"
                        >
                        <div class="flex-1 min-w-0">
                            <h4 class="text-xs font-bold text-brand-navy leading-snug break-words">${item.name}</h4>
                            <p class="text-xs font-bold text-brand-red mt-1">${item.priceDisplay}</p>
                            <div class="flex items-center gap-2 mt-2">
                                <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-200 text-xs font-bold hover:bg-slate-100">-</button>
                                <span class="text-xs font-semibold">${item.qty}</span>
                                <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-200 text-xs font-bold hover:bg-slate-100">+</button>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');

            if (sumPrice > 0 && hasQuoteOnly) {
                totalEl.textContent = formatVND(sumPrice) + ' + hạng mục báo giá';
            } else if (sumPrice > 0) {
                totalEl.textContent = formatVND(sumPrice);
            } else {
                totalEl.textContent = 'Báo giá sau kiểm tra';
            }
        }

        const cartOverlay = document.getElementById('cart-overlay');
        const cartDrawer = document.getElementById('cart-drawer');

        function openCartDrawer() {
            cartOverlay.classList.remove('hidden');
            requestAnimationFrame(() => {
                cartOverlay.classList.remove('opacity-0');
                cartDrawer.classList.remove('translate-x-full');
            });
        }
        function closeCartDrawer() {
            cartOverlay.classList.add('opacity-0');
            cartDrawer.classList.add('translate-x-full');
            setTimeout(() => cartOverlay.classList.add('hidden'), 220);
        }

        document.getElementById('cart-open-btn').addEventListener('click', openCartDrawer);
        document.getElementById('cart-close-btn').addEventListener('click', closeCartDrawer);
        cartOverlay.addEventListener('click', closeCartDrawer);

        document.getElementById('cart-checkout-btn').addEventListener('click', () => {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 dịch vụ để gửi yêu cầu.');
                return;
            }
            const summary = cart.map(c => `- ${c.name} (x${c.qty})`).join('\n');
            document.getElementById('q-note').value = 'Danh sách dịch vụ cần báo giá:\n' + summary;
            closeCartDrawer();
            document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã chuyển danh sách dịch vụ xuống form báo giá!');
        });

        /* =========================================================================
           9. FORM YÊU CẦU TƯ VẤN & BÁO GIÁ
           ========================================================================= */
        function selectServiceInForm(serviceName) {
            const sel = document.getElementById('q-service');
            for (let i = 0; i < sel.options.length; i++) {
                if (sel.options[i].value.toLowerCase().includes(serviceName.toLowerCase()) ||
                    serviceName.toLowerCase().includes(sel.options[i].value.toLowerCase())) {
                    sel.selectedIndex = i;
                    break;
                }
            }
        }

        document.getElementById('quote-request-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const name = document.getElementById('q-name').value.trim();
            const phone = document.getElementById('q-phone').value.trim();
            const car = document.getElementById('q-car').value.trim() || 'Chưa cung cấp';
            const service = document.getElementById('q-service').value;

            openModal('Gửi yêu cầu báo giá thành công', `
                <div class="text-center space-y-3 py-2">
                    <div class="w-14 h-14 rounded-full bg-green-100 text-green-600 flex items-center justify-center mx-auto text-2xl">
                        <i class="fa-solid fa-check"></i>
                    </div>
                    <h4 class="text-base font-bold text-brand-navy">Cảm ơn quý khách ${name}!</h4>
                    <p class="text-sm text-slate-600">
                        Garage Ô Tô Long An đã tiếp nhận yêu cầu <strong>${service}</strong> cho dòng xe <strong>${car}</strong>. Kỹ thuật viên sẽ liên hệ qua số <strong>${phone}</strong> trong vòng 15 phút.
                    </p>
                    <p class="text-xs text-slate-500">Trường hợp cần cứu hộ khẩn cấp 24/7, vui lòng gọi ngay <a href="tel:0905507597" class="font-bold text-brand-red">0905.507.597</a>.</p>
                    <button type="button" onclick="closeModal()" class="mt-2 px-6 py-2.5 rounded-lg bg-brand-navy text-white text-xs font-bold hover:bg-brand-red transition">Đóng lại</button>
                </div>
            `);

            e.target.reset();
            cart = [];
            updateCartUI();
        });

        /* =========================================================================
           10. MENU ĐIỆN THOẠI, TÌM KIẾM ĐIỆN THOẠI, MODAL & TOAST
           ========================================================================= */
        const mobileDrawerOverlay = document.getElementById('mobile-drawer-overlay');
        const mobileDrawer = document.getElementById('mobile-drawer');

        function openMobileDrawer() {
            mobileDrawerOverlay.classList.remove('hidden');
            requestAnimationFrame(() => {
                mobileDrawerOverlay.classList.remove('opacity-0');
                mobileDrawer.classList.remove('-translate-x-full');
            });
        }
        function closeMobileDrawer() {
            mobileDrawerOverlay.classList.add('opacity-0');
            mobileDrawer.classList.add('-translate-x-full');
            setTimeout(() => mobileDrawerOverlay.classList.add('hidden'), 220);
        }

        document.getElementById('mobile-menu-toggle').addEventListener('click', openMobileDrawer);
        document.getElementById('mobile-drawer-close').addEventListener('click', closeMobileDrawer);
        mobileDrawerOverlay.addEventListener('click', closeMobileDrawer);

        document.getElementById('mobile-subservice-btn').addEventListener('click', () => {
            document.getElementById('mobile-subservice-list').classList.toggle('hidden');
            document.getElementById('mobile-subservice-icon').classList.toggle('rotate-180');
        });

        document.getElementById('mobile-search-toggle').addEventListener('click', () => {
            const bar = document.getElementById('mobile-search-bar');
            bar.classList.toggle('hidden');
            if (!bar.classList.contains('hidden')) {
                document.getElementById('mobile-search-input').focus();
            }
        });

        const modalBackdrop = document.getElementById('modal-backdrop');
        function openModal(title, htmlContent) {
            document.getElementById('modal-title').textContent = title;
            document.getElementById('modal-body').innerHTML = htmlContent;
            modalBackdrop.classList.remove('hidden');
            modalBackdrop.classList.add('flex');
        }
        function closeModal() {
            modalBackdrop.classList.add('hidden');
            modalBackdrop.classList.remove('flex');
        }
        document.getElementById('modal-close-btn').addEventListener('click', closeModal);
        modalBackdrop.addEventListener('click', (e) => {
            if (e.target === modalBackdrop) closeModal();
        });

        let toastTimer = null;
        function showToast(msg) {
            const toast = document.getElementById('toast-box');
            document.getElementById('toast-message').textContent = msg;
            toast.classList.remove('hidden');
            toast.classList.add('flex');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add('hidden');
                toast.classList.remove('flex');
            }, 2800);
        }

        /* =========================================================================
           11. KHỞI TẠO TOÀN BỘ DỮ LIỆU KHI TẢI TRANG
           ========================================================================= */
        window.addEventListener('DOMContentLoaded', () => {
            renderProducts();
            renderGallery();
            renderNews('all');
            updateCartUI();
            resetSliderTimer();
        });
    </script>
</body>
</html>
