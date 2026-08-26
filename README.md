<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nirikshan — The Desk Light That Catches Delays Before They Happen</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;600;700;800&family=Mukta:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --maroon:#3D0C11;
    --maroon-soft:#4E1319;
    --red:#B3282D;
    --red-deep:#8F1E22;
    --peach:#F4C7A1;
    --peach-soft:#FBE4CC;
    --ivory:#FFF8F0;
    --gold:#C9922A;
    --green:#2E7D5B;
    --text:#2B1A17;
    --text-soft:#6B4A42;
  }
  *{ box-sizing:border-box; margin:0; padding:0; }
  html{ scroll-behavior:smooth; }
  body{
    font-family:'Mukta', sans-serif;
    background:var(--ivory);
    color:var(--text);
    line-height:1.55;
    -webkit-font-smoothing:antialiased;
  }
  @media (prefers-reduced-motion: reduce){
    *{ animation-duration:0.001ms !important; animation-iteration-count:1 !important; transition-duration:0.001ms !important; }
  }
  a{ color:inherit; }
  ul{ list-style:none; }
  .wrap{ max-width:1120px; margin:0 auto; padding:0 32px; }
  h1,h2,h3{ font-family:'Baloo 2', sans-serif; font-weight:700; letter-spacing:-0.01em; }
  .eyebrow{ font-family:'IBM Plex Mono', monospace; font-size:12.5px; letter-spacing:0.12em; text-transform:uppercase; }
  nav{ position:sticky; top:0; z-index:50; background:rgba(61,12,17,0.95); backdrop-filter:blur(8px); border-bottom:1px solid rgba(244,199,161,0.15); }
  nav .wrap{ display:flex; align-items:center; justify-content:space-between; height:68px; }
  .brand{ display:flex; align-items:center; gap:10px; color:var(--peach-soft); font-family:'Baloo 2', sans-serif; font-weight:700; font-size:20px; }
  .brand .diya{ width:16px; height:16px; border-radius:50%; background:radial-gradient(circle at 35% 30%, #FFE7B8, var(--gold)); box-shadow:0 0 12px 3px rgba(201,146,42,0.7); animation:flicker 2.4s ease-in-out infinite; }
  @keyframes flicker{ 0%,100%{ box-shadow:0 0 12px 3px rgba(201,146,42,0.7); } 50%{ box-shadow:0 0 16px 5px rgba(201,146,42,0.9); } }
  .navlinks{ display:flex; gap:30px; }
  .navlinks a{ color:var(--peach); text-decoration:none; font-size:14px; font-weight:600; transition:color 0.2s ease; }
  .navlinks a:hover{ color:#FFF; }
  .navlinks a:focus-visible{ outline:2px solid var(--gold); outline-offset:4px; border-radius:2px; }
  @media (max-width:820px){ .navlinks{ display:none; } }
  .hero{
    background:
      radial-gradient(circle at 15% 20%, rgba(201,146,42,0.10), transparent 40%),
      radial-gradient(ellipse 800px 500px at 85% 90%, rgba(244,199,161,0.14), transparent 60%),
      linear-gradient(160deg, var(--maroon) 0%, var(--maroon-soft) 100%);
    color:var(--peach-soft); padding:64px 0 60px; position:relative; overflow:hidden;
  }
  .story-banner{ max-width:640px; margin:0 auto 46px; text-align:center; background:rgba(244,199,161,0.07); border:1px solid rgba(244,199,161,0.16); border-radius:14px; padding:20px 26px; }
  .story-banner p{ font-size:15px; color:var(--peach); line-height:1.7; }
  .story-banner b{ color:#FFF6EA; }
  .hero-grid{ display:grid; grid-template-columns:1.1fr 0.9fr; gap:56px; align-items:center; position:relative; }
  @media (max-width:900px){ .hero-grid{ grid-template-columns:1fr; } }
  .hero .eyebrow{ color:var(--gold); margin-bottom:18px; display:block; }
  .hero h1{ font-size:clamp(34px, 4.8vw, 54px); line-height:1.1; color:#FFF6EA; }
  .hero h1 em{ font-style:normal; color:var(--peach); }
  .hero p.lede{ margin-top:22px; font-size:18px; color:var(--peach); max-width:460px; line-height:1.65; }
 .hero-ctas{ margin-top:36px; display:flex; gap:16px; flex-wrap:wrap; }
  .btn{ font-family:'Mukta', sans-serif; font-weight:700; font-size:14.5px; padding:14px 28px; border-radius:30px; text-decoration:none; display:inline-block; cursor:pointer; border:1px solid transparent; transition:transform 0.15s ease, background 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease; }
  .btn:hover{ transform:translateY(-2px); }
  .btn:focus-visible{ outline:2px solid var(--gold); outline-offset:3px; }
  .btn-primary{ background:var(--gold); color:var(--maroon); box-shadow:0 8px 24px -8px rgba(201,146,42,0.6); }
  .btn-primary:hover{ background:#DDA742; }
  .btn-ghost{ background:transparent; color:var(--peach-soft); border-color:rgba(244,199,161,0.4); }
  .btn-ghost:hover{ border-color:#FFF; }
  .device-stage{ display:flex; justify-content:center; }
  .diya-device{ width:250px; background:linear-gradient(180deg, #4A1219, #35090D); border-radius:22px; padding:30px 26px 26px; box-shadow:0 40px 80px -20px rgba(0,0,0,0.65), inset 0 1px 0 rgba(255,255,255,0.06); border:1px solid rgba(244,199,161,0.18); }
  .diya-label{ font-family:'IBM Plex Mono', monospace; font-size:10.5px; letter-spacing:0.1em; text-transform:uppercase; color:var(--peach); margin-bottom:18px; display:flex; justify-content:space-between; }
  .diya-light{ width:100%; aspect-ratio:1; border-radius:50%; margin:0 auto 22px; background:radial-gradient(circle at 35% 30%, #FFE0C4, var(--red)); box-shadow:0 0 0 8px rgba(179,40,45,0.1), 0 0 55px 8px rgba(179,40,45,0.65); animation:pulse-diya 1.1s ease-in-out infinite; }
  @keyframes pulse-diya{ 0%,100%{ transform:scale(1); box-shadow:0 0 0 8px rgba(179,40,45,0.1), 0 0 55px 8px rgba(179,40,45,0.65); } 50%{ transform:scale(1.06); box-shadow:0 0 0 16px rgba(179,40,45,0.18), 0 0 72px 14px rgba(179,40,45,0.85); } }
  .diya-msg{ font-family:'IBM Plex Mono', monospace; font-size:12px; color:#FFF6EA; text-align:center; line-height:1.55; }
  .diya-msg .tag{ color:var(--peach); display:block; margin-bottom:5px; font-size:10.5px; }
  .diya-foot{ margin-top:18px; padding-top:14px; border-top:1px solid rgba(244,199,161,0.12); display:flex; justify-content:space-between; font-family:'IBM Plex Mono', monospace; font-size:10px; color:var(--peach); letter-spacing:0.05em; }
  .trustbar{ background:var(--ivory); padding:36px 0; border-bottom:1px solid var(--peach); }
  .trust-row{ display:flex; justify-content:space-between; gap:24px; flex-wrap:wrap; }
  .trust-item{ display:flex; align-items:center; gap:10px; flex:1; min-width:200px; }
  .trust-item svg{ width:22px; height:22px; stroke:var(--red); flex-shrink:0; }
  .trust-item span{ font-size:13.5px; font-weight:600; color:var(--text-soft); }
  section{ padding:100px 0; }
  .section-head{ max-width:640px; margin-bottom:56px; }
  .section-head.center{ margin:0 auto 56px; text-align:center; }
  .section-head .eyebrow{ color:var(--red); margin-bottom:14px; }
  .section-head h2{ font-size:clamp(28px, 3.4vw, 40px); line-height:1.15; color:var(--maroon); }  .section-head p{ margin-top:16px; color:var(--text-soft); font-size:16px; max-width:560px; }
  .section-head.center p{ margin-left:auto; margin-right:auto; }
  .problem-grid{ display:grid; grid-template-columns:repeat(3, 1fr); gap:24px; }
  @media (max-width:800px){ .problem-grid{ grid-template-columns:1fr; } }
  .problem-card{ background:var(--peach-soft); border-radius:16px; padding:36px 30px; border:1px solid rgba(179,40,45,0.08); transition:transform 0.25s ease, box-shadow 0.25s ease; }.problem-card:hover{ transform:translateY(-4px); box-shadow:0 20px 40px -20px rgba(179,40,45,0.35); }
  .problem-icon{ width:48px; height:48px; border-radius:50%; background:var(--red); display:flex; align-items:center; justify-content:center; margin-bottom:20px; }
  .problem-icon svg{ width:22px; height:22px; stroke:#FFF6EA; }
  .problem-card h3{ font-size:19px; margin-bottom:10px; color:var(--maroon); }
  .problem-card p{ color:var(--text-soft); font-size:14.5px; }
  .solution{ background:var(--peach-soft); }
  .solution-grid{ display:grid; grid-template-columns:1fr 1fr; gap:56px; align-items:center; }
  @media (max-width:880px){ .solution-grid{ grid-template-columns:1fr; } }
  .solution-copy p{ color:var(--text-soft); font-size:15.5px; margin-bottom:16px; line-height:1.7; }
  .solution-copy p b{ color:var(--maroon); }
  .solution-visual{ background:var(--ivory); border-radius:20px; padding:36px; box-shadow:0 30px 60px -30px rgba(179,40,45,0.3); }
  .solution-step{ display:flex; gap:16px; align-items:flex-start; padding:16px 0; border-bottom:1px solid var(--peach); }
  .solution-step:last-child{ border-bottom:none; }
  .solution-step-num{ width:32px; height:32px; border-radius:50%; background:var(--red); color:#FFF6EA; display:flex; align-items:center; justify-content:center; font-family:'Baloo 2', sans-serif; font-weight:700; font-size:14px; flex-shrink:0; }
  .solution-step h4{ font-size:15px; color:var(--maroon); font-weight:700; margin-bottom:4px; }
  .solution-step p{ font-size:13.5px; color:var(--text-soft); }
  .stats{ background:linear-gradient(135deg, var(--peach-soft), var(--peach)); padding:0; }
  .stats-inner{ padding:64px 0; }
  .stats-row{ display:grid; grid-template-columns:repeat(3, 1fr); gap:24px; }
  @media (max-width:700px){ .stats-row{ grid-template-columns:1fr; } }
  .stat-cell{ background:var(--ivory); border-radius:16px; padding:36px 28px; text-align:center; box-shadow:0 20px 40px -24px rgba(61,12,17,0.25); }
  .stat-num{ font-family:'Baloo 2', sans-serif; font-weight:800; font-size:46px; color:var(--red); }
  .stat-label{ margin-top:8px; font-size:13.5px; color:var(--text-soft); }
  .stat-note{ text-align:center; margin-top:20px; font-size:12px; color:var(--text-soft); font-style:italic; }
  .sms{ background:var(--ivory); }
  .sms-grid{ display:grid; grid-template-columns:0.9fr 1.1fr; gap:56px; align-items:center; }
  @media (max-width:880px){ .sms-grid{ grid-template-columns:1fr; } }
  .phone-mock{ background:var(--maroon); border-radius:32px; padding:18px; max-width:280px; margin:0 auto; box-shadow:0 30px 60px -20px rgba(61,12,17,0.4); }
  .phone-screen{ background:var(--ivory); border-radius:20px; padding:20px 16px; }
  .sms-bubble{ background:var(--peach-soft); border-radius:12px; padding:14px 16px; margin-bottom:10px; font-size:12.5px; color:var(--text); line-height:1.5; }
  .sms-bubble b{ color:var(--red); }
  .sms-bubble.confirm{ background:#DDEFE4; }
  .sms-bubble.confirm b{ color:var(--green); }
  .sms-copy ul{ margin-top:18px; }
  .sms-copy li{ display:flex; gap:12px; margin-bottom:14px; font-size:14.5px; color:var(--text-soft); align-items:flex-start; }
  .sms-copy li svg{ width:18px; height:18px; stroke:var(--red); flex-shrink:0; margin-top:2px; }
  .how{ background:var(--peach-soft); }
  .how-row{ display:grid; grid-template-columns:repeat(3, 1fr); gap:28px; }
  @media (max-width:820px){ .how-row{ grid-template-columns:1fr; } }
  .how-step{ background:var(--ivory); border-radius:16px; padding:36px 30px; position:relative; transition:transform 0.25s ease; }
  .how-step:hover{ transform:translateY(-4px); }
  .step-num{ width:46px; height:46px; border-radius:50%; display:flex; align-items:center; justify-content:center; margin-bottom:20px; background:var(--maroon); color:var(--peach-soft); font-family:'Baloo 2', sans-serif; font-weight:700; font-size:18px; }
  .how-step h3{ font-size:18px; margin-bottom:10px; color:var(--maroon); }
  .how-step p{ color:var(--text-soft); font-size:14.5px; }
  .diff{ background:linear-gradient(180deg, var(--maroon-soft), var(--maroon)); color:var(--peach-soft); }
  .diff .section-head .eyebrow{ color:var(--gold); }
  .diff .section-head h2{ color:#FFF6EA; }
  .diff .section-head p{ color:var(--peach); }
  .diff-grid{ display:grid; grid-template-columns:repeat(3, 1fr); gap:28px; }
  @media (max-width:840px){ .diff-grid{ grid-template-columns:1fr; } }
  .diff-card{ background:rgba(244,199,161,0.06); border:1px solid rgba(244,199,161,0.14); border-radius:16px; padding:34px 28px; }
  .diff-swatch{ width:44px; height:44px; border-radius:50%; margin-bottom:22px; }
  .diff-swatch.beat{ background:var(--red); animation:beat 1s ease-in-out infinite; }
  .diff-swatch.memory{ background:var(--gold); }
  .diff-swatch.thanks{ background:var(--peach); }
  @keyframes beat{ 0%,100%{ transform:scale(1); } 30%{ transform:scale(1.2); } 45%{ transform:scale(1); } }
  .diff-card h3{ font-size:19px; color:#FFF6EA; font-weight:700; margin-bottom:10px; }
  .diff-card p{ color:var(--peach); font-size:14.5px; line-height:1.6; }
  .testimonial{ background:var(--ivory); text-align:center; }
  .quote-card{ max-width:680px; margin:0 auto; background:var(--peach-soft); border-radius:20px; padding:52px 44px; box-shadow:0 30px 60px -30px rgba(179,40,45,0.3); }
  .quote-mark{ font-family:'Baloo 2', sans-serif; font-size:68px; color:var(--red); line-height:1; margin-bottom:6px; opacity:0.5; }
  .quote-card p{ font-size:19px; color:var(--maroon); line-height:1.65; font-weight:500; }
  .quote-attrib{ margin-top:24px; font-size:14px; color:var(--text-soft); }
  .quote-attrib b{ color:var(--red); }
  .quote-disclaimer{ margin-top:14px; font-size:11.5px; color:var(--text-soft); font-style:italic; }
  .faq{ background:var(--peach-soft); }
  .faq-item{ background:var(--ivory); border-radius:14px; margin-bottom:14px; overflow:hidden; border:1px solid rgba(179,40,45,0.1); }
  .faq-q{ width:100%; text-align:left; background:none; border:none; cursor:pointer; padding:24px 28px; font-family:'Mukta', sans-serif; font-weight:600; font-size:16px; color:var(--maroon); display:flex; justify-content:space-between; align-items:center; }
  .faq-q:focus-visible{ outline:2px solid var(--red); outline-offset:-2px; }
  .faq-icon{ font-size:22px; color:var(--red); transition:transform 0.25s ease; flex-shrink:0; margin-left:16px; }
  .faq-item.open .faq-icon{ transform:rotate(45deg); }
  .faq-a{ max-height:0; overflow:hidden; transition:max-height 0.3s ease; }
  .faq-a p{ padding:0 28px 24px; color:var(--text-soft); font-size:14.5px; }
  .team{ background:var(--ivory); text-align:center; }
  .team-row{ display:flex; justify-content:center; gap:20px; flex-wrap:wrap; margin-top:36px; }
  .team-chip{ display:flex; align-items:center; gap:10px; background:var(--peach-soft); border-radius:30px; padding:8px 20px 8px 8px; transition:transform 0.2s ease; }  .team-chip:hover{ transform:translateY(-3px); }
  .team-initial{ width:38px; height:38px; border-radius:50%; background:var(--red); color:#FFF6EA; display:flex; align-items:center; justify-content:center; font-family:'Baloo 2', sans-serif; font-weight:700; font-size:14px; }
  .team-chip span{ font-size:14px; font-weight:600; color:var(--maroon); }
  .cta{ background:radial-gradient(circle at 80% 20%, rgba(201,146,42,0.12), transparent 45%), linear-gradient(180deg, var(--maroon), var(--maroon-soft)); padding:110px 0 120px; }
  .cta-grid{ display:grid; grid-template-columns:1fr 1fr; gap:56px; align-items:center; }
  @media (max-width:880px){ .cta-grid{ grid-template-columns:1fr; } }
  .cta .eyebrow{ color:var(--gold); }
  .cta h2{ font-size:clamp(28px, 3.6vw, 40px); line-height:1.18; color:#FFF6EA; margin:16px 0 18px; }
  .cta p.sub{ color:var(--peach); font-size:15.5px; max-width:460px; }
  .cta-form{ background:var(--ivory); border-radius:18px; padding:32px; box-shadow:0 30px 60px -20px rgba(0,0,0,0.4); }
  .cta-form label{ font-size:12.5px; font-weight:700; color:var(--maroon); display:block; margin-bottom:6px; }
  .cta-form input, .cta-form textarea{ width:100%; padding:12px 14px; border-radius:8px; border:1px solid var(--peach); font-family:'Mukta', sans-serif; font-size:14px; color:var(--text); margin-bottom:16px; background:var(--peach-soft); }
  .cta-form textarea{ resize:vertical; min-height:80px; }
  .cta-form .btn-primary{ width:100%; text-align:center; border:none; }
  footer{ background:var(--maroon); color:var(--peach); padding:32px 0; font-size:13px; border-top:1px solid rgba(244,199,161,0.15); }
  footer .wrap{ display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:12px; }
  footer .brand{ font-size:15px; }
</style>
</head>
<body>
<nav>
  <div class="wrap">
    <div class="brand"><span class="diya"></span>Nirikshan</div>
    <div class="navlinks">
      <a href="#problem">Problem</a>
      <a href="#solution">Solution</a>
      <a href="#how">How It Works</a>
      <a href="#faq">FAQ</a>
      <a href="#pilot">Contact</a>
    </div>
  </div>
</nav>
<header class="hero">
  <div class="wrap">
    <div class="story-banner">
      <p><b>Ramesh has been waiting 12 days</b> for his ration card. Somewhere between "Verification" and "Approval," his file went quiet. No one told him why. No one at the office noticed either — until we asked: what if the file itself could speak up before it went quiet?</p>
    </div>
    <div class="hero-grid">
      <div>
        <span class="eyebrow">Industrial Hackathon 2026</span>
        <h1>A small light that warns <em>before</em> a file gets late.</h1><p class="lede">Nirikshan sits on the desk, not on a screen — watching every request move through your office, and speaking up the moment one needs attention.</p>
        <div class="hero-ctas">
          <a href="#solution" class="btn btn-primary">See the solution</a>
          <a href="#pilot" class="btn btn-ghost">Request a pilot</a>
        </div>
      </div>
      <div class="device-stage">
        <div class="diya-device">
          <div class="diya-label"><span>DESK 04</span><span>LIVE</span></div>
          <div class="diya-light"></div>
          <div class="diya-msg">
            <span class="tag">Ramesh K. — Ration Card</span>
            Stuck 2 days at Verification. Escalate now.
          </div>
          <div class="diya-foot"><span>STAGE: VERIFICATION</span><span>SLA: 82% USED</span></div>
        </div>
      </div>
    </div>
  </div>
</header>
<section class="trustbar">
  <div class="wrap trust-row">
    <div class="trust-item"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="11" width="18" height="10" rx="2"></rect><path d="M7 11V7a5 5 0 0 1 10 0v4"></path></svg><span>No citizen data stored beyond request status</span></div>
    <div class="trust-item"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2 2 7l10 5 10-5-10-5Z"></path><path d="M2 17l10 5 10-5M2 12l10 5 10-5"></path></svg><span>Works with your existing paper files</span></div>
    <div class="trust-item"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"></circle><path d="M12 7v5l3 3"></path></svg><span>Real-time alerts, not next-day reports</span></div>
    <div class="trust-item"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"></path></svg><span>Simple rules staff can question and trust</span></div>
  </div>
</section>
<section class="problem" id="problem">
  <div class="wrap">
    <div class="section-head">
      <span class="eyebrow">The problem</span>
      <h2>A file doesn't complain. A citizen does — weeks later.</h2>
      <p>Every day, offices handle requests that matter to real people. Delays are usually noticed only after the damage is done.</p>
    </div>
    <div class="problem-grid">
      <div class="problem-card">
        <div class="problem-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"></circle><path d="M12 7v5l3 3"></path></svg></div>
        <h3>Delays surface too late</h3>
        <p>Most tracking happens after a request has already missed its deadline.</p>
      </div>
      <div class="problem-card">
        <div class="problem-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2 2 7l10 5 10-5-10-5Z"></path><path d="M2 17l10 5 10-5M2 12l10 5 10-5"></path></svg></div>
        <h3>No one to po
