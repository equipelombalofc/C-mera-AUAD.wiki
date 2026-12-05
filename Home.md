<!doctype html>
<html lang="pt-BR">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Câmera AUAD</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700&family=Barlow:wght@400;500&display=swap">
<style>
:root{--bg:#eef0f2;--fg:#15191e;--muted:#55606c;--line:#c9cfd6;--rec:#c9202f;--mark:#8a6200;
--display:'Barlow Condensed','Arial Narrow',sans-serif;--body:'Barlow',system-ui,sans-serif}
@media (prefers-color-scheme:dark){:root{--bg:#101317;--fg:#eceff2;--muted:#9aa5b1;--line:#2c333c;--rec:#ff4d5a;--mark:#ffc53d;color-scheme:dark}}
body{margin:0;background:var(--bg);color:var(--fg);font:17px/1.55 var(--body)}
main{max-width:720px;margin:auto;padding:24px 16px 48px}
h1,h2{font-family:var(--display);text-transform:uppercase;line-height:1;margin:0}
h1{font-size:clamp(52px,15vw,104px)}
h2{font-size:30px;margin:48px 0 12px}
.visor{padding:44px 20px 28px;display:grid;gap:14px;
background:linear-gradient(var(--mark),var(--mark)) 0 0/28px 3px,linear-gradient(var(--mark),var(--mark)) 0 0/3px 28px,
linear-gradient(var(--mark),var(--mark)) 100% 0/28px 3px,linear-gradient(var(--mark),var(--mark)) 100% 0/3px 28px,
linear-gradient(var(--mark),var(--mark)) 0 100%/28px 3px,linear-gradient(var(--mark),var(--mark)) 0 100%/3px 28px,
linear-gradient(var(--mark),var(--mark)) 100% 100%/28px 3px,linear-gradient(var(--mark),var(--mark)) 100% 100%/3px 28px;background-repeat:no-repeat}
.visor p{margin:0}
.tag{color:var(--muted)}
.hud{font:600 18px var(--display);letter-spacing:.06em;color:var(--mark)}
.chips{display:flex;flex-wrap:wrap;gap:8px}
button{font:600 18px var(--display);letter-spacing:.04em;background:none;color:var(--fg);border:1px solid var(--line);padding:8px 16px;cursor:pointer}
button[aria-pressed="true"]{border-color:var(--mark);color:var(--mark)}
.dot{display:inline-block;width:10px;height:10px;border-radius:50%;background:var(--rec);margin-right:8px}
ul,ol{padding-left:20px;margin:0}
li{padding:6px 0}
small{color:var(--muted)}
.dl{justify-self:start;font:700 20px var(--display);text-transform:uppercase;background:var(--rec);color:var(--bg);padding:12px 20px;text-decoration:none}
</style>
<main>
<section class="visor">
  <p class="hud"><span class="dot"></span>VERSÃO 0.1 · ANDROID 10+</p>
  <h1>Câmera AUAD</h1>
  <p>Câmera Audiovisual de Alta Definição.</p>
  <p class="tag">Escolha a resolução e o FPS antes de gravar.</p>
  <div class="chips" data-g="res" role="group" aria-label="Resolução (exemplo)">
    <button aria-pressed="false">720p</button><button aria-pressed="true">1080p</button><button aria-pressed="false">4K</button>
  </div>
  <div class="chips" data-g="fps" role="group" aria-label="FPS (exemplo)">
    <button aria-pressed="false">24 fps</button><button aria-pressed="true">30 fps</button><button aria-pressed="false">60 fps</button>
  </div>
  <p class="hud" id="out" aria-live="polite">1080p · 30 fps</p>
  <small>Demonstração. No app, as opções dependem do seu celular.</small>
  <a class="dl" href="https://github.com/equipelombalofc/C-mera-AUAD/releases">Baixar o APK no GitHub</a>
</section>

<h2>O que já faz</h2>
<ul>
  <li>Mostra o preview da câmera traseira</li>
  <li>Grava vídeo, com áudio se você permitir o microfone</li>
  <li>Lista as resoluções e os FPS que o aparelho informa</li>
  <li>Salva os vídeos em Movies/CameraAUAD</li>
</ul>

<h2>Como instalar</h2>
<ol>
  <li>Toque em Baixar o APK no GitHub e baixe o arquivo .apk da versão mais recente.</li>
  <li>Toque nele no seu celular.</li>
  <li>Se o Android pedir, permita a instalação dessa fonte.</li>
  <li>Abra o app e permita o uso da câmera.</li>
</ol>

<h2>Em breve, talvez</h2>
<ul>
  <li>ISO, obturador e foco manual</li>
  <li>Balanço de branco e presets</li>
  <li>Câmera lenta, nos aparelhos que permitirem</li>
</ul>
</main>
<script>
const pick=g=>document.querySelector(`[data-g=${g}] [aria-pressed=true]`).textContent;
document.querySelectorAll('.chips button').forEach(b=>b.onclick=()=>{
  [...b.parentNode.children].forEach(x=>x.setAttribute('aria-pressed',x===b));
  document.getElementById('out').textContent=pick('res')+' · '+pick('fps');
});
</script>
</html>