<!DOCTYPE html>
<html lang="kn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>KundaFresh — ಕುಂದಾಪುರದ ತಾಜಾ ಉತ್ಪನ್ನಗಳು & ಸ್ಥಳೀಯ ಸೇವೆಗಳು</title>
  <style>
    :root {
      --primary: #0f766e;
      --primary-dark: #042f2e;
      --teal: #14b8a6;
      --accent: #f97316;
      --navy: #090d16;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --border: #e2e8f0;
      --success: #16a34a;
      --danger: #dc2626;
      --wa: #15803d;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    html { scroll-behavior: smooth; }
    body { background: var(--bg); color: var(--text); line-height: 1.6; overflow-x: hidden; }

    .topbar {
      position: sticky; top: 0; z-index: 150;
      background: rgba(9, 13, 22, 0.94);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid rgba(255,255,255,0.08);
      color: #fff;
    }
    .topbar-inner {
      max-width: 1120px; margin: 0 auto; padding: 10px 16px;
      display: flex; justify-content: space-between; align-items: center; gap: 8px;
    }
    .brand-box { display: flex; align-items: center; gap: 9px; min-width: 0; }
    .brand-icon {
      width: 34px; height: 34px; border-radius: 10px; flex-shrink: 0;
      background: linear-gradient(135deg, var(--teal), var(--accent));
      display: flex; align-items: center; justify-content: center; font-size: 1.1rem;
    }
    .brand-text { min-width: 0; }
    .brand-text h1 { font-size: 1.05rem; font-weight: 900; line-height: 1.15; }
    .brand-text small {
      display: block; font-size: 0.68rem; color: #99f6e4;
      white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
    }
    .nav-actions { display: flex; align-items: center; gap: 6px; flex-shrink: 0; }
    .nav-btn {
      color: #e2e8f0; text-decoration: none; font-size: 0.74rem; font-weight: 800;
      padding: 6px 10px; border-radius: 8px; border: 1px solid rgba(255,255,255,0.14);
      background: rgba(255,255,255,0.05); cursor: pointer;
    }
    .nav-btn.join { background: var(--teal); border-color: var(--teal); color: #042f2e; }
    .nav-btn.ad { background: var(--accent); border-color: var(--accent); color: #fff; }
    @media (max-width: 560px) { .nav-btn.hide-xs { display: none; } }

    .hero {
      background:
        radial-gradient(circle at 82% 18%, rgba(20, 184, 166, 0.24), transparent 42%),
        radial-gradient(circle at 16% 85%, rgba(249, 115, 22, 0.18), transparent 48%),
        linear-gradient(160deg, #042f2e 0%, #090d16 58%, #111827 100%);
      color: #fff; padding: 32px 16px 40px;
    }
    .hero-grid {
      max-width: 1120px; margin: 0 auto;
      display: grid; grid-template-columns: 1.15fr 0.95fr; gap: 22px; align-items: center;
    }
    @media (max-width: 880px) { .hero-grid { grid-template-columns: 1fr; } }

    .hero-tag {
      display: inline-flex; align-items: center; gap: 7px;
      padding: 5px 12px; border-radius: 999px;
      background: rgba(255,255,255,0.08); border: 1px solid rgba(94,234,212,0.28);
      color: #5eead4; font-size: 0.72rem; font-weight: 800; margin-bottom: 12px;
    }
    .pulse { width: 7px; height: 7px; border-radius: 50%; background: #22c55e; }
    .hero h2 { font-size: clamp(1.65rem, 3.8vw, 2.5rem); font-weight: 900; line-height: 1.16; margin-bottom: 12px; }
    .hero h2 span { color: #5eead4; }
    .hero p.sub { color: #cbd5e1; font-size: 0.92rem; max-width: 560px; margin-bottom: 18px; }
    .hero-btns { display: flex; gap: 10px; flex-wrap: wrap; }

    .btn {
      display: inline-flex; align-items: center; justify-content: center; gap: 7px;
      padding: 10px 15px; border-radius: 11px; border: none; font-weight: 800;
      font-size: 0.85rem; cursor: pointer; text-decoration: none; transition: 0.18s;
    }
    .btn:hover { transform: translateY(-1px); }
    .btn-teal { background: var(--teal); color: #042f2e; }
    .btn-orange { background: var(--accent); color: #fff; }
    .btn-ghost { background: rgba(255,255,255,0.08); color: #fff; border: 1px solid rgba(255,255,255,0.18); }
    .btn-dark { background: var(--navy); color: #fff; }
    .btn-success { background: var(--success); color: #fff; }
    .btn-wa { background: var(--wa); color: #fff; }
    .btn-danger { background: var(--danger); color: #fff; }
    .btn-sm { padding: 6px 10px; font-size: 0.76rem; border-radius: 8px; }

    .ad-panel {
      background: rgba(17, 24, 39, 0.82); border: 1px solid rgba(255,255,255,0.14);
      border-radius: 18px; padding: 12px; box-shadow: 0 20px 42px rgba(0,0,0,0.42);
    }
    .ad-meta-bar { display: flex; justify-content: space-between; align-items: center; font-size: 0.72rem; font-weight: 700; color: #cbd5e1; margin-bottom: 8px; }
    .ad-carousel { position: relative; border-radius: 13px; overflow: hidden; background: #020617; height: 215px; }
    .ad-slides { display: flex; height: 100%; transition: transform 0.45s ease; }
    .ad-slide { min-width: 100%; height: 100%; position: relative; display: flex; align-items: center; justify-content: center; }
    .ad-slide img, .ad-slide video { width: 100%; height: 100%; object-fit: cover; display: block; }
    .ad-badge { position: absolute; top: 8px; left: 8px; background: rgba(9,13,22,0.82); color: #fff; font-size: 0.62rem; font-weight: 800; padding: 2px 7px; border-radius: 6px; }
    .ad-dots { position: absolute; bottom: 8px; left: 50%; transform: translateX(-50%); display: flex; gap: 5px; z-index: 4; }
    .ad-dot { width: 7px; height: 7px; border-radius: 50%; border: none; background: rgba(255,255,255,0.45); cursor: pointer; padding: 0; }
    .ad-dot.active { width: 18px; border-radius: 8px; background: #fff; }

    .section { max-width: 1120px; margin: 0 auto; padding: 32px 16px; }
    .sec-head { margin-bottom: 16px; }
    .sec-pill {
      display: inline-block; font-size: 0.7rem; font-weight: 800; text-transform: uppercase;
      letter-spacing: 0.6px; color: var(--primary); background: #f0fdfa;
      border: 1px solid #99f6e4; padding: 3px 10px; border-radius: 999px; margin-bottom: 6px;
    }
    .sec-head h3 { font-size: 1.35rem; font-weight: 900; color: var(--navy); }
    .sec-head p { font-size: 0.88rem; color: var(--muted); margin-top: 3px; }

    .story-stage {
      background: linear-gradient(135deg, #090d16 0%, #064e3b 100%);
      color: #fff; border-radius: 22px; padding: 22px;
      box-shadow: 0 16px 36px rgba(15,23,42,0.14);
    }
    .story-top { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; margin-bottom: 12px; }
    .story-badge {
      background: rgba(255,255,255,0.12); border: 1px solid rgba(94,234,212,0.3);
      color: #5eead4; font-size: 0.72rem; font-weight: 800; padding: 4px 10px; border-radius: 999px;
    }
    .story-controls { display: flex; gap: 6px; align-items: center; }
    .story-title { font-size: 1.25rem; font-weight: 900; color: #fff; margin-bottom: 8px; }
    .story-body { font-size: 0.92rem; color: #e2e8f0; margin-bottom: 12px; }
    .story-places { display: flex; gap: 7px; flex-wrap: wrap; margin-top: 10px; }
    .place-pill {
      background: rgba(255,255,255,0.09); border: 1px solid rgba(255,255,255,0.15);
      color: #fde68a; font-size: 0.75rem; font-weight: 700; padding: 4px 10px; border-radius: 999px;
    }
    .story-progress { display: flex; gap: 6px; margin-top: 14px; }
    .prog-bar { flex: 1; height: 4px; border-radius: 99px; background: rgba(255,255,255,0.2); cursor: pointer; }
    .prog-bar.active { background: var(--teal); }

    .track-card, .why-card {
      background: var(--card); border: 1px solid var(--border); border-radius: 18px;
      padding: 18px; box-shadow: 0 6px 20px rgba(15,23,42,0.04);
    }
    .track-row { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 10px; }
    .track-row input {
      flex: 1; min-width: 210px; padding: 11px 13px;
      border: 1.5px solid var(--border); border-radius: 11px; font-size: 0.92rem; outline: none;
    }
    .track-result { margin-top: 12px; padding: 13px; border-radius: 13px; background: #f8fafc; border: 1px solid var(--border); display: none; font-size: 0.86rem; }

    .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(225px, 1fr)); gap: 12px; }
    .box-card { background: var(--card); border: 1px solid var(--border); border-radius: 16px; padding: 15px; }
    .box-ico { width: 38px; height: 38px; border-radius: 11px; background: #f0fdfa; color: var(--primary); display: flex; align-items: center; justify-content: center; font-size: 1.15rem; margin-bottom: 9px; }
    .box-card h4 { font-size: 0.96rem; font-weight: 800; color: var(--navy); margin-bottom: 4px; }
    .box-card p { font-size: 0.82rem; color: var(--muted); }

    .why-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; margin-top: 12px; }
    .why-item { background: #f8fafc; border: 1px solid var(--border); border-radius: 14px; padding: 14px; }
    .why-item b { display: block; font-size: 0.9rem; color: var(--primary-dark); margin-bottom: 4px; }
    .why-item span { font-size: 0.82rem; color: var(--muted); }

    .doc-hint-box {
      margin-top: 12px; padding: 11px 12px; border-radius: 12px;
      background: #f0fdf4; border: 1px solid #86efac; color: #14532d; font-size: 0.8rem;
    }
    .doc-hint-box b { display: block; margin-bottom: 3px; }

    footer { background: var(--navy); color: #cbd5e1; padding: 24px 16px; margin-top: 20px; }
    .footer-inner { max-width: 1120px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; font-size: 0.8rem; }

    .modal { display: none; position: fixed; inset: 0; background: rgba(9,13,22,0.72); z-index: 300; align-items: center; justify-content: center; padding: 14px; }
    .modal.open { display: flex; }
    .modal-sheet { background: #fff; color: var(--text); width: 100%; max-width: 500px; border-radius: 20px; padding: 20px; max-height: 90vh; overflow-y: auto; }
    .modal-sheet label { display: block; font-size: 0.76rem; font-weight: 800; color: var(--primary); margin-top: 10px; margin-bottom: 4px; }
    .modal-sheet input, .modal-sheet select { width: 100%; padding: 10px 12px; border: 1.5px solid var(--border); border-radius: 10px; font-size: 0.88rem; background: #fff; outline: none; }

    .toast { position: fixed; top: 64px; left: 50%; transform: translateX(-50%); background: var(--navy); color: #fff; padding: 8px 16px; border-radius: 999px; font-size: 0.82rem; font-weight: 800; z-index: 500; display: none; }
  </style>
</head>
<body>

<div id="toast" class="toast"></div>

<header class="topbar">
  <div class="topbar-inner">
    <div class="brand-box">
      <div class="brand-icon">🌿</div>
      <div class="brand-text">
        <h1>KundaFresh</h1>
        <small id="headerTagline">ಕುಂದಾಪುರದ ತಾಜಾ ಉತ್ಪನ್ನಗಳು & ಸ್ಥಳೀಯ ಸೇವೆಗಳು</small>
      </div>
    </div>
    <div class="nav-actions">
      <a class="nav-btn hide-xs" href="#kundapura-story">ಕುಂದಾಪುರ</a>
      <a class="nav-btn hide-xs" href="#track-order">Order No</a>
      <button type="button" class="nav-btn join" onclick="openJoinModal()">🤝 Join Us</button>
      <button type="button" class="nav-btn ad" onclick="openModal('adModal')">📢 Ad ನೀಡಿ</button>
    </div>
  </div>
</header>

<section class="hero">
  <div class="hero-grid">
    <div>
      <div class="hero-tag">
        <span class="pulse"></span>
        <span>Kundapura • Fresh Goods • Home Services</span>
      </div>
      <h2>ಮನೆಯ ಬಾಗಿಲಿಗೆ <span>ತಾಜಾ ಉತ್ಪನ್ನಗಳು & ಅಗತ್ಯ ಸೇವೆಗಳು</span></h2>
      <p class="sub">
        ಮೀನು, ಚಿಕನ್, ದಿನಸಿ, ಹಣ್ಣುಗಳು, ಡೈರಿ ಉತ್ಪನ್ನಗಳಿಂದ ಹಿಡಿದು ಎಲೆಕ್ಟ್ರಿಕಲ್, ಪ್ಲಂಬಿಂಗ್, ತೆಂಗಿನ ಮರ ಹತ್ತುವ ಸೇವೆ, ಹುಲ್ಲು ಕತ್ತರಿಸುವುದು ಮತ್ತು ಔಷಧಿವರೆಗೆ — ನಿಮ್ಮ ದಿನನಿತ್ಯದ ಅಗತ್ಯಗಳನ್ನು ಒಂದೇ ವೇದಿಕೆಯಲ್ಲಿ ತಲುಪಿಸುವ ಬ್ರ್ಯಾಂಡೆಡ್ ವ್ಯವಸ್ಥೆ.
      </p>
      <div class="hero-btns">
        <button type="button" class="btn btn-teal" onclick="openJoinModal()">🤝 Join Us (Owner / Rider)</button>
        <a class="btn btn-ghost" href="#track-order">🔍 Track Order No</a>
        <button type="button" class="btn btn-orange" onclick="openModal('adModal')">📢 Advertise With Us</button>
      </div>
    </div>

    <div class="ad-panel">
      <div class="ad-meta-bar">
        <span>🎬 Featured Ads & Offers</span>
        <span id="adCounter">Live Ad</span>
      </div>
      <div class="ad-carousel">
        <div class="ad-slides" id="adSlidesTrack"></div>
        <div class="ad-dots" id="adDotsBox"></div>
      </div>
    </div>
  </div>
</section>

<section class="section" id="kundapura-story">
  <div class="sec-head">
    <span class="sec-pill">ಕುಂದಾಪುರದ ಪರಿಚಯ • ಆಟೋ ಬದಲಾಗುವ ಕಥೆ</span>
    <h3>ಕುಂದಾಪುರದ ಸಂಸ್ಕೃತಿ, ಪುಣ್ಯಕ್ಷೇತ್ರಗಳು & ನೆಲದ ಲಯ</h3>
    <p>ಪ್ರತಿ ಕೆಲವು ಸೆಕೆಂಡ್‌ಗಳಿಗೊಮ್ಮೆ ಕುಂದಾಪುರದ ವಿಭಿನ್ನ ಮುಖಗಳು ತಾನಾಗಿಯೇ ಬದಲಾಗುತ್ತಿರುತ್ತವೆ</p>
  </div>

  <div class="story-stage">
    <div class="story-top">
      <span class="story-badge" id="storyBadge">01 / 04 • ಪವಿತ್ರ ಕ್ಷೇತ್ರಗಳು</span>
      <div class="story-controls">
        <button type="button" class="btn btn-sm btn-ghost" onclick="prevStory()">◀ Prev</button>
        <button type="button" class="btn btn-sm btn-ghost" onclick="nextStory()">Next ▶</button>
      </div>
    </div>
    <h4 class="story-title" id="storyTitle"></h4>
    <p class="story-body" id="storyBody"></p>
    <div class="story-places" id="storyPlaces"></div>
    <div class="story-progress" id="storyProgress"></div>
  </div>
</section>

<section class="section" id="track-order" style="padding-top: 6px;">
  <div class="sec-head">
    <span class="sec-pill">ಆರ್ಡರ್ ಸ್ಥಿತಿ</span>
    <h3>ನಿಮ್ಮ Order No ಮೂಲಕ ಲೈವ್ ಸ್ಟೇಟಸ್ ಪರಿಶೀಲಿಸಿ</h3>
    <p>ಆರ್ಡರ್ ಮಾಡಿದಾಗ ದೊರೆತ Order No (ಉದಾ: KF1234) ನಮೂದಿಸಿ ತಕ್ಷಣ ಸ್ಥಿತಿ ತಿಳಿಯಿರಿ</p>
  </div>

  <div class="track-card">
    <label for="orderNoInput" style="font-size:0.8rem; font-weight:800; color:var(--primary);">Order No ನಮೂದಿಸಿ</label>
    <div class="track-row">
      <input type="text" id="orderNoInput" placeholder="ಉದಾ: KF1024">
      <button type="button" class="btn btn-dark" onclick="trackByOrderNo()">🔍 Status ನೋಡಿ</button>
    </div>
    <div class="track-result" id="orderTrackResult"></div>
  </div>
</section>

<section class="section" id="services" style="padding-top: 6px;">
  <div class="sec-head">
    <span class="sec-pill">ಸೇವೆಗಳು & ವಿಭಾಗಗಳು</span>
    <h3>ನಮ್ಮ ವೇದಿಕೆಯಲ್ಲಿರುವ ವಿಭಾಗಗಳು ಮತ್ತು ಸೇವೆಗಳು</h3>
    <p>ದೈನಂದಿನ ಆಹಾರ ಪದಾರ್ಥಗಳಿಂದ ಹಿಡಿದು ಮನೆ ಮತ್ತು ತೋಟದ ಅಗತ್ಯ ಸೇವೆಗಳವರೆಗೆ</p>
  </div>

  <div class="grid-3">
    <div class="box-card">
      <div class="box-ico">🐟</div>
      <h4>Fresh Fish & Chicken</h4>
      <p>ತಾಜಾ ಮೀನು ಮತ್ತು ಚಿಕನ್ — ಇಷ್ಟದ ತೂಕ, ಕಟಿಂಗ್ ಆಯ್ಕೆ ಮತ್ತು ವಿಶೇಷ ನೋಟ್ (`ತಲೆ ಬೇಕು / ಬಾಲ ಬೇಡ`) ಸೌಲಭ್ಯ.</p>
    </div>
    <div class="box-card">
      <div class="box-ico">🛒</div>
      <h4>Grocery & Fruits</h4>
      <p>ಅಡುಗೆ ಮನೆಯ ದೈನಂದಿನ ದಿನಸಿ ಸಾಮಗ್ರಿಗಳು ಹಾಗೂ ತಾಜಾ ಹಣ್ಣುಗಳ ಸುಲಭ ಆಯ್ಕೆ.</p>
    </div>
    <div class="box-card">
      <div class="box-ico">🥛</div>
      <h4>Dairy Items</h4>
      <p>ಹಾಲು, ಮೊಸರು, ಬೆಣ್ಣೆ, ತುಪ್ಪ ಸೇರಿದಂತೆ ದೈನಂದಿನ ಡೈರಿ ಉತ್ಪನ್ನಗಳ ವ್ಯವಸ್ಥೆ.</p>
    </div>
    <div class="box-card">
      <div class="box-ico">🔧</div>
      <h4>Electric & Plumbing</h4>
      <p>ವೈರಿಂಗ್, ಸ್ವಿಚ್-ಬೋರ್ಡ್, ಮೋಟಾರ್, ಪೈಪ್ ಮತ್ತು ನಲ್ಲಿ ದುರಸ್ತಿಗೆ ತಾಂತ್ರಿಕ ಸೇವೆಗಳು.</p>
    </div>
    <div class="box-card">
      <div class="box-ico">🌴</div>
      <h4>ತೆಂಗಿನ ಮರ & Grass Cutting</h4>
      <p>ತೆಂಗಿನ ಮರ ಹತ್ತುವ ಸೇವೆ ಹಾಗೂ ತೋಟ/ಅಂಗಳದ ಹುಲ್ಲು ಕತ್ತರಿಸುವ (Grass Cutting) ಸೇವೆಗಳು.</p>
    </div>
    <div class="box-card">
      <div class="box-ico">💊</div>
      <h4>Medicine & Local Support</h4>
      <p>ಅಗತ್ಯ ಔಷಧಿ ಸೇವೆ ಹಾಗೂ ಸ್ಥಳೀಯ ಜಾಹೀರಾತು ಮತ್ತು ಪಾಲುದಾರರ ನೆಟ್‌ವರ್ಕ್.</p>
    </div>
  </div>
</section>

<section class="section" style="padding-top: 6px;">
  <div class="why-card">
    <span class="sec-pill">ನಮ್ಮ ಆಯ್ಕೆ ಯಾಕೆ?</span>
    <h3 style="font-size:1.3rem; font-weight:900; color:var(--navy);">ನಮ್ಮ ಆ್ಯಪ್ ಅನ್ನೇ ಯಾಕೆ ಬಳಸಬೇಕು?</h3>
    <p style="font-size:0.86rem; color:var(--muted); margin-top:3px;">ಒಮ್ಮೆ ಬಳಸಿದರೆ ಡಿಲೀಟ್ ಮಾಡದೆ ನಿಮ್ಮ ಫೋನ್‌ನಲ್ಲೇ ಉಳಿಸಿಕೊಂಡು ಪದೇ ಪದೇ ಆರ್ಡರ್ ಮಾಡುವಷ್ಟು ಉಪಯುಕ್ತ</p>

    <div class="why-grid">
      <div class="why-item">
        <b>ಪ್ರತಿ ದಿನದ ಅಗತ್ಯಕ್ಕೆ ಒಂದೇ ಜಾಗ</b>
        <span>ಮುಂಜಾನೆಯ ತಾಜಾ ಮೀನು/ಚಿಕನ್‌ನಿಂದ ಮನೆಯ ಸಣ್ಣಪುಟ್ಟ ಸೇವೆಗಳವರೆಗೆ ಎಲ್ಲವೂ ಒಂದೇ ಕಡೆ ಲಭ್ಯ.</span>
      </div>
      <div class="why-item">
        <b>ನಿಮ್ಮ ರುಚಿಗೆ ತಕ್ಕ ಕಟಿಂಗ್ & Note</b>
        <span>`ತಲೆ ಬೇಕು`, `ಬಾಲ ಬೇಡ` ಮುಂತಾದ ಸೂಚನೆಗಳನ್ನು ನೇರವಾಗಿ ಬರೆಯುವ ಸೌಲಭ್ಯ.</span>
      </div>
      <div class="why-item">
        <b>ನಮ್ಮ ನೆಲದವರ ಸೇವೆ & ನಂಬಿಕೆ</b>
        <span>ಕುಂದಾಪುರ ಭಾಗದ ಸ್ಥಳೀಯ ಅಂಗಡಿಗಳು ಮತ್ತು ಸೇವಾ ಪಾಲುದಾರರೊಂದಿಗೆ ನೇರ ಸಂಪರ್ಕ.</span>
      </div>
      <div class="why-item">
        <b>ಲೈವ್ ಅಪ್‌ಡೇಟ್ & ಬ್ರ್ಯಾಂಡ್ ಪ್ರಚಾರ</b>
        <span>ರಿಯಲ್-ಟೈಮ್ ಸ್ಥಿತಿ ಮತ್ತು Image/Video ಜಾಹೀರಾತುಗಳ ಮೂಲಕ ಸ್ಥಳೀಯ ವ್ಯವಹಾರಗಳಿಗೆ ಬೆಂಬಲ.</span>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="footer-inner">
    <div>
      <strong style="color:#fff;">KundaFresh</strong> • ಕುಂದಾಪುರ & ಸುತ್ತಮುತ್ತಲಿನ ತಾಜಾ ಸೇವೆಗಳ ವೇದಿಕೆ
    </div>
    <div style="display:flex; gap:8px; flex-wrap:wrap;">
      <button type="button" class="btn btn-sm btn-teal" onclick="openJoinModal()">🤝 Join Us</button>
      <button type="button" class="btn btn-sm btn-orange" onclick="openModal('adModal')">📢 Advertise With Us</button>
    </div>
  </div>
</footer>

<!-- Join Us Modal: Zone Dropdown + Detailed Fields + WhatsApp Document Guidance -->
<div class="modal" id="joinModal">
  <div class="modal-sheet">
    <div style="display:flex; justify-content:space-between; align-items:center;">
      <h3 style="font-size:1.05rem; font-weight:900;">🤝 Join KundaFresh</h3>
      <button type="button" class="btn btn-sm btn-danger" onclick="closeModal('joinModal')">✕</button>
    </div>

    <label>ನೀವು ಯಾರಾಗಿ ಸೇರಲು ಬಯಸುತ್ತೀರಿ? *</label>
    <select id="joinRoleSelect" onchange="toggleJoinRoleFields()">
      <option value="shop_owner">🏪 Shop Owner (ಅಂಗಡಿ ಮಾಲೀಕರು)</option>
      <option value="delivery_boy">🛵 Delivery Boy (ಡೆಲಿವರಿ ಪಾಲುದಾರರು)</option>
    </select>

    <label>ನಿಮ್ಮ ಊರು ಯಾವ Zone ಗೆ ಬರುತ್ತದೆ? (Zone ಆಯ್ಕೆ ಮಾಡಿ) *</label>
    <select id="joinZoneSelect"></select>

    <label>ನಿಮ್ಮ ಊರು / ಪ್ರದೇಶದ ಹೆಸರು *</label>
    <input type="text" id="joinTown" placeholder="ಉದಾ: ಬಗ್ವಾಡಿ / ಹೆಮ್ಮಾಡಿ / ಕೋಟೇಶ್ವರ">

    <label>ಪೂರ್ಣ ಹೆಸರು *</label>
    <input type="text" id="joinName" placeholder="ಉದಾ: ರಮೇಶ್ ನಾಯ್ಕ">

    <label>ಮೊಬೈಲ್ / WhatsApp ನಂಬರ್ (10 ಅಂಕಿ) *</label>
    <input type="tel" id="joinPhone" maxlength="10" placeholder="9876543210">

    <div id="ownerExtraFields">
      <label>ಅಂಗಡಿ / ಬ್ಯುಸಿನೆಸ್ ಹೆಸರು *</label>
      <input type="text" id="joinShopName" placeholder="ಉದಾ: ಶ್ರೀ ಲಕ್ಷ್ಮಿ ಫ್ರೆಶ್ ಸ್ಟೋರ್">

      <label>ವಿಭಾಗ / ಸೇವೆ *</label>
      <input type="text" id="joinServiceType" placeholder="ಉದಾ: Fish, Chicken, Grocery, Electric, Plumbing...">

      <label>ಅಂಗಡಿಯ ವಿಳಾಸ / ಲ್ಯಾಂಡ್‌ಮಾರ್ಕ್ *</label>
      <input type="text" id="joinShopAddr" placeholder="ಉದಾ: ಮುಖ್ಯ ರಸ್ತೆ, ಹತ್ತಿರ ಬಸ್ ನಿಲ್ದಾಣ">
    </div>

    <div id="riderExtraFields" style="display:none;">
      <label>ವಾಹನದ ವಿವರ (Bike / Scooter) *</label>
      <input type="text" id="joinVehicle" placeholder="ಉದಾ: Hero Splendor / Honda Activa">

      <label>ವಾಹನ ನಂಬರ್ / Driving License ವಿವರ *</label>
      <input type="text" id="joinLicenseNo" placeholder="ಉದಾ: KA20-XX-1234 / DL No">
    </div>

    <div class="doc-hint-box" id="docRequirementHint">
      <b>📎 ವೆರಿಫಿಕೇಶನ್ ಡಾಕ್ಯುಮೆಂಟ್ ಸೂಚನೆ:</b>
      ಅರ್ಜಿ ಸಲ್ಲಿಸಿದ ತಕ್ಷಣ ನಿಮ್ಮ <strong>Aadhaar Card</strong> ಮತ್ತು <strong>ಅಂಗಡಿ ಫೋಟೋ / ಬ್ಯುಸಿನೆಸ್ ವಿವರ</strong>ವನ್ನು <strong>WhatsApp</strong> ಮೂಲಕ ಕಳುಹಿಸಿ.
    </div>

    <button type="button" class="btn btn-success" style="width:100%; margin-top:14px;" onclick="submitJoinRegistration()">✅ Submit Application</button>

    <div id="afterJoinWaBox" style="display:none; margin-top:12px; padding:12px; border-radius:12px; background:#f0fdf4; border:1px solid #86efac; text-align:center;">
      <div style="font-size:0.84rem; font-weight:800; color:#14532d; margin-bottom:8px;" id="afterJoinMsg"></div>
      <a id="waDocLink" href="#" target="_blank" rel="noopener" class="btn btn-wa" style="width:100%;">📲 WhatsApp ನಲ್ಲಿ Documents ಕಳುಹಿಸಿ</a>
    </div>
  </div>
</div>

<!-- Advertise With Us Modal -->
<div class="modal" id="adModal">
  <div class="modal-sheet">
    <div style="display:flex; justify-content:space-between; align-items:center;">
      <h3 style="font-size:1.05rem; font-weight:900;">📢 Advertise With Us</h3>
      <button type="button" class="btn btn-sm btn-danger" onclick="closeModal('adModal')">✕</button>
    </div>

    <label>ಜಾಹೀರಾತು ತಂದ ನಿಮ್ಮ ಹೆಸರು / ಮೊಬೈಲ್ *</label>
    <input type="text" id="adRef" placeholder="ಉದಾ: ಕಿರಣ್ - 9845012345">

    <label>ಅಂಗಡಿ / ಸಂಸ್ಥೆಯ ಹೆಸರು *</label>
    <input type="text" id="adBiz" placeholder="ಉದಾ: ಕುಂದಾಪುರ ಜ್ಯುವೆಲರಿ">

    <label>ಜಾಹೀರಾತು ವಿವರ / Image ಅಥವಾ Video ಲಿಂಕ್</label>
    <input type="text" id="adOffer" placeholder="ಉದಾ: Image/Video Ad - 15 ದಿನ">

    <label>ಸಂಪರ್ಕ ಮೊಬೈಲ್ (10 ಅಂಕಿ) *</label>
    <input type="tel" id="adPhone" maxlength="10" placeholder="9876543210">

    <button type="button" class="btn btn-orange" style="width:100%; margin-top:14px;" onclick="submitAdInquiry()">✅ Submit Ad Request</button>
  </div>
</div>

<script>
  // ಡಾಕ್ಯುಮೆಂಟ್ ಪಡೆಯಲು ನಿಮ್ಮ WhatsApp ನಂಬರ್ (91 + 10 ಅಂಕಿ) ಇಲ್ಲಿ ಹಾಕಿ
  const ADMIN_WHATSAPP_NUMBER = "919845000000";

  const RTDB_BASE = "https://hudkoreels-22c3d-default-rtdb.firebaseio.com/kundafresh_rtdb";
  const ORDERS_KEY = "kundafresh_pro_orders_v1";
  const ADS_KEY = "kundafresh_media_ads_v1";
  const AD_INQ_KEY = "kundafresh_ad_inquiries_v1";
  const JOIN_REQ_KEY = "kundafresh_join_requests_v1";
  const ZONES_KEY = "kundafresh_master_zones_v1";
  const CONFIG_KEY = "kundafresh_master_config_v1";

  const DEFAULT_ZONES = ["Bagvadi - Hemmadi - Noojadi - Haklady", "Kundapura - Koteshwara - Tekkatte"];
  const DEFAULT_MEDIA_ADS = [
    { id: "m_ad_1", type: "image", src: "https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?auto=format&fit=crop&w=900&q=80", fee: 1000, durationSec: 4, active: true },
    { id: "m_ad_2", type: "video", src: "https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4", fee: 2000, durationSec: 6, active: true }
  ];

  const KUNDAPURA_STORIES = [
    {
      badge: "01 / 04 • ಪವಿತ್ರ ಕ್ಷೇತ್ರಗಳು & ಭಕ್ತಿ",
      title: "ಕುಂದಾಪುರದ ಪವಿತ್ರ ದೇವಸ್ಥಾನಗಳು ಮತ್ತು ಭಕ್ತಿಯ ಲಯ",
      body: "ಶತಮಾನಗಳ ಇತಿಹಾಸ ಹೊಂದಿರುವ ಕುಂದೇಶ್ವರ ದೇವಸ್ಥಾನ, ಕೋಟೇಶ್ವರದ ಕೋಟಿಲಿಂಗೇಶ್ವರ, ಕೊಲ್ಲೂರು ಮೂಕಾಂಬಿಕಾ ಮತ್ತು ಆನೆಗುಡ್ಡೆ ಸಿದ್ಧಿವಿನಾಯಕನ ಸನ್ನಿಧಿಗಳು — ಕುಂದಾಪುರದ ಹಬ್ಬ, ಜಾತ್ರೆ ಮತ್ತು ಸಂಪ್ರದಾಯಗಳು ಇಲ್ಲಿನ ಪ್ರತಿ ಮನೆಯ ಸಂಭ್ರಮಕ್ಕೆ ಜೀವ ತುಂಬುತ್ತವೆ.",
      places: ["🕉️ ಕುಂದೇಶ್ವರ ದೇವಸ್ಥಾನ", "🔱 ಕೋಟೇಶ್ವರ ಕೋಟಿಲಿಂಗೇಶ್ವರ", "🙏 ಕೊಲ್ಲೂರು ಮೂಕಾಂಬಿಕಾ", "🐘 ಆನೆಗುಡ್ಡೆ ಗಣಪತಿ"]
    },
    {
      badge: "02 / 04 • ತೀರ, ನದಿ & ಕಡಲ ತಾಜಾತನ",
      title: "ಸೌಪರ್ಣಿಕಾ, ವಾರಾಹಿ, ಪಂಚಗಂಗಾವಳಿ ಮತ್ತು ಅರಬ್ಬೀ ಕಡಲ ತೀರ",
      body: "ಕಡಲ ಅಲೆಗಳು ಮತ್ತು ನದಿಗಳ ಸಂಗಮದ ನಡುವೆ ಬೆಳೆದ ಕುಂದಾಪುರ ಭಾಗದ ತಾಜಾ ಮೀನು, ಸಮುದ್ರದ ಸೊಬಗು ಮತ್ತು ಶಾಂತ ಸಂಜೆಗಳು ಇಲ್ಲಿನ ಜನರ ಬದುಕಿನ ಅವಿಭಾಜ್ಯ ಅಂಗ. ಬೆಳಗಿನ ತಾಜಾತನ ನೇರವಾಗಿ ನಿಮ್ಮ ಮನೆಗೆ ತಲುಪುವಂತಿರಬೇಕು ಎಂಬುದೇ ನಮ್ಮ ಆಶಯ.",
      places: ["🌊 ಕುಂದಾಪುರ ಕಡಲ ತೀರ", "🚣 ಪಂಚಗಂಗಾವಳಿ ನದಿ", "🌅 ಮರವಂತೆ & ಕೋಡಿ", "🐟 ತಾಜಾ ಕಡಲ ಮೀನು"]
    },
    {
      badge: "03 / 04 • ಸುತ್ತಮುತ್ತಲ ಊರುಗಳು & ಹಸಿರು",
      title: "ಬಗ್ವಾಡಿ, ಹೆಮ್ಮಾಡಿ, ಹಕ್ಲಾಡಿ, ನೂಜಾಡಿ — ಹಸಿರು ತೋಟಗಳ ಊರುಗಳು",
      body: "ಹೈವೇ ಪಕ್ಕದ ಪೇಟೆಗಳಿಂದ ಹಿಡಿದು ಒಳನಾಡಿನ ತೆಂಗು, ಅಡಿಕೆ, ಭತ್ತದ ಗದ್ದೆಗಳ ನಡುವಿನ ಊರುಗಳವರೆಗೆ — ಬಗ್ವಾಡಿ, ಹೆಮ್ಮಾಡಿ, ಹಕ್ಲಾಡಿ, ನೂಜಾಡಿ, ತೆಕ್ಕಟ್ಟೆ ಮುಂತಾದ ಪ್ರದೇಶಗಳ ಜನರ ದೈನಂದಿನ ಅಗತ್ಯಗಳನ್ನು ವೇಗವಾಗಿ ಪೂರೈಸಲು KundaFresh ಸದಾ ಸಿದ್ಧ.",
      places: ["🌴 ಬಗ್ವಾಡಿ & ಹೆಮ್ಮಾಡಿ", "🌿 ಹಕ್ಲಾಡಿ & ನೂಜಾಡಿ", "🛣️ ಕೋಟೇಶ್ವರ & ತೆಕ್ಕಟ್ಟೆ", "🌾 ಹಸಿರು ಗ್ರಾಮೀಣ ಲಯ"]
    },
    {
      badge: "04 / 04 • ದೈನಂದಿನ ಬದುಕಿನ ವಿಶ್ವಾಸಾರ್ಹ ಸಂಗಾತಿ",
      title: "ಪ್ರತಿ ದಿನದ ಅಗತ್ಯಕ್ಕೆ ನಿಮ್ಮ ಫೋನ್‌ನಲ್ಲಿರುವ ನಂಬಿಕೆಯ ಆ್ಯಪ್",
      body: "ಇಂದು ತಾಜಾ ಮೀನು ಅಥವಾ ಚಿಕನ್, ನಾಳೆ ದಿನಸಿ ಅಥವಾ ಹಣ್ಣು, ಮತ್ತೊಂದು ದಿನ ಎಲೆಕ್ಟ್ರಿಕಲ್, ಪ್ಲಂಬಿಂಗ್ ಅಥವಾ ತೆಂಗಿನ ಮರ ಹತ್ತುವ ಸೇವೆ — ನಿಮ್ಮ ಮನೆಯ ಪ್ರತಿ ಅಗತ್ಯಕ್ಕೂ ತಕ್ಷಣ ಸ್ಪಂದಿಸುವ ವೇದಿಕೆಯಾಗಿ ಇದನ್ನು ಸದಾ ಜೊತೆಗಿಟ್ಟುಕೊಳ್ಳಿ.",
      places: ["🐟 Fish & Chicken", "🛒 Grocery & Dairy", "🔧 Electric & Plumbing", "🌴 Tree & Grass Care"]
    }
  ];

  let storyIndex = 0;
  let storyTimer = null;
  let adIndex = 0;
  let adTimer = null;

  function toast(msg) {
    const el = document.getElementById("toast");
    el.textContent = msg;
    el.style.display = "block";
    clearTimeout(window._toastT);
    window._toastT = setTimeout(() => { el.style.display = "none"; }, 2300);
  }

  function openModal(id) { document.getElementById(id).classList.add("open"); }
  function closeModal(id) { document.getElementById(id).classList.remove("open"); }

  function getZones() {
    try {
      const a = JSON.parse(localStorage.getItem(ZONES_KEY) || "[]");
      return Array.isArray(a) && a.length ? a : [...DEFAULT_ZONES];
    } catch (e) { return [...DEFAULT_ZONES]; }
  }

  function populateJoinZoneDropdown() {
    const sel = document.getElementById("joinZoneSelect");
    const zones = getZones();
    sel.innerHTML = zones.map(z => `<option value="${esc(z)}">${esc(z)}</option>`).join("");
  }

  function openJoinModal() {
    populateJoinZoneDropdown();
    toggleJoinRoleFields();
    document.getElementById("afterJoinWaBox").style.display = "none";
    openModal("joinModal");
  }

  function toggleJoinRoleFields() {
    const role = document.getElementById("joinRoleSelect").value;
    document.getElementById("ownerExtraFields").style.display = role === "shop_owner" ? "block" : "none";
    document.getElementById("riderExtraFields").style.display = role === "delivery_boy" ? "block" : "none";
    document.getElementById("docRequirementHint").innerHTML = role === "shop_owner"
      ? `<b>📎 ವೆರಿಫಿಕೇಶನ್ ಡಾಕ್ಯುಮೆಂಟ್ ಸೂಚನೆ:</b> ಅರ್ಜಿ ಸಲ್ಲಿಸಿದ ತಕ್ಷಣ ನಿಮ್ಮ <strong>Aadhaar Card</strong> ಮತ್ತು <strong>ಅಂಗಡಿ ಫೋಟೋ / ಬ್ಯುಸಿನೆಸ್ ವಿವರ</strong>ವನ್ನು <strong>WhatsApp</strong> ಮೂಲಕ ಕಳುಹಿಸಿ.`
      : `<b>📎 ವೆರಿಫಿಕೇಶನ್ ಡಾಕ್ಯುಮೆಂಟ್ ಸೂಚನೆ:</b> ಅರ್ಜಿ ಸಲ್ಲಿಸಿದ ತಕ್ಷಣ ನಿಮ್ಮ <strong>Aadhaar Card</strong>, <strong>Driving License</strong> ಮತ್ತು <strong>Rider Photo</strong>ವನ್ನು <strong>WhatsApp</strong> ಮೂಲಕ ಕಳುಹಿಸಿ.`;
  }

  function renderStory() {
    const s = KUNDAPURA_STORIES[storyIndex % KUNDAPURA_STORIES.length];
    document.getElementById("storyBadge").textContent = s.badge;
    document.getElementById("storyTitle").textContent = s.title;
    document.getElementById("storyBody").textContent = s.body;
    document.getElementById("storyPlaces").innerHTML = s.places.map(p => `<span class="place-pill">${esc(p)}</span>`).join("");
    document.getElementById("storyProgress").innerHTML = KUNDAPURA_STORIES
      .map((_, i) => `<div class="prog-bar ${i === storyIndex ? "active" : ""}" onclick="goStory(${i})"></div>`)
      .join("");

    clearTimeout(storyTimer);
    storyTimer = setTimeout(() => {
      storyIndex = (storyIndex + 1) % KUNDAPURA_STORIES.length;
      renderStory();
    }, 5500);
  }

  function goStory(i) { storyIndex = i; renderStory(); }
  function nextStory() { storyIndex = (storyIndex + 1) % KUNDAPURA_STORIES.length; renderStory(); }
  function prevStory() { storyIndex = (storyIndex - 1 + KUNDAPURA_STORIES.length) % KUNDAPURA_STORIES.length; renderStory(); }

  async function rtdbPut(path, val) {
    try {
      await fetch(`${RTDB_BASE}/${path}.json`, {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(val)
      });
    } catch (e) {}
  }

  async function rtdbGet(path) {
    try {
      const res = await fetch(`${RTDB_BASE}/${path}.json`);
      if (!res.ok) return null;
      return await res.json();
    } catch (e) { return null; }
  }

  async function syncCloud() {
    const [orders, ads, config, zones, joinReqs] = await Promise.all([
      rtdbGet("orders"), rtdbGet("ads"), rtdbGet("config"), rtdbGet("zones"), rtdbGet("join_requests")
    ]);
    if (Array.isArray(orders)) localStorage.setItem(ORDERS_KEY, JSON.stringify(orders));
    if (Array.isArray(ads) && ads.length) localStorage.setItem(ADS_KEY, JSON.stringify(ads));
    if (config && typeof config === "object") localStorage.setItem(CONFIG_KEY, JSON.stringify(config));
    if (Array.isArray(zones) && zones.length) localStorage.setItem(ZONES_KEY, JSON.stringify(zones));
    if (Array.isArray(joinReqs)) localStorage.setItem(JOIN_REQ_KEY, JSON.stringify(joinReqs));

    applyConfig();
    renderAds();
  }

  function applyConfig() {
    try {
      const cfg = JSON.parse(localStorage.getItem(CONFIG_KEY) || "{}");
      if (cfg.headerTagline) document.getElementById("headerTagline").textContent = cfg.headerTagline;
    } catch (e) {}
  }

  function getActiveAds() {
    const raw = localStorage.getItem(ADS_KEY);
    if (!raw) return DEFAULT_MEDIA_ADS.filter(a => a.active);
    try {
      const a = JSON.parse(raw);
      return Array.isArray(a) ? a.filter(x => x.active !== false) : DEFAULT_MEDIA_ADS;
    } catch (e) { return DEFAULT_MEDIA_ADS; }
  }

  function playCurrentVideo(ads, idx) {
    const track = document.getElementById("adSlidesTrack");
    const videos = track.querySelectorAll("video");
    videos.forEach(v => { v.pause(); v.currentTime = 0; });
    if (ads[idx] && ads[idx].type === "video" && videos[idx]) {
      videos[idx].play().catch(() => {});
    }
  }

  function renderAds() {
    const ads = getActiveAds();
    const track = document.getElementById("adSlidesTrack");
    const dots = document.getElementById("adDotsBox");
    const counter = document.getElementById("adCounter");

    if (!ads.length) { track.innerHTML = ""; dots.innerHTML = ""; counter.textContent = "No Active Ads"; return; }
    if (adIndex >= ads.length) adIndex = 0;
    counter.textContent = `Ad ${adIndex + 1} / ${ads.length}`;

    track.innerHTML = ads.map(ad => {
      const media = ad.type === "video"
        ? `<video src="${esc(ad.src)}" autoplay muted loop playsinline></video>`
        : `<img src="${esc(ad.src)}" alt="Ad">`;
      return `<div class="ad-slide">${media}<span class="ad-badge">${ad.type === "video" ? "VIDEO AD" : "AD"}</span></div>`;
    }).join("");

    dots.innerHTML = ads.map((_, i) => `<button type="button" class="ad-dot ${i === adIndex ? "active" : ""}" onclick="goAd(${i})"></button>`).join("");
    track.style.transform = `translateX(-${adIndex * 100}%)`;
    playCurrentVideo(ads, adIndex);

    clearTimeout(adTimer);
    if (ads.length > 1) {
      const sec = Math.min(60, Math.max(2, Number(ads[adIndex]?.durationSec || 4)));
      adTimer = setTimeout(() => { adIndex = (adIndex + 1) % ads.length; renderAds(); }, sec * 1000);
    }
  }

  function goAd(i) { adIndex = i; renderAds(); }

  function trackByOrderNo() {
    const query = (document.getElementById("orderNoInput").value || "").trim().toUpperCase();
    const box = document.getElementById("orderTrackResult");
    if (!query) { toast("ದಯವಿಟ್ಟು Order No ನಮೂದಿಸಿ."); return; }

    let orders = [];
    try { orders = JSON.parse(localStorage.getItem(ORDERS_KEY) || "[]"); } catch (e) {}
    const found = orders.find(o => String(o.id || "").toUpperCase() === query);
    box.style.display = "block";

    if (!found) {
      box.innerHTML = `<b style="color:var(--danger);">Order No "${esc(query)}" ಕಂಡುಬಂದಿಲ್ಲ.</b>`;
      return;
    }

    box.innerHTML = `
      <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; flex-wrap:wrap;">
        <b>Order No: #${esc(found.id)}</b>
        <span style="background:#dcfce7; color:#166534; padding:3px 10px; border-radius:999px; font-size:0.75rem; font-weight:800;">${esc(found.status || "Pending")}</span>
      </div>
      <div style="margin-top:6px;"><b>ಗ್ರಾಹಕ:</b> ${esc(found.name || "-")} • <b>ಮೊತ್ತ:</b> ₹${Number(found.total || 0)}</div>
      ${found.zone ? `<div style="font-size:0.8rem; color:var(--muted); margin-top:2px;">📍 Zone: ${esc(found.zone)}</div>` : ""}
      ${found.note ? `<div style="margin-top:6px; font-size:0.8rem; font-weight:800; color:#9a3412; background:#ffedd5; padding:4px 8px; border-radius:7px; display:inline-block;">📝 Note: ${esc(found.note)}</div>` : ""}
    `;
  }

  async function submitJoinRegistration() {
    const role = document.getElementById("joinRoleSelect").value;
    const zone = document.getElementById("joinZoneSelect").value;
    const town = (document.getElementById("joinTown").value || "").trim();
    const name = (document.getElementById("joinName").value || "").trim();
    const phone = (document.getElementById("joinPhone").value || "").trim();
    const shopName = (document.getElementById("joinShopName").value || "").trim();
    const serviceType = (document.getElementById("joinServiceType").value || "").trim();
    const shopAddr = (document.getElementById("joinShopAddr").value || "").trim();
    const vehicle = (document.getElementById("joinVehicle").value || "").trim();
    const licenseNo = (document.getElementById("joinLicenseNo").value || "").trim();

    if (!zone || !town || !name || !/^[6-9][0-9]{9}$/.test(phone)) {
      toast("Zone, ಊರು, ಹೆಸರು ಮತ್ತು 10 ಅಂಕಿಯ ಮೊಬೈಲ್ ಸಂಖ್ಯೆ ನಮೂದಿಸಿ.");
      return;
    }
    if (role === "shop_owner" && (!shopName || !serviceType || !shopAddr)) {
      toast("ಅಂಗಡಿ ಹೆಸರು, ವಿಭಾಗ/ಸೇವೆ ಮತ್ತು ವಿಳಾಸ ನಮೂದಿಸಿ.");
      return;
    }
    if (role === "delivery_boy" && (!vehicle || !licenseNo)) {
      toast("ವಾಹನದ ವಿವರ ಮತ್ತು ಲೈಸೆನ್ಸ್/ವಾಹನ ನಂಬರ್ ನಮೂದಿಸಿ.");
      return;
    }

    const reqId = "JOIN-" + Math.floor(1000 + Math.random() * 9000);
    const roleLabel = role === "shop_owner" ? "Shop Owner" : "Delivery Boy";

    let list = [];
    try { list = JSON.parse(localStorage.getItem(JOIN_REQ_KEY) || "[]"); } catch (e) {}
    list.unshift({
      id: reqId,
      role,
      roleLabel,
      zone,
      town,
      name,
      phone,
      shopName: role === "shop_owner" ? shopName : "",
      serviceType: role === "shop_owner" ? serviceType : "",
      shopAddr: role === "shop_owner" ? shopAddr : "",
      vehicle: role === "delivery_boy" ? vehicle : "",
      licenseNo: role === "delivery_boy" ? licenseNo : "",
      docInstruction: role === "shop_owner" ? "Send Aadhaar & Shop Photo via WhatsApp" : "Send Aadhaar, DL & Rider Photo via WhatsApp",
      status: "Pending Verification",
      createdAt: new Date().toLocaleString()
    });
    localStorage.setItem(JOIN_REQ_KEY, JSON.stringify(list));
    await rtdbPut("join_requests", list);

    const waText = role === "shop_owner"
      ? `ನಮಸ್ಕಾರ, ನಾನು KundaFresh Join Us ಮೂಲಕ ಅರ್ಜಿ ಸಲ್ಲಿಸಿದ್ದೇನೆ.\nID: ${reqId}\nRole: Shop Owner\nಹೆಸರು: ${name}\nಫೋನ್: ${phone}\nZone: ${zone}\nಊರು: ${town}\nಅಂಗಡಿ: ${shopName} (${serviceType})\nವಿಳಾಸ: ${shopAddr}\n(Aadhaar Card ಮತ್ತು ಅಂಗಡಿ ಫೋಟೋ ಕಳುಹಿಸುತ್ತಿದ್ದೇನೆ)`
      : `ನಮಸ್ಕಾರ, ನಾನು KundaFresh Join Us ಮೂಲಕ ಅರ್ಜಿ ಸಲ್ಲಿಸಿದ್ದೇನೆ.\nID: ${reqId}\nRole: Delivery Boy\nಹೆಸರು: ${name}\nಫೋನ್: ${phone}\nZone: ${zone}\nಊರು: ${town}\nವಾಹನ: ${vehicle}\nDL / Vehicle No: ${licenseNo}\n(Aadhaar Card, Driving License ಮತ್ತು Rider Photo ಕಳುಹಿಸುತ್ತಿದ್ದೇನೆ)`;

    document.getElementById("waDocLink").href = `https://wa.me/${ADMIN_WHATSAPP_NUMBER}?text=${encodeURIComponent(waText)}`;
    document.getElementById("afterJoinMsg").textContent = `ಅರ್ಜಿ #${reqId} Admin Panel ಗೆ ಕಳುಹಿಸಲಾಗಿದೆ! ಈಗ WhatsApp ಮೂಲಕ ದಾಖಲೆಗಳನ್ನು ಕಳುಹಿಸಿ.`;
    document.getElementById("afterJoinWaBox").style.display = "block";
    toast(`ಅರ್ಜಿ #${reqId} ಸಲ್ಲಿಕೆಯಾಗಿದೆ!`);
  }

  async function submitAdInquiry() {
    const refUser = (document.getElementById("adRef").value || "").trim();
    const biz = (document.getElementById("adBiz").value || "").trim();
    const offer = (document.getElementById("adOffer").value || "").trim();
    const phone = (document.getElementById("adPhone").value || "").trim();

    if (!refUser || !biz || !/^[6-9][0-9]{9}$/.test(phone)) {
      toast("ಹೆಸರು/ಫೋನ್, ಬ್ಯುಸಿನೆಸ್ ಹೆಸರು ಮತ್ತು 10 ಅಂಕಿಯ ಫೋನ್ ಸಂಖ್ಯೆ ಹಾಕಿ.");
      return;
    }

    let list = [];
    try { list = JSON.parse(localStorage.getItem(AD_INQ_KEY) || "[]"); } catch (e) {}
    list.unshift({
      id: "ADINQ-" + Math.floor(1000 + Math.random() * 9000),
      refUser, biz, offer, phone,
      commissionStatus: "Pending Approval",
      createdAt: new Date().toLocaleString()
    });
    localStorage.setItem(AD_INQ_KEY, JSON.stringify(list));
    await rtdbPut("ad_inquiries", list);

    document.getElementById("adRef").value = "";
    document.getElementById("adBiz").value = "";
    document.getElementById("adOffer").value = "";
    document.getElementById("adPhone").value = "";
    closeModal("adModal");
    toast("Ad ರಿಕ್ವೆಸ್ಟ್ ಸಲ್ಲಿಕೆಯಾಗಿದೆ!");
  }

  function esc(s) {
    return String(s || "").replace(/[&<>"']/g, m => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[m]));
  }

  renderStory();
  applyConfig();
  renderAds();
  syncCloud();
  setInterval(syncCloud, 7000);
</script>
</body>
</html>
