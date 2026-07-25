# Night-Reels
Movie recommendation site
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Night Reels — a movie for the mood you're in</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,500;0,9..144,600;1,9..144,500&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#14121a;
    --bg-alt:#1d1a26;
    --card:#211e2b;
    --gold:#e7b24c;
    --velvet:#a32638;
    --paper:#ede3cf;
    --teal:#3a7d7a;
    --muted:#b8afc4;
    --line: rgba(237,227,207,0.14);
    --radius: 4px;
  }

  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:
      radial-gradient(ellipse 900px 500px at 20% -10%, rgba(163,38,56,0.18), transparent 60%),
      radial-gradient(ellipse 700px 500px at 100% 0%, rgba(58,125,122,0.14), transparent 55%),
      var(--bg);
    color:var(--paper);
    font-family:'Fraunces', serif;
    line-height:1.5;
  }

  h1,h2,h3, .display{
    font-family:'Bebas Neue', sans-serif;
    letter-spacing:0.04em;
    font-weight:400;
    color:var(--paper);
  }

  .mono{ font-family:'Space Mono', monospace; letter-spacing:0.02em; }

  a{color:var(--gold);}

  /* ---------- sprocket strip, the recurring motif: a reel physically advancing through the page ---------- */
  .sprocket{
    display:flex;
    gap:18px;
    padding:14px 0;
    overflow:hidden;
    justify-content:center;
    opacity:0.55;
  }
  .sprocket span{
    width:9px;height:9px;flex:none;
    border-radius:2px;
    background:var(--line);
  }

  .wrap{ max-width:1080px; margin:0 auto; padding:0 28px; }

  /* ---------- header ---------- */
  header.site{
    padding:14px 28px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    max-width:1080px;
    margin:0 auto;
  }
  .brand{ font-family:'Bebas Neue',sans-serif; font-size:1.3rem; letter-spacing:0.12em;}
  .brand span{color:var(--velvet);}
  .reel-count{ font-size:0.72rem; color:var(--muted);}

  /* ---------- hero / marquee ---------- */
  .marquee{
    position:relative;
    text-align:center;
    padding: 56px 28px 20px;
  }
  .bulbs{
    display:flex;
    justify-content:center;
    gap:10px;
    margin-bottom:22px;
    flex-wrap:wrap;
  }
  .bulbs span{
    width:7px;height:7px;border-radius:50%;
    background:var(--gold);
    box-shadow:0 0 6px 1px rgba(231,178,76,0.7);
    animation: twinkle 3.2s ease-in-out infinite;
  }
  .bulbs span:nth-child(3n){ animation-delay:0.6s; }
  .bulbs span:nth-child(5n){ animation-delay:1.4s; }
  @keyframes twinkle{
    0%,100%{opacity:0.35;}
    50%{opacity:1;}
  }
  @media (prefers-reduced-motion: reduce){
    .bulbs span{ animation:none; opacity:0.85; }
  }

  .eyebrow{
    font-family:'Space Mono',monospace;
    font-size:0.72rem;
    letter-spacing:0.22em;
    color:var(--teal);
    text-transform:uppercase;
  }
  h1.title{
    font-size:clamp(3.2rem, 11vw, 6.4rem);
    margin:6px 0 10px;
    text-transform:uppercase;
    color:var(--paper);
    text-shadow: 0 0 26px rgba(231,178,76,0.18);
  }
  .subtitle{
    max-width:480px;
    margin:0 auto;
    color:var(--muted);
    font-size:1.05rem;
    font-style:italic;
  }

  /* ---------- picker ---------- */
  .picker{ padding:34px 28px 10px; }
  .picker-group{ margin-bottom:24px; }
  .picker-label{
    font-family:'Space Mono',monospace;
    font-size:0.75rem;
    letter-spacing:0.12em;
    color:var(--muted);
    margin-bottom:10px;
    display:block;
  }
  .chips{ display:flex; flex-wrap:wrap; gap:10px; }
  .chip{
    font-family:'Space Mono',monospace;
    font-size:0.78rem;
    padding:8px 14px;
    border-radius:999px;
    border:1px solid var(--line);
    background:transparent;
    color:var(--paper);
    cursor:pointer;
    transition:all 0.15s ease;
  }
  .chip:hover{ border-color:var(--gold); }
  .chip:focus-visible{ outline:2px solid var(--gold); outline-offset:2px; }
  .chip.active{
    background:var(--gold);
    border-color:var(--gold);
    color:#1a1610;
    font-weight:700;
  }
  .chip.active.genre{
    background:var(--teal);
    border-color:var(--teal);
    color:#08201f;
  }

  .roll-row{
    display:flex;
    align-items:center;
    gap:16px;
    justify-content:center;
    margin-top:30px;
    flex-wrap:wrap;
  }
  .roll-btn{
    font-family:'Bebas Neue',sans-serif;
    font-size:1.3rem;
    letter-spacing:0.08em;
    padding:16px 38px;
    background:var(--velvet);
    color:var(--paper);
    border:none;
    border-radius:3px;
    cursor:pointer;
    box-shadow: 0 4px 0 #6d1524;
    transition: transform 0.08s ease;
  }
  .roll-btn:hover{ filter:brightness(1.08); }
  .roll-btn:active{ transform:translateY(3px); box-shadow:0 1px 0 #6d1524; }
  .roll-btn:focus-visible{ outline:2px solid var(--gold); outline-offset:3px; }
  .clear-btn{
    background:none;border:none;color:var(--muted);
    font-family:'Space Mono',monospace; font-size:0.78rem;
    text-decoration:underline; cursor:pointer;
  }

  /* ---------- reveal (ticket stub) ---------- */
  .reveal-zone{ padding:8px 28px 10px; min-height:40px; }
  .stub{
    max-width:640px;
    margin:26px auto 0;
    background:var(--card);
    border:1px solid var(--line);
    border-radius:8px;
    display:grid;
    grid-template-columns: 130px 1fr;
    overflow:hidden;
    animation: dealIn 0.45s cubic-bezier(.2,.8,.3,1);
  }
  @keyframes dealIn{
    from{ opacity:0; transform:translateY(10px) scale(0.98); }
    to{ opacity:1; transform:none; }
  }
  @media (prefers-reduced-motion: reduce){ .stub{animation:none;} }

  .stub-poster{
    position:relative;
    display:flex;
    align-items:flex-end;
    padding:12px;
    min-height:100%;
  }
  .stub-poster .yr{
    font-family:'Space Mono',monospace;
    font-size:0.7rem;
    color:rgba(255,255,255,0.85);
    background:rgba(0,0,0,0.35);
    padding:2px 6px;
    border-radius:3px;
  }
  .stub-body{ padding:20px 22px 20px 6px; position:relative; }
  .stub-body::before{
    content:"";
    position:absolute; left:0; top:8px; bottom:8px;
    border-left:2px dashed rgba(237,227,207,0.22);
  }
  .stub-title{ font-size:1.9rem; margin:0 0 2px; }
  .stub-meta{ font-family:'Space Mono',monospace; font-size:0.72rem; color:var(--muted); margin-bottom:10px; }
  .stub-blurb{ font-size:0.98rem; color:var(--paper); margin:0 0 14px; }
  .stub-tags{ display:flex; flex-wrap:wrap; gap:6px; margin-bottom:14px; }
  .tag{
    font-family:'Space Mono',monospace; font-size:0.66rem;
    padding:3px 8px; border-radius:999px;
    border:1px solid var(--line); color:var(--muted);
  }
  .again-btn{
    font-family:'Space Mono',monospace; font-size:0.75rem;
    background:none; border:1px solid var(--gold); color:var(--gold);
    padding:8px 14px; border-radius:999px; cursor:pointer;
  }
  .again-btn:hover{ background:var(--gold); color:#1a1610; }

  .empty-state{
    max-width:460px; margin:26px auto 0; text-align:center;
    color:var(--muted); font-style:italic; font-size:0.95rem;
  }

  /* ---------- catalog ---------- */
  .catalog{ padding:30px 28px 70px; }
  .catalog-head{
    display:flex; justify-content:space-between; align-items:center;
    gap:16px; flex-wrap:wrap; margin-bottom:20px;
  }
  .catalog-head h2{ font-size:1.6rem; text-transform:uppercase; margin:0;}
  #search{
    font-family:'Space Mono',monospace;
    background:var(--bg-alt);
    border:1px solid var(--line);
    color:var(--paper);
    padding:9px 12px;
    border-radius:4px;
    font-size:0.82rem;
    width:220px;
  }
  #search:focus-visible{ outline:2px solid var(--gold); }

  .grid{
    display:grid;
    grid-template-columns:repeat(auto-fill, minmax(150px,1fr));
    gap:16px;
  }
  .poster-card{
    border:1px solid var(--line);
    border-radius:6px;
    overflow:hidden;
    cursor:pointer;
    background:var(--card);
    transition: transform 0.12s ease, border-color 0.12s ease;
    text-align:left;
    color:inherit;
    padding:0;
  }
  .poster-card:hover{ transform:translateY(-3px); border-color:var(--gold); }
  .poster-card:focus-visible{ outline:2px solid var(--gold); }
  .poster-art{
    height:150px;
    display:flex; align-items:flex-end; padding:10px;
    position:relative;
  }
  .poster-art .py{
    font-family:'Space Mono',monospace; font-size:0.62rem; color:rgba(255,255,255,0.85);
    background:rgba(0,0,0,0.35); padding:2px 6px; border-radius:3px;
  }
  .poster-info{ padding:10px 12px 12px; }
  .poster-info .pt{ font-family:'Bebas Neue',sans-serif; font-size:1.15rem; line-height:1.05; }
  .poster-info .pg{ font-family:'Space Mono',monospace; font-size:0.62rem; color:var(--muted); margin-top:4px; }

  .poster-card.dim{ opacity:0.28; }

  .no-results{ color:var(--muted); font-style:italic; grid-column:1/-1; text-align:center; padding:30px 0;}

  /* ---------- detail panel ---------- */
  .detail{
    display:none;
    background:var(--card);
    border:1px solid var(--gold);
    border-radius:8px;
    padding:22px 24px;
    margin-bottom:22px;
    grid-template-columns:120px 1fr;
    gap:20px;
  }
  .detail.open{ display:grid; }
  .detail-poster{ height:170px; border-radius:5px; display:flex; align-items:flex-end; padding:10px;}
  .detail h3{ font-size:1.7rem; margin:0 0 4px; }
  .detail .close-detail{
    background:none;border:none;color:var(--muted);cursor:pointer;
    font-family:'Space Mono',monospace; font-size:0.7rem; text-decoration:underline;
    position:absolute; margin-left: 0;
  }
  .detail-inner{ position:relative; }

  footer{
    text-align:center; padding:30px 28px 50px;
    color:var(--muted); font-family:'Space Mono',monospace; font-size:0.72rem;
  }

  @media (max-width: 560px){
    header.site{ flex-direction:column; gap:4px; text-align:center; padding:16px 20px; }
    .stub{ grid-template-columns:1fr; }
    .stub-poster{ height:120px; }
    .stub-body::before{ display:none; }
    .detail{ grid-template-columns:1fr; }
    .detail-poster{ height:130px; }
    .catalog-head{ flex-direction:column; align-items:stretch; }
    #search{ width:100%; }
    .close-detail{ position:static !important; display:block; margin-bottom:10px; text-align:right; }
  }
</style>
</head>
<body>

<header class="site">
  <div class="brand">NIGHT<span>·</span>REELS</div>
  <div class="reel-count mono"><span id="countLabel">30</span> in the stacks</div>
</header>

<div class="sprocket" aria-hidden="true">
  <span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span>
</div>

<section class="marquee">
  <div class="bulbs" aria-hidden="true">
    <span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span>
  </div>
  <div class="eyebrow">open late, no membership required</div>
  <h1 class="title">Night Reels</h1>
  <p class="subtitle">Tell us the mood. We'll dig one out of the stacks.</p>
</section>

<section class="picker">
  <div class="wrap">
    <div class="picker-group">
      <span class="picker-label">Pick a mood (any that fit)</span>
      <div class="chips" id="moodChips"></div>
    </div>
    <div class="picker-group">
      <span class="picker-label">Pick a genre (optional)</span>
      <div class="chips" id="genreChips"></div>
    </div>
    <div class="roll-row">
      <button class="roll-btn" id="rollBtn">Roll the reel</button>
      <button class="clear-btn" id="clearBtn">Clear picks</button>
    </div>
  </div>
</section>

<div class="reveal-zone wrap" id="revealZone"></div>

<div class="sprocket" aria-hidden="true">
  <span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span>
</div>

<section class="catalog">
  <div class="wrap">
    <div class="catalog-head">
      <h2>The full stacks</h2>
      <input type="text" id="search" placeholder="Search the catalog" aria-label="Search the catalog">
    </div>

    <div class="detail" id="detail">
      <div class="detail-inner" style="display:contents;">
        <div class="detail-poster" id="detailPoster"></div>
        <div style="position:relative;">
          <button class="close-detail" id="closeDetail" style="position:absolute; top:0; right:0;">close</button>
          <h3 id="detailTitle"></h3>
          <div class="stub-meta" id="detailMeta"></div>
          <p class="stub-blurb" id="detailBlurb"></p>
          <div class="stub-tags" id="detailTags"></div>
        </div>
      </div>
    </div>

    <div class="grid" id="grid"></div>
  </div>
</section>

<footer>
  a made-up catalog for a made-up video store &mdash; picks are generated client-side, nothing is tracked
</footer>

<script>
const MOODS = ["Cozy","Adrenaline","Heartbreak","Mind-bender","Laugh-out-loud","Spooky"];
const GENRES = ["Action","Adventure","Animation","Comedy","Drama","Family","Fantasy","Horror","Musical","Mystery","Romance","Sci-Fi","Thriller"];

// six poster palettes drawn from the site's own token set, cycled across the catalog
const PALETTES = [
  "linear-gradient(160deg,#a32638,#3f0f18)",
  "linear-gradient(160deg,#3a7d7a,#0f2b2a)",
  "linear-gradient(160deg,#e7b24c,#5c3e10)",
  "linear-gradient(160deg,#5b3a8e,#211436)",
  "linear-gradient(160deg,#2a4d8f,#101b33)",
  "linear-gradient(160deg,#7a2d55,#2a0f1f)"
];

const MOVIES = [
  {t:"Mad Max: Fury Road", y:2015, rt:120, g:["Action"], m:["Adrenaline"], b:"A two-hour chase scene with a plot, and somehow also a character study."},
  {t:"Spirited Away", y:2001, rt:125, g:["Animation","Fantasy"], m:["Cozy"], b:"A kid gets lost in a bathhouse for spirits and grows up a little on the way out."},
  {t:"Parasite", y:2019, rt:132, g:["Thriller","Drama"], m:["Mind-bender"], b:"A family cons its way upstairs, and the house has other plans."},
  {t:"The Grand Budapest Hotel", y:2014, rt:99, g:["Comedy"], m:["Laugh-out-loud","Cozy"], b:"A concierge, a stolen painting, and the most symmetrical hotel in Europe."},
  {t:"Get Out", y:2017, rt:104, g:["Horror","Mystery"], m:["Spooky","Mind-bender"], b:"Meeting the parents was never going to go this badly."},
  {t:"Before Sunrise", y:1995, rt:101, g:["Romance","Drama"], m:["Heartbreak","Cozy"], b:"Two strangers get off a train in Vienna and talk until sunrise."},
  {t:"Whiplash", y:2014, rt:106, g:["Drama"], m:["Adrenaline"], b:"A drummer and a teacher who both think greatness is worth the bleeding."},
  {t:"The Princess Bride", y:1987, rt:98, g:["Adventure","Fantasy","Comedy"], m:["Laugh-out-loud","Cozy"], b:"Pirates, giants, true love, and a sword fight that knows it's funny."},
  {t:"Arrival", y:2016, rt:116, g:["Sci-Fi","Drama"], m:["Mind-bender","Heartbreak"], b:"A linguist learns to talk to aliens, and time stops behaving."},
  {t:"Knives Out", y:2019, rt:130, g:["Mystery","Comedy"], m:["Laugh-out-loud","Mind-bender"], b:"A rich man is dead, everyone had a reason, and the detective is having fun."},
  {t:"Amélie", y:2001, rt:122, g:["Romance","Comedy"], m:["Cozy"], b:"A Paris waitress starts fixing strangers' lives before her own."},
  {t:"The Shining", y:1980, rt:146, g:["Horror"], m:["Spooky"], b:"An empty hotel, a broken writer, and a hedge maze you should not enter."},
  {t:"In the Mood for Love", y:2000, rt:98, g:["Romance","Drama"], m:["Heartbreak"], b:"Two neighbors fall for each other by never quite saying so."},
  {t:"John Wick", y:2014, rt:101, g:["Action","Thriller"], m:["Adrenaline"], b:"They killed his dog. That is the entire, correct premise."},
  {t:"Little Miss Sunshine", y:2006, rt:101, g:["Comedy","Drama"], m:["Cozy","Laugh-out-loud"], b:"A family drives a dying van to a beauty pageant no one should win."},
  {t:"Interstellar", y:2014, rt:169, g:["Sci-Fi","Drama"], m:["Mind-bender","Heartbreak"], b:"A father leaves Earth to save his daughter's future, and loses time doing it."},
  {t:"My Neighbor Totoro", y:1988, rt:86, g:["Animation","Family","Fantasy"], m:["Cozy"], b:"Two sisters move to the countryside and meet the forest's landlord."},
  {t:"Se7en", y:1995, rt:127, g:["Thriller","Mystery"], m:["Spooky","Mind-bender"], b:"Seven sins, seven crime scenes, one box you don't want opened."},
  {t:"La La Land", y:2016, rt:128, g:["Musical","Romance"], m:["Heartbreak"], b:"Two people in love with their careers try to also be in love with each other."},
  {t:"Coco", y:2017, rt:105, g:["Animation","Family"], m:["Cozy","Heartbreak"], b:"A boy crosses into the land of the dead to save his family's music."},
  {t:"The Dark Knight", y:2008, rt:152, g:["Action","Thriller"], m:["Adrenaline","Mind-bender"], b:"Gotham gets a hero it can't quite stomach and a villain it can't predict."},
  {t:"Booksmart", y:2019, rt:102, g:["Comedy"], m:["Laugh-out-loud"], b:"Two straight-A best friends try to cram four years of fun into one night."},
  {t:"Eternal Sunshine of the Spotless Mind", y:2004, rt:108, g:["Romance","Sci-Fi"], m:["Mind-bender","Heartbreak"], b:"A breakup so bad he pays to have her erased from his memory."},
  {t:"Hereditary", y:2018, rt:127, g:["Horror","Drama"], m:["Spooky"], b:"A family inherits a lot more from grandma than the miniature dioramas."},
  {t:"Paddington 2", y:2017, rt:103, g:["Family","Comedy","Adventure"], m:["Cozy","Laugh-out-loud"], b:"A bear goes to prison for a crime he didn't commit, and improves the food."},
  {t:"No Country for Old Men", y:2007, rt:122, g:["Thriller","Drama"], m:["Adrenaline","Mind-bender"], b:"A hunter finds drug money in the desert, and the desert wants it back."},
  {t:"The Truman Show", y:1998, rt:103, g:["Drama","Comedy"], m:["Mind-bender"], b:"A man's entire life is a TV show, and he's the only one who doesn't know it."},
  {t:"Portrait of a Lady on Fire", y:2019, rt:122, g:["Romance","Drama"], m:["Heartbreak"], b:"A painter is hired to secretly capture the woman she's falling for."},
  {t:"Everything Everywhere All at Once", y:2022, rt:139, g:["Sci-Fi","Comedy","Action"], m:["Mind-bender","Laugh-out-loud"], b:"A laundromat owner discovers every version of her life at once, mid audit."},
  {t:"A Quiet Place", y:2018, rt:90, g:["Horror","Thriller"], m:["Adrenaline","Spooky"], b:"A family survives by never making a sound. Then someone steps on a nail."}
];

MOVIES.forEach((mv,i)=>{ mv.id=i; mv.pal=PALETTES[i%PALETTES.length]; });

let activeMoods = new Set();
let activeGenres = new Set();
let searchTerm = "";

const moodChipsEl = document.getElementById('moodChips');
const genreChipsEl = document.getElementById('genreChips');
const gridEl = document.getElementById('grid');
const countLabel = document.getElementById('countLabel');
const revealZone = document.getElementById('revealZone');

function buildChips(list, container, set, extraClass){
  list.forEach(val=>{
    const b = document.createElement('button');
    b.className = 'chip' + (extraClass? ' '+extraClass : '');
    b.textContent = val;
    b.setAttribute('aria-pressed','false');
    b.addEventListener('click', ()=>{
      if(set.has(val)){ set.delete(val); b.classList.remove('active'); b.setAttribute('aria-pressed','false'); }
      else { set.add(val); b.classList.add('active'); b.setAttribute('aria-pressed','true'); }
      renderGrid();
    });
    container.appendChild(b);
  });
}
buildChips(MOODS, moodChipsEl, activeMoods, '');
buildChips(GENRES, genreChipsEl, activeGenres, 'genre');

document.getElementById('clearBtn').addEventListener('click', ()=>{
  activeMoods.clear(); activeGenres.clear();
  document.querySelectorAll('.chip').forEach(c=>{ c.classList.remove('active'); c.setAttribute('aria-pressed','false'); });
  renderGrid();
});

function matchesFilters(mv){
  const moodOk = activeMoods.size===0 || mv.m.some(x=>activeMoods.has(x));
  const genreOk = activeGenres.size===0 || mv.g.some(x=>activeGenres.has(x));
  const searchOk = searchTerm==="" || mv.t.toLowerCase().includes(searchTerm);
  return moodOk && genreOk && searchOk;
}

function posterArt(mv, heightClass){
  const div = document.createElement('div');
  div.className = heightClass;
  div.style.background = mv.pal;
  const yr = document.createElement('span');
  yr.className = heightClass==='poster-art' ? 'py' : 'yr';
  yr.textContent = mv.y;
  div.appendChild(yr);
  return div;
}

function renderGrid(){
  gridEl.innerHTML = "";
  const visible = MOVIES.filter(matchesFilters);
  countLabel.textContent = visible.length;

  if(visible.length===0){
    const p = document.createElement('div');
    p.className = 'no-results';
    p.textContent = "Nothing matches that combo. Loosen a pick and try again.";
    gridEl.appendChild(p);
    return;
  }

  visible.forEach(mv=>{
    const card = document.createElement('button');
    card.className = 'poster-card';
    card.setAttribute('aria-label', `${mv.t}, ${mv.y}`);

    card.appendChild(posterArt(mv, 'poster-art'));

    const info = document.createElement('div');
    info.className = 'poster-info';
    const pt = document.createElement('div'); pt.className='pt'; pt.textContent = mv.t;
    const pg = document.createElement('div'); pg.className='pg'; pg.textContent = mv.g.join(' · ');
    info.appendChild(pt); info.appendChild(pg);
    card.appendChild(info);

    card.addEventListener('click', ()=>showDetail(mv));
    gridEl.appendChild(card);
  });
}

function showDetail(mv){
  const detail = document.getElementById('detail');
  document.getElementById('detailPoster').style.background = mv.pal;
  document.getElementById('detailPoster').innerHTML = `<span class="yr">${mv.y} · ${mv.rt} min</span>`;
  document.getElementById('detailTitle').textContent = mv.t;
  document.getElementById('detailMeta').textContent = mv.g.join(' · ');
  document.getElementById('detailBlurb').textContent = mv.b;
  const tagsEl = document.getElementById('detailTags');
  tagsEl.innerHTML = "";
  mv.m.forEach(mood=>{
    const s = document.createElement('span'); s.className='tag'; s.textContent = mood;
    tagsEl.appendChild(s);
  });
  detail.classList.add('open');
  detail.scrollIntoView({behavior:'smooth', block:'center'});
}
document.getElementById('closeDetail').addEventListener('click', ()=>{
  document.getElementById('detail').classList.remove('open');
});

document.getElementById('search').addEventListener('input', (e)=>{
  searchTerm = e.target.value.trim().toLowerCase();
  renderGrid();
});

function renderReveal(mv){
  revealZone.innerHTML = "";
  if(!mv){
    const p = document.createElement('p');
    p.className = 'empty-state';
    p.textContent = "Nothing matches that combo. Loosen a pick and try again.";
    revealZone.appendChild(p);
    return;
  }
  const stub = document.createElement('div');
  stub.className = 'stub';

  const posterSide = posterArt(mv, 'stub-poster');
  stub.appendChild(posterSide);

  const body = document.createElement('div');
  body.className = 'stub-body';
  body.innerHTML = `
    <h3 class="stub-title">${mv.t}</h3>
    <div class="stub-meta">${mv.y} &middot; ${mv.rt} min &middot; ${mv.g.join(', ')}</div>
    <p class="stub-blurb">${mv.b}</p>
    <div class="stub-tags">${mv.m.map(x=>`<span class="tag">${x}</span>`).join('')}</div>
    <button class="again-btn" id="againBtn">Roll again</button>
  `;
  stub.appendChild(body);
  revealZone.appendChild(stub);

  document.getElementById('againBtn').addEventListener('click', roll);
  stub.scrollIntoView({behavior:'smooth', block:'nearest'});
}

function roll(){
  const pool = MOVIES.filter(mv=>{
    const moodOk = activeMoods.size===0 || mv.m.some(x=>activeMoods.has(x));
    const genreOk = activeGenres.size===0 || mv.g.some(x=>activeGenres.has(x));
    return moodOk && genreOk;
  });
  if(pool.length===0){ renderReveal(null); return; }
  const pick = pool[Math.floor(Math.random()*pool.length)];
  renderReveal(pick);
}
document.getElementById('rollBtn').addEventListener('click', roll);

renderGrid();
</script>

</body>
</html>
