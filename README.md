[index.html](https://github.com/user-attachments/files/35870774/index.html)
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SM Zubayer | AI Visualizer &amp; Video Editor</title>
<meta name="description" content="Mohammad Zubayer (SM Zubayer): AI Visualizer and Video Editor creating cinematic AI commercials, AI music videos, short films and motion graphics. PRISM AI Creative Awards 2026 Honourable Mention.">
<meta property="og:title" content="SM Zubayer | AI Visualizer &amp; Video Editor">
<meta property="og:description" content="Cinematic AI ads, music videos &amp; films. Dreams • Designs • Dimensions.">
<meta property="og:image" content="img/banner.jpg">
<meta property="og:type" content="website">
<meta name="theme-color" content="#040919">
<link rel="icon" href="img/favicon.png">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
/* VOICE occasion: a creative's portfolio, shown as a director's storyboard sheet floating in space
   IDEA a film storyboard: each website section is one shot, with a director's note beside it
   PICTURE each frame is a live mock of the real section, with the galaxy loop running behind everything
   COLOUR navy ground #040919, panels #0a1330, one blue family taken from the portrait rim: #1f63ff, #5b8cff, #a9c4ff
   TYPE LemonMilk for headlines, Sweetly Broken for the tagline script, FN Shorif Opekkha for Bangla, Inter for small body text
   LAYOUT laptop: frame 62% left, note 38% right; phone: frame then note stacked */
@font-face{font-family:LemonMilk;src:url(fonts/lemonmilk.otf) format("opentype");font-display:swap}
@font-face{font-family:Sweetly;src:url(fonts/sweetly.ttf) format("truetype");font-display:swap}
@font-face{font-family:Opekkha;src:url(fonts/opekkha.ttf) format("truetype");font-display:swap}
:root{color-scheme:dark;--bg:#040919;--sheet:rgba(8,16,40,.82);--card:rgba(14,26,62,.72);--line:#1b2a55;--ink:#eef3ff;--mute:#93a3c8;--b:#1f63ff;--b2:#5b8cff;--b3:#a9c4ff}
*{box-sizing:border-box;min-width:0}
body{background:var(--bg);color:var(--ink);font:16px/1.55 Inter,system-ui,sans-serif;margin:0;overflow-x:clip}
.space{position:fixed;inset:0;z-index:-1;overflow:hidden;background:#040919 url(img/space.jpg) center/cover}
.space video{width:100%;height:100%;object-fit:cover;opacity:.55}
.space:after{content:"";position:absolute;inset:0;background:radial-gradient(ellipse at 50% 30%,rgba(4,9,25,.25),rgba(4,9,25,.85))}
.wrap{max-width:1240px;margin:0 auto;padding-left:max(5vw,16px,env(safe-area-inset-left,0px));padding-right:max(5vw,16px,env(safe-area-inset-right,0px))}
.bn,.note p,.note li,.ask{font-family:Opekkha,"Noto Sans Bengali",Inter,sans-serif}
h1,h2,h3,.disp{font-family:LemonMilk,Inter,sans-serif;font-weight:400;letter-spacing:.01em;line-height:1.1;margin:0;text-transform:uppercase}
.script{font-family:Sweetly,cursive;text-transform:none;letter-spacing:0}
a{color:inherit}
header.top{padding-block:48px 24px;display:grid;grid-template-columns:minmax(0,1.3fr) minmax(0,1fr);gap:28px;align-items:end;border-bottom:1px solid var(--line)}
header.top h1{font-size:clamp(28px,4vw,44px)}
header.top h1 span{color:var(--b2)}
header.top p{margin:12px 0 0;color:#c9d4f0;font-size:18px}
.legend{display:flex;flex-wrap:wrap;gap:8px}
.chip{display:inline-flex;align-items:center;gap:6px;padding:6px 12px;border:1px solid var(--line);border-radius:99px;font-size:14px;background:var(--card);white-space:nowrap}
.dot{width:12px;height:12px;border-radius:50%;display:inline-block;border:1px solid #2a3a6a}
.fontrow{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px}
.toc{display:flex;flex-wrap:wrap;gap:8px;padding-block:16px;position:sticky;top:0;z-index:5;background:rgba(4,9,25,.85);backdrop-filter:blur(10px)}
.toc a{text-decoration:none;font-size:15px;padding:5px 12px;border-radius:99px;border:1px solid var(--line);color:var(--mute);font-family:Opekkha,sans-serif}
.toc a:hover{color:var(--ink);border-color:var(--b)}
.shot{display:grid;grid-template-columns:minmax(0,1.65fr) minmax(0,1fr);gap:28px;padding-block:34px;border-bottom:1px dashed var(--line);scroll-margin-top:64px}
.frame{background:var(--sheet);border:1px solid var(--line);border-radius:16px;overflow:hidden;backdrop-filter:blur(6px)}
.fbar{display:flex;justify-content:space-between;align-items:center;padding:8px 14px;border-bottom:1px solid var(--line);font-size:13px;color:var(--mute);gap:10px}
.fbar b{color:var(--b3);font-weight:600}
.fbar span{font-family:Opekkha,sans-serif}
.site{padding:clamp(16px,3vw,30px);position:relative}
.note{align-self:start;position:sticky;top:76px}
.note h3,.end h2{font-family:Opekkha,sans-serif;text-transform:none}
.note h3{font-size:22px;margin:4px 0 8px;line-height:1.25;color:var(--b3)}
.note .scene{color:var(--b2);font-size:13px;font-weight:600}
.note p,.note li{font-size:17px;color:#d5def5}
.note ul{padding-left:18px;margin:8px 0}
.ask{margin-top:14px;padding:12px 14px;border-left:3px solid var(--b2);background:var(--card);border-radius:0 10px 10px 0;font-size:16px}
.new{display:inline-block;font-size:11px;padding:2px 8px;border-radius:99px;background:var(--b);color:#fff;margin-left:6px;vertical-align:middle;font-family:Inter}
.nav{display:flex;justify-content:space-between;align-items:center;gap:12px;font-size:12px;color:var(--mute);margin-bottom:16px;flex-wrap:wrap}
.logo{font-family:LemonMilk;color:var(--ink);font-size:15px}
.logo i{color:var(--b2);font-style:normal}
.nav .links{display:flex;gap:14px;flex-wrap:wrap}
.btn{display:inline-block;padding:9px 16px;border-radius:99px;font-size:12px;font-weight:600;text-decoration:none;white-space:nowrap;cursor:pointer}
.btn.p{background:var(--b);color:#fff;box-shadow:0 0 24px rgba(31,99,255,.45)}
.btn.g{border:1px solid #2c3f78;color:var(--ink);background:rgba(255,255,255,.04)}
.cover{border-radius:14px;overflow:hidden;border:1px solid #20337a;box-shadow:0 0 60px rgba(31,99,255,.25)}
.cover img{display:block;width:100%}
.heroTxt{display:grid;grid-template-columns:minmax(0,1.4fr) minmax(0,.6fr);gap:18px;align-items:end;margin-top:18px}
.heroTxt h2{font-size:clamp(22px,3.4vw,40px)}
.heroTxt .tag{font-size:clamp(22px,2.6vw,32px);color:var(--b3);margin:6px 0 12px}
.heroabout{font-size:14px;line-height:1.6;color:#c9d4f0;margin:0;max-width:56ch}
.heroTxt .role{color:var(--mute);font-size:13px;margin-bottom:14px}
.mini{border-radius:12px;overflow:hidden;aspect-ratio:1;border:1px solid #20337a}
.mini img{width:100%;height:100%;object-fit:cover;display:block}
.badge{display:inline-block;font-size:11px;padding:5px 10px;border-radius:8px;background:rgba(91,140,255,.12);color:var(--b3);border:1px solid rgba(91,140,255,.35);margin-top:12px}
.vid{position:relative;border-radius:12px;overflow:hidden;border:1px solid #1e2f63;background:#071029;cursor:pointer;transition:transform .3s,box-shadow .3s}
.vid:hover{transform:translateY(-3px);box-shadow:0 10px 30px rgba(31,99,255,.3)}
.vid.w{aspect-ratio:16/9}.vid.t{aspect-ratio:9/16}
.vid .th{position:absolute;inset:0;background-size:cover;background-position:center;transition:transform .5s}
.vid:hover .th{transform:scale(1.06)}
.vid .th:after{content:"";position:absolute;inset:0;background:linear-gradient(0deg,rgba(4,9,25,.85),transparent 55%)}
.vid video{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
.vid .play{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);width:46px;height:46px;border-radius:50%;background:rgba(31,99,255,.92);display:grid;place-items:center;box-shadow:0 0 0 6px rgba(31,99,255,.25);z-index:1}
.vid .play:after{content:"";border-left:14px solid #fff;border-top:9px solid transparent;border-bottom:9px solid transparent;margin-left:4px}
.vid .lab{position:absolute;left:0;right:0;bottom:0;padding:10px;font-size:12px;line-height:1.3;z-index:1}
.vid .lab small{display:block;color:var(--mute);font-size:11px}
.vid.on .play,.vid.on .th,.vid.on .lab{display:none}
.award{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(0,1fr);gap:18px;align-items:center}
.award h2{font-size:clamp(18px,2.4vw,26px);margin:6px 0 10px}
.award p{color:var(--mute);font-size:13px;margin:0 0 12px}
.ey{font-size:12px;color:var(--b3);font-weight:600}
.pair{display:grid;grid-template-columns:minmax(0,1.7fr) minmax(0,1fr);gap:10px;margin-top:12px}
.pair img{width:100%;border-radius:10px;display:block;height:100%;object-fit:cover}
.tabs{display:flex;gap:6px;flex-wrap:wrap;margin:12px 0 14px}
.tabs span{font-size:12px;padding:6px 11px;border-radius:99px;border:1px solid #24366c;color:var(--mute);white-space:nowrap}
.tabs span.on{background:var(--b);border-color:var(--b);color:#fff;font-weight:600}
.grid4{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:10px}
.grid2{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px;margin-top:10px}
.sh2{font-size:clamp(20px,2.8vw,30px)}
.sub{color:var(--mute);font-size:13px;margin:6px 0 0}
.split{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(0,.7fr);gap:16px;align-items:stretch}
.split .pic{border-radius:14px;overflow:hidden;border:1px solid #20337a}
.split .pic img{width:100%;height:100%;object-fit:cover;display:block}
.svc{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;margin-top:14px}
.svc div{background:var(--card);border:1px solid #1e2f63;border-radius:12px;padding:12px}
.svc div:last-child{grid-column:1/-1}
.svc b{display:block;font-family:LemonMilk;font-weight:400;font-size:12px;margin:8px 0 4px;text-transform:uppercase}
.svc small{color:var(--mute);font-size:12px;line-height:1.4;display:block}
.ico{width:28px;height:28px;border-radius:8px;display:grid;place-items:center;background:rgba(31,99,255,.18)}
.ico svg{width:16px;height:16px;stroke:var(--b3);fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
.about p{font-size:13px;color:#c9d4f0;margin:10px 0 14px}
/* process, Beyond Edits style */
.proc{position:relative;margin-top:18px;padding-left:46px}
.rail{position:absolute;left:15px;top:6px;bottom:6px;width:2px;background:#1a2754}
.rail i{position:absolute;left:0;top:0;width:2px;background:linear-gradient(var(--b2),var(--b));height:0;transition:height .5s}
.step{display:grid;grid-template-columns:minmax(0,.85fr) minmax(0,1.15fr);gap:16px;align-items:center;padding-block:16px;opacity:.38;transition:opacity .5s}
.step.on{opacity:1}
.step .n{position:absolute;left:0;width:32px;height:32px;border-radius:9px;display:grid;place-items:center;font-size:12px;font-weight:600;border:1px solid #2a3c75;background:#071029;color:var(--mute);transition:all .4s}
.step.on .n{background:var(--b3);color:#081233;border-color:var(--b3);box-shadow:0 0 18px rgba(169,196,255,.5)}
.step h4{font-family:LemonMilk;font-weight:400;font-size:15px;margin:0 0 6px;text-transform:uppercase}
.step p{margin:0;font-size:12px;color:var(--mute)}
.ui{background:rgba(12,22,54,.9);border:1px solid #23356e;border-radius:12px;padding:10px;font-size:11px;transform:translateY(10px);transition:transform .6s}
.step.on .ui{transform:none}
.ui .hd{display:flex;justify-content:space-between;color:#c9d4f0;margin-bottom:8px;gap:6px}
.ui .hd em{font-style:normal;font-size:10px;padding:2px 6px;border-radius:5px;background:#1b2b5e;color:var(--b3);white-space:nowrap}
.trk{display:flex;gap:4px;margin-top:5px;align-items:center}
.trk span{font-size:10px;color:var(--mute);width:18px}
.trk b{font-weight:500;font-size:10px;padding:5px 7px;border-radius:5px;background:#2a3f86;color:#e6edff;flex:1;white-space:nowrap;overflow:hidden}
.trk b.l{background:#1d2e66}
.wave{height:18px;flex:1;border-radius:5px;background:repeating-linear-gradient(90deg,#4a67c4 0 2px,transparent 2px 5px);opacity:.7}
.prompt{border:1px solid #2a3c75;border-radius:8px;padding:8px;color:#c9d4f0}
.prompt u{text-decoration:none;color:var(--b3)}
.sb{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:4px}
.sb div{aspect-ratio:16/10;border-radius:5px;overflow:hidden;border:1px solid #2a3c75}
.sb svg,.gen svg{width:100%;height:100%;display:block}
.gen{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:4px}
.gen div{aspect-ratio:1;border-radius:5px;overflow:hidden}
.gen div.pick{outline:2px solid var(--b2)}
.deliv{display:flex;gap:6px;flex-wrap:wrap}
.deliv span{padding:4px 8px;border-radius:6px;background:#1b2b5e;color:var(--b3);font-size:10px}
.tl{margin-top:16px;position:relative;padding-left:22px}
.tl:before{display:none}
.tl div{position:relative;padding:0 0 22px}
.tl div:before{content:"";position:absolute;left:-24px;top:6px;width:14px;height:14px;border-radius:50%;background:#040919;border:2px solid var(--b2)}
.tl b{font-size:17px}
.tl span{display:block;font-size:14.5px;color:var(--mute);margin-top:2px}
.tl em{font-style:normal;color:var(--b3);font-size:14px;white-space:nowrap}
.marq{overflow:hidden;margin-top:16px;mask-image:linear-gradient(90deg,transparent,#000 10%,#000 90%,transparent)}
.marq div{display:flex;gap:10px;width:max-content;animation:mq 26s linear infinite}
.marq span{font-family:LemonMilk;font-size:13px;padding:8px 14px;border-radius:99px;border:1px solid #23356e;background:var(--card);white-space:nowrap;text-transform:uppercase}
@keyframes mq{to{transform:translateX(-50%)}}
.tools{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:8px;margin-top:12px}
.tools div{background:var(--card);border:1px solid #1e2f63;border-radius:12px;padding:10px}
.tools h4{margin:0 0 6px;font-size:11px;color:var(--b3);font-weight:600}
.tools p{margin:0;font-size:12px;color:#c9d4f0}
.certs{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;margin-top:14px}
.certs figure{margin:0;background:var(--card);border:1px solid #1e2f63;border-radius:12px;overflow:hidden}
.certs img{width:100%;aspect-ratio:4/3;object-fit:cover;display:block}
.certs figcaption{padding:8px 10px;font-size:12px;line-height:1.35}
.certs figcaption small{display:block;color:var(--mute)}
.revs{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;margin-top:14px}
.rev{background:var(--card);border:1px dashed #33498c;border-radius:14px;padding:14px;display:flex;flex-direction:column;gap:10px}
.rev .q{font-family:Sweetly,serif;font-size:40px;line-height:.6;color:var(--b2);height:18px}
.rev .ln{height:8px;border-radius:4px;background:#1c2b5c}
.rev .ln.s{width:70%}
.rev .who{display:flex;gap:8px;align-items:center;margin-top:auto;font-size:12px}
.rev .av{width:30px;height:30px;border-radius:50%;background:#1c2b5c;flex:none}
.rev .who small{display:block;color:var(--mute);font-size:11px}
.contact{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:16px;align-items:start}
.contact h2{font-size:clamp(18px,2.6vw,28px)}
.contact .script{font-size:clamp(24px,3vw,34px);color:var(--b3);margin-top:4px}
.cl{list-style:none;padding:0;margin:12px 0 0;display:grid;gap:6px}
.cl li{display:flex;justify-content:space-between;gap:10px;font-size:12px;padding:9px 12px;background:var(--card);border:1px solid #1e2f63;border-radius:10px;flex-wrap:wrap}
.cl li span{color:var(--mute)}
.form{background:var(--card);border:1px solid #1e2f63;border-radius:14px;padding:12px;display:grid;gap:7px}
.form div{font-size:12px;color:var(--mute);border:1px solid #23356e;border-radius:8px;padding:9px}
.form div.big{height:60px}
.foot{display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;align-items:center;font-size:12px;color:var(--mute);margin-top:22px;padding-top:12px;border-top:1px solid #1b2a55}
.foot .script{font-size:22px;color:var(--b3)}
.end{padding-block:40px 64px}
.end h2{font-size:clamp(22px,3vw,30px);margin-bottom:10px}
.end ol{font-family:Opekkha,sans-serif;font-size:18px;color:#d5def5;padding-left:22px}
.gnav{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:16px;padding:8px 8px 8px 18px;border-radius:18px;background:linear-gradient(100deg,rgba(255,255,255,.10),rgba(91,140,255,.06) 40%,rgba(255,255,255,.04));border:1px solid rgba(169,196,255,.25);backdrop-filter:blur(14px) saturate(140%);box-shadow:inset 0 1px 0 rgba(255,255,255,.12),0 8px 30px rgba(0,0,0,.35);font-size:12px;color:#c9d4f0;flex-wrap:wrap}
.gnav .links{display:flex;gap:16px;flex-wrap:wrap}
.gnav .links a{text-decoration:none;color:inherit}
.gnav .links a:hover{color:#fff}
html{scroll-behavior:smooth}
.gnav .gr{display:flex;gap:6px;align-items:center}
.btn.w{background:#eef3ff;color:#081233;border-radius:12px}
.ib{width:34px;height:34px;border-radius:11px;display:grid;place-items:center;border:1px solid rgba(169,196,255,.25);background:rgba(255,255,255,.04)}
a.ib{text-decoration:none}
a.ib:hover{border-color:var(--b3);background:rgba(91,140,255,.15)}
.ib svg{width:15px;height:15px;stroke:var(--ink);fill:none;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.trio{display:grid;grid-template-columns:minmax(0,1.7fr) minmax(0,1fr) minmax(0,1fr);gap:10px;margin-top:14px}
.trio img{width:100%;height:100%;object-fit:cover;border-radius:10px;display:block;aspect-ratio:auto}
.stage{border:1px dashed #3a51a0;border-radius:10px;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;gap:4px;padding:10px;background:rgba(31,99,255,.06)}
.stage svg{width:26px;height:26px;stroke:var(--b2);fill:none;stroke-width:1.6}
.stage b{font-size:12px}.stage small{font-size:11px;color:var(--mute);font-family:Opekkha,sans-serif}
.frow{display:grid;grid-template-columns:minmax(0,240px) minmax(0,1fr);gap:20px;align-items:center;margin-top:40px}
.folder{position:relative;width:100%;max-width:240px;aspect-ratio:5/4;perspective:900px;cursor:pointer;outline:none}
.folder:focus-visible{outline:2px solid var(--b3);outline-offset:6px;border-radius:12px}
.fback{position:absolute;inset:12% 0 0;border-radius:4px 12px 12px 12px;background:linear-gradient(160deg,#1a4fd1,#0d2a7a)}
.fback:before{content:"";position:absolute;left:0;top:-12%;width:42%;height:14%;border-radius:10px 10px 0 0;background:#1a4fd1}
.paper{position:absolute;left:12%;width:76%;bottom:8%;aspect-ratio:4/3;object-fit:cover;border-radius:4px;box-shadow:0 4px 14px rgba(0,0,0,.4);transform:translate(var(--x),0) rotate(0);transition:transform .5s cubic-bezier(.2,.8,.2,1)}
.ffront{position:absolute;left:0;right:0;bottom:0;height:72%;border-radius:10px;background:linear-gradient(170deg,rgba(91,140,255,.92),rgba(31,99,255,.88) 60%,rgba(18,60,180,.95));border:1px solid rgba(169,196,255,.45);box-shadow:inset 0 1px 0 rgba(255,255,255,.35);transform-origin:50% 100%;transition:transform .55s cubic-bezier(.2,.8,.2,1);display:flex;flex-direction:column;justify-content:flex-end;padding:14px;color:#fff;backdrop-filter:blur(4px)}
.ffront .disp{font-size:15px}.ffront small{font-size:11px;opacity:.85}
.folder:hover .ffront{transform:rotateX(-24deg)}
.folder:hover .paper{transform:translate(var(--x),-16%) rotate(var(--r))}
.folder.open .ffront{transform:rotateX(-62deg)}
.folder.open .paper{transform:translate(calc(var(--x)*1.6),-28%) rotate(calc(var(--r)*1.6))}
[hidden]{display:none!important}
.hint{font-size:15px;color:var(--b3);margin:10px 0 0}
#certgrid figure{animation:pop .55s cubic-bezier(.2,.8,.2,1) both;animation-delay:calc(var(--i)*70ms)}
@keyframes pop{from{opacity:0;transform:translateY(-30px) scale(.85)}}
@media(max-width:560px){.trio{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}.trio img:first-child{grid-column:1/-1}.frow{grid-template-columns:minmax(0,1fr)}.gnav .links{display:none}.btn.w{display:none}}

.emblem{aspect-ratio:1;display:grid;place-items:center;position:relative}
.emblem svg{width:100%;max-width:150px;overflow:visible}
.emblem .ring{transform-origin:50% 50%;animation:spin 18s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
.ablock{display:grid;grid-template-columns:minmax(0,.75fr) minmax(0,1.25fr);gap:18px;align-items:center;margin-top:18px;padding:16px;border-radius:16px;background:var(--card);border:1px solid #1e2f63}
.ablock.rev2{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}
.aimg{border-radius:12px;overflow:hidden;aspect-ratio:4/5;border:1px solid #20337a}
.aimg.wide{aspect-ratio:3/2}
.aimg img{width:100%;height:100%;object-fit:cover;display:block}
.ah{font-size:clamp(16px,2vw,20px);margin:6px 0 6px}
.facts{display:flex;flex-wrap:wrap;gap:6px;margin:12px 0 14px}
.facts span{font-size:11px;padding:4px 9px;border-radius:99px;background:rgba(91,140,255,.12);border:1px solid rgba(91,140,255,.3);color:var(--b3);white-space:nowrap}
.folders{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:16px;margin-top:20px;align-items:end}
.fcell{display:flex;flex-direction:column;align-items:center;gap:10px;text-align:center}
.fcell b{font-size:12px;font-weight:600;color:#c9d4f0}
.fcell .folder{max-width:190px}
.folder.sel .ffront{box-shadow:0 0 0 2px var(--b3),inset 0 1px 0 rgba(255,255,255,.35)}
.fot{font-family:LemonMilk;font-weight:400;font-size:14px;margin:18px 0 0;text-transform:uppercase;color:var(--b3)}
#fopen .certs img{aspect-ratio:4/3}
.ctabs{justify-content:center}
.car{position:relative;margin-top:6px}
.track{--cw:clamp(150px,26vw,220px);display:flex;gap:14px;overflow-x:auto;scroll-snap-type:x mandatory;padding:16px calc(50% - var(--cw)/2);scrollbar-width:none;-ms-overflow-style:none}
.track::-webkit-scrollbar{display:none}
.track .vid{flex:0 0 var(--cw);scroll-snap-align:center;transform:scale(.84);opacity:.42;transition:transform .45s,opacity .45s;text-align:left}
.track.w{--cw:clamp(240px,46vw,420px)}
.track .vid.act{transform:scale(1);opacity:1}
.track .vid:hover{transform:scale(.86)}
.track .vid.act:hover{transform:scale(1.01)}
.arr{position:absolute;top:50%;transform:translateY(-50%);z-index:2;width:40px;height:40px;border-radius:50%;border:1px solid rgba(169,196,255,.3);background:rgba(8,16,40,.7);color:#fff;font-size:24px;line-height:1;cursor:pointer;backdrop-filter:blur(6px)}
.arr.l{left:4px}.arr.r{right:4px}
.arr:hover{border-color:var(--b3)}
.dots{display:flex;justify-content:center;gap:6px;margin-top:6px}
.dots i{width:6px;height:6px;border-radius:50%;background:#33457e;transition:all .3s}
.dots i.on{background:var(--b3);width:16px;border-radius:3px}
@media(max-width:560px){.ablock,.ablock.rev2{grid-template-columns:minmax(0,1fr)}.folders{grid-template-columns:repeat(3,minmax(0,1fr));gap:8px}.fcell b{font-size:11px}.ffront .disp{font-size:11px}.ffront small{display:none}.track{--cw:52vw}.track.w{--cw:76vw}}

.ablock.hero2{grid-template-columns:minmax(0,1.15fr) minmax(0,.85fr)}
.ablock.small{grid-template-columns:minmax(0,1.4fr) minmax(0,.6fr);padding:12px}
.ablock.small .aimg{aspect-ratio:4/3}
.why{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:20px;align-items:center}
.crowd{display:grid;grid-template-columns:repeat(8,minmax(0,1fr));gap:4px;aspect-ratio:1}
.crowd i{border-radius:4px;background:#13204a;opacity:.55;animation:fl 4s ease-in-out infinite;animation-delay:var(--d)}
.crowd .me{grid-column:4/span 3;grid-row:3/span 3;border-radius:10px;overflow:hidden;box-shadow:0 0 0 2px var(--b2),0 0 40px rgba(31,99,255,.55);z-index:1}
.crowd .me img{width:100%;height:100%;object-fit:cover;display:block}
@keyframes fl{50%{opacity:.25}}
.pq{margin:20px 0 0;padding:4px 0 4px 16px;border-left:3px solid var(--b2);font-size:17px;line-height:1.5;color:#eef3ff;font-weight:500}
.diff{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;margin-top:18px}
.diff div{background:var(--card);border:1px solid #1e2f63;border-radius:12px;padding:12px}
.diff b{font-family:LemonMilk;font-weight:400;color:var(--b2);font-size:12px}
.diff h4{font-family:LemonMilk;font-weight:400;text-transform:uppercase;font-size:12px;margin:6px 0 6px;line-height:1.3}
.diff p{margin:0;font-size:12px;color:var(--mute);line-height:1.45}
.disc{font-size:11px;color:var(--mute);margin:8px 0 0}
.closer{font-family:LemonMilk;text-transform:uppercase;font-size:clamp(14px,1.8vw,18px);line-height:1.35;margin:20px 0 0;color:#eef3ff}
.closer span{color:var(--b3)}
.ctabar{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0 4px}
.tkgrid{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:10px;margin-top:12px}
.pcard{position:relative;border-radius:14px;padding:14px 10px 12px;text-align:center;cursor:pointer;background:linear-gradient(160deg,rgba(255,255,255,.07),rgba(91,140,255,.05));border:1px solid rgba(169,196,255,.18);transition:transform .35s,opacity .35s,border-color .35s,box-shadow .35s;transform:perspective(600px) rotateX(0)}
.pcard:hover,.pcard:focus-visible{transform:perspective(600px) rotateX(6deg) translateY(-3px);border-color:rgba(169,196,255,.5);box-shadow:0 14px 30px rgba(0,0,0,.4);outline:none}
.pcard.dim{opacity:.28}
.lg{width:54px;height:54px;margin:0 auto 10px;border-radius:14px;display:grid;place-items:center;font-family:LemonMilk;font-size:16px;color:#eef3ff;background:linear-gradient(145deg,#2a3f86,#0d1a44);box-shadow:inset 0 1px 0 rgba(255,255,255,.3),inset 0 -3px 6px rgba(0,0,0,.4),0 6px 14px rgba(0,0,0,.45)}
.pcard b{display:block;font-size:12px;font-weight:600}
.pcard small{display:block;font-size:10.5px;color:var(--mute);margin-top:3px;line-height:1.35}
.tkdet{margin-top:12px;background:var(--card);border:1px solid #1e2f63;border-radius:14px;padding:14px;animation:pop .45s cubic-bezier(.2,.8,.2,1)}
.back{background:none;border:1px solid #2c3f78;color:var(--ink);border-radius:99px;padding:6px 12px;font-size:12px;cursor:pointer}
.dh{display:flex;gap:14px;align-items:center;margin:12px 0}
.dh .lg{margin:0;width:62px;height:62px;flex:none}
.dh h3{font-size:18px}
.dh p{margin:4px 0 0;font-size:12.5px;color:#c9d4f0}
.mrow{display:grid;grid-template-columns:40px minmax(0,1fr) minmax(0,auto);gap:10px;align-items:center;padding:10px 0;border-top:1px solid #1b2a55}
.mrow .lg{width:36px;height:36px;margin:0;font-size:11px;border-radius:10px}
.mrow b{font-size:13px}.mrow em{font-style:normal;font-size:10px;margin-left:6px;padding:2px 6px;border-radius:5px;background:#1b2b5e;color:var(--b3)}
.mrow p{margin:2px 0 0;font-size:11.5px;color:var(--mute)}
.mrow .cat{font-size:11px;color:var(--b3);white-space:nowrap}
.reach{display:flex;flex-wrap:wrap;align-items:center;gap:8px;margin-top:14px}
.reach .rl{font-size:12px;color:var(--mute);margin-right:4px}
.pf{display:inline-flex;align-items:center;gap:6px;font-size:12px;padding:6px 11px;border-radius:99px;background:rgba(255,255,255,.05);border:1px solid rgba(169,196,255,.22);white-space:nowrap}
.pf svg,.rc .via svg{width:14px;height:14px;stroke:var(--b3);fill:none;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.rgrid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;margin-top:14px}
.rc{position:relative;background:var(--card);border:1px solid #1e2f63;border-radius:14px;padding:14px;display:flex;flex-direction:column;gap:10px}
.rc .q{font-family:Sweetly,serif;font-size:40px;line-height:.6;color:var(--b2);height:16px}
.rc .ln{height:8px;border-radius:4px;background:#1c2b5c}.rc .ln.s{width:65%}
.rc .pend{font-size:11px;color:var(--b3);font-family:Opekkha,sans-serif}
.rc .who{display:flex;gap:10px;align-items:center;margin-top:auto;font-size:12px}
.rc .who img{width:40px;height:40px;border-radius:50%;object-fit:cover;border:2px solid var(--b2);flex:none}
.rc .who small{display:block;color:var(--mute);font-size:11px}
.rc .via{position:absolute;top:12px;right:12px;display:flex;align-items:center;gap:5px;font-size:10.5px;color:var(--mute)}
.rc .stars{color:var(--b3);font-size:12px;letter-spacing:2px}
@media(max-width:560px){.rgrid{grid-template-columns:minmax(0,1fr)}}

.exw{display:grid;grid-template-columns:minmax(0,1fr) minmax(180px,250px);gap:24px;align-items:start}
.tl.live:after{display:none;content:"";position:absolute;left:4px;top:6px;width:4px;height:44px;border-radius:4px;background:linear-gradient(transparent,#eef3ff,transparent);filter:drop-shadow(0 0 6px #5b8cff);animation:run 3.2s linear infinite}
@keyframes run{from{top:0;opacity:0}10%{opacity:1}90%{opacity:1}to{top:calc(100% - 44px);opacity:0}}
.tl.live div:first-child:before{background:var(--b2);box-shadow:0 0 0 0 rgba(91,140,255,.7);animation:ping 1.8s ease-out infinite}
@keyframes ping{to{box-shadow:0 0 0 10px rgba(91,140,255,0)}}
.tl.live div:first-child em:after{content:" ● live";color:#7fd1ff;font-size:10px;animation:blink 1.4s steps(2) infinite}
@keyframes blink{50%{opacity:.2}}
.exico svg{width:100%;display:block}
.exico .reel{transform-origin:80px 64px;animation:spin 6s linear infinite}
.exico .ph{animation:scrub 4s ease-in-out infinite alternate}
@keyframes scrub{to{transform:translateX(100px)}}
@media(max-width:560px){.exw{grid-template-columns:minmax(0,1fr)}.expic{max-width:240px;justify-self:center}}
@media(prefers-reduced-motion:reduce){.tl.live:after,.exico .reel,.exico .ph,.tl.live div:first-child:before{animation:none}}
.site{position:relative}
.liveico{position:absolute;top:clamp(12px,2.4vw,24px);right:clamp(12px,2.4vw,24px);width:clamp(40px,6vw,58px);aspect-ratio:1;z-index:1;pointer-events:none;filter:drop-shadow(0 0 10px rgba(31,99,255,.45))}
.liveico svg{width:100%;height:100%;overflow:visible;display:block}
.tw{transform-box:fill-box;transform-origin:center;animation:twk 2.2s ease-in-out infinite}
@keyframes twk{50%{transform:scale(.4);opacity:.3}}
.sweep{animation:swp 3s ease-in-out infinite}
@keyframes swp{0%{transform:translateX(-10px) skewX(-20deg);opacity:0}30%{opacity:.4}60%,100%{transform:translateX(40px) skewX(-20deg);opacity:0}}
.rp{transform-box:fill-box;transform-origin:center;animation:rpl 2s ease-out infinite}.rp.d2{animation-delay:1s}
@keyframes rpl{from{transform:scale(1);opacity:.9}to{transform:scale(2.1);opacity:0}}
.spin6{transform-origin:32px 32px;animation:spin 6s linear infinite}
.spin4r{transform-origin:32px 32px;animation:spin 4s linear infinite reverse}
.clap{transform-origin:12px 28px;animation:clp 1.6s ease-in-out infinite}
@keyframes clp{0%,60%,100%{transform:rotate(0)}30%{transform:rotate(-18deg)}}
.glow{animation:gl 2.4s ease-in-out infinite}
@keyframes gl{50%{opacity:.25}}
.dt{animation:dts 1.2s ease-in-out infinite}.dt.d2{animation-delay:.2s}.dt.d3{animation-delay:.4s}
@keyframes dts{0%,60%,100%{transform:translateY(0);opacity:.5}30%{transform:translateY(-4px);opacity:1}}
.fly{animation:fl2 3s ease-in-out infinite}
@keyframes fl2{50%{transform:translate(3px,-4px) rotate(-3deg)}}
.trail{animation:dash 1.5s linear infinite}
@keyframes dash{to{stroke-dashoffset:-12}}
.liveico.bot{top:auto;bottom:clamp(12px,2.4vw,24px)}
@media(prefers-reduced-motion:reduce){.liveico *{animation:none!important}}
.fbar{flex-wrap:wrap}
.trb{margin-left:auto;font-family:Opekkha,sans-serif;font-size:14px;padding:3px 12px;border-radius:99px;border:1px solid var(--b2);background:rgba(31,99,255,.15);color:var(--ink);cursor:pointer}
.trb:hover,.trb.on{background:var(--b);border-color:var(--b)}
.fbar span{margin-left:auto}
.fbar span+.trb{margin-left:0}
.trbox{border-top:1px solid var(--line);padding:16px clamp(16px,3vw,30px);font-family:Opekkha,sans-serif;font-size:17px;line-height:1.7;color:#d5def5;background:rgba(4,9,25,.6);animation:pop .35s ease-out}
.trbox b{color:var(--b3);font-weight:600}
.trbox p{margin:8px 0 0}
.tk2{display:grid;grid-template-columns:minmax(0,1.1fr) minmax(0,1fr);gap:clamp(14px,3vw,30px);align-items:center;margin-top:14px}
.tkstage{position:relative;aspect-ratio:1/1;max-width:480px;width:100%;justify-self:center}
.tkstage .glow{position:absolute;inset:18%;border-radius:50%;background:radial-gradient(circle,rgba(31,99,255,.35),transparent 70%);filter:blur(20px);z-index:0}
.tkstage .fl{position:absolute;z-index:1;transform:rotate(var(--r));filter:drop-shadow(0 14px 18px rgba(0,0,0,.55)) drop-shadow(0 0 14px rgba(91,140,255,.35));animation:bob 5s ease-in-out infinite;animation-delay:calc(var(--d)*-1);transition:transform .3s}
.tkstage .fl:hover{transform:rotate(0) scale(1.12)}
@keyframes bob{0%,100%{translate:0 0}50%{translate:0 -10px}}
.tkb{background:var(--card);border:1px solid #1e2f63;border-radius:14px;padding:14px 16px;margin-bottom:10px}
.tkb h4{margin:0 0 6px;font-family:'LemonMilk',sans-serif;font-size:13px;letter-spacing:.04em;color:#eef3ff}
.tkb p{margin:0;font-size:13px;line-height:1.6;color:#a9b8de}
.tkb .chips{display:flex;flex-wrap:wrap;gap:6px}.tkb .chips span{font-size:11.5px;padding:5px 10px;border-radius:99px;border:1px solid #2a4590;color:#cfe0ff;background:rgba(31,99,255,.12)}
.tkcall{border-left:3px solid #1f63ff;padding:10px 14px;font-size:14px;color:#eef3ff;background:linear-gradient(90deg,rgba(31,99,255,.18),transparent);border-radius:0 12px 12px 0}
.tkstage{position:relative;aspect-ratio:1/1;max-width:480px;width:100%;justify-self:center}
.tkstage .glow{position:absolute;inset:18%;border-radius:50%;background:radial-gradient(circle,rgba(31,99,255,.35),transparent 70%);filter:blur(20px);z-index:0}
.tkstage .fl{position:absolute;z-index:1;transform:rotate(var(--r));filter:drop-shadow(0 14px 18px rgba(0,0,0,.55)) drop-shadow(0 0 14px rgba(91,140,255,.35));animation:bob 5s ease-in-out infinite;animation-delay:calc(var(--d)*-1);transition:transform .3s}
.tkstage .fl:hover{transform:rotate(0) scale(1.12)}
@keyframes bob{0%,100%{translate:0 0}50%{translate:0 -10px}}
@media(max-width:700px){.tk2{grid-template-columns:minmax(0,1fr)}}
@media(prefers-reduced-motion:reduce){.tkstage .fl,.wbg .wl{animation:none}}
.wbg{position:absolute;inset:0;overflow:hidden;container-type:size;z-index:0;pointer-events:none;opacity:.42;border-radius:inherit}
.wbg::after{content:"";position:absolute;inset:0;background:radial-gradient(ellipse at 50% 55%,rgba(4,9,25,.15),rgba(4,9,25,.75))}
.wbgi{position:absolute;left:50%;top:50%;width:max(100cqw,177.7cqh);height:max(100cqh,56.28cqw);transform:translate(-50%,-50%)}
.wbgi .wb{position:absolute;inset:0;width:100%;height:100%}
.wbg .wl{position:absolute;animation:wig 6s ease-in-out infinite;animation-delay:calc(var(--d)*-1)}
@keyframes wig{0%,100%{transform:translate(0,0) rotate(0)}25%{transform:translate(4px,-6px) rotate(1.6deg)}50%{transform:translate(-2px,-9px) rotate(-1deg)}75%{transform:translate(-5px,-3px) rotate(1deg)}}
#work .site>*:not(.wbg){position:relative;z-index:1}
#work .site>.liveico{position:absolute}
.tk3{display:grid;grid-template-columns:minmax(0,1.35fr) minmax(0,1fr);gap:clamp(14px,3vw,30px);align-items:start}
.tk3 .tkl .tkb{margin:12px 0 0}.tk3 .sh2{margin-top:0}
.tk4{margin-top:12px}.tkr .tkb{margin:4px 0 0}.tk4 .tkb,.tk4 .tkcall{margin:0}.tk4 .tkcall{display:flex;align-items:center}
.tkimg{position:relative;aspect-ratio:1/1;width:100%}
.tkimg::before{content:"";position:absolute;inset:12%;border-radius:50%;background:radial-gradient(circle,rgba(31,99,255,.32),transparent 70%);filter:blur(24px)}
.tkimg .db{position:relative;width:100%;height:100%;display:block}
.tkimg .dl{position:absolute;animation:wig2 5.5s ease-in-out infinite;animation-delay:calc(var(--d)*-1);filter:drop-shadow(0 10px 14px rgba(0,0,0,.5))}
@keyframes wig2{0%,100%{transform:translate(0,0) rotate(0)}25%{transform:translate(3px,-6px) rotate(2deg)}50%{transform:translate(-2px,-9px) rotate(-1.5deg)}75%{transform:translate(-4px,-3px) rotate(1deg)}}
.dflow{position:absolute;inset:0;width:100%;height:100%;pointer-events:none;overflow:visible}
.dflow path{fill:none;stroke:#cfe0ff;stroke-width:14;stroke-linecap:round;stroke-dasharray:240 1880;animation:flow 3.6s linear infinite;filter:drop-shadow(0 0 6px #5b8cff) drop-shadow(0 0 12px #1f63ff);opacity:.9}
@keyframes flow{from{stroke-dashoffset:2120}to{stroke-dashoffset:0}}
@media(max-width:700px){.tk3,.tk4{grid-template-columns:minmax(0,1fr)}.tkimg{max-width:360px;justify-self:center;order:-1}}
@media(prefers-reduced-motion:reduce){.tkimg .dl,.dflow path{animation:none}}
.tkimg{perspective:700px}
.tkimg .mp{position:relative;z-index:1;width:100%;height:100%;display:block;filter:drop-shadow(0 0 22px rgba(31,99,255,.35))}
.tkimg .morb{position:absolute;inset:0;width:100%;height:100%;z-index:0;overflow:visible}
.tkimg .morb ellipse{fill:none;stroke:rgba(91,140,255,.35);stroke-width:.5}
.tkimg .morb .run{stroke:#cfe0ff;stroke-width:1.1;stroke-linecap:round;stroke-dasharray:14 86;animation:orb 5s linear infinite;filter:drop-shadow(0 0 2px #5b8cff) drop-shadow(0 0 4px #1f63ff)}
@keyframes orb{to{stroke-dashoffset:-100}}
.tkimg .ml{position:absolute;z-index:2;animation:mlw 6s ease-in-out infinite,mlg 3.5s ease-in-out infinite;animation-delay:calc(var(--d)*-1),calc(var(--d)*-1);transform-style:preserve-3d}
@keyframes mlw{0%,100%{transform:translate(0,0) rotateY(var(--ry)) rotateZ(-3deg) scale(1)}30%{transform:translate(4px,-8px) rotateY(calc(var(--ry)*-.6)) rotateZ(3deg) scale(1.07)}60%{transform:translate(-3px,-4px) rotateY(calc(var(--ry)*.4)) rotateZ(-1deg) scale(.95)}}
@keyframes mlg{0%,100%{filter:drop-shadow(0 12px 14px rgba(0,0,0,.55)) drop-shadow(0 0 8px rgba(91,140,255,.35))}50%{filter:drop-shadow(0 16px 18px rgba(0,0,0,.55)) drop-shadow(0 0 20px rgba(91,140,255,.75))}}
@media(prefers-reduced-motion:reduce){.tkimg .ml,.tkimg .morb .run{animation:none}}
.mq{overflow:hidden;margin-top:10px;-webkit-mask-image:linear-gradient(90deg,transparent,#000 12%,#000 88%,transparent);mask-image:linear-gradient(90deg,transparent,#000 12%,#000 88%,transparent)}
.mqt{display:flex;width:max-content;animation:mq 32s linear infinite}
.mq:hover .mqt{animation-play-state:paused}
.mqt .facts.vals{display:flex;flex-wrap:nowrap;gap:8px;margin:0;padding-right:8px}
.mqt .facts.vals span{white-space:nowrap;flex:none}
@keyframes mq{to{transform:translateX(-50%)}}
@media(prefers-reduced-motion:reduce){.mqt{animation:none}}
.mobv{display:flex;gap:28px;align-items:flex-start;flex-wrap:wrap;padding-block:34px;border-bottom:1px dashed var(--line)}
.phone{width:min(390px,100%);flex:none;border-radius:44px;padding:12px;background:#0b1430;border:1px solid #2a3c78;box-shadow:0 30px 80px rgba(0,0,0,.6),0 0 60px rgba(31,99,255,.2);position:relative}
.phone:before{content:"";position:absolute;top:20px;left:50%;transform:translateX(-50%);width:90px;height:22px;border-radius:99px;background:#000;z-index:2}
.phone iframe{display:block;width:100%;height:760px;border:0;border-radius:34px;background:#040919}
.mobv .mtxt{flex:1 1 280px}
.svport{position:relative;align-self:end;justify-self:center;width:100%;max-width:380px;margin-top:auto}
.svport img{position:relative;z-index:1;display:block;width:100%;filter:drop-shadow(0 0 26px rgba(31,99,255,.35))}
.svport .orb{position:absolute;left:-6%;width:112%;top:42%;height:auto;overflow:visible;pointer-events:none}
.svport .orb.bk{z-index:0;border:0;padding:0;background:none}.svport .orb.front{z-index:2}
.svport .orb ellipse,.svport .orb path{fill:none;stroke:transparent}
.svport .orb .run{stroke:#cfe0ff;stroke-width:1.1;stroke-linecap:round;stroke-dasharray:16 84;animation:orb 6s linear infinite;filter:drop-shadow(0 0 2px #5b8cff) drop-shadow(0 0 4px #1f63ff)}
.svport .orb.front .run{stroke-dasharray:22 178;animation:orbf 3s linear infinite}
@keyframes orbf{from{stroke-dashoffset:100}to{stroke-dashoffset:-100}}
.svport:before{content:"";position:absolute;inset:15% 5% 5%;border-radius:50%;background:radial-gradient(circle,rgba(31,99,255,.35),transparent 70%);filter:blur(24px);z-index:0}
@media(prefers-reduced-motion:reduce){.svport .orb .run{animation:none}}
.expic{position:relative;width:100%}
.exph{position:relative;aspect-ratio:4/5;border-radius:18px;overflow:hidden;border:1px solid #2a4590;animation:exglow 4s ease-in-out infinite}
.exph img{width:100%;height:100%;object-fit:cover;display:block;animation:exzoom 14s ease-in-out infinite alternate}
.exph .sheen{position:absolute;inset:0;background:linear-gradient(110deg,transparent 40%,rgba(169,196,255,.18) 50%,transparent 60%);background-size:250% 100%;animation:exsheen 6s linear infinite}
.expic .exico{width:92px;margin:14px 0 0 auto}
@keyframes exzoom{from{transform:scale(1)}to{transform:scale(1.1) translate(-2%,-1%)}}
@keyframes exsheen{from{background-position:150% 0}to{background-position:-100% 0}}
@keyframes exglow{0%,100%{box-shadow:0 0 18px rgba(31,99,255,.25)}50%{box-shadow:0 0 40px rgba(31,99,255,.6)}}
@media(prefers-reduced-motion:reduce){.exph,.exph img,.exph .sheen{animation:none}}
.expic{margin-top:-46px}
.exph img{animation:exzoom 14s ease-in-out infinite alternate,exhue 6s ease-in-out infinite}
.exph .flowfx{position:absolute;inset:0;mix-blend-mode:screen;pointer-events:none;background:repeating-linear-gradient(-18deg,transparent 0 46px,rgba(127,209,255,.0) 46px,rgba(127,209,255,.35) 50px,rgba(255,120,220,.25) 53px,transparent 57px 120px);background-size:300% 300%;animation:flowfx 5s linear infinite;-webkit-mask-image:linear-gradient(90deg,#000 0 55%,transparent 75%,#000 100%);mask-image:radial-gradient(ellipse 70% 60% at 45% 60%,#000 30%,transparent 75%);opacity:.8}
@keyframes flowfx{from{background-position:0 0}to{background-position:100% 30%}}
@keyframes exhue{0%,100%{filter:saturate(1) brightness(1)}50%{filter:saturate(1.35) brightness(1.08)}}
@media(max-width:560px){.expic{margin-top:0}}
@media(prefers-reduced-motion:reduce){.exph .flowfx{animation:none}}
.track{--ch:clamp(320px,40vw,440px);align-items:center;padding:16px 50%;scroll-padding:0}
.track .vid{flex:none;height:var(--ch);width:calc(var(--ch)*.5625)}
.track .vid.w{height:calc(var(--ch)*.58);width:calc(var(--ch)*.58*1.7778)}
.track .vid.t{aspect-ratio:auto}.track .vid.w{aspect-ratio:auto}
.track .soon{margin:40px auto;color:var(--mute);white-space:nowrap;transform:translateX(-50%)}
.arr{transition:left .35s ease}
.arr.r{right:auto}
.lb{position:fixed;inset:0;z-index:100;display:grid;place-items:center;background:rgba(4,9,25,.55);backdrop-filter:blur(10px) brightness(.55);-webkit-backdrop-filter:blur(10px) brightness(.55);opacity:0;transition:opacity .35s}
.lb.on{opacity:1}
.lbin{position:relative;transform:scale(.7);transition:transform .45s cubic-bezier(.2,.8,.2,1)}
.lb.on .lbin{transform:scale(1)}
.lbv{border-radius:16px;overflow:hidden;box-shadow:0 30px 90px rgba(0,0,0,.7),0 0 60px rgba(31,99,255,.35);border:1px solid #2a4590;background:#000}
.lbv.w{width:min(1100px,92vw);aspect-ratio:16/9}
.lbv.t{height:min(86vh,800px);aspect-ratio:9/16;max-width:92vw}
.lbv iframe{width:100%;height:100%;border:0;display:block}
.lbx{position:absolute;top:-46px;right:0;width:38px;height:38px;border-radius:50%;border:1px solid rgba(169,196,255,.4);background:rgba(8,16,40,.8);color:#fff;font-size:24px;line-height:1;cursor:pointer}
html.lbopen{overflow:hidden}
@media(max-width:700px){.track{--ch:clamp(300px,110vw,460px)}.track .vid.w{height:calc(var(--ch)*.42);width:calc(var(--ch)*.42*1.7778)}}
.ablock.small .aduo{display:grid;grid-template-columns:minmax(0,.8fr) minmax(0,1.2fr);gap:10px;align-items:stretch}.ablock.small .aduo .aimg{aspect-ratio:auto;height:100%}.ablock.small .aduo .aimg.tro{aspect-ratio:3/4;background:#0a1230}
.ablock.small{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}
.genui .hd{display:flex;align-items:center;gap:8px}.genui .hd em{margin-left:auto}
.gdot{width:8px;height:8px;border-radius:50%;background:#5b8cff;box-shadow:0 0 0 0 rgba(91,140,255,.7);animation:gping 1.4s infinite}
@keyframes gping{70%{box-shadow:0 0 0 8px rgba(91,140,255,0)}100%{box-shadow:0 0 0 0 rgba(91,140,255,0)}}
.gprompt{display:flex;gap:8px;align-items:center;font-size:12px;color:#c9d4f0;background:#0a1430;border:1px solid #1e2f63;border-radius:8px;padding:7px 10px;margin:8px 0;overflow:hidden;white-space:nowrap}
.gprompt span{color:#5b8cff;font-weight:700}.gprompt b{font-weight:400;overflow:hidden;display:inline-block;max-width:0;border-right:2px solid #a9c4ff;animation:gtype 7s steps(48) infinite,gcar .7s step-end infinite}
@keyframes gtype{0%{max-width:0}30%,100%{max-width:100%}}@keyframes gcar{50%{border-color:transparent}}
.gframe{position:relative;aspect-ratio:16/9;border-radius:10px;overflow:hidden;border:1px solid #2a4590;background:#040919}
.gframe svg{width:100%;height:100%;display:block;animation:greveal 7s infinite}
@keyframes greveal{0%,30%{filter:blur(10px) saturate(.3) brightness(.6);transform:scale(1.08)}75%,100%{filter:none;transform:scale(1)}}
.gnoise{position:absolute;inset:-10px;background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2' stitchTiles='stitch'/%3E%3CfeColorMatrix values='0 0 0 0 .35 0 0 0 0 .55 0 0 0 0 1 0 0 0 .5 0'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");mix-blend-mode:screen;animation:gnz 7s infinite,gjit .15s steps(2) infinite}
@keyframes gnz{0%,30%{opacity:.55}75%,100%{opacity:0}}@keyframes gjit{50%{transform:translate(4px,-3px)}}
.gscan{position:absolute;left:0;right:0;height:30%;top:-30%;background:linear-gradient(180deg,transparent,rgba(91,140,255,.35),transparent);animation:gsc 7s infinite}
@keyframes gsc{0%,25%{top:-30%}75%{top:100%}100%{top:100%}}
.gstage{position:absolute;left:8px;bottom:8px;font-size:11px;color:#eef3ff;background:rgba(4,9,25,.7);border:1px solid #2a4590;border-radius:999px;padding:3px 9px;backdrop-filter:blur(4px)}
.gbar{height:5px;border-radius:9px;background:#0f1d45;margin-top:9px;overflow:hidden}.gbar i{display:block;height:100%;width:0;background:linear-gradient(90deg,#1f63ff,#a9c4ff);box-shadow:0 0 10px #5b8cff;animation:gpb 7s linear infinite}
@keyframes gpb{0%,30%{width:0}80%,100%{width:100%}}
.gmeta{display:flex;justify-content:space-between;font-size:11px;color:#8fa3d6;margin-top:5px}.gpct{color:#a9c4ff;font-weight:600}
@media (prefers-reduced-motion:reduce){.genui *{animation:none!important}.gprompt b{max-width:100%}}
.rc .rtx{font-size:13.5px;line-height:1.55;color:#dbe4ff;margin:0}.rc .via{font-weight:600}
.grow{display:grid;grid-template-columns:auto minmax(0,1fr);gap:10px;align-items:center;margin-top:8px}.grow .gframe{height:84px;aspect-ratio:16/9}.grow .gprompt{margin:0;font-size:11.5px;padding:6px 9px}.grow .gbar{margin-top:8px}.grow .gstage{font-size:9.5px;padding:2px 7px;left:5px;bottom:5px}
@media(max-width:560px){.grow .gframe{height:64px}}
.dlrow{display:grid;grid-template-columns:auto minmax(0,1fr);gap:12px;align-items:center;margin-top:8px}
.dlck{width:52px;height:52px;border-radius:50%;background:radial-gradient(circle,rgba(31,99,255,.35),transparent 70%);animation:dlglow 6s infinite}
.dlck svg{width:100%;height:100%}.dlc{fill:none;stroke:#5b8cff;stroke-width:2.5;stroke-dasharray:120;stroke-dashoffset:120;animation:dlcirc 6s infinite;transform:rotate(-90deg);transform-origin:center}
.dlp{fill:none;stroke:#eef3ff;stroke-width:3;stroke-linecap:round;stroke-linejoin:round;stroke-dasharray:30;stroke-dashoffset:30;animation:dlchk 6s infinite}
@keyframes dlcirc{0%,10%{stroke-dashoffset:120;opacity:1}45%,92%{stroke-dashoffset:0;opacity:1}100%{stroke-dashoffset:0;opacity:0}}
@keyframes dlchk{0%,48%{stroke-dashoffset:30;opacity:1}60%,92%{stroke-dashoffset:0;opacity:1}100%{stroke-dashoffset:0;opacity:0}}
@keyframes dlglow{0%,55%{transform:scale(1)}62%{transform:scale(1.12)}70%,100%{transform:scale(1)}}
.dlfile{display:flex;align-items:center;gap:7px;font-size:12px;color:#dbe4ff}.dlfile svg{width:16px;height:16px;flex:none}.dlfile b{font-weight:500}
.dlst{margin-left:auto;position:relative;font-size:11px;white-space:nowrap}.dlst i{font-style:normal}.dlst .s1{color:#8fa3d6;animation:dls1 6s infinite}.dlst .s2{position:absolute;right:0;top:0;color:#a9c4ff;font-weight:600;opacity:0;animation:dls2 6s infinite}
@keyframes dls1{0%,44%{opacity:1}48%,100%{opacity:0}}@keyframes dls2{0%,46%{opacity:0}52%,95%{opacity:1}100%{opacity:0}}
.dlbar{height:4px;border-radius:9px;background:#0f1d45;margin:7px 0 8px;overflow:hidden}.dlbar i{display:block;height:100%;width:0;background:linear-gradient(90deg,#1f63ff,#a9c4ff);box-shadow:0 0 8px #5b8cff;animation:dlb 6s infinite}
@keyframes dlb{0%,8%{width:0;opacity:1}45%,95%{width:100%;opacity:1}100%{width:100%;opacity:0}}
.dlui .deliv{margin-top:0}.dlui .deliv span{opacity:0;animation:dlchip 6s infinite}.dlui .deliv span:nth-child(2){animation-delay:.12s}.dlui .deliv span:nth-child(3){animation-delay:.24s}.dlui .deliv span:nth-child(4){animation-delay:.36s}
@keyframes dlchip{0%,52%{opacity:0;transform:translateY(6px)}60%,94%{opacity:1;transform:none}100%{opacity:0}}
.dlok{animation:dlok 6s infinite}@keyframes dlok{0%,52%{opacity:.35}60%,95%{opacity:1}100%{opacity:.35}}
@media (prefers-reduced-motion:reduce){.dlui *{animation:none!important}.dlc,.dlp{stroke-dashoffset:0}.dlui .deliv span{opacity:1}.dlst .s1{opacity:0}.dlst .s2{opacity:1}.dlbar i{width:100%}}
.whyimg{position:relative;aspect-ratio:1;border-radius:18px;overflow:hidden;border:1.5px solid #5b8cff;box-shadow:0 0 0 1px rgba(169,196,255,.15),0 0 28px rgba(31,99,255,.55),0 0 70px rgba(31,99,255,.25);animation:whyglow 4s ease-in-out infinite}
@keyframes whyglow{50%{box-shadow:0 0 0 1px rgba(169,196,255,.3),0 0 40px rgba(31,99,255,.8),0 0 100px rgba(31,99,255,.4);border-color:#a9c4ff}}
.whyin{position:absolute;inset:0;animation:whyz 18s ease-in-out infinite alternate}
.whyin .wb{width:100%;height:100%;object-fit:cover;display:block}
.whyin .wf{position:absolute;height:auto;animation:wfw var(--wd) ease-in-out infinite;animation-delay:var(--wl);filter:drop-shadow(0 0 10px rgba(91,140,255,.35))}
@keyframes wfw{0%,100%{transform:translate(0,0) rotate(0)}25%{transform:translate(2px,-3px) rotate(.8deg)}50%{transform:translate(-1px,-5px) rotate(-.4deg)}75%{transform:translate(-2px,-2px) rotate(-.9deg)}}
@keyframes whyz{from{transform:scale(1)}to{transform:scale(1.04)}}
@media (prefers-reduced-motion:reduce){.whyimg,.whyin,.whyin .wf{animation:none}}
@media(min-width:561px){.why .whyimg{margin-top:56px}}
@media(max-width:860px){.tkgrid{grid-template-columns:repeat(3,minmax(0,1fr))}}
@media(max-width:560px){.why,.ablock.hero2,.ablock.small{grid-template-columns:minmax(0,1fr)}.diff{grid-template-columns:minmax(0,1fr)}.tkgrid{grid-template-columns:repeat(2,minmax(0,1fr))}.mrow{grid-template-columns:36px minmax(0,1fr)}.mrow .cat{grid-column:2}}

@media(max-width:860px){.shot{grid-template-columns:minmax(0,1fr)}header.top{grid-template-columns:minmax(0,1fr)}.note{position:static}}
@media(max-width:560px){.heroTxt,.award,.contact,.split,.step{grid-template-columns:minmax(0,1fr)}.grid4{grid-template-columns:repeat(2,minmax(0,1fr))}.certs,.revs{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}.nav .links{display:none}.toc{position:static}.mini{display:none}}
@media(prefers-reduced-motion:reduce){.marq div{animation:none}.space video{display:none}}

/* ---------- real-site layer ---------- */
html{scroll-behavior:smooth}
.gnav.fixed{position:fixed;top:14px;left:50%;transform:translateX(-50%);width:min(1160px,calc(100% - 32px));z-index:50;margin:0;transition:background .3s,box-shadow .3s}
.gnav.fixed.scrolled{background:rgba(10,20,50,.72);box-shadow:0 10px 40px rgba(0,0,0,.45)}
main{padding-top:96px}
.sec{padding-block:clamp(36px,6vw,80px);scroll-margin-top:90px}
.sec .site{background:rgba(8,16,40,.62);border:1px solid var(--line);border-radius:22px;backdrop-filter:blur(6px);padding:clamp(18px,4vw,48px);opacity:0;transform:translateY(24px);transition:opacity .8s ease,transform .8s ease}
.sec .site.in{opacity:1;transform:none}
#home .site{background:transparent;border:0;backdrop-filter:none;padding:0}
@media(min-width:900px){.sec .site{font-size:17px}.sec .sh2{font-size:clamp(28px,3.2vw,46px)}.sec .sub{font-size:16px}.heroabout{font-size:17px}.heroTxt .role{font-size:15px}.btn{font-size:14px;padding:11px 20px}.tkb p{font-size:15px}.tkb h4{font-size:15px}.tkcall{font-size:16px}}
.realform{display:flex;flex-direction:column;gap:10px}
.realform input,.realform textarea{font:inherit;font-size:14px;color:var(--ink);background:rgba(4,9,25,.6);border:1px solid #23356e;border-radius:10px;padding:11px 13px;outline:none;width:100%}
.realform input:focus,.realform textarea:focus{border-color:var(--b2);box-shadow:0 0 0 3px rgba(31,99,255,.25)}
.realform button{border:0;font:inherit;font-weight:600}
.fnote{color:var(--mute);font-size:12px}
.wafab{position:fixed;right:18px;bottom:18px;width:54px;height:54px;border-radius:50%;background:#1f63ff;display:grid;place-items:center;box-shadow:0 0 0 6px rgba(31,99,255,.2),0 10px 30px rgba(0,0,0,.5);z-index:60}
.wafab svg{width:26px;height:26px;fill:none;stroke:#fff;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
@media(max-width:700px){.gnav.fixed .links{display:none}main{padding-top:84px}.emblem{max-width:120px;margin:8px auto 0}.sec{padding-block:24px}}
.svc p,.svc small{font-size:14px}
@media(prefers-reduced-motion:reduce){.sec .site{opacity:1;transform:none;transition:none}html{scroll-behavior:auto}}
</style>
</head>
<body>
<div class="space"><video autoplay muted loop playsinline poster="img/space.jpg"><source src="img/space.mp4" type="video/mp4"></video></div>
<div class="gnav fixed"><span class="logo">SM <i>ZUBAYER</i></span><span class="links"><a href="#work">Work</a><a href="#awards">Awards</a><a href="#services">Services</a><a href="#experience">About</a></span><span class="gr"><a class="btn w" href="#contact">Start a project</a><a class="ib" title="WhatsApp" href="https://wa.me/8801721084848" target="_blank" rel="noopener"><svg viewBox="0 0 24 24"><path d="M3 21l1.6-4.6A9 9 0 1 1 8 19.6z"/><path d="M9 8.5c0 3.5 3 6.5 6.5 6.5l1-1.6-2-1-1 1a5 5 0 0 1-2.4-2.4l1-1-1-2z"/></svg></a><a class="ib" title="Email" href="mailto:zubayerveo3@gmail.com"><svg viewBox="0 0 24 24"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="M3 7l9 6 9-6"/></svg></a></span></div>
<main>
<section class="sec" id="home"><div class="wrap"><div class="site">
      
      <div class="cover"><img src="img/banner.jpg" alt="AI Visual Storyteller cover photo"></div>
      <div class="heroTxt">
        <div>
          <h2>Cinematic AI ads, music videos &amp; films</h2>
          <div class="tag script">Dreams • Designs • Dimensions</div>
          <div class="role">Mohammad Zubayer · AI Visualizer &amp; Video Editor</div>
          <p class="heroabout">I'm an AI visual storyteller who turns ideas into finished films. From concept and script to AI-generated scenes, motion graphics and the final edit, I build AI commercials, music videos and short films that look cinematic and say something. I use AI as a production tool; the story, direction and craft are mine.</p>
        </div>
        <div class="emblem" aria-hidden="true"><svg viewBox="0 0 120 120"><defs><radialGradient id="eg" cx="50%" cy="50%" r="50%"><stop offset="0" stop-color="#5b8cff" stop-opacity=".55"/><stop offset="1" stop-color="#1f63ff" stop-opacity="0"/></radialGradient></defs><circle cx="60" cy="60" r="58" fill="url(#eg)"/><g class="ring" fill="none" stroke="#a9c4ff" stroke-width="1.5"><circle cx="60" cy="60" r="44" stroke-dasharray="4 7" opacity=".6"/><path d="M60 22l14 24M98 60l-24 14M60 98L46 74M22 60l24-14M87 33l-13 13M87 87L74 74M33 87l13-13M33 33l13 13" stroke="#5b8cff" stroke-width="2"/></g><circle cx="60" cy="60" r="30" fill="#0a1638" stroke="#5b8cff" stroke-width="2"/><path d="M53 47l20 13-20 13z" fill="#eef3ff"/></svg></div>
      </div>
    </div></div></section>
<section class="sec" id="awards"><div class="wrap"><div class="site"><div class="liveico" aria-hidden="true"><svg viewBox="0 0 64 64"><g fill="none" stroke="#a9c4ff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 10h24v14a12 12 0 0 1-24 0z"/><path d="M20 14h-7a7 7 0 0 0 7 9M44 14h7a7 7 0 0 1-7 9M32 36v8M24 52h16M26 44h12v8H26z"/></g><g class="tw"><path d="M50 6l1.5 4 4 1.5-4 1.5L50 17l-1.5-4-4-1.5 4-1.5z" fill="#eef3ff"/></g><rect class="sweep" x="16" y="8" width="6" height="34" fill="#eef3ff" opacity=".35" transform="skewX(-20)"/></svg></div>
      <h2 class="sh2">Awards &amp; Recognition</h2>
      <p class="sub">Two awards, earned for the work itself.</p>

      <div class="ablock hero2">
        <div class="aimg wide"><img src="img/st_cheque.jpg" alt="Receiving the PRISM Honourable Mention on stage"></div>
        <div>
          <span class="ey">Award · AI Music Video</span>
          <h3 class="ah">PRISM AI Creative Awards 2026</h3>
          <p class="sub" style="font-size:14px;color:#c9d4f0">My AI music video was selected as one of 15 finalists from 5,000+ submissions, then awarded an Honourable Mention.</p>
          <div class="facts"><span>Top 15 finalist</span><span>Honourable Mention</span><span>19 Nov 2026</span></div>
          <a class="btn p" href="https://www.youtube.com/watch?v=PnCxMtOKoVk" target="_blank" rel="noopener">Watch the winning film</a>
        </div>
      </div>

      <div class="ablock rev2 small">
        <div>
          <span class="ey">Award · Training</span>
          <h3 class="ah">Career Excellence Award</h3>
          <p class="sub" style="font-size:14px;color:#c9d4f0">For outstanding achievement &amp; professional growth, presented by Creative IT Institute's Career &amp; Placement Department.</p>
          <div class="facts"><span>Creative IT Institute</span><span>Career &amp; Placement Dept.</span><span>2025</span></div>
        </div>
        <div class="aduo"><div class="aimg tro"><img src="img/cit_trophy.jpg" alt="Career Excellence Award trophy, Creative IT Institute 2025"></div><div class="aimg"><img src="img/cit_award.jpg" alt="Receiving the Career Excellence Award at Creative IT Institute"></div></div>
      </div>

      <h3 class="ah" style="margin-top:26px;font-size:15px">Open the folders</h3>
      <div class="folders">
        <div class="fcell"><div class="folder" data-set="crest" role="button" tabindex="0" aria-expanded="false"><div class="fback"></div><div class="ffront"><span class="disp">Award crests</span><small>PRISM · Creative IT</small></div></div><b>Award crests</b></div>
        <div class="fcell"><div class="folder" data-set="stage" role="button" tabindex="0" aria-expanded="false"><div class="fback"></div><div class="ffront"><span class="disp">On stage</span><small>PRISM · 3 photos</small></div></div><b>On stage</b></div>
        <div class="fcell"><div class="folder" data-set="cert" role="button" tabindex="0" aria-expanded="false"><div class="fback"></div><div class="ffront"><span class="disp">Certificates</span><small>Training · 6 files</small></div></div><b>Training &amp; certificates</b></div>
      </div>
      <p class="hint" id="fhint">Tap a folder to open it</p>
      <div id="fopen" hidden><h4 class="fot" id="ftitle"></h4><div class="certs" id="certgrid"></div></div>
    </div></div></section>
<section class="sec" id="work"><div class="wrap"><div class="site" style="text-align:center"><div class="wbg" aria-hidden="true"><div class="wbgi"><img class="wb" src="img/w_base.jpg" alt=""><img class="wl" src="img/w_sq.png" alt="" style="left:0.00%;top:39.32%;width:34.39%;height:60.68%;--d:0s"><img class="wl" src="img/w_gr.png" alt="" style="left:19.74%;top:9.56%;width:11.36%;height:18.28%;--d:1.1s"><img class="wl" src="img/w_mg.png" alt="" style="left:34.99%;top:23.91%;width:11.66%;height:17.00%;--d:2.3s"><img class="wl" src="img/w_gp.png" alt="" style="left:55.02%;top:20.72%;width:14.65%;height:24.97%;--d:0.5s"><img class="wl" src="img/w_cl.png" alt="" style="left:79.55%;top:35.60%;width:14.06%;height:24.97%;--d:1.7s"><img class="wl" src="img/w_el.png" alt="" style="left:69.98%;top:51.54%;width:10.17%;height:16.47%;--d:2.9s"><img class="wl" src="img/w_ae.png" alt="" style="left:40.07%;top:61.11%;width:10.47%;height:15.94%;--d:3.6s"></div></div><div class="liveico" aria-hidden="true"><svg viewBox="0 0 64 64"><circle class="rp" cx="32" cy="32" r="14" fill="none" stroke="#5b8cff" stroke-width="2"/><circle class="rp d2" cx="32" cy="32" r="14" fill="none" stroke="#5b8cff" stroke-width="2"/><circle cx="32" cy="32" r="14" fill="#1f63ff"/><path d="M28 25l11 7-11 7z" fill="#fff"/></svg></div>
      <h2 class="sh2">Some of my</h2>
      <div class="script" style="font-size:clamp(30px,4vw,44px);color:var(--b3);margin-top:2px">featured work</div>
      <div class="tabs ctabs" id="ctabs"><span class="on" data-k="ads">AI Promo</span><span data-k="songs">AI Music Video</span><span data-k="film">AI Short Film</span><span data-k="reels">Reels</span></div>
      <div class="car" id="car"><button class="arr l" id="prev" aria-label="Previous">‹</button><div class="track" id="track"></div><button class="arr r" id="next" aria-label="Next">›</button></div>
      <div class="dots" id="dots"></div>
    </div></div></section>
<section class="sec" id="services"><div class="wrap"><div class="site"><div class="liveico" aria-hidden="true"><svg viewBox="0 0 64 64"><g class="spin6"><g fill="none" stroke="#a9c4ff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="32" cy="32" r="9"/><path d="M32 12v6M32 46v6M12 32h6M46 32h6M18 18l4 4M42 42l4 4M18 46l4-4M42 22l4-4"/></g></g><g class="tw"><path d="M50 8l1.5 4 4 1.5-4 1.5L50 19l-1.5-4-4-1.5 4-1.5z" fill="#eef3ff"/></g></svg></div>
      <div class="split">
        <div>
          <h2 class="sh2">What I Create</h2><p class="sub">AI is my production tool. The concept, story and final edit are craft.</p>
          <div class="svc">
            <div><span class="ico"><svg viewBox="0 0 24 24"><path d="M3 11l14-6v14L3 13z"/><path d="M7 13v5h3"/></svg></span><b>AI Commercials</b><small>Product and brand films built with AI, finished in the edit.</small></div>
            <div><span class="ico"><svg viewBox="0 0 24 24"><circle cx="7" cy="18" r="3"/><circle cx="18" cy="16" r="3"/><path d="M10 18V5l11-2v13"/></svg></span><b>AI Music Videos</b><small>Story-led visuals with consistent characters.</small></div>
            <div><span class="ico"><svg viewBox="0 0 24 24"><rect x="2" y="6" width="20" height="13" rx="2"/><path d="M2 10h20M7 6l-2 4M12 6l-2 4M17 6l-2 4"/></svg></span><b>AI Short Films</b><small>Script, storyboard and cinematic camera.</small></div>
            <div><span class="ico"><svg viewBox="0 0 24 24"><path d="M4 4h16v12H4z"/><path d="M8 20h8M12 16v4"/><path d="M8 8l3 2-3 2"/></svg></span><b>Video Editing</b><small>Commercial, social and music edits.</small></div>
            <div><span class="ico"><svg viewBox="0 0 24 24"><path d="M4 18c4-10 8-10 16-12"/><circle cx="4" cy="18" r="2"/><circle cx="20" cy="6" r="2"/></svg></span><b>Motion Graphics</b><small>Animated type, logo reveals and ad graphics.</small></div>
          </div>
        </div>
        <div class="svport"><svg class="orb bk" viewBox="0 0 100 60" aria-hidden="true"><ellipse cx="50" cy="30" rx="48" ry="14"/><ellipse class="run" cx="50" cy="30" rx="48" ry="14" pathLength="100"/></svg><img src="img/s4_port.png" alt="Mohammad Zubayer working on a MacBook"><svg class="orb front" viewBox="0 0 100 60" aria-hidden="true"><path d="M2 30 A48 14 0 0 0 98 30"/><path class="run" d="M2 30 A48 14 0 0 0 98 30" pathLength="100"/></svg></div>
      </div>
    </div></div></section>
<section class="sec" id="why"><div class="wrap"><div class="site"><div class="liveico" aria-hidden="true"><svg viewBox="0 0 64 64"><circle cx="32" cy="32" r="22" fill="none" stroke="#23356e" stroke-width="2"/><circle cx="32" cy="32" r="13" fill="none" stroke="#2f56c9" stroke-width="2"/><circle class="rp" cx="32" cy="32" r="6" fill="none" stroke="#a9c4ff" stroke-width="2"/><circle cx="32" cy="32" r="4" fill="#a9c4ff"/><g class="spin6"><path d="M32 32L32 10" stroke="#5b8cff" stroke-width="2"/></g></svg></div>
      <div class="why">
        <div>
          <span class="ey">Why work with me</span>
          <h2 class="sh2" style="margin-top:6px">Creating content is easy. Creating impact is different.</h2>
          <p class="sub" style="font-size:14px;color:#c9d4f0;margin-top:12px">In a world where everyone is creating content, attention has become the real competition. I combine creative storytelling, human psychology, motion design and AI-powered production to create visual experiences that help brands communicate better, stand out and connect with their audience.</p>
        </div>
        <div class="whyimg"><div class="whyin"><img class="wb" src="img/why_base.jpg" alt="Mohammad Zubayer in his video editing workspace"><img class="wf" src="img/why_p1.png" alt="" style="left:3.59%;top:7.97%;width:26.71%;--wd:4.20s;--wl:-0.0s"><img class="wf" src="img/why_p2.png" alt="" style="left:12.76%;top:28.71%;width:20.73%;--wd:4.75s;--wl:-0.7s"><img class="wf" src="img/why_p3.png" alt="" style="left:4.63%;top:41.31%;width:19.14%;--wd:5.30s;--wl:-1.4s"><img class="wf" src="img/why_p4.png" alt="" style="left:70.02%;top:2.39%;width:24.48%;--wd:5.85s;--wl:-2.1s"><img class="wf" src="img/why_p5.png" alt="" style="left:73.76%;top:17.94%;width:25.52%;--wd:6.40s;--wl:-2.8s"><img class="wf" src="img/why_i1.png" alt="" style="left:7.97%;top:59.17%;width:6.38%;--wd:6.95s;--wl:-3.5s"><img class="wf" src="img/why_i2.png" alt="" style="left:7.97%;top:65.23%;width:6.38%;--wd:7.50s;--wl:-4.2s"><img class="wf" src="img/why_i3.png" alt="" style="left:7.97%;top:71.37%;width:6.38%;--wd:8.05s;--wl:-4.9s"><img class="wf" src="img/why_i4.png" alt="" style="left:7.97%;top:77.51%;width:6.38%;--wd:8.60s;--wl:-5.6s"><img class="wf" src="img/why_i5.png" alt="" style="left:7.97%;top:83.73%;width:6.38%;--wd:9.15s;--wl:-6.3s"></div></div>
      </div>
      <blockquote class="pq">Everyone can create content. But not everyone can capture attention. And even fewer know how to turn that attention into meaningful business impact.</blockquote>
      <div class="diff">
        <div><b>01</b><h4>Attention-driven creativity</h4><p>Visuals that make people pause, look and engage. Not just good-looking, but worth watching.</p></div>
        <div><b>02</b><h4>Psychology meets creativity</h4><p>Curiosity, emotion and perception shape every concept. People remember what makes them feel.</p></div>
        <div><b>03</b><h4>Storytelling that communicates</h4><p>Narrative, motion and cinematic technique turn products and ideas into stories people remember.</p></div>
        <div><b>04</b><h4>Creativity with business purpose</h4><p>Awareness, promotion or engagement: every creative decision serves the goal.</p></div>
        <div><b>05</b><h4>AI production, human direction</h4><p>Knowing which tools to use, how to direct them and how to keep it all consistent.</p></div>
        <div><b>06</b><h4>From concept to final experience</h4><p>Idea, script, storyboard, AI generation, motion, edit and voiceover, all in one hand.</p></div>
      </div>
      <h3 class="ah" style="margin-top:22px;font-size:15px">What I aim to deliver</h3>
      <div class="mq" aria-label="What I aim to deliver"><div class="mqt"><div class="facts vals"><span>Stronger audience attention</span><span>More memorable brand communication</span><span>Better product presentation</span><span>More engaging ad concepts</span><span>Clearer business ideas</span><span>Stronger visual identity</span><span>More efficient production</span><span>Content aligned with marketing goals</span></div><div class="facts vals" aria-hidden="true"><span>Stronger audience attention</span><span>More memorable brand communication</span><span>Better product presentation</span><span>More engaging ad concepts</span><span>Clearer business ideas</span><span>Stronger visual identity</span><span>More efficient production</span><span>Content aligned with marketing goals</span></div></div></div>
      <p class="disc">Creative work supports these goals. Real results also depend on the product, market, audience, distribution and overall marketing strategy.</p>
      <p class="closer">I don't just focus on what people see. I focus on what makes them <span>stop, feel, remember and act.</span></p>
    </div></div></section>
<section class="sec" id="process"><div class="wrap"><div class="site"><div class="liveico" aria-hidden="true"><svg viewBox="0 0 64 64"><g class="glow"><circle cx="32" cy="26" r="14" fill="#5b8cff" opacity=".3"/></g><g fill="none" stroke="#a9c4ff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M24 34a11 11 0 1 1 16 0c-2 2-3 4-3 6H27c0-2-1-4-3-6z"/><path d="M27 46h10M29 51h6"/></g><g class="tw"><path d="M50 8l1.5 4 4 1.5-4 1.5L50 19l-1.5-4-4-1.5 4-1.5z" fill="#eef3ff"/></g></svg></div>
      <h2 class="sh2">How a project comes together</h2>
      <div class="proc" id="proc"><div class="rail"><i id="fill"></i></div>
        <div class="step"><span class="n">01</span><div><h4>Concept</h4><p>We agree on the idea, audience and the feeling of the film.</p></div>
          <div class="ui"><div class="hd">Brief <em>STEP 01</em></div><div class="prompt">Product: <u>perfume</u> · Mood: <u>night city, gold light</u> · Length: <u>30s</u></div></div></div>
        <div class="step"><span class="n">02</span><div><h4>Script &amp; storyboard</h4><p>I write the story and plan every shot and camera move.</p></div>
          <div class="ui"><div class="hd">Storyboard <em>8 SHOTS</em></div><div class="sb"><div><svg viewBox="0 0 80 50" preserveAspectRatio="xMidYMid slice"><rect width="80" height="50" fill="#0b1638"/><g fill="none" stroke="#a9c4ff" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M2 44h76M6 44V28h8v16M16 44V20h9v24M27 44V31h7v13M36 44V16h10v28M48 44V26h8v18M58 44V22h9v22M69 44V30h7v14"/><circle cx="66" cy="10" r="4"/></g><text x="4" y="10" fill="#5b8cff" font-size="7" font-family="Inter">01</text></svg></div><div><svg viewBox="0 0 80 50" preserveAspectRatio="xMidYMid slice"><rect width="80" height="50" fill="#0b1638"/><g fill="none" stroke="#a9c4ff" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M34 18h12v4h-12zM31 22h18v20a3 3 0 0 1-3 3H34a3 3 0 0 1-3-3z"/><path d="M36 30h8M22 14l6 6M58 14l-6 6M40 6v6"/></g><text x="4" y="10" fill="#5b8cff" font-size="7" font-family="Inter">02</text></svg></div><div><svg viewBox="0 0 80 50" preserveAspectRatio="xMidYMid slice"><rect width="80" height="50" fill="#0b1638"/><g fill="none" stroke="#a9c4ff" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M44 20h10v22H44zM46 16h6v4h-6z"/><path d="M42 22c-6-2-10-2-16 1M40 18c-6-5-12-6-20-4M42 26c-5 1-9 3-13 7" stroke-dasharray="2 3"/><path d="M58 30c4 0 7 2 9 6l-8 6"/></g><text x="4" y="10" fill="#5b8cff" font-size="7" font-family="Inter">03</text></svg></div><div><svg viewBox="0 0 80 50" preserveAspectRatio="xMidYMid slice"><rect width="80" height="50" fill="#0b1638"/><g fill="none" stroke="#a9c4ff" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M2 38h76"/><path d="M35 20h10v18H35zM37 16h6v4h-6z"/><path d="M35 40h10v6H35z" opacity=".4"/><path d="M14 46h14M52 46h14"/></g><text x="4" y="10" fill="#5b8cff" font-size="7" font-family="Inter">04</text></svg></div></div></div></div>
        <div class="step"><span class="n">03</span><div><h4>Generate</h4><p>AI images and video shots, kept consistent in look and character.</p></div>
          <div class="ui genui"><div class="hd"><i class="gdot"></i>Generating · Shot 03 <em>VEO 3 · KLING</em></div><div class="grow"><div class="gframe"><svg viewBox="0 0 60 60" preserveAspectRatio="xMidYMid slice"><defs><linearGradient id="gtk" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#0d2a7a"/><stop offset="1" stop-color="#040919"/></linearGradient><linearGradient id="gbt" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#5b8cff"/><stop offset=".5" stop-color="#dfe8ff"/><stop offset="1" stop-color="#1f63ff"/></linearGradient></defs><rect width="60" height="60" fill="url(#gtk)"/><rect x="2" y="30" width="8" height="30" fill="#0a1638" opacity=".9"/><rect x="11" y="22" width="7" height="38" fill="#0a1638" opacity=".9"/><rect x="46" y="26" width="7" height="34" fill="#0a1638" opacity=".9"/><rect x="54" y="34" width="6" height="26" fill="#0a1638" opacity=".9"/><rect x="4" y="34" width="1.5" height="1.5" fill="#a9c4ff" opacity=".7"/><rect x="7" y="40" width="1.5" height="1.5" fill="#a9c4ff" opacity=".7"/><rect x="13" y="27" width="1.5" height="1.5" fill="#a9c4ff" opacity=".7"/><rect x="15" y="33" width="1.5" height="1.5" fill="#a9c4ff" opacity=".7"/><rect x="48" y="30" width="1.5" height="1.5" fill="#a9c4ff" opacity=".7"/><rect x="50" y="38" width="1.5" height="1.5" fill="#a9c4ff" opacity=".7"/><rect x="56" y="40" width="1.5" height="1.5" fill="#a9c4ff" opacity=".7"/><circle cx="30" cy="30" r="16" fill="#5b8cff" opacity=".18"/><rect x="26" y="20" width="8" height="4" rx="1" fill="#a9c4ff"/><rect x="22" y="24" width="16" height="22" rx="3" fill="url(#gbt)"/><rect x="22" y="48" width="16" height="4" rx="2" fill="#5b8cff" opacity=".25"/></svg><i class="gnoise"></i><i class="gscan"></i><span class="gstage">Denoising frames</span></div><div class="gside"><div class="gprompt"><span>›</span><b>cinematic product shot, neon city, slow push-in, 4K</b></div><div class="gbar"><i></i></div><div class="gmeta"><span class="gpct">0%</span><span>8s · 24fps · 16:9</span></div></div></div></div></div>
        <div class="step"><span class="n">04</span><div><h4>Edit &amp; finish</h4><p>Pacing, sound, colour and motion graphics bring it together.</p></div>
          <div class="ui"><div class="hd">The story takes shape <em>SEQUENCE 01</em></div><div class="trk"><span>V1</span><b>Hook</b><b>Story</b><b>Payoff</b></div><div class="trk"><span>V2</span><b class="l">Motion graphics</b><b class="l">Colour</b></div><div class="trk"><span>A1</span><div class="wave"></div></div></div></div>
        <div class="step"><span class="n">05</span><div><h4>Deliver</h4><p>Final film in every size you need, with one round of changes.</p></div>
          <div class="ui dlui"><div class="hd">Project delivered <em class="dlok">DONE</em></div><div class="dlrow"><div class="dlck"><svg viewBox="0 0 44 44" aria-hidden="true"><circle class="dlc" cx="22" cy="22" r="19"/><path class="dlp" d="M13 22.5l6 6 12-13"/></svg></div><div class="dlside"><div class="dlfile"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 3h8l5 5v13H6z M14 3v5h5" fill="none" stroke="#a9c4ff" stroke-width="1.6" stroke-linejoin="round"/><path d="M10.5 12.5v5l4-2.5z" fill="#a9c4ff"/></svg><b>final_cut_4K.mp4</b><span class="dlst"><i class="s1">Sending…</i><i class="s2">Sent to client ✓</i></span></div><div class="dlbar"><i></i></div><div class="deliv"><span>16:9 YouTube</span><span>9:16 Reels</span><span>1:1 Feed</span><span>4K master</span></div></div></div></div></div>
      </div>
    </div></div></section>
<section class="sec" id="experience"><div class="wrap"><div class="site">
      <h2 class="sh2">Experience</h2>
      <div class="exw"><div class="exl"><div class="tl live">
        <div><b>AI Content Creator</b> <em>Mar 2025 – Present</em><span>Rainforest Agency · AI ads, promo videos, prompts, cinematic sequences</span></div>
        <div><b>Video Editor &amp; Motion Graphics Designer</b> <em>Jul 2024 – Mar 2025</em><span>Arialkhan E-commerce Ltd. · product and social videos</span></div>
        <div><b>Video Editor</b> <em>Feb – Jun 2024</em><span>Mariners Group · editing and post-production</span></div>
        <div><b>Motion Graphics Artist</b> <em>Feb – Jun 2024</em><span>Peawal Food · promotional motion graphics</span></div>
      </div>
      </div><div class="expic"><div class="exph"><img src="img/p_desk.jpg" alt="Mohammad Zubayer surrounded by holographic motion graphics"><i class="sheen"></i><i class="flowfx"></i></div><div class="exico" aria-hidden="true"><svg viewBox="0 0 160 160">
        <defs><radialGradient id="xg"><stop offset="0" stop-color="#1f63ff" stop-opacity=".45"/><stop offset="1" stop-color="#1f63ff" stop-opacity="0"/></radialGradient></defs>
        <circle cx="80" cy="72" r="70" fill="url(#xg)"/>
        <g class="reel"><circle cx="80" cy="64" r="40" fill="#0b1638" stroke="#5b8cff" stroke-width="2.5"/><circle cx="80" cy="64" r="7" fill="#a9c4ff"/>
          <circle cx="80" cy="40" r="9" fill="#040919" stroke="#2f56c9" stroke-width="2"/><circle cx="80" cy="88" r="9" fill="#040919" stroke="#2f56c9" stroke-width="2"/><circle cx="56" cy="64" r="9" fill="#040919" stroke="#2f56c9" stroke-width="2"/><circle cx="104" cy="64" r="9" fill="#040919" stroke="#2f56c9" stroke-width="2"/></g>
        <rect x="20" y="118" width="120" height="30" rx="7" fill="#0b1638" stroke="#23356e"/>
        <rect x="27" y="124" width="34" height="8" rx="2" fill="#2a3f86"/><rect x="64" y="124" width="28" height="8" rx="2" fill="#3a55b0"/><rect x="95" y="124" width="38" height="8" rx="2" fill="#2a3f86"/>
        <rect x="27" y="136" width="52" height="6" rx="2" fill="#1d2e66"/><rect x="82" y="136" width="51" height="6" rx="2" fill="#1d2e66"/>
        <g class="ph"><line x1="30" y1="114" x2="30" y2="150" stroke="#eef3ff" stroke-width="1.6"/><path d="M26 112h8l-4 5z" fill="#eef3ff"/></g>
      </svg></div></div></div>
    </div></div></section>
<section class="sec" id="toolkit"><div class="wrap"><div class="site">
      <div class="tk3">
        <div class="tkl">
          <h2 class="sh2">My AI toolkit</h2>
          <p class="sub">From budget-friendly tools to premium models, I pick what each project needs.</p>
          <div class="tkb"><h4>Studio quality, without the studio</h4><p>A traditional commercial shoot needs sets, crew, actors, locations and VFX, and can cost lakhs of taka. Many of the shots I create would be costly or impossible to film. AI lets me deliver cinematic, professional visuals at a fraction of that budget.</p></div>
          <div class="tkb"><h4>The right tool for every budget</h4><p>I start with fast, low-cost tools for ideas and tests, and move to high-end models when the project calls for top quality.</p></div>
        </div>
        <div class="tkr"><div class="tkimg" aria-label="Mohammad Zubayer at a laptop, with Claude, After Effects and ElevenLabs logos floating around him"><svg class="morb" viewBox="0 0 100 100" aria-hidden="true"><ellipse cx="52" cy="50" rx="47" ry="17" transform="rotate(-14 52 50)"/><ellipse class="run" cx="52" cy="50" rx="47" ry="17" transform="rotate(-14 52 50)" pathLength="100"/></svg><img class="mp" src="img/m_port.png" alt=""><img class="ml" src="img/lg_claude.png" alt="Claude logo" style="left:8%;top:6%;width:20%;--d:0s;--ry:-14deg"><img class="ml" src="img/lg_ae.png" alt="After Effects logo" style="left:0%;top:36%;width:21%;--d:1.6s;--ry:12deg"><img class="ml" src="img/lg_eleven.png" alt="ElevenLabs logo" style="left:76%;top:4%;width:21%;--d:0.9s;--ry:-10deg"></div><div class="tkb"><h4>What today's AI can deliver</h4><div class="chips"><span>4K upscaled visuals</span><span>Consistent characters</span><span>Realistic motion &amp; camera moves</span><span>Bangla &amp; English voiceovers</span><span>Motion graphics &amp; final edit</span></div></div></div>
      </div>
      <div class="tk4"><div class="tkcall">AI is changing how brands advertise. Businesses that don't adapt now risk falling behind.</div></div>
    </div></div></section>
<section class="sec" id="contact"><div class="wrap"><div class="site"><div class="liveico" aria-hidden="true"><svg viewBox="0 0 64 64"><g class="fly"><g fill="none" stroke="#a9c4ff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M8 30l46-18-14 42-9-16z"/><path d="M31 38l23-26"/></g></g><path class="trail" d="M6 50c6-2 10-6 14-10" fill="none" stroke="#5b8cff" stroke-width="2" stroke-dasharray="2 4"/></svg></div>
      <div class="contact">
        <div>
          <h2>Let's create something that matters</h2>
          <p class="sub" style="font-size:13px;color:#c9d4f0;margin-top:8px">Have a product to promote, a brand to build or an idea worth sharing? Let's turn your vision into a compelling visual experience.</p>
          <div class="ctabar"><a class="btn p" href="https://wa.me/8801721084848" target="_blank" rel="noopener">Let's Work Together</a><a class="btn g" href="#work">Explore My Work</a></div>
          <ul class="cl">
            <li><span>WhatsApp</span><a href="https://wa.me/8801721084848" target="_blank" rel="noopener">+880 1721-084848</a></li>
            <li><span>Email</span><a href="mailto:zubayerveo3@gmail.com">zubayerveo3@gmail.com</a></li>
            <li><span>YouTube</span><a href="https://www.youtube.com/@zubayerveo3" target="_blank" rel="noopener">@zubayerveo3</a></li>
            <li><span>Facebook</span>Mind Motion</li>
          </ul>
        </div>
        <form class="form realform" id="cform"><input name="name" placeholder="Your name" required><input name="email" type="email" placeholder="Email" required><input name="type" placeholder="Project type (AI Ad, Music Video…)"><textarea name="msg" rows="4" placeholder="Tell me about your project" required></textarea><button class="btn p" type="submit">Send Message</button><small class="fnote">Opens your email app with the message ready to send.</small></form>
      </div>
      <div class="foot"><span class="logo" style="font-size:13px">SM <i>ZUBAYER</i></span><span class="script">Dreams • Designs • Dimensions</span><span>© 2026 Mohammad Zubayer</span></div>
    </div></div></section>
</main>
<a class="wafab" href="https://wa.me/8801721084848" target="_blank" rel="noopener" aria-label="Chat on WhatsApp"><svg viewBox="0 0 24 24"><path d="M3 21l1.6-4.6A9 9 0 1 1 8 19.6z"/><path d="M9 8.5c0 3.5 3 6.5 6.5 6.5l1-1.6-2-1-1 1a5 5 0 0 1-2.4-2.4l1-1-1-2z"/></svg></a>
<script>
(()=>{const g=document.querySelector('.genui');if(!g)return;const pc=g.querySelector('.gpct'),st=g.querySelector('.gstage'),T=7000,t0=performance.now();
const L=[[0,'Writing prompt'],[.3,'Denoising frames'],[.6,'Rendering motion'],[.8,'Upscaling to 4K'],[.88,'Done ✓']];
const an=g.querySelector('.gbar i');const tick=n=>{const A=an.getAnimations&&an.getAnimations()[0];const f=A&&A.currentTime!=null?(A.currentTime%T)/T:((n-t0)%T)/T;const p=f<.3?0:f>.8?100:Math.round((f-.3)/.5*100);pc.textContent=p+'%';let s='';L.forEach(([a,b])=>{if(f>=a)s=b});if(st.textContent!==s)st.textContent=s;requestAnimationFrame(tick)};requestAnimationFrame(tick)})();

{
const steps=[...document.querySelectorAll('.step')],fill=document.getElementById('fill'),proc=document.getElementById('proc');
const upd=()=>{const mid=innerHeight*.6;let last=-1;steps.forEach((s,i)=>{const r=s.getBoundingClientRect();const on=r.top<mid;s.classList.toggle('on',on);if(on)last=i});
  const pr=proc.getBoundingClientRect();fill.style.height=last<0?'0':Math.min(pr.height-12,(steps[last].getBoundingClientRect().top-pr.top)+steps[last].offsetHeight/2)+'px'};
addEventListener('scroll',upd,{passive:true});addEventListener('resize',upd);upd();
/* Videos by category: [youtubeId, title, fallback image, 't'=vertical | 'w'=wide]. DEF = video shown first in its tab */
const V={ads:[["K-xK_U_CEaU","AI Promo","p_neon","t"],["PgGE7PpWRQk","AI Promo","p_orbit","t"],["S92NTjugij0","AI Promo","p_holo","t"],["ISkrftTMoX4","AI Commercial","p_desk","w"],["DmIqO4CCz4A","AI Commercial","space","w"],["8a8z1UldCpo","HSC preparation app · AI promo","p_orbit","w"],["X3MJvTNnnWY","Lip balm · AI promo","p_neon","t"],["CFv_lUKYtwM","Guest wear · AI promo","p_holo","t"]],
songs:[["PnCxMtOKoVk","Award-winning AI music video","p_orbit","w"],["bELZfDthUPI","AI Music Video","p_neon","w"],["wkz0i_V9oyQ","AI Music Video","p_holo","w"],["-DIW30whOKs","AI Music Video","p_desk","w"],["ZRa-LGxsTnE","AI Music Video","portrait","w"],["wUkLVr4lb9w","AI Song","p_desk","t"],["RWX2qCjCYtw","AI Rap Song","p_neon","w"],["TzLkPATfvn8","Save electricity · AI song","p_orbit","t"]],
film:[["XjWON2H0J_U","AI Short Film","p_holo","w"],["HDoDpXz6bDA","Children of the Same Mother · AI short film","portrait","w"],["VkkaE51k7aA","Dignity of Women · AI short film","p_desk","w"],["L4BiUsOqUBk","Zero Electricity Bill · AI documentary","space","w"]],
reels:[["VuQMND2x6DQ","Talking head reel","portrait","t"]]};
const DEF={ads:"S92NTjugij0",songs:"PnCxMtOKoVk"};
const track=document.getElementById('track'),dots=document.getElementById('dots'),car=document.getElementById('car'),pv=document.getElementById('prev'),nx=document.getElementById('next');let kind='ads';
const build=()=>{const L=V[kind];track.className='track';
  if(!L.length){track.innerHTML='<p class="soon">New AI short films are coming soon.</p>';dots.innerHTML='';pv.hidden=nx.hidden=true;return}
  pv.hidden=nx.hidden=L.length<2;
  track.innerHTML=L.map(([id,t,img,o])=>`<a class="vid ${o}" data-id="${id}" data-o="${o}" href="https://www.youtube.com/watch?v=${id}" target="_blank" rel="noopener" style="display:block;color:inherit;text-decoration:none"><div class="th" style="background-image:url(https://i.ytimg.com/vi/${id}/hqdefault.jpg),url(img/${img}.jpg)"></div><span class="play"></span><span class="lab">${t}</span></a>`).join('');
  dots.innerHTML=L.map(()=>'<i></i>').join('');
  const cards=[...track.children];cards.forEach(c=>c.addEventListener('click',e=>{e.preventDefault();if(!c.classList.contains('act')){go(cards.indexOf(c))}else openV(c)}));
  const d=Math.max(0,L.findIndex(x=>x[0]===DEF[kind]));track.scrollLeft=0;requestAnimationFrame(()=>go(d,'auto'))};
const cur=()=>{const cards=[...track.querySelectorAll('.vid:not(.vprobe)')],m=track.getBoundingClientRect().left+track.clientWidth/2;let b=0,d=1e9;cards.forEach((c,i)=>{const r=c.getBoundingClientRect(),x=Math.abs(r.left+r.width/2-m);if(x<d){d=x;b=i}});return b};
const placeArr=()=>{let pr=track.querySelector('.vprobe');if(!pr){pr=document.createElement('div');pr.className='vid w vprobe';pr.setAttribute('aria-hidden','true');pr.style.cssText='position:absolute;visibility:hidden;pointer-events:none;left:0;top:0';track.appendChild(pr)}const w=pr.offsetWidth,cx=car.clientWidth/2;pv.style.left=Math.max(4,cx-w/2-54)+'px';nx.style.left=Math.min(car.clientWidth-44,cx+w/2+14)+'px';nx.style.right='auto'};
const mark=()=>{const i=cur();[...track.querySelectorAll('.vid:not(.vprobe)')].forEach((c,j)=>c.classList.toggle('act',j===i));[...dots.children].forEach((c,j)=>c.classList.toggle('on',j===i));placeArr()};
const go=(i,b='smooth')=>{const cs=track.querySelectorAll('.vid:not(.vprobe)');const c=cs[Math.max(0,Math.min(i,cs.length-1))];if(!c)return;track.scrollTo({left:c.offsetLeft-(track.clientWidth-c.offsetWidth)/2,behavior:b});setTimeout(mark,b==='auto'?30:420)};
track.addEventListener('scroll',()=>requestAnimationFrame(mark),{passive:true});
pv.onclick=()=>go(cur()-1);nx.onclick=()=>go(cur()+1);
car.addEventListener('keydown',e=>{if(e.key==='ArrowLeft')go(cur()-1);if(e.key==='ArrowRight')go(cur()+1)});
document.querySelectorAll('#ctabs span').forEach(s=>s.onclick=()=>{document.querySelectorAll('#ctabs span').forEach(x=>x.classList.toggle('on',x===s));kind=s.dataset.k;build()});
build();addEventListener('resize',()=>go(cur(),'auto'));
/* In-page player: zooms in, page behind blurs and dims */
const lb=document.createElement('div');lb.className='lb';lb.hidden=true;lb.innerHTML='<div class="lbin"><button class="lbx" aria-label="Close video">×</button><div class="lbv"></div></div>';document.body.appendChild(lb);
const lbv=lb.querySelector('.lbv');
const openV=c=>{const id=c.dataset.id;lbv.className='lbv '+c.dataset.o;lbv.innerHTML=`<iframe src="https://www.youtube-nocookie.com/embed/${id}?autoplay=1&rel=0&modestbranding=1&playsinline=1" title="Video" allow="autoplay; encrypted-media; picture-in-picture; fullscreen" allowfullscreen></iframe>`;lb.hidden=false;requestAnimationFrame(()=>lb.classList.add('on'));document.documentElement.classList.add('lbopen')};
const closeV=()=>{lb.classList.remove('on');document.documentElement.classList.remove('lbopen');setTimeout(()=>{lb.hidden=true;lbv.innerHTML=''},350)};
lb.addEventListener('click',e=>{if(e.target===lb||e.target.classList.contains('lbx'))closeV()});addEventListener('keydown',e=>{if(e.key==='Escape'&&!lb.hidden)closeV()});
const SETS={crest:{t:'Award crests',p:['hm','finalist','cit_trophy'],i:[['hm','Honourable Mention · AI Music Video','PRISM 2026'],['finalist','Finalist badge','PRISM 2026'],['cit_trophy','Career Excellence Award','Creative IT Institute · 2025']]},
stage:{t:'On stage · PRISM AI Creative Awards 2026',p:['st_cheque','st_cert','st_press'],i:[['st_cheque','Receiving the Honourable Mention','19 Nov 2026'],['st_cert','Finalist certificate, AI Creative Bootcamp','PRISM 2026'],['st_press','All finalists on stage','Photo: SpikeStory']]},
cert:{t:'Training & certificates',p:['c_ve','c_rf','c_prism'],i:[['c_prism','PRISM Finalist + AI Creative Bootcamp','2026'],['c_rf','AI Content Creator Advanced Course','Rainforest · 2025'],['c_ve','Professional Video Editing · A+','Creative IT Institute · 2024'],['c_mg','Motion Graphics & Visual FX · A','Creative IT Institute · 2024–25'],['c_imbd','Social Media Strategic Excellence','IMBD Agency Ltd. · 2026'],['cit_award','Career Excellence Award','Creative IT Institute · 2025']]}};
const R=[['-7deg','-14%'],['5deg','12%'],['-1deg','0%']];
document.querySelectorAll('.folder[data-set]').forEach(f=>{const s=SETS[f.dataset.set];f.querySelector('.fback').insertAdjacentHTML('afterend',s.p.map((p,k)=>`<img class="paper" style="--r:${R[k][0]};--x:${R[k][1]}" src="img/${p}.jpg" alt="">`).join(''))});
const fo=document.getElementById('fopen'),fg=document.getElementById('certgrid'),ft=document.getElementById('ftitle'),fh=document.getElementById('fhint');
const openF=f=>{const was=f.classList.contains('open');document.querySelectorAll('.folder[data-set]').forEach(x=>{x.classList.remove('open','sel');x.setAttribute('aria-expanded','false')});
  if(was){fo.hidden=true;fh.textContent='Tap a folder to open it';return}
  f.classList.add('open','sel');f.setAttribute('aria-expanded','true');const s=SETS[f.dataset.set];ft.textContent=s.t;
  fg.innerHTML=s.i.map(([im,a,b],k)=>`<figure style="--i:${k}"><img src="img/${im}.jpg" alt=""><figcaption>${a}<small>${b}</small></figcaption></figure>`).join('');fo.hidden=false;fh.textContent='Tap the folder again to close'};
document.querySelectorAll('.folder[data-set]').forEach(f=>{f.addEventListener('click',()=>openF(f));f.addEventListener('keydown',e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();openF(f)}})});
const cw=document.getElementById('crowd');if(cw){let h='';for(let k=0;k<64;k++){const r=Math.floor(k/8),c=k%8;if(r>=2&&r<=4&&c>=3&&c<=5)continue;h+=`<i style="--d:${(k*0.37%4).toFixed(2)}s"></i>`}cw.innerHTML=h+'<div class="me"><img src="img/portrait.jpg" alt=""></div>'}
const PF={wa:['WhatsApp','#25D366','<path d="M12 2.5a9.5 9.5 0 0 0-8.2 14.3L2.5 21.5l4.8-1.3A9.5 9.5 0 1 0 12 2.5zm5.3 13.4c-.2.6-1.3 1.2-1.8 1.2-.5.1-1 .2-3.3-.7-2.8-1.1-4.5-3.9-4.7-4.1-.1-.2-1.1-1.5-1.1-2.9s.7-2.1 1-2.4c.3-.3.6-.3.8-.3h.6c.2 0 .4 0 .6.5l.8 2c.1.2.1.4 0 .5l-.4.6-.4.4c-.1.1-.3.3-.1.6.2.3.8 1.3 1.7 2.1 1.2 1 2.1 1.4 2.4 1.5.3.1.5.1.7-.1l.9-1.1c.2-.3.4-.2.7-.1l1.9.9c.3.1.5.2.5.3.1.2.1.7-.1 1.2z"/>'],
ms:['Messenger','#0A7CFF','<path d="M12 2.5C6.7 2.5 2.5 6.4 2.5 11.3c0 2.8 1.4 5.2 3.5 6.8v3.4l3.2-1.8c.9.2 1.8.4 2.8.4 5.3 0 9.5-3.9 9.5-8.8S17.3 2.5 12 2.5zm1 11.8-2.4-2.6-4.7 2.6 5.2-5.5 2.5 2.6 4.6-2.6-5.2 5.5z"/>'],
ig:['Instagram','#E1306C','<path d="M12 7.2A4.8 4.8 0 1 0 12 16.8 4.8 4.8 0 0 0 12 7.2zm0 7.9a3.1 3.1 0 1 1 0-6.2 3.1 3.1 0 0 1 0 6.2zM17.1 5.8a1.1 1.1 0 1 0 0 2.2 1.1 1.1 0 0 0 0-2.2zM12 2.5c-2.6 0-2.9 0-3.9.1C5 2.7 2.7 5 2.6 8.1c-.1 1-.1 1.3-.1 3.9s0 2.9.1 3.9C2.7 19 5 21.3 8.1 21.4c1 .1 1.3.1 3.9.1s2.9 0 3.9-.1c3.1-.1 5.4-2.4 5.5-5.5.1-1 .1-1.3.1-3.9s0-2.9-.1-3.9C21.3 5 19 2.7 15.9 2.6c-1-.1-1.3-.1-3.9-.1z"/>']};

const nav=document.querySelector('.gnav.fixed');addEventListener('scroll',()=>nav.classList.toggle('scrolled',scrollY>30),{passive:true});
const cf=document.getElementById('cform');if(cf)cf.addEventListener('submit',e=>{e.preventDefault();const d=new FormData(cf);const sub='New project enquiry: '+(d.get('type')||'Website');const b=`Name: ${d.get('name')}\nEmail: ${d.get('email')}\nProject type: ${d.get('type')}\n\n${d.get('msg')}`;location.href='mailto:zubayerveo3@gmail.com?subject='+encodeURIComponent(sub)+'&body='+encodeURIComponent(b)});
const io=new IntersectionObserver(es=>es.forEach(en=>{if(en.isIntersecting){en.target.classList.add('in');io.unobserve(en.target)}}),{threshold:.12});document.querySelectorAll('.sec .site').forEach(el=>io.observe(el));
}
</script>
</body>
</html>
