<!DOCTYPE html>
<html lang="tl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TuklasMauban</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --ocean:#0B4F6C;
    --ocean-dark:#083849;
    --mango:#FFB627;
    --coral:#F45B69;
    --cream:#FFF8ED;
    --ink:#20262B;
    --line:#E8DCC4;
    --star:#FFB627;
    --star-off:#DCD3C0;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  body{
    font-family:'Inter', sans-serif;
    background:var(--cream);
    color:var(--ink);
    min-height:100vh;
  }
  h1,h2,h3,.brand{ font-family:'Baloo 2', sans-serif; }

  /* ===== HEADER ===== */
  header{
    background:var(--ocean);
    color:#fff;
    padding:14px 18px;
    display:flex;
    align-items:center;
    gap:12px;
    position:sticky;
    top:0;
    z-index:20;
    box-shadow:0 3px 0 var(--mango);
  }
  header .backBtn{
    background:none;
    border:2px solid rgba(255,255,255,.5);
    color:#fff;
    border-radius:50%;
    width:36px;
    height:36px;
    font-size:18px;
    cursor:pointer;
    display:none;
    align-items:center;
    justify-content:center;
    flex-shrink:0;
  }
  header .backBtn.show{ display:flex; }

  .logo-badge{
    width:42px; height:42px;
    border-radius:50%;
    background:linear-gradient(145deg, var(--mango), var(--coral));
    display:flex; align-items:center; justify-content:center;
    font-size:20px;
    flex-shrink:0;
    box-shadow:0 0 0 2px rgba(255,255,255,.6) inset;
  }

  header .titles{ flex:1; min-width:0; }
  header .brand{ font-size:19px; font-weight:800; letter-spacing:.3px; line-height:1.1; }
  header .sub{ font-size:12px; opacity:.85; }

  .headerBtn{
    background:none;
    border:none;
    color:#fff;
    font-size:22px;
    cursor:pointer;
    padding:4px 6px;
    flex-shrink:0;
  }
  .langBtn{
    background:rgba(255,255,255,.15);
    border:1px solid rgba(255,255,255,.4);
    color:#fff;
    font-size:12.5px;
    font-weight:700;
    font-family:'Inter', sans-serif;
    padding:7px 11px;
    border-radius:99px;
    cursor:pointer;
    display:flex;
    align-items:center;
    gap:5px;
    flex-shrink:0;
    white-space:nowrap;
  }
  .langBtn:hover{ background:rgba(255,255,255,.25); }
  .loginPill{
    display:flex;
    align-items:center;
    gap:6px;
    background:rgba(255,255,255,.15);
    border:1px solid rgba(255,255,255,.4);
    color:#fff;
    font-size:12.5px;
    font-weight:600;
    padding:7px 12px;
    border-radius:99px;
    cursor:pointer;
    white-space:nowrap;
    flex-shrink:0;
  }

  .menuDropdown{
    position:absolute;
    top:60px; right:16px;
    background:#fff;
    border:1px solid var(--line);
    border-radius:12px;
    box-shadow:0 8px 20px rgba(0,0,0,.15);
    overflow:hidden;
    z-index:30;
    min-width:170px;
  }
  .menuDropdown button{
    display:block;
    width:100%;
    text-align:left;
    background:none;
    border:none;
    padding:12px 16px;
    font-family:'Inter',sans-serif;
    font-size:14px;
    font-weight:600;
    color:var(--ocean-dark);
    cursor:pointer;
  }
  .menuDropdown button:hover{ background:var(--cream); }

  main{ max-width:640px; margin:0 auto; padding:0 0 20px; position:relative; }
  .padded{ padding:20px; }

  /* ===== HERO / START SCREEN ===== */
  .hero{
    position:relative;
    min-height:78vh;
    display:flex;
    flex-direction:column;
    justify-content:center;
    padding:60px 26px 50px;
    color:#fff;
    text-align:center;
    overflow:hidden;
    background:
      linear-gradient(180deg, rgba(8,40,55,.45) 0%, rgba(8,56,73,.55) 45%, rgba(8,56,73,.9) 100%),
      url('https://picsum.photos/seed/mauban-hero-bay/900/1300') center/cover no-repeat;
  }
  .hero::after{
    content:"";
    position:absolute;
    left:-10%; right:-10%; bottom:-6%;
    height:16%;
    background:#0d4632;
    border-radius:50% 50% 0 0 / 100% 100% 0 0;
    opacity:.85;
  }
  .hero-content{ position:relative; z-index:2; }
  .hero-emoji{
    width:78px; height:78px;
    margin:0 auto 18px;
    border-radius:50%;
    background:linear-gradient(145deg, var(--mango), var(--coral));
    display:flex; align-items:center; justify-content:center;
    font-size:36px;
    box-shadow:0 0 0 4px rgba(255,255,255,.35) inset, 0 8px 20px rgba(0,0,0,.25);
  }
  .hero h1{
    font-size:40px;
    line-height:1.1;
    text-shadow:0 3px 10px rgba(0,0,0,.35);
    margin-bottom:16px;
  }
  .hero h1 span{ color:var(--mango); }
  .hero p{
    font-size:15px;
    line-height:1.6;
    max-width:460px;
    margin:0 auto 30px;
    text-shadow:0 2px 6px rgba(0,0,0,.35);
    opacity:.95;
  }
  .hero-btn{
    display:inline-flex;
    align-items:center;
    justify-content:center;
    gap:8px;
    background:var(--mango);
    color:var(--ocean-dark);
    font-family:'Baloo 2', sans-serif;
    font-weight:800;
    font-size:17px;
    padding:16px 34px;
    border:none;
    border-radius:16px;
    cursor:pointer;
    box-shadow:0 5px 0 #c98a10;
    text-decoration:none;
  }
  .hero-btn:active{ transform:translateY(3px); box-shadow:0 2px 0 #c98a10; }

  /* ===== CATEGORIES ===== */
  .intro{ margin-bottom:22px; }
  .intro h2{ font-size:22px; color:var(--ocean-dark); margin-bottom:4px; }
  .intro p{ font-size:14px; color:#5a5347; }

  .cat-grid{ display:flex; flex-direction:column; gap:16px; }
  .cat-card{
    position:relative;
    height:220px;
    border-radius:18px;
    overflow:hidden;
    cursor:pointer;
    background-size:cover;
    background-position:center;
    box-shadow:0 6px 16px rgba(11,79,108,.18);
    transition:transform .15s ease, box-shadow .15s ease;
    border:none;
    width:100%;
    text-align:left;
    padding:0;
  }
  .cat-card::before{
    content:"";
    position:absolute; inset:0;
    background:linear-gradient(180deg, rgba(0,0,0,0) 40%, rgba(0,0,0,.72) 100%);
  }
  .cat-card:hover, .cat-card:focus-visible{
    transform:translateY(-3px);
    box-shadow:0 10px 22px rgba(11,79,108,.25);
    outline:none;
  }
  .cat-card .cat-label{
    position:absolute;
    left:16px; right:16px; bottom:12px;
    z-index:2;
    display:flex;
    align-items:baseline;
    justify-content:space-between;
    gap:8px;
  }
  .cat-card .cat-label .name{
    color:#fff;
    font-family:'Baloo 2', sans-serif;
    font-weight:800;
    font-size:20px;
    text-shadow:0 2px 6px rgba(0,0,0,.5);
  }
  .cat-card .cat-label .count{
    font-family:'Inter',sans-serif;
    font-weight:600;
    font-size:11.5px;
    color:#fff;
    background:rgba(0,0,0,.4);
    padding:3px 9px;
    border-radius:99px;
    white-space:nowrap;
  }

  .list-head{ margin-bottom:14px; }
  .list-head .eyebrow{ font-size:12px; letter-spacing:.08em; text-transform:uppercase; color:var(--coral); font-weight:700; }
  .list-head h2{ font-size:22px; color:var(--ocean-dark); }

  .place-card{
    background:#fff;
    border:2px solid var(--line);
    border-radius:22px;
    padding:16px;
    margin-bottom:16px;
    display:flex;
    gap:14px;
    align-items:center;
    cursor:pointer;
    transition:box-shadow .15s ease, border-color .15s ease;
    width:100%;
    text-align:left;
  }
  .place-card:hover, .place-card:focus-visible{
    box-shadow:0 6px 16px rgba(11,79,108,.1);
    border-color:var(--mango);
    outline:none;
  }
  .place-card .thumb{
    width:80px; height:80px; border-radius:15px;
    background:var(--ocean);
    color:#fff; display:flex; align-items:center; justify-content:center;
    font-size:36px; flex-shrink:0;
  }
  .place-card .info{ flex:1; min-width:0; }
  .place-card .info h3{ font-size:17px; color:var(--ink); }
  .place-card .info .addr{ font-size:12.5px; color:#8a8175; margin-top:2px; }
  .place-card .info .tags{ margin-top:8px; display:flex; gap:6px; flex-wrap:wrap; align-items:center; }
  .place-card .tag{
    font-size:10.5px; background:var(--cream); border:1px solid var(--line);
    padding:2px 8px; border-radius:99px; color:var(--ocean-dark); font-weight:600;
  }
  .place-card .arrow{ color:var(--mango); font-size:20px; flex-shrink:0; }

  .empty{ text-align:center; padding:40px 10px; color:#8a8175; font-size:14px; }

  .map-head h2{ font-size:22px; color:var(--ocean-dark); margin-bottom:2px; }
  .map-head .addr{ font-size:13.5px; color:#5a5347; margin-bottom:14px; }

  .map-frame{
    width:100%; height:280px;
    border:2px solid var(--line);
    border-radius:16px;
    overflow:hidden;
    margin-bottom:16px;
  }
  .map-frame iframe{ width:100%; height:100%; border:0; }

  .directions-btn{
    display:flex; align-items:center; justify-content:center; gap:8px;
    width:100%;
    background:var(--coral);
    color:#fff;
    font-family:'Baloo 2', sans-serif;
    font-weight:700;
    font-size:16px;
    padding:14px;
    border:none;
    border-radius:14px;
    text-decoration:none;
    cursor:pointer;
    box-shadow:0 4px 0 #c2404c;
    margin-bottom:14px;
  }
  .directions-btn:active{ transform:translateY(2px); box-shadow:0 2px 0 #c2404c; }

  .place-detail{
    background:#fff;
    border:1px solid var(--line);
    border-radius:16px;
    padding:16px;
    margin-top:14px;
    font-size:13.5px;
    color:#5a5347;
    line-height:1.5;
  }

  /* ===== RATING / REVIEWS ===== */
  .rating-block{
    background:#fff;
    border:1px solid var(--line);
    border-radius:16px;
    padding:16px;
    margin-top:14px;
  }
  .rating-summary{
    display:flex;
    align-items:center;
    gap:12px;
    padding-bottom:14px;
    margin-bottom:14px;
    border-bottom:1px solid var(--line);
  }
  .rating-summary .avg-num{
    font-family:'Baloo 2', sans-serif;
    font-weight:800;
    font-size:34px;
    color:var(--ocean-dark);
    line-height:1;
  }
  .rating-summary .avg-side{ flex:1; }
  .rating-summary .count-txt{ font-size:12.5px; color:#8a8175; margin-top:4px; }

  .rate-label{
    font-family:'Baloo 2', sans-serif;
    font-weight:700;
    font-size:15px;
    color:var(--ocean-dark);
    margin-bottom:10px;
    text-align:center;
  }
  .stars{ display:inline-flex; gap:6px; justify-content:center; width:100%; }
  .stars button{
    background:none; border:none; font-size:30px; line-height:1;
    cursor:pointer; color:var(--star-off);
    transition:transform .1s ease, color .1s ease; padding:0;
  }
  .stars button.filled{ color:var(--star); }
  .stars button:hover{ transform:scale(1.15); }
  .rate-msg{ margin-top:8px; font-size:12.5px; color:#8a8175; text-align:center; }

  .mini-stars{ display:inline-flex; align-items:center; gap:2px; font-size:12px; color:var(--star); }
  .mini-stars .off{ color:var(--star-off); }
  .mini-stars .count{ font-size:11px; color:#8a8175; margin-left:2px; }

  .review-form{ margin-top:14px; }
  .review-form textarea{
    width:100%;
    border:2px solid var(--line);
    border-radius:12px;
    padding:10px 12px;
    font-family:'Inter', sans-serif;
    font-size:13.5px;
    resize:vertical;
    min-height:70px;
    margin-top:10px;
  }
  .review-form button{
    margin-top:10px;
    width:100%;
    background:var(--ocean);
    color:#fff;
    border:none;
    font-family:'Baloo 2', sans-serif;
    font-weight:700;
    font-size:14.5px;
    padding:12px;
    border-radius:12px;
    cursor:pointer;
    box-shadow:0 3px 0 var(--ocean-dark);
  }
  .review-form button:active{ transform:translateY(2px); box-shadow:0 1px 0 var(--ocean-dark); }
  .review-form .loginNudge{
    text-align:center; font-size:13px; color:#8a8175; padding:10px 0;
  }
  .review-form .loginNudge button{
    background:none; border:none; color:var(--coral); font-weight:700; cursor:pointer; text-decoration:underline;
  }

  .review-list{ margin-top:16px; display:flex; flex-direction:column; gap:12px; }
  .review-item{
    border:1px solid var(--line);
    border-radius:14px;
    padding:12px 14px;
  }
  .review-item .rhead{ display:flex; justify-content:space-between; align-items:center; gap:8px; }
  .review-item .rname{ font-weight:700; font-size:13.5px; color:var(--ocean-dark); }
  .review-item .rdate{ font-size:11px; color:#a89f8f; }
  .review-item .rstars{ margin:4px 0 6px; font-size:13px; color:var(--star); }
  .review-item .rtext{ font-size:13px; color:#5a5347; line-height:1.5; }
  .review-empty{ text-align:center; font-size:12.5px; color:#a89f8f; padding:10px 0; }

  /* ===== LOGIN MODAL ===== */
  .modalOverlay{
    position:fixed; inset:0; background:rgba(8,40,55,.55);
    display:flex; align-items:center; justify-content:center;
    z-index:50; padding:20px;
  }
  .modalBox{
    background:#fff; border-radius:20px; padding:24px;
    width:100%; max-width:360px;
  }
  .modalBox h2{ font-size:20px; color:var(--ocean-dark); margin-bottom:4px; }
  .modalBox .modalSub{ font-size:13px; color:#8a8175; margin-bottom:16px; }
  .modalBox input{
    width:100%;
    border:2px solid var(--line);
    border-radius:12px;
    padding:11px 13px;
    font-size:14px;
    margin-bottom:10px;
    font-family:'Inter', sans-serif;
  }

  /* Password field with show/hide toggle */
  .pwField{
    position:relative;
    margin-bottom:10px;
  }
  .pwField input{
    width:100%;
    border:2px solid var(--line);
    border-radius:12px;
    padding:11px 44px 11px 13px;
    font-size:14px;
    margin-bottom:0;
    font-family:'Inter', sans-serif;
  }
  .pwToggle{
    position:absolute;
    right:4px;
    top:50%;
    transform:translateY(-50%);
    background:none;
    border:none;
    font-size:18px;
    line-height:1;
    cursor:pointer;
    padding:8px 9px;
    color:#8a8175;
    border-radius:8px;
  }
  .pwToggle:hover{ background:var(--cream); }
  .pwToggle:focus-visible{ outline:2px solid var(--mango); outline-offset:1px; }

  .modalBox .primaryBtn{
    width:100%;
    background:var(--mango);
    color:var(--ocean-dark);
    border:none;
    font-family:'Baloo 2', sans-serif;
    font-weight:800;
    font-size:15px;
    padding:12px;
    border-radius:12px;
    cursor:pointer;
    box-shadow:0 3px 0 #c98a10;
    margin-top:4px;
  }
  .modalBox .primaryBtn:active{ transform:translateY(2px); box-shadow:0 1px 0 #c98a10; }
  .modalBox .switchRow{ text-align:center; margin-top:14px; font-size:12.5px; color:#8a8175; }
  .modalBox .switchRow button{ background:none; border:none; color:var(--coral); font-weight:700; cursor:pointer; }
  .modalBox .closeRow{ text-align:right; }
  .modalBox .closeRow button{ background:none; border:none; font-size:18px; cursor:pointer; color:#a89f8f; }
  .modalErr{ font-size:12.5px; color:var(--coral); margin-bottom:8px; min-height:16px; }

  /* ===== FULL-PAGE SIGN-IN (ENTRY) SCREEN ===== */
  .entryWrap{
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:28px 20px;
    background:
      linear-gradient(180deg, rgba(8,40,55,.55) 0%, rgba(8,56,73,.75) 60%, rgba(8,56,73,.92) 100%),
      url('https://picsum.photos/seed/mauban-hero-bay/900/1300') center/cover no-repeat;
  }
  .entryCard{
    background:#fff;
    border-radius:24px;
    padding:30px 26px;
    width:100%;
    max-width:380px;
    box-shadow:0 14px 34px rgba(0,0,0,.3);
    text-align:center;
  }
  .entryCard .entry-emoji{
    width:64px; height:64px;
    margin:0 auto 14px;
    border-radius:50%;
    background:linear-gradient(145deg, var(--mango), var(--coral));
    display:flex; align-items:center; justify-content:center;
    font-size:30px;
  }
  .entryCard h1{ font-size:24px; color:var(--ocean-dark); margin-bottom:6px; }
  .entryCard .entrySub{ font-size:13.5px; color:#8a8175; margin-bottom:20px; line-height:1.5; }
  .entryCard input{
    width:100%;
    border:2px solid var(--line);
    border-radius:12px;
    padding:12px 14px;
    font-size:14px;
    margin-bottom:10px;
    font-family:'Inter', sans-serif;
    text-align:left;
  }
  .entryCard .primaryBtn{
    width:100%;
    background:var(--mango);
    color:var(--ocean-dark);
    border:none;
    font-family:'Baloo 2', sans-serif;
    font-weight:800;
    font-size:15.5px;
    padding:13px;
    border-radius:12px;
    cursor:pointer;
    box-shadow:0 3px 0 #c98a10;
    margin-top:6px;
  }
  .entryCard .primaryBtn:active{ transform:translateY(2px); box-shadow:0 1px 0 #c98a10; }
  .entryCard .switchRow{ text-align:center; margin-top:16px; font-size:12.5px; color:#8a8175; }
  .entryCard .switchRow button{ background:none; border:none; color:var(--coral); font-weight:700; cursor:pointer; font-size:12.5px; }
  .entryErr{ font-size:12.5px; color:var(--coral); margin-bottom:8px; min-height:16px; }

  footer{ text-align:center; padding:26px 10px 40px; font-size:12px; color:#a89f8f; }
  .hidden{ display:none !important; }

  @media (prefers-reduced-motion: reduce){
    .cat-card, .place-card, .directions-btn, .hero-btn, .stars button{ transition:none; }
  }
</style>
</head>
<body>

<header>
  <button class="headerBtn backBtn" id="backBtn" aria-label="Go back">←</button>
  <div class="logo-badge">🧭</div>
  <div class="titles">
    <div class="brand">TuklasMauban</div>
    <div class="sub" id="headerSub">Mauban, Quezon — hanapin natin</div>
  </div>
  <button class="langBtn" id="langBtn" aria-label="Palitan ang wika / Switch language">🌐 <span id="langBtnLabel">EN</span></button>
  <button class="headerBtn" id="menuBtn" aria-label="Menu">☰</button>
</header>

<div class="menuDropdown hidden" id="menuDropdown">
  <button id="menuHome">🏠 <span data-i18n="menuHome">Home</span></button>
  <button id="menuCategories">🗂️ <span data-i18n="menuCategories">Mga Kategorya</span></button>
  <button id="menuAuth">👤 <span data-i18n="menuAuth">Mag-sign in</span></button>
</div>

<main>
 <button class="loginPill" id="loginPill">👤 <span data-i18n="loginPill">Mag-sign in</span></button>
  <!-- SCREEN -1: SIGN IN FIRST -->
  <section id="screen-entry">
    <div class="entryWrap">
      <div class="entryCard">
        <div class="entry-emoji">🧭</div>
        <h1 id="entryTitle">Mag-sign in muna</h1>
        <div class="entrySub" id="entrySub">Mag-sign in o gumawa ng account para simulan ang pagtuklas sa Mauban.</div>
        <div class="entryErr" id="entryErr"></div>
        <input type="text" id="entryName" placeholder="Pangalan (ipapakita sa review)" class="hidden">
        <input type="email" id="entryEmail" placeholder="Email">
        <div class="pwField">
          <input type="password" id="entryPass" placeholder="Password">
          <button type="button" class="pwToggle" id="entryPassToggle" aria-label="Ipakita ang password" data-shown="false">👁️</button>
        </div>
        <button class="primaryBtn" id="entrySubmit">Sign In</button>
        <div class="switchRow">
          <span id="entrySwitchTxt">Wala ka pang account?</span>
          <button id="entrySwitchBtn">Mag-sign up</button>
        </div>
      </div>
    </div>
  </section>

  <!-- SCREEN 0: HERO -->
  <section id="screen-hero" class="hidden">
    <div class="hero">
      <div class="hero-content">
        <div class="hero-emoji">🧭</div>
        <h1 id="heroTitlePre">Mabuhay, <span>Mauban!</span></h1>
        <p id="heroPara">Ang Mauban ay isang mayamang bayan sa Quezon province, hangganan ng Lamon Bay,
           kilala sa magagandang resort, talon, at malinis na kalikasan. Tuklasin natin
           ang mga sikat at itinatagong lugar dito — mula sa mga resort hanggang sa mga
           lokal na kainan at negosyo sa paligid mo.</p>
        <button class="hero-btn" id="exploreBtn">🗺️ <span id="exploreBtnLabel">Explore Destinations</span></button>
      </div>
    </div>
  </section>

  <!-- SCREEN 1: CATEGORIES -->
  <section id="screen-categories" class="hidden padded">
    <div class="intro">
      <h2 id="catIntroTitle">Ikaw ba'y Pasaan?</h2>
      <p id="catIntroPara">Pumili ng kategorya para makita ang mga lugar sa paligid mo.</p>
    </div>
    <div class="cat-grid" id="catGrid"></div>
  </section>

  <!-- SCREEN 2: LISTINGS -->
  <section id="screen-listings" class="hidden padded">
    <div class="list-head">
      <div class="eyebrow" id="listEyebrow">Kategorya</div>
      <h2 id="listTitle">Mga Resort</h2>
    </div>
    <div id="listContainer"></div>
  </section>

  <!-- SCREEN 3: MAP / DETAIL -->
  <section id="screen-map" class="hidden padded">
    <div class="map-head">
      <h2 id="mapTitle">Place name</h2>
      <div class="addr" id="mapAddr">Address here</div>
    </div>
    <div class="map-frame">
      <iframe id="mapIframe" src="" loading="lazy" allowfullscreen referrerpolicy="no-referrer-when-downgrade"></iframe>
    </div>
    <a class="directions-btn" id="directionsLink" href="#" target="_blank" rel="noopener">
      📍 <span id="directionsLabel">I-google Maps ang Direksyon</span>
    </a>
    <div class="place-detail" id="placeDetail"></div>

    <!-- Ratings & Reviews -->
    <div class="rating-block">
      <div class="rating-summary">
        <div class="avg-num" id="avgNum">0.0</div>
        <div class="avg-side">
          <div class="mini-stars" id="avgStars"></div>
          <div class="count-txt" id="countTxt">Wala pang review</div>
        </div>
      </div>

      <div class="rate-label" id="rateLabel">Paano mo ito i-rarate?</div>
      <div class="stars" id="ratingStars"></div>
      <div class="rate-msg" id="ratingMsg">I-tap ang bituin para mag-rate.</div>

      <div class="review-form" id="reviewForm">
        <textarea id="reviewText" placeholder="Isulat ang iyong karanasan dito... (optional)"></textarea>
        <button id="submitReviewBtn">I-post ang Review</button>
      </div>

      <div class="review-list" id="reviewList"></div>
    </div>
  </section>

</main>


<!-- LOGIN / SIGNUP MODAL -->
<div class="modalOverlay hidden" id="authModal">
  <div class="modalBox">
    <div class="closeRow"><button id="authClose">✕</button></div>
    <h2 id="authTitle">Mag-sign in</h2>
    <div class="modalSub" id="authSub">Kailangan mong mag-sign in para maka-rate at makapag-comment.</div>
    <div class="modalErr" id="authErr"></div>
    <input type="text" id="authName" placeholder="Pangalan (ipapakita sa review)" class="hidden">
    <input type="email" id="authEmail" placeholder="Email">
    <div class="pwField">
      <input type="password" id="authPass" placeholder="Password">
      <button type="button" class="pwToggle" id="authPassToggle" aria-label="Ipakita ang password" data-shown="false">👁️</button>
    </div>
    <button class="primaryBtn" id="authSubmit">Sign In</button>
    <div class="switchRow">
      <span id="authSwitchTxt">Wala ka pang account?</span>
      <button id="authSwitchBtn">Mag-sign up</button>
    </div>
  </div>
</div>

<!-- Firebase (free backend for shared sign-in + ratings/comments) -->
<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
import {
  getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword,
  signOut, onAuthStateChanged, updateProfile
} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
import {
  getFirestore, collection, addDoc, query, where, onSnapshot,
  serverTimestamp, orderBy
} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

/* =========================================================
   1) FIREBASE SETUP — REQUIRED BEFORE THIS WORKS
   ---------------------------------------------------------
   Go to https://console.firebase.google.com → Create project
   (free) → Build > Authentication > Sign-in method > enable
   "Email/Password" → Build > Firestore Database > Create
   database (start in test mode is fine to try it out) →
   Project settings > General > "Your apps" > Web app (</>) →
   copy the config object it gives you and paste it below.
   ========================================================= */
const firebaseConfig = {
  apiKey: "AIzaSyDIhYE89-67cpH_SeU9wP_rvbRPH3Ossl8",
  authDomain: "tuklasmauban-bcn.firebaseapp.com",
  projectId: "tuklasmauban-bcn",
  storageBucket:  "tuklasmauban-bcn.firebasestorage.app",
  messagingSenderId: "173147556187",
  appId: "1:173147556187:web:66a68f5991ff4fa334b27e",
  measurementId: "G-C79P46KYNL"
};

let app, auth, db, firebaseReady = false;
try{
  app = initializeApp(firebaseConfig);
  auth = getAuth(app);
  db = getFirestore(app);
  firebaseReady = true;
}catch(e){
  console.warn("Firebase not configured yet:", e);
}

/* ===========================================================
   DATA — replace with your real businesses.
   =========================================================== */
const CATEGORIES = [
  { id:'cafe', name:{tl:'Mga Cafe', en:'Cafes'}, emoji:'☕', img:'https://scontent.fmnl12-1.fna.fbcdn.net/v/t39.30808-6/911226435_1696849638670892_406206813941109662_n.jpg?stp=dst-jpg_tt6&cstp=mx1484x1060&ctp=s1484x1060&_nc_cat=111&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=833d8c&_nc_eui2=AeGSXOW4sKTJFJjjnCwmGNvSaRzzLlN63UJpHPMuU3rdQjj5ia9BFDvZOyDoNcxYekZLAWEtP9pBUuqzpIk5wiks&_nc_ohc=ydbWhfZPT2gQ7kNvwG2K6mP&_nc_oc=AdrdvC_TpjdC38MfoSGBUlPcy6E21F6f8QGoK8u2RKG2xaTk9AA3j8V2XsG94yRVheU&_nc_zt=23&_nc_ht=scontent.fmnl12-1.fna&_nc_gid=7rnvx6gSVX6WQHYtq9FYQw&_nc_ss=7b2a8&oh=00_AQQ12fm-zJpWP8UP8bAByOlepZPUOelEgWVxt36wiKMVAg&oe=6AFF82AF' },
  { id:'care', name:{tl:'Mga Serbisyo sa Buhok at Beauty Care', en:'Haircuts and Beauty Care'}, emoji:'💇‍♀️', img:'https://scontent.fmnl12-1.fna.fbcdn.net/v/t39.30808-6/907711474_1696849868670869_6065682410409733229_n.jpg?stp=dst-jpg_tt6&cstp=mx1484x1060&ctp=s1484x1060&_nc_cat=101&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=833d8c&_nc_eui2=AeE2TZYb3JoiiTaaJv52RGO_lkoLLPMNu8qWSgss8w27yls89qV_20B4735JOiYUDMDjL7qnJEl4_E0Rep0E3XHV&_nc_ohc=JkKxxfCvleMQ7kNvwHyUEyz&_nc_oc=AdpjbJBIOvCRtiMDZ2kkgSPUfhTSOr_HRYFmKqFcAwCnqSpNwvS46ewCpyxS_OfNcUs&_nc_zt=23&_nc_ht=scontent.fmnl12-1.fna&_nc_gid=-UmI5tN2pE3N5ryoRwIz3Q&_nc_ss=7b2a8&oh=00_AQTWTK7g0FJcUwGw9BEVxe53xTV9A3XbwcBbpE6Oxq-tPA&oe=6AFF8933' },
  { id:'in', name:{tl:'Mga Inn', en:'Inns'}, emoji:'🏨', img:'https://scontent.fmnl12-1.fna.fbcdn.net/v/t39.30808-6/907385359_1696850148670841_8608359844011324028_n.jpg?stp=dst-jpg_tt6&cstp=mx1484x1060&ctp=s1484x1060&_nc_cat=109&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=833d8c&_nc_eui2=AeFaXl0R8ewMKdea7eBy9SHmYu2LLENZvuFi7YssQ1m-4RLr4dDwkA0o5wRL9M3UNZZeS_t3LRqhG2sK74ThO7dI&_nc_ohc=AngFqOocYY8Q7kNvwEnJWDt&_nc_oc=AdpMovuXCVrLw3-Qi8NRLnLnuCCIe8m_fNYRopTW7R-e8ZOdXLRkjAt0_ylbhHZ3DBk&_nc_zt=23&_nc_ht=scontent.fmnl12-1.fna&_nc_gid=DiKpAXypJYyyLu-EJ13BWQ&_nc_ss=7b2a8&oh=00_AQTj1BI6jVNw0w7Ig1WKPVxijsogCN5M_iNjoxPViYzDAA&oe=6AFF9D69' },
  { id:'local', name:{tl:'Mga Local Attraction', en:'Local Attractions'}, emoji:'🏛️ ', img:'https://scontent.fmnl12-1.fna.fbcdn.net/v/t39.30808-6/906553760_1696850338670822_1959001075941137126_n.jpg?stp=dst-jpg_tt6&cstp=mx1484x1060&ctp=s1484x1060&_nc_cat=104&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=833d8c&_nc_eui2=AeFq0wgUnfjXnleYoEegssdTnNC0NncXb3qc0LQ2dxdvevpXOKel5zvHUOsf1wSyCSa-dgXfgmdDx1VV-SE5PVBJ&_nc_ohc=dO6r8uoTYPYQ7kNvwGsZa_O&_nc_oc=AdqWexhzmXanVl83pj2BC33vhppLawaEtoFQTly35eLEGkwOJce1BTefkKAMRHQEvBo&_nc_zt=23&_nc_ht=scontent.fmnl12-1.fna&_nc_gid=3NaP918Cr7Wp5EKPMA0fCA&_nc_ss=7b2a8&oh=00_AQTh42lwswFykj5IJYiN7R7s9G6agZrGX2BQpnWocmUH-Q&oe=6AFF9D82' },
  { id:'market', name:{tl:'Mga Food Market', en:'Food Markets'}, emoji:'🥭', img:'https://scontent.fmnl12-1.fna.fbcdn.net/v/t39.30808-6/910274674_1696850518670804_5605269309496074815_n.jpg?stp=dst-jpg_tt6&cstp=mx1484x1060&ctp=s1484x1060&_nc_cat=100&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=833d8c&_nc_eui2=AeHP6pGYOYKT5Kh1MFKKMsxyZDBVv9x8uytkMFW_3Hy7K3q2Qvj2m3tEQBLuKdY4uOSn8qGqeVklJ16CF3sG_aFh&_nc_ohc=fFKz7MPudmIQ7kNvwGxuACa&_nc_oc=Adqat80WhYX7ECkHHI5EmnPEQnJP280YyusgLWy0r1qsrADrH1Nhg-4XWMaBF8mvkQo&_nc_zt=23&_nc_ht=scontent.fmnl12-1.fna&_nc_gid=SnvuZU6uDEzCu0Ag8gZYGg&_nc_ss=7b2a8&oh=00_AQR7R_HRpv1IQLrQxVIU05Kch1nqlxDoa10Nk2wajgYmJw&oe=6AFF9948' },
  { id:'resort', name:{tl:'Water Attractions', en:'Water Attractions'}, emoji:'🏖️', img:'https://scontent.fmnl12-1.fna.fbcdn.net/v/t39.30808-6/912426369_1696850672004122_1568277461874004848_n.jpg?stp=dst-jpg_tt6&cstp=mx700x500&ctp=s700x500&_nc_cat=102&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=833d8c&_nc_eui2=AeFCk25EoUqN05b3hYJoOuMsYSa1y8XHY4phJrXLxcdjikr8E-pjsNVlyPoreac9SglT0CU0Cj9YGEGvmn5klbtj&_nc_ohc=6Yfs_zWIYR4Q7kNvwHP7zla&_nc_oc=AdpMOmaedypvtNH7YjAyfv7lnXXP3PczK--6V4_Sl0QsnU2sJljR2t6FhOeBdL2tkSA&_nc_zt=23&_nc_ht=scontent.fmnl12-1.fna&_nc_gid=9IyzRyTckrlgFuRk4-DAFQ&_nc_ss=7b2a8&oh=00_AQT6QemuyLcXJ5d7L-6Rb6X2GUdbYliVJiYkXqMmP2Nmdw&oe=6AFF8211' },
];

const PLACES = [
{ id:1, cat:'cafe', name:"Althea's Cafe ", addr:'Rizal st., brgy. daungan Mauban Quezon', tags:['Cafe','Burger','Pasta','Pastries'], lat:14.2698108, lng:121.8326282, desc:'a popular local dining spot in Mauban, Quezon, offering unlimited chicken wings ideal for solo diners and groups.' },
{ id:2, cat:'cafe', name:'BigBrew', addr:'Horacio Dela Costa St, Mauban, Quezon', tags:['Snacks','Drinks'], lat:14.1904758, lng:121.7331002, desc:'A budget-friendly beverage shop. It serves affordable milk tea, coffee, and fruit teas, along with light snacks like fries and pizza.' },
{ id:3, cat:'cafe', name:'Cafe Puhon', addr:'Mauban Compound, Sampaloc Mauban Rd, Brgy. Polo, Mauban, Quezon', tags:['Coffee','Cafe'], lat:14.1795499, lng:121.7156062, desc:'Serves and highlights great coffee and a selection of teas' },
{ id:4, cat:'cafe', name:'CNJC TEA', addr:'Quezon Ave, Mauban, Quezon', tags:['cafe'], lat:14.188274, lng:121.7299461, desc:'A local beverage and snack stall.' },
{ id:5, cat:'cafe', name:"Coffe SPot", addr:'Sitio Pilaway Brgy Polo, Mauban, Quezon', tags:['Local coffee'], lat:14.176903, lng:121.7255783, desc:'A cozy resort-style cafe known for its chill vibes and relaxing atmosphere.' },
{ id:6, cat:'cafe', name:'HorHe Coffee Dine ', addr:'HorHe Coffee Dine, Mauban, Quezon ', tags:['Coffee, Comfort Food & Relaxing Outdoor-style Ambiance'], lat:14.179959, lng:121.7127892, desc:'A nature-nested coffee shop and casual diner located in Brgy. Polo Kanan (near Bypass Road), Mauban, Quezon, offering coffee, comfort food, and a relaxing outdoor-style ambiance.' },
{ id:7, cat:'cafe', name:'Yo-Yo!', addr:'Quezon Ave, Mauban, Quezon', tags:['Snacks','Drinks','Desserts'], lat:14.1901326, lng:121.7307054, desc:'Specializes in affordable, sweet, and creamy soft-serve ice cream and frozen yogurt treats.' },
{ id:8, cat:'care', name:'Brow Blvd. By R&L', addr:'Plaridel st. Mauban, Quezon', tags:['Beauty','Hair Care'], lat:14.2698108, lng:121.8326282, desc:"A local beauty and hair care salon in Mauban, Quezon, offering hair treatments, nail services, and cosmetic enhancements." },
{ id:9, cat:'care', name:'France Salon and Spa', addr:'Lual barrio Mauban, Quezon', tags:['Beauty','Spa'], lat:14.2698108, lng:121.8326282, desc:"An air-conditioned beauty and grooming hub in Mauban, Quezon, offering affordable hair and makeover services like rebonding, hair treatments, and hair color." },
{ id:10, cat:'care', name:'Instaglow beauty by Glen', addr:'Mabini st. Mauban, Quezon', tags:['Beauty','Hair Care','Nail Service'], lat:14.2698108, lng:121.8326282, desc:"A local beauty and hair care salon in Mauban, Quezon, offering hair treatments, nail services, and cosmetic enhancement." },
{ id:11, cat:'care', name:'Lumbao Haircut', addr:'Brgy. San Lorenzo Aluhing Malaki Mauban, Quezon', tags:['Haircut'], lat:14.2698108, lng:121.8326282, desc:'A popular local barbershop in Mauban, Quezon.' },
{ id:12, cat:'care', name:'Maine Barbershop ', addr:'Vicenta St, Mauban, Quezon', tags:['Hair Grooming'], lat:14.1869745, lng:121.7307784, desc:'It provides a fully air-conditioned, cozy, and relaxing environment for hair grooming.' },
{ id:13, cat:'care', name:'Marj Salon', addr:'Quezon ave. Mauban, Quezon', tags:['Beauty'], lat:14.2698108, lng:121.8326282, desc:"A local hair and beauty care provider specializing in trendy, personalized styling and maintenance treatments." },
{ id:14, cat:'care', name:"Micaella's Haven - Aesthetic, Skin and Wellness spa", addr:'Sitio Bulwagin Mauban, Quezon ', tags:['Nail Treatments'], lat:14.2166239, lng:121.7502719, desc:"It offers affordable yet high-end facial, skin, and wellness treatments designed for both men and women in a cozy atmosphere." },
{ id:15, cat:'care', name:"R's Beauty Salon  ", addr:'Bgy, Old Kingdom Hall Rd, Polo, Mauban, Quezon', tags:['Hair Grooming','Hair Treatments'], lat:14.1921744, lng:121.731367, desc:"A women-owned local beauty and hair care spot located at 66 Jocson Street, Barangay Mabato, Mauban, Quezon." },
{ id:16, cat:'care', name:'Ruben Barber Shop ', addr:'Corner Jocson street and H. Dela Costa street, Jocson St, Mauban, Quezon', tags:['haircut'], lat:14.2698108, lng:121.8326282, desc:'A classic, community-focused grooming spot known for precision cuts, tailored styling, and attention to detail.' },
{ id:17, cat:'care', name:'Trendy Nails', addr:'Velarde Extension st. Mauban, Quezon', tags:['Nail Service'], lat:14.2698108, lng:121.8326282, desc:"A popular local nail care service located in Mauban, Quezon, offering affordable and high-retention treatments like soft gel extensions, gel polish, and custom nail art." },
{ id:18, cat:'care', name:'Yeye beauty service MANIPED ', addr:'Bgy, Old Kingdom Hall Rd, Polo, Mauban, Quezon', tags:['Hair Grooming','Hair Treatments', 'Manicure','Pedicure'], lat:14.1800115, lng:121.7256331, desc:"Service combines a manicure and pedicure to clean, trim, and groom your fingernails and toenails." },
{ id:19, cat:'in', name:'BenCo Building', addr:'Quezon Ave,Mauban, Quezon', tags:['commercial hub','Event Space '], lat:14.1894893, lng:121.7302009, desc:"It serves as a commercial hub in the town, hosting prominent tenants like MR. DIY, BDO Network Bank, Robinsons Easymart, and the event space Conchita's Events Place on the top floor." },
{ id:20, cat:'in', name:'Erika apartelle', addr:'Erika apartelle, Gen. Flores street or Gomez street, Brgy lual Mauban, Quezon ', tags:['Accomodation & loft-style units ideal for families and groups'], lat:14.1910475, lng:121.7306933, desc:'A cozy, modern accommodation located on General Flores Street, Barangay Lual Poblacion, Mauban, Quezon. It offers loft-style units ideal for families and groups, featuring comfortable amenities like air conditioning, free Wi-Fi, and Smart TVs with Netflix.' },
{ id:21, cat:'in', name:'Neil Frank Hotel', addr:'Neil Frank Hotel, Enverga street, Brgy Bagong Bayan Mauban, Quezon ', tags:['Accomodation'], lat:14.1856689, lng:121.7307312, desc:'A cozy, home-style lodging located on Enverga Street in Barangay Bagong Bayan, Mauban, Quezon. It features air-conditioned rooms, an on-site local souvenir shop, and warm Maubanin hospitality.' },
{ id:22, cat:'local', name:'Gat Uban Park', addr:'Enverga Boulevard, Mauban, Quezon', tags:['Hangout Spot'], lat:14.1893783, lng:121.7330779, desc:"Features a bronze statue of the town's legendary Dumagat chieftain and local hero. It is a popular, breezy spot for locals and tourists to relax, enjoy the sea breeze, and watch the sunset." },
{ id:23, cat:'local', name:'Mauban Port', addr:'Camposano st., Brgy. Daungan Mauban, Quezon ', tags:['Hangout Spot'], lat:14.1897706, lng:121.7364576, desc:"Serves as the primary gateway for cargo and the main jump-off point for tourists heading to nearby destinations like Cagbalete Island. The port features a well-organized tourism center where mandatory visitor registration and fee payments are processed." },
{ id:24, cat:'local', name:'Mauban Seawall', addr:'Enverga Blvd Mauban, Quezon ', tags:['Hangout Spot'], lat:14.1910302, lng:121.7335524, desc:"A historic esplanade and recreational hub built in 1935. Located in Barangay Sadsaran, it features a scenic oceanfront promenade." },
{ id:25, cat:'local', name:'Rizal Hill Park ', addr:'Rizal Hill Park, Mauban, Quezon', tags:['Park','Recreation'], lat:14.1894631, lng:121.7310823, desc:'A scenic park offering recreational activities and a peaceful environment for visitors in Mauban, Quezon.' },
{ id:26, cat:'market', name:"Aba'y San Duh Kih Paresan", addr:'Zuleta Street, Evangelisya St, Mauban, Quezon', tags:['Foods'], lat:14.2698108, lng:121.8326282, desc:"Local roadside food joint in Mauban, Quezon's." },
{ id:27, cat:'market', name:'Bahay ni Lola restaurant', addr:'Bonifacio street, Brgy Lual Mauban, Quezon ', tags:['Homemade foods'], lat:14.1913913, lng:121.7270315, desc:"A cozy, local dining spot located on Bonifacio Street, known for serving comforting Filipino favorites like halo-halo, traditional dishes, and casual everyday meals in a relaxed, family-friendly hometown setting." },
{ id:28, cat:'market', name:'Crem bar & Grill ', addr:'Crem bar & Grill, Del Costa street, Daungan Mauban, Quezon', tags:['Numerous Foods, Snacks, Desserts & Drinks'], lat:14.1911954, lng:121.7332704, desc:'A family-friendly restaurant located in Del Costa Street, Barangay Daungan, Mauban, Quezon, offering budget-friendly grilled specialties, air-conditioned comfort, and an inviting dining atmosphere.' },
{ id:29, cat:'market', name:"D & D's burgerhub ", addr:"D & D's burgerhub, Mauban, Quezon", tags:['Burger','Food'], lat:14.1799135, lng:121.7132284, desc:"A local food hub serving affordable and delicious burgers and other snacks for residents and visitors of Mauban, Quezon." },
{ id:30, cat:'market', name:'Ezkinita Restobar ', addr:'Gomez St, Mauban, Quezon', tags:['Foods','Alcohol','Non-alcohol Drinks'], lat:14.1897501, lng:121.7327139, desc:"A casual local bar and dining spot located on Gomez Street (5PQM+W34) in Mauban, Quezon. It offers a relaxed neighborhood atmosphere popular for small plates, drinks, and group hangouts." },
{ id:31, cat:'market', name:'Flavors on Fleek-Unli Chicken Wings ', addr:'Enverga St, Mauban, Quezon', tags:['Chicken','Foods'], lat:14.2698108, lng:121.8326282, desc:"a popular local dining spot in Mauban, Quezon, offering unlimited chicken wings ideal for solo diners and groups." },
{ id:32, cat:'market', name:'GjEmC Restaurant', addr:'Llamas 1 Street, Brgy. Sadsaran Mauban Quezon', tags:['Drinks','Meals'], lat:14.1853486, lng:121.7317317, desc:"Casual family dining spot known for affordable small plates, quick bites, and comfort food." },
{ id:33, cat:'market', name:'Goldilocks', addr:'Rizal Street, Barangay Rizalina, Mauban, Quezon', tags:['pastries'], lat:14.1889973, lng:121.7314062, desc:"bringing the popular nationwide bakeshop chain's signature Filipino celebration cakes, pastries, and rolls closer to the local community." },
{ id:34, cat:'market', name:'Haws of Lomi by Greyshan Food', addr:'Signal, Mauban, Quezon', tags:['Lomi','Drinks','Meals'], lat:14.1820863, lng:121.7282932, desc:"Serves Batangas lomi, silog meals, and bacon-wrapped enoki. It is located on Signal Street in Barangay Bagong Bayan." },
{ id:35, cat:'market', name:'Hello Halo', addr:'Sitio Ilaya Brgy. Polo, Mauban, Quezon', tags:['Food', 'Dessert'], lat:14.1797248, lng:121.7133544, desc:'A charming, breezy palayan (native-style stand) known for its signature hearty meals and creamy, overload shaved-iced desserts. Operating daily from 9:00 AM–8:00 PM.' },
{ id:36, cat:'market', name:'Jac Bear Food House', addr:'R.Pansacola St. Mauban, Quezon', tags:['Foods',' Rice Meals'], lat:14.2698108, lng:121.8326282, desc:"Offering dine-in takeout, and small plates for brunch, lunch, and dinner." },
{ id:37, cat:'market', name:'JAMAE Unlimited Samgyupsal ', addr:'JAMAE unlimited samgyupsal, Macaro st., Peñalosa extn., Brgy. Bagong bayan, Mauban, Quezon', tags:['Samgyupsal'], lat:14.1871891, lng:121.7309024, desc:'A popular local dining spot offering unlimited Korean pork and beef BBQ slices paired with various traditional side dishes. Located at Macario St., Peñalosa Extn., Brgy. Bagong Bayan, Mauban, Quezon.' },
{ id:38, cat:'market', name:'Jess Burger', addr:'Midtown Plaza, Gardiner St, Mauban, Quezon', tags:['Burgers'], lat:14.1902955, lng:121.7325279, desc:"A small local food spot in Mauban, Quezon that serves affordable meals like beef shawarma rice. It offers dine-in, takeout, and delivery." },
{ id:39, cat:'market', name:'Jollibee', addr:'Barangay Polo, Mauban, Quezon', tags:['Fast Food', 'Desserts'], lat:14.1782379, lng:121.7193119, desc:"Mauban's very first Jollibee branch — the go-to spot for Chickenjoy, burgers, and the Filipino favorites the whole family loves. A welcome addition for locals and travelers craving a quick, familiar meal while exploring the town." },
{ id:40, cat:'market', name:"Julie's Bakeshop", addr:'Mabini Street cor. H. Dela Costa Street, Mauban Quezon', tags:['pastries'], lat:14.1918711, lng:121.7338006, desc:"Aims to be the top neighborhood bakery. It offers affordable, freshly baked breads, pastries, and custom celebration cakes to serve the local community." },
{ id:41, cat:'market', name:'Kambingan ', addr:' Cagsiay I, Mauban, Quezon', tags:['Foods'], lat:14.2366366, lng:121.7567858, desc:"A casual cliffside dining spot known for its scenic views of the sea and Cagbalete Island alongside local comfort food." },
{ id:42, cat:'market', name:'Merkado Mauban food hall', addr:'11 Quezon Street, Brgy. Rizaliana, Mauban, Quezon', tags:['pinoy dishes'], lat:14.1894046, lng:121.7301669, desc:" A casual, indoor food hall located on the 3rd floor of the BenCo Building." },
{ id:43, cat:'market', name:'Northern Bistro', addr:'St Bonaventure St, Mabato (Pob.), Mauban, Quezon', tags:['Foods','Drinks'], lat:14.1911626, lng:121.7318321, desc:"A popular local dining spot in Mauban, Quezon, known for comforting comfort food, pizza, and Filipino favorites like chicharon bulaklak and pansit." },
{ id:44, cat:'market', name:"Renato's Kitchen", addr:'Gatuban St Brgy Daungan Mauban, Quezon', tags:['Foods','Drinks'], lat:14.1896091, lng:121.7305211, desc:"A casual, affordable Filipino restaurant located at Gatuban Street, Barangay Daungan, Mauban, Quezon, known for serving comforting home-style favorites like tapa and kare-kare." },
{ id:45, cat:'market', name:'Sambuwig Restaurant & Event Place ', addr:'Sambuwig Restaurant & Event Place, Mauban, Quezon', tags:['Restaurant','Events'], lat:14.2069267, lng:121.747341, desc:"A restaurant and event venue offering Filipino dishes and a comfortable place for dining and gatherings." },
{ id:46, cat:'market', name:'Shawarma Shack ', addr:'General Malvar Street, Brgy. Daungan, Mauban, Quezon', tags:['Shawarma',' Rice Meals'], lat:14.2698108, lng:121.8326282, desc:"A food spot offering beef and chicken wraps, rice meals, and signature buy-one-get-one promotions." },
{ id:47, cat:'market', name:'Siwul cafe and restaurant  ', addr:'Siwul cafe and restaurant, Enverga blvd., Mauban, Quezon', tags:['Numerous Foods, Snacks, Desserts & Drinks'], lat:14.1869767, lng:121.7325349, desc:'A popular dining spot located along the Seawall (Enverga Blvd, Barangay Sadsaran) in Mauban, Quezon, known for its scenic seaside views and good coffee and comfort food.' },
{ id:48, cat:'resort', name:'Aguho Playa', addr:'Cagbalete 1, Mauban, Quezon', tags:['Beach','Relaxation'], lat:14.257527, lng:121.8291729, desc:'A budget-friendly beachfront retreat located in Cagbalete Island, the property serves as a perfect escape for travelers and backpackers wanting to unplug from city life.' },
{ id:49, cat:'resort', name:'Alitap Falls', addr:'Brgy ALitap, Mauban, Quezon', tags:['Waterfall'], lat:14.1247298, lng:121.7476844, desc:'A hidden forest gem featuring a pristine cascade of crisp, cold water springing over rocky terrain.' },
{ id:50, cat:'resort', name:'Balai Pilaway ', addr:'Balai Pilaway, Mauban, Quezon', tags:['Resort','Beach'], lat:14.1732606, lng:121.7253328, desc:"A relaxing beach destination in Mauban offering a peaceful place for swimming, family gatherings, and leisure activities." },
{ id:51, cat:'resort', name:'Bisibis Falls', addr:'Brgy. Cagsiay III, Mauban, Quezon', tags:['Waterfall '], lat:14.3291361, lng:121.7237654, desc:'A unique, moderately wide cascade that empties directly into the Pacific Ocean against a backdrop of earth-tone rocks and thick vegetation.' },
{ id:52, cat:'resort', name:'Doña Choleng Resort', addr:'Dona Choleng Island Resort, Mauban, Quezon ', tags:['Beach'], lat:14.253596, lng:121.8228563, desc:'Doña Choleng Camping Resort is a beachfront destination located on the beautiful shores of Cagbalete Island in Mauban, Quezon. Known for its white sand beaches, clear waters, and peaceful island atmosphere, the resort offers comfortable accommodations ranging from tents and nipa huts to air-conditioned rooms. Visitors can enjoy swimming, camping, island hopping, snorkeling, and breathtaking sunrise and sunset views, making it an ideal getaway for families, friends, and nature lovers seeking relaxation and adventure.' },
{ id:53, cat:'resort', name:'Ikosan Hotel & Event Place ', addr:'Ikosan Hotel & Event Place, Mauban, Quezon', tags:['Hotel','Events'], lat:14.176485, lng:121.7248687, desc:"A hotel and event venue providing accommodation and a place for celebrations, meetings, and special occasions in Mauban." },
{ id:54, cat:'resort', name:'La Pavielle Resort & Event Place', addr:'Sitio Ilaya Brgy. Polo, Mauban, Quezon', tags:['Swimming','Cottages'], lat:14.1797992, lng:121.710736, desc:'A priemeir function and recreation venue.' },
{ id:55, cat:'resort', name:'Liwayway Sono Benedetto Resort', addr:'Sitio MapuputiBrgy. Liwayway, Mauban, Quezon', tags:['Swimming','Cottages'], lat:14.1099026, lng:121.6852639, desc:'Cottages fronting the bay, open daily 7AM–7PM. Good for family day outings.' },
{ id:56, cat:'resort', name:'Marlorica Resort', addr:'Marlorica resort, Sito bundok, Santol Mauban, Quezon  ', tags:['Swimming & Relaxation Area'], lat:14.1784604, lng:121.7063571, desc:'A Thai-inspired tropical escape located in Sitio Bundok, Santol, Mauban, Quezon. It features clear swimming pools, water slides, and lush green rice paddy views. The family-friendly venue offers quiet countryside vibes' },
{ id:57, cat:'resort', name:'MVT. Sto. Niño Beach Resort ', addr:'MVT. Sto. Niño Beach Resort, Mauban, Quezon', tags:['Beach','Resort'], lat:14.2698108, lng:121.8326282, desc:"A beach resort offering a relaxing seaside experience with facilities for swimming and family outings." },
{ id:58, cat:'resort', name:'Pansacola Beach Resort ', addr:'Pansacola Beach Resort, Mauban, Quezon', tags:['Beach','Swimming'], lat:14.2497817, lng:121.8191323, desc:"A beach resort in Mauban known for its relaxing environment, cottages, and activities suitable for family and friends." },
{ id:59, cat:'resort', name:'Public bath', addr:'Mabini St. Mauban, Quezon ', tags:['Sanctuary',' Bath house'], lat:14.1923315, lng:121.7324695, desc:'a historic, Spanish-era landmark built in 1725 by the indigenous Dumagat tribe. Constructed using limestone and seashells' },
{ id:60, cat:'resort', name:'Sampitan Beach Resort', addr:'Cagsiay II Mauban, Quezon', tags:['Swimming','Cottages'], lat:14.2430982, lng:121.7583767, desc:'A popular, budget-friendly coastal gateway. it features a tranquil coasline perfect for swimming, tent camping, and family outings.' },
{ id:61, cat:'resort', name:'Villa Cleofas Resort ', addr:'Villa Cleofas Resort, Mauban, Quezon', tags:['Resort','Swimming'], lat:14.2609598, lng:121.831996, desc:"A beach resort destination providing swimming areas, cottages, and recreational activities for guests." },
{ id:62, cat:'resort', name:'Villa Noe Beach ', addr:'Villa Noe Beach, Cagsiay I, Mauban, Quezon', tags:['Beach','Resort'], lat:14.2554804, lng:121.827631, desc:"A coastal getaway offering beach views, relaxation, and a peaceful atmosphere for visitors in Mauban, Quezon." }
];
/* ===========================================================
   2) I18N — TAGALOG / ENGLISH TRANSLATION DICTIONARY
   ---------------------------------------------------------
   Idagdag ang bagong key-value pairs dito kung magdadagdag
   ka ng bagong text sa UI. Tawagin ang t('key') sa JS, o
   gamitin ang data-i18n="key" attribute sa static HTML text.
   =========================================================== */
const I18N = {
  tl: {
    headerSubEntry: 'Mag-sign in muna',
    headerSubHero: 'Mauban, Quezon — hanapin natin',
    headerSubCategories: 'Pumili ng kategorya',
    headerSubListings: 'Mga resulta',
    headerSubMap: 'Detalye ng lugar',
    menuHome: 'Home',
    menuCategories: 'Mga Kategorya',
    menuAuth: 'Mag-sign in',
    menuAuthOut: 'Sign out',
    loginPill: 'Mag-sign in',
    loginPillGreeting: '👋',
    entryTitleSignin: 'Mag-sign in muna',
    entryTitleSignup: 'Gumawa ng account',
    entrySubSignin: 'Mag-sign in o gumawa ng account para simulan ang pagtuklas sa Mauban.',
    entrySubSignup: 'Ilagay ang iyong pangalan, email, at password para makapag-sign up.',
    entryNamePh: 'Pangalan (ipapakita sa review)',
    entryEmailPh: 'Email',
    entryPassPh: 'Password',
    entrySubmitSignin: 'Sign In',
    entrySubmitSignup: 'Sign Up',
    entrySwitchTxtSignin: 'Wala ka pang account?',
    entrySwitchTxtSignup: 'May account ka na?',
    entrySwitchBtnSignin: 'Mag-sign up',
    entrySwitchBtnSignup: 'Mag-sign in',
    heroTitle: 'Mabuhay, ',
    heroTitleSpan: 'Mauban!',
    heroPara: 'Ang Mauban ay isang mayamang bayan sa Quezon province, hangganan ng Lamon Bay, kilala sa magagandang resort, talon, at malinis na kalikasan. Tuklasin natin ang mga sikat at itinatagong lugar dito — mula sa mga resort hanggang sa mga lokal na kainan at negosyo sa paligid mo.',
    exploreBtn: 'Explore Destinations',
    catIntroTitle: "Ikaw ba'y Pasaan?",
    catIntroPara: 'Pumili ng kategorya para makita ang mga lugar sa paligid mo.',
    catCount: 'lugar',
    listEyebrow: 'Kategorya',
    listTitleDefault: 'Mga Lugar',
    emptyCategory: 'Wala pang lugar sa kategoryang ito.',
    noRatingYet: 'Wala pang rating',
    directionsLabel: 'I-google Maps ang Direksyon',
    rateLabel: 'Paano mo ito i-rarate?',
    ratingMsgDefault: 'I-tap ang bituin para mag-rate.',
    ratingMsgNeedLogin: 'I-tap ang bituin para mag-rate (kailangan mag-sign in).',
    ratingMsgPicked: (n)=> `Pinili mo: ${n} bituin`,
    ratingMsgNeedStar: 'Pumili muna ng bituin bago mag-post.',
    ratingMsgNoFirebase: 'Hindi pa na-configure ang Firebase.',
    ratingMsgThanks: 'Salamat sa iyong review!',
    ratingMsgError: 'May error, subukan ulit.',
    reviewTextPh: 'Isulat ang iyong karanasan dito... (optional)',
    submitReviewBtn: 'I-post ang Review',
    loginNudge: 'Mag-<b>sign in</b> muna para makapag-rate at makapag-comment.',
    loginNudgeBtnLabel: 'sign in',
    noReviewsCount: 'Wala pang review',
    noReviewsCountBig: 'Wala pang review — ikaw ang maging una!',
    reviewsCountTxt: (n)=> `${n} na tao ang nag-rate`,
    reviewEmpty: 'Wala pang review dito.',
    firebaseNotSetup: 'Setup mo muna ang Firebase config sa code para gumana ang reviews.',
    authTitleSignin: 'Mag-sign in',
    authTitleSignup: 'Gumawa ng account',
    authSubSignin: 'Kailangan mong mag-sign in para maka-rate at makapag-comment.',
    authSubSignup: 'Kailangan lang ng pangalan, email, at password.',
    authNamePh: 'Pangalan (ipapakita sa review)',
    fillEmailPass: 'Punan ang email at password.',
    fillName: 'Ilagay ang iyong pangalan.',
    firebaseNotConfigured: 'Hindi pa na-configure ang Firebase — palitan ang firebaseConfig sa code.',
    pwShow: 'Ipakita ang password',
    pwHide: 'Itago ang password',
    authErrEmailInUse: 'May account na gamit ang email na ito.',
    authErrInvalidEmail: 'Hindi valid ang email.',
    authErrWeakPassword: 'Dapat 6+ characters ang password.',
    authErrWrongPassword: 'Mali ang email o password.',
    authErrUserNotFound: 'Walang account na gamit ang email na ito.',
    authErrDefault: 'May error na nangyari. Subukan ulit.',
  },
  en: {
    headerSubEntry: 'Sign in first',
    headerSubHero: 'Mauban, Quezon — let\u2019s explore',
    headerSubCategories: 'Choose a category',
    headerSubListings: 'Results',
    headerSubMap: 'Place details',
    menuHome: 'Home',
    menuCategories: 'Categories',
    menuAuth: 'Sign in',
    menuAuthOut: 'Sign out',
    loginPill: 'Sign in',
    loginPillGreeting: '👋',
    entryTitleSignin: 'Sign in first',
    entryTitleSignup: 'Create an account',
    entrySubSignin: 'Sign in or create an account to start exploring Mauban.',
    entrySubSignup: 'Enter your name, email, and password to sign up.',
    entryNamePh: 'Name (shown on reviews)',
    entryEmailPh: 'Email',
    entryPassPh: 'Password',
    entrySubmitSignin: 'Sign In',
    entrySubmitSignup: 'Sign Up',
    entrySwitchTxtSignin: "Don't have an account?",
    entrySwitchTxtSignup: 'Already have an account?',
    entrySwitchBtnSignin: 'Sign up',
    entrySwitchBtnSignup: 'Sign in',
    heroTitle: 'Welcome, ',
    heroTitleSpan: 'Mauban!',
    heroPara: 'Mauban is a thriving town in Quezon province, bordering Lamon Bay, known for its beautiful resorts, waterfalls, and unspoiled nature. Let\u2019s discover the popular and hidden spots here — from resorts to local eateries and businesses around you.',
    exploreBtn: 'Explore Destinations',
    catIntroTitle: 'Where are you headed?',
    catIntroPara: 'Choose a category to see places near you.',
    catCount: 'places',
    listEyebrow: 'Category',
    listTitleDefault: 'Places',
    emptyCategory: 'No places in this category yet.',
    noRatingYet: 'No ratings yet',
    directionsLabel: 'Get Directions on Google Maps',
    rateLabel: 'How would you rate this?',
    ratingMsgDefault: 'Tap a star to rate.',
    ratingMsgNeedLogin: 'Tap a star to rate (sign in required).',
    ratingMsgPicked: (n)=> `You picked: ${n} star${n>1?'s':''}`,
    ratingMsgNeedStar: 'Pick a star before posting.',
    ratingMsgNoFirebase: 'Firebase is not configured yet.',
    ratingMsgThanks: 'Thanks for your review!',
    ratingMsgError: 'Something went wrong, please try again.',
    reviewTextPh: 'Write about your experience here... (optional)',
    submitReviewBtn: 'Post Review',
    loginNudge: 'Please <b>sign in</b> first to rate and comment.',
    loginNudgeBtnLabel: 'sign in',
    noReviewsCount: 'No reviews yet',
    noReviewsCountBig: 'No reviews yet — be the first!',
    reviewsCountTxt: (n)=> `${n} ${n===1?'person has':'people have'} rated this`,
    reviewEmpty: 'No reviews here yet.',
    firebaseNotSetup: 'Set up your Firebase config in the code first for reviews to work.',
    authTitleSignin: 'Sign in',
    authTitleSignup: 'Create an account',
    authSubSignin: 'You need to sign in to rate and comment.',
    authSubSignup: 'Just need your name, email, and password.',
    authNamePh: 'Name (shown on reviews)',
    fillEmailPass: 'Please fill in email and password.',
    fillName: 'Please enter your name.',
    firebaseNotConfigured: 'Firebase is not configured yet — replace firebaseConfig in the code.',
    pwShow: 'Show password',
    pwHide: 'Hide password',
    authErrEmailInUse: 'An account already uses this email.',
    authErrInvalidEmail: 'That email is not valid.',
    authErrWeakPassword: 'Password should be 6+ characters.',
    authErrWrongPassword: 'Incorrect email or password.',
    authErrUserNotFound: 'No account uses this email.',
    authErrDefault: 'Something went wrong. Please try again.',
  }
};

let currentLang = 'tl';
function t(key, ...args){
  const entry = I18N[currentLang][key];
  if(typeof entry === 'function') return entry(...args);
  return entry !== undefined ? entry : key;
}
function localized(field){
  // field is an object like {tl:'...', en:'...'} — falls back to tl then en
  if(field && typeof field === 'object') return field[currentLang] || field.tl || field.en || '';
  return field || '';
}

/* ===================== AUTH STATE ===================== */
let currentUser = null; // {uid, name, email}
let authMode = 'signin'; // 'signin' | 'signup'
let entryMode = 'signin';

const loginPill = document.getElementById('loginPill');
const menuAuth = document.getElementById('menuAuth');

function refreshAuthUI(){
  if(currentUser){
    loginPill.innerHTML = `${t('loginPillGreeting')} ${escapeHTML(currentUser.name)}`;
    menuAuth.innerHTML = `🚪 <span>${t('menuAuthOut')}</span>`;
  }else{
    loginPill.innerHTML = `👤 <span>${t('loginPill')}</span>`;
    menuAuth.innerHTML = `👤 <span>${t('menuAuth')}</span>`;
  }
}

if(firebaseReady){
  onAuthStateChanged(auth, (user)=>{
    if(user){
      currentUser = { uid:user.uid, name:user.displayName || user.email.split('@')[0], email:user.email };
    }else{
      currentUser = null;
    }
    refreshAuthUI();
    if(currentPlaceId) renderReviewControls(currentPlaceId);
    if(currentUser){
      const entryScreen = document.getElementById('screen-entry');
      if(entryScreen && !entryScreen.classList.contains('hidden')){
        navStack = ['screen-hero'];
        showScreen('screen-hero', false);
      }
    }else{
      if(navStack[navStack.length-1] !== 'screen-entry'){
        navStack = ['screen-entry'];
        showScreen('screen-entry', false);
      }
    }
  });
}

function openAuthModal(mode){
  authMode = mode || 'signin';
  document.getElementById('authErr').textContent = '';
  document.getElementById('authName').value = '';
  document.getElementById('authEmail').value = '';
  document.getElementById('authPass').value = '';
  resetPwToggle('authPass', 'authPassToggle');
  updateAuthModalMode();
  document.getElementById('authModal').classList.remove('hidden');
}
function closeAuthModal(){
  document.getElementById('authModal').classList.add('hidden');
}
function updateAuthModalMode(){
  const nameInput = document.getElementById('authName');
  if(authMode === 'signup'){
    document.getElementById('authTitle').textContent = t('authTitleSignup');
    document.getElementById('authSub').textContent = t('authSubSignup');
    nameInput.classList.remove('hidden');
    document.getElementById('authSubmit').textContent = t('entrySubmitSignup');
    document.getElementById('authSwitchTxt').textContent = t('entrySwitchTxtSignup');
    document.getElementById('authSwitchBtn').textContent = t('entrySwitchBtnSignup');
  }else{
    document.getElementById('authTitle').textContent = t('authTitleSignin');
    document.getElementById('authSub').textContent = t('authSubSignin');
    nameInput.classList.add('hidden');
    document.getElementById('authSubmit').textContent = t('entrySubmitSignin');
    document.getElementById('authSwitchTxt').textContent = t('entrySwitchTxtSignin');
    document.getElementById('authSwitchBtn').textContent = t('entrySwitchBtnSignin');
  }
  document.getElementById('authName').placeholder = t('authNamePh');
  document.getElementById('authEmail').placeholder = t('entryEmailPh');
  document.getElementById('authPass').placeholder = t('entryPassPh');
}

document.getElementById('authClose').addEventListener('click', closeAuthModal);
document.getElementById('authSwitchBtn').addEventListener('click', ()=>{
  authMode = authMode === 'signin' ? 'signup' : 'signin';
  updateAuthModalMode();
});
loginPill.addEventListener('click', ()=>{
  if(currentUser){ doSignOut(); } else { openAuthModal('signin'); }
});
menuAuth.addEventListener('click', ()=>{
  document.getElementById('menuDropdown').classList.add('hidden');
  if(currentUser){ doSignOut(); } else { openAuthModal('signin'); }
});

async function doSignOut(){
  if(!firebaseReady) return;
  await signOut(auth);
}

document.getElementById('authSubmit').addEventListener('click', async ()=>{
  const errEl = document.getElementById('authErr');
  errEl.textContent = '';
  if(!firebaseReady){
    errEl.textContent = t('firebaseNotConfigured');
    return;
  }
  const email = document.getElementById('authEmail').value.trim();
  const pass = document.getElementById('authPass').value;
  const name = document.getElementById('authName').value.trim();
  if(!email || !pass){ errEl.textContent = t('fillEmailPass'); return; }

  try{
    if(authMode === 'signup'){
      if(!name){ errEl.textContent = t('fillName'); return; }
      const cred = await createUserWithEmailAndPassword(auth, email, pass);
      await updateProfile(cred.user, { displayName: name });
      currentUser = { uid: cred.user.uid, name, email };
    }else{
      const cred = await signInWithEmailAndPassword(auth, email, pass);
      currentUser = { uid: cred.user.uid, name: cred.user.displayName || email.split('@')[0], email };
    }
    refreshAuthUI();
    closeAuthModal();
    if(currentPlaceId) renderReviewControls(currentPlaceId);
  }catch(e){
    errEl.textContent = friendlyAuthError(e.code);
  }
});

function friendlyAuthError(code){
  switch(code){
    case 'auth/email-already-in-use': return t('authErrEmailInUse');
    case 'auth/invalid-email': return t('authErrInvalidEmail');
    case 'auth/weak-password': return t('authErrWeakPassword');
    case 'auth/invalid-credential':
    case 'auth/wrong-password': return t('authErrWrongPassword');
    case 'auth/user-not-found': return t('authErrUserNotFound');
    default: return t('authErrDefault');
  }
}

/* ===================== PASSWORD SHOW/HIDE TOGGLE ===================== */
function setupPwToggle(inputId, btnId){
  const input = document.getElementById(inputId);
  const btn = document.getElementById(btnId);
  if(!input || !btn) return;
  btn.addEventListener('click', ()=>{
    const shown = btn.dataset.shown === 'true';
    if(shown){
      input.type = 'password';
      btn.textContent = '👁️';
      btn.dataset.shown = 'false';
      btn.setAttribute('aria-label', t('pwShow'));
    }else{
      input.type = 'text';
      btn.textContent = '🙈';
      btn.dataset.shown = 'true';
      btn.setAttribute('aria-label', t('pwHide'));
    }
    // Keep focus on the field for a smooth typing experience
    input.focus();
    const pos = input.value.length;
    input.setSelectionRange && input.setSelectionRange(pos, pos);
  });
}
function resetPwToggle(inputId, btnId){
  const input = document.getElementById(inputId);
  const btn = document.getElementById(btnId);
  if(!input || !btn) return;
  input.type = 'password';
  btn.textContent = '👁️';
  btn.dataset.shown = 'false';
  btn.setAttribute('aria-label', t('pwShow'));
}
setupPwToggle('entryPass', 'entryPassToggle');
setupPwToggle('authPass', 'authPassToggle');

/* ===================== NAV / SCREENS ===================== */
const screens = ['screen-entry','screen-hero','screen-categories','screen-listings','screen-map'];
let navStack = ['screen-entry'];
let currentPlaceId = null;
let unsubReviews = null;

function showScreen(id, push=true){
  screens.forEach(s=> document.getElementById(s).classList.toggle('hidden', s!==id));
  document.getElementById('backBtn').classList.toggle('show', id!=='screen-hero' && id!=='screen-entry');
  if(push){
    if(navStack[navStack.length-1] !== id) navStack.push(id);
  }
  const subMap = {
    'screen-entry': t('headerSubEntry'),
    'screen-hero': t('headerSubHero'),
    'screen-categories': t('headerSubCategories'),
    'screen-listings': t('headerSubListings'),
    'screen-map': t('headerSubMap')
  };
  document.getElementById('headerSub').textContent = subMap[id];
}

document.getElementById('backBtn').addEventListener('click', ()=>{
  if(unsubReviews){ unsubReviews(); unsubReviews = null; }
  navStack.pop();
  const prev = navStack[navStack.length-1] || 'screen-hero';
  showScreen(prev, false);
});
document.getElementById('exploreBtn').addEventListener('click', ()=> { renderCategories(); showScreen('screen-categories'); });

const menuBtn = document.getElementById('menuBtn');
const menuDropdown = document.getElementById('menuDropdown');
menuBtn.addEventListener('click', ()=> menuDropdown.classList.toggle('hidden'));
document.addEventListener('click', (e)=>{
  if(!menuDropdown.contains(e.target) && e.target!==menuBtn) menuDropdown.classList.add('hidden');
});
document.getElementById('menuHome').addEventListener('click', ()=>{
  menuDropdown.classList.add('hidden');
  if(currentUser){ navStack=['screen-hero']; showScreen('screen-hero', false); }
  else{ navStack=['screen-entry']; showScreen('screen-entry', false); }
});
document.getElementById('menuCategories').addEventListener('click', ()=>{
  menuDropdown.classList.add('hidden');
  if(!currentUser){ navStack=['screen-entry']; showScreen('screen-entry', false); return; }
  renderCategories(); navStack=['screen-hero','screen-categories']; showScreen('screen-categories', false);
});

/* ===================== LANGUAGE SWITCH ===================== */
const langBtn = document.getElementById('langBtn');
const langBtnLabel = document.getElementById('langBtnLabel');

function applyStaticTranslations(){
  // Header + hero
  document.getElementById('heroTitlePre').innerHTML = `${escapeHTML(t('heroTitle'))}<span>${escapeHTML(t('heroTitleSpan'))}</span>`;
  document.getElementById('heroPara').textContent = t('heroPara');
  document.getElementById('exploreBtnLabel').textContent = t('exploreBtn');
  document.getElementById('catIntroTitle').textContent = t('catIntroTitle');
  document.getElementById('catIntroPara').textContent = t('catIntroPara');
  document.getElementById('directionsLabel').textContent = t('directionsLabel');
  document.getElementById('rateLabel').textContent = t('rateLabel');

  // Entry screen
  document.getElementById('entryName').placeholder = t('entryNamePh');
  document.getElementById('entryEmail').placeholder = t('entryEmailPh');
  document.getElementById('entryPass').placeholder = t('entryPassPh');
  updateEntryMode();

  // Auth modal
  updateAuthModalMode();

  // Menu + login pill
  refreshAuthUI();
  document.getElementById('menuHome').innerHTML = `🏠 <span>${t('menuHome')}</span>`;
  document.getElementById('menuCategories').innerHTML = `🗂️ <span>${t('menuCategories')}</span>`;

  // Review text placeholder (idle state, before a place is open)
  const reviewTextEl = document.getElementById('reviewText');
  if(reviewTextEl) reviewTextEl.placeholder = t('reviewTextPh');

  // Password toggle aria-labels reflect current shown/hidden state
  ['entryPassToggle','authPassToggle'].forEach(id=>{
    const btn = document.getElementById(id);
    if(!btn) return;
    const shown = btn.dataset.shown === 'true';
    btn.setAttribute('aria-label', shown ? t('pwHide') : t('pwShow'));
  });

  // Header sub-title for whichever screen is active
  const active = screens.find(s => !document.getElementById(s).classList.contains('hidden')) || 'screen-hero';
  const subMap = {
    'screen-entry': t('headerSubEntry'),
    'screen-hero': t('headerSubHero'),
    'screen-categories': t('headerSubCategories'),
    'screen-listings': t('headerSubListings'),
    'screen-map': t('headerSubMap')
  };
  document.getElementById('headerSub').textContent = subMap[active];

  document.documentElement.lang = currentLang;
}

function refreshDynamicScreens(){
  // Re-render whatever dynamic content is currently visible so it picks up the new language
  if(!document.getElementById('screen-categories').classList.contains('hidden')){
    renderCategories();
  }
  if(!document.getElementById('screen-listings').classList.contains('hidden') && currentListCatId){
    openListings(currentListCatId, false);
  }
  if(!document.getElementById('screen-map').classList.contains('hidden') && currentPlaceId){
    const place = PLACES.find(p=>p.id===currentPlaceId);
    if(place){
      document.getElementById('placeDetail').textContent = localized(place.desc);
      renderReviewControls(currentPlaceId);
      loadReviews(currentPlaceId);
    }
  }
}

langBtn.addEventListener('click', ()=>{
  currentLang = currentLang === 'tl' ? 'en' : 'tl';
  langBtnLabel.textContent = currentLang === 'tl' ? 'EN' : 'TL';
  applyStaticTranslations();
  refreshDynamicScreens();
});
// Initialize toggle label to show the language you'd switch TO
langBtnLabel.textContent = 'EN';

/* ===================== ENTRY (FULL-PAGE SIGN IN) ===================== */
function updateEntryMode(){
  const nameInput = document.getElementById('entryName');
  if(entryMode === 'signup'){
    document.getElementById('entryTitle').textContent = t('entryTitleSignup');
    document.getElementById('entrySub').textContent = t('entrySubSignup');
    nameInput.classList.remove('hidden');
    document.getElementById('entrySubmit').textContent = t('entrySubmitSignup');
    document.getElementById('entrySwitchTxt').textContent = t('entrySwitchTxtSignup');
    document.getElementById('entrySwitchBtn').textContent = t('entrySwitchBtnSignup');
  }else{
    document.getElementById('entryTitle').textContent = t('entryTitleSignin');
    document.getElementById('entrySub').textContent = t('entrySubSignin');
    nameInput.classList.add('hidden');
    document.getElementById('entrySubmit').textContent = t('entrySubmitSignin');
    document.getElementById('entrySwitchTxt').textContent = t('entrySwitchTxtSignin');
    document.getElementById('entrySwitchBtn').textContent = t('entrySwitchBtnSignin');
  }
}
document.getElementById('entrySwitchBtn').addEventListener('click', ()=>{
  entryMode = entryMode === 'signin' ? 'signup' : 'signin';
  document.getElementById('entryErr').textContent = '';
  updateEntryMode();
});
document.getElementById('entrySubmit').addEventListener('click', async ()=>{
  const errEl = document.getElementById('entryErr');
  errEl.textContent = '';
  if(!firebaseReady){
    errEl.textContent = t('firebaseNotConfigured');
    return;
  }
  const email = document.getElementById('entryEmail').value.trim();
  const pass = document.getElementById('entryPass').value;
  const name = document.getElementById('entryName').value.trim();
  if(!email || !pass){ errEl.textContent = t('fillEmailPass'); return; }

  try{
    if(entryMode === 'signup'){
      if(!name){ errEl.textContent = t('fillName'); return; }
      const cred = await createUserWithEmailAndPassword(auth, email, pass);
      await updateProfile(cred.user, { displayName: name });
      currentUser = { uid: cred.user.uid, name, email };
    }else{
      const cred = await signInWithEmailAndPassword(auth, email, pass);
      currentUser = { uid: cred.user.uid, name: cred.user.displayName || email.split('@')[0], email };
    }
    refreshAuthUI();
    document.getElementById('entryEmail').value = '';
    document.getElementById('entryPass').value = '';
    document.getElementById('entryName').value = '';
    resetPwToggle('entryPass', 'entryPassToggle');
    navStack = ['screen-hero'];
    showScreen('screen-hero', false);
  }catch(e){
    errEl.textContent = friendlyAuthError(e.code);
  }
});

/* ===================== CATEGORIES ===================== */
function renderCategories(){
  const grid = document.getElementById('catGrid');
  grid.innerHTML = '';
  CATEGORIES.forEach(cat=>{
    const count = PLACES.filter(p=>p.cat===cat.id).length;
    const btn = document.createElement('button');
    btn.className = 'cat-card';
    btn.style.backgroundImage = `url('${cat.img}')`;
    btn.innerHTML = `<div class="cat-label"><span class="name">${cat.emoji} ${escapeHTML(localized(cat.name))}</span><span class="count">${count} ${t('catCount')}</span></div>`;
    btn.addEventListener('click', ()=> openListings(cat.id));
    grid.appendChild(btn);
  });
}

/* ===================== LISTINGS ===================== */
let currentListCatId = null;
function openListings(catId, doShowScreen=true){
  currentListCatId = catId;
  const cat = CATEGORIES.find(c=>c.id===catId);
  document.getElementById('listEyebrow').textContent = t('listEyebrow');
  document.getElementById('listTitle').textContent = cat ? `${cat.emoji} ${localized(cat.name)}` : t('listTitleDefault');
  const container = document.getElementById('listContainer');
  container.innerHTML = '';
  const items = PLACES.filter(p=>p.cat===catId);
  if(items.length===0){
    container.innerHTML = `<div class="empty">${t('emptyCategory')}</div>`;
  }else{
    items.forEach(place=>{
      const card = document.createElement('button');
      card.className = 'place-card';
      card.innerHTML = `
        <div class="thumb">${cat ? cat.emoji : '📍'}</div>
        <div class="info">
          <h3>${escapeHTML(place.name)}</h3>
          <div class="addr">${escapeHTML(place.addr)}</div>
          <div class="tags">
            ${place.tags.map(tag=>`<span class="tag">${escapeHTML(tag)}</span>`).join('')}
            <span class="mini-stars" id="mini-${place.id}">…</span>
          </div>
        </div>
        <div class="arrow">›</div>`;
      card.addEventListener('click', ()=> openPlaceDetail(place.id));
      container.appendChild(card);
      loadMiniRating(place.id);
    });
  }
  if(doShowScreen) showScreen('screen-listings');
}

function loadMiniRating(placeId){
  const el = document.getElementById('mini-'+placeId);
  if(!el) return;
  if(!firebaseReady){ el.textContent=''; return; }
  const q = query(collection(db,'reviews'), where('placeId','==',placeId));
  onSnapshot(q, (snap)=>{
    const el2 = document.getElementById('mini-'+placeId);
    if(!el2) return;
    if(snap.empty){ el2.innerHTML = `<span style="color:#a89f8f;font-weight:600;">${t('noRatingYet')}</span>`; return; }
    let sum=0, n=0;
    snap.forEach(d=>{ sum += d.data().rating; n++; });
    const avg = sum/n;
    el2.innerHTML = starsHTML(avg) + ` <span class="count">${avg.toFixed(1)} (${n})</span>`;
  });
}

/* ===================== PLACE DETAIL / MAP ===================== */
function openPlaceDetail(placeId){
  const place = PLACES.find(p=>p.id===placeId);
  if(!place) return;
  currentPlaceId = placeId;
  document.getElementById('mapTitle').textContent = place.name;
  document.getElementById('mapAddr').textContent = place.addr;
  document.getElementById('mapIframe').src = `https://www.google.com/maps?q=${place.lat},${place.lng}&z=16&output=embed`;
  document.getElementById('directionsLink').href = `https://www.google.com/maps/dir/?api=1&destination=${place.lat},${place.lng}`;
  document.getElementById('placeDetail').textContent = localized(place.desc);

  renderReviewControls(placeId);
  loadReviews(placeId);
  showScreen('screen-map');
}

function starsHTML(avg){
  let out = '';
  for(let i=1;i<=5;i++){
    out += `<span class="${i<=Math.round(avg)?'':'off'}">★</span>`;
  }
  return `<span class="mini-stars">${out}</span>`;
}

let selectedRating = 0;
function renderReviewControls(placeId){
  const starsWrap = document.getElementById('ratingStars');
  const msg = document.getElementById('ratingMsg');
  const formWrap = document.getElementById('reviewForm');
  selectedRating = 0;

  starsWrap.innerHTML = '';
  for(let i=1;i<=5;i++){
    const b = document.createElement('button');
    b.textContent = '★';
    b.dataset.val = i;
    b.addEventListener('click', ()=>{
      selectedRating = i;
      [...starsWrap.children].forEach((btn,idx)=> btn.classList.toggle('filled', idx < i));
      msg.textContent = t('ratingMsgPicked', i);
    });
    starsWrap.appendChild(b);
  }

  if(!currentUser){
    formWrap.innerHTML = `<div class="loginNudge">${t('loginNudge')}</div>`;
    const nudgeBtn = formWrap.querySelector('button');
    if(nudgeBtn) nudgeBtn.addEventListener('click', ()=> openAuthModal('signin'));
    msg.textContent = t('ratingMsgNeedLogin');
  }else{
    formWrap.innerHTML = `
      <textarea id="reviewText" placeholder="${escapeHTML(t('reviewTextPh'))}"></textarea>
      <button id="submitReviewBtn">${t('submitReviewBtn')}</button>`;
    document.getElementById('submitReviewBtn').addEventListener('click', ()=> submitReview(placeId));
    msg.textContent = t('ratingMsgDefault');
  }
}

async function submitReview(placeId){
  const msg = document.getElementById('ratingMsg');
  if(!currentUser){ openAuthModal('signin'); return; }
  if(selectedRating === 0){ msg.textContent = t('ratingMsgNeedStar'); return; }
  if(!firebaseReady){ msg.textContent = t('ratingMsgNoFirebase'); return; }

  const text = document.getElementById('reviewText').value.trim();
  try{
    await addDoc(collection(db,'reviews'), {
      placeId,
      userId: currentUser.uid,
      userName: currentUser.name,
      rating: selectedRating,
      comment: text,
      createdAt: serverTimestamp()
    });
    msg.textContent = t('ratingMsgThanks');
    document.getElementById('reviewText').value = '';
    selectedRating = 0;
    [...document.getElementById('ratingStars').children].forEach(b=>b.classList.remove('filled'));
  }catch(e){
    msg.textContent = t('ratingMsgError');
    console.error(e);
  }
}

function loadReviews(placeId){
  if(unsubReviews){ unsubReviews(); unsubReviews = null; }
  const avgNum = document.getElementById('avgNum');
  const avgStars = document.getElementById('avgStars');
  const countTxt = document.getElementById('countTxt');
  const list = document.getElementById('reviewList');

  if(!firebaseReady){
    avgNum.textContent = '0.0';
    avgStars.innerHTML = '';
    countTxt.textContent = t('firebaseNotSetup');
    list.innerHTML = '';
    return;
  }

  const q = query(collection(db,'reviews'), where('placeId','==',placeId));
  unsubReviews = onSnapshot(q, (snap)=>{
    const reviews = [];
    snap.forEach(d=> reviews.push(d.data()));
    reviews.sort((a,b)=>{
      const ta = a.createdAt && a.createdAt.toMillis ? a.createdAt.toMillis() : 0;
      const tb = b.createdAt && b.createdAt.toMillis ? b.createdAt.toMillis() : 0;
      return tb - ta;
    });

    if(reviews.length===0){
      avgNum.textContent = '0.0';
      avgStars.innerHTML = starsHTML(0);
      countTxt.textContent = t('noReviewsCountBig');
      list.innerHTML = `<div class="review-empty">${t('reviewEmpty')}</div>`;
      return;
    }

    const sum = reviews.reduce((s,r)=> s+r.rating, 0);
    const avg = sum/reviews.length;
    avgNum.textContent = avg.toFixed(1);
    avgStars.innerHTML = starsHTML(avg);
    countTxt.textContent = t('reviewsCountTxt', reviews.length);

    const localeTag = currentLang === 'tl' ? 'en-PH' : 'en-US';
    list.innerHTML = reviews.map(r=>{
      const date = r.createdAt && r.createdAt.toDate ? r.createdAt.toDate().toLocaleDateString(localeTag, {month:'short', day:'numeric', year:'numeric'}) : '';
      return `
        <div class="review-item">
          <div class="rhead">
            <span class="rname">${escapeHTML(r.userName||'Guest')}</span>
            <span class="rdate">${date}</span>
          </div>
          <div class="rstars">${'★'.repeat(r.rating)}${'☆'.repeat(5-r.rating)}</div>
          ${r.comment ? `<div class="rtext">${escapeHTML(r.comment)}</div>` : ''}
        </div>`;
    }).join('');
  });
}

function escapeHTML(str){
  const d = document.createElement('div');
  d.textContent = str;
  return d.innerHTML;
}

/* ===================== INITIAL RENDER ===================== */
applyStaticTranslations();
</script> 
</body>
</html>
