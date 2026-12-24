<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#050713" />
  <meta name="description" content="COSMIC UNIVERSE — an interactive journey through planets, stars, galaxies and space missions." />
  <title>COSMIC UNIVERSE — Journey Beyond Earth</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
*{box-sizing:border-box;margin:0;padding:0}html{scroll-behavior:smooth}body{background:#050713;color:#f4f5fb;font-family:"DM Sans",sans-serif;overflow-x:hidden}a{color:inherit;text-decoration:none}.ambient{position:fixed;width:480px;height:480px;border-radius:50%;filter:blur(130px);opacity:.13;pointer-events:none;z-index:-1}.ambient-one{background:#6044ff;top:10%;left:-300px}.ambient-two{background:#1688d8;right:-300px;top:55%}.topbar{height:82px;padding:0 7.5%;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #ffffff12;position:absolute;top:0;left:0;width:100%;z-index:10;background:#050713aa;backdrop-filter:blur(18px)}.brand{font:700 15px "Space Grotesk";letter-spacing:1.2px;display:flex;align-items:center;gap:8px}.brand>span:last-child{color:#a6a9bb;font-weight:400}.brand-mark{color:#9b8aff;font-size:23px}nav{display:flex;gap:34px}nav a{font-size:12px;color:#9297ad;transition:.25s}nav a:hover,nav a.active{color:#fff}.top-cta{font-size:12px;border:1px solid #ffffff30;border-radius:30px;padding:12px 18px}.top-cta span{color:#a99bff;margin-left:12px}.menu-toggle{display:none;background:none;border:0;color:white;font-size:23px}.section{padding:125px 9%}.hero{min-height:760px;padding-top:185px;display:flex;align-items:center;position:relative;overflow:hidden}.hero-copy{width:54%;z-index:2}.eyebrow{font-size:10px;letter-spacing:2.2px;color:#9d9fb6;font-weight:700}.live-dot{display:inline-block;width:7px;height:7px;border-radius:50%;background:#8d7aff;box-shadow:0 0 12px #8d7aff;margin-right:9px}.hero h1{font:700 clamp(55px,7.2vw,100px)/.98 "Space Grotesk";letter-spacing:-5px;margin:28px 0}.hero h1 em,.section-heading h2 em,.facts-banner h2 em{font-style:normal;color:#9d8cff}.period{color:#5ad7e8}.hero-lead{max-width:455px;color:#9da2b8;line-height:1.8;font-size:14px}.hero-actions{display:flex;align-items:center;gap:28px;margin-top:34px}.button{display:inline-flex;align-items:center;gap:22px;padding:15px 20px;border-radius:5px;font-size:12px;font-weight:700}.button-primary{background:#8c78ff;color:#080817;box-shadow:0 8px 35px #7863ff35}.button-primary span{font-size:17px}.text-link{font-size:11px;color:#b5b7c8}.text-link span{color:#9d8cff;margin-left:8px}.hero-stats{display:flex;gap:48px;margin-top:72px}.hero-stats div{display:flex;flex-direction:column;gap:5px}.hero-stats strong{font:600 24px "Space Grotesk"}.hero-stats span{font-size:8px;letter-spacing:1.5px;color:#737a94}.hero-art{position:absolute;right:3%;top:16%;width:49%;height:590px}.hero-planet{position:absolute;width:min(34vw,430px);height:min(34vw,430px);border-radius:50%;top:70px;left:12%;background:radial-gradient(circle at 32% 27%,#a6d5f6 0,#4a8cb9 10%,#19345f 38%,#10152e 66%,#050713 76%);box-shadow:inset -45px -20px 80px #02030b,0 0 90px #3e5aab33}.hero-planet:before{content:"";position:absolute;inset:0;border-radius:50%;background:repeating-linear-gradient(165deg,transparent 0 28px,#b6d5e322 30px 34px,transparent 39px 58px);filter:blur(4px);opacity:.65}.orbit{position:absolute;border:1px solid #9b9cff30;border-radius:50%;transform:rotate(-24deg)}.orbit-a{width:112%;height:42%;top:32%;left:-6%}.orbit-b{width:95%;height:66%;top:20%;left:3%;transform:rotate(55deg)}.hero-moon{position:absolute;width:35px;height:35px;border-radius:50%;background:radial-gradient(circle at 30% 25%,#d5d4e4,#555a7b 60%,#20243e);top:75%;left:82%;box-shadow:0 0 22px #9da5ff66}.planet-label{position:absolute;font-size:9px;letter-spacing:2px;color:#9299b6;line-height:1.7}.planet-label b{color:#e9eaff}.label-top{right:5%;top:12%}.label-bottom{left:2%;bottom:10%}.hero-coordinate{position:absolute;right:2%;bottom:9%;font-size:8px;line-height:1.8;letter-spacing:1.5px;color:#727994;text-align:right}.scroll-cue{position:absolute;bottom:35px;left:9%;font-size:8px;letter-spacing:2px;color:#6f758e;display:flex;align-items:center;gap:12px}.scroll-cue span{height:1px;width:36px;background:#8d7aff}.section-heading{display:flex;justify-content:space-between;align-items:end;margin-bottom:48px;gap:35px}.section-heading h2{font:600 clamp(32px,4vw,51px) "Space Grotesk";letter-spacing:-2px;margin-top:14px}.section-heading>p{max-width:330px;color:#9298ae;font-size:12px;line-height:1.8}.space-stage{height:510px;border:1px solid #ffffff18;border-radius:8px;background:radial-gradient(ellipse at center,#121631 0,#080b1a 58%,#050713 100%);position:relative;overflow:hidden}#universeCanvas{position:absolute;inset:0}#universeCanvas canvas{display:block;width:100%;height:100%}.stage-top,.stage-bottom{position:absolute;left:25px;right:25px;display:flex;justify-content:space-between;pointer-events:none}.stage-top{top:22px;font-size:8px;letter-spacing:1.6px;color:#9ca2bc}.stage-top span:last-child{color:#737b99}.stage-bottom{bottom:22px;align-items:end}.object-info{max-width:360px}.info-kicker{font-size:8px;letter-spacing:2px;color:#858ba7}.object-info h3{font:600 22px "Space Grotesk";margin:7px 0}.object-info p{font-size:11px;color:#9298ae}.stage-controls{display:flex;gap:9px;pointer-events:auto}.round-control{width:38px;height:38px;border-radius:50%;border:1px solid #ffffff35;background:#0d1024;color:#d9dcf2;cursor:pointer;font-size:17px;transition:.2s}.round-control:hover{background:#8c78ff;color:#080817}.stage-hint{position:absolute;right:25px;top:50%;font-size:8px;letter-spacing:1px;color:#737b99;writing-mode:vertical-rl}.object-legend{display:flex;gap:28px;margin-top:18px;font-size:8px;letter-spacing:1.3px;color:#747b95}.legend-dot{display:inline-block;width:6px;height:6px;border-radius:50%;margin-right:7px}.blue{background:#60c8ff}.purple{background:#a18aff}.gold{background:#e9b978}.solar{padding-top:100px}.planet-layout{display:grid;grid-template-columns:1fr 1fr;gap:9%;align-items:center;min-height:390px}.planet-visual{height:360px;display:grid;place-items:center;position:relative;overflow:hidden}.planet-halo{position:absolute;width:310px;height:310px;border-radius:50%;background:radial-gradient(circle,#7c67ff18,transparent 68%)}.planet-render{width:245px;height:245px;border-radius:50%;position:relative;z-index:1;background:radial-gradient(circle at 30% 25%,#b8b9c4,#686d7e 30%,#2a2d40 70%,#101222);box-shadow:inset -30px -15px 55px #050713,0 0 70px #8375ff22;transition:background .4s}.planet-index{position:absolute;bottom:12px;left:8%;font:500 11px "Space Grotesk";letter-spacing:2px;color:#777e99}.planet-details h3{font:600 55px "Space Grotesk";letter-spacing:-2px;margin:10px 0}.planet-details>p{color:#999fb5;font-size:13px;line-height:1.8;max-width:440px}.planet-facts{display:flex;gap:35px;margin:35px 0}.planet-facts div{display:flex;flex-direction:column;gap:8px}.planet-facts span{font-size:8px;letter-spacing:1.4px;color:#737b95}.planet-facts b{font-size:12px;font-weight:500}.planet-nav{display:flex;align-items:center;gap:16px}.planet-dots{display:flex;gap:7px}.planet-dots button{width:5px;height:5px;border:0;border-radius:50%;background:#424861;cursor:pointer}.planet-dots button.active{background:#9d8cff;box-shadow:0 0 9px #9d8cff}.discovery-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}.discovery-card{border:1px solid #ffffff16;border-radius:7px;overflow:hidden;background:#0a0d1c;transition:.3s}.discovery-card:hover{transform:translateY(-6px);border-color:#9d8cff55}.card-number{font-size:8px;letter-spacing:1.8px;color:#969bb1;padding:18px 18px 0}.galaxy-art,.nebula-art,.exoplanet-art{height:205px;margin:10px 12px 0;border-radius:4px;overflow:hidden;position:relative}.galaxy-art{background:radial-gradient(ellipse at center,#f3d8ff 0 1%,#a879da 3%,#48346f 10%,#172044 27%,transparent 55%),radial-gradient(ellipse at 52% 48%,#8e7bd7,#17172f 50%,#080b1b 72%)}.galaxy-art:after{content:"";position:absolute;width:140%;height:18px;top:48%;left:-20%;transform:rotate(-25deg);background:linear-gradient(90deg,transparent,#c9a9ff99,#fff,#b27bff99,transparent);filter:blur(8px)}.nebula-art{background:radial-gradient(ellipse at 35% 55%,#f1a0ba99,transparent 30%),radial-gradient(ellipse at 70% 40%,#6652c8aa,transparent 38%),radial-gradient(ellipse at 50% 50%,#193b6a,#090d20 70%)}.nebula-art:before{content:"";position:absolute;inset:0;background:repeating-radial-gradient(ellipse at 50% 50%,transparent 0 15px,#b68bff12 18px 25px);filter:blur(5px)}.exoplanet-art{background:radial-gradient(circle at 52% 50%,#f1c08b 0 20%,#a75d5b 22%,#31234c 42%,transparent 43%),radial-gradient(ellipse at center,#1d355c,#090d1d 70%)}.exoplanet-art:after{content:"";position:absolute;width:90%;height:35%;border:1px solid #e7c4aa88;border-radius:50%;top:35%;left:5%;transform:rotate(-18deg)}.card-copy{padding:19px}.card-copy h3{font:600 20px "Space Grotesk"}.card-copy p{font-size:11px;line-height:1.7;color:#9298ae;margin:9px 0 17px}.card-copy a{font-size:10px;color:#a99bff}.missions{padding-top:95px}.mission-list{border-top:1px solid #ffffff20}.mission-row{display:grid;grid-template-columns:170px 1fr 30px;align-items:center;padding:24px 10px;border-bottom:1px solid #ffffff20;transition:.2s}.mission-row:hover{background:#ffffff06;padding-left:18px}.mission-tag{font-size:8px;letter-spacing:1.5px;color:#9e91ff}.mission-row h3{font:500 18px "Space Grotesk"}.mission-row p{font-size:11px;color:#878ea7;margin-top:6px}.mission-arrow{font-size:19px;color:#9d8cff;text-align:right}.facts{padding-top:75px;padding-bottom:100px}.facts-banner{min-height:340px;padding:55px 7%;background:linear-gradient(105deg,#11152d,#17132d 55%,#101326);border:1px solid #ffffff16;border-radius:8px;position:relative;overflow:hidden}.facts-banner h2{font:600 46px/1.08 "Space Grotesk";letter-spacing:-2px;margin:18px 0}.facts-banner p{max-width:420px;color:#a0a5bb;font-size:12px;line-height:1.8;margin-bottom:22px}.button-outline{border:1px solid #ffffff40;padding:12px 16px}.facts-orb{position:absolute;width:280px;height:280px;border-radius:50%;right:10%;top:35px;background:radial-gradient(circle at 30% 28%,#f0d9ff,#8a72d8 20%,#31366b 52%,#0b1027 72%);box-shadow:inset -35px -15px 50px #080b1b,0 0 90px #8d78ff22}footer{padding:28px 9%;border-top:1px solid #ffffff18;display:flex;align-items:center;justify-content:space-between}footer p,footer>span{font-size:8px;letter-spacing:1.5px;color:#777e96}@media(max-width:850px){.topbar{padding:0 5%}.topbar nav{gap:17px}.section{padding-left:6%;padding-right:6%}.hero{min-height:700px}.hero-copy{width:60%}.hero-art{right:-9%;width:55%;opacity:.8}.hero h1{font-size:70px}.section-heading{align-items:start;flex-direction:column;gap:15px}.section-heading>p{max-width:500px}.planet-layout{gap:4%}.planet-visual{height:310px}.planet-render{width:210px;height:210px}.facts-orb{right:-8%;opacity:.55}}@media(max-width:620px){.topbar{height:68px}.menu-toggle{display:block;order:3}.top-cta{display:none}nav{display:none;position:absolute;top:68px;left:0;width:100%;padding:20px 6%;background:#090c1d;flex-direction:column;gap:20px;border-bottom:1px solid #ffffff20}nav.open{display:flex}.hero{padding-top:140px;min-height:770px;align-items:flex-start}.hero-copy{width:100%}.hero h1{font-size:clamp(52px,14vw,75px);letter-spacing:-3px;margin:22px 0}.hero-lead{max-width:360px;font-size:13px}.hero-actions{gap:16px;flex-wrap:wrap}.text-link{font-size:10px}.hero-stats{margin-top:40px;gap:35px}.hero-art{top:400px;right:-4%;width:90%;height:350px;opacity:.65}.hero-planet{width:250px;height:250px;left:25%;top:30px}.orbit-a{top:40%;height:50%}.orbit-b{top:22%;height:75%}.planet-label{display:none}.hero-coordinate{bottom:0}.scroll-cue{bottom:18px}.section{padding:85px 6%}.section-heading h2{font-size:36px}.space-stage{height:430px}.stage-top{left:15px;right:15px;font-size:7px}.stage-top span:last-child{max-width:120px;text-align:right}.stage-bottom{left:15px;right:15px;bottom:17px}.stage-hint{right:12px}.object-info p{max-width:210px;line-height:1.5}.object-legend{gap:12px;flex-wrap:wrap;font-size:7px}.planet-layout{grid-template-columns:1fr;gap:20px}.planet-visual{height:260px}.planet-render{width:190px;height:190px}.planet-details h3{font-size:45px}.planet-facts{gap:20px;justify-content:space-between}.planet-facts b{font-size:10px}.discovery-grid{grid-template-columns:1fr;gap:14px}.galaxy-art,.nebula-art,.exoplanet-art{height:190px}.mission-row{grid-template-columns:100px 1fr 20px;gap:10px;padding:20px 4px}.mission-row h3{font-size:14px}.mission-row p{font-size:10px;line-height:1.5}.mission-tag{font-size:7px;line-height:1.5}.facts-banner{padding:38px 25px;min-height:370px}.facts-banner h2{font-size:38px}.facts-orb{width:160px;height:160px;right:-40px;top:190px;opacity:.35}footer{padding:25px 6%;gap:12px;flex-wrap:wrap}footer p{display:none}}
</style>
</head>
<body>
  <div class="ambient ambient-one"></div><div class="ambient ambient-two"></div>
  <header class="topbar">
    <a class="brand" href="#home"><span class="brand-mark">✦</span> COSMIC<span>UNIVERSE</span></a>
    <button class="menu-toggle" id="menuToggle" aria-label="Toggle navigation">☰</button>
    <nav id="mainNav">
      <a href="#home" class="nav-link active">Home</a>
      <a href="#explorer" class="nav-link">Explorer</a>
      <a href="#solar-system" class="nav-link">Solar system</a>
      <a href="#discover" class="nav-link">Discover</a>
      <a href="#missions" class="nav-link">Missions</a>
    </nav>
    <a class="top-cta" href="#explorer">Explore space <span>↗</span></a>
  </header>

  <main>
    <section class="hero section" id="home">
      <div class="hero-copy">
        <div class="eyebrow"><span class="live-dot"></span> AN INTERACTIVE SPACE EXPERIENCE</div>
        <h1>THE UNIVERSE<br>IS <em>YOURS</em><span class="period">.</span></h1>
        <p class="hero-lead">Look beyond the familiar. Explore distant worlds, extraordinary galaxies and the wonders that make our universe infinite.</p>
        <div class="hero-actions">
          <a class="button button-primary" href="#explorer">Begin exploration <span>↗</span></a>
          <a class="text-link" href="#solar-system">Discover the solar system <span>→</span></a>
        </div>
        <div class="hero-stats">
          <div><strong>8</strong><span>PLANETS</span></div>
          <div><strong>∞</strong><span>WONDERS</span></div>
          <div><strong>1</strong><span>UNIVERSE</span></div>
        </div>
      </div>
      <div class="hero-art">
        <div class="orbit orbit-a"></div><div class="orbit orbit-b"></div>
        <div class="hero-planet"></div><div class="hero-moon"></div>
        <div class="planet-label label-top">UNKNOWN<br><b>WORLDS</b></div>
        <div class="planet-label label-bottom">DISCOVER<br><b>THE INFINITE</b></div>
        <div class="hero-coordinate">18° 32' 04" N<br>UNIVERSE / 001</div>
      </div>
      <div class="scroll-cue"><span></span> SCROLL TO EXPLORE</div>
    </section>

    <section class="explorer section" id="explorer">
      <div class="section-heading">
        <div><div class="eyebrow">01 / INTERACTIVE EXPERIENCE</div><h2>Explore the <em>unknown.</em></h2></div>
        <p>Move through a miniature star field. Drag to look around, scroll to zoom, and select a world to learn more.</p>
      </div>
      <div class="space-stage">
        <div id="universeCanvas" aria-label="Interactive 3D star field"></div>
        <div class="stage-top"><span><i class="live-dot"></i> LIVE UNIVERSE VIEW</span><span>DRAG TO ROTATE · SCROLL TO ZOOM</span></div>
        <div class="stage-bottom">
          <div class="object-info"><span class="info-kicker">SELECTED OBJECT</span><h3 id="objectName">The Blue Planet</h3><p id="objectDescription">A world waiting to be discovered.</p></div>
          <div class="stage-controls"><button id="resetView" class="round-control" aria-label="Reset view">↺</button><button id="toggleSpin" class="round-control" aria-label="Toggle rotation">Ⅱ</button></div>
        </div>
        <div class="stage-hint">✦ Select a glowing object</div>
      </div>
      <div class="object-legend"><span><i class="legend-dot blue"></i> PLANETS</span><span><i class="legend-dot purple"></i> STARS</span><span><i class="legend-dot gold"></i> CELESTIAL OBJECTS</span></div>
    </section>

    <section class="solar section" id="solar-system">
      <div class="section-heading">
        <div><div class="eyebrow">02 / OUR COSMIC NEIGHBOURHOOD</div><h2>Meet our <em>solar system.</em></h2></div>
        <p>Eight planets orbit our star, each with its own character, atmosphere and story.</p>
      </div>
      <div class="planet-layout">
        <div class="planet-visual"><div class="planet-halo"></div><div class="planet-render" id="planetRender"></div><span class="planet-index" id="planetIndex">01 / 08</span></div>
        <div class="planet-details">
          <div class="eyebrow" id="planetType">TERRESTRIAL PLANET</div>
          <h3 id="planetName">Mercury</h3>
          <p id="planetText">The smallest planet in our solar system and the closest to the Sun. Its surface is covered with craters.</p>
          <div class="planet-facts"><div><span>DIAMETER</span><b id="planetDiameter">4,879 km</b></div><div><span>DAY LENGTH</span><b id="planetDay">58.6 Earth days</b></div><div><span>MOONS</span><b id="planetMoons">0</b></div></div>
          <div class="planet-nav"><button id="prevPlanet" class="round-control" aria-label="Previous planet">←</button><div class="planet-dots" id="planetDots"></div><button id="nextPlanet" class="round-control" aria-label="Next planet">→</button></div>
        </div>
      </div>
    </section>

    <section class="discover section" id="discover">
      <div class="section-heading">
        <div><div class="eyebrow">03 / BEYOND OUR SOLAR SYSTEM</div><h2>More to <em>discover.</em></h2></div>
        <p>From vast galaxies to colourful nebulae, space is full of beautiful mysteries.</p>
      </div>
      <div class="discovery-grid">
        <article class="discovery-card galaxy-card"><div class="card-number">01 — GALAXIES</div><div class="galaxy-art"></div><div class="card-copy"><h3>Islands of stars.</h3><p>Billions of stars, gas and dust held together by gravity.</p><a href="https://science.nasa.gov/universe/galaxies/" target="_blank" rel="noopener">Explore galaxies ↗</a></div></article>
        <article class="discovery-card nebula-card"><div class="card-number">02 — NEBULAE</div><div class="nebula-art"></div><div class="card-copy"><h3>Cosmic nurseries.</h3><p>Vast clouds of gas and dust where stars can form.</p><a href="https://science.nasa.gov/universe/nebulae/" target="_blank" rel="noopener">Explore nebulae ↗</a></div></article>
        <article class="discovery-card exoplanet-card"><div class="card-number">03 — EXOPLANETS</div><div class="exoplanet-art"></div><div class="card-copy"><h3>Worlds elsewhere.</h3><p>Planets that orbit stars beyond our Sun.</p><a href="https://science.nasa.gov/exoplanets/" target="_blank" rel="noopener">Explore exoplanets ↗</a></div></article>
      </div>
    </section>

    <section class="missions section" id="missions">
      <div class="section-heading">
        <div><div class="eyebrow">04 / HUMANITY IN SPACE</div><h2>Mission <em>log.</em></h2></div>
        <p>Robotic explorers help us understand the planets, moons and distant reaches of space.</p>
      </div>
      <div class="mission-list">
        <a class="mission-row" href="https://science.nasa.gov/mission/james-webb-space-telescope/" target="_blank" rel="noopener"><span class="mission-tag">TELESCOPE</span><div><h3>James Webb Space Telescope</h3><p>Observing the universe in infrared light.</p></div><span class="mission-arrow">↗</span></a>
        <a class="mission-row" href="https://science.nasa.gov/mission/mars-perseverance/" target="_blank" rel="noopener"><span class="mission-tag">MARS ROVER</span><div><h3>Mars Perseverance</h3><p>Exploring an ancient lake environment on Mars.</p></div><span class="mission-arrow">↗</span></a>
        <a class="mission-row" href="https://science.nasa.gov/mission/europa-clipper/" target="_blank" rel="noopener"><span class="mission-tag">PLANETARY SCIENCE</span><div><h3>Europa Clipper</h3><p>Investigating Jupiter's ocean-bearing moon Europa.</p></div><span class="mission-arrow">↗</span></a>
      </div>
    </section>

    <section class="facts section">
      <div class="facts-banner"><div class="eyebrow">A LITTLE PERSPECTIVE</div><h2>Space is bigger<br>than <em>we imagine.</em></h2><p>The observable universe is about 93 billion light-years across. And that's only the part we can observe.</p><a class="button button-outline" href="https://science.nasa.gov/universe/" target="_blank" rel="noopener">Keep discovering ↗</a><div class="facts-orb"></div></div>
    </section>
  </main>
  <footer><a class="brand" href="#home"><span class="brand-mark">✦</span> COSMIC<span>UNIVERSE</span></a><p>JOURNEY BEYOND EARTH.</p><span>Made for curious minds · 2026</span></footer>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
  <script>
const planets = [
 {name:"Mercury",type:"TERRESTRIAL PLANET",text:"The smallest planet in our solar system and the closest to the Sun. Its surface is covered with craters.",diameter:"4,879 km",day:"58.6 Earth days",moons:"0",color:["#d5d2c7","#777b83","#25283a"],texture:"radial-gradient(circle at 30% 25%,#d8d2c3,#88888b 28%,#44495b 60%,#15192c)"},
 {name:"Venus",type:"TERRESTRIAL PLANET",text:"A world wrapped in thick clouds. Venus has an extremely hot surface and rotates in the opposite direction to most planets.",diameter:"12,104 km",day:"243 Earth days",moons:"0",color:["#ffe0a0","#b97a46","#38213a"],texture:"radial-gradient(circle at 30% 25%,#ffe0ad,#c78b54 32%,#81513e 60%,#25172d)"},
 {name:"Earth",type:"TERRESTRIAL PLANET",text:"Our home planet. Liquid water covers most of its surface, and it is currently the only world known to support life.",diameter:"12,742 km",day:"23.9 hours",moons:"1",texture:"radial-gradient(circle at 30% 25%,#b4e9ff,#388dc0 27%,#1f6a58 43%,#18365c 65%,#10152b)"},
 {name:"Mars",type:"TERRESTRIAL PLANET",text:"The Red Planet has giant volcanoes, ancient river valleys and polar ice caps. Robotic explorers study its past and present.",diameter:"6,779 km",day:"24.6 hours",moons:"2",texture:"radial-gradient(circle at 30% 25%,#ffbf91,#c45e43 35%,#79382f 65%,#25172d)"},
 {name:"Jupiter",type:"GAS GIANT",text:"The largest planet in our solar system. Its colourful cloud bands include the famous Great Red Spot, a giant storm.",diameter:"139,820 km",day:"9.9 hours",moons:"95+",texture:"repeating-linear-gradient(170deg,#d9b68c 0 12px,#9d6c52 14px 24px,#e5c9a0 27px 36px,#785044 39px 47px)"},
 {name:"Saturn",type:"GAS GIANT",text:"A gas giant surrounded by a spectacular system of icy rings made from countless pieces of ice and rock.",diameter:"116,460 km",day:"10.7 hours",moons:"146",texture:"radial-gradient(circle at 30% 25%,#f5dfac,#c3a36d 40%,#80634e 72%,#252036)"},
 {name:"Uranus",type:"ICE GIANT",text:"An ice giant with a blue-green atmosphere. It rotates on its side, giving it unusual and extreme seasons.",diameter:"50,724 km",day:"17.2 hours",moons:"28",texture:"radial-gradient(circle at 30% 25%,#d5ffff,#7bc9d4 35%,#3b8ca8 70%,#13233c)"},
 {name:"Neptune",type:"ICE GIANT",text:"A distant, deep-blue world with powerful winds and dynamic weather. It takes about 165 Earth years to orbit the Sun.",diameter:"49,244 km",day:"16.1 hours",moons:"16",texture:"radial-gradient(circle at 30% 25%,#9bbcff,#416bdb 34%,#20358e 70%,#10132f)"}
];
let planetIndex=0;
const $=id=>document.getElementById(id);
function showPlanet(index){planetIndex=(index+planets.length)%planets.length;const p=planets[planetIndex];$("planetName").textContent=p.name;$("planetType").textContent=p.type;$("planetText").textContent=p.text;$("planetDiameter").textContent=p.diameter;$("planetDay").textContent=p.day;$("planetMoons").textContent=p.moons;$("planetIndex").textContent=String(planetIndex+1).padStart(2,"0")+" / 08";$("planetRender").style.background=p.texture;$("planetDots").innerHTML=planets.map((_,i)=>`<button aria-label="Show ${planets[i].name}" class="${i===planetIndex?"active":""}" data-index="${i}"></button>`).join("");$("planetDots").querySelectorAll("button").forEach(b=>b.addEventListener("click",()=>showPlanet(+b.dataset.index)));if(window.gsap)gsap.fromTo("#planetRender",{scale:.88,opacity:.6},{scale:1,opacity:1,duration:.5,ease:"power2.out"});}
$("prevPlanet").addEventListener("click",()=>showPlanet(planetIndex-1));$("nextPlanet").addEventListener("click",()=>showPlanet(planetIndex+1));showPlanet(0);
$("menuToggle").addEventListener("click",()=>$("mainNav").classList.toggle("open"));document.querySelectorAll(".nav-link").forEach(a=>a.addEventListener("click",()=>{$("mainNav").classList.remove("open");document.querySelectorAll(".nav-link").forEach(n=>n.classList.remove("active"));a.classList.add("active")}));

// Interactive Three.js star field. If WebGL is unavailable, the surrounding interface remains usable.
(function initUniverse(){
 const host=$("universeCanvas");if(!host||!window.THREE){host.innerHTML='<div class="fallback-space">Your browser does not support this 3D view. The planet guide below is still available.</div>';return;}
 let scene,camera,renderer,group,raycaster,mouse,objects=[],dragging=false,spinning=true,lastX=0,lastY=0;
 try{
  scene=new THREE.Scene();camera=new THREE.PerspectiveCamera(55,host.clientWidth/host.clientHeight,.1,1000);camera.position.set(0,0,22);
  renderer=new THREE.WebGLRenderer({alpha:true,antialias:true});renderer.setPixelRatio(Math.min(devicePixelRatio,2));renderer.setSize(host.clientWidth,host.clientHeight);host.appendChild(renderer.domElement);
  group=new THREE.Group();scene.add(group);scene.add(new THREE.AmbientLight(0x9aa8ff,1.1));
  const light=new THREE.PointLight(0xffffff,2.5);light.position.set(5,8,12);scene.add(light);
  const starGeo=new THREE.BufferGeometry(),starPos=[];for(let i=0;i<1600;i++){starPos.push((Math.random()-.5)*90,(Math.random()-.5)*55,(Math.random()-.5)*65);}starGeo.setAttribute("position",new THREE.Float32BufferAttribute(starPos,3));const stars=new THREE.Points(starGeo,new THREE.PointsMaterial({color:0xb9c5ff,size:.075,transparent:true,opacity:.8}));scene.add(stars);
  const palette=[0x54bce9,0x9b79ff,0xe6b36f,0x66d5c2,0xd68cff,0xff9e82];
  const names=["The Blue Planet","Violet Giant","Amber World","Emerald Moon","Stellar Beacon","Crimson Planet"];
  const descriptions=["A luminous blue world drifting through the cosmic dark.","A distant giant glowing with violet light.","A warm-coloured world surrounded by a field of stars.","A quiet emerald world in a far-off system.","A brilliant star illuminating the deep universe.","A red world with a mysterious atmosphere."];
  for(let i=0;i<6;i++){const geo=new THREE.SphereGeometry(i===0?1.35:.55+Math.random()*.28,32,32);const mat=new THREE.MeshStandardMaterial({color:palette[i],roughness:.72,metalness:.08,emissive:palette[i],emissiveIntensity:.13});const mesh=new THREE.Mesh(geo,mat);const angle=i/6*Math.PI*2;mesh.position.set(Math.cos(angle)*7,Math.sin(angle)*3.2,(Math.random()-.5)*3);mesh.userData={name:names[i],description:descriptions[i]};group.add(mesh);objects.push(mesh);const glow=new THREE.Mesh(new THREE.SphereGeometry(i===0?1.65:.78,20,20),new THREE.MeshBasicMaterial({color:palette[i],transparent:true,opacity:.07}));glow.position.copy(mesh.position);group.add(glow);}
  raycaster=new THREE.Raycaster();mouse=new THREE.Vector2();
  renderer.domElement.addEventListener("pointerdown",e=>{dragging=true;lastX=e.clientX;lastY=e.clientY;renderer.domElement.setPointerCapture(e.pointerId)});renderer.domElement.addEventListener("pointermove",e=>{if(dragging){group.rotation.y+=(e.clientX-lastX)*.006;group.rotation.x+=(e.clientY-lastY)*.004;lastX=e.clientX;lastY=e.clientY;}});renderer.domElement.addEventListener("pointerup",()=>dragging=false);renderer.domElement.addEventListener("pointercancel",()=>dragging=false);
  renderer.domElement.addEventListener("click",e=>{const r=renderer.domElement.getBoundingClientRect();mouse.x=((e.clientX-r.left)/r.width)*2-1;mouse.y=-((e.clientY-r.top)/r.height)*2+1;raycaster.setFromCamera(mouse,camera);const hit=raycaster.intersectObjects(objects)[0];if(hit){$("objectName").textContent=hit.object.userData.name;$("objectDescription").textContent=hit.object.userData.description;}});
  renderer.domElement.addEventListener("wheel",e=>{camera.position.z=Math.max(12,Math.min(36,camera.position.z+e.deltaY*.018));},{passive:true});
  $("resetView").addEventListener("click",()=>{group.rotation.set(0,0,0);camera.position.set(0,0,22);});$("toggleSpin").addEventListener("click",()=>{spinning=!spinning;$("toggleSpin").textContent=spinning?"Ⅱ":"▶";});
  function resize(){const w=host.clientWidth,h=host.clientHeight;camera.aspect=w/h;camera.updateProjectionMatrix();renderer.setSize(w,h);}window.addEventListener("resize",resize);
  function animate(){requestAnimationFrame(animate);if(spinning&&!dragging)group.rotation.y+=.0018;renderer.render(scene,camera);}animate();
 }catch(err){host.innerHTML='<div class="fallback-space">3D view could not start on this device. Try opening the site in an updated browser with WebGL enabled.</div>';}
})();
</script>
</body>
</html>