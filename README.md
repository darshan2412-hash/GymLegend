<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GYM LEGEND — Morbi's Fitness Destination</title>
    <meta name="description" content="Join Gym Legend in Morbi, Gujarat. Expert trainers, Jerai equipment, personalized programs. Rated 4.8⭐ by 248 members. Call 082318 12345">
    <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><path d='M20 30h10v40H20zM70 30h10v40H70zM30 45h40v10H30z' fill='none' stroke='%23FFCC00' stroke-width='5'/></svg>">
    <!-- Mobile App Meta Tags -->
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="theme-color" content="#1A1A1A">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Black+Ops+One&family=Bebas+Neue&family=Rajdhani:wght@400;600;700&display=swap" rel="stylesheet">
    <!-- Anime.js for SVG animations -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/animejs/3.2.1/anime.min.js"></script>
    <style>
        /* CSS Variables */
        :root {
            --bg-color:      #1A1A1A;   /* Background - Deep Charcoal */
            --primary-dark:  #333333;   /* Sections - Medium Charcoal */
            --card-bg:       rgba(255, 255, 255, 0.05); /* Transparent Dark Cards */
            --gray-main:     #111111;   /* Black Accents */
            --gray-mid:      #444444;   /* Border Gray */
            --gray-light:    #888888;   /* Muted Text */
            --white-main:    #FFFFFF;   /* Main Text White */
            --white-soft:    #D1D1D1;   /* Muted Sentence Gray */
            --accent-line:   #555555;   /* Line Gray */
            --glow:     rgba(255, 204, 0, 0.15);
            
            /* The Color Accents - Vibrant Gold */
            --accent:        #FFCC00;   /* Cyber Gold */
            --accent-glow:   #FFEE00;   /* Bright Yellow */
            
            /* Legacy mapping */
            --gold: var(--accent);
            --fire: var(--accent-glow);
            --primary: var(--white-main);
            --muted: var(--white-soft);
        }

        /* Reset & Base */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            cursor: none; /* Custom cursor */
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--bg-color);
            color: var(--white-soft);
            font-family: 'Rajdhani', sans-serif;
            overflow-x: hidden;
            position: relative;
            line-height: 1.6;
        }

        h1, h2, h3, h4, h5, h6, .bebas {
            font-family: 'Bebas Neue', sans-serif;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        /* Custom Cursor */
        .cursor-dot {
            position: fixed;
            top: 0; left: 0;
            width: 8px; height: 8px;
            background: var(--gold);
            border-radius: 50%;
            pointer-events: none;
            z-index: 9999;
            transform: translate(-50%, -50%);
            will-change: transform;
        }

        .cursor-ring {
            position: fixed;
            top: 0; left: 0;
            width: 30px; height: 30px;
            border: 1px solid var(--gold);
            border-radius: 50%;
            pointer-events: none;
            z-index: 9998;
            transform: translate(-50%, -50%);
            transition: width 0.2s, height 0.2s, background 0.2s;
            will-change: transform;
        }

        /* Utilities */
        a { text-decoration: none; color: inherit; }
        ul { list-style: none; }
        .text-gold { color: var(--gold); }
        .text-muted { color: var(--gray-light); }

        /* Buttons */
        .btn {
            display: inline-block;
            padding: 14px 35px;
            background: var(--accent);
            color: #000000;
            font-family: 'Bebas Neue', sans-serif;
            font-size: 1.4rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            font-weight: 900;
            clip-path: polygon(15% 0, 100% 0, 85% 100%, 0 100%);
            transition: all 0.4s cubic-bezier(0.23, 1, 0.32, 1);
            border: none;
            position: relative;
            z-index: 1;
        }

        .btn:hover {
            background: var(--accent-glow);
            transform: scale(1.05) skewX(-2deg);
            box-shadow: 10px 10px 0px rgba(0,0,0,0.2);
            letter-spacing: 4px;
        }

        .btn::before {
            content: '';
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: white;
            z-index: -1;
            transform: scaleX(0);
            transform-origin: right;
            transition: transform 0.4s cubic-bezier(0.23, 1, 0.32, 1);
            opacity: 0.2;
        }

        .btn:hover::before {
            transform: scaleX(1);
            transform-origin: left;
        }

        .btn:active {
            transform: scale(0.97);
        }

        .btn-outline {
            background: rgba(255, 255, 255, 0.1);
            color: #FFFFFF;
            border: 1px solid var(--accent);
            clip-path: polygon(15% 0, 100% 0, 85% 100%, 0 100%);
        }
        
        .btn-outline:hover {
            background: var(--accent);
            color: #000000;
        }

        @media (max-width: 480px) {
            .btn, .btn-outline { 
                clip-path: none !important; 
                border-radius: 4px !important;
                padding: 12px 20px !important;
                font-size: 1.1rem !important;
            }
        }

        /* SVG Line Art */
        svg.line-art {
            fill: none;
            stroke: var(--accent);
            stroke-width: 2;
            stroke-linecap: round;
            stroke-linejoin: round;
        }

        .section-divider {
            width: 100%;
            height: 2px;
            background: linear-gradient(90deg, transparent, var(--gray-mid), transparent);
            margin: 40px 0;
            transform: scaleX(0);
            transform-origin: left;
            will-change: transform;
            animation-fill-mode: forwards;
        }

        /* Floating Background */
        .floating-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            pointer-events: none;
            overflow: hidden;
            opacity: 0.4;
        }

        .floating-item {
            position: absolute;
            opacity: 0.06;
            animation: floatUp infinite ease-in-out;
            will-change: transform, opacity;
        }

        @keyframes floatUp {
            0%   { transform: translateY(0px) rotate(0deg); opacity: 0.06; }
            50%  { transform: translateY(-30px) rotate(5deg); opacity: 0.12; }
            100% { transform: translateY(0px) rotate(0deg); opacity: 0.06; }
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 20px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            background: rgba(13, 13, 13, 0.85);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
            transition: all 0.4s ease;
        }

        nav.scrolled {
            background: rgba(10, 10, 10, 0.95);
            backdrop-filter: blur(8px);
            padding: 15px 5%;
            border-bottom: 1px solid rgba(255, 184, 0, 0.1);
        }

        .logo {
            font-family: 'Black Ops One', cursive;
            font-size: 1.8rem;
            color: var(--gold);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .logo svg {
            width: 30px; height: 30px;
            animation: pulseLogo 3s infinite alternate;
        }

        @keyframes pulseLogo {
            0% { transform: scale(1); filter: drop-shadow(0 0 2px var(--gold)); }
            100% { transform: scale(1.1); filter: drop-shadow(0 0 8px var(--gold)); }
        }

        .nav-links {
            display: flex;
            gap: 30px;
            z-index: 999;
        }

        .nav-links a {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 1.1rem;
            letter-spacing: 4px;
            color: rgba(245, 240, 232, 0.7);
            position: relative;
            transition: all 0.3s ease;
        }

        .nav-links a:hover, .nav-links a.active {
            color: var(--gold);
            letter-spacing: 5px;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px; left: 0; width: 0; height: 2px;
            background: var(--gold);
            transition: width 0.3s ease;
        }

        .nav-links a:hover::after, .nav-links a.active::after {
            width: 100%;
        }

        .mobile-menu-btn {
            display: none;
            background: none; border: none;
            z-index: 1001;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: flex-start;
            padding: 0 10%;
            position: relative;
            overflow: hidden;
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.4)), url('https://lh3.googleusercontent.com/p/AF1QipNMj-EYz6j7ca8Ab_xeahLvE25SaTgeV39wtGJB=w3840-h2160-k-no');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
        }

        @media (max-width: 768px) {
            .hero {
                background-attachment: scroll;
                justify-content: center;
                text-align: center;
            }
        }

        .hero-content {
            z-index: 10;
            max-width: 800px;
        }

        .scroll-prompt {
            position: absolute;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            color: var(--accent);
            opacity: 0.8;
            animation: bounce 2s infinite;
            font-family: 'Bebas Neue', sans-serif;
            letter-spacing: 2px;
        }
        
        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% { transform: translate(-50%, 0); }
            40% { transform: translate(-50%, -10px); }
            60% { transform: translate(-50%, -5px); }
        }

        .hero-glow {
            position: absolute;
            right: 10%; top: 50%;
            transform: translateY(-50%);
            width: 400px; height: 400px;
            background: radial-gradient(circle, rgba(255,85,0,0.15) 0%, transparent 70%);
            border-radius: 50%;
            z-index: 0;
        }

        .hero-athlete {
            position: absolute;
            right: 5%; top: 50%;
            transform: translateY(-50%);
            width: 45vw; height: 80vh;
            z-index: 1;
            opacity: 0.8;
        }

        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 600px;
        }

        .hero-label {
            font-size: 0.9rem;
            color: var(--gold);
            letter-spacing: 2px;
            margin-bottom: 10px;
            opacity: 0;
            transform: translateY(20px);
            will-change: transform, opacity;
        }

        .hero h1 {
            font-size: clamp(4rem, 8vw, 8rem);
            line-height: 0.9;
            margin-bottom: 20px;
            display: flex;
            flex-direction: column;
        }
        
        .hero h1 span {
            display: inline-block;
        }

        .typewriter-text {
            font-size: 1.4rem;
            color: var(--gray-light);
            margin-bottom: 30px;
            min-height: 1.5em;
            opacity: 0;
        }
        
        .typewriter-cursor {
            color: var(--gold);
            animation: blink 0.7s infinite;
        }

        @keyframes blink { 0%, 100% { opacity: 1; } 50% { opacity: 0; } }

        .rating-badge {
            display: flex;
            align-items: center;
            gap: 15px;
            font-size: 1rem;
            margin-bottom: 40px;
            opacity: 0;
            transform: translateX(-30px);
            will-change: transform, opacity;
        }

        .hero-btns {
            display: flex;
            gap: 20px;
            opacity: 0;
            clip-path: polygon(0 0, 100% 0, 100% 100%, 0 100%);
            will-change: clip-path, opacity;
        }

        .scroll-prompt {
            position: absolute;
            bottom: 30px; left: 50%;
            transform: translateX(-50%);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            color: var(--gold);
            font-family: 'Bebas Neue', sans-serif;
            letter-spacing: 2px;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% { transform: translate(-50%, 0); }
            40% { transform: translate(-50%, -10px); }
            60% { transform: translate(-50%, -5px); }
        }

        /* General Section */
        section {
            padding: 100px 5%;
            position: relative;
        }

        .section-header {
            font-size: 3rem;
            color: var(--white-main);
            margin-bottom: 50px;
            display: inline-block;
            position: relative;
        }

        .section-header::after {
            content: '';
            position: absolute;
            bottom: -10px; left: 0; width: 0; height: 3px;
            background: var(--gold);
            transition: width 1s ease;
        }
        
        .section-header.visible::after { width: 100%; }

        .anim-element {
            opacity: 0;
            transform: translateY(30px);
            will-change: transform, opacity;
        }

        /* About Section */
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .about-ill {
            text-align: center;
        }

        .about-ill svg { width: 100%; height: auto; max-height: 450px; }

        .about-info .info-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.05);
            margin-bottom: 25px;
            padding: 30px;
            border-left: 3px solid var(--accent);
            transition: all 0.3s ease;
        }
        
        .about-info .info-card:hover {
            background: rgba(255, 255, 255, 0.06);
            transform: translateX(10px);
        }

        .info-card h4 {
            color: var(--gold);
            font-size: 1.5rem;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        /* Stats Bar */
        .stats-bar {
            background: var(--primary-dark);
            padding: 60px 5%;
            display: flex;
            justify-content: space-around;
            border-top: 1px solid rgba(255,184,0,0.2);
            border-bottom: 1px solid rgba(255,184,0,0.2);
            flex-wrap: wrap;
            gap: 40px;
        }

        .stat-item {
            text-align: center;
            min-width: 150px;
            position: relative;
        }

        .stat-item:not(:last-child)::after {
            content: '';
            position: absolute;
            right: -20px; top: 10%; height: 80%; width: 1px;
            background: var(--gold);
            opacity: 0.3;
        }

        .stat-num {
            font-size: 4.5rem;
            font-family: 'Bebas Neue', sans-serif;
            color: var(--gold);
            text-shadow: 0 0 10px rgba(255,184,0,0.2);
            line-height: 1;
            margin-bottom: 5px;
        }

        .stat-label {
            font-size: 1.2rem;
            color: var(--gray-light);
            text-transform: uppercase;
            letter-spacing: 2px;
            font-weight: 600;
        }

        /* Services Section */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
        }

        .service-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.05);
            padding: 40px 30px;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            position: relative;
            overflow: hidden;
            border-radius: 4px;
        }

        .service-card:hover {
            transform: translateY(-8px) scale(1) !important;
            border-left: 4px solid var(--accent);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
            border-color: var(--accent);
        }

        .service-icon {
            width: 50px; height: 50px;
            margin-bottom: 20px;
        }

        .service-card h3 {
            font-size: 2rem;
            margin-bottom: 15px;
            color: var(--white-main);
        }

        .service-card p {
            color: var(--gray-light);
            line-height: 1.5;
        }

        /* Special Offer Banner */
        .offer-banner {
            background: linear-gradient(45deg, #111, #222);
            padding: 80px 5%;
            text-align: center;
            position: relative;
            margin: 50px 0;
            overflow: hidden;
            animation: glowPulse 3s infinite alternate;
            border: 1px solid var(--gray-mid);
            color: var(--white-main);
        }

        @keyframes glowPulse {
            0% { box-shadow: 0 0 10px rgba(255, 204, 0, 0.05); }
            100% { box-shadow: 0 0 30px rgba(255, 204, 0, 0.15); }
        }

        .offer-banner svg.banner-border {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            pointer-events: none;
            fill: none;
        }

        .offer-banner rect {
            stroke: var(--gray-light);
            stroke-width: 4;
            stroke-dasharray: 20 10;
        }

        .offer-banner h2 {
            font-size: 3rem;
            color: var(--gold);
            text-shadow: 0 0 15px var(--glow);
            margin-bottom: 15px;
            position: relative;
            z-index: 1;
        }

        .offer-banner p {
            font-size: 1.4rem;
            margin-bottom: 30px;
            position: relative;
            z-index: 1;
        }

        .offer-banner .btn {
            position: relative;
            z-index: 1;
        }

        /* Reviews Section */
        .reviews-header {
            display: flex;
            align-items: center;
            gap: 30px;
            margin-bottom: 50px;
            flex-wrap: wrap;
        }
        
        .overall-rating {
            font-size: 2.5rem;
            color: var(--gold);
            font-family: 'Bebas Neue', sans-serif;
            letter-spacing: 2px;
        }

        .reviews-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
        }

        .review-card {
            background: var(--primary-dark);
            padding: 35px;
            border-left: 4px solid var(--gold);
            position: relative;
            transition: all 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }

        .review-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.8);
        }

        .quote-icon {
            position: absolute;
            top: 25px; right: 25px;
            width: 40px; height: 40px;
            opacity: 0.15;
        }

        /* Gallery Section */
        .gallery-section {
            padding: 100px 5%;
            background: linear-gradient(180deg, #1A1A1A 0%, #333333 100%);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 50px;
        }

        .gallery-item {
            position: relative;
            aspect-ratio: 4/5;
            overflow: hidden;
            border-radius: 8px;
            border: 1px solid rgba(255, 255, 255, 0.05);
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        .gallery-overlay {
            position: absolute;
            bottom: 0; left: 0; width: 100%;
            padding: 20px;
            background: linear-gradient(transparent, rgba(0,0,0,0.8));
            color: var(--accent);
            font-family: 'Bebas Neue', sans-serif;
            font-size: 1.5rem;
            transform: translateY(100%);
            transition: transform 0.3s ease;
        }

        .gallery-item:hover .gallery-overlay {
            transform: translateY(0);
        }

        /* Facilities Section */
        .facilities-wrap {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 50px;
        }

        .fac-list { padding: 0; }
        .fac-list li {
            margin-bottom: 18px;
            display: flex;
            align-items: center;
            gap: 15px;
            font-size: 1.15rem;
            color: var(--white-soft);
        }
        .fac-list li svg { width: 24px; height: 24px; flex-shrink: 0; }

        /* Contact & Map Section */
        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1.5fr;
            gap: 60px;
        }

        .contact-info {
            display: flex;
            flex-direction: column;
            gap: 40px;
        }

        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 20px;
        }

        .contact-item svg { width: 35px; height: 35px; flex-shrink: 0; }
        .contact-item h4 { color: var(--gold); font-size: 1.8rem; margin-bottom: 8px; font-family: 'Bebas Neue', sans-serif; letter-spacing: 1px; }
        .contact-item p { font-size: 1.1rem; line-height: 1.5; color: var(--gray-light); }

        .map-container iframe {
            width: 100%;
            height: 400px;
            border: 1px solid var(--gold);
            border-radius: 4px;
            box-shadow: 0 0 20px var(--glow);
        }

        .cta-bottom {
            text-align: center;
            margin-top: 80px;
        }
        .cta-bottom h2 { font-size: 3.5rem; margin-bottom: 30px; color: var(--white-main); }
        
        /* Footer */
        footer {
            background: #050505;
            padding: 60px 5% 40px;
            text-align: center;
            position: relative;
        }
        
        .footer-line {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 2px;
            background: var(--gold);
            box-shadow: 0 0 15px var(--gold);
            animation: pulseLine 2s infinite;
        }

        @keyframes pulseLine {
            0%, 100% { opacity: 0.5; }
            50% { opacity: 1; }
        }

        footer .logo { justify-content: center; margin-bottom: 15px; }
        .footer-tagline { color: var(--gray-light); font-style: italic; margin-bottom: 40px; font-size: 1.2rem; }
        .footer-links { display: flex; justify-content: center; gap: 30px; margin-bottom: 40px; flex-wrap: wrap; }
        .footer-links a { font-family: 'Bebas Neue', sans-serif; font-size: 1.2rem; letter-spacing: 2px; color: #888; transition: color 0.3s; }
        .footer-links a:hover { color: var(--gold); }
        
        .footer-details { display: flex; justify-content: center; gap: 40px; color: #AAA; margin-bottom: 40px; flex-wrap: wrap; font-size: 1.1rem; }
        .footer-details a { color: var(--gold); transition: text-shadow 0.3s; }
        .footer-details a:hover { text-shadow: 0 0 8px var(--glow); }
        
        /* Responsive */
        @media (max-width: 1200px) {
            .services-grid { grid-template-columns: repeat(2, 1fr); }
            .facilities-wrap { grid-template-columns: repeat(2, 1fr); }
            .hero h1 { font-size: 6rem; }
            .hero-athlete { width: 55vw; }
        }

        @media (max-width: 992px) {
            .about-grid { grid-template-columns: 1fr; }
            .contact-grid { grid-template-columns: 1fr; }
            .reviews-grid { grid-template-columns: repeat(2, 1fr); }
            .stat-item:not(:last-child)::after { display: none; }
        }

        @media (max-width: 768px) {
            .desktop-btn { display: none; }
            
            .nav-links {
                position: fixed;
                top: 0;
                right: -100%;
                width: 80%;
                height: 100vh;
                background: var(--primary-dark);
                display: flex;
                flex-direction: column;
                justify-content: center;
                align-items: center;
                gap: 30px;
                transition: 0.5s ease;
                z-index: 1001;
                backdrop-filter: blur(15px);
                border-left: 1px solid var(--gray-mid);
            }
            
            .nav-links.open { transform: translateX(-100%); }
            
            .nav-links a { font-size: 2rem; margin: 15px 0; }
            
            .mobile-menu-btn { display: block; z-index: 1001; }
            .mobile-menu-btn svg { width: 35px; height: 35px; stroke: var(--gold); }
            
            .hero { text-align: center; }
            .hero-content { margin: 0 auto; display: flex; flex-direction: column; align-items: center; }
            .hero h1 { font-size: 4rem; }
            .hero-athlete { opacity: 0.3; right: -20%; }
            .hero-btns { flex-direction: column; width: 100%; max-width: 300px; }
            .hero-btns .btn { width: 100%; text-align: center; }
            
            .services-grid { grid-template-columns: 1fr; }
            .reviews-grid { 
                grid-template-columns: 1fr; 
                display: flex; overflow-x: auto; scroll-snap-type: x mandatory; 
                padding-bottom: 20px;
                scrollbar-width: none;
            }
            .reviews-grid::-webkit-scrollbar { display: none; }
            .review-card { min-width: 85vw; scroll-snap-align: center; }
            .facilities-wrap { grid-template-columns: 1fr; }
            
            .offer-banner h2 { font-size: 2rem; }
            .stat-num { font-size: 3.5rem; }
        }

        @media (prefers-reduced-motion: reduce) {
            * {
                animation: none !important;
                transition: none !important;
            }
        }
        /* Trainer Section */
        .services-section {
            padding: 100px 5%;
            background: linear-gradient(180deg, #1A1A1A 0%, #333333 100%);
        }

        .trainer-section {
            padding: 100px 5%;
            background: linear-gradient(180deg, #333333 0%, #1A1A1A 100%);
            position: relative;
            color: var(--white-soft);
        }

        .trainer-container {
            display: grid;
            grid-template-columns: 1fr 1.2fr;
            gap: 80px;
            align-items: center;
        }

        .trainer-image-wrap {
            position: relative;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 30px 60px rgba(0,0,0,0.6);
            aspect-ratio: 1 / 1.1;
            border: 1px solid rgba(255, 184, 0, 0.2);
        }

        .trainer-image-wrap::before {
            content: '';
            position: absolute;
            inset: 20px;
            border: 2px solid var(--gold);
            z-index: 2;
            pointer-events: none;
            opacity: 0.3;
            transition: all 0.5s ease;
        }

        .trainer-image-wrap:hover::before {
            opacity: 0.7;
            inset: 15px;
        }

        .trainer-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 1.2s cubic-bezier(0.2, 1, 0.3, 1);
            filter: grayscale(0.2);
        }

        .trainer-image-wrap:hover .trainer-img {
            transform: scale(1.08);
            filter: grayscale(0);
        }

        .trainer-content h2 {
            font-size: clamp(3.5rem, 6vw, 5.5rem);
            line-height: 0.9;
            margin-bottom: 25px;
        }

        .trainer-content p {
            font-size: 1.3rem;
            color: #BBB;
            line-height: 1.6;
            margin-bottom: 40px;
            max-width: 550px;
        }

        .trainer-badges {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-top: 40px;
        }

        .trainer-badge {
            background: rgba(0, 0, 0, 0.03);
            border: 1px solid var(--gray-mid);
            color: var(--white-soft);
            padding: 10px 20px;
            font-family: 'Bebas Neue', sans-serif;
            font-size: 1.1rem;
            letter-spacing: 2px;
            transition: all 0.3s ease;
        }

        .trainer-badge:hover {
            background: var(--gray-main);
            color: #FFFFFF;
            border-color: var(--gray-main);
        }

        @media (max-width: 992px) {
            .trainer-container {
                grid-template-columns: 1fr;
                gap: 50px;
                text-align: center;
            }
            .trainer-content {
                display: flex;
                flex-direction: column;
                align-items: center;
            }
            .trainer-image-wrap {
                max-width: 600px;
                margin: 0 auto;
            }
        }

        @media (max-width: 768px) {
            .trainer-section { padding: 80px 5%; }
            .trainer-content h2 { font-size: 3rem; }
        }

    </style>

</head>
<body>

    <!-- Custom Cursor -->
    <div class="cursor-dot"></div>
    <div class="cursor-ring"></div>

    <!-- Floating Background -->
    <div class="floating-bg" id="floatingBg">
        <!-- SVGs injected by JS -->
    </div>

    <!-- Navigation Bar -->
    <nav id="navbar">
        <a href="#" class="logo">
            <svg class="line-art" viewBox="0 0 100 100">
                <path d="M20 30h10v40H20zM70 30h10v40H70zM30 45h40v10H30z" />
            </svg>
            GYM LEGEND
        </a>
        <div class="nav-links">
            <a href="#home" class="active">HOME</a>
            <a href="#about">ABOUT</a>
            <a href="#services">SERVICES</a>
            <a href="#trainers">TEAM</a>
            <a href="#reviews">REVIEWS</a>
            <a href="#contact">CONTACT</a>
        </div>
        <a href="#contact" class="btn desktop-btn">JOIN NOW</a>
        <button class="mobile-menu-btn" aria-label="Toggle Menu">
            <svg class="line-art menu-icon" viewBox="0 0 100 100">
                <path d="M20 30h60M20 50h60M20 70h60" />
            </svg>
        </button>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-glow"></div>

        <div class="hero-content">
            <div class="hero-label">★ MORBI'S PREMIUM FITNESS DESTINATION</div>
            <h1 class="hero-title">
                <div class="word1" style="font-size: 3.5rem; letter-spacing: 4px;">BECOME A</div>
                <div class="word2 text-gold" style="opacity:0; transform: scale(0); font-size: 8rem; line-height: 1;">LEGEND</div>
            </h1>
            <div class="typewriter-text"><span id="typewriter"></span><span class="typewriter-cursor">|</span></div>
            
            <div class="rating-badge">
                <span class="text-gold">⭐ 4.8 / 5</span> <span class="text-muted">|</span> <span>248 Reviews</span> <span class="text-muted">|</span> <span>Since 2020</span>
            </div>

            <div class="hero-btns">
                <a href="#contact" class="btn">JOIN NOW</a>
                <a href="#about" class="btn btn-outline">EXPLORE</a>
            </div>
        </div>

        <div class="scroll-prompt">
            <span>SCROLL</span>
            <svg class="line-art draw-scroll" width="20" height="40" viewBox="0 0 20 40">
                <path d="M10 0v30M0 20l10 10 10-10" />
            </svg>
        </div>
    </section>

    <!-- About Section -->
    <section id="about">
        <h2 class="section-header anim-element">ABOUT GYM LEGEND</h2>
        <div class="about-grid">
            <div class="about-info anim-element">
                <div class="info-card">
                    <h4>
                        <svg class="line-art draw-on-scroll" width="24" height="24" viewBox="0 0 24 24"><path d="M12 2C8 2 5 5 5 9c0 5 7 13 7 13s7-8 7-13c0-4-3-7-7-7zm0 10a3 3 0 110-6 3 3 0 010 6z"/></svg>
                        ADDRESS
                    </h4>
                    <p>4th Floor, Shreeji Arcade, Sanala Road,<br>Opp. Vodafone Store, Shakti Plot,<br>Sardar Nagar, Morbi, Gujarat 363641</p>
                </div>
                <div class="info-card">
                    <h4>
                        <svg class="line-art draw-on-scroll" width="24" height="24" viewBox="0 0 24 24"><path d="M12 22C17.5228 22 22 17.5228 22 12C22 6.47715 17.5228 2 12 2C6.47715 2 2 6.47715 2 12C2 17.5228 6.47715 22 12 22Z"/><path d="M12 6V12L16 14"/></svg>
                        TIMINGS
                    </h4>
                    <p>Morning: 6:00 AM – 11:00 AM<br>Evening: 4:30 PM – 10:00 PM<br><span class="text-gold">(Open all 7 days)</span></p>
                </div>
                <div class="info-card" style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 20px;">
                    <div>
                        <h4>
                            <svg class="line-art draw-on-scroll" width="24" height="24" viewBox="0 0 24 24"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72 12.84 12.84 0 00.7 2.81 2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45 12.84 12.84 0 002.81.7A2 2 0 0122 16.92z"/></svg>
                            CONTACT
                        </h4>
                        <p style="font-size: 1.2rem; font-weight: bold;">082318 12345</p>
                    </div>
                    <div>
                         <h4>
                            <svg class="line-art draw-on-scroll" width="24" height="24" viewBox="0 0 24 24"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1112.63 8 4 4 0 0116 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
                            INSTAGRAM
                        </h4>
                        <p><a href="https://instagram.com/gym_legend_morbi" target="_blank" class="text-gold" style="font-size: 1.2rem; font-weight: bold;">@gym_legend_morbi</a></p>
                    </div>
                    <div>
                         <h4>
                            <svg class="line-art draw-on-scroll" width="24" height="24" viewBox="0 0 24 24"><path d="M21 11.5a8.38 8.38 0 01-.9 3.8 8.5 8.5 0 11-7.6-11.7 8.38 8.38 0 013.8.9L21 3z"/><path d="M12.5 16a3.5 3.5 0 01-3.5-3.5V9l4 2-1 5z"/></svg>
                            WHATSAPP
                        </h4>
                        <p><a href="https://wa.me/918231812345" target="_blank" class="text-gold" style="font-size: 1.2rem; font-weight: bold;">CHAT NOW</a></p>
                    </div>
                </div>
                <p class="text-muted" style="margin-top: 20px; font-style: italic; font-size: 1.1rem;">
                    Powered by branded <span class="text-gold">JERAI</span> equipment — safe, effective, professional grade
                </p>
            </div>
        </div>
    </section>

    <!-- Stats Bar -->
    <div class="stats-bar">
        <div class="stat-item">
            <svg class="line-art" width="30" height="30" viewBox="0 0 24 24" style="margin-bottom: 10px; stroke: var(--accent);"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
            <div class="stat-num text-gold" data-target="4.8" data-is-float="true">0</div>
            <div class="stat-label">Rating</div>
        </div>
        <div class="stat-item">
            <svg class="line-art" width="30" height="30" viewBox="0 0 24 24" style="margin-bottom: 10px; stroke: var(--accent);"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg>
            <div class="stat-num text-gold" data-target="248">0</div>
            <div class="stat-label">Reviews</div>
        </div>
        <div class="stat-item">
            <svg class="line-art" width="30" height="30" viewBox="0 0 24 24" style="margin-bottom: 10px; stroke: var(--accent);"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg>
            <div class="stat-num text-gold" data-target="500">0</div>
            <div class="stat-label">Members</div>
        </div>
        <div class="stat-item">
            <svg class="line-art" width="30" height="30" viewBox="0 0 24 24" style="margin-bottom: 10px; stroke: var(--accent);"><circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/></svg>
            <div class="stat-num text-gold" data-target="5">0</div>
            <div class="stat-label">Years</div>
        </div>
    </div>

    <!-- Services Section -->
    <section id="services">
        <div class="section-divider anim-element"></div>
        <h2 class="section-header anim-element">WHAT WE OFFER</h2>
        <div class="services-grid">
            <div class="service-card anim-scale">
                <svg class="service-icon line-art draw-on-scroll" viewBox="0 0 100 100">
                    <!-- Dumbbell -->
                    <path d="M20 30h10v40H20zM70 30h10v40H70zM30 45h40v10H30z" />
                </svg>
                <h3 class="bebas">PERSONAL TRAINING</h3>
                <p>One-on-one sessions with expert coaches tailored to your body and goals.</p>
            </div>
            <div class="service-card anim-scale">
                <svg class="service-icon line-art draw-on-scroll" viewBox="0 0 100 100">
                    <!-- Salad bowl -->
                    <path d="M10 40 q40 40 80 0 M20 40 l10 -20 M70 40 l-10 -20 M50 50 l0 -30 M35 40 l10 -15 M65 40 l-10 -15" />
                </svg>
                <h3 class="bebas">DIET & NUTRITION</h3>
                <p>Custom diet plans + free Dieting Awareness Sessions for all members.</p>
            </div>
            <div class="service-card anim-scale">
                <svg class="service-icon line-art draw-on-scroll" viewBox="0 0 100 100">
                    <!-- Barbell / Weight Plates -->
                    <path d="M10 50 h80 M15 35 v30 M25 30 v40 M75 35 v30 M85 30 v40 M40 45 v10 M60 45 v10" />
                </svg>
                <h3 class="bebas">WEIGHT TRAINING</h3>
                <p>Full range of branded Jerai equipment for strength & hypertrophy.</p>
            </div>
            <div class="service-card anim-scale">
                <svg class="service-icon line-art draw-on-scroll" viewBox="0 0 100 100">
                    <!-- Laptop / Wifi -->
                    <path d="M20 30 h60 v40 h-60 z M10 80 h80 M50 70 v10 M40 45 a10 10 0 0 1 20 0 M35 35 a20 20 0 0 1 30 0" />
                </svg>
                <h3 class="bebas">ONLINE CLASSES</h3>
                <p>Train from anywhere with our certified online fitness programs.</p>
            </div>
            <div class="service-card anim-scale">
                <svg class="service-icon line-art draw-on-scroll" viewBox="0 0 100 100">
                    <!-- Shield / Protection -->
                    <path d="M50 10 l40 20 v30 q0 30 -40 30 q-40 0 -40 -30 v-30 z M50 20 v70 M10 30 h80" />
                </svg>
                <h3 class="bebas">PERSONALIZED PROGRAMS</h3>
                <p>Custom workout programs designed by experienced trainers.</p>
            </div>
            <div class="service-card anim-scale">
                <svg class="service-icon line-art draw-on-scroll" viewBox="0 0 100 100">
                    <!-- Shower -->
                    <path d="M40 20 h20 v10 M50 30 v10 M30 70 q20 -20 40 0" stroke-dasharray="4" />
                    <path d="M20 50 q30 -10 60 0 M30 80 q20 -10 40 0" stroke-dasharray="4" />
                    <path d="M30 40 h40 v10 h-40 z" />
                </svg>
                <h3 class="bebas">FACILITIES</h3>
                <p>Clean restrooms, showers, free Wi-Fi, parking, and locker access.</p>
            </div>
        </div>
    </section>

    <!-- Team Gallery Section -->
    <section id="gallery" class="gallery-section">
        <div class="section-divider anim-element"></div>
        <h2 class="section-header anim-element">OUR <span class="text-gold">LEGENDARY</span> TEAM</h2>
        <div class="gallery-grid">
            <div class="gallery-item anim-scale">
                <img src="https://lh3.googleusercontent.com/p/AF1QipNMj-EYz6j7ca8Ab_xeahLvE25SaTgeV39wtGJB=w1000-h1000-k-no" alt="Gym Interior 1">
                <div class="gallery-overlay">Elite Equipment</div>
            </div>
            <div class="gallery-item anim-scale">
                <img src="https://lh3.googleusercontent.com/p/AF1QipNNLGhwygQu799y1aFWTK7ro2qJ-DGs3tgloA1F=w1000-h1000-k-no" alt="Team Photo">
                <div class="gallery-overlay">Professional Coaches</div>
            </div>
            <div class="gallery-item anim-scale">
                <img src="https://lh3.googleusercontent.com/p/AF1QipNMj-EYz6j7ca8Ab_xeahLvE25SaTgeV39wtGJB=w1000-h1000-k-no" alt="Gym Interior 2">
                <div class="gallery-overlay">Premium Environment</div>
            </div>
        </div>
    </section>

    <!-- Trainer Detail Section -->
    <section id="trainers" class="trainer-section">
        <div class="trainer-container">
            <div class="trainer-image-wrap anim-scale">
                <img src="https://lh3.googleusercontent.com/p/AF1QipNNLGhwygQu799y1aFWTK7ro2qJ-DGs3tgloA1F=w1600-h1200-k-no" alt="Gym Legend Team" class="trainer-img">
                <div style="position: absolute; bottom: 0; left: 0; width: 100%; background: linear-gradient(transparent, rgba(0,0,0,0.8)); padding: 40px 30px; z-index: 1;">
                    <div class="bebas" style="font-size: 1.5rem; color: var(--accent); letter-spacing: 2px;">ELITE COACHING SQUAD</div>
                </div>
            </div>
            <div class="trainer-content anim-element">
                <h2 class="bebas" style="color: #FFFFFF;">MEET YOUR <span class="text-gold">LEGENDARY</span> COACHES</h2>
                <p style="color: var(--white-soft);">Our team of certified professionals is dedicated to transforming your fitness journey. With expertise in strength training, nutrition, and personalized coaching, we ensure every rep counts.</p>
                
                <div class="info-card" style="margin-bottom: 30px; border-left-color: var(--accent); background: rgba(255, 255, 255, 0.05); color: #FFFFFF;">
                    <h4 class="bebas" style="color: var(--accent);">Expert Guidance, Real Results</h4>
                    <p style="margin-bottom: 0; font-size: 1.1rem; color: #CCCCCC;">At Gym Legend, we don't just provide equipment; we provide a roadmap to excellence. Our trainers are certified experts in bodybuilding, functional fitness, and lifestyle transformation.</p>
                </div>

                <div class="trainer-badges">
                    <span class="trainer-badge">PRO ATHLETES</span>
                    <span class="trainer-badge">DIET EXPERTS</span>
                    <span class="trainer-badge">CERTIFIED COACHES</span>
                    <span class="trainer-badge">RESULTS DRIVEN</span>
                </div>
            </div>
        </div>
    </section>


    <!-- Special Offer Banner -->
    <div class="offer-banner anim-element">
        <svg class="banner-border" viewBox="0 0 1000 300" preserveAspectRatio="none">
            <rect x="5" y="5" width="990" height="290" />
        </svg>
        <h2 class="bebas">🌟 FREE DIETING AWARENESS SESSION — LIMITED SPOTS!</h2>
        <p>Healthy eating tips & weight loss strategies from our expert trainers.</p>
        <a href="#contact" class="btn">CLAIM YOUR SPOT &rarr;</a>
    </div>

    <!-- Reviews Section -->
    <section id="reviews">
        <div class="section-divider anim-element"></div>
        <div class="reviews-header anim-element">
            <h2 class="section-header" style="margin: 0;">WHAT MEMBERS SAY</h2>
            <div>
                <div class="overall-rating">★★★★★ 4.8 / 5</div>
                <div class="text-muted" style="font-size: 1.1rem; letter-spacing: 1px;">Based on 248 Google Reviews</div>
            </div>
        </div>

        <div class="reviews-grid">
            <div class="review-card anim-element">
                <svg class="quote-icon line-art draw-on-scroll" viewBox="0 0 24 24"><path d="M10 11h-4a3 3 0 01-3-3V5a3 3 0 013-3h3v8l-3 6h-2l2-4zm11 0h-4a3 3 0 01-3-3V5a3 3 0 013-3h3v8l-3 6h-2l2-4z"/></svg>
                <div class="review-stars">★★★★★ <span class="text-muted" style="font-size: 1rem;">5/5</span></div>
                <p class="review-text">"Gym Legend provides a very professional and motivating workout environment. High-quality Jerai equipment ensures safe and effective training."</p>
                <div class="review-author">— Kishor Vaghela, Google Review</div>
            </div>
            <div class="review-card anim-element">
                <svg class="quote-icon line-art draw-on-scroll" viewBox="0 0 24 24"><path d="M10 11h-4a3 3 0 01-3-3V5a3 3 0 013-3h3v8l-3 6h-2l2-4zm11 0h-4a3 3 0 01-3-3V5a3 3 0 013-3h3v8l-3 6h-2l2-4z"/></svg>
                <div class="review-stars">★★★★★ <span class="text-muted" style="font-size: 1rem;">5/5</span></div>
                <p class="review-text">"Trainer is super supportive, equipment is legit, vibe is motivating. Clean facilities, good timings — saw real progress in my workouts!"</p>
                <div class="review-author">— Saurabh Khanna, Google Review</div>
            </div>
            <div class="review-card anim-element">
                <svg class="quote-icon line-art draw-on-scroll" viewBox="0 0 24 24"><path d="M10 11h-4a3 3 0 01-3-3V5a3 3 0 013-3h3v8l-3 6h-2l2-4zm11 0h-4a3 3 0 01-3-3V5a3 3 0 013-3h3v8l-3 6h-2l2-4z"/></svg>
                <div class="review-stars">★★★★★ <span class="text-muted" style="font-size: 1rem;">5/5</span></div>
                <p class="review-text">"Best gym in Morbi. Trainers have great attitude and manners. All equipment available for hard workouts. Fully satisfied."</p>
                <div class="review-author">— Omdev Gohil, Google Review</div>
            </div>
        </div>
    </section>

    <!-- Facilities Section -->
    <section id="facilities">
        <div class="section-divider anim-element"></div>
        <h2 class="section-header anim-element">GYM FACILITIES</h2>
        <div class="facilities-wrap">
            <div class="anim-element">
                <h3 class="bebas text-gold" style="font-size: 2rem; margin-bottom: 25px; letter-spacing: 2px;">Amenities</h3>
                <ul class="fac-list">
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> Branded Jerai Equipment</li>
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> Free Wi-Fi</li>
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> Clean Restrooms & Showers</li>
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> Free Parking (Lot + Street)</li>
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> Online Classes Available</li>
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> Membership Required</li>
                </ul>
            </div>
            <div class="anim-element">
                <h3 class="bebas text-gold" style="font-size: 2rem; margin-bottom: 25px; letter-spacing: 2px;">Accessibility</h3>
                <ul class="fac-list">
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> Wheelchair-Accessible Entrance</li>
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> Wheelchair-Accessible Car Park</li>
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> Wheelchair-Accessible Seating</li>
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> Assistive Hearing Loop</li>
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> LGBTQ+ Friendly</li>
                </ul>
            </div>
            <div class="anim-element">
                <h3 class="bebas text-gold" style="font-size: 2rem; margin-bottom: 25px; letter-spacing: 2px;">Payments</h3>
                <ul class="fac-list">
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> Credit / Debit Cards</li>
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> Google Pay</li>
                    <li><svg class="line-art draw-check" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> NFC / UPI</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Contact & Map Section -->
    <section id="contact">
        <div class="section-divider anim-element"></div>
        <h2 class="section-header anim-element">FIND US</h2>
        <div class="contact-grid">
            <div class="contact-info anim-element">
                <div class="contact-item">
                    <svg class="line-art draw-on-scroll" viewBox="0 0 24 24"><path d="M12 2C8 2 5 5 5 9c0 5 7 13 7 13s7-8 7-13c0-4-3-7-7-7zm0 10a3 3 0 110-6 3 3 0 010 6z"/></svg>
                    <div>
                        <h4>LOCATION</h4>
                        <p>4th Floor, Shreeji Arcade, Sanala Rd,<br>Morbi, Gujarat 363641</p>
                    </div>
                </div>
                <div class="contact-item">
                    <svg class="line-art draw-on-scroll" viewBox="0 0 24 24"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72 12.84 12.84 0 00.7 2.81 2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45 12.84 12.84 0 002.81.7A2 2 0 0122 16.92z"/></svg>
                    <div>
                        <h4>PHONE</h4>
                        <p>082318 12345</p>
                    </div>
                </div>
                <div class="contact-item">
                     <svg class="line-art draw-on-scroll" viewBox="0 0 24 24"><path d="M12 22C17.5228 22 22 17.5228 22 12C22 6.47715 17.5228 2 12 2C6.47715 2 2 6.47715 2 12C2 17.5228 6.47715 22 12 22Z"/><path d="M12 6V12L16 14"/></svg>
                    <div>
                        <h4>HOURS</h4>
                        <p>Mon–Sun<br>6:00 AM – 11:00 AM<br>4:30 PM – 10:00 PM</p>
                    </div>
                </div>
                <div class="contact-item">
                     <svg class="line-art draw-on-scroll" viewBox="0 0 24 24"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1112.63 8 4 4 0 0116 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
                    <div>
                        <h4>SOCIAL</h4>
                        <p><a href="https://instagram.com/gym_legend_morbi" target="_blank" class="text-gold" style="font-weight: bold;">instagram.com/gym_legend_morbi</a></p>
                    </div>
                </div>
            </div>
            <div class="map-container anim-element">
                <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3691.559!2d70.8273777!3d22.8133863!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x39598cd92c456d1b%3A0xddf4f3f9a2237a1a!2sGYM%20LEGEND!5e0!3m2!1sen!2sin!4v1747100000000!5m2!1sen!2sin" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade" style="border: 1px solid var(--accent);"></iframe>
            </div>
        </div>

        <div class="cta-bottom anim-element">
            <h2 class="bebas">READY TO START YOUR JOURNEY?</h2>
            <div style="display: flex; gap: 20px; justify-content: center; flex-wrap: wrap;">
                <a href="tel:08231812345" class="btn">CALL US NOW: 082318 12345</a>
                <a href="https://maps.app.goo.gl/mCzhK5SjCYKbLvX8A" target="_blank" class="btn btn-outline">GET DIRECTIONS</a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-line"></div>
        <div class="logo">
            <svg class="line-art" viewBox="0 0 100 100" style="width:28px; height:28px; stroke-width: 3px;">
                <path d="M20 30h10v40H20zM70 30h10v40H70zM30 45h40v10H30z" />
            </svg>
            GYM LEGEND <span style="font-family: 'Rajdhani', sans-serif; font-size: 1.2rem; margin-left: 10px; color: var(--gold);">જિમ લેજન્ડ</span>
        </div>
        <div class="footer-tagline">"Your Fitness Zone Awaits"</div>
        
        <div class="footer-links">
            <a href="#home">HOME</a>  
            <a href="#about">ABOUT</a>  
            <a href="#services">SERVICES</a>  
            <a href="#trainers">TEAM</a>  
            <a href="#reviews">REVIEWS</a>  
            <a href="#contact">CONTACT</a>
        </div>

        <div class="footer-details">
            <span>📍 Morbi, Gujarat, India</span>
            <span>📞 082318 12345</span>
            <span>📱 <a href="https://instagram.com/gym_legend_morbi" target="_blank">Instagram</a></span>
        </div>

        <div class="text-muted" style="font-size: 1rem; letter-spacing: 1px;">
            &copy; 2025 Gym Legend, Morbi. All Rights Reserved.
        </div>
    </footer>

    <!-- Scripts -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {

            /* 1. Custom Cursor */
            const dot = document.querySelector('.cursor-dot');
            const ring = document.querySelector('.cursor-ring');
            let mouseX = window.innerWidth / 2;
            let mouseY = window.innerHeight / 2;
            let ringX = mouseX;
            let ringY = mouseY;
            let isHovering = false;

            document.addEventListener('mousemove', (e) => {
                mouseX = e.clientX;
                mouseY = e.clientY;
                dot.style.transform = `translate(calc(${mouseX}px - 50%), calc(${mouseY}px - 50%))`;
                
                // Show cursor once moved
                if (dot.style.opacity === '') {
                    dot.style.opacity = '1';
                    ring.style.opacity = '1';
                }
            });

            function renderCursor() {
                ringX += (mouseX - ringX) * 0.15;
                ringY += (mouseY - ringY) * 0.15;
                ring.style.transform = `translate(calc(${ringX}px - 50%), calc(${ringY}px - 50%))`;
                requestAnimationFrame(renderCursor);
            }
            requestAnimationFrame(renderCursor);

            document.querySelectorAll('a, button, .btn').forEach(el => {
                el.addEventListener('mouseenter', () => {
                    ring.style.width = '50px';
                    ring.style.height = '50px';
                    ring.style.borderColor = 'var(--fire)';
                    ring.style.background = 'rgba(255,85,0,0.1)';
                    dot.style.background = 'var(--fire)';
                });
                el.addEventListener('mouseleave', () => {
                    ring.style.width = '30px';
                    ring.style.height = '30px';
                    ring.style.borderColor = 'var(--gold)';
                    ring.style.background = 'transparent';
                    dot.style.background = 'var(--gold)';
                });
            });

            /* 2. Floating Background Elements */
            const floatContainer = document.getElementById('floatingBg');
            const icons = [
                `<svg class="line-art" viewBox="0 0 100 100"><path d="M20 30h10v40H20zM70 30h10v40H70zM30 45h40v10H30z"/></svg>`,
                `<svg class="line-art" viewBox="0 0 100 100"><path d="M10 40h10v20H10zM80 40h10v20H80zM20 48h60v4H20z"/></svg>`,
                `<svg class="line-art" viewBox="0 0 100 100"><path d="M55 10L35 50h20L45 90l35-45H55z"/></svg>`,
                `<svg class="line-art" viewBox="0 0 100 100"><polygon points="50,10 61,39 92,39 67,57 76,86 50,68 24,86 33,57 8,39 39,39"/></svg>`,
                `<svg class="line-art" viewBox="0 0 100 100"><path d="M10 20h20v60H10zM70 20h20v60H70zM30 40h40v20H30z"/></svg>`,
                `<svg class="line-art" viewBox="0 0 100 100"><circle cx="50" cy="50" r="40"/><circle cx="50" cy="50" r="10"/></svg>`
            ];

            for (let i = 0; i < 8; i++) {
                const el = document.createElement('div');
                el.className = 'floating-item';
                el.innerHTML = icons[i % icons.length];
                
                const size = 30 + Math.random() * 50;
                el.style.width = `${size}px`;
                el.style.height = `${size}px`;
                el.style.left = `${Math.random() * 95}%`;
                el.style.top = `${Math.random() * 95}%`;
                el.style.animationDuration = `${8 + Math.random() * 8}s`;
                el.style.animationDelay = `${Math.random() * 5}s`;
                
                floatContainer.appendChild(el);
            }

            /* 3. Prepare SVG path lengths */
            document.querySelectorAll('svg.line-art path, svg.line-art circle, svg.line-art polygon, svg.line-art rect, svg.line-art line').forEach(path => {
                const length = path.getTotalLength ? path.getTotalLength() : 200;
                path.style.strokeDasharray = length;
                path.style.strokeDashoffset = length;
            });

            /* 4. Hero Timeline */
            const heroTimeline = anime.timeline({
                easing: 'easeOutExpo'
            });

            heroTimeline
            .add({
                targets: '.draw-hero path, .draw-hero circle, .draw-hero rect',
                strokeDashoffset: [anime.setDashoffset, 0],
                easing: 'easeInOutSine',
                duration: 2000,
                delay: anime.stagger(150)
            }, 0)
            .add({
                targets: '.hero-title .word1',
                opacity: [0, 1],
                translateY: [20, 0],
                duration: 800
            }, 400)
            .add({
                targets: '.hero-title .word2',
                opacity: [0, 1],
                scale: [0.5, 1],
                duration: 1000,
                easing: 'easeOutElastic(1, .8)'
            }, 700)
            .add({
                targets: '.typewriter-text',
                opacity: [0, 1],
                duration: 400
            }, 1000)
            .add({
                targets: '.rating-badge',
                opacity: [0, 1],
                translateX: [-30, 0],
                duration: 800
            }, 1200)
            .add({
                targets: '.hero-btns',
                opacity: [0, 1],
                clipPath: ['polygon(0 100%, 100% 100%, 100% 100%, 0 100%)', 'polygon(0 0, 100% 0, 100% 100%, 0 100%)'],
                duration: 800
            }, 1400)
            .add({
                targets: '.hero-label',
                opacity: [0, 1],
                translateY: [20, 0],
                duration: 800
            }, 1600);

            // Typewriter effect
            setTimeout(() => {
                const text = "Your fitness zone awaits in Morbi, Gujarat";
                const el = document.getElementById('typewriter');
                const cursor = document.querySelector('.typewriter-cursor');
                let i = 0;
                const typeInterval = setInterval(() => {
                    el.textContent += text.charAt(i);
                    i++;
                    if (i > text.length - 1) {
                        clearInterval(typeInterval);
                        setTimeout(() => cursor.style.visibility = 'hidden', 3000);
                    }
                }, 50);
            }, 1200);

            /* 5. Parallax Effect & Navbar Scroll */
            const glow = document.querySelector('.hero-glow');
            if (glow) {
                window.addEventListener('scroll', () => {
                    const scroll = window.pageYOffset;
                    glow.style.transform = `translateY(${scroll * 0.3}px)`;
                });
            }
            window.addEventListener('scroll', () => {
                const scrollY = window.scrollY;
                if (scrollY < window.innerHeight) {
                    floatContainer.style.transform = `translateY(${scrollY * 0.3}px)`;
                }
                
                const navbar = document.getElementById('navbar');
                if (scrollY > 80) {
                    navbar.classList.add('scrolled');
                } else {
                    navbar.classList.remove('scrolled');
                }
            });

            /* 6. Intersection Observer */
            const observerOptions = {
                threshold: 0.15,
                rootMargin: "0px 0px -50px 0px"
            };

            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        const target = entry.target;

                        // Slide up animations
                        if (target.classList.contains('anim-element')) {
                            anime({
                                targets: target,
                                opacity: [0, 1],
                                translateY: [30, 0],
                                duration: 800,
                                easing: 'easeOutQuad'
                            });
                            target.classList.remove('anim-element');
                            observer.unobserve(target);
                        }

                        // Scale up animations
                        if (target.classList.contains('anim-scale')) {
                            anime({
                                targets: target,
                                opacity: [0, 1],
                                scale: [0.9, 1],
                                duration: 600,
                                easing: 'easeOutBack'
                            });
                            target.classList.remove('anim-scale');
                            observer.unobserve(target);
                        }

                        // Section Headers
                        if (target.classList.contains('section-header')) {
                            target.classList.add('visible');
                        }

                        // Section Dividers
                        if (target.classList.contains('section-divider')) {
                            anime({
                                targets: target,
                                scaleX: [0, 1],
                                duration: 1200,
                                easing: 'easeInOutQuart'
                            });
                            target.classList.remove('section-divider');
                        }

                        // SVG Drawing
                        const svgs = target.querySelectorAll('svg.draw-on-scroll path, svg.draw-on-scroll circle, svg.draw-on-scroll rect, svg.draw-check path');
                        if (svgs.length > 0) {
                            anime({
                                targets: svgs,
                                strokeDashoffset: [anime.setDashoffset, 0],
                                easing: 'easeInOutSine',
                                duration: 1500,
                                delay: anime.stagger(100)
                            });
                            target.querySelectorAll('svg').forEach(svg => svg.classList.remove('draw-on-scroll', 'draw-check'));
                        }

                        // Number Counter
                        if (target.classList.contains('stat-item') && !target.classList.contains('counted')) {
                            target.classList.add('counted');
                            const numEl = target.querySelector('.stat-num');
                            if (numEl) {
                                const targetValStr = numEl.getAttribute('data-target');
                                const finalValue = parseFloat(targetValStr);
                                const isFloat = numEl.getAttribute('data-is-float') === 'true';
                                anime({
                                    targets: numEl,
                                    innerHTML: [0, finalValue],
                                    duration: 2000,
                                    easing: 'easeOutQuart',
                                    round: isFloat ? 10 : 1,
                                    update: function(a) {
                                        let val = a.animations[0].currentValue;
                                        if (isFloat) {
                                            if (targetValStr === '4.8' && val > 4.7) {
                                                numEl.innerHTML = '4.8';
                                            } else {
                                                numEl.innerHTML = parseFloat(val).toFixed(1);
                                            }
                                        } else {
                                            numEl.innerHTML = Math.round(val) + (finalValue >= 100 ? '+' : (finalValue === 5 ? '+' : ''));
                                        }
                                    }
                                });
                            }
                        }

                        // Offer Banner Marching Ants
                        if (target.classList.contains('offer-banner')) {
                            anime({
                                targets: target.querySelector('rect'),
                                strokeDashoffset: [0, -30],
                                duration: 1000,
                                easing: 'linear',
                                loop: true
                            });
                        }
                    }
                });
            }, observerOptions);

            /* 6. Observe elements */
            document.querySelectorAll(
                '.anim-element, .anim-scale, .section-header, .section-divider, .stat-item, .offer-banner'
            ).forEach(el => observer.observe(el));

            /* 7. Mobile Menu Toggle */
            const menuBtn = document.querySelector('.mobile-menu-btn');
            const navLinks = document.querySelector('.nav-links');
            const menuIconPath = menuBtn.querySelector('path');

            let menuOpen = false;
            menuBtn.addEventListener('click', () => {
                menuOpen = !menuOpen;
                navLinks.classList.toggle('open');
                
                if (menuOpen) {
                    anime({
                        targets: menuIconPath,
                        d: 'M25 25l50 50M25 75l50-50',
                        duration: 300,
                        easing: 'easeInOutSine'
                    });
                } else {
                    anime({
                        targets: menuIconPath,
                        d: 'M20 30h60M20 50h60M20 70h60',
                        duration: 300,
                        easing: 'easeInOutSine'
                    });
                }
            });

            navLinks.querySelectorAll('a').forEach(link => {
                link.addEventListener('click', () => {
                    if (window.innerWidth <= 768 && menuOpen) {
                        menuBtn.click();
                    }
                });
            });

            /* 8. Active Nav Link Updates */
            const sections = document.querySelectorAll('section');
            const navItems = document.querySelectorAll('.nav-links a');

            window.addEventListener('scroll', () => {
                let current = '';
                sections.forEach(section => {
                    const sectionTop = section.offsetTop;
                    const sectionHeight = section.clientHeight;
                    if (window.scrollY >= (sectionTop - sectionHeight / 3)) {
                        current = section.getAttribute('id');
                    }
                });

                navItems.forEach(a => {
                    a.classList.remove('active');
                    if (a.getAttribute('href') === `#${current}`) {
                        a.classList.add('active');
                    }
                });
            });

        });
    </script>
</body>
</html>
