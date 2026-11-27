<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#10110f">
<meta name="description" content="NUVIO — Grow beyond today. A personal growth experience built around habits, goals, focus and community.">
<title>NUVIO — Grow Beyond Today</title>
<style>
:root{--bg:#10110f;--panel:#191b18;--text:#f5f6f2;--muted:#a9ada4;--lime:#b7f34a;--line:#30342d}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--text);font-family:Arial,Helvetica,sans-serif;line-height:1.6}
a{color:inherit;text-decoration:none}.wrap{width:min(1100px,92%);margin:auto}
header{height:76px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--line)}
.logo{font-size:1.6rem;font-weight:900;letter-spacing:2px}.logo span{color:var(--lime)}
nav{display:flex;gap:24px;color:var(--muted);font-size:.94rem}.nav-actions{display:flex;gap:10px;align-items:center}
button,.btn{border:1px solid var(--line);background:transparent;color:var(--text);padding:10px 15px;border-radius:10px;font-weight:700;cursor:pointer}
.btn.primary{background:var(--lime);border-color:var(--lime);color:#11150b}
.hero{padding:90px 0 75px;display:grid;grid-template-columns:1.15fr .85fr;gap:45px;align-items:center}
.eyebrow{color:var(--lime);font-size:.82rem;letter-spacing:2px;font-weight:800;text-transform:uppercase}
h1{font-size:clamp(3rem,7vw,5.7rem);line-height:.98;letter-spacing:-3px;margin:18px 0}
h1 span{color:var(--lime)}.lead{color:var(--muted);font-size:1.15rem;max-width:590px}
.actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:28px}
.note{color:var(--muted);font-size:.83rem;margin-top:15px}
.preview{background:linear-gradient(145deg,#22271d,#151713);border:1px solid #39412e;border-radius:28px;padding:24px;box-shadow:0 25px 70px #0008}
.phone{max-width:310px;margin:auto;background:#0b0c0a;border:1px solid #454b3b;border-radius:28px;padding:18px}
.phone-top{display:flex;justify-content:space-between;color:var(--muted);font-size:.8rem}
.greeting{margin:25px 0 5px;font-size:1.3rem;font-weight:800}.sub{color:var(--muted);font-size:.85rem}
.progress{height:9px;background:#34382f;border-radius:9px;margin:15px 0}.progress i{display:block;width:68%;height:100%;background:var(--lime);border-radius:9px}
.statrow{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:18px 0}.stat{background:#1c2018;border:1px solid #30372a;border-radius:14px;padding:13px}.stat b{display:block;font-size:1.3rem;color:var(--lime)}
.task{padding:12px;border:1px solid #30372a;border-radius:12px;margin-top:9px;font-size:.9rem}.dot{color:var(--lime);margin-right:7px}
section{padding:70px 0;border-top:1px solid var(--line)}.section-title{font-size:2.2rem;line-height:1.1;margin:0 0 12px}.section-copy{color:var(--muted);max-width:650px;margin-bottom:30px}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.card{background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:23px}.card .icon{font-size:1.5rem;color:var(--lime)}.card h3{margin:12px 0 5px}.card p{margin:0;color:var(--muted);font-size:.94rem}
.statement{background:var(--lime);color:#11150b;border-radius:22px;padding:35px;display:flex;justify-content:space-between;gap:20px;align-items:center}.statement h2{font-size:2rem;line-height:1.1;margin:0}.statement p{margin:8px 0 0;max-width:550px}
footer{padding:30px 0;color:var(--muted);font-size:.88rem;display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap}
[dir=rtl] body{text-align:right}[dir=rtl] nav{direction:rtl}
@media(max-width:760px){nav{display:none}.hero{grid-template-columns:1fr;padding:60px 0}.preview{max-width:440px;width:100%;margin:auto}.cards{grid-template-columns:1fr}.statement{display:block}.statement .btn{display:inline-block;margin-top:18px}h1{letter-spacing:-1.5px}}
</style>
</head>
<body>
<div class="wrap">
<header>
  <a class="logo" href="#">NUVIO<span>.</span></a>
  <nav><a href="#about" data-en="About" data-ar="عن NUVIO">About</a><a href="#features" data-en="Features" data-ar="المميزات">Features</a><a href="#community" data-en="Community" data-ar="المجتمع">Community</a></nav>
  <div class="nav-actions"><button id="lang" type="button">العربية</button><a class="btn primary" href="https://github.com/Soulja249/NUVIO/releases/latest" data-en="Download" data-ar="تحميل التطبيق">Download</a></div>
</header>

<main>
<section class="hero" style="border:0">
  <div>
    <div class="eyebrow" data-en="PERSONAL GROWTH, REIMAGINED" data-ar="نموك الشخصي بصورة جديدة">PERSONAL GROWTH, REIMAGINED</div>
    <h1 data-en="GROW BEYOND <span>TODAY.</span>" data-ar="تجاوز <span>حدود اليوم.</span>">GROW BEYOND <span>TODAY.</span></h1>
    <p class="lead" data-en="Your goals are more than checkboxes. NUVIO is a space to build habits, stay focused, track your journey and grow alongside a community." data-ar="أهدافك أكبر من مجرد قائمة مهام. NUVIO مساحة لبناء العادات، والتركيز، ومتابعة رحلتك، والنمو مع مجتمع يشجعك.">Your goals are more than checkboxes. NUVIO is a space to build habits, stay focused, track your journey and grow alongside a community.</p>
    <div class="actions"><a class="btn primary" href="https://github.com/Soulja249/NUVIO/releases/latest" data-en="Get NUVIO for Android" data-ar="حمّل NUVIO للأندرويد">Get NUVIO for Android</a><a class="btn" href="#features" data-en="Explore features" data-ar="اكتشف المميزات">Explore features</a></div>
    <p class="note" data-en="Android app · Version 1.0.0" data-ar="تطبيق أندرويد · الإصدار 1.0.0">Android app · Version 1.0.0</p>
  </div>
  <div class="preview" aria-label="Illustrative NUVIO app preview">
    <div class="phone">
      <div class="phone-top"><span>NUVIO.</span><span>● ● ●</span></div>
      <div class="greeting" data-en="Your journey continues." data-ar="رحلتك مستمرة.">Your journey continues.</div>
      <div class="sub" data-en="Small steps. Real progress." data-ar="خطوات صغيرة. تقدم حقيقي.">Small steps. Real progress.</div>
      <div class="progress"><i></i></div>
      <div class="sub" data-en="TODAY'S PROGRESS" data-ar="إنجاز اليوم">TODAY'S PROGRESS</div>
      <div class="statrow"><div class="stat"><b>68%</b><span data-en="Daily progress" data-ar="التقدم اليومي">Daily progress</span></div><div class="stat"><b>07</b><span data-en="Day streak" data-ar="أيام الاستمرار">Day streak</span></div></div>
      <div class="task"><span class="dot">●</span><span data-en="Build a better habit" data-ar="ابنِ عادة أفضل">Build a better habit</span></div>
      <div class="task"><span class="dot">●</span><span data-en="Make time to focus" data-ar="خصص وقتاً للتركيز">Make time to focus</span></div>
      <div class="task"><span class="dot">○</span><span data-en="Reflect on your day" data-ar="راجع يومك">Reflect on your day</span></div>
    </div>
  </div>
</section>

<section id="about">
  <div class="eyebrow" data-en="MORE THAN A TASK APP" data-ar="أكثر من مجرد تطبيق مهام">MORE THAN A TASK APP</div>
  <h2 class="section-title" data-en="A journey that grows with you." data-ar="رحلة تتطور معك.">A journey that grows with you.</h2>
  <p class="section-copy" data-en="NUVIO brings your personal growth journey into one place — helping you turn intentions into consistent action, one day at a time." data-ar="يجمع NUVIO رحلة تطورك الشخصي في مكان واحد، ويساعدك على تحويل النوايا إلى أفعال مستمرة، يوماً بعد يوم.">NUVIO brings your personal growth journey into one place — helping you turn intentions into consistent action, one day at a time.</p>
</section>

<section id="features">
  <div class="eyebrow" data-en="BUILT FOR YOUR JOURNEY" data-ar="مصمم لرحلتك">BUILT FOR YOUR JOURNEY</div>
  <h2 class="section-title" data-en="Tools for meaningful progress." data-ar="أدوات لتقدم حقيقي.">Tools for meaningful progress.</h2>
  <p class="section-copy" data-en="A connected experience for your goals, routines, focus and personal milestones." data-ar="تجربة مترابطة لأهدافك وعاداتك وتركيزك ومحطات تقدمك.">A connected experience for your goals, routines, focus and personal milestones.</p>
  <div class="cards">
    <article class="card"><div class="icon">◎</div><h3 data-en="My Journey" data-ar="رحلتي">My Journey</h3><p data-en="Keep your habits, goals, journal and challenges together, and see your progress over time." data-ar="اجمع عاداتك وأهدافك ومذكراتك وتحدياتك، وتابع تقدمك مع الوقت.">Keep your habits, goals, journal and challenges together, and see your progress over time.</p></article>
    <article class="card"><div class="icon">◷</div><h3 data-en="Focus" data-ar="التركيز">Focus</h3><p data-en="Make room for deep work with focused sessions and progress insights." data-ar="خصص وقتاً للعمل بتركيز، وتابع جلساتك وإحصاءات تقدمك.">Make room for deep work with focused sessions and progress insights.</p></article>
    <article class="card"><div class="icon">✦</div><h3 data-en="Your Companion" data-ar="رفيقك">Your Companion</h3><p data-en="A virtual companion that evolves with your journey, celebrates milestones and encourages you to keep going." data-ar="شخصية افتراضية تتطور مع رحلتك، وتحتفل بإنجازاتك وتشجعك على الاستمرار.">A virtual companion that evolves with your journey, celebrates milestones and encourages you to keep going.</p></article>
    <article class="card" id="community"><div class="icon">⌘</div><h3 data-en="Community" data-ar="المجتمع">Community</h3><p data-en="Connect with people, share progress and take on challenges together." data-ar="تواصل مع الآخرين، وشارك تقدمك، وخض التحديات معهم.">Connect with people, share progress and take on challenges together.</p></article>
    <article class="card"><div class="icon">↗</div><h3 data-en="Achievements" data-ar="الإنجازات">Achievements</h3><p data-en="Celebrate consistency through milestones, experience points, levels and badges." data-ar="احتفل باستمرارك عبر الإنجازات والنقاط والمستويات والشارات.">Celebrate consistency through milestones, experience points, levels and badges.</p></article>
    <article class="card"><div class="icon">文</div><h3 data-en="Arabic & English" data-ar="العربية والإنجليزية">Arabic & English</h3><p data-en="A bilingual experience designed to make personal growth more accessible." data-ar="تجربة باللغتين العربية والإنجليزية لتكون رحلة التطور أقرب إليك.">A bilingual experience designed to make personal growth more accessible.</p></article>
  </div>
</section>

<section>
  <div class="statement">
    <div><h2 data-en="Your next chapter starts today." data-ar="فصلك الجديد يبدأ اليوم.">Your next chapter starts today.</h2><p data-en="Progress is not about being perfect. It is about showing up, learning and continuing." data-ar="التقدم لا يعني أن تكون مثالياً؛ بل أن تلتزم، وتتعلم، وتواصل الطريق.">Progress is not about being perfect. It is about showing up, learning and continuing.</p></div>
    <a class="btn" style="background:#11150b;color:#b7f34a;border-color:#11150b" href="https://github.com/Soulja249/NUVIO/releases/latest" data-en="Download NUVIO" data-ar="حمّل NUVIO">Download NUVIO</a>
  </div>
</section>
</main>
<footer><span>© 2026 NUVIO. GROW BEYOND TODAY.</span><span data-en="Built for growth, one day at a time." data-ar="صُمم للنمو، يوماً بعد يوم.">Built for growth, one day at a time.</span><a href="https://github.com/Soulja249/NUVIO/releases" data-en="Release notes" data-ar="سجل الإصدارات">Release notes</a></footer>
</div>
<script>
const langButton=document.getElementById('lang');let current='en';
langButton.addEventListener('click',()=>{
 current=current==='en'?'ar':'en';
 document.documentElement.lang=current;
 document.documentElement.dir=current==='ar'?'rtl':'ltr';
 document.querySelectorAll('[data-en]').forEach(el=>{el.innerHTML=el.getAttribute('data-'+current)});
 langButton.textContent=current==='en'?'العربية':'English';
});
</script>
</body>
</html>
