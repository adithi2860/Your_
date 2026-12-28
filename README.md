<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Adithi V Siddamal: Calculus Portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;1,600&family=Quicksand:wght@400;500;700&family=IBM+Plex+Sans:wght@400;500;700&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{--panel:#262b30;--bezel:#101316;--screen:#06120c;--ph:#d9b26f;--amber:#e08a63;--ink:#e6e3d8;--dim:#98a09a;--red:#e5483c;--blue:#5cc8ff;--line:#3a4047}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:4.5rem}
body{margin:0;color:var(--ink);font:17.5px/1.65 'IBM Plex Sans',system-ui,sans-serif;background:#1a1d21 repeating-linear-gradient(90deg,rgba(255,255,255,.012) 0 2px,transparent 2px 4px)}
h1,h2,h3,.cond{font-family:'Barlow Condensed',sans-serif;font-weight:700}
a{color:var(--blue)}
code,pre{font-family:'IBM Plex Mono',monospace}
:focus-visible{outline:3px solid var(--amber);outline-offset:2px}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
.panel{position:relative;background:var(--panel);border:1px solid var(--line);border-radius:8px;box-shadow:inset 0 1px 0 #3f464d,0 10px 0 rgba(0,0,0,.35);
 background-image:radial-gradient(circle at 14px 14px,#6b737a 0 3px,#15181b 3.5px 4.5px,transparent 5px),radial-gradient(circle at calc(100% - 14px) 14px,#6b737a 0 3px,#15181b 3.5px 4.5px,transparent 5px),radial-gradient(circle at 14px calc(100% - 14px),#6b737a 0 3px,#15181b 3.5px 4.5px,transparent 5px),radial-gradient(circle at calc(100% - 14px) calc(100% - 14px),#6b737a 0 3px,#15181b 3.5px 4.5px,transparent 5px)}
.wrap{max-width:1180px;margin:0 auto;padding:0 1.5rem}

.top{padding-top:2rem}
.hero{display:grid;grid-template-columns:1.1fr 1fr;gap:2.4rem;padding:2.6rem 2.4rem;align-items:center}
.screen{background:var(--screen);border:10px solid var(--bezel);border-radius:14px;box-shadow:inset 0 0 40px rgba(217,178,111,.12);position:relative}
.screen canvas{display:block;width:100%;height:auto}
.screen .read{position:absolute;left:12px;top:8px;font:500 .85rem 'IBM Plex Mono',monospace;color:var(--ph);text-shadow:0 0 6px rgba(217,178,111,.6);line-height:1.5}
.screen .read em{font-style:normal;color:var(--amber);text-shadow:0 0 6px rgba(224,138,99,.6)}
.ctl{display:flex;align-items:center;gap:1.2rem;margin-top:1.2rem}
.knob{flex:none;width:58px;height:58px;border-radius:50%;background:conic-gradient(#444 0,#777 25%,#333 50%,#777 75%,#444 100%);border:3px solid #101316;box-shadow:0 3px 0 rgba(0,0,0,.5);position:relative}
.knob::after{content:"";position:absolute;left:50%;top:5px;width:4px;height:16px;margin-left:-2px;background:var(--amber);border-radius:2px}
.ctl input{flex:1;accent-color:var(--amber)}
.ctl label{font:600 .85rem 'Barlow Condensed',sans-serif;letter-spacing:.14em;text-transform:uppercase;color:var(--dim)}
.hero h1{font-size:clamp(3.4rem,8.5vw,6.4rem);line-height:.88;text-transform:uppercase;margin:0 0 1.2rem;letter-spacing:.01em}
.hero p{margin:0 0 .6rem;color:var(--dim);max-width:36ch}
.hero .hint{color:var(--amber)}
.chips{display:flex;flex-wrap:wrap;gap:.6rem;margin-top:1.2rem}
.chips span{background:var(--bezel);border:1px solid var(--line);padding:.25rem .8rem;border-radius:4px;font:500 .9rem 'IBM Plex Mono',monospace;color:var(--ph)}

nav{position:sticky;top:0;z-index:9;background:var(--bezel);border-bottom:2px solid var(--line);display:flex;gap:.2rem;padding:.5rem 1rem;overflow-x:auto;margin-top:2.2rem}
nav a{color:var(--ink);text-decoration:none;font:600 1.1rem 'Barlow Condensed',sans-serif;letter-spacing:.1em;text-transform:uppercase;padding:.3rem .9rem;white-space:nowrap}
nav a::before{content:"";display:inline-block;width:8px;height:8px;border-radius:50%;background:#3a4047;margin-right:.55rem}
nav a:hover{background:#1d2226}
nav a.on::before{background:var(--ph);box-shadow:0 0 8px var(--ph)}

main{padding-bottom:3rem}
section{padding:4.5rem 0 0}
h2{font-size:clamp(2.6rem,6vw,4.4rem);line-height:1;text-transform:uppercase;margin:0 0 1.6rem;display:flex;align-items:center;gap:1rem}
h2::after{content:"";flex:1;height:3px;background:linear-gradient(90deg,var(--amber),transparent);min-width:3rem}
h3{font-size:1.55rem;margin:0 0 .2rem;letter-spacing:.01em}
.lead{font-size:1.3rem;line-height:1.45;max-width:42ch;margin:0 0 1.8rem}
.two{display:grid;grid-template-columns:1.15fr 1fr;gap:2rem;align-items:start}
.pad{padding:1.8rem 2rem}
dl{margin:0}
dl div{display:grid;grid-template-columns:7rem 1fr;gap:1rem;padding:.55rem 0;border-bottom:1px solid var(--line)}
dt{color:var(--dim)}dd{margin:0;font-weight:700}
.panels{display:grid;grid-template-columns:1fr 1fr;gap:1.5rem}
.f{font:500 1.05rem 'IBM Plex Mono',monospace;color:var(--ph);background:var(--screen);border:1px solid var(--line);padding:.7rem 1rem;margin:.8rem 0;overflow-x:auto;border-radius:4px}
.rs{width:100%;height:auto;display:block;margin-top:.8rem;background:var(--screen);border:6px solid var(--bezel);border-radius:8px}
.rsr{display:flex;gap:1rem;align-items:center;flex-wrap:wrap;margin-top:.5rem;font:500 .88rem 'IBM Plex Mono',monospace;color:var(--dim)}
.rsr input{flex:1;min-width:140px;accent-color:var(--amber)}
.band{margin:1.6rem 0;padding:1.1rem 1.4rem;border-left:6px solid var(--amber);background:rgba(224,138,99,.1);font-size:1.15rem}

details{margin-bottom:.9rem;background:var(--panel);border:1px solid var(--line);border-radius:8px;box-shadow:0 6px 0 rgba(0,0,0,.35)}
summary{cursor:pointer;list-style:none;display:flex;align-items:center;gap:1.1rem;padding:.9rem 1.3rem}
summary::-webkit-details-marker{display:none}
summary:hover{background:#2c3238;border-radius:8px}
.led{flex:none;width:14px;height:14px;border-radius:50%;background:#444;border:2px solid #101316}
details[open]>summary .led{box-shadow:0 0 10px currentColor;background:currentColor}
summary .n{font:500 1.9rem 'IBM Plex Mono',monospace;min-width:2.6rem}
summary .t{font:700 clamp(1.6rem,3vw,2.2rem)/1.1 'Barlow Condensed',sans-serif;flex:1;text-transform:uppercase;letter-spacing:.02em}
summary .m{color:var(--dim);font-size:.88rem;white-space:nowrap}
details[data-c="0"]{color:var(--ink)}
details[data-c="0"] summary{--c:var(--red)}details[data-c="1"] summary{--c:var(--amber)}details[data-c="2"] summary{--c:var(--ph)}details[data-c="3"] summary{--c:var(--blue)}details[data-c="4"] summary{--c:var(--ink)}
details[data-c] .led,details[data-c] .n{color:var(--c)}
details[data-c] summary{color:var(--ink)}
details[data-c] summary .led{color:var(--c)}
.body{padding:.4rem 1.5rem 1.6rem}
.concept{display:grid;grid-template-columns:1fr 1fr;gap:1.5rem;padding:1.1rem 0;border-bottom:1px solid var(--line)}
.concept:last-child{border-bottom:0}
.concept span{color:var(--dim)}
.ex{background:var(--screen);border:1px solid var(--line);border-left:4px solid var(--amber);padding:.7rem 1rem;border-radius:4px}
.ex b{display:block;color:var(--amber);font:600 .85rem 'Barlow Condensed',sans-serif;letter-spacing:.14em;text-transform:uppercase}

.tiles{display:grid;grid-template-columns:repeat(auto-fill,minmax(4.2rem,1fr));gap:.6rem;margin-bottom:2rem}
.tiles button{font:500 1rem 'IBM Plex Mono',monospace;padding:.8rem 0 .6rem;border:1px solid var(--line);background:#30363c;color:var(--ink);cursor:pointer;border-radius:6px;box-shadow:0 4px 0 #14171a;display:flex;flex-direction:column;align-items:center;gap:.35rem}
.tiles button::before{content:"";width:8px;height:8px;border-radius:50%;background:#444}
.tiles button.on::before{background:var(--ph);box-shadow:0 0 8px var(--ph)}
.tiles button:hover{background:#3b434a}
.tiles button:active{transform:translateY(3px);box-shadow:0 1px 0 #14171a}
.tiles button.empty{color:var(--dim)}
.prog summary .n{font-size:1.15rem;min-width:3.2rem;color:var(--ph)}
.prog summary .t{font-size:1.45rem}
.prog .body{padding-left:1.4rem}
pre{margin:0;padding:1rem 1.2rem;overflow-x:auto;background:var(--screen);border:1px solid var(--line);border-left:4px solid var(--ph);font-size:.88rem;line-height:1.55;color:#c6f7d9;border-radius:4px}
.out pre.plain{border-left-color:var(--amber);margin:.35rem 0;padding:.5rem 1rem}
.out img{max-width:100%;height:auto;display:block;margin:.8rem 0;background:#fff;border:6px solid var(--bezel);border-radius:8px}
.sym{overflow-x:auto;margin:.35rem 0;padding:.3rem 1rem;background:var(--screen);border:1px solid var(--line);border-left:4px solid var(--amber);border-radius:4px}
button.copy{font:600 .9rem 'IBM Plex Sans',sans-serif;margin:.6rem 0;padding:.35rem .9rem;border:1px solid var(--line);background:#30363c;color:var(--ink);cursor:pointer;border-radius:6px;box-shadow:0 3px 0 #14171a}
button.copy:hover{background:var(--amber);color:#111}
.soon{color:var(--dim)}
.cert{padding:1.6rem;max-width:780px}
.cert img{max-width:100%;height:auto;display:block;border:8px solid var(--bezel);border-radius:10px}
footer{margin-top:3rem;border-top:2px solid var(--line);background:var(--bezel);padding:1.2rem;text-align:center;color:var(--dim)}
@media (max-width:820px){.hero,.two,.panels,.concept{grid-template-columns:1fr}.hero{padding:1.5rem}summary .m{display:none}.pad{padding:1.3rem}}
.screen canvas{cursor:ew-resize;touch-action:none}
.fn{display:flex;flex-wrap:wrap;gap:.5rem;flex:1}
.fn button{font:500 .95rem 'IBM Plex Mono',monospace;padding:.45rem .8rem;border:1px solid var(--line);background:#30363c;color:var(--ink);cursor:pointer;border-radius:6px;box-shadow:0 4px 0 #14171a}
.fn button:hover{background:#3b434a}
.fn button[aria-pressed="true"]{background:var(--amber);color:#111;box-shadow:0 1px 0 #14171a;transform:translateY(3px)}

/* aesthetic pastel theme */
:root{--panel:#fffafc;--bezel:#f3e8f7;--screen:#2e2446;--ink:#463a5c;--dim:#7d7191;--line:#e8d9ee;--red:#c94f7c;--amber:#b4477a;--blue:#5a6fc0;--ph:#d9b26f}
body{font-family:Quicksand,system-ui,sans-serif;background:linear-gradient(160deg,#fde8f1,#efe7ff 50%,#e6f3fb) fixed}
h1,h2,h3,summary .t{font-family:'Playfair Display',serif!important;text-transform:none!important}
.panel,details{background:var(--panel);border-radius:22px;box-shadow:0 10px 30px rgba(120,90,160,.14)}
.screen{border-color:#fff;border-radius:22px}
.screen .read em,.ex b{color:#e08a63}
.knob{display:none}
nav{background:rgba(255,250,252,.85);backdrop-filter:blur(8px)}
nav a:hover,summary:hover,.tiles button:hover,.fn button:hover{background:#f3e8f7}
.tiles button,.fn button,button.copy{background:#fff;border-radius:999px;box-shadow:0 3px 10px rgba(120,90,160,.15)}
.fn button[aria-pressed="true"],button.copy:hover{background:#ffd3e4;color:#463a5c}
.tiles button.on::before,nav a.on::before{background:#d46a9a;box-shadow:0 0 8px #d46a9a}
.led{border-color:#e8d9ee}
.f,pre{color:#f1eaff;border-radius:14px}
.sym,.ex{background:#f8f1fc;color:var(--ink);border-radius:14px}
.ex b{color:var(--amber)}
.chips span{color:var(--ink);border-radius:999px;background:#f3e8f7}

/* dark coffee and gold theme */
:root{--panel:#2a221d;--bezel:#15110e;--screen:#100d0b;--ink:#eee3d0;--dim:#b3a48e;--line:#5a4a38;--red:#d9735f;--amber:#e08a63;--blue:#93b7a8;--ph:#d9b26f}
body{background:#1d1713;color:var(--ink)}
header{color:#d9b26f;border-bottom:1px solid var(--line);padding-bottom:1.2rem!important}
.hero{grid-template-columns:1fr;text-align:center;max-width:820px;margin:0 auto}
.hero p{margin-inline:auto}.chips{justify-content:center}
.panel,details{border-radius:4px;border:1px solid var(--line);box-shadow:none}
.screen{border:1px solid #d9b26f;border-radius:4px}
h2{justify-content:center}h2::before{content:"";flex:1;height:1px;background:var(--line)}h2::after{height:1px;background:var(--line)}
nav{justify-content:safe center;background:#15110e}
nav a:hover,summary:hover,.tiles button:hover,.fn button:hover{background:#3a2f27}
.tiles button,.fn button,button.copy,.chips span{background:transparent;color:var(--ink);border:1px solid var(--line);border-radius:3px;box-shadow:none}
.fn button[aria-pressed="true"],button.copy:hover{background:#d9b26f;color:#1d1713}
.tiles button.on::before,nav a.on::before{background:#d9b26f;box-shadow:none}
.f,pre,.sym,.ex{background:#100d0b;color:var(--ink);border-radius:3px}
</style>
</head>
<body>
<header style="text-align:center;padding:2rem 1rem 0;font:700 clamp(2.2rem,7vw,4rem)/1.15 'Playfair Display',serif">Calculus Portfolio</header>
<div class="wrap top"><div class="panel hero">
 <div>
  <h1>Adithi V Siddamal</h1>
  <p>My portfolio for Introduction to Calculus (25EMAB101) at KLE Technological University.</p>
  <p class="hint">Drag across the screen. The amber line is the derivative at that point. Pick a different function with the buttons.</p>
  <div class="chips"><span>USN 01FE26BEC449</span><span>Roll no. 2144</span><span>Division U</span></div>
 </div>
 <div>
  <div class="screen">
   <canvas id="cv" width="720" height="520" tabindex="0" aria-label="Oscilloscope-style graph with a moving tangent line. Drag or use the left and right arrow keys to move the point."></canvas>
   <div class="read"><em id="vn"></em><br>x = <em id="vx"></em><br>y = <em id="vf"></em><br>slope = <em id="vd"></em></div>
  </div>
  <div class="ctl"><div class="knob" id="knob" aria-hidden="true"></div><div class="fn" id="fn" role="group" aria-label="Choose a function"></div></div>
 </div>
</div></div>
<nav aria-label="Sections"><a href="#about">About me</a><a href="#calculus">What is calculus</a><a href="#outcomes">Course outcomes</a><a href="#matlab">MATLAB programs</a></nav>
<main class="wrap">
<section id="about"><h2>About me</h2>
 <div class="two">
  <p class="lead">I'm Adithi, a first-year Electronics and Communication student at KLE Technological University. This site collects what I learned in Introduction to Calculus: the ideas, worked examples, and every MATLAB program I wrote.</p>
  <div class="panel pad"><dl>
   <div><dt>Name</dt><dd>Adithi V Siddamal</dd></div><div><dt>USN</dt><dd>01FE26BEC449</dd></div><div><dt>Roll no.</dt><dd>2144</dd></div><div><dt>Division</dt><dd>U</dd></div>
   <div><dt>Branch</dt><dd>Electronics and Communication</dd></div><div><dt>University</dt><dd>KLE Technological University</dd></div>
   
  </dl></div>
 </div>
</section>
<section id="calculus"><h2>What is calculus?</h2>
 <p class="lead">Calculus is the mathematics of change and accumulation.</p>
 <div class="panels">
  <div class="panel pad"><h3>Differentiation: how fast is it changing?</h3><div class="f">f′(x) = lim h→0 [f(x+h) − f(x)] / h</div><p>The slope of a curve at one point. For f(x) = x², the slope at any x is 2x.</p></div>
  <div class="panel pad"><h3>Integration: how much has built up?</h3><div class="f">∫ₐᵇ f(x) dx</div><p>The area under a curve. Add more rectangles and the sum closes in on the exact value, ∫₀³ x² dx = 9.</p>
   <canvas id="rs" class="rs" width="520" height="260" aria-label="Rectangles approximating the area under x squared"></canvas>
   <div class="rsr"><label for="rn">rectangles</label><input id="rn" type="range" min="1" max="60" value="6"><span id="rt"></span></div></div>
 </div>
 <div class="band"><b>The Fundamental Theorem:</b> the two ideas undo each other. Differentiate an integral and you get the original function back.</div>
 <div class="two"><div><h3>Why it matters in electronics</h3><p>A capacitor's current is i = C·dv/dt. An inductor's voltage is v = L·di/dt. Charge is the integral of current over time. Filters, signals and control systems all rest on derivatives and integrals.</p></div>
 <dl><div><dt>Credits</dt><dd>4</dd></div><div><dt>Teaching</dt><dd>45 hrs, plus 15 tutorial</dd></div><div><dt>Practical</dt><dd>30 hrs, MATLAB</dd></div><div><dt>Marks</dt><dd>ISA 50, ESA 50</dd></div></dl></div>
</section>
<section id="outcomes"><h2>Course outcomes</h2>
 <p class="lead">Five chapters. Open one to see every concept with a worked example.</p><div id="chapters"></div></section>
<section id="matlab"><h2>MATLAB programs</h2>
 <p class="lead">Pick a program number to jump to its code, output and graph. A lit light means the program is on the site.</p>
 <div class="tiles" id="tiles"></div><div id="programs" class="prog"></div></section>

</main>
<footer>Adithi V Siddamal, Roll no. 2144, Division U, KLE Technological University</footer>
<script>
/* One entry per program: title, aim, code and output. Edit freely. */
const PROGRAMS=[
 {
  "id": "1",
  "title": "Linear cost model",
  "aim": "The manager of a furniture factory finds that it costs Rs2200 to manufacture 100 chairs in one day and Rs4800 to produce 300 chairs in one day.  (a) Express the cost as a function of the number of chairs produced, assuming     that it is linear. Then sketch the graph.  (b) What is the slope of the graph and what does it represent?  (c) What is the y-intercept of the graph and what does it represent?  (d) Estimate the cost to produce 400 chairs",
  "code": "syms b m n\nc(n)=b+m*n\neq=[c(100)==2200,c(300)==4800]\n[m,b]=solve(eq,[m,b])\nc(n)=subs(c(n))\nfig1=figure;\nfplot(c(n),[0,500])\ngrid on\nxlabel('number of chairs(n)')\nylabel('cost in rupees(c)')\n%b\nslope=m\n%c\ny_int=b\n%d\nc_pred=c(400)\nhold off\n",
  "out": [
   {
    "k": "sym",
    "n": "c(n)",
    "v": "$$ b+m\\,n $$"
   },
   {
    "k": "sym",
    "n": "eq",
    "v": "$$ \\left(\\begin{array}{cc}\nb+100\\,m=2200 & b+300\\,m=4800\n\\end{array}\\right) $$"
   },
   {
    "k": "sym",
    "n": "m",
    "v": "$$13$$"
   },
   {
    "k": "sym",
    "n": "b",
    "v": "$$ 900 $$"
   },
   {
    "k": "sym",
    "n": "c(n)",
    "v": "$$ 13\\,n+900 $$"
   },
   {
    "k": "sym",
    "n": "slope",
    "v": "$$13$$"
   },
   {
    "k": "sym",
    "n": "y_int",
    "v": "$$ 900 $$"
   },
   {
    "k": "sym",
    "n": "c_pred",
    "v": "$$ 6100 $$"
   },
   {
    "k": "img",
    "v": "data:image/png;base64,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
