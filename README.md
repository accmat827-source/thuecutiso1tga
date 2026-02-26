<!DOCTYPE html>
<html lang="vi" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="NexaFlow – Nền tảng công nghệ thế hệ tiếp theo. Chúng tôi xây dựng sản phẩm số đột phá, giúp doanh nghiệp bứt phá trong kỷ nguyên AI." />
  <meta name="keywords" content="công nghệ, phần mềm, AI, thiết kế web, startup" />
  <meta name="author" content="NexaFlow" />
  <meta property="og:title" content="NexaFlow – Next-Gen Technology Platform" />
  <meta property="og:description" content="Xây dựng sản phẩm số đột phá cho kỷ nguyên AI" />
  <meta property="og:type" content="website" />
  <title>NexaFlow – Next-Gen Technology Platform</title>

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Sora:wght@300;400;500;600;700;800&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;1,9..40,400&display=swap" rel="stylesheet" />

  <style>
    /* ========================================================
       CSS VARIABLES
    ======================================================== */
    :root {
      --p1: #4F46E5;
      --p2: #9333EA;
      --grad: linear-gradient(135deg, #4F46E5 0%, #7C3AED 55%, #9333EA 100%);
      --glow: rgba(79, 70, 229, 0.32);
      --bg: #F7F8FF;
      --bg-card: #FFFFFF;
      --bg-glass: rgba(255, 255, 255, 0.75);
      --bg-nav: rgba(247, 248, 255, 0.86);
      --border: rgba(79, 70, 229, 0.13);
      --txt: #0B0827;
      --txt2: #484A6A;
      --txt3: #8E90AB;
      --s1: 0 2px 10px rgba(79,70,229,0.07);
      --s2: 0 8px 36px rgba(79,70,229,0.13);
      --s3: 0 24px 64px rgba(79,70,229,0.18);
      --r1: 10px;
      --r2: 16px;
      --r3: 24px;
      --r4: 32px;
      --tr: all 0.32s cubic-bezier(0.4, 0, 0.2, 1);
      --fh: 'Sora', sans-serif;
      --fb: 'DM Sans', sans-serif;
    }
    [data-theme="dark"] {
      --bg: #07051A;
      --bg-card: #100D27;
      --bg-glass: rgba(16, 13, 39, 0.84);
      --bg-nav: rgba(7, 5, 26, 0.9);
      --border: rgba(124, 58, 237, 0.17);
      --txt: #ECE8FF;
      --txt2: #9491B8;
      --txt3: #55527A;
      --s1: 0 2px 10px rgba(0,0,0,0.35);
      --s2: 0 8px 36px rgba(0,0,0,0.45);
      --s3: 0 24px 64px rgba(0,0,0,0.55);
    }

    /* ========================================================
       RESET
    ======================================================== */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: var(--fb);
      background: var(--bg);
      color: var(--txt);
      line-height: 1.7;
      overflow-x: hidden;
      transition: background 0.45s ease, color 0.45s ease;
    }
    img { max-width: 100%; height: auto; display: block; }
    a { text-decoration: none; color: inherit; }
    button { border: none; cursor: pointer; font-family: var(--fb); background: none; }
    ul { list-style: none; }
    ::selection { background: rgba(79,70,229,0.22); color: var(--p1); }

    /* ========================================================
       SCROLLBAR
    ======================================================== */
    ::-webkit-scrollbar { width: 5px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: var(--grad); border-radius: 99px; }

    /* ========================================================
       LOADER
    ======================================================== */
    #loader {
      position: fixed; inset: 0; z-index: 9999;
      background: var(--bg);
      display: flex; align-items: center; justify-content: center;
      transition: opacity 0.55s ease, visibility 0.55s ease;
    }
    #loader.off { opacity: 0; visibility: hidden; pointer-events: none; }
    .ld-inner { display: flex; flex-direction: column; align-items: center; gap: 22px; }
    .ld-logo {
      font-family: var(--fh); font-size: 2rem; font-weight: 800;
      background: var(--grad);
      -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent;
    }
    .ld-track {
      width: 220px; height: 3px; background: var(--border); border-radius: 99px; overflow: hidden;
    }
    .ld-fill {
      height: 100%; width: 0%; background: var(--grad); border-radius: 99px;
      animation: ldFill 1.3s cubic-bezier(0.4,0,0.2,1) forwards;
    }
    @keyframes ldFill { to { width: 100%; } }

    /* ========================================================
       UTILITIES
    ======================================================== */
    .container { max-width: 1180px; margin: 0 auto; padding: 0 24px; }
    .sec { padding: 104px 0; }
    .sec-label {
      display: inline-flex; align-items: center; gap: 7px;
      font-family: var(--fh); font-size: 0.72rem; font-weight: 700;
      letter-spacing: 0.13em; text-transform: uppercase; color: var(--p1);
      background: rgba(79,70,229,0.09); border: 1px solid rgba(79,70,229,0.2);
      padding: 6px 14px; border-radius: 99px; margin-bottom: 16px;
    }
    .sec-title {
      font-family: var(--fh);
      font-size: clamp(1.9rem, 4vw, 3rem);
      font-weight: 800; line-height: 1.12; margin-bottom: 14px;
    }
    .sec-sub { font-size: 1rem; color: var(--txt2); max-width: 540px; line-height: 1.8; }
    .gtxt {
      background: var(--grad);
      -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent;
    }

    /* Buttons */
    .btn {
      display: inline-flex; align-items: center; gap: 8px;
      font-family: var(--fh); font-weight: 600; font-size: 0.9rem;
      padding: 13px 26px; border-radius: var(--r2); transition: var(--tr);
      position: relative; overflow: hidden; white-space: nowrap;
    }
    .btn::after {
      content: ''; position: absolute; inset: 0;
      background: rgba(255,255,255,0.11);
      transform: translateX(-110%); transition: transform 0.35s ease;
      border-radius: inherit;
    }
    .btn:hover::after { transform: translateX(0); }
    .btn-p {
      background: var(--grad); color: #fff;
      box-shadow: 0 4px 22px var(--glow);
    }
    .btn-p:hover { transform: translateY(-2px); box-shadow: 0 10px 36px var(--glow); }
    .btn-s {
      background: var(--bg-card); color: var(--txt);
      border: 1.5px solid var(--border); box-shadow: var(--s1);
    }
    .btn-s:hover { transform: translateY(-2px); border-color: var(--p1); box-shadow: var(--s2); }

    /* Scroll animations */
    .fi { opacity: 0; transform: translateY(36px); transition: opacity 0.75s ease, transform 0.75s ease; }
    .fl { opacity: 0; transform: translateX(-44px); transition: opacity 0.75s ease, transform 0.75s ease; }
    .fr { opacity: 0; transform: translateX(44px); transition: opacity 0.75s ease, transform 0.75s ease; }
    .fi.on, .fl.on, .fr.on { opacity: 1; transform: translate(0); }

    /* ========================================================
       NAVBAR
    ======================================================== */
    #nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
      padding: 20px 0; transition: var(--tr);
    }
    #nav.stuck {
      background: var(--bg-nav);
      backdrop-filter: blur(22px) saturate(180%);
      -webkit-backdrop-filter: blur(22px) saturate(180%);
      border-bottom: 1px solid var(--border);
      padding: 13px 0; box-shadow: var(--s1);
    }
    .nav-in { display: flex; align-items: center; justify-content: space-between; }
    .logo {
      font-family: var(--fh); font-size: 1.45rem; font-weight: 800;
      background: var(--grad);
      -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent;
    }
    .nav-links { display: flex; align-items: center; gap: 4px; }
    .nav-links a {
      font-family: var(--fh); font-weight: 500; font-size: 0.88rem;
      color: var(--txt2); padding: 8px 13px; border-radius: var(--r1); transition: var(--tr);
    }
    .nav-links a:hover { color: var(--p1); background: rgba(79,70,229,0.07); }
    .nav-right { display: flex; align-items: center; gap: 10px; }
    .th-btn {
      width: 42px; height: 42px; border-radius: 50%;
      background: var(--bg-card); border: 1.5px solid var(--border);
      display: flex; align-items: center; justify-content: center;
      font-size: 1.1rem; transition: var(--tr); box-shadow: var(--s1);
    }
    .th-btn:hover { transform: rotate(18deg) scale(1.08); box-shadow: var(--s2); }
    .hbg {
      display: none; flex-direction: column; gap: 5px;
      width: 42px; height: 42px; align-items: center; justify-content: center;
      background: var(--bg-card); border: 1.5px solid var(--border);
      border-radius: var(--r1); transition: var(--tr);
    }
    .hbg span {
      display: block; width: 20px; height: 2px;
      background: var(--txt); border-radius: 99px; transition: var(--tr);
    }
    .hbg.open span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
    .hbg.open span:nth-child(2) { opacity: 0; transform: scaleX(0); }
    .hbg.open span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

    /* Mobile menu */
    .mob-menu {
      display: none; position: fixed; inset: 0; z-index: 998;
      background: var(--bg); flex-direction: column;
      align-items: center; justify-content: center; gap: 22px;
      padding: 90px 40px 40px;
    }
    .mob-menu.show { display: flex; }
    .mob-menu a {
      font-family: var(--fh); font-size: 1.55rem; font-weight: 700;
      color: var(--txt); transition: var(--tr);
    }
    .mob-menu a:hover { color: var(--p1); }

    /* ========================================================
       HERO
    ======================================================== */
    #hero {
      min-height: 100vh; display: flex; align-items: center;
      position: relative; overflow: hidden; padding-top: 90px;
    }
    .hero-bg {
      position: absolute; inset: 0; z-index: 0; pointer-events: none;
      background:
        radial-gradient(ellipse 80% 55% at 50% -5%, rgba(79,70,229,0.2) 0%, transparent 65%),
        radial-gradient(ellipse 55% 45% at 90% 65%, rgba(147,51,234,0.13) 0%, transparent 60%),
        radial-gradient(ellipse 45% 40% at 5% 85%, rgba(79,70,229,0.09) 0%, transparent 60%);
    }
    .hero-dots {
      position: absolute; inset: 0; z-index: 0; pointer-events: none;
      background-image:
        radial-gradient(circle, rgba(79,70,229,0.14) 1px, transparent 1px);
      background-size: 44px 44px;
      mask-image: radial-gradient(ellipse 90% 80% at 50% 50%, black 30%, transparent 100%);
    }
    .hero-grid {
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 60px; align-items: center; position: relative; z-index: 1;
    }
    .hero-badge {
      display: inline-flex; align-items: center; gap: 8px;
      background: rgba(79,70,229,0.09); border: 1px solid rgba(79,70,229,0.22);
      padding: 6px 14px 6px 7px; border-radius: 99px; margin-bottom: 22px;
      font-size: 0.8rem; font-weight: 500; color: var(--p1);
      animation: fiu 0.8s ease both;
    }
    .hb-dot {
      width: 22px; height: 22px; border-radius: 50%;
      background: var(--grad); display: flex; align-items: center;
      justify-content: center; font-size: 0.62rem; color: white;
    }
    .hero-h1 {
      font-family: var(--fh);
      font-size: clamp(2.5rem, 5.5vw, 4.1rem);
      font-weight: 800; line-height: 1.09; margin-bottom: 18px;
      animation: fiu 0.8s 0.15s ease both;
    }
    .hero-p {
      font-size: 1.05rem; color: var(--txt2); line-height: 1.78;
      max-width: 490px; margin-bottom: 34px;
      animation: fiu 0.8s 0.3s ease both;
    }
    .hero-btns {
      display: flex; gap: 14px; flex-wrap: wrap;
      animation: fiu 0.8s 0.45s ease both;
    }
    .hero-stats {
      display: flex; gap: 36px; margin-top: 48px;
      padding-top: 34px; border-top: 1px solid var(--border);
      animation: fiu 0.8s 0.6s ease both;
    }
    .hs-num {
      font-family: var(--fh); font-size: 1.75rem; font-weight: 800;
      background: var(--grad);
      -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent;
    }
    .hs-lbl { font-size: 0.8rem; color: var(--txt3); margin-top: 2px; }
    .hero-vis { position: relative; animation: fir 0.9s 0.25s ease both; }
    .hv-card {
      background: var(--bg-glass); backdrop-filter: blur(24px);
      border: 1px solid var(--border); border-radius: var(--r4);
      padding: 30px; box-shadow: var(--s3); position: relative; overflow: hidden;
    }
    .hv-card::before {
      content: ''; position: absolute; top: -40%; right: -20%;
      width: 280px; height: 280px; border-radius: 50%;
      background: radial-gradient(circle, rgba(147,51,234,0.22) 0%, transparent 70%);
      pointer-events: none;
    }
    .hv-lbl {
      font-size: 0.73rem; font-weight: 600; letter-spacing: 0.08em;
      text-transform: uppercase; color: var(--txt3); margin-bottom: 18px;
    }
    .hv-bars { height: 110px; display: flex; align-items: flex-end; gap: 7px; margin-bottom: 18px; }
    .hv-bar {
      flex: 1; border-radius: 5px 5px 0 0;
      background: linear-gradient(to top, rgba(79,70,229,0.25), rgba(147,51,234,0.55));
      transform-origin: bottom; animation: barUp 1s 1s ease both;
    }
    @keyframes barUp { from { transform: scaleY(0); } to { transform: scaleY(1); } }
    .hv-bar:nth-child(2) { animation-delay: 1.08s; }
    .hv-bar:nth-child(3) { animation-delay: 1.16s; }
    .hv-bar:nth-child(4) { animation-delay: 1.24s; }
    .hv-bar:nth-child(5) { animation-delay: 1.32s; }
    .hv-bar:nth-child(6) { animation-delay: 1.40s; }
    .hv-bar:nth-child(7) { animation-delay: 1.48s; }
    .hv-bar.hi { background: var(--grad); box-shadow: 0 -4px 18px var(--glow); }
    .hv-row { display: flex; align-items: center; gap: 10px; }
    .hv-badge {
      display: inline-flex; align-items: center; gap: 4px;
      background: rgba(34,197,94,0.12); border: 1px solid rgba(34,197,94,0.25);
      color: #15803d; padding: 5px 11px; border-radius: 99px;
      font-size: 0.78rem; font-weight: 700;
    }
    [data-theme="dark"] .hv-badge { color: #4ade80; }
    .hv-note { font-size: 0.8rem; color: var(--txt3); }
    .fc {
      position: absolute; background: var(--bg-card);
      border: 1px solid var(--border); border-radius: var(--r2);
      padding: 13px 16px; box-shadow: var(--s2);
      display: flex; align-items: center; gap: 10px;
    }
    .fc1 { bottom: -22px; left: -28px; animation: flt 4s ease-in-out infinite; }
    .fc2 { top: -22px; right: -22px; animation: flt 4s 2s ease-in-out infinite; }
    @keyframes flt { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-13px); } }
    .fc-ic {
      width: 36px; height: 36px; border-radius: var(--r1);
      background: var(--grad); display: flex; align-items: center;
      justify-content: center; font-size: 1rem; color: white; flex-shrink: 0;
    }
    .fc-t { font-weight: 700; color: var(--txt); font-size: 0.8rem; }
    .fc-s { color: var(--txt3); font-size: 0.73rem; }
    @keyframes fiu { from { opacity: 0; transform: translateY(28px); } to { opacity: 1; transform: translateY(0); } }
    @keyframes fir { from { opacity: 0; transform: translateX(44px); } to { opacity: 1; transform: translateX(0); } }

    /* ========================================================
       ABOUT
    ======================================================== */
    #about .about-grid {
      display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center;
    }
    .av-wrap {
      border-radius: var(--r4); overflow: visible;
      background: linear-gradient(135deg, rgba(79,70,229,0.12) 0%, rgba(147,51,234,0.12) 100%);
      padding: 40px; aspect-ratio: 1;
      display: flex; align-items: center; justify-content: center;
      position: relative;
    }
    .av-wrap::before {
      content: ''; position: absolute; inset: 0; border-radius: var(--r4);
      background: radial-gradient(ellipse at 25% 25%, rgba(79,70,229,0.22) 0%, transparent 60%);
    }
    .av-icons {
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 14px; position: relative; z-index: 1; width: 100%;
    }
    .av-ic-card {
      background: var(--bg-glass); backdrop-filter: blur(14px);
      border: 1px solid var(--border); border-radius: var(--r2);
      padding: 18px; display: flex; flex-direction: column; gap: 9px;
      transition: var(--tr);
    }
    .av-ic-card:hover { transform: translateY(-5px); box-shadow: var(--s2); }
    .aic-i {
      width: 42px; height: 42px; border-radius: var(--r1);
      background: var(--grad); display: flex; align-items: center;
      justify-content: center; font-size: 1.2rem; color: white;
    }
    .aic-t { font-family: var(--fh); font-weight: 700; font-size: 0.88rem; }
    .aic-d { font-size: 0.76rem; color: var(--txt3); line-height: 1.5; }
    .av-tag {
      position: absolute; bottom: -14px; right: -14px;
      background: var(--grad); color: white; border-radius: var(--r2);
      padding: 14px 18px; font-family: var(--fh); font-weight: 700;
      font-size: 1.05rem; box-shadow: var(--s3);
    }
    .av-tag small { font-size: 0.76rem; font-weight: 400; display: block; opacity: 0.82; }
    .about-list { margin-top: 26px; display: flex; flex-direction: column; gap: 11px; }
    .al-item { display: flex; align-items: flex-start; gap: 11px; }
    .al-dot {
      width: 24px; height: 24px; border-radius: 50%;
      background: rgba(79,70,229,0.11); display: flex;
      align-items: center; justify-content: center; flex-shrink: 0; margin-top: 2px;
      font-size: 0.68rem; color: var(--p1); font-weight: 800;
    }
    .al-t { font-size: 0.93rem; color: var(--txt2); }

    /* ========================================================
       SERVICES
    ======================================================== */
    #services {
      background: var(--bg-card);
    }
    [data-theme="dark"] #services { background: #0C0A22; }
    .srv-hd { text-align: center; margin-bottom: 58px; }
    .srv-hd .sec-sub { margin: 0 auto; }
    .srv-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; }
    .srv-card {
      background: var(--bg); border: 1px solid var(--border);
      border-radius: var(--r3); padding: 30px; transition: var(--tr); position: relative; overflow: hidden;
    }
    .srv-card::before {
      content: ''; position: absolute; top: 0; left: 0; right: 0; height: 3px;
      background: var(--grad); transform: scaleX(0); transform-origin: left; transition: 0.42s ease;
    }
    .srv-card:hover::before { transform: scaleX(1); }
    .srv-card:hover { transform: translateY(-7px); box-shadow: var(--s3); border-color: rgba(79,70,229,0.24); }
    .si {
      width: 54px; height: 54px; border-radius: var(--r2);
      background: rgba(79,70,229,0.1); display: flex;
      align-items: center; justify-content: center;
      font-size: 1.45rem; margin-bottom: 18px; transition: var(--tr);
    }
    .srv-card:hover .si { background: var(--grad); transform: scale(1.1) rotate(-4deg); }
    .st { font-family: var(--fh); font-weight: 700; font-size: 1rem; margin-bottom: 9px; }
    .sd { font-size: 0.88rem; color: var(--txt2); line-height: 1.72; }
    .sa {
      display: inline-flex; align-items: center; gap: 6px;
      margin-top: 18px; font-size: 0.83rem; font-weight: 700;
      color: var(--p1); transition: var(--tr);
    }
    .srv-card:hover .sa { gap: 10px; }

    /* ========================================================
       PORTFOLIO
    ======================================================== */
    .pf-hd { text-align: center; margin-bottom: 36px; }
    .pf-filters {
      display: flex; justify-content: center; gap: 7px; flex-wrap: wrap; margin-bottom: 38px;
    }
    .pf-btn {
      font-family: var(--fh); font-size: 0.83rem; font-weight: 600;
      padding: 8px 20px; border-radius: 99px;
      background: var(--bg-card); border: 1.5px solid var(--border);
      color: var(--txt2); transition: var(--tr);
    }
    .pf-btn.active, .pf-btn:hover {
      background: var(--grad); color: white; border-color: transparent;
      box-shadow: 0 4px 16px var(--glow);
    }
    .pf-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; }
    .pf-item {
      border-radius: var(--r3); overflow: hidden; position: relative; cursor: pointer;
      aspect-ratio: 4/3; background: var(--bg-card); border: 1px solid var(--border);
      transition: var(--tr);
    }
    .pf-item:hover { transform: scale(1.025); box-shadow: var(--s3); }
    .pf-vis { width: 100%; height: 100%; position: relative; display: flex; align-items: center; justify-content: center; }
    .pf-bg { position: absolute; inset: 0; transition: var(--tr); }
    .pf-item:nth-child(1) .pf-bg { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
    .pf-item:nth-child(2) .pf-bg { background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%); }
    .pf-item:nth-child(3) .pf-bg { background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%); }
    .pf-item:nth-child(4) .pf-bg { background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%); }
    .pf-item:nth-child(5) .pf-bg { background: linear-gradient(135deg, #fa709a 0%, #fee140 100%); }
    .pf-item:nth-child(6) .pf-bg { background: linear-gradient(135deg, #a18cd1 0%, #fbc2eb 100%); }
    .pf-pat {
      position: absolute; inset: 0; opacity: 0.13;
      background-image: radial-gradient(circle, white 1.5px, transparent 1.5px);
      background-size: 22px 22px;
    }
    .pf-mock {
      position: relative; z-index: 1;
      background: rgba(255,255,255,0.16); backdrop-filter: blur(8px);
      border: 1px solid rgba(255,255,255,0.26); border-radius: var(--r2);
      padding: 14px 22px; color: white;
      font-family: var(--fh); font-weight: 700; font-size: 1rem;
    }
    .pf-ov {
      position: absolute; inset: 0; z-index: 2;
      background: rgba(5,3,20,0.78); backdrop-filter: blur(4px);
      display: flex; flex-direction: column;
      align-items: center; justify-content: center; gap: 11px;
      opacity: 0; transition: opacity 0.32s ease; padding: 22px; text-align: center;
    }
    .pf-item:hover .pf-ov { opacity: 1; }
    .pf-cat { font-size: 0.7rem; font-weight: 700; letter-spacing: 0.1em; text-transform: uppercase; color: rgba(255,255,255,0.6); }
    .pf-name { font-family: var(--fh); font-weight: 700; font-size: 1.08rem; color: white; }
    .pf-lnk {
      display: inline-flex; align-items: center; gap: 5px;
      background: rgba(255,255,255,0.14); border: 1px solid rgba(255,255,255,0.28);
      color: white; padding: 8px 17px; border-radius: 99px;
      font-size: 0.8rem; font-weight: 600; transition: var(--tr);
    }
    .pf-lnk:hover { background: rgba(255,255,255,0.24); }

    /* ========================================================
       TESTIMONIALS
    ======================================================== */
    #testi {
      background: var(--bg-card); overflow: hidden;
    }
    [data-theme="dark"] #testi { background: #0C0A22; }
    .te-hd { text-align: center; margin-bottom: 54px; }
    .te-hd .sec-sub { margin: 0 auto; }
    .te-track {
      display: flex; gap: 22px; overflow: hidden; position: relative;
    }
    .te-track::before, .te-track::after {
      content: ''; position: absolute; top: 0; bottom: 0; width: 90px; z-index: 1; pointer-events: none;
    }
    .te-track::before {
      left: 0; background: linear-gradient(to right, var(--bg-card), transparent);
    }
    .te-track::after {
      right: 0; background: linear-gradient(to left, var(--bg-card), transparent);
    }
    [data-theme="dark"] .te-track::before { background: linear-gradient(to right, #0C0A22, transparent); }
    [data-theme="dark"] .te-track::after { background: linear-gradient(to left, #0C0A22, transparent); }
    .te-slider {
      display: flex; gap: 22px; min-width: max-content;
      animation: teSlide 32s linear infinite;
    }
    .te-slider:hover { animation-play-state: paused; }
    @keyframes teSlide { 0% { transform: translateX(0); } 100% { transform: translateX(-50%); } }
    .te-card {
      width: 330px; flex-shrink: 0;
      background: var(--bg); border: 1px solid var(--border);
      border-radius: var(--r3); padding: 26px; transition: var(--tr);
    }
    .te-card:hover { transform: translateY(-5px); box-shadow: var(--s2); }
    .te-stars { color: #FBBF24; font-size: 0.83rem; margin-bottom: 14px; letter-spacing: 1.5px; }
    .te-txt { font-size: 0.88rem; color: var(--txt2); line-height: 1.75; margin-bottom: 18px; font-style: italic; }
    .te-author { display: flex; align-items: center; gap: 11px; }
    .te-av {
      width: 42px; height: 42px; border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-family: var(--fh); font-weight: 800; color: white;
      font-size: 0.92rem; flex-shrink: 0;
    }
    .te-nm { font-family: var(--fh); font-weight: 700; font-size: 0.88rem; }
    .te-rl { font-size: 0.76rem; color: var(--txt3); }

    /* ========================================================
       CONTACT
    ======================================================== */
    .ct-grid {
      display: grid; grid-template-columns: 1fr 1.45fr; gap: 60px; align-items: start;
    }
    .ct-info .sec-sub { margin-bottom: 34px; }
    .ct-methods { display: flex; flex-direction: column; gap: 14px; }
    .ct-m {
      display: flex; align-items: center; gap: 13px;
      background: var(--bg-card); border: 1px solid var(--border);
      border-radius: var(--r2); padding: 15px 18px; transition: var(--tr);
    }
    .ct-m:hover { transform: translateX(5px); box-shadow: var(--s1); }
    .cm-i {
      width: 42px; height: 42px; border-radius: var(--r1);
      background: rgba(79,70,229,0.1); display: flex;
      align-items: center; justify-content: center; font-size: 1.1rem;
      flex-shrink: 0; color: var(--p1); transition: var(--tr);
    }
    .ct-m:hover .cm-i { background: var(--grad); color: white; }
    .cm-t { font-weight: 700; font-size: 0.83rem; color: var(--txt); }
    .cm-v { font-size: 0.8rem; color: var(--txt3); }
    .ct-form {
      background: var(--bg-card); border: 1px solid var(--border);
      border-radius: var(--r4); padding: 38px; box-shadow: var(--s1);
    }
    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; }
    .fg { margin-bottom: 18px; }
    .fg label {
      display: block; font-size: 0.83rem; font-weight: 700;
      color: var(--txt); margin-bottom: 7px;
    }
    .fg input, .fg textarea {
      width: 100%; padding: 12px 15px;
      background: var(--bg); border: 1.5px solid var(--border);
      border-radius: var(--r2); font-family: var(--fb);
      font-size: 0.9rem; color: var(--txt);
      transition: var(--tr); outline: none; resize: vertical;
    }
    .fg input:focus, .fg textarea:focus {
      border-color: var(--p1); box-shadow: 0 0 0 3px rgba(79,70,229,0.11);
    }
    .fg input.err, .fg textarea.err { border-color: #EF4444; }
    .ferr { font-size: 0.76rem; color: #EF4444; margin-top: 4px; display: none; }
    .ferr.on { display: block; }
    .fg textarea { min-height: 115px; }
    .fsub { width: 100%; padding: 15px; font-size: 0.97rem; }
    .toast {
      position: fixed; bottom: 28px; right: 28px; z-index: 9000;
      background: #059669; color: white; border-radius: var(--r2);
      padding: 15px 22px; font-weight: 700; font-size: 0.88rem;
      display: flex; align-items: center; gap: 9px;
      box-shadow: 0 8px 32px rgba(5,150,105,0.38);
      transform: translateY(110px); opacity: 0; transition: var(--tr);
    }
    .toast.on { transform: translateY(0); opacity: 1; }

    /* ========================================================
       FOOTER
    ======================================================== */
    footer {
      background: #060418; color: rgba(255,255,255,0.6);
    }
    [data-theme="dark"] footer { background: #030110; }
    .ft-top {
      display: grid; grid-template-columns: 1.5fr 1fr 1fr 1fr;
      gap: 44px; padding: 68px 0 48px;
      border-bottom: 1px solid rgba(255,255,255,0.07);
    }
    .ft-brand .logo { margin-bottom: 14px; display: block; }
    .ft-brand p { font-size: 0.86rem; color: rgba(255,255,255,0.5); line-height: 1.72; }
    .ft-soc { display: flex; gap: 9px; margin-top: 22px; }
    .soc-btn {
      width: 37px; height: 37px; border-radius: var(--r1);
      background: rgba(255,255,255,0.07); border: 1px solid rgba(255,255,255,0.1);
      display: flex; align-items: center; justify-content: center;
      font-size: 0.88rem; color: rgba(255,255,255,0.65); transition: var(--tr);
    }
    .soc-btn:hover { background: var(--p1); border-color: var(--p1); color: white; transform: translateY(-4px); }
    .ft-col h4 {
      font-family: var(--fh); font-weight: 700; font-size: 0.88rem;
      color: white; margin-bottom: 18px; letter-spacing: 0.02em;
    }
    .ft-col ul { display: flex; flex-direction: column; gap: 9px; }
    .ft-col ul li a {
      font-size: 0.84rem; color: rgba(255,255,255,0.52); transition: var(--tr);
    }
    .ft-col ul li a:hover { color: white; padding-left: 5px; }
    .nl-wrap { display: flex; gap: 7px; margin-top: 11px; }
    .nl-inp {
      flex: 1; padding: 9px 13px;
      background: rgba(255,255,255,0.07); border: 1px solid rgba(255,255,255,0.1);
      border-radius: var(--r1); font-family: var(--fb);
      font-size: 0.83rem; color: white; outline: none; transition: var(--tr);
    }
    .nl-inp::placeholder { color: rgba(255,255,255,0.33); }
    .nl-inp:focus { border-color: var(--p1); background: rgba(79,70,229,0.12); }
    .nl-btn {
      padding: 9px 15px; background: var(--grad);
      color: white; border-radius: var(--r1);
      font-weight: 700; font-size: 0.82rem; transition: var(--tr);
    }
    .nl-btn:hover { transform: translateY(-2px); box-shadow: 0 4px 14px var(--glow); }
    .ft-bot {
      display: flex; justify-content: space-between; align-items: center;
      padding: 22px 0; font-size: 0.8rem; color: rgba(255,255,255,0.37);
    }

    /* ========================================================
       RESPONSIVE
    ======================================================== */
    @media (max-width: 1024px) {
      .srv-grid { grid-template-columns: repeat(2, 1fr); }
      .pf-grid { grid-template-columns: repeat(2, 1fr); }
      .ft-top { grid-template-columns: 1fr 1fr; gap: 34px; }
    }
    @media (max-width: 768px) {
      .sec { padding: 70px 0; }
      .nav-links, .nav-right .btn { display: none; }
      .hbg { display: flex; }
      .hero-grid { grid-template-columns: 1fr; gap: 44px; }
      .hero-vis { order: -1; }
      .fc1, .fc2 { display: none; }
      .hero-stats { gap: 22px; }
      #about .about-grid { grid-template-columns: 1fr; gap: 44px; }
      .av-tag { display: none; }
      .srv-grid { grid-template-columns: 1fr; }
      .pf-grid { grid-template-columns: 1fr 1fr; }
      .ct-grid { grid-template-columns: 1fr; gap: 40px; }
      .form-row { grid-template-columns: 1fr; }
      .ft-top { grid-template-columns: 1fr 1fr; }
      .ft-bot { flex-direction: column; gap: 8px; text-align: center; }
    }
    @media (max-width: 480px) {
      .pf-grid { grid-template-columns: 1fr; }
      .ft-top { grid-template-columns: 1fr; }
      .hero-h1 { font-size: 2.1rem; }
    }
  </style>
</head>
<body>

  <!-- LOADER -->
  <div id="loader" role="status" aria-label="Đang tải trang">
    <div class="ld-inner">
      <div class="ld-logo">NexaFlow</div>
      <div class="ld-track"><div class="ld-fill"></div></div>
    </div>
  </div>

  <!-- NAVBAR -->
  <nav id="nav" role="navigation" aria-label="Điều hướng chính">
    <div class="container">
      <div class="nav-in">
        <a href="#" class="logo" aria-label="NexaFlow trang chủ">NexaFlow</a>

        <ul class="nav-links" role="list">
          <li><a href="#about">Về chúng tôi</a></li>
          <li><a href="#services">Dịch vụ</a></li>
          <li><a href="#portfolio">Portfolio</a></li>
          <li><a href="#testi">Đánh giá</a></li>
          <li><a href="#contact">Liên hệ</a></li>
        </ul>

        <div class="nav-right">
          <button class="th-btn" id="thBtn" aria-label="Chuyển dark/light mode">🌙</button>
          <a href="#contact" class="btn btn-p" style="padding:10px 20px;font-size:0.84rem;">Bắt đầu ngay</a>
          <button class="hbg" id="hbg" aria-label="Mở menu" aria-expanded="false">
            <span></span><span></span><span></span>
          </button>
        </div>
      </div>
    </div>
  </nav>

  <!-- MOBILE MENU -->
  <div class="mob-menu" id="mobMenu" role="dialog" aria-label="Menu điều hướng">
    <a href="#about" class="mob-lnk">Về chúng tôi</a>
    <a href="#services" class="mob-lnk">Dịch vụ</a>
    <a href="#portfolio" class="mob-lnk">Portfolio</a>
    <a href="#testi" class="mob-lnk">Đánh giá</a>
    <a href="#contact" class="mob-lnk">Liên hệ</a>
    <a href="#contact" class="btn btn-p">Bắt đầu ngay →</a>
  </div>

  <main>

    <!-- ==================== HERO ==================== -->
    <section id="hero" aria-labelledby="h1">
      <div class="hero-bg"></div>
      <div class="hero-dots"></div>
      <div class="container">
        <div class="hero-grid">

          <!-- Left -->
          <div>
            <div class="hero-badge">
              <span class="hb-dot">✦</span>
              Nền tảng AI thế hệ tiếp theo · 2026
            </div>
            <h1 class="hero-h1" id="h1">
              Xây dựng sản phẩm<br/>
              <span class="gtxt">đột phá số</span><br/>
              cho tương lai
            </h1>
            <p class="hero-p">
              NexaFlow giúp doanh nghiệp bứt phá với công nghệ AI tiên tiến, thiết kế hiện đại và hạ tầng mở rộng linh hoạt theo quy mô thực tế.
            </p>
            <div class="hero-btns">
              <a href="#contact" class="btn btn-p">Bắt đầu miễn phí →</a>
              <a href="#portfolio" class="btn btn-s">Xem dự án ↓</a>
            </div>
            <div class="hero-stats">
              <div>
                <div class="hs-num">200+</div>
                <div class="hs-lbl">Dự án hoàn thành</div>
              </div>
              <div>
                <div class="hs-num">98%</div>
                <div class="hs-lbl">Khách hàng hài lòng</div>
              </div>
              <div>
                <div class="hs-num">5★</div>
                <div class="hs-lbl">Đánh giá trung bình</div>
              </div>
            </div>
          </div>

          <!-- Right visual -->
          <div class="hero-vis">
            <div class="hv-card">
              <div class="hv-lbl">📈 Hiệu suất tăng trưởng</div>
              <div class="hv-bars">
                <div class="hv-bar" style="height:55%"></div>
                <div class="hv-bar" style="height:38%"></div>
                <div class="hv-bar" style="height:68%"></div>
                <div class="hv-bar" style="height:48%"></div>
                <div class="hv-bar hi" style="height:92%"></div>
                <div class="hv-bar" style="height:74%"></div>
                <div class="hv-bar" style="height:84%"></div>
              </div>
              <div class="hv-row">
                <span class="hv-badge">↑ +127%</span>
                <span class="hv-note">so với quý trước</span>
              </div>
            </div>
            <div class="fc fc1">
              <div class="fc-ic">⚡</div>
              <div><div class="fc-t">Tốc độ x10</div><div class="fc-s">Deploy 30 giây</div></div>
            </div>
            <div class="fc fc2">
              <div class="fc-ic">🛡️</div>
              <div><div class="fc-t">Bảo mật 99.9%</div><div class="fc-s">Enterprise-grade</div></div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- ==================== ABOUT ==================== -->
    <section id="about" class="sec" aria-labelledby="ah2">
      <div class="container">
        <div class="about-grid">

          <!-- Visual -->
          <div class="fl">
            <div class="av-wrap">
              <div class="av-icons">
                <div class="av-ic-card">
                  <div class="aic-i">🚀</div>
                  <div class="aic-t">Tốc độ cao</div>
                  <div class="aic-d">Tối ưu hiệu suất tối đa trên mọi thiết bị</div>
                </div>
                <div class="av-ic-card">
                  <div class="aic-i">🎨</div>
                  <div class="aic-t">UI đỉnh cao</div>
                  <div class="aic-d">Thiết kế đẹp, trải nghiệm người dùng tuyệt vời</div>
                </div>
                <div class="av-ic-card">
                  <div class="aic-i">🤖</div>
                  <div class="aic-t">AI-Powered</div>
                  <div class="aic-d">Tích hợp AI vào mọi giải pháp số</div>
                </div>
                <div class="av-ic-card">
                  <div class="aic-i">🌐</div>
                  <div class="aic-t">Scale toàn cầu</div>
                  <div class="aic-d">Cloud mở rộng theo nhu cầu thực tế</div>
                </div>
              </div>
              <div class="av-tag">10+ năm<small>kinh nghiệm</small></div>
            </div>
          </div>

          <!-- Text -->
          <div class="fr">
            <div class="sec-label">✦ Về NexaFlow</div>
            <h2 class="sec-title" id="ah2">
              Chúng tôi kiến tạo<br/>
              <span class="gtxt">tương lai số</span>
            </h2>
            <p class="sec-sub">
              NexaFlow là studio công nghệ hàng đầu, chuyên phát triển sản phẩm số với công nghệ tiên tiến nhất. Chúng tôi kết hợp thiết kế sáng tạo và kỹ thuật xuất sắc để tạo ra những giải pháp thực sự tạo ra giá trị.
            </p>
            <ul class="about-list">
              <li class="al-item"><div class="al-dot">✓</div><span class="al-t">Đội ngũ 50+ chuyên gia với background Google, Meta, Shopify</span></li>
              <li class="al-item"><div class="al-dot">✓</div><span class="al-t">Quy trình Agile chuyên nghiệp, deliver sản phẩm đúng tiến độ 100%</span></li>
              <li class="al-item"><div class="al-dot">✓</div><span class="al-t">Hỗ trợ 24/7, bảo hành dài hạn và tối ưu liên tục sau launch</span></li>
              <li class="al-item"><div class="al-dot">✓</div><span class="al-t">Đã phục vụ 500+ doanh nghiệp từ startup đến Fortune 500</span></li>
            </ul>
            <div style="margin-top:30px;display:flex;gap:13px;flex-wrap:wrap;">
              <a href="#contact" class="btn btn-p">Tư vấn miễn phí →</a>
              <a href="#portfolio" class="btn btn-s">Xem thành tựu</a>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- ==================== SERVICES ==================== -->
    <section id="services" class="sec" aria-labelledby="sh2">
      <div class="container">
        <div class="srv-hd fi">
          <div class="sec-label">⚡ Dịch vụ</div>
          <h2 class="sec-title" id="sh2">Giải pháp toàn diện<br/><span class="gtxt">cho mọi nhu cầu</span></h2>
          <p class="sec-sub">Từ ý tưởng đến sản phẩm hoàn thiện – đồng hành cùng bạn trong mọi giai đoạn.</p>
        </div>
        <div class="srv-grid">
          <div class="srv-card fi" style="transition-delay:0.05s">
            <div class="si">🖥️</div>
            <h3 class="st">Phát triển Web App</h3>
            <p class="sd">Ứng dụng web hiện đại, hiệu suất cao với ReactJS, NextJS. Tối ưu SEO và Core Web Vitals đạt 95+ điểm.</p>
            <a href="#contact" class="sa">Tìm hiểu thêm →</a>
          </div>
          <div class="srv-card fi" style="transition-delay:0.1s">
            <div class="si">📱</div>
            <h3 class="st">Mobile App (iOS & Android)</h3>
            <p class="sd">Ứng dụng di động native và cross-platform với React Native, Flutter. UX tối ưu trên mọi thiết bị.</p>
            <a href="#contact" class="sa">Tìm hiểu thêm →</a>
          </div>
          <div class="srv-card fi" style="transition-delay:0.15s">
            <div class="si">🤖</div>
            <h3 class="st">Giải pháp AI / ML</h3>
            <p class="sd">Tích hợp AI: chatbot thông minh, phân tích dữ liệu, nhận diện hình ảnh, NLP và mô hình dự đoán.</p>
            <a href="#contact" class="sa">Tìm hiểu thêm →</a>
          </div>
          <div class="srv-card fi" style="transition-delay:0.2s">
            <div class="si">☁️</div>
            <h3 class="st">Cloud & DevOps</h3>
            <p class="sd">Hạ tầng AWS, GCP, Azure. CI/CD pipeline, Kubernetes, Docker, monitoring và auto-scaling.</p>
            <a href="#contact" class="sa">Tìm hiểu thêm →</a>
          </div>
          <div class="srv-card fi" style="transition-delay:0.25s">
            <div class="si">🎨</div>
            <h3 class="st">UI/UX Design System</h3>
            <p class="sd">Giao diện đẹp, chuẩn UX với Figma. Design system nhất quán, prototype và usability testing.</p>
            <a href="#contact" class="sa">Tìm hiểu thêm →</a>
          </div>
          <div class="srv-card fi" style="transition-delay:0.3s">
            <div class="si">🔒</div>
            <h3 class="st">Bảo mật & Tư vấn CTO</h3>
            <p class="sd">Kiểm tra bảo mật, penetration testing. Tư vấn kiến trúc hệ thống và lộ trình công nghệ.</p>
            <a href="#contact" class="sa">Tìm hiểu thêm →</a>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== PORTFOLIO ==================== -->
    <section id="portfolio" class="sec" aria-labelledby="pfh2">
      <div class="container">
        <div class="pf-hd fi">
          <div class="sec-label">🗂 Portfolio</div>
          <h2 class="sec-title" id="pfh2">Dự án <span class="gtxt">tiêu biểu</span></h2>
        </div>
        <div class="pf-filters fi">
          <button class="pf-btn active" data-f="all">Tất cả</button>
          <button class="pf-btn" data-f="web">Web App</button>
          <button class="pf-btn" data-f="mobile">Mobile</button>
          <button class="pf-btn" data-f="ai">AI / ML</button>
          <button class="pf-btn" data-f="design">Design</button>
        </div>
        <div class="pf-grid" id="pfGrid">

          <div class="pf-item fi" data-cat="web" style="transition-delay:0.05s">
            <div class="pf-vis"><div class="pf-bg"></div><div class="pf-pat"></div><div class="pf-mock">E-Commerce Platform</div></div>
            <div class="pf-ov">
              <span class="pf-cat">Web App</span>
              <span class="pf-name">NexaShop E-Commerce</span>
              <a href="#" class="pf-lnk">Xem dự án ↗</a>
            </div>
          </div>

          <div class="pf-item fi" data-cat="mobile" style="transition-delay:0.1s">
            <div class="pf-vis"><div class="pf-bg"></div><div class="pf-pat"></div><div class="pf-mock">FinTech Mobile App</div></div>
            <div class="pf-ov">
              <span class="pf-cat">Mobile App</span>
              <span class="pf-name">WealthFlow Finance</span>
              <a href="#" class="pf-lnk">Xem dự án ↗</a>
            </div>
          </div>

          <div class="pf-item fi" data-cat="ai" style="transition-delay:0.15s">
            <div class="pf-vis"><div class="pf-bg"></div><div class="pf-pat"></div><div class="pf-mock">AI Analytics Dashboard</div></div>
            <div class="pf-ov">
              <span class="pf-cat">AI / ML</span>
              <span class="pf-name">SmartInsight Analytics</span>
              <a href="#" class="pf-lnk">Xem dự án ↗</a>
            </div>
          </div>

          <div class="pf-item fi" data-cat="design" style="transition-delay:0.2s">
            <div class="pf-vis"><div class="pf-bg"></div><div class="pf-pat"></div><div class="pf-mock">SaaS Design System</div></div>
            <div class="pf-ov">
              <span class="pf-cat">Design</span>
              <span class="pf-name">NexaUI Design System</span>
              <a href="#" class="pf-lnk">Xem dự án ↗</a>
            </div>
          </div>

          <div class="pf-item fi" data-cat="web" style="transition-delay:0.25s">
            <div class="pf-vis"><div class="pf-bg"></div><div class="pf-pat"></div><div class="pf-mock">Healthcare Portal</div></div>
            <div class="pf-ov">
              <span class="pf-cat">Web App</span>
              <span class="pf-name">MediConnect Platform</span>
              <a href="#" class="pf-lnk">Xem dự án ↗</a>
            </div>
          </div>

          <div class="pf-item fi" data-cat="ai" style="transition-delay:0.3s">
            <div class="pf-vis"><div class="pf-bg"></div><div class="pf-pat"></div><div class="pf-mock">AI Chatbot System</div></div>
            <div class="pf-ov">
              <span class="pf-cat">AI / ML</span>
              <span class="pf-name">ConversAI Enterprise</span>
              <a href="#" class="pf-lnk">Xem dự án ↗</a>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- ==================== TESTIMONIALS ==================== -->
    <section id="testi" class="sec" aria-labelledby="teh2">
      <div class="container">
        <div class="te-hd fi">
          <div class="sec-label">💬 Đánh giá</div>
          <h2 class="sec-title" id="teh2">Khách hàng <span class="gtxt">tin tưởng</span></h2>
          <p class="sec-sub">Hơn 500 doanh nghiệp đã tin tưởng NexaFlow để xây dựng sản phẩm số của họ.</p>
        </div>
      </div>
      <div class="te-track">
        <div class="te-slider" id="teSlider">
          <!-- JS sẽ populate -->
        </div>
      </div>
    </section>

    <!-- ==================== CONTACT ==================== -->
    <section id="contact" class="sec" aria-labelledby="cth2">
      <div class="container">
        <div class="ct-grid">

          <!-- Info -->
          <div class="fl">
            <div class="sec-label">📬 Liên hệ</div>
            <h2 class="sec-title" id="cth2">Bắt đầu dự án<br/><span class="gtxt">của bạn hôm nay</span></h2>
            <p class="sec-sub">Hãy chia sẻ ý tưởng của bạn – đội ngũ NexaFlow sẽ phản hồi trong 2 giờ làm việc.</p>
            <div class="ct-methods">
              <div class="ct-m">
                <div class="cm-i">📧</div>
                <div><div class="cm-t">Email</div><div class="cm-v">hello@nexaflow.io</div></div>
              </div>
              <div class="ct-m">
                <div class="cm-i">📞</div>
                <div><div class="cm-t">Điện thoại</div><div class="cm-v">+84 (0) 901 234 567</div></div>
              </div>
              <div class="ct-m">
                <div class="cm-i">📍</div>
                <div><div class="cm-t">Văn phòng</div><div class="cm-v">123 Nguyễn Huệ, Q.1, TP.HCM</div></div>
              </div>
            </div>
          </div>

          <!-- Form -->
          <div class="fr">
            <div class="ct-form">
              <form id="ctForm" novalidate>
                <div class="form-row">
                  <div class="fg">
                    <label for="fn">Họ và tên *</label>
                    <input type="text" id="fn" name="name" placeholder="Nguyễn Văn A" autocomplete="name" />
                    <div class="ferr" id="fnE">Vui lòng nhập họ và tên (tối thiểu 2 ký tự)</div>
                  </div>
                  <div class="fg">
                    <label for="fe">Email *</label>
                    <input type="email" id="fe" name="email" placeholder="email@company.com" autocomplete="email" />
                    <div class="ferr" id="feE">Vui lòng nhập email hợp lệ</div>
                  </div>
                </div>
                <div class="fg">
                  <label for="fp">Số điện thoại</label>
                  <input type="tel" id="fp" name="phone" placeholder="+84 901 234 567" autocomplete="tel" />
                  <div class="ferr" id="fpE">Số điện thoại không hợp lệ</div>
                </div>
                <div class="fg">
                  <label for="fm">Nội dung *</label>
                  <textarea id="fm" name="message" placeholder="Mô tả dự án, ngân sách và timeline mong muốn..."></textarea>
                  <div class="ferr" id="fmE">Vui lòng nhập nội dung (tối thiểu 10 ký tự)</div>
                </div>
                <button type="submit" class="btn btn-p fsub">Gửi yêu cầu tư vấn →</button>
              </form>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- FOOTER -->
  <footer role="contentinfo">
    <div class="container">
      <div class="ft-top">
        <div class="ft-brand">
          <a href="#" class="logo">NexaFlow</a>
          <p>Xây dựng sản phẩm số đột phá cho kỷ nguyên AI. Từ ý tưởng đến sản phẩm – đồng hành cùng bạn.</p>
          <div class="ft-soc">
            <a href="#" class="soc-btn" aria-label="Twitter">𝕏</a>
            <a href="#" class="soc-btn" aria-label="LinkedIn">in</a>
            <a href="#" class="soc-btn" aria-label="GitHub">⌥</a>
            <a href="#" class="soc-btn" aria-label="Dribbble">◈</a>
          </div>
        </div>
        <div class="ft-col">
          <h4>Dịch vụ</h4>
          <ul>
            <li><a href="#services">Web Development</a></li>
            <li><a href="#services">Mobile App</a></li>
            <li><a href="#services">AI Solutions</a></li>
            <li><a href="#services">Cloud & DevOps</a></li>
            <li><a href="#services">UI/UX Design</a></li>
          </ul>
        </div>
        <div class="ft-col">
          <h4>Công ty</h4>
          <ul>
            <li><a href="#about">Về chúng tôi</a></li>
            <li><a href="#portfolio">Portfolio</a></li>
            <li><a href="#">Blog & Insights</a></li>
            <li><a href="#">Tuyển dụng</a></li>
            <li><a href="#contact">Liên hệ</a></li>
          </ul>
        </div>
        <div class="ft-col">
          <h4>Newsletter</h4>
          <p style="font-size:0.82rem;color:rgba(255,255,255,0.45);line-height:1.65;">Nhận insights công nghệ mới nhất và case study hàng tuần.</p>
          <div class="nl-wrap">
            <input type="email" class="nl-inp" placeholder="Email của bạn" aria-label="Email newsletter" />
            <button class="nl-btn">→</button>
          </div>
        </div>
      </div>
      <div class="ft-bot">
        <span>© 2026 NexaFlow. All rights reserved.</span>
        <span>Chính sách bảo mật · Điều khoản sử dụng</span>
      </div>
    </div>
  </footer>

  <!-- SUCCESS TOAST -->
  <div class="toast" id="toast" role="status" aria-live="polite">
    ✅ Yêu cầu của bạn đã được gửi thành công!
  </div>

  <!-- ============================================================
       JAVASCRIPT
  ============================================================ -->
  <script>
    'use strict';

    /* ---- Loader ---- */
    window.addEventListener('load', () => {
      setTimeout(() => document.getElementById('loader').classList.add('off'), 1350);
    });

    /* ---- Theme ---- */
    const html = document.documentElement;
    const thBtn = document.getElementById('thBtn');
    const saved = localStorage.getItem('nf-theme') || 'light';
    html.dataset.theme = saved;
    thBtn.textContent = saved === 'dark' ? '☀️' : '🌙';
    thBtn.addEventListener('click', () => {
      const nx = html.dataset.theme === 'dark' ? 'light' : 'dark';
      html.dataset.theme = nx;
      localStorage.setItem('nf-theme', nx);
      thBtn.textContent = nx === 'dark' ? '☀️' : '🌙';
    });

    /* ---- Navbar scroll ---- */
    const navEl = document.getElementById('nav');
    window.addEventListener('scroll', () => navEl.classList.toggle('stuck', window.scrollY > 28), { passive: true });

    /* ---- Hamburger ---- */
    const hbg = document.getElementById('hbg');
    const mob = document.getElementById('mobMenu');
    hbg.addEventListener('click', () => {
      const open = mob.classList.toggle('show');
      hbg.classList.toggle('open', open);
      hbg.setAttribute('aria-expanded', open);
      document.body.style.overflow = open ? 'hidden' : '';
    });
    mob.querySelectorAll('a').forEach(a => a.addEventListener('click', () => {
      mob.classList.remove('show'); hbg.classList.remove('open');
      document.body.style.overflow = '';
    }));

    /* ---- Scroll animations ---- */
    const io = new IntersectionObserver(entries => {
      entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('on'); io.unobserve(e.target); } });
    }, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' });
    document.querySelectorAll('.fi, .fl, .fr').forEach(el => io.observe(el));

    /* ---- Portfolio filter ---- */
    document.querySelectorAll('.pf-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.pf-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        const f = btn.dataset.f;
        document.querySelectorAll('.pf-item').forEach(it => {
          const show = f === 'all' || it.dataset.cat === f;
          it.style.transition = 'opacity 0.3s ease, transform 0.3s ease';
          it.style.opacity = show ? '1' : '0';
          it.style.transform = show ? 'scale(1)' : 'scale(0.95)';
          it.style.pointerEvents = show ? '' : 'none';
          setTimeout(() => { it.style.display = show ? '' : 'none'; }, show ? 0 : 280);
          if (show) requestAnimationFrame(() => { it.style.display = ''; requestAnimationFrame(() => { it.style.opacity = '1'; it.style.transform = 'scale(1)'; }); });
        });
      });
    });

    /* ---- Testimonials ---- */
    const data = [
      { n:'Minh Tâm', r:'CEO, TechVN', t:'NexaFlow đã xây dựng nền tảng thương mại điện tử cho chúng tôi từ 0 đến 1 trong 3 tháng. Chất lượng vượt xa kỳ vọng, team cực kỳ chuyên nghiệp.', av:'MT', c:'linear-gradient(135deg,#4F46E5,#9333EA)' },
      { n:'Sarah Johnson', r:'CTO, FinStart SG', t:'The AI integration they built increased user engagement by 340%. Truly exceptional technical work and beautiful design execution.', av:'SJ', c:'linear-gradient(135deg,#f093fb,#f5576c)' },
      { n:'Trần Hoài', r:'Founder, MediTech', t:'Đội ngũ NexaFlow không chỉ code tốt mà còn tư vấn chiến lược rất sắc bén. App của chúng tôi được đánh giá 4.9★ trên App Store.', av:'TH', c:'linear-gradient(135deg,#4facfe,#00f2fe)' },
      { n:'David Chen', r:'VP Engineering, ScaleUp', t:'Best dev partner we have worked with. Their cloud architecture saved us 60% on infrastructure while handling 10x more traffic.', av:'DC', c:'linear-gradient(135deg,#43e97b,#38f9d7)' },
      { n:'Nguyễn Phương', r:'Product Manager, Grab VN', t:'NexaFlow thiết kế Design System giúp team tiết kiệm 40% thời gian development. Kết quả đẹp, nhất quán và scalable.', av:'NP', c:'linear-gradient(135deg,#fa709a,#fee140)' },
      { n:'Alex Kim', r:'CEO, Robo Analytics', t:'Their ML pipeline reduced our training time from 6 hours to 23 minutes. The real-time dashboard they built is absolutely stunning.', av:'AK', c:'linear-gradient(135deg,#a18cd1,#fbc2eb)' },
    ];
    const slider = document.getElementById('teSlider');
    [...data, ...data].forEach(d => {
      const c = document.createElement('div');
      c.className = 'te-card';
      c.innerHTML = `<div class="te-stars">★★★★★</div><p class="te-txt">"${d.t}"</p><div class="te-author"><div class="te-av" style="background:${d.c}">${d.av}</div><div><div class="te-nm">${d.n}</div><div class="te-rl">${d.r}</div></div></div>`;
      slider.appendChild(c);
    });

    /* ---- Contact form ---- */
    const form = document.getElementById('ctForm');
    const V = {
      fn: { el: document.getElementById('fn'), err: document.getElementById('fnE'), test: v => v.trim().length >= 2 },
      fe: { el: document.getElementById('fe'), err: document.getElementById('feE'), test: v => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v) },
      fp: { el: document.getElementById('fp'), err: document.getElementById('fpE'), test: v => v === '' || /^[\+\d\s\-()\\.]{7,16}$/.test(v) },
      fm: { el: document.getElementById('fm'), err: document.getElementById('fmE'), test: v => v.trim().length >= 10 },
    };
    const setErr = (k, show) => { V[k].err.classList.toggle('on', show); V[k].el.classList.toggle('err', show); };
    Object.keys(V).forEach(k => V[k].el.addEventListener('input', () => setErr(k, false)));
    form.addEventListener('submit', e => {
      e.preventDefault();
      let ok = true;
      Object.keys(V).forEach(k => {
        const valid = V[k].test(V[k].el.value);
        setErr(k, !valid);
        if (!valid) ok = false;
      });
      if (ok) {
        form.reset();
        const t = document.getElementById('toast');
        t.classList.add('on');
        setTimeout(() => t.classList.remove('on'), 4200);
      }
    });

    /* ---- Smooth scroll ---- */
    document.querySelectorAll('a[href^="#"]').forEach(a => {
      a.addEventListener('click', e => {
        const t = document.querySelector(a.getAttribute('href'));
        if (t) { e.preventDefault(); t.scrollIntoView({ behavior: 'smooth', block: 'start' }); }
      });
    });
  </script>
</body>
</html>
