<!DOCTYPE html>
<html lang="uz" data-theme="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="NEXUS OS — Zamonaviy biznes, analitika, e-commerce va loyihalarni boshqarish ekotizimi">
    <title>NEXUS OS | Enterprise SaaS & E-Commerce Ekotizimi</title>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    
    <style>
        /* ==========================================================================
           1. CSS CUSTOM PROPERTIES & DESIGN TOKENS (MAVZULAR TIZIMI)
           ========================================================================== */
        :root {
            /* Default: Dark Mode (Zamonaviy Qorong'i Mavzu) */
            --bg-primary: #090d16;
            --bg-secondary: #111827;
            --bg-tertiary: #1e293b;
            --bg-glass: rgba(17, 24, 39, 0.72);
            --bg-card: rgba(30, 41, 59, 0.55);
            --bg-card-hover: rgba(30, 41, 59, 0.85);
            
            --text-primary: #f8fafc;
            --text-secondary: #94a3b8;
            --text-muted: #64748b;
            
            --accent-primary: #6366f1;
            --accent-secondary: #8b5cf6;
            --accent-gradient: linear-gradient(135deg, #6366f1 0%, #a855f7 50%, #ec4899 100%);
            --accent-glow: rgba(99, 102, 241, 0.35);
            
            --success: #10b981;
            --success-bg: rgba(16, 185, 129, 0.15);
            --warning: #f59e0b;
            --warning-bg: rgba(245, 158, 11, 0.15);
            --danger: #ef4444;
            --danger-bg: rgba(239, 68, 68, 0.15);
            --info: #3b82f6;
            --info-bg: rgba(59, 130, 246, 0.15);
            
            --border-color: rgba(148, 163, 184, 0.15);
            --border-hover: rgba(99, 102, 241, 0.5);
            
            --shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.25);
            --shadow-md: 0 8px 24px rgba(0, 0, 0, 0.35);
            --shadow-lg: 0 20px 40px rgba(0, 0, 0, 0.5);
            --shadow-glow: 0 0 25px var(--accent-glow);
            
            --radius-sm: 8px;
            --radius-md: 14px;
            --radius-lg: 20px;
            --radius-xl: 28px;
            --radius-full: 9999px;
            
            --transition-fast: 0.2s cubic-bezier(0.4, 0, 0.2, 1);
            --transition-normal: 0.35s cubic-bezier(0.4, 0, 0.2, 1);
            --transition-bounce: 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
            
            --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            --font-mono: 'JetBrains Mono', monospace;
            
            --header-height: 76px;
            --container-max: 1360px;
        }

        /* Light Theme (Yorug' Mavzu) */
        [data-theme="light"] {
            --bg-primary: #f1f5f9;
            --bg-secondary: #ffffff;
            --bg-tertiary: #e2e8f0;
            --bg-glass: rgba(255, 255, 255, 0.85);
            --bg-card: rgba(255, 255, 255, 0.9);
            --bg-card-hover: #ffffff;
            
            --text-primary: #0f172a;
            --text-secondary: #475569;
            --text-muted: #64748b;
            
            --accent-primary: #4f46e5;
            --accent-secondary: #7c3aed;
            --accent-gradient: linear-gradient(135deg, #4f46e5 0%, #7c3aed 50%, #db2777 100%);
            --accent-glow: rgba(79, 70, 229, 0.2);
            
            --border-color: rgba(15, 23, 42, 0.1);
            --border-hover: rgba(79, 70, 229, 0.4);
            
            --shadow-sm: 0 2px 8px rgba(15, 23, 42, 0.05);
            --shadow-md: 0 10px 25px rgba(15, 23, 42, 0.08);
            --shadow-lg: 0 20px 40px rgba(15, 23, 42, 0.12);
        }

        /* Cyberpunk Theme (Kiberpank Neon Mavzu) */
        [data-theme="cyberpunk"] {
            --bg-primary: #05020a;
            --bg-secondary: #0d061a;
            --bg-tertiary: #1a0b33;
            --bg-glass: rgba(13, 6, 26, 0.82);
            --bg-card: rgba(26, 11, 51, 0.65);
            --bg-card-hover: rgba(38, 16, 74, 0.9);
            
            --text-primary: #fdf4ff;
            --text-secondary: #d8b4fe;
            --text-muted: #a855f7;
            
            --accent-primary: #00f5d4;
            --accent-secondary: #ff007f;
            --accent-gradient: linear-gradient(135deg, #00f5d4 0%, #9b5de5 50%, #ff007f 100%);
            --accent-glow: rgba(0, 245, 212, 0.4);
            
            --border-color: rgba(0, 245, 212, 0.2);
            --border-hover: rgba(255, 0, 127, 0.6);
        }

        /* ==========================================================================
           2. RESET & GLOBAL BASE STYLES
           ========================================================================== */
        *, *::before, *::after {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html {
            scroll-behavior: smooth;
            font-size: 16px;
        }

        body {
            font-family: var(--font-sans);
            background-color: var(--bg-primary);
            color: var(--text-primary);
            line-height: 1.6;
            overflow-x: hidden;
            transition: background-color var(--transition-normal), color var(--transition-normal);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: var(--bg-primary);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--bg-tertiary);
            border-radius: var(--radius-full);
            border: 2px solid var(--bg-primary);
        }
        ::-webkit-scrollbar-thumb:hover {
            background: var(--accent-primary);
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        button, input, select, textarea {
            font-family: inherit;
            outline: none;
        }

        ul {
            list-style: none;
        }

        img {
            max-width: 100%;
            display: block;
        }

        /* Background Ambient Glow Orbs */
        .ambient-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            pointer-events: none;
            z-index: -1;
            overflow: hidden;
        }

        .orb {
            position: absolute;
            border-radius: 50%;
            filter: blur(110px);
            opacity: 0.35;
            animation: floatOrb 18s infinite alternate ease-in-out;
        }

        .orb-1 {
            width: 450px;
            height: 450px;
            background: var(--accent-primary);
            top: -100px;
            left: -100px;
        }

        .orb-2 {
            width: 500px;
            height: 500px;
            background: var(--accent-secondary);
            bottom: -150px;
            right: -100px;
            animation-delay: -6s;
        }

        .orb-3 {
            width: 300px;
            height: 300px;
            background: #ec4899;
            top: 45%;
            left: 40%;
            opacity: 0.18;
            animation-delay: -12s;
        }

        @keyframes floatOrb {
            0% { transform: translate(0, 0) scale(1); }
            50% { transform: translate(40px, -30px) scale(1.08); }
            100% { transform: translate(-30px, 40px) scale(0.95); }
        }

        /* ==========================================================================
           3. UTILITY & LAYOUT CLASSES
           ========================================================================== */
        .container {
            width: 100%;
            max-width: var(--container-max);
            margin: 0 auto;
            padding: 0 24px;
        }

        .glass-panel {
            background: var(--bg-glass);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-md);
        }

        .gradient-text {
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .badge {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 5px 12px;
            font-size: 0.75rem;
            font-weight: 600;
            border-radius: var(--radius-full);
            letter-spacing: 0.03em;
            text-transform: uppercase;
        }

        .badge-primary { background: rgba(99, 102, 241, 0.18); color: #818cf8; border: 1px solid rgba(99, 102, 241, 0.3); }
        .badge-success { background: var(--success-bg); color: var(--success); border: 1px solid rgba(16, 185, 129, 0.3); }
        .badge-warning { background: var(--warning-bg); color: var(--warning); border: 1px solid rgba(245, 158, 11, 0.3); }
        .badge-danger { background: var(--danger-bg); color: var(--danger); border: 1px solid rgba(239, 68, 68, 0.3); }
        .badge-info { background: var(--info-bg); color: var(--info); border: 1px solid rgba(59, 130, 246, 0.3); }

        /* Buttons */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 11px 22px;
            font-size: 0.925rem;
            font-weight: 600;
            border-radius: var(--radius-md);
            border: 1px solid transparent;
            cursor: pointer;
            transition: all var(--transition-fast);
            user-select: none;
            position: relative;
            overflow: hidden;
        }

        .btn:active {
            transform: scale(0.97);
        }

        .btn-primary {
            background: var(--accent-gradient);
            color: #ffffff;
            box-shadow: 0 4px 15px var(--accent-glow);
        }

        .btn-primary:hover {
            box-shadow: 0 8px 25px var(--accent-glow);
            transform: translateY(-2px);
        }

        .btn-secondary {
            background: var(--bg-tertiary);
            color: var(--text-primary);
            border-color: var(--border-color);
        }

        .btn-secondary:hover {
            border-color: var(--accent-primary);
            background: var(--bg-card-hover);
        }

        .btn-outline {
            background: transparent;
            color: var(--text-primary);
            border-color: var(--border-color);
        }

        .btn-outline:hover {
            border-color: var(--accent-primary);
            color: var(--accent-primary);
            background: rgba(99, 102, 241, 0.08);
        }

        .btn-danger {
            background: var(--danger-bg);
            color: var(--danger);
            border-color: rgba(239, 68, 68, 0.3);
        }

        .btn-danger:hover {
            background: var(--danger);
            color: #fff;
        }

        .btn-sm {
            padding: 7px 14px;
            font-size: 0.825rem;
            border-radius: var(--radius-sm);
        }

        .btn-icon {
            width: 40px;
            height: 40px;
            padding: 0;
            border-radius: var(--radius-md);
        }

        /* ==========================================================================
           4. HEADER & NAVIGATION BAR
           ========================================================================== */
        .navbar {
            position: sticky;
            top: 0;
            z-index: 1000;
            height: var(--header-height);
            background: var(--bg-glass);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--border-color);
            transition: all var(--transition-normal);
        }

        .nav-container {
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 20px;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 12px;
            font-weight: 800;
            font-size: 1.35rem;
            letter-spacing: -0.02em;
            cursor: pointer;
        }

        .brand-logo {
            width: 40px;
            height: 40px;
            border-radius: 12px;
            background: var(--accent-gradient);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.2rem;
            box-shadow: var(--shadow-glow);
        }

        .nav-links {
            display: flex;
            align-items: center;
            gap: 6px;
            background: var(--bg-secondary);
            padding: 5px;
            border-radius: var(--radius-full);
            border: 1px solid var(--border-color);
        }

        .nav-item {
            padding: 8px 16px;
            border-radius: var(--radius-full);
            font-size: 0.88rem;
            font-weight: 500;
            color: var(--text-secondary);
            cursor: pointer;
            transition: all var(--transition-fast);
            display: flex;
            align-items: center;
            gap: 8px;
            border: none;
            background: transparent;
        }

        .nav-item:hover {
            color: var(--text-primary);
            background: rgba(255, 255, 255, 0.05);
        }

        .nav-item.active {
            background: var(--accent-gradient);
            color: #ffffff;
            font-weight: 600;
            box-shadow: 0 4px 12px var(--accent-glow);
        }

        .nav-actions {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .cart-trigger {
            position: relative;
        }

        .cart-badge {
            position: absolute;
            top: -5px;
            right: -5px;
            min-width: 20px;
            height: 20px;
            padding: 0 5px;
            border-radius: var(--radius-full);
            background: var(--danger);
            color: white;
            font-size: 0.7rem;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 2px solid var(--bg-primary);
            transition: transform var(--transition-bounce);
        }

        .mobile-menu-btn {
            display: none;
        }

        /* ==========================================================================
           5. VIEW MANAGEMENT & ANIMATIONS
           ========================================================================== */
        main {
            flex: 1;
            padding: 32px 0 64px;
        }

        .view-section {
            display: none;
            animation: fadeSlideUp 0.45s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        .view-section.active {
            display: block;
        }

        @keyframes fadeSlideUp {
            from {
                opacity: 0;
                transform: translateY(18px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* ==========================================================================
           6. VIEW 1: LANDING PAGE (ASOSIY SAHIFA)
           ========================================================================== */
        .hero-section {
            padding: 48px 0 72px;
            display: grid;
            grid-template-columns: 1.15fr 0.85fr;
            gap: 48px;
            align-items: center;
        }

        .hero-tag {
            margin-bottom: 20px;
            animation: pulseGlow 3s infinite;
        }

        @keyframes pulseGlow {
            0%, 100% { box-shadow: 0 0 0 rgba(99, 102, 241, 0); }
            50% { box-shadow: 0 0 18px rgba(99, 102, 241, 0.35); }
        }

        .hero-title {
            font-size: clamp(2.4rem, 4.5vw, 3.8rem);
            font-weight: 900;
            line-height: 1.12;
            letter-spacing: -0.03em;
            margin-bottom: 22px;
        }

        .hero-subtitle {
            font-size: 1.125rem;
            color: var(--text-secondary);
            margin-bottom: 34px;
            max-width: 580px;
        }

        .hero-cta-group {
            display: flex;
            flex-wrap: wrap;
            gap: 16px;
            margin-bottom: 44px;
        }

        .hero-stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            padding-top: 28px;
            border-top: 1px solid var(--border-color);
        }

        .stat-box h4 {
            font-size: 1.75rem;
            font-weight: 800;
            color: var(--text-primary);
            font-family: var(--font-mono);
        }

        .stat-box p {
            font-size: 0.85rem;
            color: var(--text-secondary);
        }

        /* Hero Interactive 3D-like Preview Card */
        .hero-visual {
            position: relative;
        }

        .preview-window {
            padding: 20px;
            position: relative;
            overflow: hidden;
            transform: perspective(1000px) rotateY(-4deg) rotateX(2deg);
            transition: transform var(--transition-normal);
        }

        .preview-window:hover {
            transform: perspective(1000px) rotateY(0deg) rotateX(0deg);
        }

        .window-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding-bottom: 14px;
            margin-bottom: 18px;
            border-bottom: 1px solid var(--border-color);
        }

        .window-dots {
            display: flex;
            gap: 7px;
        }

        .window-dots span {
            width: 11px;
            height: 11px;
            border-radius: 50%;
        }
        .window-dots span:nth-child(1) { background: #ef4444; }
        .window-dots span:nth-child(2) { background: #f59e0b; }
        .window-dots span:nth-child(3) { background: #10b981; }

        .code-terminal {
            background: rgba(9, 13, 22, 0.85);
            border-radius: var(--radius-md);
            padding: 18px;
            font-family: var(--font-mono);
            font-size: 0.82rem;
            color: #e2e8f0;
            line-height: 1.7;
            border: 1px solid rgba(99, 102, 241, 0.25);
        }

        .code-keyword { color: #c084fc; }
        .code-func { color: #60a5fa; }
        .code-string { color: #34d399; }
        .code-number { color: #fbbf24; }
        .code-comment { color: #64748b; }

        /* Features Grid */
        .section-header {
            text-align: center;
            max-width: 700px;
            margin: 0 auto 48px;
        }

        .section-header h2 {
            font-size: 2.25rem;
            font-weight: 800;
            margin: 12px 0 14px;
            letter-spacing: -0.02em;
        }

        .section-header p {
            color: var(--text-secondary);
            font-size: 1.05rem;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
            gap: 24px;
            margin-bottom: 72px;
        }

        .feature-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            padding: 28px;
            transition: all var(--transition-normal);
            position: relative;
            overflow: hidden;
        }

        .feature-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 3px;
            background: var(--accent-gradient);
            opacity: 0;
            transition: opacity var(--transition-fast);
        }

        .feature-card:hover {
            transform: translateY(-6px);
            border-color: var(--border-hover);
            background: var(--bg-card-hover);
            box-shadow: var(--shadow-lg);
        }

        .feature-card:hover::before {
            opacity: 1;
        }

        .feature-icon {
            width: 52px;
            height: 52px;
            border-radius: 14px;
            background: rgba(99, 102, 241, 0.15);
            color: var(--accent-primary);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.4rem;
            margin-bottom: 20px;
        }

        .feature-card h3 {
            font-size: 1.2rem;
            font-weight: 700;
            margin-bottom: 10px;
        }

        .feature-card p {
            color: var(--text-secondary);
            font-size: 0.925rem;
            line-height: 1.6;
        }

        /* Pricing Section */
        .pricing-toggle {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 14px;
            margin-bottom: 36px;
        }

        .switch {
            position: relative;
            display: inline-block;
            width: 54px;
            height: 28px;
        }

        .switch input {
            opacity: 0;
            width: 0;
            height: 0;
        }

        .slider {
            position: absolute;
            cursor: pointer;
            inset: 0;
            background-color: var(--bg-tertiary);
            border-radius: var(--radius-full);
            border: 1px solid var(--border-color);
            transition: .3s;
        }

        .slider:before {
            position: absolute;
            content: "";
            height: 20px;
            width: 20px;
            left: 3px;
            bottom: 3px;
            background: var(--accent-gradient);
            border-radius: 50%;
            transition: .3s;
        }

        input:checked + .slider:before {
            transform: translateX(26px);
        }

        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 28px;
        }

        .pricing-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-xl);
            padding: 34px;
            display: flex;
            flex-direction: column;
            transition: all var(--transition-normal);
        }

        .pricing-card.popular {
            border-color: var(--accent-primary);
            box-shadow: var(--shadow-glow);
            position: relative;
            transform: scale(1.02);
        }

        .popular-ribbon {
            position: absolute;
            top: 18px;
            right: 18px;
        }

        .price-amount {
            font-size: 2.75rem;
            font-weight: 900;
            margin: 18px 0 8px;
            font-family: var(--font-mono);
        }

        .price-amount span {
            font-size: 0.95rem;
            font-weight: 500;
            color: var(--text-secondary);
        }

        .pricing-features {
            margin: 24px 0 32px;
            flex: 1;
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .pricing-features li {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 0.92rem;
            color: var(--text-secondary);
        }

        .pricing-features li i {
            color: var(--success);
        }

        /* ==========================================================================
           7. VIEW 2: INTERACTIVE ANALYTICS DASHBOARD
           ========================================================================== */
        .dashboard-header {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 16px;
            margin-bottom: 28px;
        }

        .kpi-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 20px;
            margin-bottom: 28px;
        }

        .kpi-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            padding: 22px;
            transition: transform var(--transition-fast);
        }

        .kpi-card:hover {
            transform: translateY(-3px);
            border-color: var(--border-hover);
        }

        .kpi-top {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 14px;
        }

        .kpi-title {
            font-size: 0.88rem;
            color: var(--text-secondary);
            font-weight: 500;
        }

        .kpi-icon {
            width: 38px;
            height: 38px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1rem;
        }

        .kpi-value {
            font-size: 1.85rem;
            font-weight: 800;
            font-family: var(--font-mono);
            margin-bottom: 8px;
        }

        .kpi-trend {
            display: flex;
            align-items: center;
            gap: 6px;
            font-size: 0.8rem;
            font-weight: 600;
        }

        .trend-up { color: var(--success); }
        .trend-down { color: var(--danger); }

        .charts-layout {
            display: grid;
            grid-template-columns: 1.6fr 1fr;
            gap: 24px;
            margin-bottom: 28px;
        }

        .chart-card {
            padding: 24px;
            display: flex;
            flex-direction: column;
        }

        .chart-card-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 20px;
        }

        .canvas-wrapper {
            position: relative;
            width: 100%;
            height: 290px;
        }

        canvas {
            width: 100% !important;
            height: 100% !important;
        }

        /* Transactions Table */
        .table-card {
            padding: 24px;
            overflow: hidden;
        }

        .table-controls {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 14px;
            margin-bottom: 20px;
        }

        .search-input-box {
            position: relative;
            min-width: 260px;
        }

        .search-input-box i {
            position: absolute;
            left: 14px;
            top: 50%;
            transform: translateY(-50%);
            color: var(--text-muted);
        }

        .form-control {
            width: 100%;
            padding: 10px 14px;
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-md);
            color: var(--text-primary);
            font-size: 0.9rem;
            transition: border-color var(--transition-fast);
        }

        .search-input-box .form-control {
            padding-left: 38px;
        }

        .form-control:focus {
            border-color: var(--accent-primary);
        }

        .table-responsive {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
        }

        th {
            padding: 14px 16px;
            font-size: 0.78rem;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: var(--text-muted);
            border-bottom: 1px solid var(--border-color);
            white-space: nowrap;
        }

        td {
            padding: 15px 16px;
            font-size: 0.9rem;
            border-bottom: 1px solid var(--border-color);
            white-space: nowrap;
        }

        tbody tr {
            transition: background-color var(--transition-fast);
        }

        tbody tr:hover {
            background-color: rgba(255, 255, 255, 0.03);
        }

        /* ==========================================================================
           8. VIEW 3: E-COMMERCE STOREFRONT (MARKETPLACE)
           ========================================================================== */
        .store-toolbar {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 16px;
            padding: 18px 22px;
            margin-bottom: 28px;
        }

        .category-pills {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .pill-btn {
            padding: 8px 16px;
            border-radius: var(--radius-full);
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            color: var(--text-secondary);
            font-size: 0.85rem;
            font-weight: 500;
            cursor: pointer;
            transition: all var(--transition-fast);
        }

        .pill-btn:hover, .pill-btn.active {
            background: var(--accent-primary);
            color: #fff;
            border-color: var(--accent-primary);
        }

        .store-filters {
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(275px, 1fr));
            gap: 24px;
        }

        .product-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: all var(--transition-normal);
        }

        .product-card:hover {
            transform: translateY(-6px);
            border-color: var(--border-hover);
            box-shadow: var(--shadow-lg);
        }

        .product-thumb {
            height: 195px;
            background: linear-gradient(145deg, var(--bg-secondary), var(--bg-tertiary));
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            font-size: 4rem;
        }

        .product-badge {
            position: absolute;
            top: 12px;
            left: 12px;
        }

        .wishlist-btn {
            position: absolute;
            top: 12px;
            right: 12px;
            width: 34px;
            height: 34px;
            border-radius: 50%;
            background: var(--bg-glass);
            border: 1px solid var(--border-color);
            color: var(--text-secondary);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all var(--transition-fast);
        }

        .wishlist-btn.liked, .wishlist-btn:hover {
            color: var(--danger);
            border-color: var(--danger);
        }

        .product-body {
            padding: 20px;
            flex: 1;
            display: flex;
            flex-direction: column;
        }

        .product-cat {
            font-size: 0.75rem;
            color: var(--accent-primary);
            font-weight: 600;
            text-transform: uppercase;
            margin-bottom: 6px;
        }

        .product-title {
            font-size: 1.1rem;
            font-weight: 700;
            margin-bottom: 8px;
        }

        .product-desc {
            font-size: 0.86rem;
            color: var(--text-secondary);
            margin-bottom: 16px;
            flex: 1;
        }

        .product-meta {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 16px;
        }

        .product-price {
            font-size: 1.3rem;
            font-weight: 800;
            font-family: var(--font-mono);
        }

        .product-rating {
            display: flex;
            align-items: center;
            gap: 4px;
            font-size: 0.85rem;
            color: var(--warning);
            font-weight: 600;
        }

        /* ==========================================================================
           9. VIEW 4: KANBAN TASK MANAGER
           ========================================================================== */
        .kanban-toolbar {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 16px;
            margin-bottom: 24px;
        }

        .kanban-board {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 24px;
            align-items: start;
        }

        .kanban-column {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            padding: 18px;
            min-height: 460px;
            transition: border-color var(--transition-fast), background-color var(--transition-fast);
        }

        .kanban-column.drag-over {
            border-color: var(--accent-primary);
            background: rgba(99, 102, 241, 0.08);
        }

        .column-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding-bottom: 14px;
            margin-bottom: 16px;
            border-bottom: 1px solid var(--border-color);
        }

        .column-title {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 700;
            font-size: 1rem;
        }

        .status-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
        }

        .task-list {
            display: flex;
            flex-direction: column;
            gap: 14px;
            min-height: 360px;
        }

        .task-card {
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-md);
            padding: 16px;
            cursor: grab;
            transition: all var(--transition-fast);
            position: relative;
        }

        .task-card:active {
            cursor: grabbing;
        }

        .task-card:hover {
            border-color: var(--accent-primary);
            transform: translateY(-2px);
            box-shadow: var(--shadow-sm);
        }

        .task-card.dragging {
            opacity: 0.45;
            transform: scale(0.98);
        }

        .task-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
        }

        .task-title {
            font-weight: 600;
            font-size: 0.96rem;
            margin-bottom: 6px;
        }

        .task-desc {
            font-size: 0.83rem;
            color: var(--text-secondary);
            margin-bottom: 14px;
        }

        .task-footer {
            display: flex;
            align-items: center;
            justify-content: space-between;
            font-size: 0.78rem;
            color: var(--text-muted);
            padding-top: 10px;
            border-top: 1px solid var(--border-color);
        }

        .task-move-btns {
            display: flex;
            gap: 6px;
        }

        .move-btn {
            background: var(--bg-tertiary);
            border: 1px solid var(--border-color);
            color: var(--text-secondary);
            border-radius: 6px;
            padding: 3px 8px;
            font-size: 0.75rem;
            cursor: pointer;
        }

        .move-btn:hover {
            background: var(--accent-primary);
            color: #fff;
        }

        /* ==========================================================================
           10. VIEW 5: SETTINGS & SYSTEM CUSTOMIZER
           ========================================================================== */
        .settings-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 24px;
        }

        .settings-card {
            padding: 28px;
        }

        .settings-card h3 {
            font-size: 1.2rem;
            margin-bottom: 8px;
        }

        .settings-card > p {
            color: var(--text-secondary);
            font-size: 0.9rem;
            margin-bottom: 24px;
        }

        .theme-options {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 14px;
            margin-bottom: 24px;
        }

        .theme-box {
            border: 2px solid var(--border-color);
            border-radius: var(--radius-md);
            padding: 16px;
            text-align: center;
            cursor: pointer;
            transition: all var(--transition-fast);
            background: var(--bg-secondary);
        }

        .theme-box.active {
            border-color: var(--accent-primary);
            box-shadow: 0 0 15px var(--accent-glow);
        }

        .theme-preview-circle {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            margin: 0 auto 10px;
        }

        .form-group {
            margin-bottom: 18px;
        }

        .form-group label {
            display: block;
            font-size: 0.88rem;
            font-weight: 600;
            margin-bottom: 8px;
            color: var(--text-secondary);
        }

        /* ==========================================================================
           11. DRAWERS, MODALS & TOAST NOTIFICATIONS
           ========================================================================== */
        /* Shopping Cart Drawer */
        .drawer-overlay {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.65);
            backdrop-filter: blur(4px);
            z-index: 2000;
            opacity: 0;
            visibility: hidden;
            transition: all var(--transition-normal);
        }

        .drawer-overlay.open {
            opacity: 1;
            visibility: visible;
        }

        .cart-drawer {
            position: fixed;
            top: 0;
            right: 0;
            width: 100%;
            max-width: 440px;
            height: 100vh;
            background: var(--bg-secondary);
            border-left: 1px solid var(--border-color);
            z-index: 2001;
            display: flex;
            flex-direction: column;
            transform: translateX(100%);
            transition: transform var(--transition-normal);
            box-shadow: var(--shadow-lg);
        }

        .cart-drawer.open {
            transform: translateX(0);
        }

        .drawer-header {
            padding: 22px 24px;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .drawer-body {
            flex: 1;
            overflow-y: auto;
            padding: 20px 24px;
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        .cart-item {
            display: flex;
            align-items: center;
            gap: 14px;
            padding: 14px;
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-md);
        }

        .cart-item-icon {
            width: 52px;
            height: 52px;
            border-radius: 12px;
            background: var(--bg-tertiary);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.6rem;
            flex-shrink: 0;
        }

        .cart-item-info {
            flex: 1;
        }

        .cart-item-title {
            font-weight: 600;
            font-size: 0.95rem;
            margin-bottom: 4px;
        }

        .cart-item-price {
            font-family: var(--font-mono);
            font-size: 0.88rem;
            color: var(--accent-primary);
            font-weight: 700;
        }

        .qty-controls {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .qty-btn {
            width: 28px;
            height: 28px;
            border-radius: 6px;
            border: 1px solid var(--border-color);
            background: var(--bg-tertiary);
            color: var(--text-primary);
            cursor: pointer;
            font-weight: 700;
        }

        .drawer-footer {
            padding: 20px 24px;
            border-top: 1px solid var(--border-color);
            background: var(--bg-primary);
        }

        .promo-box {
            display: flex;
            gap: 8px;
            margin-bottom: 16px;
        }

        .summary-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            font-size: 0.92rem;
            color: var(--text-secondary);
        }

        .summary-total {
            display: flex;
            justify-content: space-between;
            margin: 14px 0 18px;
            padding-top: 12px;
            border-top: 1px dashed var(--border-color);
            font-size: 1.2rem;
            font-weight: 800;
            color: var(--text-primary);
        }

        /* Modal System */
        .modal-backdrop {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.72);
            backdrop-filter: blur(6px);
            z-index: 3000;
            display: none;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .modal-backdrop.active {
            display: flex;
            animation: fadeIn 0.25s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .modal-dialog {
            width: 100%;
            max-width: 500px;
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-xl);
            padding: 28px;
            box-shadow: var(--shadow-lg);
            animation: scaleUp 0.3s cubic-bezier(0.16, 1, 0.3, 1);
        }

        @keyframes scaleUp {
            from { transform: scale(0.92); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        /* Toast Container */
        .toast-container {
            position: fixed;
            bottom: 24px;
            right: 24px;
            z-index: 4000;
            display: flex;
            flex-direction: column;
            gap: 12px;
            max-width: 360px;
            width: calc(100% - 48px);
        }

        .toast {
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            border-left: 4px solid var(--accent-primary);
            border-radius: var(--radius-md);
            padding: 14px 18px;
            box-shadow: var(--shadow-lg);
            display: flex;
            align-items: center;
            gap: 12px;
            animation: slideInRight 0.35s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .toast.success { border-left-color: var(--success); }
        .toast.warning { border-left-color: var(--warning); }
        .toast.danger { border-left-color: var(--danger); }

        @keyframes slideInRight {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        /* Footer */
        footer {
            background: var(--bg-secondary);
            border-top: 1px solid var(--border-color);
            padding: 48px 0 28px;
            margin-top: auto;
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 1.5fr 1fr 1fr 1fr;
            gap: 36px;
            margin-bottom: 36px;
        }

        .footer-col h4 {
            font-size: 1rem;
            margin-bottom: 16px;
            color: var(--text-primary);
        }

        .footer-col ul {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .footer-col a {
            color: var(--text-secondary);
            font-size: 0.9rem;
            transition: color var(--transition-fast);
        }

        .footer-col a:hover {
            color: var(--accent-primary);
        }

        .footer-bottom {
            padding-top: 24px;
            border-top: 1px solid var(--border-color);
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 16px;
            font-size: 0.85rem;
            color: var(--text-muted);
        }

        /* ==========================================================================
           12. RESPONSIVE BREAKPOINTS
           ========================================================================== */
        @media (max-width: 1080px) {
            .hero-section {
                grid-template-columns: 1fr;
                text-align: center;
            }
            .hero-subtitle {
                margin-left: auto;
                margin-right: auto;
            }
            .hero-cta-group {
                justify-content: center;
            }
            .charts-layout {
                grid-template-columns: 1fr;
            }
            .kanban-board {
                grid-template-columns: 1fr;
            }
            .settings-grid {
                grid-template-columns: 1fr;
            }
            .footer-grid {
                grid-template-columns: 1fr 1fr;
            }
        }

        @media (max-width: 820px) {
            .nav-links {
                position: fixed;
                top: var(--header-height);
                left: 0;
                right: 0;
                background: var(--bg-secondary);
                border-radius: 0;
                flex-direction: column;
                padding: 16px;
                border-bottom: 1px solid var(--border-color);
                display: none;
            }
            .nav-links.mobile-open {
                display: flex;
            }
            .nav-item {
                width: 100%;
                justify-content: flex-start;
                padding: 12px 16px;
            }
            .mobile-menu-btn {
                display: inline-flex;
            }
            .footer-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

    <!-- Ambient Background Effects -->
    <div class="ambient-canvas">
        <div class="orb orb-1"></div>
        <div class="orb orb-2"></div>
        <div class="orb orb-3"></div>
    </div>

    <!-- ======================================================================
         HEADER / NAVIGATION BAR
         ====================================================================== -->
    <header class="navbar">
        <div class="container nav-container">
            <div class="brand" onclick="App.switchView('landing')">
                <div class="brand-logo"><i class="fa-solid fa-atom"></i></div>
                <span>NEXUS <span class="gradient-text">OS</span></span>
            </div>

            <nav class="nav-links" id="mainNav">
                <button class="nav-item active" data-view="landing" onclick="App.switchView('landing')">
                    <i class="fa-solid fa-house"></i> Asosiy
                </button>
                <button class="nav-item" data-view="dashboard" onclick="App.switchView('dashboard')">
                    <i class="fa-solid fa-chart-line"></i> Analitika
                </button>
                <button class="nav-item" data-view="store" onclick="App.switchView('store')">
                    <i class="fa-solid fa-bag-shopping"></i> Market
                </button>
                <button class="nav-item" data-view="kanban" onclick="App.switchView('kanban')">
                    <i class="fa-solid fa-list-check"></i> Vazifalar
                </button>
                <button class="nav-item" data-view="settings" onclick="App.switchView('settings')">
                    <i class="fa-solid fa-sliders"></i> Sozlamalar
                </button>
            </nav>

            <div class="nav-actions">
                <button class="btn btn-secondary btn-icon" id="quickThemeBtn" title="Mavzuni o'zgartirish" onclick="App.cycleTheme()">
                    <i class="fa-solid fa-palette"></i>
                </button>
                <button class="btn btn-secondary btn-icon cart-trigger" title="Savatcha" onclick="Cart.toggleDrawer(true)">
                    <i class="fa-solid fa-cart-shopping"></i>
                    <span class="cart-badge" id="navCartCount">0</span>
                </button>
                <button class="btn btn-secondary btn-icon mobile-menu-btn" onclick="App.toggleMobileMenu()">
                    <i class="fa-solid fa-bars"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- ======================================================================
         MAIN CONTENT VIEWS
         ====================================================================== -->
    <main class="container">

        <!-- ==================== VIEW 1: LANDING PAGE ==================== -->
        <section id="view-landing" class="view-section active">
            <div class="hero-section">
                <div class="hero-content">
                    <div class="badge badge-primary hero-tag">
                        <i class="fa-solid fa-sparkles"></i> NEXUS OS v4.2 Enterprise Ekotizimi
                    </div>
                    <h1 class="hero-title">
                        Biznesingizni <span class="gradient-text">Sun'iy Intellekt</span> va Bulutli Texnologiyalar Bilan Boshqaring
                    </h1>
                    <p class="hero-subtitle">
                        Real vaqt rejimidagi analitika, integratsiyalashgan e-commerce platformasi va jamoaviy Kanban boshqaruv tizimi — barchasi bitta yagona tezkor ekotizimda.
                    </p>
                    <div class="hero-cta-group">
                        <button class="btn btn-primary" onclick="App.switchView('dashboard')">
                            <i class="fa-solid fa-rocket"></i> Dashboardni Ochish
                        </button>
                        <button class="btn btn-secondary" onclick="App.switchView('store')">
                            <i class="fa-solid fa-store"></i> Do'konni Ko'rish
                        </button>
                    </div>
                    <div class="hero-stats">
                        <div class="stat-box">
                            <h4>99.99%</h4>
                            <p>Server barqarorligi (Uptime)</p>
                        </div>
                        <div class="stat-box">
                            <h4>48,500+</h4>
                            <p>Faol korporativ mijozlar</p>
                        </div>
                        <div class="stat-box">
                            <h4>3.4x</h4>
                            <p>Sotuvlar o'sish ko'rsatkichi</p>
                        </div>
                    </div>
                </div>

                <div class="hero-visual">
                    <div class="glass-panel preview-window">
                        <div class="window-header">
                            <div class="window-dots">
                                <span></span><span></span><span></span>
                            </div>
                            <span class="badge badge-success"><i class="fa-solid fa-circle"></i> Live Engine Active</span>
                        </div>
                        <div class="code-terminal">
                            <div><span class="code-comment">// NEXUS OS Core Analytics & Commerce API</span></div>
                            <div><span class="code-keyword">const</span> nexus = <span class="code-keyword">new</span> <span class="code-func">NexusEcosystem</span>({</div>
                            <div>&nbsp;&nbsp;region: <span class="code-string">'uz-tashkent-1'</span>,</div>
                            <div>&nbsp;&nbsp;realtimeSync: <span class="code-keyword">true</span>,</div>
                            <div>&nbsp;&nbsp;aiForecasting: <span class="code-keyword">true</span>,</div>
                            <div>&nbsp;&nbsp;throughputLimit: <span class="code-number">125000</span></div>
                            <div>});</div>
                            <br>
                            <div><span class="code-keyword">await</span> nexus.<span class="code-func">initializePipeline</span>();</div>
                            <div><span class="code-comment">// -> Status: 200 OK (Latency: 11ms)</span></div>
                            <div><span class="code-comment">// -> Daromad o'sishi: +28.4% bu oyda</span></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Features Section -->
            <div class="section-header">
                <span class="badge badge-info">Imkoniyatlar</span>
                <h2>Nima Uchun <span class="gradient-text">NEXUS OS</span> Tanlanadi?</h2>
                <p>Zamonaviy kompaniyalar uchun ishlab chiqilgan yuqori unumdorlikka ega modullar to'plami.</p>
            </div>

            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon"><i class="fa-solid fa-chart-pie"></i></div>
                    <h3>Jonli Analitika va Grafiklar</h3>
                    <p>HTML5 Canvas texnologiyasida qurilgan tezkor grafiklar va real vaqtda yangilanuvchi moliyaviy ko'rsatkichlar.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon"><i class="fa-solid fa-cart-flatbed"></i></div>
                    <h3>Aqlli E-Commerce Tizimi</h3>
                    <p>Kategoriyalar bo'yicha filtrlash, promokodlar, savatcha xotirasi va tezkor buyurtma rasmiylashtirish.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon"><i class="fa-solid fa-diagram-project"></i></div>
                    <h3>Interaktiv Kanban Doska</h3>
                    <p>Jamoa vazifalarini Drag & Drop usulida boshqaring, ustuvorlik darajalarini belgilang va jarayonni kuzating.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon"><i class="fa-solid fa-shield-halved"></i></div>
                    <h3>LocalStorage Xotira</h3>
                    <p>Barcha kiritilgan ma'lumotlar, savatcha mahsulotlari va tanlangan dizayn mavzusi brauzeringizda saqlanadi.</p>
                </div>
            </div>

            <!-- Pricing Section -->
            <div class="section-header">
                <span class="badge badge-warning">Tarif Rejalari</span>
                <h2>Moslashuvchan <span class="gradient-text">Obuna Paketlari</span></h2>
                <p>Biznesingiz hajmiga mos keladigan tarifni tanlang. Yillik to'lovda 20% chegirma mavjud.</p>
            </div>

            <div class="pricing-toggle">
                <span>Oylik to'lov</span>
                <label class="switch">
                    <input type="checkbox" id="billingSwitch" onchange="App.toggleBilling()">
                    <span class="slider"></span>
                </label>
                <span>Yillik to'lov <span class="badge badge-success">-20%</span></span>
            </div>

            <div class="pricing-grid">
                <div class="pricing-card">
                    <h3>Startap</h3>
                    <p style="color: var(--text-secondary); font-size: 0.9rem;">Yangi boshlayotgan kichik jamoalar uchun</p>
                    <div class="price-amount" data-monthly="29" data-yearly="23">$29<span>/oy</span></div>
                    <ul class="pricing-features">
                        <li><i class="fa-solid fa-check"></i> 5 tagacha foydalanuvchi</li>
                        <li><i class="fa-solid fa-check"></i> Asosiy analitika paneli</li>
                        <li><i class="fa-solid fa-check"></i> 100 ta mahsulot limiti</li>
                        <li><i class="fa-solid fa-check"></i> Standart texnik yordam</li>
                    </ul>
                    <button class="btn btn-outline" onclick="Toast.show('Startap tarifi tanlandi!', 'success')">Tanlash</button>
                </div>

                <div class="pricing-card popular">
                    <span class="badge badge-primary popular-ribbon">Eng Ommabop</span>
                    <h3>Biznes Pro</h3>
                    <p style="color: var(--text-secondary); font-size: 0.9rem;">O'sib borayotgan kompaniyalar uchun</p>
                    <div class="price-amount" data-monthly="79" data-yearly="63">$79<span>/oy</span></div>
                    <ul class="pricing-features">
                        <li><i class="fa-solid fa-check"></i> 25 tagacha foydalanuvchi</li>
                        <li><i class="fa-solid fa-check"></i> Cheksiz jonli analitika</li>
                        <li><i class="fa-solid fa-check"></i> Cheksiz e-commerce mahsulotlar</li>
                        <li><i class="fa-solid fa-check"></i> AI sotuv prognozlari</li>
                        <li><i class="fa-solid fa-check"></i> 24/7 tezkor yordam</li>
                    </ul>
                    <button class="btn btn-primary" onclick="Toast.show('Biznes Pro tarifi tanlandi!', 'success')">Boshlash</button>
                </div>

                <div class="pricing-card">
                    <h3>Korporativ</h3>
                    <p style="color: var(--text-secondary); font-size: 0.9rem;">Yirik tashkilotlar va tarmoqlar uchun</p>
                    <div class="price-amount" data-monthly="199" data-yearly="159">$199<span>/oy</span></div>
                    <ul class="pricing-features">
                        <li><i class="fa-solid fa-check"></i> Cheksiz foydalanuvchilar</li>
                        <li><i class="fa-solid fa-check"></i> Shaxsiy bulutli server</li>
                        <li><i class="fa-solid fa-check"></i> Maxsus API integratsiyalar</li>
                        <li><i class="fa-solid fa-check"></i> Shaxsiy menejer xizmati</li>
                    </ul>
                    <button class="btn btn-outline" onclick="Toast.show('Korporativ bo\'lim bilan bog\'lanildi!', 'info')">Bog'lanish</button>
                </div>
            </div>
        </section>

        <!-- ==================== VIEW 2: ANALYTICS DASHBOARD ==================== -->
        <section id="view-dashboard" class="view-section">
            <div class="dashboard-header">
                <div>
                    <h2 style="font-size: 1.85rem; font-weight: 800;">Boshqaruv va Analitika Paneli</h2>
                    <p style="color: var(--text-secondary);">Real vaqtdagi moliyaviy oqimlar va mijozlar faolligi</p>
                </div>
                <div style="display: flex; gap: 10px; flex-wrap: wrap;">
                    <button class="btn btn-secondary" onclick="Dashboard.simulateLiveTraffic()">
                        <i class="fa-solid fa-bolt"></i> Jonli Ma'lumot Yangilash
                    </button>
                    <button class="btn btn-primary" onclick="Dashboard.exportCSV()">
                        <i class="fa-solid fa-download"></i> Hisobotni Yuklash (CSV)
                    </button>
                </div>
            </div>

            <!-- KPI Cards -->
            <div class="kpi-grid">
                <div class="kpi-card">
                    <div class="kpi-top">
                        <span class="kpi-title">Umumiy Daromad</span>
                        <div class="kpi-icon badge-primary"><i class="fa-solid fa-dollar-sign"></i></div>
                    </div>
                    <div class="kpi-value" id="kpiRevenue">$142,850</div>
                    <div class="kpi-trend trend-up"><i class="fa-solid fa-arrow-trend-up"></i> +18.4% o'tgan oyga nisbatan</div>
                </div>

                <div class="kpi-card">
                    <div class="kpi-top">
                        <span class="kpi-title">Faol Foydalanuvchilar</span>
                        <div class="kpi-icon badge-success"><i class="fa-solid fa-users"></i></div>
                    </div>
                    <div class="kpi-value" id="kpiUsers">24,910</div>
                    <div class="kpi-trend trend-up"><i class="fa-solid fa-arrow-trend-up"></i> +12.1% yangi obunachilar</div>
                </div>

                <div class="kpi-card">
                    <div class="kpi-top">
                        <span class="kpi-title">Yakunlangan Buyurtmalar</span>
                        <div class="kpi-icon badge-warning"><i class="fa-solid fa-bag-shopping"></i></div>
                    </div>
                    <div class="kpi-value" id="kpiOrders">3,842</div>
                    <div class="kpi-trend trend-up"><i class="fa-solid fa-arrow-trend-up"></i> +9.7% konversiya</div>
                </div>

                <div class="kpi-card">
                    <div class="kpi-top">
                        <span class="kpi-title">Server Yuklanishi</span>
                        <div class="kpi-icon badge-info"><i class="fa-solid fa-microchip"></i></div>
                    </div>
                    <div class="kpi-value" id="kpiServer">28.4%</div>
                    <div class="kpi-trend trend-up"><i class="fa-solid fa-check-circle"></i> Optimal holatda</div>
                </div>
            </div>

            <!-- Interactive HTML5 Canvas Charts -->
            <div class="charts-layout">
                <div class="glass-panel chart-card">
                    <div class="chart-card-header">
                        <div>
                            <h3 style="font-size: 1.1rem;">Oylik Daromad Dinamikasi</h3>
                            <p style="font-size: 0.82rem; color: var(--text-secondary);">2026-yil kesimidagi tushumlar ($ mingda)</p>
                        </div>
                        <select class="form-control" style="width: auto;" id="chartYearSelect" onchange="Dashboard.renderCharts()">
                            <option value="2026">2026-yil</option>
                            <option value="2025">2025-yil</option>
                        </select>
                    </div>
                    <div class="canvas-wrapper">
                        <canvas id="revenueChart"></canvas>
                    </div>
                </div>

                <div class="glass-panel chart-card">
                    <div class="chart-card-header">
                        <div>
                            <h3 style="font-size: 1.1rem;">Trafik Manbalari</h3>
                            <p style="font-size: 0.82rem; color: var(--text-secondary);">Mijozlar tashrif kanallari ulushi</p>
                        </div>
                    </div>
                    <div class="canvas-wrapper">
                        <canvas id="trafficChart"></canvas>
                    </div>
                </div>
            </div>

            <!-- Transactions Table -->
            <div class="glass-panel table-card">
                <div class="table-controls">
                    <h3 style="font-size: 1.15rem;">So'nggi Moliyaviy Tranzaksiyalar</h3>
                    <div style="display: flex; gap: 12px; flex-wrap: wrap;">
                        <div class="search-input-box">
                            <i class="fa-solid fa-magnifying-glass"></i>
                            <input type="text" id="txSearchInput" class="form-control" placeholder="Mijoz yoki ID bo'yicha qidirish..." oninput="Dashboard.filterTransactions()">
                        </div>
                        <select id="txStatusFilter" class="form-control" style="width: auto;" onchange="Dashboard.filterTransactions()">
                            <option value="all">Barcha holatlar</option>
                            <option value="Completed">To'langan</option>
                            <option value="Pending">Kutilmoqda</option>
                            <option value="Failed">Bekor qilingan</option>
                        </select>
                    </div>
                </div>

                <div class="table-responsive">
                    <table>
                        <thead>
                            <tr>
                                <th>Tranzaksiya ID</th>
                                <th>Mijoz / Kompaniya</th>
                                <th>Xizmat Turi</th>
                                <th>Sana</th>
                                <th>Summa</th>
                                <th>Holat</th>
                            </tr>
                        </thead>
                        <tbody id="transactionsTableBody">
                            <!-- JS orqali to'ldiriladi -->
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- ==================== VIEW 3: E-COMMERCE STOREFRONT ==================== -->
        <section id="view-store" class="view-section">
            <div class="dashboard-header">
                <div>
                    <h2 style="font-size: 1.85rem; font-weight: 800;">NEXUS Raqamli & Texno Market</h2>
                    <p style="color: var(--text-secondary);">Zamonaviy gadjetlar, SaaS litsenziyalar va bulutli xizmatlar do'koni</p>
                </div>
                <button class="btn btn-primary" onclick="Cart.toggleDrawer(true)">
                    <i class="fa-solid fa-bag-shopping"></i> Savatchani Ochish (<span id="storeHeaderCartCount">0</span>)
                </button>
            </div>

            <div class="glass-panel store-toolbar">
                <div class="category-pills" id="storeCategoryPills">
                    <button class="pill-btn active" data-cat="all" onclick="Store.setCategory('all', this)">Barchasi</button>
                    <button class="pill-btn" data-cat="Hardware" onclick="Store.setCategory('Hardware', this)">Gadjetlar</button>
                    <button class="pill-btn" data-cat="Software" onclick="Store.setCategory('Software', this)">Dasturiy Ta'minot</button>
                    <button class="pill-btn" data-cat="Cloud" onclick="Store.setCategory('Cloud', this)">Bulut Serverlar</button>
                    <button class="pill-btn" data-cat="AI" onclick="Store.setCategory('AI', this)">AI Modullar</button>
                </div>

                <div class="store-filters">
                    <div class="search-input-box" style="min-width: 220px;">
                        <i class="fa-solid fa-search"></i>
                        <input type="text" id="storeSearchInput" class="form-control" placeholder="Mahsulot qidirish..." oninput="Store.renderProducts()">
                    </div>
                    <select id="storeSortSelect" class="form-control" style="width: auto;" onchange="Store.renderProducts()">
                        <option value="featured">Saralash: Tavsiya etilgan</option>
                        <option value="price-asc">Narx: Arzondan qimmatga</option>
                        <option value="price-desc">Narx: Qimmatdan arzonga</option>
                        <option value="rating">Reyting bo'yicha</option>
                    </select>
                </div>
            </div>

            <div class="products-grid" id="productsGrid">
                <!-- JS orqali mahsulotlar yuklanadi -->
            </div>
        </section>

        <!-- ==================== VIEW 4: KANBAN TASK MANAGER ==================== -->
        <section id="view-kanban" class="view-section">
            <div class="kanban-toolbar">
                <div>
                    <h2 style="font-size: 1.85rem; font-weight: 800;">Loyihalar va Vazifalar Doskasi</h2>
                    <p style="color: var(--text-secondary);">Kartochkalarni sudrab (Drag & Drop) yoki tugmalar orqali bosqichlarga o'tkazing</p>
                </div>
                <button class="btn btn-primary" onclick="Kanban.openNewTaskModal()">
                    <i class="fa-solid fa-plus"></i> Yangi Vazifa Qo'shish
                </button>
            </div>

            <div class="kanban-board">
                <!-- Column 1: Rejalashtirilgan -->
                <div class="kanban-column" data-status="todo" ondragover="Kanban.allowDrop(event)" ondragleave="Kanban.leaveDrop(event)" ondrop="Kanban.drop(event, 'todo')">
                    <div class="column-header">
                        <div class="column-title">
                            <span class="status-dot" style="background: var(--info);"></span>
                            Rejalashtirilgan
                        </div>
                        <span class="badge badge-info" id="count-todo">0</span>
                    </div>
                    <div class="task-list" id="list-todo"></div>
                </div>

                <!-- Column 2: Jarayonda -->
                <div class="kanban-column" data-status="inprogress" ondragover="Kanban.allowDrop(event)" ondragleave="Kanban.leaveDrop(event)" ondrop="Kanban.drop(event, 'inprogress')">
                    <div class="column-header">
                        <div class="column-title">
                            <span class="status-dot" style="background: var(--warning);"></span>
                            Jarayonda
                        </div>
                        <span class="badge badge-warning" id="count-inprogress">0</span>
                    </div>
                    <div class="task-list" id="list-inprogress"></div>
                </div>

                <!-- Column 3: Bajarilgan -->
                <div class="kanban-column" data-status="done" ondragover="Kanban.allowDrop(event)" ondragleave="Kanban.leaveDrop(event)" ondrop="Kanban.drop(event, 'done')">
                    <div class="column-header">
                        <div class="column-title">
                            <span class="status-dot" style="background: var(--success);"></span>
                            Bajarilgan
                        </div>
                        <span class="badge badge-success" id="count-done">0</span>
                    </div>
                    <div class="task-list" id="list-done"></div>
                </div>
            </div>
        </section>

        <!-- ==================== VIEW 5: SETTINGS & CUSTOMIZER ==================== -->
        <section id="view-settings" class="view-section">
            <div class="dashboard-header">
                <div>
                    <h2 style="font-size: 1.85rem; font-weight: 800;">Tizim Sozlamalari</h2>
                    <p style="color: var(--text-secondary);">Interfeys ko'rinishi, profil ma'lumotlari va xotira boshqaruvi</p>
                </div>
            </div>

            <div class="settings-grid">
                <div class="glass-panel settings-card">
                    <h3>Interfeys Mavzusi (Theme)</h3>
                    <p>Ko'zingizga qulay bo'lgan ranglar sxemasini tanlang. Tanlov avtomatik saqlanadi.</p>
                    
                    <div class="theme-options">
                        <div class="theme-box active" id="theme-opt-dark" onclick="App.setTheme('dark')">
                            <div class="theme-preview-circle" style="background: linear-gradient(135deg, #090d16, #6366f1);"></div>
                            <strong>Tungi (Dark)</strong>
                        </div>
                        <div class="theme-box" id="theme-opt-light" onclick="App.setTheme('light')">
                            <div class="theme-preview-circle" style="background: linear-gradient(135deg, #f8fafc, #4f46e5); border: 1px solid #cbd5e1;"></div>
                            <strong>Kunduzgi (Light)</strong>
                        </div>
                        <div class="theme-box" id="theme-opt-cyberpunk" onclick="App.setTheme('cyberpunk')">
                            <div class="theme-preview-circle" style="background: linear-gradient(135deg, #05020a, #00f5d4, #ff007f);"></div>
                            <strong>Cyberpunk</strong>
                        </div>
                    </div>

                    <h3 style="margin-top: 28px;">Ma'lumotlarni Boshqarish</h3>
                    <p>Brauzer xotirasidagi barcha o'zgarishlarni dastlabki holatiga qaytarish.</p>
                    <button class="btn btn-danger" onclick="App.resetAllData()">
                        <i class="fa-solid fa-rotate-left"></i> Barcha Ma'lumotlarni Tozalash (Reset)
                    </button>
                </div>

                <div class="glass-panel settings-card">
                    <h3>Kompaniya Profili</h3>
                    <p>Hisobotlar va shartnomalarda ko'rinadigan tashkilot ma'lumotlari.</p>
                    
                    <form id="profileForm" onsubmit="App.saveProfile(event)">
                        <div class="form-group">
                            <label>Kompaniya Nomi</label>
                            <input type="text" id="compNameInput" class="form-control" value="NEXUS Tech Uzbekistan" required>
                        </div>
                        <div class="form-group">
                            <label>Administrator Email</label>
                            <input type="email" id="compEmailInput" class="form-control" value="admin@nexus-os.uz" required>
                        </div>
                        <div class="form-group">
                            <label>Asosiy Valyuta</label>
                            <select id="compCurrencyInput" class="form-control">
                                <option value="USD">AQSH Dollari ($ USD)</option>
                                <option value="UZS">O'zbek So'mi (UZS)</option>
                                <option value="EUR">Yevro (€ EUR)</option>
                            </select>
                        </div>
                        <button type="submit" class="btn btn-primary">
                            <i class="fa-solid fa-floppy-disk"></i> O'zgarishlarni Saqlash
                        </button>
                    </form>
                </div>
            </div>
        </section>

    </main>

    <!-- ======================================================================
         SHOPPING CART DRAWER (YON SAVATCHA PANELI)
         ====================================================================== -->
    <div class="drawer-overlay" id="cartOverlay" onclick="Cart.toggleDrawer(false)"></div>
    <aside class="cart-drawer" id="cartDrawer">
        <div class="drawer-header">
            <h3 style="font-size: 1.2rem; display: flex; align-items: center; gap: 10px;">
                <i class="fa-solid fa-cart-shopping" style="color: var(--accent-primary);"></i> Savatchangiz
            </h3>
            <button class="btn btn-secondary btn-icon btn-sm" onclick="Cart.toggleDrawer(false)">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div class="drawer-body" id="cartItemsContainer">
            <!-- Savatcha elementlari -->
        </div>

        <div class="drawer-footer">
            <div class="promo-box">
                <input type="text" id="promoInput" class="form-control" placeholder="Promokod (masalan: NEXUS20)">
                <button class="btn btn-secondary" onclick="Cart.applyPromo()">Qo'llash</button>
            </div>
            <div class="summary-row">
                <span>Oraliq summa:</span>
                <span id="cartSubtotal">$0.00</span>
            </div>
            <div class="summary-row">
                <span>Chegirma:</span>
                <span id="cartDiscount" style="color: var(--success);">-$0.00</span>
            </div>
            <div class="summary-total">
                <span>Jami to'lov:</span>
                <span id="cartTotal">$0.00</span>
            </div>
            <button class="btn btn-primary" style="width: 100%;" onclick="Cart.openCheckoutModal()">
                <i class="fa-solid fa-credit-card"></i> Buyurtmani Rasmiylashtirish
            </button>
        </div>
    </aside>

    <!-- ======================================================================
         MODALS (YANGI VAZIFA & TO'LOV OYNASI)
         ====================================================================== -->
    <!-- New Task Modal -->
    <div class="modal-backdrop" id="taskModal">
        <div class="modal-dialog">
            <div class="modal-header">
                <h3>Yangi Vazifa Yaratish</h3>
                <button class="btn btn-secondary btn-icon btn-sm" onclick="Kanban.closeNewTaskModal()">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <form onsubmit="Kanban.addTask(event)">
                <div class="form-group">
                    <label>Vazifa Sarlavhasi</label>
                    <input type="text" id="newTaskTitle" class="form-control" placeholder="Masalan: API xavfsizligini tekshirish" required>
                </div>
                <div class="form-group">
                    <label>Qisqacha Tavsif</label>
                    <textarea id="newTaskDesc" class="form-control" rows="3" placeholder="Vazifa tafsilotlarini kiriting..." required></textarea>
                </div>
                <div class="form-group">
                    <label>Ustuvorlik Darajasi</label>
                    <select id="newTaskPriority" class="form-control">
                        <option value="high">Yuqori (High)</option>
                        <option value="medium" selected>O'rtacha (Medium)</option>
                        <option value="low">Past (Low)</option>
                    </select>
                </div>
                <div style="display: flex; justify-content: flex-end; gap: 10px; margin-top: 20px;">
                    <button type="button" class="btn btn-secondary" onclick="Kanban.closeNewTaskModal()">Bekor qilish</button>
                    <button type="submit" class="btn btn-primary">Qo'shish</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Checkout Modal -->
    <div class="modal-backdrop" id="checkoutModal">
        <div class="modal-dialog">
            <div class="modal-header">
                <h3>To'lovni Tasdiqlash</h3>
                <button class="btn btn-secondary btn-icon btn-sm" onclick="Cart.closeCheckoutModal()">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <form onsubmit="Cart.completeOrder(event)">
                <div class="form-group">
                    <label>Ism va Familiyangiz</label>
                    <input type="text" id="checkoutName" class="form-control" placeholder="Azizbek Karimov" required>
                </div>
                <div class="form-group">
                    <label>Telefon Raqam</label>
                    <input type="tel" id="checkoutPhone" class="form-control" placeholder="+998 90 123 45 67" required>
                </div>
                <div class="form-group">
                    <label>To'lov Tizimi</label>
                    <select class="form-control">
                        <option>Uzcard / Humo (Tezkor to'lov)</option>
                        <option>Visa / Mastercard</option>
                        <option>Payme / Click</option>
                    </select>
                </div>
                <div style="background: var(--bg-primary); padding: 14px; border-radius: var(--radius-md); margin-bottom: 18px; display: flex; justify-content: space-between; font-weight: 700;">
                    <span>To'lanadigan summa:</span>
                    <span id="checkoutModalTotal" class="gradient-text">$0.00</span>
                </div>
                <button type="submit" class="btn btn-primary" style="width: 100%;">
                    <i class="fa-solid fa-lock"></i> Xavfsiz To'lash
                </button>
            </form>
        </div>
    </div>

    <!-- Toast Notifications Container -->
    <div class="toast-container" id="toastContainer"></div>

    <!-- ======================================================================
         FOOTER
         ====================================================================== -->
    <footer>
        <div class="container">
            <div class="footer-grid">
                <div class="footer-col">
                    <div class="brand" style="margin-bottom: 14px;">
                        <div class="brand-logo"><i class="fa-solid fa-atom"></i></div>
                        <span>NEXUS <span class="gradient-text">OS</span></span>
                    </div>
                    <p style="color: var(--text-secondary); font-size: 0.9rem; max-width: 300px;">
                        Kelajak bizneslari uchun yaratilgan integratsiyalashgan SaaS, E-Commerce va Analitika ekotizimi.
                    </p>
                </div>
                <div class="footer-col">
                    <h4>Platforma</h4>
                    <ul>
                        <li><a href="javascript:void(0)" onclick="App.switchView('dashboard')">Analitika Paneli</a></li>
                        <li><a href="javascript:void(0)" onclick="App.switchView('store')">Raqamli Market</a></li>
                        <li><a href="javascript:void(0)" onclick="App.switchView('kanban')">Kanban Boshqaruv</a></li>
                        <li><a href="javascript:void(0)" onclick="App.switchView('settings')">Sozlamalar</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h4>Resurslar</h4>
                    <ul>
                        <li><a href="javascript:void(0)" onclick="Toast.show('API hujjatlari tez orada ochiladi', 'info')">API Hujjatlar</a></li>
                        <li><a href="javascript:void(0)" onclick="Toast.show('Tizim holati: 100% ishlamoqda', 'success')">Server Holati</a></li>
                        <li><a href="javascript:void(0)" onclick="Toast.show('Xavfsizlik sertifikati faol', 'info')">Xavfsizlik</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h4>Aloqa</h4>
                    <ul>
                        <li><a href="mailto:info@nexus-os.uz"><i class="fa-solid fa-envelope"></i> info@nexus-os.uz</a></li>
                        <li><a href="tel:+998712000000"><i class="fa-solid fa-phone"></i> +998 (71) 200-00-00</a></li>
                        <li><span style="color: var(--text-secondary); font-size: 0.9rem;"><i class="fa-solid fa-location-dot"></i> Toshkent, IT Park</span></li>
                    </ul>
                </div>
            </div>
            <div class="footer-bottom">
                <span>&copy; 2026 NEXUS OS Ekotizimi. Barcha huquqlar himoyalangan.</span>
                <span>O'zbekistonda <i class="fa-solid fa-heart" style="color: var(--danger);"></i> bilan ishlab chiqilgan</span>
            </div>
        </div>
    </footer>

    <!-- ======================================================================
         JAVASCRIPT ARCHITECTURE (MODULAR SPA ENGINE)
         ====================================================================== -->
    <script>
        /**
         * 1. TOAST NOTIFICATION SYSTEM
         * Foydalanuvchiga chiroyli bildirishnomalar ko'rsatish moduli
         */
        const Toast = {
            show(message, type = 'info') {
                const container = document.getElementById('toastContainer');
                const toast = document.createElement('div');
                toast.className = `toast ${type}`;
                
                const icons = {
                    success: 'fa-circle-check',
                    warning: 'fa-triangle-exclamation',
                    danger: 'fa-circle-xmark',
                    info: 'fa-circle-info'
                };
                const colors = {
                    success: 'var(--success)',
                    warning: 'var(--warning)',
                    danger: 'var(--danger)',
                    info: 'var(--accent-primary)'
                };

                toast.innerHTML = `
                    <i class="fa-solid ${icons[type] || icons.info}" style="color: ${colors[type]}; font-size: 1.2rem;"></i>
                    <span style="font-size: 0.9rem; font-weight: 500; flex: 1;">${message}</span>
                `;

                container.appendChild(toast);

                setTimeout(() => {
                    toast.style.opacity = '0';
                    toast.style.transform = 'translateX(100%)';
                    toast.style.transition = 'all 0.3s ease';
                    setTimeout(() => toast.remove(), 300);
                }, 3200);
            }
        };

        /**
         * 2. CORE APPLICATION CONTROLLER
         * Navigatsiya, Mavzular (Theme) va LocalStorage boshqaruvi
         */
        const App = {
            state: {
                currentView: 'landing',
                theme: localStorage.getItem('nexus_theme') || 'dark',
                profile: JSON.parse(localStorage.getItem('nexus_profile')) || {
                    name: 'NEXUS Tech Uzbekistan',
                    email: 'admin@nexus-os.uz',
                    currency: 'USD'
                }
            },

            init() {
                this.setTheme(this.state.theme, false);
                this.loadProfileToForm();
                Dashboard.init();
                Store.init();
                Cart.init();
                Kanban.init();

                // Oyna o'lchami o'zgarganda grafiklarni qayta chizish
                window.addEventListener('resize', () => {
                    if (this.state.currentView === 'dashboard') {
                        Dashboard.renderCharts();
                    }
                });
            },

            switchView(viewName) {
                this.state.currentView = viewName;

                // Barcha bo'limlarni yashirish
                document.querySelectorAll('.view-section').forEach(sec => {
                    sec.classList.remove('active');
                });

                // Tanlangan bo'limni ko'rsatish
                const target = document.getElementById(`view-${viewName}`);
                if (target) target.classList.add('active');

                // Navbar tugmalarini yangilash
                document.querySelectorAll('.nav-item').forEach(btn => {
                    btn.classList.toggle('active', btn.dataset.view === viewName);
                });

                // Mobil menyuni yopish
                document.getElementById('mainNav').classList.remove('mobile-open');

                // Dashboard ochilganda grafiklarni chizish
                if (viewName === 'dashboard') {
                    setTimeout(() => Dashboard.renderCharts(), 60);
                }

                window.scrollTo({ top: 0, behavior: 'smooth' });
            },

            toggleMobileMenu() {
                document.getElementById('mainNav').classList.toggle('mobile-open');
            },

            setTheme(themeName, notify = true) {
                this.state.theme = themeName;
                document.documentElement.setAttribute('data-theme', themeName);
                localStorage.setItem('nexus_theme', themeName);

                document.querySelectorAll('.theme-box').forEach(box => box.classList.remove('active'));
                const activeBox = document.getElementById(`theme-opt-${themeName}`);
                if (activeBox) activeBox.classList.add('active');

                if (this.state.currentView === 'dashboard') {
                    Dashboard.renderCharts();
                }

                if (notify) {
                    const labels = { dark: 'Tungi', light: 'Kunduzgi', cyberpunk: 'Cyberpunk' };
                    Toast.show(`${labels[themeName]} mavzu faollashtirildi`, 'info');
                }
            },

            cycleTheme() {
                const order = ['dark', 'light', 'cyberpunk'];
                const nextIdx = (order.indexOf(this.state.theme) + 1) % order.length;
                this.setTheme(order[nextIdx]);
            },

            toggleBilling() {
                const isYearly = document.getElementById('billingSwitch').checked;
                document.querySelectorAll('.price-amount').forEach(el => {
                    const price = isYearly ? el.dataset.yearly : el.dataset.monthly;
                    el.innerHTML = `$${price}<span>/oy</span>`;
                });
            },

            loadProfileToForm() {
                document.getElementById('compNameInput').value = this.state.profile.name;
                document.getElementById('compEmailInput').value = this.state.profile.email;
                document.getElementById('compCurrencyInput').value = this.state.profile.currency;
            },

            saveProfile(e) {
                e.preventDefault();
                this.state.profile = {
                    name: document.getElementById('compNameInput').value,
                    email: document.getElementById('compEmailInput').value,
                    currency: document.getElementById('compCurrencyInput').value
                };
                localStorage.setItem('nexus_profile', JSON.stringify(this.state.profile));
                Toast.show('Kompaniya profili muvaffaqiyatli saqlandi!', 'success');
            },

            resetAllData() {
                localStorage.clear();
                Toast.show('Barcha ma\'lumotlar tozalandi. Sahifa yangilanmoqda...', 'warning');
                setTimeout(() => location.reload(), 1200);
            }
        };

        /**
         * 3. ANALYTICS DASHBOARD & HTML5 CANVAS CHARTS MODULE
         */
        const Dashboard = {
            revenue: 142850,
            users: 24910,
            orders: 3842,
            transactions: [
                { id: '#NX-9482', client: 'Uzum Market LLC', service: 'Korporativ API', date: '11.12.2026', amount: 4500, status: 'Completed' },
                { id: '#NX-9481', client: 'Payme Digital', service: 'Bulut Server Cluster', date: '10.12.2026', amount: 2890, status: 'Completed' },
                { id: '#NX-9480', client: 'Toshkent IT Hub', service: 'Biznes Pro Obuna', date: '10.12.2026', amount: 790, status: 'Pending' },
                { id: '#NX-9479', client: 'SilkRoad Logistics', service: 'AI Prognoz Moduli', date: '09.12.2026', amount: 1650, status: 'Completed' },
                { id: '#NX-9478', client: 'Alif Tech Group', service: 'Xavfsizlik Auditi', date: '08.12.2026', amount: 3200, status: 'Completed' },
                { id: '#NX-9477', client: 'Samarqand Textile', service: 'ERP Integratsiya', date: '07.12.2026', amount: 1200, status: 'Failed' }
            ],

            init() {
                this.renderTransactions(this.transactions);
            },

            simulateLiveTraffic() {
                const addRev = Math.floor(Math.random() * 1800) + 450;
                const addUsers = Math.floor(Math.random() * 45) + 12;
                const addOrders = Math.floor(Math.random() * 14) + 3;
                const serverLoad = (Math.random() * 18 + 21).toFixed(1);

                this.revenue += addRev;
                this.users += addUsers;
                this.orders += addOrders;

                document.getElementById('kpiRevenue').textContent = `$${this.revenue.toLocaleString()}`;
                document.getElementById('kpiUsers').textContent = this.users.toLocaleString();
                document.getElementById('kpiOrders').textContent = this.orders.toLocaleString();
                document.getElementById('kpiServer').textContent = `${serverLoad}%`;

                // Yangi tranzaksiya qo'shish
                const clients = ['SmartPay UZ', 'AvtoTech Motors', 'CloudNet Asia', 'FinTech Lab'];
                const newTx = {
                    id: `#NX-${Math.floor(1000 + Math.random() * 9000)}`,
                    client: clients[Math.floor(Math.random() * clients.length)],
                    service: 'SaaS Litsenziya',
                    date: 'Bugun',
                    amount: addRev,
                    status: 'Completed'
                };
                this.transactions.unshift(newTx);
                this.filterTransactions();
                this.renderCharts();

                Toast.show(`Jonli yangilash: +$${addRev} daromad qo'shildi!`, 'success');
            },

            renderTransactions(list) {
                const tbody = document.getElementById('transactionsTableBody');
                if (!list.length) {
                    tbody.innerHTML = `<tr><td colspan="6" style="text-align:center; color: var(--text-muted); padding: 28px;">Hech qanday tranzaksiya topilmadi</td></tr>`;
                    return;
                }

                const statusMap = {
                    Completed: '<span class="badge badge-success">To\'langan</span>',
                    Pending: '<span class="badge badge-warning">Kutilmoqda</span>',
                    Failed: '<span class="badge badge-danger">Bekor qilingan</span>'
                };

                tbody.innerHTML = list.map(tx => `
                    <tr>
                        <td style="font-family: var(--font-mono); font-weight: 600; color: var(--accent-primary);">${tx.id}</td>
                        <td style="font-weight: 600;">${tx.client}</td>
                        <td style="color: var(--text-secondary);">${tx.service}</td>
                        <td style="color: var(--text-secondary);">${tx.date}</td>
                        <td style="font-family: var(--font-mono); font-weight: 700;">$${tx.amount.toLocaleString()}</td>
                        <td>${statusMap[tx.status]}</td>
                    </tr>
                `).join('');
            },

            filterTransactions() {
                const query = document.getElementById('txSearchInput').value.toLowerCase();
                const status = document.getElementById('txStatusFilter').value;

                const filtered = this.transactions.filter(tx => {
                    const matchText = tx.client.toLowerCase().includes(query) || tx.id.toLowerCase().includes(query) || tx.service.toLowerCase().includes(query);
                    const matchStatus = status === 'all' || tx.status === status;
                    return matchText && matchStatus;
                });

                this.renderTransactions(filtered);
            },

            exportCSV() {
                let csv = 'ID,Mijoz,Xizmat,Sana,Summa($),Holat\n';
                this.transactions.forEach(t => {
                    csv += `${t.id},"${t.client}","${t.service}",${t.date},${t.amount},${t.status}\n`;
                });
                const blob = new Blob([csv], { type: 'text/csv' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = 'nexus_analitika_hisobot.csv';
                a.click();
                Toast.show('CSV hisobot muvaffaqiyatli yuklab olindi!', 'success');
            },

            renderCharts() {
                this.drawBarChart();
                this.drawDonutChart();
            },

            drawBarChart() {
                const canvas = document.getElementById('revenueChart');
                if (!canvas) return;
                const ctx = canvas.getContext('2d');
                const dpr = window.devicePixelRatio || 1;
                const rect = canvas.parentElement.getBoundingClientRect();

                canvas.width = rect.width * dpr;
                canvas.height = rect.height * dpr;
                ctx.scale(dpr, dpr);

                const w = rect.width;
                const h = rect.height;
                ctx.clearRect(0, 0, w, h);

                const year = document.getElementById('chartYearSelect').value;
                const data = year === '2026'
                    ? [42, 55, 48, 68, 74, 89, 82, 96, 110, 124, 132, 148]
                    : [28, 34, 39, 45, 51, 58, 62, 69, 75, 81, 88, 94];
                const months = ['Yan', 'Fev', 'Mar', 'Apr', 'May', 'Iyun', 'Iyul', 'Avg', 'Sen', 'Okt', 'Noy', 'Dek'];

                const style = getComputedStyle(document.documentElement);
                const textColor = style.getPropertyValue('--text-secondary').trim() || '#94a3b8';
                const gridColor = style.getPropertyValue('--border-color').trim() || 'rgba(148,163,184,0.15)';
                const accent1 = style.getPropertyValue('--accent-primary').trim() || '#6366f1';
                const accent2 = style.getPropertyValue('--accent-secondary').trim() || '#a855f7';

                const padLeft = 42, padRight = 16, padTop = 20, padBottom = 32;
                const chartW = w - padLeft - padRight;
                const chartH = h - padTop - padBottom;
                const maxVal = 160;

                // Grid chiziqlari
                ctx.strokeStyle = gridColor;
                ctx.fillStyle = textColor;
                ctx.font = '11px Inter, sans-serif';
                ctx.lineWidth = 1;

                for (let i = 0; i <= 4; i++) {
                    const y = padTop + (chartH / 4) * i;
                    const val = Math.round(maxVal - (maxVal / 4) * i);
                    ctx.beginPath();
                    ctx.moveTo(padLeft, y);
                    ctx.lineTo(w - padRight, y);
                    ctx.stroke();
                    ctx.fillText(`$${val}k`, 4, y + 4);
                }

                // Ustunlar (Bars)
                const step = chartW / data.length;
                const barW = Math.min(26, step * 0.58);

                data.forEach((val, idx) => {
                    const barH = (val / maxVal) * chartH;
                    const x = padLeft + idx * step + (step - barW) / 2;
                    const y = padTop + chartH - barH;

                    const grad = ctx.createLinearGradient(0, y, 0, y + barH);
                    grad.addColorStop(0, accent1);
                    grad.addColorStop(1, accent2);

                    ctx.fillStyle = grad;
                    ctx.beginPath();
                    ctx.roundRect(x, y, barW, barH, [6, 6, 0, 0]);
                    ctx.fill();

                    ctx.fillStyle = textColor;
                    ctx.textAlign = 'center';
                    ctx.fillText(months[idx], x + barW / 2, h - 10);
                });
            },

            drawDonutChart() {
                const canvas = document.getElementById('trafficChart');
                if (!canvas) return;
                const ctx = canvas.getContext('2d');
                const dpr = window.devicePixelRatio || 1;
                const rect = canvas.parentElement.getBoundingClientRect();

                canvas.width = rect.width * dpr;
                canvas.height = rect.height * dpr;
                ctx.scale(dpr, dpr);

                const w = rect.width;
                const h = rect.height;
                ctx.clearRect(0, 0, w, h);

                const slices = [
                    { label: 'Organik Qidiruv', value: 44, color: '#6366f1' },
                    { label: 'To\'g\'ridan-to\'g\'ri', value: 28, color: '#10b981' },
                    { label: 'Ijtimoiy Tarmoq', value: 18, color: '#f59e0b' },
                    { label: 'Hamkorlar (API)', value: 10, color: '#ec4899' }
                ];

                const cx = w * 0.34;
                const cy = h * 0.5;
                const radius = Math.min(cx - 20, cy - 20, 88);
                let startAngle = -Math.PI / 2;

                slices.forEach(slice => {
                    const sliceAngle = (slice.value / 100) * Math.PI * 2;
                    ctx.beginPath();
                    ctx.arc(cx, cy, radius, startAngle, startAngle + sliceAngle);
                    ctx.lineWidth = 24;
                    ctx.strokeStyle = slice.color;
                    ctx.stroke();
                    startAngle += sliceAngle;
                });

                // Markaziy matn
                const style = getComputedStyle(document.documentElement);
                ctx.fillStyle = style.getPropertyValue('--text-primary').trim() || '#f8fafc';
                ctx.font = 'bold 18px JetBrains Mono, monospace';
                ctx.textAlign = 'center';
                ctx.fillText('100%', cx, cy + 6);

                // Legend (O'ng tomonda)
                const legendX = w * 0.62;
                let legendY = cy - 55;
                ctx.textAlign = 'left';

                slices.forEach(s => {
                    ctx.fillStyle = s.color;
                    ctx.beginPath();
                    ctx.roundRect(legendX, legendY - 10, 12, 12, 3);
                    ctx.fill();

                    ctx.fillStyle = style.getPropertyValue('--text-secondary').trim() || '#94a3b8';
                    ctx.font = '12px Inter, sans-serif';
                    ctx.fillText(`${s.label} (${s.value}%)`, legendX + 20, legendY);
                    legendY += 34;
                });
            }
        };

        /**
         * 4. E-COMMERCE STOREFRONT MODULE
         */
        const Store = {
            selectedCategory: 'all',
            wishlist: JSON.parse(localStorage.getItem('nexus_wishlist')) || [],
            products: [
                {
                    id: 101,
                    name: 'NEXUS Quantum Server Node',
                    category: 'Cloud',
                    price: 299,
                    rating: 4.9,
                    icon: '🖥️',
                    badge: 'Top Sotuv',
                    desc: 'Yuqori tezlikdagi NVMe SSD va 64 yadroli bulutli hisoblash tuguni.'
                },
                {
                    id: 102,
                    name: 'Aether AI Vision Pro',
                    category: 'AI',
                    price: 149,
                    rating: 4.8,
                    icon: '🧠',
                    badge: 'Yangi',
                    desc: 'Tasvir va videolarni real vaqtda tahlil qiluvchi neyron tarmoq moduli.'
                },
                {
                    id: 103,
                    name: 'CyberKey Hardware Token',
                    category: 'Hardware',
                    price: 65,
                    rating: 4.7,
                    icon: '🔐',
                    badge: 'Xavfsiz',
                    desc: 'Biometrik himoyaga ega korporativ ikki bosqichli autentifikatsiya kaliti.'
                },
                {
                    id: 104,
                    name: 'NEXUS CRM Enterprise',
                    category: 'Software',
                    price: 199,
                    rating: 5.0,
                    icon: '📊',
                    badge: 'Pro',
                    desc: 'Mijozlar bazasi va savdo voronkasini avtomatlashtiruvchi tizim.'
                },
                {
                    id: 105,
                    name: 'HoloDeck Smart Terminal',
                    category: 'Hardware',
                    price: 450,
                    rating: 4.9,
                    icon: '📱',
                    badge: 'Chegirma',
                    desc: 'Do\'kon va restoranlar uchun sensorli kassa va analitika terminali.'
                },
                {
                    id: 106,
                    name: 'AutoBot Support GPT',
                    category: 'AI',
                    price: 89,
                    rating: 4.6,
                    icon: '🤖',
                    badge: 'AI',
                    desc: 'O\'zbek, rus va ingliz tillarida 24/7 mijozlarga javob beruvchi AI agent.'
                }
            ],

            init() {
                this.renderProducts();
            },

            setCategory(cat, btnEl) {
                this.selectedCategory = cat;
                document.querySelectorAll('.pill-btn').forEach(b => b.classList.remove('active'));
                btnEl.classList.add('active');
                this.renderProducts();
            },

            toggleWishlist(id) {
                if (this.wishlist.includes(id)) {
                    this.wishlist = this.wishlist.filter(item => item !== id);
                    Toast.show('Sevimlilardan olib tashlandi', 'info');
                } else {
                    this.wishlist.push(id);
                    Toast.show('Sevimlilar ro\'yxatiga qo\'shildi!', 'success');
                }
                localStorage.setItem('nexus_wishlist', JSON.stringify(this.wishlist));
                this.renderProducts();
            },

            renderProducts() {
                const grid = document.getElementById('productsGrid');
                const search = document.getElementById('storeSearchInput').value.toLowerCase();
                const sort = document.getElementById('storeSortSelect').value;

                let list = this.products.filter(p => {
                    const matchCat = this.selectedCategory === 'all' || p.category === this.selectedCategory;
                    const matchSearch = p.name.toLowerCase().includes(search) || p.desc.toLowerCase().includes(search);
                    return matchCat && matchSearch;
                });

                if (sort === 'price-asc') list.sort((a, b) => a.price - b.price);
                if (sort === 'price-desc') list.sort((a, b) => b.price - a.price);
                if (sort === 'rating') list.sort((a, b) => b.rating - a.rating);

                if (!list.length) {
                    grid.innerHTML = `<div class="glass-panel" style="grid-column: 1/-1; padding: 40px; text-align: center; color: var(--text-secondary);">So'rovingiz bo'yicha mahsulot topilmadi.</div>`;
                    return;
                }

                grid.innerHTML = list.map(p => {
                    const isLiked = this.wishlist.includes(p.id);
                    return `
                        <div class="product-card">
                            <div class="product-thumb">
                                <span class="badge badge-primary product-badge">${p.badge}</span>
                                <button class="wishlist-btn ${isLiked ? 'liked' : ''}" onclick="Store.toggleWishlist(${p.id})" title="Sevimlilarga qo'shish">
                                    <i class="fa-${isLiked ? 'solid' : 'regular'} fa-heart"></i>
                                </button>
                                <span>${p.icon}</span>
                            </div>
                            <div class="product-body">
                                <div class="product-cat">${p.category}</div>
                                <h3 class="product-title">${p.name}</h3>
                                <p class="product-desc">${p.desc}</p>
                                <div class="product-meta">
                                    <span class="product-price">$${p.price}</span>
                                    <span class="product-rating"><i class="fa-solid fa-star"></i> ${p.rating}</span>
                                </div>
                                <button class="btn btn-primary" style="width: 100%;" onclick="Cart.addItem(${p.id})">
                                    <i class="fa-solid fa-cart-plus"></i> Savatchaga Qo'shish
                                </button>
                            </div>
                        </div>
                    `;
                }).join('');
            }
        };

        /**
         * 5. SHOPPING CART & CHECKOUT MODULE
         */
        const Cart = {
            items: JSON.parse(localStorage.getItem('nexus_cart')) || [],
            discountPercent: 0,

            init() {
                this.updateUI();
            },

            save() {
                localStorage.setItem('nexus_cart', JSON.stringify(this.items));
                this.updateUI();
            },

            addItem(productId) {
                const product = Store.products.find(p => p.id === productId);
                if (!product) return;

                const existing = this.items.find(i => i.id === productId);
                if (existing) {
                    existing.qty += 1;
                } else {
                    this.items.push({ ...product, qty: 1 });
                }

                this.save();
                Toast.show(`"${product.name}" savatchaga qo'shildi!`, 'success');
            },

            changeQty(productId, delta) {
                const item = this.items.find(i => i.id === productId);
                if (!item) return;

                item.qty += delta;
                if (item.qty <= 0) {
                    this.items = this.items.filter(i => i.id !== productId);
                }
                this.save();
            },

            applyPromo() {
                const code = document.getElementById('promoInput').value.trim().toUpperCase();
                if (code === 'NEXUS20' || code === 'UZBEKISTAN') {
                    this.discountPercent = 20;
                    Toast.show('Promokod qo\'llandi! 20% chegirma berildi.', 'success');
                } else if (code === 'START10') {
                    this.discountPercent = 10;
                    Toast.show('10% chegirma faollashtirildi!', 'success');
                } else {
                    this.discountPercent = 0;
                    Toast.show('Noto\'g\'ri promokod! (Sinab ko\'ring: NEXUS20)', 'danger');
                }
                this.updateUI();
            },

            getTotals() {
                const subtotal = this.items.reduce((sum, item) => sum + item.price * item.qty, 0);
                const discount = subtotal * (this.discountPercent / 100);
                const total = subtotal - discount;
                return { subtotal, discount, total };
            },

            updateUI() {
                const totalCount = this.items.reduce((sum, i) => sum + i.qty, 0);
                document.getElementById('navCartCount').textContent = totalCount;
                const storeHeaderBadge = document.getElementById('storeHeaderCartCount');
                if (storeHeaderBadge) storeHeaderBadge.textContent = totalCount;

                const container = document.getElementById('cartItemsContainer');
                if (!this.items.length) {
                    container.innerHTML = `
                        <div style="text-align: center; padding: 60px 20px; color: var(--text-secondary);">
                            <i class="fa-solid fa-basket-shopping" style="font-size: 3rem; margin-bottom: 14px; opacity: 0.4;"></i>
                            <p>Savatchangiz hozircha bo'sh</p>
                        </div>
                    `;
                } else {
                    container.innerHTML = this.items.map(item => `
                        <div class="cart-item">
                            <div class="cart-item-icon">${item.icon}</div>
                            <div class="cart-item-info">
                                <div class="cart-item-title">${item.name}</div>
                                <div class="cart-item-price">$${(item.price * item.qty).toFixed(2)}</div>
                            </div>
                            <div class="qty-controls">
                                <button class="qty-btn" onclick="Cart.changeQty(${item.id}, -1)">-</button>
                                <span style="font-weight: 700; min-width: 20px; text-align: center;">${item.qty}</span>
                                <button class="qty-btn" onclick="Cart.changeQty(${item.id}, 1)">+</button>
                            </div>
                        </div>
                    `).join('');
                }

                const { subtotal, discount, total } = this.getTotals();
                document.getElementById('cartSubtotal').textContent = `$${subtotal.toFixed(2)}`;
                document.getElementById('cartDiscount').textContent = `-$${discount.toFixed(2)}`;
                document.getElementById('cartTotal').textContent = `$${total.toFixed(2)}`;
            },

            toggleDrawer(open) {
                document.getElementById('cartOverlay').classList.toggle('open', open);
                document.getElementById('cartDrawer').classList.toggle('open', open);
            },

            openCheckoutModal() {
                if (!this.items.length) {
                    Toast.show('Avval savatchaga mahsulot qo\'shing!', 'warning');
                    return;
                }
                const { total } = this.getTotals();
                document.getElementById('checkoutModalTotal').textContent = `$${total.toFixed(2)}`;
                this.toggleDrawer(false);
                document.getElementById('checkoutModal').classList.add('active');
            },

            closeCheckoutModal() {
                document.getElementById('checkoutModal').classList.remove('active');
            },

            completeOrder(e) {
                e.preventDefault();
                const name = document.getElementById('checkoutName').value;
                this.items = [];
                this.discountPercent = 0;
                this.save();
                this.closeCheckoutModal();
                Toast.show(`Rahmat, ${name}! Buyurtmangiz muvaffaqiyatli qabul qilindi.`, 'success');
            }
        };

        /**
         * 6. KANBAN TASK MANAGER MODULE (DRAG & DROP)
         */
        const Kanban = {
            draggedTaskId: null,
            tasks: JSON.parse(localStorage.getItem('nexus_tasks')) || [
                {
                    id: 1,
                    title: 'To\'lov shlyuzini integratsiya qilish',
                    desc: 'Payme va Uzcard API v2.4 protokollarini ulash va sinovdan o\'tkazish.',
                    priority: 'high',
                    status: 'inprogress',
                    date: '14 Dek'
                },
                {
                    id: 2,
                    title: 'Yangi landing sahifa dizayni',
                    desc: 'Mobil qurilmalar uchun moslashuvchan animatsiyalarni optimallashtirish.',
                    priority: 'medium',
                    status: 'done',
                    date: '10 Dek'
                },
                {
                    id: 3,
                    title: 'AI tavsiya tizimini o\'qitish',
                    desc: 'Mijozlar xaridlari tarixi asosida neyron modelni sozlash.',
                    priority: 'high',
                    status: 'todo',
                    date: '18 Dek'
                },
                {
                    id: 4,
                    title: 'Ma\'lumotlar bazasi zaxira nusxasi',
                    desc: 'Avtomatik kunlik cloud backup skriptlarini ishga tushirish.',
                    priority: 'low',
                    status: 'todo',
                    date: '20 Dek'
                }
            ],

            init() {
                this.renderBoard();
            },

            save() {
                localStorage.setItem('nexus_tasks', JSON.stringify(this.tasks));
                this.renderBoard();
            },

            renderBoard() {
                const statuses = ['todo', 'inprogress', 'done'];
                const priorityLabels = {
                    high: '<span class="badge badge-danger">Yuqori</span>',
                    medium: '<span class="badge badge-warning">O\'rtacha</span>',
                    low: '<span class="badge badge-info">Past</span>'
                };

                statuses.forEach(status => {
                    const listEl = document.getElementById(`list-${status}`);
                    const filtered = this.tasks.filter(t => t.status === status);
                    document.getElementById(`count-${status}`).textContent = filtered.length;

                    listEl.innerHTML = filtered.map(task => `
                        <div class="task-card" draggable="true" ondragstart="Kanban.dragStart(event, ${task.id})" ondragend="Kanban.dragEnd(event)">
                            <div class="task-top">
                                ${priorityLabels[task.priority]}
                                <button class="move-btn" onclick="Kanban.deleteTask(${task.id})" title="O'chirish">
                                    <i class="fa-solid fa-trash-can"></i>
                                </button>
                            </div>
                            <div class="task-title">${task.title}</div>
                            <div class="task-desc">${task.desc}</div>
                            <div class="task-footer">
                                <span><i class="fa-regular fa-calendar"></i> ${task.date}</span>
                                <div class="task-move-btns">
                                    ${status !== 'todo' ? `<button class="move-btn" onclick="Kanban.moveTask(${task.id}, 'prev')"><i class="fa-solid fa-arrow-left"></i></button>` : ''}
                                    ${status !== 'done' ? `<button class="move-btn" onclick="Kanban.moveTask(${task.id}, 'next')"><i class="fa-solid fa-arrow-right"></i></button>` : ''}
                                </div>
                            </div>
                        </div>
                    `).join('');
                });
            },

            dragStart(e, id) {
                this.draggedTaskId = id;
                e.target.classList.add('dragging');
            },

            dragEnd(e) {
                e.target.classList.remove('dragging');
                document.querySelectorAll('.kanban-column').forEach(col => col.classList.remove('drag-over'));
            },

            allowDrop(e) {
                e.preventDefault();
                e.currentTarget.classList.add('drag-over');
            },

            leaveDrop(e) {
                e.currentTarget.classList.remove('drag-over');
            },

            drop(e, newStatus) {
                e.preventDefault();
                e.currentTarget.classList.remove('drag-over');
                if (this.draggedTaskId === null) return;

                const task = this.tasks.find(t => t.id === this.draggedTaskId);
                if (task && task.status !== newStatus) {
                    task.status = newStatus;
                    this.save();
                    Toast.show('Vazifa holati yangilandi!', 'info');
                }
                this.draggedTaskId = null;
            },

            moveTask(id, dir) {
                const order = ['todo', 'inprogress', 'done'];
                const task = this.tasks.find(t => t.id === id);
                if (!task) return;

                const idx = order.indexOf(task.status);
                const nextIdx = dir === 'next' ? idx + 1 : idx - 1;
                if (order[nextIdx]) {
                    task.status = order[nextIdx];
                    this.save();
                }
            },

            deleteTask(id) {
                this.tasks = this.tasks.filter(t => t.id !== id);
                this.save();
                Toast.show('Vazifa o\'chirildi', 'warning');
            },

            openNewTaskModal() {
                document.getElementById('taskModal').classList.add('active');
            },

            closeNewTaskModal() {
                document.getElementById('taskModal').classList.remove('active');
            },

            addTask(e) {
                e.preventDefault();
                const title = document.getElementById('newTaskTitle').value;
                const desc = document.getElementById('newTaskDesc').value;
                const priority = document.getElementById('newTaskPriority').value;

                this.tasks.unshift({
                    id: Date.now(),
                    title,
                    desc,
                    priority,
                    status: 'todo',
                    date: 'Bugun'
                });

                this.save();
                e.target.reset();
                this.closeNewTaskModal();
                Toast.show('Yangi vazifa doskaga qo\'shildi!', 'success');
            }
        };

        // Ilovani ishga tushirish
        window.addEventListener('DOMContentLoaded', () => App.init());
    </script>
</body>
</html>
