<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
    <title>Quảng Cáo Nội Ngoại Thất Tiến Triển | quangcaotientrien.com</title>
    <meta name="description" content="Quảng Cáo Nội Ngoại Thất Tiến Triển - Chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn, LED ma trận, Neon Sign, mặt dựng Alu, vách CNC tại 398 Nguyễn Lương Bằng, Liên Chiểu, Đà Nẵng. Hotline: 0965.971.567.">

    <!-- Meta Open Graph & Thumbnail chia sẻ link (Zalo, Facebook, Messenger) lấy ảnh Logo -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="Quảng Cáo Nội Ngoại Thất Tiến Triển">
    <meta property="og:url" content="https://quangcaotientrien.com/">
    <meta property="og:title" content="Quảng Cáo Nội Ngoại Thất Tiến Triển - Thi Công Bảng Hiệu Chuyên Nghiệp Đà Nẵng">
    <meta property="og:description" content="Chuyên bảng hiệu chữ nổi, hộp đèn, đèn LED, mặt dựng Alu, trang trí nội ngoại thất tại 398 Nguyễn Lương Bằng, Liên Chiểu, Đà Nẵng. Hotline: 0965.971.567.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1RtKDYFlw4h3RDoKqHvR2DZDUuLNaCTBP&sz=w1200">
    <meta property="og:image:secure_url" content="https://drive.google.com/thumbnail?id=1RtKDYFlw4h3RDoKqHvR2DZDUuLNaCTBP&sz=w1200">
    <meta property="og:image:alt" content="Logo Quảng Cáo Nội Ngoại Thất Tiến Triển">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Quảng Cáo Nội Ngoại Thất Tiến Triển - quangcaotientrien.com">
    <meta name="twitter:description" content="Thi công bảng hiệu quảng cáo, nội ngoại thất uy tín tại Đà Nẵng - Hotline: 0965.971.567">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1RtKDYFlw4h3RDoKqHvR2DZDUuLNaCTBP&sz=w1200">
    <link rel="icon" href="https://drive.google.com/thumbnail?id=1RtKDYFlw4h3RDoKqHvR2DZDUuLNaCTBP&sz=w256" type="image/png">

    <!-- Font Inter & Tailwind CSS CDN -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình bảng màu chuẩn theo tông màu thương hiệu Quảng Cáo Tiến Triển -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#0B3D91',     // Xanh dương đậm chủ đạo thương hiệu
                            dark: '#072761',        // Xanh navy trầm sang trọng
                            light: '#EBF2FC',       // Xanh nhạt nền nhẹ
                            accent: '#D62828',      // Đỏ nhấn chuẩn bảng hiệu & giá khuyến mãi Flatsome
                            gold: '#F59E0B',        // Vàng đồng điểm nhấn chữ nổi
                        }
                    }
                }
            }
        };
    </script>

    <style>
        /* Đảm bảo box-sizing chuẩn và chống tràn viền ngang tuyệt đối trên mọi màn hình */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html {
            scroll-behavior: smooth;
            overflow-x: hidden;
            width: 100%;
        }
        body {
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            overflow-x: hidden;
            width: 100%;
            margin: 0;
            padding: 0;
            background-color: #F8FAFC;
            color: #1E293B;
        }

        /* Chiều ngang giao diện trên máy tính đúng 98% kích thước màn hình */
        .site-container {
            width: 98%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
        }
        @media (max-width: 767px) {
            .site-container {
                width: 100%;
                padding-left: 10px;
                padding-right: 10px;
            }
        }

        /* Thanh điều hướng danh mục chuẩn Flatsome: 1 hàng gọn đẹp, không xuống dòng trong tên danh mục */
        .desktop-nav-list {
            display: flex;
            align-items: center;
            justify-content: center;
            flex-wrap: nowrap;
            gap: 2px;
        }
        .desktop-nav-link {
            white-space: nowrap;
            font-size: 12.5px;
            font-weight: 700;
            letter-spacing: 0.01em;
            padding: 11px 11px;
            transition: color 0.2s ease, background-color 0.2s ease;
        }
        @media (min-width: 1280px) {
            .desktop-nav-link {
                font-size: 13px;
                padding: 11px 15px;
            }
        }

        /* Dropdown menu chuẩn Flatsome */
        .nav-dropdown-parent {
            position: relative;
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .nav-dropdown-parent:hover .nav-dropdown-menu,
        .nav-dropdown-parent:focus-within .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* ==============================================================
           BANNER TỰ TRƯỢT CHUẨN TỶ LỆ:
           - Điện thoại: 300 x 250 px (tỷ lệ 6:5)
           - Máy tính: 1920 x 1000 px (tỷ lệ 48:25)
           Đảm bảo 2 banner kích thước bằng nhau, chữ nằm trọn trong vùng an toàn
           ============================================================== */
        .banner-viewport {
            position: relative;
            width: 100%;
            overflow: hidden;
            aspect-ratio: 300 / 250;
            max-width: 100%;
            border-radius: 10px;
            background-color: #072761;
        }
        @media (min-width: 768px) {
            .banner-viewport {
                aspect-ratio: 1920 / 1000;
                border-radius: 12px;
            }
        }

        .banner-track {
            display: flex;
            width: 200%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }
        .banner-slide {
            width: 50%;
            height: 100%;
            position: relative;
            flex-shrink: 0;
            overflow: hidden;
        }

        /* Vùng an toàn cho nội dung chữ trong banner: cách xa cả 4 viền trên mọi thiết bị */
        .banner-safe-content {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            padding: 24px 36px 34px 36px;
        }
        @media (min-width: 640px) {
            .banner-safe-content {
                padding: 36px 56px 44px 56px;
            }
        }
        @media (min-width: 768px) {
            .banner-safe-content {
                padding: 48px 72px;
            }
        }
        @media (min-width: 1280px) {
            .banner-safe-content {
                padding: 64px 110px;
            }
        }

        /* Tiêu đề Section chuẩn Flatsome UXBuilder */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #E2E8F0;
            padding-bottom: 10px;
            margin-bottom: 18px;
        }
        .flatsome-section-title h2 {
            position: relative;
            display: inline-block;
            font-size: 16px;
            font-weight: 800;
            color: #0B3D91;
            text-transform: uppercase;
            letter-spacing: 0.02em;
            margin: 0;
            padding-bottom: 10px;
            margin-bottom: -12px;
            border-bottom: 2px solid #D62828;
        }
        @media (min-width: 768px) {
            .flatsome-section-title h2 {
                font-size: 19px;
            }
        }

        /* Thẻ sản phẩm chuẩn Flatsome */
        .flatsome-product-card {
            background: #FFFFFF;
            border: 1px solid #E2E8F0;
            border-radius: 8px;
            overflow: hidden;
            transition: box-shadow 0.25s ease, transform 0.25s ease;
            display: flex;
            flex-direction: column;
            height: 100%;
        }
        .flatsome-product-card:hover {
            box-shadow: 0 10px 25px -5px rgba(11, 61, 145, 0.12);
            transform: translateY(-2px);
        }
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 5;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            background-color: #D62828;
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(214, 40, 40, 0.35);
            line-height: 1;
        }

        /* Thanh cuộn ngang danh mục nhanh trên điện thoại */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Hiệu ứng nhịp nhẹ cho nút liên hệ nổi bật */
        @keyframes pulseRing {
            0% { transform: scale(1); opacity: 0.7; }
            100% { transform: scale(1.45); opacity: 0; }
        }
        .floating-pulse::before {
            content: '';
            position: absolute;
            inset: 0;
            border-radius: 9999px;
            background: inherit;
            z-index: -1;
            animation: pulseRing 2s cubic-bezier(0.24, 0, 0.38, 1) infinite;
        }
    </style>
</head>
<body class="antialiased text-slate-800 bg-slate-50">

    <!-- ================================================================
         HEADER CHUẨN FLATSOME (2 HÀNG):
         - Hàng trên: Logo nhỏ gọn + Thanh tìm kiếm + Giỏ hàng (Không nút gọi ngay)
         - Hàng dưới: Thanh danh mục viết liền trên 1 hàng, không xuống dòng
         ================================================================ -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- Hàng trên: Logo, Tìm kiếm, Giỏ hàng -->
        <div class="site-container py-2.5 md:py-3">
            <div class="flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại + Logo nhỏ gọn -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden p-2 rounded-lg text-brand-primary hover:bg-brand-light transition">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 group">
                        <img
                            src="https://drive.google.com/thumbnail?id=1RtKDYFlw4h3RDoKqHvR2DZDUuLNaCTBP&sz=w400"
                            alt="Logo Quảng Cáo Nội Ngoại Thất Tiến Triển"
                            onerror="imgFallback(this, '1RtKDYFlw4h3RDoKqHvR2DZDUuLNaCTBP', 'TIẾN TRIỂN')"
                            class="h-9 sm:h-10 md:h-11 w-auto max-w-[120px] object-contain rounded"
                        >
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-[13px] md:text-[15px] font-extrabold text-brand-primary tracking-tight">TIẾN TRIỂN</span>
                            <span class="text-[10px] font-medium text-slate-500">Quảng Cáo Nội Ngoại Thất</span>
                        </div>
                    </a>
                </div>

                <!-- Ô tìm kiếm ở giữa -->
                <div class="flex-1 max-w-xl min-w-0">
                    <form id="headerSearchForm" class="relative flex items-center w-full">
                        <input
                            id="searchInput"
                            type="text"
                            placeholder="Tìm bảng hiệu, hộp đèn, chữ nổi, alu..."
                            class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-100 border border-slate-200 rounded-full focus:outline-none focus:bg-white focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/15 transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 md:w-8 md:h-8 flex items-center justify-center rounded-full bg-brand-primary text-white hover:bg-brand-dark transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
                            </svg>
                        </button>
                    </form>
                </div>

                <!-- Nút giỏ hàng chuẩn Flatsome bên phải -->
                <div class="flex items-center shrink-0">
                    <button id="cartOpenBtn" type="button" class="relative flex items-center gap-2 px-2.5 sm:px-3.5 py-2 rounded-full border border-slate-200 hover:border-brand-primary hover:bg-brand-light/60 transition">
                        <span class="hidden md:inline text-xs font-semibold text-slate-700">Giỏ hàng</span>
                        <span class="relative inline-flex items-center justify-center text-brand-primary">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                            </svg>
                            <span id="cartCountBadge" class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-brand-accent text-white text-[10px] font-bold flex items-center justify-center">0</span>
                        </span>
                    </button>
                </div>
            </div>
        </div>

        <!-- Hàng dưới (Máy tính): Danh mục viết liền trên 1 hàng, chữ nhỏ gọn chuẩn Flatsome -->
        <nav class="hidden lg:block bg-brand-primary text-white border-t border-brand-dark/30">
            <div class="site-container">
                <ul class="desktop-nav-list">
                    <li>
                        <a href="#trang-chu" class="desktop-nav-link block hover:bg-brand-dark rounded">TRANG CHỦ</a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="desktop-nav-link block hover:bg-brand-dark rounded">GIỚI THIỆU</a>
                    </li>

                    <!-- Dropdown Dịch vụ / Loại bảng hiệu -->
                    <li class="nav-dropdown-parent">
                        <a href="#dich-vu" class="desktop-nav-link flex items-center gap-1 hover:bg-brand-dark rounded">
                            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-[280px] bg-white text-slate-700 shadow-xl rounded-b-lg border border-slate-200 py-2 z-50">
                            <a href="#cat-chu-noi" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-primary border-b border-slate-100">Bảng hiệu chữ nổi</a>
                            <a href="#cat-hop-den" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-primary border-b border-slate-100">Bảng hiệu hộp đèn</a>
                            <a href="#cat-den-led" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-primary border-b border-slate-100">Bảng hiệu đèn LED & Điện tử</a>
                            <a href="#cat-mat-dung" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-primary border-b border-slate-100">Mặt dựng & Trang trí nội ngoại thất</a>
                            <a href="#cat-nganh-nghe" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-primary">Dịch vụ theo ngành nghề</a>
                        </div>
                    </li>

                    <!-- Dropdown Dự án đã làm -->
                    <li class="nav-dropdown-parent">
                        <a href="#du-an" class="desktop-nav-link flex items-center gap-1 hover:bg-brand-dark rounded">
                            <span>DỰ ÁN ĐÃ LÀM</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-[260px] bg-white text-slate-700 shadow-xl rounded-b-lg border border-slate-200 py-2 z-50">
                            <a href="#du-an" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-primary border-b border-slate-100">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                            <a href="#du-an" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-primary border-b border-slate-100">Hộp đèn / LED vẫy</a>
                            <a href="#du-an" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-primary border-b border-slate-100">Backdrop lễ tân / Văn phòng</a>
                            <a href="#du-an" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-primary">Chữ nổi nghệ thuật / Neon Sign</a>
                        </div>
                    </li>

                    <li>
                        <a href="#bang-gia" class="desktop-nav-link block hover:bg-brand-dark rounded">BẢNG GIÁ</a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="desktop-nav-link block hover:bg-brand-dark rounded">TIN TỨC</a>
                    </li>
                    <li>
                        <a href="#lien-he" class="desktop-nav-link block hover:bg-brand-dark rounded">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn ngang nhanh tối ưu cho điện thoại -->
        <div class="lg:hidden bg-brand-primary text-white border-t border-brand-dark/30">
            <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-1.5 gap-1">
                <a href="#trang-chu" class="shrink-0 whitespace-nowrap text-[11px] font-bold px-2.5 py-1.5 rounded bg-brand-dark/60">TRANG CHỦ</a>
                <a href="#gioi-thieu" class="shrink-0 whitespace-nowrap text-[11px] font-bold px-2.5 py-1.5 rounded hover:bg-brand-dark">GIỚI THIỆU</a>
                <a href="#cat-chu-noi" class="shrink-0 whitespace-nowrap text-[11px] font-bold px-2.5 py-1.5 rounded hover:bg-brand-dark">CHỮ NỔI</a>
                <a href="#cat-hop-den" class="shrink-0 whitespace-nowrap text-[11px] font-bold px-2.5 py-1.5 rounded hover:bg-brand-dark">HỘP ĐÈN</a>
                <a href="#cat-den-led" class="shrink-0 whitespace-nowrap text-[11px] font-bold px-2.5 py-1.5 rounded hover:bg-brand-dark">ĐÈN LED</a>
                <a href="#cat-mat-dung" class="shrink-0 whitespace-nowrap text-[11px] font-bold px-2.5 py-1.5 rounded hover:bg-brand-dark">MẶT DỰNG ALU</a>
                <a href="#cat-nganh-nghe" class="shrink-0 whitespace-nowrap text-[11px] font-bold px-2.5 py-1.5 rounded hover:bg-brand-dark">THEO NGÀNH</a>
                <a href="#du-an" class="shrink-0 whitespace-nowrap text-[11px] font-bold px-2.5 py-1.5 rounded hover:bg-brand-dark">DỰ ÁN</a>
                <a href="#bang-gia" class="shrink-0 whitespace-nowrap text-[11px] font-bold px-2.5 py-1.5 rounded hover:bg-brand-dark">BẢNG GIÁ</a>
                <a href="#tin-tuc" class="shrink-0 whitespace-nowrap text-[11px] font-bold px-2.5 py-1.5 rounded hover:bg-brand-dark">TIN TỨC</a>
                <a href="#lien-he" class="shrink-0 whitespace-nowrap text-[11px] font-bold px-2.5 py-1.5 rounded hover:bg-brand-dark">LIÊN HỆ</a>
            </div>
        </div>
    </header>

    <!-- ================================================================
         MENU TRƯỢT TRÊN ĐIỆN THOẠI (OFF-CANVAS CHUẨN FLATSOME)
         ================================================================ -->
    <div id="mobileDrawerOverlay" class="fixed inset-0 bg-slate-900/60 z-50 hidden opacity-0 transition-opacity duration-200"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 bottom-0 w-[290px] max-w-[85vw] bg-white z-50 -translate-x-full transition-transform duration-250 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand-primary text-white">
            <span class="font-bold text-sm uppercase tracking-wide">Danh Mục Trang Web</span>
            <button id="mobileMenuClose" type="button" aria-label="Đóng menu" class="p-1.5 rounded hover:bg-brand-dark">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-sm">
            <a href="#trang-chu" class="mobile-nav-item block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">TRANG CHỦ</a>
            <a href="#gioi-thieu" class="mobile-nav-item block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">GIỚI THIỆU</a>

            <!-- Nhóm Dịch vụ / Loại bảng hiệu -->
            <div>
                <button type="button" onclick="toggleMobileSub('subDichVu')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">
                    <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                    <svg class="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
                    </svg>
                </button>
                <div id="subDichVu" class="bg-slate-50 pl-6 pr-4 py-1 space-y-1 text-xs">
                    <a href="#cat-chu-noi" class="mobile-nav-item block py-2 text-slate-700 hover:text-brand-primary font-medium">• Bảng hiệu chữ nổi</a>
                    <a href="#cat-hop-den" class="mobile-nav-item block py-2 text-slate-700 hover:text-brand-primary font-medium">• Bảng hiệu hộp đèn</a>
                    <a href="#cat-den-led" class="mobile-nav-item block py-2 text-slate-700 hover:text-brand-primary font-medium">• Bảng hiệu đèn LED & Điện tử</a>
                    <a href="#cat-mat-dung" class="mobile-nav-item block py-2 text-slate-700 hover:text-brand-primary font-medium">• Mặt dựng & Trang trí nội ngoại thất</a>
                    <a href="#cat-nganh-nghe" class="mobile-nav-item block py-2 text-slate-700 hover:text-brand-primary font-medium">• Dịch vụ theo ngành nghề</a>
                </div>
            </div>

            <a href="#du-an" class="mobile-nav-item block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">DỰ ÁN ĐÃ LÀM</a>
            <a href="#bang-gia" class="mobile-nav-item block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">BẢNG GIÁ</a>
            <a href="#tin-tuc" class="mobile-nav-item block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">TIN TỨC</a>
            <a href="#lien-he" class="mobile-nav-item block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">LIÊN HỆ</a>
        </div>
        <div class="p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
            <p class="font-bold text-brand-primary">quangcaotientrien.com</p>
            <p>398 Nguyễn Lương Bằng, Liên Chiểu, Đà Nẵng</p>
            <p class="font-semibold text-brand-accent">Hotline / Zalo: 0965.971.567</p>
        </div>
    </aside>

    <!-- ================================================================
         NỘI DUNG CHÍNH TRANG CHỦ
         ================================================================ -->
    <main id="trang-chu" class="w-full pb-14">

        <!-- ============================================================
             SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY / SLIDE)
             - Máy tính: tỷ lệ chuẩn 1920 x 1000 px
             - Điện thoại: tỷ lệ chuẩn 300 x 250 px
             - Chữ nổi bật, cách xa viền, không bị thiếu chữ trên mọi màn hình
             ============================================================ -->
        <section class="site-container pt-3 md:pt-4">
            <div id="heroBannerViewport" class="banner-viewport shadow-md">
                <div id="heroBannerTrack" class="banner-track">

                    <!-- BANNER 1 -->
                    <div class="banner-slide" style="background: linear-gradient(125deg, #061D48 0%, #0B3D91 55%, #1657B8 100%);">
                        <!-- Ảnh nền công trình mờ nhẹ hòa quyện -->
                        <img
                            src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w1600"
                            alt="Thi công bảng hiệu mặt tiền Quảng Cáo Tiến Triển"
                            onerror="imgFallback(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'BANNER')"
                            class="absolute inset-0 w-full h-full object-cover opacity-20 mix-blend-luminosity pointer-events-none"
                        >
                        <!-- Lớp phủ tăng độ tương phản cho chữ -->
                        <div class="absolute inset-0 bg-gradient-to-r from-[#05183B]/92 via-[#092E70]/75 to-[#0B3D91]/50 pointer-events-none"></div>

                        <!-- Nội dung nằm trọn trong vùng an toàn cách xa 4 viền -->
                        <div class="banner-safe-content">
                            <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center">
                                <div class="md:col-span-7 text-white text-left space-y-2 sm:space-y-3 md:space-y-4">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300">
                                        QUẢNG CÁO NỘI NGOẠI THẤT TIẾN TRIỂN
                                    </p>
                                    <h1 class="text-[17px] leading-[1.25] sm:text-2xl md:text-3xl lg:text-5xl font-extrabold text-white drop-shadow">
                                        THIẾT KẾ &amp; THI CÔNG BẢNG HIỆU CHUYÊN NGHIỆP
                                    </h1>
                                    <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-blue-100 leading-relaxed max-w-2xl">
                                        Chữ nổi Mica, Inox 304, Hộp đèn hút nổi, Mặt dựng Alu &amp; Nội ngoại thất trọn gói trực tiếp tại xưởng Đà Nẵng.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#bao-gia-nhanh" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-accent hover:bg-red-700 text-white text-[11px] sm:text-xs md:text-sm font-bold shadow-lg transition">
                                            Nhận Báo Giá Ngay
                                        </a>
                                        <a href="#dich-vu" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold transition">
                                            Xem Mẫu Bảng Hiệu
                                        </a>
                                    </div>
                                </div>

                                <!-- Khung ảnh sản phẩm thực tế đặt gọn trong vùng an toàn trên máy tính -->
                                <div class="hidden md:flex md:col-span-5 justify-end">
                                    <div class="w-full max-w-[440px] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-slate-900/40 aspect-[4/3]">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w1000"
                                            alt="Chữ nổi mica vàng, viền inox vàng gương"
                                            onerror="imgFallback(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'CHỮ NỔI')"
                                            class="w-full h-full object-cover"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 -->
                    <div class="banner-slide" style="background: linear-gradient(125deg, #1E1B4B 0%, #0F2C59 50%, #7F1D1D 100%);">
                        <img
                            src="https://drive.google.com/thumbnail?id=1USMMiH87hI6eHzomjhOg3mscwjYdpV3t&sz=w1600"
                            alt="Màn hình LED và đèn Neon Sign nghệ thuật"
                            onerror="imgFallback(this, '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t', 'BANNER LED')"
                            class="absolute inset-0 w-full h-full object-cover opacity-20 mix-blend-luminosity pointer-events-none"
                        >
                        <div class="absolute inset-0 bg-gradient-to-r from-[#0B1C3D]/92 via-[#0F2C59]/78 to-[#5E1414]/55 pointer-events-none"></div>

                        <!-- Nội dung nằm trọn trong vùng an toàn cách xa 4 viền -->
                        <div class="banner-safe-content">
                            <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center">
                                <div class="md:col-span-7 text-white text-left space-y-2 sm:space-y-3 md:space-y-4">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300">
                                        ƯU ĐÃI THIẾT KẾ 3D MIỄN PHÍ TẠI ĐÀ NẴNG
                                    </p>
                                    <h2 class="text-[17px] leading-[1.25] sm:text-2xl md:text-3xl lg:text-5xl font-extrabold text-white drop-shadow">
                                        BẢNG HIỆU LED, NEON SIGN &amp; NỘI NGOẠI THẤT
                                    </h2>
                                    <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-relaxed max-w-2xl">
                                        Thi công nhanh chuẩn kỹ thuật, vật tư chính hãng, bảo hành dài hạn. Khảo sát tận nơi — Hotline 0965.971.567.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#du-an" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-amber-500 hover:bg-amber-600 text-slate-950 text-[11px] sm:text-xs md:text-sm font-extrabold shadow-lg transition">
                                            Xem Dự Án Đã Làm
                                        </a>
                                        <a href="#bang-gia" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold transition">
                                            Tham Khảo Bảng Giá
                                        </a>
                                    </div>
                                </div>

                                <div class="hidden md:flex md:col-span-5 justify-end">
                                    <div class="w-full max-w-[440px] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-slate-900/40 aspect-[4/3]">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w1000"
                                            alt="Thi công đèn Neon Sign LED"
                                            onerror="imgFallback(this, '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z', 'NEON SIGN')"
                                            class="w-full h-full object-cover"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút chuyển trái/phải gọn sát mép không đè chữ -->
                <button id="bannerPrev" type="button" aria-label="Banner trước" class="absolute left-2 md:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M15 19l-7-7 7-7"/>
                    </svg>
                </button>
                <button id="bannerNext" type="button" aria-label="Banner tiếp theo" class="absolute right-2 md:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7"/>
                    </svg>
                </button>

                <!-- Dấu chấm chỉ báo trang banner -->
                <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" data-slide="0" aria-label="Xem banner 1" class="banner-dot w-6 h-2 rounded-full bg-white transition-all"></button>
                    <button type="button" data-slide="1" aria-label="Xem banner 2" class="banner-dot w-2.5 h-2 rounded-full bg-white/50 transition-all"></button>
                </div>
            </div>
        </section>

        <!-- Khu vực hiển thị kết quả tìm kiếm (chỉ hiện khi người dùng tìm kiếm) -->
        <section id="searchResultSection" class="site-container pt-6 hidden">
            <div class="bg-white border border-brand-primary/25 rounded-xl p-4 md:p-5 shadow-sm">
                <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-200 pb-3 mb-4">
                    <h2 id="searchResultTitle" class="text-sm md:text-base font-bold text-brand-primary">Kết quả tìm kiếm</h2>
                    <button id="clearSearchBtn" type="button" class="text-xs font-semibold text-brand-accent hover:underline">Xóa tìm kiếm</button>
                </div>
                <div id="searchResultGrid" class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-4 md:gap-5"></div>
            </div>
        </section>

        <!-- ============================================================
             SECTION 2: GIỚI THIỆU (Cấu trúc 2 cột dễ dựng UXBuilder)
             ============================================================ -->
        <section id="gioi-thieu" class="site-container pt-8 md:pt-10 scroll-mt-28">
            <div class="bg-white rounded-xl border border-slate-200 p-4 sm:p-6 md:p-8 shadow-sm">
                <div class="flatsome-section-title">
                    <h2>GIỚI THIỆU QUẢNG CÁO NỘI NGOẠI THẤT TIẾN TRIỂN</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-7 space-y-3 text-xs sm:text-sm text-slate-600 leading-relaxed">
                        <p class="text-slate-800 font-semibold text-sm sm:text-base">
                            Đơn vị thiết kế, gia công và thi công bảng hiệu quảng cáo &amp; trang trí nội ngoại thất trực tiếp tại Liên Chiểu, Đà Nẵng.
                        </p>
                        <p>
                            Với xưởng sản xuất trang bị máy cắt CNC, Laser hiện đại cùng đội ngũ thợ cơ khí quảng cáo giàu kinh nghiệm, <strong class="text-brand-primary">Quảng Cáo Nội Ngoại Thất Tiến Triển</strong> mang đến các giải pháp nhận diện thương hiệu sắc nét, bền bỉ trước thời tiết khắc nghiệt miền Trung với mức giá tận xưởng.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
                            <div class="bg-slate-50 border border-slate-200 rounded-lg p-3 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-brand-primary">100%</div>
                                <div class="text-[11px] text-slate-600 mt-0.5">Gia công tại xưởng</div>
                            </div>
                            <div class="bg-slate-50 border border-slate-200 rounded-lg p-3 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-brand-primary">Miễn phí</div>
                                <div class="text-[11px] text-slate-600 mt-0.5">Khảo sát &amp; thiết kế</div>
                            </div>
                            <div class="bg-slate-50 border border-slate-200 rounded-lg p-3 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-brand-primary">Đúng hẹn</div>
                                <div class="text-[11px] text-slate-600 mt-0.5">Thi công nhanh gọn</div>
                            </div>
                            <div class="bg-slate-50 border border-slate-200 rounded-lg p-3 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-brand-primary">12–24T</div>
                                <div class="text-[11px] text-slate-600 mt-0.5">Bảo hành chu đáo</div>
                            </div>
                        </div>
                    </div>
                    <div class="lg:col-span-5">
                        <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[16/10] bg-slate-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w1000"
                                alt="Thi công mặt dựng Alu Quảng Cáo Tiến Triển Đà Nẵng"
                                onerror="imgFallback(this, '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN', 'TIẾN TRIỂN')"
                                class="w-full h-full object-cover"
                            >
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ============================================================
             SECTION 3: DỊCH VỤ / LOẠI BẢNG HIỆU (CHUẨN LƯỚI SẢN PHẨM FLATSOME)
             - Chia 2 cột trên điện thoại, 3-4 cột trên máy tính
             - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền hay thiếu chữ
             - % giảm giá tròn góc trái trên, giá gạch ngang & giá sale chuẩn Flatsome
             ============================================================ -->
        <div id="dich-vu" class="scroll-mt-28">

            <!-- 3.1 BẢNG HIỆU CHỮ NỔI -->
            <section id="cat-chu-noi" class="site-container pt-8 md:pt-10 scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2>BẢNG HIỆU CHỮ NỔI</h2>
                    <a href="#bao-gia-nhanh" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">Tư vấn mẫu &rarr;</a>
                </div>
                <div id="grid-chu-noi" class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-4 md:gap-5"></div>
            </section>

            <!-- 3.2 BẢNG HIỆU HỘP ĐÈN -->
            <section id="cat-hop-den" class="site-container pt-8 md:pt-10 scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2>BẢNG HIỆU HỘP ĐÈN</h2>
                    <a href="#bao-gia-nhanh" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">Tư vấn mẫu &rarr;</a>
                </div>
                <div id="grid-hop-den" class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-4 md:gap-5"></div>
            </section>

            <!-- 3.3 BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ -->
            <section id="cat-den-led" class="site-container pt-8 md:pt-10 scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2>BẢNG HIỆU ĐÈN LED &amp; ĐIỆN TỬ</h2>
                    <a href="#bao-gia-nhanh" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">Tư vấn mẫu &rarr;</a>
                </div>
                <div id="grid-den-led" class="grid grid-cols-2 md:grid-cols-3 gap-3 sm:gap-4 md:gap-5"></div>
            </section>

            <!-- 3.4 MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT -->
            <section id="cat-mat-dung" class="site-container pt-8 md:pt-10 scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2>MẶT DỰNG &amp; TRANG TRÍ NỘI NGOẠI THẤT</h2>
                    <a href="#bao-gia-nhanh" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">Tư vấn mẫu &rarr;</a>
                </div>
                <div id="grid-mat-dung" class="grid grid-cols-2 md:grid-cols-3 gap-3 sm:gap-4 md:gap-5"></div>
            </section>

            <!-- 3.5 DỊCH VỤ THEO NGÀNH NGHỀ -->
            <section id="cat-nganh-nghe" class="site-container pt-8 md:pt-10 scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2>DỊCH VỤ THEO NGÀNH NGHỀ</h2>
                    <a href="#bao-gia-nhanh" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">Tư vấn mẫu &rarr;</a>
                </div>
                <div id="grid-nganh-nghe" class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-4 md:gap-5"></div>
            </section>

        </div>

        <!-- ============================================================
             SECTION 4: DỰ ÁN ĐÃ LÀM
             ============================================================ -->
        <section id="du-an" class="site-container pt-10 md:pt-12 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>DỰ ÁN ĐÃ LÀM</h2>
                <a href="#bao-gia-nhanh" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">Đặt thi công &rarr;</a>
            </div>
            <div id="grid-du-an" class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-4 md:gap-5"></div>
        </section>

        <!-- ============================================================
             SECTION 5: BẢNG GIÁ THAM KHẢO (Đơn giản, rõ ràng chuẩn UXBuilder)
             ============================================================ -->
        <section id="bang-gia" class="site-container pt-10 md:pt-12 scroll-mt-28">
            <div class="bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
                <div class="flatsome-section-title">
                    <h2>BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
                    <span class="hidden sm:inline text-xs text-slate-500">Giá trực tiếp tại xưởng Đà Nẵng</span>
                </div>

                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse text-xs sm:text-sm">
                        <thead>
                            <tr class="bg-brand-primary text-white">
                                <th class="py-3 px-3 sm:px-4 font-bold rounded-tl-lg">Hạng mục thi công</th>
                                <th class="py-3 px-3 sm:px-4 font-bold">Quy cách cơ bản</th>
                                <th class="py-3 px-3 sm:px-4 font-bold text-right rounded-tr-lg whitespace-nowrap">Đơn giá tham khảo</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200">
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Chữ nổi Mica / Inox / Alu / Tôn</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">Cắt CNC / Laser sắc nét, có đèn LED hoặc không đèn</td>
                                <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">Từ 850.000₫ / m²</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Hộp đèn Hiflex / Bạt 3M</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">Khung sắt mạ kẽm, viền nhôm V, đèn LED chiếu sáng</td>
                                <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">Từ 550.000₫ / m²</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Hộp đèn Mica hút nổi &amp; LED vẫy</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">Hút nổi 2 mặt (tròn, vuông, chữ nhật 40x60cm), khung nhôm</td>
                                <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">Từ 950.000₫ / cái</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Bảng LED ma trận &amp; Neon Sign</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">Module P10 / P5 ngoài trời, đèn Neon LED uốn theo mẫu</td>
                                <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">Từ 1.450.000₫ / m²</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Ốp mặt dựng Alu &amp; Vách CNC</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">Tấm Alu Alcorest / Triều Chen ngoài trời, khung sắt hộp</td>
                                <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">Từ 520.000₫ / m²</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <p class="mt-3 text-[11px] sm:text-xs text-slate-500">
                    * Lưu ý: Đơn giá thực tế phụ thuộc vào kích thước, độ dày vật liệu và vị trí lắp đặt. Liên hệ <strong class="text-brand-primary">0965.971.567</strong> để được khảo sát đo đạc và nhận báo giá chi tiết hoàn toàn miễn phí.
                </p>
            </div>
        </section>

        <!-- ============================================================
             SECTION 6: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
             ============================================================ -->
        <section id="bao-gia-nhanh" class="site-container pt-10 md:pt-12 scroll-mt-28">
            <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
                <div class="grid grid-cols-1 lg:grid-cols-12">
                    <!-- Cột thông tin hỗ trợ -->
                    <div class="lg:col-span-5 bg-brand-primary text-white p-6 md:p-8 flex flex-col justify-between">
                        <div class="space-y-4">
                            <h2 class="text-lg md:text-2xl font-extrabold uppercase tracking-tight">
                                YÊU CẦU TƯ VẤN &amp; BÁO GIÁ NHANH
                            </h2>
                            <p class="text-xs sm:text-sm text-blue-100 leading-relaxed">
                                Để lại thông tin loại bảng hiệu, kích thước dự kiến hoặc nhu cầu trang trí nội ngoại thất. Kỹ thuật viên Tiến Triển sẽ liên hệ báo giá chi tiết và lên phương án thiết kế miễn phí trong 15 phút.
                            </p>
                            <div class="space-y-2.5 pt-2 text-xs sm:text-sm">
                                <div class="flex items-start gap-2.5">
                                    <span class="font-bold text-amber-300 shrink-0">Địa chỉ:</span>
                                    <span>398 Nguyễn Lương Bằng, Liên Chiểu, Đà Nẵng</span>
                                </div>
                                <div class="flex items-start gap-2.5">
                                    <span class="font-bold text-amber-300 shrink-0">Hotline / Zalo:</span>
                                    <a href="tel:0965971567" class="font-bold hover:underline">0965.971.567</a>
                                </div>
                                <div class="flex items-start gap-2.5">
                                    <span class="font-bold text-amber-300 shrink-0">Website:</span>
                                    <span>quangcaotientrien.com</span>
                                </div>
                                <div class="flex items-start gap-2.5">
                                    <span class="font-bold text-amber-300 shrink-0">Thời gian:</span>
                                    <span>Phục vụ tất cả các ngày trong tuần</span>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Cột Form gửi yêu cầu -->
                    <div class="lg:col-span-7 p-6 md:p-8">
                        <form id="quoteForm" class="space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/15">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="qPhone" type="tel" required placeholder="Ví dụ: 0965.xxx.xxx" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/15">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu / Dịch vụ quan tâm</label>
                                    <select id="qService" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                        <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                                        <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)</option>
                                        <option value="Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED">Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED</option>
                                        <option value="Ốp mặt dựng Alu / Vách CNC / Tranh dán tường 3D">Ốp mặt dựng Alu / Vách CNC / Tranh dán tường 3D</option>
                                        <option value="Bảng hiệu trọn gói theo ngành nghề (Spa, Cafe, Shop, Công ty)">Bảng hiệu trọn gói theo ngành nghề (Spa, Cafe, Shop, Công ty)</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="qSize" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến (nếu có)</label>
                                    <input id="qSize" type="text" placeholder="Ví dụ: Ngang 4m x Cao 1.2m" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/15">
                                </div>
                            </div>

                            <div>
                                <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Nội dung yêu cầu chi tiết</label>
                                <textarea id="qNote" rows="3" placeholder="Mô tả địa chỉ thi công, mẫu chữ hoặc yêu cầu đặc biệt..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/15"></textarea>
                            </div>

                            <div class="flex flex-wrap items-center justify-between gap-3">
                                <button type="submit" class="px-6 py-3 rounded-lg bg-brand-accent hover:bg-red-700 text-white text-sm font-bold shadow transition">
                                    Gửi Yêu Cầu Báo Giá
                                </button>
                                <span class="text-xs text-slate-500">Hoặc gọi nhanh: <a href="tel:0965971567" class="font-bold text-brand-primary">0965.971.567</a></span>
                            </div>

                            <!-- Thông báo sau khi gửi form (không dùng alert) -->
                            <div id="quoteSuccessMsg" class="hidden p-3.5 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-medium"></div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- ============================================================
             SECTION 7: TIN TỨC / DANH MỤC CÁC BÀI VIẾT TRANG CHỦ
             ============================================================ -->
        <section id="tin-tuc" class="site-container pt-10 md:pt-12 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU</h2>
                <span class="hidden sm:inline text-xs text-slate-500">Cập nhật kiến thức quảng cáo</span>
            </div>
            <div id="grid-tin-tuc" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 md:gap-5"></div>
        </section>

        <!-- ============================================================
             SECTION 8: LIÊN HỆ - BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK NGOÀI TRANG CHỦ
             ============================================================ -->
        <section id="lien-he" class="site-container pt-10 md:pt-12 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>BẢN ĐỒ CHỈ ĐƯỜNG &amp; FANPAGE CHÍNH THỨC</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                <!-- Cột 1: Bản đồ Google Map ngoài trang chủ -->
                <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex flex-wrap items-center justify-between gap-2">
                        <div>
                            <h3 class="text-sm font-bold text-brand-primary">Bản Đồ Xưởng Quảng Cáo Tiến Triển</h3>
                            <p class="text-xs text-slate-600">398 Nguyễn Lương Bằng, Liên Chiểu, Đà Nẵng</p>
                        </div>
                        <a href="https://www.google.com/maps/search/?api=1&query=398+Nguy%E1%BB%85n+L%C6%B0%C6%A1ng+B%E1%BA%B1ng,+Li%C3%AAn+Chi%E1%BB%83u,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold px-3 py-1.5 rounded-lg bg-brand-primary text-white hover:bg-brand-dark transition">
                            Chỉ đường Google Maps
                        </a>
                    </div>
                    <div class="w-full h-[320px] sm:h-[360px] bg-slate-100">
                        <iframe
                            title="Bản đồ Quảng Cáo Nội Ngoại Thất Tiến Triển - 398 Nguyễn Lương Bằng, Liên Chiểu, Đà Nẵng"
                            src="https://maps.google.com/maps?q=398%20Nguy%E1%BB%85n%20L%C6%B0%C6%A1ng%20B%E1%BA%B1ng,%20Li%C3%AAn%20Chi%E1%BB%83u,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"
                        ></iframe>
                    </div>
                </div>

                <!-- Cột 2: Fanpage Facebook ngoài trang chủ -->
                <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2">
                            <svg class="w-5 h-5 text-[#1877F2]" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.879v-6.988h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.989C18.343 21.129 22 16.99 22 12z"/>
                            </svg>
                            <h3 class="text-sm font-bold text-slate-800">Fanpage Facebook Chính Thức</h3>
                        </div>
                        <a href="https://www.facebook.com/profile.php?id=100090427478680" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-[#1877F2] hover:underline">
                            Mở Facebook &rarr;
                        </a>
                    </div>

                    <!-- Khối hiển thị Fanpage trực quan (kèm nhúng plugin Facebook & thẻ dự phòng hiển thị sắc nét) -->
                    <div class="p-4 flex-1 flex flex-col justify-between gap-4">
                        <div class="rounded-xl border border-slate-200 overflow-hidden bg-slate-50">
                            <div class="relative h-28 bg-gradient-to-r from-brand-dark to-brand-primary overflow-hidden">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w800"
                                    alt="Ảnh bìa Fanpage Quảng Cáo Tiến Triển"
                                    onerror="imgFallback(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'FANPAGE')"
                                    class="w-full h-full object-cover opacity-55"
                                >
                            </div>
                            <div class="p-4 -mt-9 relative z-10">
                                <div class="flex items-end gap-3">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=1RtKDYFlw4h3RDoKqHvR2DZDUuLNaCTBP&sz=w300"
                                        alt="Avatar Fanpage Tiến Triển"
                                        onerror="imgFallback(this, '1RtKDYFlw4h3RDoKqHvR2DZDUuLNaCTBP', 'LOGO')"
                                        class="w-16 h-16 rounded-full object-contain bg-white p-1 border-2 border-white shadow-md shrink-0"
                                    >
                                    <div class="pb-0.5 min-w-0">
                                        <h4 class="text-sm font-extrabold text-slate-900 leading-snug">Quảng Cáo Nội Ngoại Thất Tiến Triển</h4>
                                        <p class="text-[11px] text-slate-500">Cơ khí quảng cáo &amp; Thi công bảng hiệu Đà Nẵng</p>
                                    </div>
                                </div>
                                <p class="mt-3 text-xs text-slate-600 leading-relaxed">
                                    Cập nhật hình ảnh công trình thực tế mới nhất mỗi ngày: chữ nổi Mica, Inox, hộp đèn hút nổi, đèn LED ma trận, mặt dựng Alu, vách CNC...
                                </p>
                                <div class="mt-3.5 grid grid-cols-2 gap-2">
                                    <a href="https://www.facebook.com/profile.php?id=100090427478680" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold transition">
                                        <span>Theo Dõi Trang</span>
                                    </a>
                                    <a href="https://www.facebook.com/profile.php?id=100090427478680" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-white border border-slate-300 hover:bg-slate-100 text-slate-800 text-xs font-bold transition">
                                        <span>Nhắn Tin Tư Vấn</span>
                                    </a>
                                </div>
                            </div>
                        </div>

                        <!-- Nhúng Facebook Page Plugin gọn bên dưới -->
                        <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-white">
                            <iframe
                                title="Facebook Page Plugin Quảng Cáo Tiến Triển"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100090427478680&tabs=&width=500&height=130&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=false"
                                class="w-full h-[130px] border-0 overflow-hidden"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                loading="lazy"
                            ></iframe>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ================================================================
         FOOTER CHUẨN FLATSOME
         ================================================================ -->
    <footer class="bg-brand-dark text-slate-200 border-t-4 border-brand-accent w-full">
        <div class="site-container py-10">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
                <!-- Cột 1: Thông tin thương hiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://drive.google.com/thumbnail?id=1RtKDYFlw4h3RDoKqHvR2DZDUuLNaCTBP&sz=w300"
                            alt="Logo Tiến Triển"
                            onerror="imgFallback(this, '1RtKDYFlw4h3RDoKqHvR2DZDUuLNaCTBP', 'TIẾN TRIỂN')"
                            class="h-10 w-auto object-contain bg-white rounded p-1"
                        >
                        <div>
                            <div class="text-sm font-extrabold text-white">QUẢNG CÁO TIẾN TRIỂN</div>
                            <div class="text-[11px] text-blue-200">quangcaotientrien.com</div>
                        </div>
                    </div>
                    <p class="text-xs text-slate-300 leading-relaxed">
                        Chuyên tư vấn, thiết kế, gia công và thi công trọn gói các loại bảng hiệu quảng cáo, chữ nổi, hộp đèn, đèn LED và trang trí nội ngoại thất tại Đà Nẵng &amp; khu vực miền Trung.
                    </p>
                </div>

                <!-- Cột 2: Danh mục dịch vụ -->
                <div>
                    <h4 class="text-xs font-extrabold uppercase tracking-wider text-white border-b border-white/15 pb-2 mb-3">Dịch Vụ Bảng Hiệu</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#cat-chu-noi" class="hover:text-white transition">Bảng hiệu chữ nổi Mica, Inox, Tôn, Alu</a></li>
                        <li><a href="#cat-hop-den" class="hover:text-white transition">Bảng hiệu hộp đèn Hiflex, Hút nổi, LED vẫy</a></li>
                        <li><a href="#cat-den-led" class="hover:text-white transition">Bảng hiệu LED ma trận, Neon Sign, Màn hình LED</a></li>
                        <li><a href="#cat-mat-dung" class="hover:text-white transition">Ốp mặt dựng Alu, Vách CNC, Tranh 3D</a></li>
                        <li><a href="#cat-nganh-nghe" class="hover:text-white transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Liên kết nhanh -->
                <div>
                    <h4 class="text-xs font-extrabold uppercase tracking-wider text-white border-b border-white/15 pb-2 mb-3">Thông Tin Hỗ Trợ</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu Quảng Cáo Tiến Triển</a></li>
                        <li><a href="#du-an" class="hover:text-white transition">Dự án đã thi công thực tế</a></li>
                        <li><a href="#bang-gia" class="hover:text-white transition">Bảng giá thi công tham khảo</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; kinh nghiệm chọn bảng hiệu</a></li>
                        <li><a href="#bao-gia-nhanh" class="hover:text-white transition">Gửi yêu cầu khảo sát &amp; báo giá</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Thông tin liên hệ -->
                <div>
                    <h4 class="text-xs font-extrabold uppercase tracking-wider text-white border-b border-white/15 pb-2 mb-3">Liên Hệ Trực Tiếp</h4>
                    <ul class="space-y-2.5 text-xs text-slate-300">
                        <li><strong class="text-white">Địa chỉ:</strong> 398 Nguyễn Lương Bằng, Liên Chiểu, Đà Nẵng</li>
                        <li><strong class="text-white">Hotline / Zalo:</strong> <a href="tel:0965971567" class="text-amber-300 font-bold hover:underline">0965.971.567</a></li>
                        <li><strong class="text-white">Website:</strong> quangcaotientrien.com</li>
                        <li>
                            <strong class="text-white">Fanpage:</strong>
                            <a href="https://www.facebook.com/profile.php?id=100090427478680" target="_blank" rel="noopener noreferrer" class="text-blue-300 hover:underline">Quảng Cáo Nội Ngoại Thất Tiến Triển</a>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
        <div class="bg-[#04183D] py-3.5 text-center text-[11px] text-slate-400 px-3">
            &copy; 2026 <strong class="text-white">quangcaotientrien.com</strong> — Quảng Cáo Nội Ngoại Thất Tiến Triển. Địa chỉ: 398 Nguyễn Lương Bằng, Liên Chiểu, Đà Nẵng.
        </div>
    </footer>

    <!-- ================================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         Tương thích gọn gàng trên cả máy tính và điện thoại
         ================================================================ -->
    <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0965971567" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0965.971.567" class="group flex items-center gap-2">
            <span class="hidden sm:inline-block bg-white text-slate-800 text-xs font-bold px-3 py-1.5 rounded-full shadow-md border border-slate-200 opacity-0 group-hover:opacity-100 transition pointer-events-none">
                Zalo: 0965.971.567
            </span>
            <span class="relative w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-[#0068FF] hover:bg-blue-700 text-white shadow-lg flex items-center justify-center font-extrabold text-[11px] tracking-tight transition transform hover:scale-105">
                Zalo
            </span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/profile.php?id=100090427478680" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook Tiến Triển" class="group flex items-center gap-2">
            <span class="hidden sm:inline-block bg-white text-slate-800 text-xs font-bold px-3 py-1.5 rounded-full shadow-md border border-slate-200 opacity-0 group-hover:opacity-100 transition pointer-events-none">
                Fanpage Facebook
            </span>
            <span class="relative w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-[#1877F2] hover:bg-blue-800 text-white shadow-lg flex items-center justify-center transition transform hover:scale-105">
                <svg class="w-5 h-5 sm:w-6 sm:h-6" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.879v-6.988h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.989C18.343 21.129 22 16.99 22 12z"/>
                </svg>
            </span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0965971567" aria-label="Gọi Hotline 0965.971.567" class="group flex items-center gap-2">
            <span class="hidden sm:inline-block bg-brand-accent text-white text-xs font-extrabold px-3.5 py-2 rounded-full shadow-lg">
                0965.971.567
            </span>
            <span class="relative floating-pulse w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-brand-accent hover:bg-red-700 text-white shadow-lg flex items-center justify-center transition transform hover:scale-105">
                <svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                </svg>
            </span>
        </a>
    </div>

    <!-- ================================================================
         NGĂN KÉO GIỎ HÀNG CHUẨN FLATSOME (CART DRAWER)
         ================================================================ -->
    <div id="cartOverlay" class="fixed inset-0 bg-slate-900/60 z-50 hidden"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[340px] max-w-[92vw] bg-white z-50 translate-x-full transition-transform duration-250 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand-primary text-white">
            <h3 class="text-sm font-bold uppercase">Giỏ Hàng Báo Giá</h3>
            <button id="cartCloseBtn" type="button" aria-label="Đóng giỏ hàng" class="p-1.5 rounded hover:bg-brand-dark">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>
        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-slate-700">Tạm tính:</span>
                <span id="cartTotalPrice" class="font-extrabold text-brand-accent text-base">0₫</span>
            </div>
            <button id="cartCheckoutBtn" type="button" class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-red-700 text-white text-xs font-bold uppercase transition">
                Gửi Danh Sách Nhận Báo Giá
            </button>
        </div>
    </aside>

    <!-- ================================================================
         MODAL XEM NHANH SẢN PHẨM / DỰ ÁN / BÀI VIẾT
         ================================================================ -->
    <div id="detailModal" class="fixed inset-0 bg-slate-900/70 z-50 hidden items-center justify-center p-3 sm:p-5">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="detailModalClose" type="button" aria-label="Đóng cửa sổ" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
            <div id="detailModalBody" class="p-5 sm:p-6"></div>
        </div>
    </div>

    <!-- Thông báo nổi gọn (Toast Notification - thay thế hoàn toàn alert) -->
    <div id="toastBox" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-full shadow-xl max-w-[90vw] text-center"></div>

    <!-- ================================================================
         JAVASCRIPT: DỮ LIỆU SẢN PHẨM, DỰ ÁN, TIN TỨC, SLIDER 3S, GIỎ HÀNG
         ================================================================ -->
    <script>
        /**
         * Chuyển đổi Google Drive File ID sang đường dẫn ảnh hiển thị trực tiếp
         */
        function getDriveImage(fileId, size = 800) {
            return `https://drive.google.com/thumbnail?id=${fileId}&sz=w${size}`;
        }

        /**
         * Cơ chế dự phòng ảnh đa tầng nếu kết nối Google Drive bị chậm hoặc chặn
         */
        function imgFallback(imgEl, fileId, labelText) {
            const step = Number(imgEl.dataset.fallbackStep || '0');
            if (step === 0) {
                imgEl.dataset.fallbackStep = '1';
                imgEl.src = `https://lh3.googleusercontent.com/d/${fileId}=w800`;
            } else if (step === 1) {
                imgEl.dataset.fallbackStep = '2';
                const safeText = encodeURIComponent(labelText || 'Tiến Triển');
                imgEl.src = `https://placehold.co/600x600/0B3D91/FFFFFF?text=${safeText}`;
            }
        }

        /**
         * Định dạng tiền VNĐ chuẩn WooCommerce / Flatsome
         */
        function formatVND(amount) {
            return amount.toLocaleString('vi-VN') + '₫';
        }

        /**
         * Hiển thị thông báo toast gọn gàng (không dùng alert)
         */
        let toastTimer = null;
        function showToast(message) {
            const box = document.getElementById('toastBox');
            if (!box) return;
            box.textContent = message;
            box.classList.remove('hidden');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                box.classList.add('hidden');
            }, 2600);
        }

        // ============================================================
        // 1. DANH SÁCH SẢN PHẨM / DỊCH VỤ (ĐÚNG TÊN & ẢNH NGƯỜI DÙNG CUNG CẤP)
        // ============================================================
        const PRODUCTS = [
            // --- Bảng hiệu chữ nổi ---
            {
                id: 'sp-1',
                category: 'chu-noi',
                subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
                name: 'Chữ nổi mica vàng, viền inox vàng gương',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                oldPrice: 2200000,
                salePrice: 1850000,
                unit: '/m²',
                discount: 16,
                desc: 'Mặt mica vàng Đài Loan xuyên sáng đẹp, hông uốn viền inox vàng gương 304 cao cấp, tích hợp LED hắt sáng mặt nổi bật cả ngày lẫn đêm.'
            },
            {
                id: 'sp-2',
                category: 'chu-noi',
                subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                name: 'Chữ nổi inox vàng đồng 304',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                oldPrice: 2900000,
                salePrice: 2450000,
                unit: '/m²',
                discount: 15,
                desc: 'Gia công từ tấm Inox 304 chống gỉ sét tuyệt đối, bề mặt vàng đồng sang trọng, phù hợp mặt tiền công ty, showroom và spa cao cấp.'
            },
            {
                id: 'sp-3',
                category: 'chu-noi',
                subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
                name: 'Chữ Tôn Sơn Tĩnh Điện',
                driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                oldPrice: 1750000,
                salePrice: 1450000,
                unit: '/m²',
                discount: 17,
                desc: 'Chữ nổi tôn mạ kẽm uốn nổi chắc chắn, phủ sơn tĩnh điện bền màu ngoài trời, tối ưu cho bộ chữ kích thước lớn lắp trên nóc tòa nhà, nhà xưởng.'
            },
            {
                id: 'sp-4',
                category: 'chu-noi',
                subCategory: 'Chữ nổi Alu',
                name: 'Chữ nổi Alu',
                driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                oldPrice: 1200000,
                salePrice: 980000,
                unit: '/m²',
                discount: 18,
                desc: 'Chữ nổi cắt CNC từ tấm Aluminium nhẹ, chịu nắng mưa tốt, đa dạng màu sắc (gương vàng, đen, đỏ, trắng), chi phí tiết kiệm và thi công nhanh.'
            },

            // --- Bảng hiệu hộp đèn ---
            {
                id: 'sp-5',
                category: 'hop-den',
                subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
                name: 'Hộp đèn in bạt Hiflex',
                driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                oldPrice: 750000,
                salePrice: 620000,
                unit: '/m²',
                discount: 17,
                desc: 'Khung sắt hộp mạ kẽm hàn chắc chắn, căng bạt Hiflex hoặc bạt 3M in UV sắc nét, đèn LED chiếu sáng đều, thích hợp mọi mặt bằng kinh doanh.'
            },
            {
                id: 'sp-6',
                category: 'hop-den',
                subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                oldPrice: 1150000,
                salePrice: 950000,
                unit: '/cái',
                discount: 17,
                desc: 'Mica hút nổi 2 mặt kích thước 40cm x 60cm, viền khung nhôm định hình sơn tĩnh điện, in UV trực tiếp sắc nét, ánh sáng LED siêu tiết kiệm.'
            },
            {
                id: 'sp-7',
                category: 'hop-den',
                subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
                name: 'Hộp đèn siêu mỏng',
                driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                oldPrice: 1450000,
                salePrice: 1190000,
                unit: '/cái',
                discount: 18,
                desc: 'Tranh điện nắp hít / nắp bật siêu mỏng dày chỉ 1.5–2.5cm, dễ dàng thay thế nội dung menu, poster cho quán trà sữa, spa, trung tâm thương mại.'
            },
            {
                id: 'sp-8',
                category: 'hop-den',
                subCategory: 'Hộp đèn LED vẫy',
                name: 'Hộp Đèn LED Vẫy',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                oldPrice: 1600000,
                salePrice: 1350000,
                unit: '/cái',
                discount: 16,
                desc: 'Biển vẫy LED 2 mặt thu hút ánh nhìn người đi đường từ hai chiều, hiệu ứng nháy nổi bật, vỏ chống nước chuyên dụng ngoài trời.'
            },

            // --- Bảng hiệu đèn LED & Điện tử ---
            {
                id: 'sp-9',
                category: 'den-led',
                subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
                name: 'Biển LED ma trận',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                oldPrice: 2100000,
                salePrice: 1750000,
                unit: '/m²',
                discount: 17,
                desc: 'Biển điện tử LED ma trận chạy chữ đổi nội dung dễ dàng qua điện thoại WiFi, độ sáng cao hiển thị rõ cả ban ngày và ban đêm.'
            },
            {
                id: 'sp-10',
                category: 'den-led',
                subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                name: 'Thi công đèn Neon Sign LED',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                oldPrice: 1800000,
                salePrice: 1490000,
                unit: '/bộ',
                discount: 17,
                desc: 'Dây LED Neon Silicon 12V an toàn, không tỏa nhiệt, uốn chữ & logo nghệ thuật trên nền Mica trong suốt cực kỳ bắt mắt cho quán cafe, bar, shop.'
            },
            {
                id: 'sp-11',
                category: 'den-led',
                subCategory: 'Màn hình LED quảng cáo',
                name: 'Màn hình LED quảng cáo',
                driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                oldPrice: 13500000,
                salePrice: 11800000,
                unit: '/m²',
                discount: 13,
                desc: 'Thi công màn hình LED P3, P4, P5 trong nhà và ngoài trời độ phân giải cao, trình chiếu video quảng cáo sinh động, bảo hành chính hãng.'
            },

            // --- Mặt dựng & Trang trí nội ngoại thất ---
            {
                id: 'sp-12',
                category: 'mat-dung',
                subCategory: 'Ốp mặt dựng Alu (Aluminium)',
                name: 'Thi công tấm Alu',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                oldPrice: 680000,
                salePrice: 560000,
                unit: '/m²',
                discount: 18,
                desc: 'Ốp mặt dựng tấm nhôm nhựa Aluminium ngoài trời chống thấm, phẳng đẹp, kết cấu khung sắt mạ kẽm chịu gió bão tốt tại Đà Nẵng.'
            },
            {
                id: 'sp-13',
                category: 'mat-dung',
                subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
                name: 'Vách ngăn CNC',
                driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                oldPrice: 1450000,
                salePrice: 1180000,
                unit: '/m²',
                discount: 19,
                desc: 'Cắt hoa văn CNC trên tấm nhựa PVC, gỗ MDF, Alu sắc nét theo mẫu yêu cầu, giúp phân chia không gian tinh tế cho nhà ở, văn phòng, spa.'
            },
            {
                id: 'sp-14',
                category: 'mat-dung',
                subCategory: 'Tranh dán tường, decal kính văn phòng',
                name: 'Tranh Dán Tường 3D',
                driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                oldPrice: 380000,
                salePrice: 295000,
                unit: '/m²',
                discount: 22,
                desc: 'In UV tranh dán tường 3D vải lụa cao cấp và dán decal mờ cắt logo kính văn phòng sắc nét, chống ẩm mốc, bền màu theo thời gian.'
            },

            // --- Dịch vụ theo ngành nghề ---
            {
                id: 'sp-15',
                category: 'nganh-nghe',
                subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
                name: 'Bảng Quảng Cáo Spa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                oldPrice: 6500000,
                salePrice: 5400000,
                unit: '/trọn gói',
                discount: 17,
                desc: 'Thiết kế bảng hiệu Spa, Thẩm mỹ viện sang trọng kết hợp mặt dựng Alu/lam sóng với chữ nổi Inox vàng gương hắt LED chân tinh tế.'
            },
            {
                id: 'sp-16',
                category: 'nganh-nghe',
                subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                name: 'Bảng hiệu Quán Cafe',
                driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                oldPrice: 4800000,
                salePrice: 3950000,
                unit: '/trọn gói',
                discount: 18,
                desc: 'Trọn bộ bảng hiệu mặt tiền, hộp đèn hút nổi và đèn Neon trang trí cho quán Cafe, Trà sữa, Nhà hàng thu hút khách check-in.'
            },
            {
                id: 'sp-17',
                category: 'nganh-nghe',
                subCategory: 'Bảng hiệu Shop thời trang / Showroom',
                name: 'Bảng hiệu Shop thời trang',
                driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                oldPrice: 5500000,
                salePrice: 4650000,
                unit: '/trọn gói',
                discount: 15,
                desc: 'Thiết kế bảng hiệu thời trang chuẩn gu thẩm mỹ hiện đại, ánh sáng đèn rọi và chữ nổi sắc sảo giúp nâng tầm hình ảnh thương hiệu.'
            },
            {
                id: 'sp-18',
                category: 'nganh-nghe',
                subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                name: 'Bảng hiệu Công ty',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                oldPrice: 4200000,
                salePrice: 3500000,
                unit: '/trọn gói',
                discount: 17,
                desc: 'Gia công bảng tên công ty Inox ăn mòn, chữ nổi mặt tiền văn phòng, bảng hiệu nhà xưởng cỡ lớn chuẩn quy cách chuyên nghiệp.'
            }
        ];

        // ============================================================
        // 2. DANH SÁCH DỰ ÁN ĐÃ LÀM (ĐÚNG TÊN & ẢNH THỰC TẾ)
        // ============================================================
        const PROJECTS = [
            {
                id: 'da-1',
                type: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                location: 'Đà Nẵng',
                desc: 'Thi công trọn gói mặt dựng Alu ngoài trời kết hợp hệ chữ nổi sáng LED nổi bật mặt tiền cho Quán sữa chua cô Tây.'
            },
            {
                id: 'da-2',
                type: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                location: 'Đà Nẵng',
                desc: 'Thiết kế và lắp đặt hệ thống bảng hộp đèn, biển vẫy nhận diện thương hiệu chuẩn sắc nét cho Văn phòng bảo hiểm nhân thọ Hàn Quốc.'
            },
            {
                id: 'da-3',
                type: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                location: 'Đà Nẵng',
                desc: 'Thi công vách backdrop quầy lễ tân văn phòng kết hợp logo chữ nổi sang trọng, tạo ấn tượng chuyên nghiệp ngay từ lối vào.'
            },
            {
                id: 'da-4',
                type: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                location: 'Đà Nẵng',
                desc: 'Gia công lắp đặt bộ chữ nổi nghệ thuật và đèn LED tạo điểm nhấn trang trí ấn tượng cho không gian kinh doanh.'
            }
        ];

        // ============================================================
        // 3. DANH MỤC CÁC BÀI VIẾT TIN TỨC TRANG CHỦ
        // ============================================================
        const NEWS_ARTICLES = [
            {
                id: 'tt-1',
                date: '20/12/2026',
                category: 'Kinh nghiệm',
                title: 'Nên chọn chữ nổi Mica hay Inox 304 cho bảng hiệu ngoài trời tại Đà Nẵng?',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                excerpt: 'So sánh độ bền, thẩm mỹ và chi phí giữa chữ nổi Mica hắt LED và chữ nổi Inox 304 chống gỉ trước khí hậu biển miền Trung.',
                content: 'Khí hậu ven biển Đà Nẵng có độ ẩm và hơi muối cao, do đó lựa chọn vật liệu bảng hiệu rất quan trọng. Chữ nổi Inox 304 có khả năng chống oxy hóa vượt trội, bề mặt gương bóng sang trọng thích hợp cho Spa, Công ty. Trong khi đó, chữ nổi Mica Đài Loan kết hợp viền Inox có ưu thế phát sáng rực rỡ vào ban đêm, đa dạng màu sắc và giá thành tối ưu hơn. Liên hệ Tiến Triển 0965.971.567 để được xem mẫu vật liệu thực tế.'
            },
            {
                id: 'tt-2',
                date: '14/12/2026',
                category: 'Tư vấn thi công',
                title: 'Kinh nghiệm làm hộp đèn hút nổi & LED vẫy thu hút khách cho quán Cafe, Spa',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                excerpt: 'Vị trí lắp đặt và kích thước hộp đèn hút nổi 40x60cm chuẩn giúp tăng gấp đôi khả năng nhận diện từ xa cho mặt bằng kinh doanh.',
                content: 'Bên cạnh bảng hiệu mặt tiền chính, một chiếc hộp đèn hút nổi mica hoặc hộp đèn LED vẫy lắp vuông góc với vỉa hè giúp người đi đường dễ dàng nhìn thấy cửa hàng từ hai hướng. Kích thước phổ biến và cân đối nhất là 40cm x 60cm hoặc tròn đường kính 50–60cm, nên chọn font chữ rõ nét, màu sắc tương phản cao và nguồn LED chống nước chuẩn IP65.'
            },
            {
                id: 'tt-3',
                date: '05/12/2026',
                category: 'Vật liệu Alu',
                title: 'Quy chuẩn ốp mặt dựng Alu bền đẹp, chống thấm và chịu gió bão tốt',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Những tiêu chí kỹ thuật về khung sắt mạ kẽm, độ dày nhôm Alu ngoài trời và đường keo silicone khi thi công mặt dựng.',
                content: 'Để mặt dựng Alu giữ được độ phẳng đẹp sau nhiều năm sử dụng, cần sử dụng tấm Alu chuyên dụng ngoài trời (PVDF) có độ dày lớp nhôm từ 0.18mm – 0.21mm trở lên. Hệ khung xương phải dùng sắt hộp mạ kẽm chống rỉ, hàn gia cố kỹ vào tường chịu lực và đi keo silicone chuyên dụng kín các đường ron nhằm tránh thấm nước.'
            },
            {
                id: 'tt-4',
                date: '28/11/2026',
                category: 'Xu hướng',
                title: 'Xu hướng trang trí quán với đèn Neon Sign LED và vách ngăn CNC hiện đại',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                excerpt: 'Kết hợp đèn Neon Sign uốn chữ nghệ thuật cùng vách ngăn CNC giúp tối ưu không gian và tạo góc check-in ấn tượng.',
                content: 'Đèn Neon Sign LED thế hệ mới sử dụng ống silicon dẻo nguồn 12V hoàn toàn không nóng, không vỡ như ống thủy tinh cũ và cực kỳ tiết kiệm điện. Khi phối hợp cùng vách ngăn CNC cắt hoa văn tinh tế hoặc tranh dán tường 3D, không gian quán cafe, shop thời trang và văn phòng sẽ trở nên sinh động, chuyên nghiệp hơn rất nhiều.'
            }
        ];

        // ============================================================
        // 4. RENDER THẺ SẢN PHẨM CHUẨN FLATSOME
        // ============================================================
        function createProductCardHTML(p) {
            return `
                <article class="flatsome-product-card group">
                    <!-- Ảnh vuông 1:1 kèm huy hiệu % giảm giá tròn góc trái trên chuẩn Flatsome -->
                    <div class="relative aspect-square w-full overflow-hidden bg-slate-100 cursor-pointer" onclick="openProductModal('${p.id}')">
                        <span class="flatsome-sale-badge">-${p.discount}%</span>
                        <img
                            src="${getDriveImage(p.driveId, 700)}"
                            alt="${p.name}"
                            loading="lazy"
                            onerror="imgFallback(this, '${p.driveId}', '${p.name}')"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                        >
                    </div>

                    <!-- Thông tin sản phẩm chuẩn Flatsome: tên nhỏ gọn, đủ chữ không tràn viền -->
                    <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between text-left">
                        <div>
                            <p class="text-[10px] text-slate-400 uppercase tracking-tight leading-tight mb-1 break-words">
                                ${p.subCategory}
                            </p>
                            <h3
                                onclick="openProductModal('${p.id}')"
                                class="text-[12.5px] sm:text-[13.5px] font-semibold text-slate-800 hover:text-brand-primary leading-[1.35] cursor-pointer break-words"
                            >
                                ${p.name}
                            </h3>
                        </div>

                        <div class="mt-2.5 pt-2 border-t border-slate-100">
                            <!-- Giá gạch ngang và giá giảm chuẩn Flatsome -->
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <span class="text-[11px] text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
                                <span class="text-[13px] sm:text-[14px] font-extrabold text-brand-accent">${formatVND(p.salePrice)}<span class="text-[10.5px] font-medium text-slate-500">${p.unit}</span></span>
                            </div>

                            <!-- Nút thêm giỏ hàng nhỏ gọn -->
                            <button
                                type="button"
                                onclick="addToCart('${p.id}')"
                                class="mt-2 w-full py-1.5 px-2 rounded bg-brand-light hover:bg-brand-primary text-brand-primary hover:text-white text-[11px] sm:text-xs font-bold transition"
                            >
                                + Thêm báo giá
                            </button>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderAllCatalogs() {
            const categoryMap = {
                'chu-noi': 'grid-chu-noi',
                'hop-den': 'grid-hop-den',
                'den-led': 'grid-den-led',
                'mat-dung': 'grid-mat-dung',
                'nganh-nghe': 'grid-nganh-nghe'
            };

            Object.keys(categoryMap).forEach(catKey => {
                const container = document.getElementById(categoryMap[catKey]);
                if (!container) return;
                const items = PRODUCTS.filter(p => p.category === catKey);
                container.innerHTML = items.map(createProductCardHTML).join('');
            });

            // Render Dự án đã làm
            const projectContainer = document.getElementById('grid-du-an');
            if (projectContainer) {
                projectContainer.innerHTML = PROJECTS.map(pr => `
                    <article onclick="openProjectModal('${pr.id}')" class="bg-white border border-slate-200 rounded-lg overflow-hidden shadow-sm hover:shadow-md transition cursor-pointer group flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="${getDriveImage(pr.driveId, 700)}"
                                alt="${pr.name}"
                                loading="lazy"
                                onerror="imgFallback(this, '${pr.driveId}', '${pr.name}')"
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            >
                        </div>
                        <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                            <div>
                                <p class="text-[10px] font-semibold uppercase text-brand-primary mb-1 break-words">${pr.type}</p>
                                <h3 class="text-[12.5px] sm:text-sm font-bold text-slate-800 group-hover:text-brand-primary leading-snug break-words">${pr.name}</h3>
                            </div>
                            <span class="mt-2 text-[11px] font-semibold text-slate-500">Xem chi tiết công trình &rarr;</span>
                        </div>
                    </article>
                `).join('');
            }

            // Render Tin tức / Danh mục bài viết trang chủ
            const newsContainer = document.getElementById('grid-tin-tuc');
            if (newsContainer) {
                newsContainer.innerHTML = NEWS_ARTICLES.map(art => `
                    <article onclick="openArticleModal('${art.id}')" class="bg-white border border-slate-200 rounded-lg overflow-hidden shadow-sm hover:shadow-md transition cursor-pointer group flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img
                                src="${getDriveImage(art.driveId, 600)}"
                                alt="${art.title}"
                                loading="lazy"
                                onerror="imgFallback(this, '${art.driveId}', 'TIN TỨC')"
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            >
                        </div>
                        <div class="p-3.5 flex-1 flex flex-col justify-between">
                            <div>
                                <div class="flex items-center gap-2 text-[10.5px] text-slate-400 mb-1.5">
                                    <span class="font-semibold text-brand-primary">${art.category}</span>
                                    <span>•</span>
                                    <span>${art.date}</span>
                                </div>
                                <h3 class="text-xs sm:text-[13.5px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug mb-1.5 break-words">
                                    ${art.title}
                                </h3>
                                <p class="text-[11.5px] text-slate-600 leading-relaxed line-clamp-3">
                                    ${art.excerpt}
                                </p>
                            </div>
                            <span class="mt-3 text-xs font-bold text-brand-primary">Đọc tiếp &rarr;</span>
                        </div>
                    </article>
                `).join('');
            }
        }

        // ============================================================
        // 5. SLIDER 2 BANNER TỰ TRƯỢT MỖI 3 GIÂY + HỖ TRỢ VUỐT ĐIỆN THOẠI
        // ============================================================
        let currentSlide = 0;
        const totalSlides = 2;
        let bannerInterval = null;

        function updateBannerSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            const track = document.getElementById('heroBannerTrack');
            if (track) {
                track.style.transform = `translateX(-${currentSlide * 50}%)`;
            }
            document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.remove('w-2.5', 'bg-white/50');
                    dot.classList.add('w-6', 'bg-white');
                } else {
                    dot.classList.remove('w-6', 'bg-white');
                    dot.classList.add('w-2.5', 'bg-white/50');
                }
            });
        }

        function startBannerAutoplay() {
            stopBannerAutoplay();
            bannerInterval = setInterval(() => {
                updateBannerSlide(currentSlide + 1);
            }, 3000); // Tự trượt sau mỗi 3 giây
        }

        function stopBannerAutoplay() {
            if (bannerInterval) {
                clearInterval(bannerInterval);
                bannerInterval = null;
            }
        }

        // ============================================================
        // 6. QUẢN LÝ GIỎ HÀNG BÁO GIÁ (CART)
        // ============================================================
        let cart = [];

        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            renderCart();
            showToast(`Đã thêm "${product.name}" vào giỏ báo giá`);
        }

        function changeCartQty(productId, delta) {
            const idx = cart.findIndex(item => item.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            renderCart();
        }

        function renderCart() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalAmount = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

            if (badge) badge.textContent = totalQty;
            if (totalEl) totalEl.textContent = formatVND(totalAmount);

            if (!container) return;
            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-slate-400 text-xs space-y-2">
                        <p>Chưa có mẫu bảng hiệu nào trong giỏ.</p>
                        <p>Chọn sản phẩm để nhận báo giá chi tiết.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 bg-slate-50 rounded-lg border border-slate-200">
                    <img
                        src="${getDriveImage(item.driveId, 200)}"
                        alt="${item.name}"
                        onerror="imgFallback(this, '${item.driveId}', 'SP')"
                        class="w-14 h-14 rounded object-cover shrink-0 bg-white border border-slate-200"
                    >
                    <div class="flex-1 min-w-0">
                        <h4 class="text-xs font-bold text-slate-800 leading-snug break-words">${item.name}</h4>
                        <div class="text-xs font-bold text-brand-accent mt-1">${formatVND(item.salePrice)}<span class="text-[10px] font-normal text-slate-500">${item.unit}</span></div>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-white border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-semibold">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-white border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCart() {
            document.getElementById('cartOverlay').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }
        function closeCart() {
            document.getElementById('cartOverlay').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        // ============================================================
        // 7. MODAL CHI TIẾT SẢN PHẨM, DỰ ÁN, BÀI VIẾT
        // ============================================================
        function openModalHTML(htmlContent) {
            const modal = document.getElementById('detailModal');
            const body = document.getElementById('detailModalBody');
            body.innerHTML = htmlContent;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeModal() {
            const modal = document.getElementById('detailModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openProductModal(productId) {
            const p = PRODUCTS.find(item => item.id === productId);
            if (!p) return;
            openModalHTML(`
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-slate-200 aspect-square bg-slate-100">
                        <span class="flatsome-sale-badge">-${p.discount}%</span>
                        <img
                            src="${getDriveImage(p.driveId, 900)}"
                            alt="${p.name}"
                            onerror="imgFallback(this, '${p.driveId}', '${p.name}')"
                            class="w-full h-full object-cover"
                        >
                    </div>
                    <div class="space-y-3">
                        <p class="text-[11px] font-semibold uppercase text-brand-primary">${p.subCategory}</p>
                        <h3 class="text-base sm:text-lg font-extrabold text-slate-900 leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-xs text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
                            <span class="text-lg font-extrabold text-brand-accent">${formatVND(p.salePrice)} <span class="text-xs font-medium text-slate-500">${p.unit}</span></span>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${p.desc}</p>
                        <ul class="text-xs text-slate-600 space-y-1 bg-slate-50 p-3 rounded-lg border border-slate-200">
                            <li>• Khảo sát, đo đạc &amp; lên thiết kế 3D miễn phí</li>
                            <li>• Gia công trực tiếp tại 398 Nguyễn Lương Bằng, Đà Nẵng</li>
                            <li>• Bảo hành kỹ thuật 12 – 24 tháng</li>
                        </ul>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <button type="button" onclick="addToCart('${p.id}'); closeModal();" class="flex-1 py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold transition">
                                Thêm Vào Giỏ Báo Giá
                            </button>
                            <a href="tel:0965971567" class="py-2.5 px-4 rounded-lg bg-brand-accent hover:bg-red-700 text-white text-xs font-bold transition">
                                Gọi 0965.971.567
                            </a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openProjectModal(projectId) {
            const pr = PROJECTS.find(item => item.id === projectId);
            if (!pr) return;
            openModalHTML(`
                <div class="space-y-4">
                    <div class="rounded-lg overflow-hidden border border-slate-200 aspect-[16/10] bg-slate-100">
                        <img
                            src="${getDriveImage(pr.driveId, 1000)}"
                            alt="${pr.name}"
                            onerror="imgFallback(this, '${pr.driveId}', '${pr.name}')"
                            class="w-full h-full object-cover"
                        >
                    </div>
                    <div>
                        <p class="text-xs font-bold uppercase text-brand-primary">${pr.type}</p>
                        <h3 class="text-lg font-extrabold text-slate-900 mt-1">${pr.name}</h3>
                        <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">${pr.desc}</p>
                    </div>
                    <div class="flex flex-wrap gap-2 pt-2">
                        <a href="#bao-gia-nhanh" onclick="closeModal()" class="py-2.5 px-5 rounded-lg bg-brand-accent text-white text-xs font-bold hover:bg-red-700 transition">
                            Yêu Cầu Làm Mẫu Tương Tự
                        </a>
                        <a href="https://zalo.me/0965971567" target="_blank" rel="noopener noreferrer" class="py-2.5 px-5 rounded-lg bg-[#0068FF] text-white text-xs font-bold hover:bg-blue-700 transition">
                            Nhắn Zalo Tư Vấn
                        </a>
                    </div>
                </div>
            `);
        }

        function openArticleModal(articleId) {
            const art = NEWS_ARTICLES.find(item => item.id === articleId);
            if (!art) return;
            openModalHTML(`
                <div class="space-y-4">
                    <div class="text-xs text-slate-500 flex items-center gap-2">
                        <span class="font-bold text-brand-primary">${art.category}</span>
                        <span>•</span>
                        <span>${art.date}</span>
                    </div>
                    <h3 class="text-lg sm:text-xl font-extrabold text-slate-900 leading-snug">${art.title}</h3>
                    <div class="rounded-lg overflow-hidden border border-slate-200 aspect-[16/9] bg-slate-100">
                        <img
                            src="${getDriveImage(art.driveId, 900)}"
                            alt="${art.title}"
                            onerror="imgFallback(this, '${art.driveId}', 'TIN TỨC')"
                            class="w-full h-full object-cover"
                        >
                    </div>
                    <p class="text-sm text-slate-700 leading-relaxed">${art.content}</p>
                    <div class="pt-3 border-t border-slate-200 flex items-center justify-between flex-wrap gap-2">
                        <span class="text-xs font-semibold text-slate-600">Quảng Cáo Nội Ngoại Thất Tiến Triển — Đà Nẵng</span>
                        <a href="#bao-gia-nhanh" onclick="closeModal()" class="text-xs font-bold text-brand-accent hover:underline">Đăng ký tư vấn miễn phí &rarr;</a>
                    </div>
                </div>
            `);
        }

        // ============================================================
        // 8. MENU ĐIỆN THOẠI & TÌM KIẾM TRỰC TIẾP
        // ============================================================
        function toggleMobileSub(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        function openMobileMenu() {
            const overlay = document.getElementById('mobileDrawerOverlay');
            const drawer = document.getElementById('mobileDrawer');
            overlay.classList.remove('hidden');
            requestAnimationFrame(() => overlay.classList.remove('opacity-0'));
            drawer.classList.remove('-translate-x-full');
        }

        function closeMobileMenu() {
            const overlay = document.getElementById('mobileDrawerOverlay');
            const drawer = document.getElementById('mobileDrawer');
            overlay.classList.add('opacity-0');
            drawer.classList.add('-translate-x-full');
            setTimeout(() => overlay.classList.add('hidden'), 200);
        }

        function performSearch(keyword) {
            const q = keyword.trim().toLowerCase();
            const section = document.getElementById('searchResultSection');
            const grid = document.getElementById('searchResultGrid');
            const title = document.getElementById('searchResultTitle');

            if (!q) {
                section.classList.add('hidden');
                return;
            }

            const matched = PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(q) ||
                p.subCategory.toLowerCase().includes(q) ||
                p.desc.toLowerCase().includes(q)
            );

            section.classList.remove('hidden');
            title.textContent = `Kết quả tìm kiếm cho "${keyword}" (${matched.length} sản phẩm)`;

            if (matched.length === 0) {
                grid.innerHTML = `<p class="col-span-full text-xs sm:text-sm text-slate-500 py-4">Không tìm thấy mẫu bảng hiệu phù hợp. Vui lòng thử từ khóa khác như: mica, inox, hộp đèn, led, alu, spa, cafe...</p>`;
            } else {
                grid.innerHTML = matched.map(createProductCardHTML).join('');
            }
            section.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        // ============================================================
        // 9. KHỞI TẠO SỰ KIỆN KHI TẢI TRANG
        // ============================================================
        window.addEventListener('DOMContentLoaded', () => {
            renderAllCatalogs();
            renderCart();

            // Khởi động Slider tự trượt 3 giây
            updateBannerSlide(0);
            startBannerAutoplay();

            document.getElementById('bannerPrev').addEventListener('click', () => {
                updateBannerSlide(currentSlide - 1);
                startBannerAutoplay();
            });
            document.getElementById('bannerNext').addEventListener('click', () => {
                updateBannerSlide(currentSlide + 1);
                startBannerAutoplay();
            });
            document.querySelectorAll('.banner-dot').forEach(dot => {
                dot.addEventListener('click', () => {
                    updateBannerSlide(Number(dot.dataset.slide));
                    startBannerAutoplay();
                });
            });

            // Tạm dừng khi rê chuột và hỗ trợ vuốt cảm ứng trên điện thoại
            const bannerViewport = document.getElementById('heroBannerViewport');
            let touchStartX = 0;
            bannerViewport.addEventListener('mouseenter', stopBannerAutoplay);
            bannerViewport.addEventListener('mouseleave', startBannerAutoplay);
            bannerViewport.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].clientX;
                stopBannerAutoplay();
            }, { passive: true });
            bannerViewport.addEventListener('touchend', (e) => {
                const diff = e.changedTouches[0].clientX - touchStartX;
                if (Math.abs(diff) > 40) {
                    updateBannerSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                }
                startBannerAutoplay();
            }, { passive: true });

            // Sự kiện Menu Mobile
            document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
            document.getElementById('mobileMenuClose').addEventListener('click', closeMobileMenu);
            document.getElementById('mobileDrawerOverlay').addEventListener('click', closeMobileMenu);
            document.querySelectorAll('.mobile-nav-item').forEach(link => {
                link.addEventListener('click', closeMobileMenu);
            });

            // Sự kiện Giỏ hàng
            document.getElementById('cartOpenBtn').addEventListener('click', openCart);
            document.getElementById('cartCloseBtn').addEventListener('click', closeCart);
            document.getElementById('cartOverlay').addEventListener('click', closeCart);
            document.getElementById('cartCheckoutBtn').addEventListener('click', () => {
                if (cart.length === 0) {
                    showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi báo giá.');
                    return;
                }
                const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
                const noteField = document.getElementById('qNote');
                if (noteField) {
                    noteField.value = `Danh sách mẫu quan tâm: ${summary}`;
                }
                closeCart();
                document.getElementById('bao-gia-nhanh').scrollIntoView({ behavior: 'smooth' });
                showToast('Đã điền danh sách vào form báo giá, vui lòng nhập SĐT để gửi!');
            });

            // Sự kiện Tìm kiếm
            document.getElementById('headerSearchForm').addEventListener('submit', (e) => {
                e.preventDefault();
                performSearch(document.getElementById('searchInput').value);
            });
            document.getElementById('clearSearchBtn').addEventListener('click', () => {
                document.getElementById('searchInput').value = '';
                document.getElementById('searchResultSection').classList.add('hidden');
            });

            // Sự kiện Modal
            document.getElementById('detailModalClose').addEventListener('click', closeModal);
            document.getElementById('detailModal').addEventListener('click', (e) => {
                if (e.target.id === 'detailModal') closeModal();
            });

            // Sự kiện Form Báo Giá Trang Chủ
            document.getElementById('quoteForm').addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                const service = document.getElementById('qService').value;
                const msgBox = document.getElementById('quoteSuccessMsg');

                msgBox.textContent = `Cảm ơn anh/chị ${name}! Yêu cầu báo giá "${service}" với SĐT ${phone} đã được ghi nhận. Quảng Cáo Tiến Triển sẽ liên hệ tư vấn sớm nhất!`;
                msgBox.classList.remove('hidden');
                e.target.reset();
                showToast('Gửi yêu cầu báo giá thành công!');
            });
        });
    </script>
</body>
</html>
