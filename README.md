<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ritu &amp; Akarsh — Together with Our Families</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400&family=Great+Vibes&family=Lato:wght@300;400;600&display=swap" rel="stylesheet">
<style>
  :root{
    --ivory:#FBF6EF;
    --ivory-deep:#F3EADC;
    --champagne:#D8B98A;
    --gold:#B08D57;
    --gold-deep:#8C6D3F;
    --blush:#F3DCDD;
    --blush-deep:#E3AFB4;
    --charcoal:#3B322B;
    --charcoal-soft:#6B5F55;
    --white:#FFFFFF;
    --shadow: 0 20px 60px rgba(139,109,63,0.18);
  }

  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    font-family:'Lato', sans-serif;
    background:var(--ivory);
    color:var(--charcoal);
    overflow-x:hidden;
    font-weight:300;
    line-height:1.7;
  }
  h1,h2,h3{font-family:'Cormorant Garamond', serif; font-weight:500; color:var(--charcoal);}
  .script{font-family:'Great Vibes', cursive; font-weight:400;}
  a{text-decoration:none;color:inherit;}
  img{max-width:100%; display:block;}

  ::selection{background:var(--blush-deep); color:var(--charcoal);}

  /* ---------- utility ---------- */
  .eyebrow{
    letter-spacing:0.35em;
    text-transform:uppercase;
    font-size:0.7rem;
    color:var(--gold-deep);
    font-weight:600;
  }
  .divider-flourish{
    display:flex; align-items:center; justify-content:center; gap:14px;
    margin:0 auto;
  }
  .divider-flourish .line{
    width:60px; height:1px;
    background:linear-gradient(90deg, transparent, var(--gold), transparent);
  }
  .divider-flourish svg{width:22px; height:22px; opacity:0.8;}

  .reveal{
    opacity:0; transform:translateY(28px);
    transition:opacity 1s ease, transform 1s ease;
  }
  .reveal.is-visible{opacity:1; transform:translateY(0);}

  /* ---------- floating petals & sparkles ---------- */
  #fx-layer{
    position:fixed; inset:0; pointer-events:none; z-index:40; overflow:hidden;
  }
  .petal{
    position:absolute; top:-40px; opacity:0.85; will-change:transform;
    animation-name:fall; animation-timing-function:linear; animation-iteration-count:infinite;
  }
  .sparkle{
    position:absolute; width:4px; height:4px; border-radius:50%;
    background:radial-gradient(circle, #fff6df 0%, var(--champagne) 60%, transparent 100%);
    animation:twinkle 3.5s ease-in-out infinite;
  }
  @keyframes fall{
    0%{ transform:translate(0,0) rotate(0deg); }
    100%{ transform:translate(var(--drift,40px), 110vh) rotate(360deg); }
  }
  @keyframes twinkle{
    0%,100%{ opacity:0.15; transform:scale(0.8);}
    50%{ opacity:1; transform:scale(1.3);}
  }

  /* ---------- HERO ---------- */
  .hero{
    position:relative;
    min-height:100vh;
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    text-align:center;
    padding:100px 24px 60px;
    overflow:hidden;
    background:
      radial-gradient(ellipse at 20% 15%, rgba(216,185,138,0.35), transparent 55%),
      radial-gradient(ellipse at 85% 80%, rgba(227,175,180,0.35), transparent 55%),
      linear-gradient(180deg, #FFFDF9 0%, var(--ivory) 55%, var(--ivory-deep) 100%);
  }
  .hero-bg-image{
    position:absolute; inset:0; z-index:0;
    background-image:
      linear-gradient(180deg, rgba(251,246,239,0.55) 0%, rgba(251,246,239,0.75) 60%, var(--ivory) 100%),
      url('https://images.unsplash.com/photo-1520854221256-17451cc331bf?q=80&w=2400&auto=format&fit=crop');
    background-size:cover; background-position:center;
    will-change:transform;
  }
  .hero-corner{
    position:absolute; width:220px; height:220px; opacity:0.9; z-index:1;
  }
  .hero-corner.tl{top:-20px; left:-20px; transform:rotate(0deg);}
  .hero-corner.br{bottom:-20px; right:-20px; transform:rotate(180deg);}

  .hero-content{ position:relative; z-index:2; max-width:720px; }

  /* wax seal */
  .seal-wrap{
    width:120px; height:120px; margin:0 auto 28px;
    display:flex; align-items:center; justify-content:center;
    position:relative;
  }
  .seal{
    width:100px; height:100px; border-radius:50%;
    background:radial-gradient(circle at 35% 30%, #C99A5C, var(--gold-deep) 70%);
    box-shadow: 0 10px 30px rgba(140,109,63,0.45), inset 0 2px 6px rgba(255,255,255,0.35);
    display:flex; align-items:center; justify-content:center;
    font-family:'Great Vibes', cursive; font-size:2.4rem; color:#fff8ea;
    animation: sealPulse 2.6s ease-in-out 1.4s 1, sealSettle 1.2s ease-out;
    transform-origin:center;
  }
  @keyframes sealSettle{
    0%{ transform:scale(0) rotate(-25deg); opacity:0;}
    70%{ transform:scale(1.08) rotate(4deg); opacity:1;}
    100%{ transform:scale(1) rotate(0deg);}
  }
  @keyframes sealPulse{
    0%,100%{ box-shadow:0 10px 30px rgba(140,109,63,0.45), inset 0 2px 6px rgba(255,255,255,0.35);}
    50%{ box-shadow:0 10px 42px rgba(216,185,138,0.75), inset 0 2px 6px rgba(255,255,255,0.5);}
  }

  .eyebrow-hero{
    opacity:0; animation:fadeUp 1s ease 0.4s forwards;
  }
  .hero h1.lead{
    font-size:clamp(1.6rem, 3.6vw, 2.4rem);
    font-weight:500; margin:14px 0 6px;
    opacity:0; animation:fadeUp 1s ease 0.6s forwards;
  }
  .names{
    font-size:clamp(3.2rem, 9vw, 6.2rem);
    line-height:1.1; color:var(--gold-deep);
    margin:6px 0 18px;
    opacity:0; animation:fadeUp 1.1s ease 0.9s forwards;
  }
  .names .amp{ color:var(--blush-deep); padding:0 6px; }
  .subtitle{
    font-size:1.02rem; color:var(--charcoal-soft); max-width:480px; margin:0 auto 40px;
    font-weight:300; letter-spacing:0.02em;
    opacity:0; animation:fadeUp 1s ease 1.2s forwards;
  }
  @keyframes fadeUp{
    from{ opacity:0; transform:translateY(18px);}
    to{ opacity:1; transform:translateY(0);}
  }

  /* countdown */
  .countdown{
    display:flex; gap:18px; justify-content:center; flex-wrap:wrap;
    margin-bottom:40px;
    opacity:0; animation:fadeUp 1s ease 1.5s forwards;
  }
  .countdown .box{
    background:rgba(255,255,255,0.55);
    backdrop-filter:blur(10px);
    border:1px solid rgba(216,185,138,0.4);
    border-radius:16px;
    width:82px; padding:16px 0;
    box-shadow: var(--shadow);
  }
  .countdown .num{
    font-family:'Cormorant Garamond', serif; font-size:2.1rem; color:var(--gold-deep); font-weight:600;
  }
  .countdown .label{
    font-size:0.62rem; letter-spacing:0.18em; text-transform:uppercase; color:var(--charcoal-soft); margin-top:4px;
  }

  .btn-primary{
    display:inline-block;
    padding:16px 42px;
    border-radius:40px;
    background:linear-gradient(135deg, var(--champagne), var(--gold-deep));
    color:#fffaf0;
    font-size:0.85rem;
    letter-spacing:0.18em;
    text-transform:uppercase;
    box-shadow:0 14px 30px rgba(176,141,87,0.4);
    transition:transform 0.4s ease, box-shadow 0.4s ease;
    opacity:0; animation:fadeUp 1s ease 1.8s forwards;
  }
  .btn-primary:hover{ transform:translateY(-3px); box-shadow:0 18px 40px rgba(176,141,87,0.55);}

  .scroll-hint{
    position:absolute; bottom:26px; left:50%; transform:translateX(-50%);
    font-size:0.65rem; letter-spacing:0.25em; text-transform:uppercase; color:var(--charcoal-soft);
    display:flex; flex-direction:column; align-items:center; gap:8px; z-index:2;
    opacity:0; animation:fadeUp 1s ease 2.1s forwards;
  }
  .scroll-hint .stem{ width:1px; height:34px; background:linear-gradient(180deg, var(--gold), transparent); animation:stemMove 1.8s ease-in-out infinite;}
  @keyframes stemMove{ 0%,100%{ transform:scaleY(1); opacity:0.6;} 50%{ transform:scaleY(1.3); opacity:1;} }

  /* ---------- SECTION shared ---------- */
  section{ position:relative; padding:120px 24px; }
  .section-head{ text-align:center; max-width:640px; margin:0 auto 64px; }
  .section-head h2{ font-size:clamp(2rem, 4vw, 2.8rem); margin:14px 0 18px; }
  .section-head p{ color:var(--charcoal-soft); font-size:0.98rem; }

  /* ---------- EVENT DETAILS ---------- */
  .details{ background:var(--ivory-deep); }
  .cards{
    display:grid; grid-template-columns:repeat(3, 1fr); gap:32px;
    max-width:1080px; margin:0 auto;
  }
  .card{
    background:rgba(255,255,255,0.55);
    backdrop-filter:blur(14px);
    border:1px solid rgba(255,255,255,0.6);
    border-radius:22px;
    padding:44px 28px;
    text-align:center;
    box-shadow: var(--shadow);
    transition:transform 0.5s ease, box-shadow 0.5s ease;
  }
  .card:hover{ transform:translateY(-8px); box-shadow:0 26px 60px rgba(139,109,63,0.28);}
  .card .icon{
    width:56px; height:56px; margin:0 auto 20px;
    display:flex; align-items:center; justify-content:center;
    border-radius:50%;
    background:linear-gradient(135deg, var(--blush), var(--champagne));
  }
  .card .icon svg{ width:26px; height:26px; stroke:var(--gold-deep); }
  .card h3{ font-size:1.5rem; margin-bottom:8px; }
  .card .big{ font-size:1.15rem; color:var(--gold-deep); font-family:'Cormorant Garamond', serif; margin-bottom:6px;}
  .card p.small{ font-size:0.88rem; color:var(--charcoal-soft); }

  /* ---------- LOCATION ---------- */
  .location{ background:var(--ivory); text-align:center; }
  .map-frame{
    max-width:900px; margin:0 auto;
    border-radius:24px; overflow:hidden;
    box-shadow: var(--shadow);
    border:6px solid #fff;
  }
  .map-frame iframe{ width:100%; height:420px; border:0; display:block; }
  .directions-btn{
    display:inline-flex; align-items:center; gap:10px;
    margin-top:34px;
    padding:15px 36px;
    border-radius:40px;
    border:1.5px solid var(--gold);
    color:var(--gold-deep);
    font-size:0.8rem; letter-spacing:0.16em; text-transform:uppercase;
    transition:background 0.4s ease, color 0.4s ease, transform 0.4s ease;
  }
  .directions-btn:hover{ background:var(--gold-deep); color:#fff; transform:translateY(-3px); }

  /* ---------- FOOTER ---------- */
  footer{
    background:linear-gradient(180deg, var(--ivory-deep), #F0E4D3);
    text-align:center; padding:100px 24px 60px;
  }
  footer .script{ font-size:clamp(2.2rem,6vw,3.4rem); color:var(--gold-deep); margin-bottom:18px; }
  footer p{ max-width:520px; margin:0 auto 30px; color:var(--charcoal-soft); }
  footer .signature{ font-size:1.4rem; margin-top:10px; }
  .footer-fine{ margin-top:50px; font-size:0.7rem; letter-spacing:0.2em; text-transform:uppercase; color:var(--charcoal-soft); opacity:0.7; }

  /* ---------- music toggle ---------- */
  .music-toggle{
    position:fixed; bottom:24px; right:24px; z-index:50;
    width:52px; height:52px; border-radius:50%;
    background:rgba(255,255,255,0.7);
    backdrop-filter:blur(10px);
    border:1px solid rgba(216,185,138,0.5);
    box-shadow:var(--shadow);
    display:flex; align-items:center; justify-content:center;
    cursor:pointer;
    transition:transform 0.3s ease;
  }
  .music-toggle:hover{ transform:scale(1.08); }
  .music-toggle svg{ width:20px; height:20px; stroke:var(--gold-deep); fill:none; }
  .music-toggle.playing svg .bar{ animation:eq 0.9s ease-in-out infinite; transform-origin:bottom; }
  .music-toggle .bar:nth-child(2){ animation-delay:0.15s !important; }
  .music-toggle .bar:nth-child(3){ animation-delay:0.3s !important; }
  @keyframes eq{ 0%,100%{ transform:scaleY(0.4);} 50%{ transform:scaleY(1);} }

  /* ---------- responsive ---------- */
  @media (max-width: 860px){
    .cards{ grid-template-columns:1fr; }
    section{ padding:90px 20px; }
  }
  @media (max-width: 480px){
    .countdown .box{ width:68px; padding:12px 0; }
    .countdown .num{ font-size:1.6rem; }
    .hero{ padding-top:80px; }
  }

  @media (prefers-reduced-motion: reduce){
    *{ animation-duration:0.01ms !important; animation-iteration-count:1 !important; transition-duration:0.01ms !important; }
    .petal, .sparkle{ display:none; }
  }
</style>
</head>
<body>

<div id="fx-layer"></div>

<!-- ================= HERO ================= -->
<section class="hero" id="hero">
  <div class="hero-bg-image" id="heroBg"></div>

  <svg class="hero-corner tl" viewBox="0 0 200 200" fill="none"><path d="M10 10 C 60 20, 40 70, 90 60 C 130 52, 120 100, 160 95" stroke="#C9A66B" stroke-width="1.4" opacity="0.55"/><circle cx="30" cy="35" r="4" fill="#E3AFB4" opacity="0.7"/><circle cx="70" cy="18" r="3" fill="#D8B98A" opacity="0.6"/></svg>
  <svg class="hero-corner br" viewBox="0 0 200 200" fill="none"><path d="M10 10 C 60 20, 40 70, 90 60 C 130 52, 120 100, 160 95" stroke="#C9A66B" stroke-width="1.4" opacity="0.55"/><circle cx="30" cy="35" r="4" fill="#E3AFB4" opacity="0.7"/><circle cx="70" cy="18" r="3" fill="#D8B98A" opacity="0.6"/></svg>

  <div class="hero-content">
    <div class="seal-wrap"><div class="seal">R&amp;A</div></div>

    <p class="eyebrow eyebrow-hero">Together with Our Families</p>
    <h1 class="lead">We joyfully invite you to celebrate</h1>
    <h1 class="names script">Ritu <span class="amp">&amp;</span> Akarsh</h1>
    <p class="subtitle">Request the pleasure of your presence at our Engagement Ceremony, as two families become one and a lifetime of togetherness begins.</p>

    <div class="countdown" id="countdown">
      <div class="box"><div class="num" id="cd-days">00</div><div class="label">Days</div></div>
      <div class="box"><div class="num" id="cd-hours">00</div><div class="label">Hours</div></div>
      <div class="box"><div class="num" id="cd-mins">00</div><div class="label">Mins</div></div>
      <div class="box"><div class="num" id="cd-secs">00</div><div class="label">Secs</div></div>
    </div>

    <a href="#details" class="btn-primary">View Invitation</a>
  </div>

  <div class="scroll-hint"><span>Scroll</span><span class="stem"></span></div>
</section>

<!-- ================= EVENT DETAILS ================= -->
<section class="details reveal" id="details">
  <div class="section-head">
    <p class="eyebrow">Save the Date</p>
    <h2>The Engagement Ceremony</h2>
    <div class="divider-flourish">
      <span class="line"></span>
      <svg viewBox="0 0 24 24" fill="none" stroke="#B08D57" stroke-width="1.2"><path d="M12 3c2 3 2 6 0 9-2-3-2-6 0-9Z"/><path d="M12 12c3 1 5 3 5 6-3 0-5-2-5-5Z"/><path d="M12 12c-3 1-5 3-5 6 3 0 5-2 5-5Z"/></svg>
      <span class="line"></span>
    </div>
    <p style="margin-top:18px;">A morning of blessings, laughter, and the exchange of rings — celebrated in the company of those we love most.</p>
  </div>

  <div class="cards">
    <div class="card">
      <div class="icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.5"><rect x="3" y="5" width="18" height="16" rx="2"/><path d="M8 3v4M16 3v4M3 10h18"/></svg></div>
      <h3>Date</h3>
      <p class="big">Friday, 6th November 2026</p>
      <p class="small">Mark your calendars for this joyous occasion</p>
    </div>
    <div class="card">
      <div class="icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.5"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 3"/></svg></div>
      <h3>Time</h3>
      <p class="big">11:00 AM Onwards</p>
      <p class="small">Kindly plan to arrive a little early</p>
    </div>
    <div class="card">
      <div class="icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.5"><path d="M12 21s-7-6.2-7-11a7 7 0 0 1 14 0c0 4.8-7 11-7 11Z"/><circle cx="12" cy="10" r="2.4"/></svg></div>
      <h3>Venue</h3>
      <p class="big">Pai Vista Convention Center</p>
      <p class="small">South End Circle, Bengaluru</p>
    </div>
  </div>
</section>

<!-- ================= LOCATION ================= -->
<section class="location reveal" id="location">
  <div class="section-head">
    <p class="eyebrow">Find Us</p>
    <h2>Getting There</h2>
    <div class="divider-flourish">
      <span class="line"></span>
      <svg viewBox="0 0 24 24" fill="none" stroke="#B08D57" stroke-width="1.2"><path d="M12 3c2 3 2 6 0 9-2-3-2-6 0-9Z"/></svg>
      <span class="line"></span>
    </div>
  </div>

  <div class="map-frame">
    <iframe
      src="https://www.google.com/maps?q=Pai+Vista+Convention+Center+South+End+Circle+Bengaluru&output=embed"
      loading="lazy"
      referrerpolicy="no-referrer-when-downgrade"
      title="Pai Vista Convention Center location map">
    </iframe>
  </div>

  <a class="directions-btn" target="_blank" rel="noopener"
     href="https://www.google.com/maps/dir/?api=1&destination=Pai+Vista+Convention+Center+South+End+Circle+Bengaluru">
     <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 11l18-8-8 18-2-8-8-2Z"/></svg>
     Get Directions
  </a>
</section>

<!-- ================= FOOTER ================= -->
<footer class="reveal">
  <div class="divider-flourish" style="margin-bottom:26px;">
    <span class="line"></span>
    <svg viewBox="0 0 24 24" fill="none" stroke="#B08D57" stroke-width="1.2"><path d="M12 3c2 3 2 6 0 9-2-3-2-6 0-9Z"/><path d="M12 12c3 1 5 3 5 6-3 0-5-2-5-5Z"/><path d="M12 12c-3 1-5 3-5 6 3 0 5-2 5-5Z"/></svg>
    <span class="line"></span>
  </div>
  <p class="script">With love and gratitude</p>
  <p>Your presence is the greatest gift we could ask for. We cannot wait to celebrate this beautiful new beginning surrounded by the people who mean the most to us.</p>
  <p class="signature script">Ritu &amp; Akarsh</p>
  <p class="footer-fine">6 November 2026 · Bengaluru</p>
</footer>

<!-- music toggle -->
<button class="music-toggle" id="musicToggle" aria-label="Toggle background music">
  <svg viewBox="0 0 24 24" stroke-width="1.6" id="musicIcon">
    <path class="bar" d="M6 15v4" stroke-linecap="round"/>
    <path class="bar" d="M12 11v8" stroke-linecap="round"/>
    <path class="bar" d="M18 13v6" stroke-linecap="round"/>
  </svg>
</button>

<script>
(function(){
  /* ---------------- countdown ---------------- */
  var target = new Date("2026-11-06T11:00:00+05:30").getTime();
  function updateCountdown(){
    var now = Date.now();
    var diff = Math.max(0, target - now);
    var d = Math.floor(diff/(1000*60*60*24));
    var h = Math.floor((diff/(1000*60*60))%24);
    var m = Math.floor((diff/(1000*60))%60);
    var s = Math.floor((diff/1000)%60);
    document.getElementById('cd-days').textContent = String(d).padStart(2,'0');
    document.getElementById('cd-hours').textContent = String(h).padStart(2,'0');
    document.getElementById('cd-mins').textContent = String(m).padStart(2,'0');
    document.getElementById('cd-secs').textContent = String(s).padStart(2,'0');
  }
  updateCountdown();
  setInterval(updateCountdown, 1000);

  /* ---------------- scroll reveal ---------------- */
  var reveals = document.querySelectorAll('.reveal');
  var io = new IntersectionObserver(function(entries){
    entries.forEach(function(e){
      if(e.isIntersecting){ e.target.classList.add('is-visible'); }
    });
  }, {threshold:0.15});
  reveals.forEach(function(el){ io.observe(el); });

  /* ---------------- parallax hero bg ---------------- */
  var heroBg = document.getElementById('heroBg');
  var reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  if(!reduceMotion){
    window.addEventListener('scroll', function(){
      var y = window.scrollY;
      heroBg.style.transform = 'translateY(' + (y*0.25) + 'px)';
    }, {passive:true});
  }

  /* ---------------- floating petals & sparkles ---------------- */
  var fx = document.getElementById('fx-layer');
  var petalColors = ['#E3AFB4','#F3DCDD','#D8B98A'];
  function makePetal(){
    var p = document.createElement('div');
    p.className = 'petal';
    var size = 8 + Math.random()*10;
    p.style.left = Math.random()*100 + 'vw';
    p.style.width = size + 'px';
    p.style.height = (size*0.75) + 'px';
    p.style.background = petalColors[Math.floor(Math.random()*petalColors.length)];
    p.style.borderRadius = '0% 60% 0% 60%';
    p.style.setProperty('--drift', (Math.random()*160-80) + 'px');
    var dur = 9 + Math.random()*8;
    p.style.animationDuration = dur + 's';
    p.style.animationDelay = (Math.random()*6) + 's';
    fx.appendChild(p);
    setTimeout(function(){ p.remove(); }, (dur+6)*1000);
  }
  function makeSparkle(){
    var s = document.createElement('div');
    s.className = 'sparkle';
    s.style.left = Math.random()*100 + 'vw';
    s.style.top = Math.random()*100 + 'vh';
    s.style.animationDelay = (Math.random()*3) + 's';
    fx.appendChild(s);
    setTimeout(function(){ s.remove(); }, 4000);
  }
  if(!reduceMotion){
    for(var i=0;i<8;i++){ setTimeout(makePetal, i*700); }
    setInterval(makePetal, 1600);
    for(var j=0;j<18;j++){ makeSparkle(); }
    setInterval(makeSparkle, 500);
  }

  /* ---------------- ambient background music (generated, no external file) ---------------- */
  var audioCtx = null, masterGain = null, isPlaying = false, nodes = [];
  function startAmbience(){
    if(!audioCtx){ audioCtx = new (window.AudioContext||window.webkitAudioContext)(); }
    masterGain = audioCtx.createGain();
    masterGain.gain.value = 0;
    masterGain.connect(audioCtx.destination);
    var freqs = [261.6, 329.6, 392.0]; // soft C major triad
    freqs.forEach(function(f, idx){
      var osc = audioCtx.createOscillator();
      osc.type = 'sine';
      osc.frequency.value = f;
      var g = audioCtx.createGain();
      g.gain.value = 0.16;
      var lfo = audioCtx.createOscillator();
      lfo.frequency.value = 0.08 + idx*0.02;
      var lfoGain = audioCtx.createGain();
      lfoGain.gain.value = 0.06;
      lfo.connect(lfoGain);
      lfoGain.connect(g.gain);
      osc.connect(g);
      g.connect(masterGain);
      osc.start(); lfo.start();
      nodes.push(osc, lfo);
    });
    masterGain.gain.linearRampToValueAtTime(0.22, audioCtx.currentTime + 2);
  }
  function stopAmbience(){
    if(masterGain){ masterGain.gain.linearRampToValueAtTime(0, audioCtx.currentTime + 1); }
    setTimeout(function(){
      nodes.forEach(function(n){ try{ n.stop(); }catch(e){} });
      nodes = [];
    }, 1100);
  }
  var toggleBtn = document.getElementById('musicToggle');
  toggleBtn.addEventListener('click', function(){
    isPlaying = !isPlaying;
    toggleBtn.classList.toggle('playing', isPlaying);
    if(isPlaying){ startAmbience(); } else { stopAmbience(); }
  });
})();
</script>
</body>
</html>
