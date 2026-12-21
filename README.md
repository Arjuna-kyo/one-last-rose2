<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Untuk Sebuah Bunga</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&family=VT323&display=swap');
  *{box-sizing:border-box}
  body{
    margin:0; min-height:100vh; display:grid; place-items:center; overflow:hidden;
    color:#f8e8e8; background:#171525;
    background-image:linear-gradient(rgba(255,255,255,.025) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.025) 1px,transparent 1px);
    background-size:16px 16px; font-family:'VT323',monospace;
  }
  .scene{width:min(92vw,560px); min-height:650px; display:flex; flex-direction:column; align-items:center; justify-content:center; text-align:center; padding:28px 18px; position:relative}
  .stars{position:absolute; inset:0; pointer-events:none; opacity:.65}
  .star{position:absolute;color:#f6d6a8;animation:twinkle 2s steps(2) infinite}
  .star:nth-child(1){top:12%;left:15%}.star:nth-child(2){top:22%;right:13%;animation-delay:.6s}.star:nth-child(3){top:62%;left:9%;animation-delay:1s}.star:nth-child(4){top:70%;right:10%;animation-delay:.3s}
  @keyframes twinkle{50%{opacity:.2;transform:translateY(-4px)}}
  h1{font:10px 'Press Start 2P',monospace;line-height:2;color:#ffd6df;margin:0 0 16px;text-shadow:3px 3px #74394f}
  .hint{font-size:24px;color:#c9b8c9;margin:0 0 30px}
  .garden{height:280px;display:grid;place-items:center;position:relative;width:100%}
  button#roseButton{border:0;background:transparent;padding:18px;cursor:pointer;touch-action:manipulation;transition:transform .2s;outline-offset:8px}
  button#roseButton:hover{transform:translateY(-5px)}
  button#roseButton:disabled{cursor:default;transform:none}
  .rose{width:176px;height:220px;image-rendering:pixelated;filter:drop-shadow(0 10px 0 rgba(0,0,0,.18));transition:opacity .4s}
  .stem{position:absolute;top:145px;left:50%;width:10px;height:112px;background:#4f9b62;transform:translateX(-50%);z-index:0}
  .leaf{position:absolute;top:204px;left:calc(50% + 3px);width:42px;height:18px;background:#67b86d;clip-path:polygon(0 50%,100% 0,75% 100%);transform:rotate(-8deg)}
  .pixel-rose{position:relative;z-index:1;width:176px;height:160px}
  .pixel-rose span{position:absolute;width:22px;height:22px;background:#e84e70;box-shadow:inset -5px -5px #b82f59}
  .pixel-rose .p1{left:66px;top:0}.pixel-rose .p2{left:44px;top:22px}.pixel-rose .p3{left:66px;top:22px;background:#ff7890}.pixel-rose .p4{left:88px;top:22px}.pixel-rose .p5{left:22px;top:44px}.pixel-rose .p6{left:44px;top:44px;background:#ff7890}.pixel-rose .p7{left:66px;top:44px;background:#c72f59}.pixel-rose .p8{left:88px;top:44px;background:#ff7890}.pixel-rose .p9{left:110px;top:44px}.pixel-rose .p10{left:44px;top:66px}.pixel-rose .p11{left:66px;top:66px;background:#ff7890}.pixel-rose .p12{left:88px;top:66px}.pixel-rose .p13{left:66px;top:88px;background:#b82f59}.pixel-rose .p14{left:66px;top:110px;background:#4f9b62;box-shadow:none}
  .pixel-rose .p15{left:44px;top:110px;background:#4f9b62;box-shadow:none}.pixel-rose .p16{left:88px;top:110px;background:#4f9b62;box-shadow:none}
  .wilted{animation:wilt 1.5s steps(5) forwards;transform-origin:bottom center}
  @keyframes wilt{0%{transform:rotate(0) translateY(0);filter:none}35%{transform:rotate(12deg) translateY(5px)}70%{transform:rotate(35deg) translateY(15px) scale(.92)}100%{transform:rotate(58deg) translateY(28px) scale(.82);filter:grayscale(.65) brightness(.7);opacity:.35}}
  .message{display:none;max-width:440px;margin-top:8px;padding:25px 22px;background:#f5e8d4;color:#4b3540;border:5px solid #c69b88;box-shadow:8px 8px 0 #080812;animation:appear .8s steps(5) both}
  .message.show{display:block}
  @keyframes appear{from{opacity:0;transform:translateY(16px) scale(.96)}to{opacity:1;transform:translateY(0) scale(1)}}
  .stamp{font-size:22px;color:#a45b68;margin-bottom:12px}
  .letter{font-size:29px;line-height:1.2}
  .signature{font-size:23px;color:#9c6b70;margin-top:16px}
  .footer{font-size:18px;color:#796c83;margin-top:24px}
  @media(max-height:720px){.scene{min-height:100vh;padding:16px}.garden{height:230px}.rose{transform:scale(.85)}}
</style>
</head>
<body>
<main class="scene">
  <div class="stars"><span class="star">✦</span><span class="star">✧</span><span class="star">✦</span><span class="star">✧</span></div>
  <h1>ONE LAST ROSE</h1>
  <p class="hint" id="hint">Sentuh bunga mawar ini...</p>
  <div class="garden">
    <div class="stem" id="stem"></div><div class="leaf" id="leaf"></div>
    <button id="roseButton" aria-label="Sentuh bunga mawar sekali untuk membuatnya layu">
      <div class="rose" id="rose">
        <div class="pixel-rose">
          <span class="p1"></span><span class="p2"></span><span class="p3"></span><span class="p4"></span><span class="p5"></span><span class="p6"></span><span class="p7"></span><span class="p8"></span><span class="p9"></span><span class="p10"></span><span class="p11"></span><span class="p12"></span><span class="p13"></span><span class="p14"></span><span class="p15"></span><span class="p16"></span>
        </div>
      </div>
    </button>
  </div>
  <section class="message" id="message" aria-live="polite">
    <div class="stamp">✉ SURAT TERAKHIR ✉</div>
    <div class="letter">Dan akhirnya, bunga ini pun layu. Terima kasih telah singgah, meski hanya sebentar. Sampai jumpa di cerita yang lain. Selamat tinggal. 🥀</div>
    <div class="signature">— sebuah cerita yang pernah mekar</div>
  </section>
  <div class="footer" id="footer">✦ klik hanya sekali ✦</div>
</main>
<script>
  const button = document.getElementById('roseButton');
  const rose = document.getElementById('rose');
  const hint = document.getElementById('hint');
  const message = document.getElementById('message');
  const footer = document.getElementById('footer');
  button.addEventListener('click', () => {
    if (button.disabled) return;
    button.disabled = true;
    hint.textContent = '...dan perlahan, ia pun layu.';
    rose.classList.add('wilted');
    footer.textContent = '✦ tidak ada bunga yang mekar selamanya ✦';
    window.setTimeout(() => message.classList.add('show'), 1450);
  }, {once:true});
</script>
</body>
</html>
