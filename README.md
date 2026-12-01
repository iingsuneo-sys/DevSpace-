<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DevSpace - Hosting & Domain Gratis + API Key</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:'Segoe UI',sans-serif}
  body{background:#0a0a1a;color:white}
  header{display:flex;justify-content:space-between;align-items:center;padding:20px 5%;background:rgba(255,255,255,.05);position:sticky;top:0;backdrop-filter:blur(10px)}
  .logo{font-size:24px;font-weight:900} .logo span{color:#7c5cff}
  nav a{color:#ccc;text-decoration:none;margin-left:20px;font-size:14px}
  .btn{background:#7c5cff;color:white;padding:10px 20px;border-radius:99px;text-decoration:none;font-weight:700;border:none;cursor:pointer}
  .btn-outline{background:transparent;border:1px solid #555;color:white;padding:10px 20px;border-radius:99px;text-decoration:none}
  .hero{text-align:center;padding:80px 20px 50px}
  .badge{background:#1e1e3a;border:1px solid #7c5cff;padding:6px 14px;border-radius:99px;font-size:13px;color:#c4b5fd}
  .hero h1{font-size:52px;line-height:1.1;margin:20px 0}
  .hero h1 span{color:#7c5cff}
  .hero p{color:#aaa;max-width:600px;margin:0 auto 30px;font-size:17px}
  .hero-btns{display:flex;gap:12px;justify-content:center;flex-wrap:wrap}
  .stats{display:flex;justify-content:center;gap:40px;margin:60px 0;flex-wrap:wrap}
  .stats b{font-size:28px;display:block} .stats span{color:#aaa;font-size:13px}
  .section{padding:50px 5%}
  .section h2{text-align:center;font-size:32px;margin-bottom:8px}
  .section>p{text-align:center;color:#aaa;margin-bottom:30px}
  .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px}
  .card{background:#141428;border:1px solid #222244;padding:24px;border-radius:20px}
  .card h3{margin:12px 0 8px} .card p{color:#aaa;font-size:14px;line-height:1.6}
  .icon{font-size:32px}
  .price{font-size:28px;font-weight:800;margin:10px 0} .price s{color:#666;font-size:16px}
  .playground{background:#141428;border:1px solid #222244;border-radius:20px;padding:20px;display:grid;grid-template-columns:1fr 1fr;gap:20px}
  textarea{width:100%;height:180px;background:#0a0a1a;color:#a7f3d0;border:1px solid #333;border-radius:12px;padding:14px;font-family:monospace;font-size:13px;resize:none}
  iframe{width:100%;height:180px;background:white;border:none;border-radius:12px}
  input{width:100%;padding:12px;border-radius:10px;border:1px solid #333;background:#0a0a1a;color:white;margin-bottom:10px}
  .api-box{background:#0a0a1a;border:1px dashed #7c5cff;padding:16px;border-radius:12px;font-family:monospace;word-break:break-all;color:#c4b5fd}
  footer{text-align:center;padding:30px;color:#666;font-size:13px}
  @media(max-width:700px){.hero h1{font-size:36px}.playground{grid-template-columns:1fr}}
</style>
</head>
<body>
<header><div class="logo">Dev<span>Space</span> 🚀</div><nav><a href="#hosting">Hosting</a><a href="#domain">Domain</a><a href="#api">API Key</a><a href="#playground">Playground</a></nav><a class="btn" href="#playground">Mulai Gratis</a></header>
<div class="hero"><span class="badge">✨ 100% GRATIS • Tanpa Kartu Kredit</span><h1>Testing Website<br><span>Jadi Super Gampang.</span></h1><p>DevSpace tempat kamu testing website, dapet hosting gratis, domain gratis, dan API Key gratis.</p><div class="hero-btns"><a class="btn" href="#playground">Coba Playground →</a><a class="btn-outline" href="#hosting">Lihat Hosting Gratis</a></div><div class="stats"><div><b>12.480+</b><span>Developer Gabung</span></div><div><b>8.900+</b><span>Website Dibuat</span></div><div><b>99.9%</b><span>Uptime</span></div><div><b>0 Rupiah</b><span>Selamanya Gratis</span></div></div></div>
<div class="section" id="hosting"><h2>☁️ Hosting Gratis</h2><p>Upload website kamu, langsung online tanpa ribet</p><div class="grid"><div class="card"><div class="icon">⚡</div><h3>Super Cepat</h3><p>Server SSD + CDN global.</p><div class="price">Rp 0 <s>Rp 45.000</s></div><button class="btn" onclick="alert('Hosting kamu aktif!')">Klaim Hosting</button></div><div class="card"><div class="icon">💾</div><h3>1GB Storage</h3><p>Cukup buat portfolio & tugas sekolah.</p><div class="price">Rp 0 <s>Rp 30.000</s></div><button class="btn" onclick="alert('Storage 1GB berhasil!')">Klaim Storage</button></div><div class="card"><div class="icon">🔒</div><h3>SSL Gratis</h3><p>Otomatis HTTPS, ada gemboknya.</p><div class="price">Rp 0 <s>Rp 99.000</s></div><button class="btn" onclick="alert('SSL aktif!')">Aktifkan SSL</button></div></div></div>
<div class="section" id="domain"><h2>🌐 Domain Gratis</h2><p>Dapet nama website keren, tanpa bayar</p><div class="card" style="max-width:600px;margin:0 auto;text-align:center"><h3>Cek Domain Kamu</h3><input id="domainInput" placeholder="contoh: fadli-ganteng"><p id="domainResult" style="color:#a7f3d0;margin:10px 0">Ketik nama kamu di atas 👆</p><button class="btn" onclick="cekDomain()">Cek Ketersediaan</button></div></div>
<div class="section" id="api"><h2>🔑 API Key Gratis</h2><p>Buat yang suka ngoding, ini API Key kamu</p><div class="card" style="max-width:600px;margin:0 auto"><div class="api-box" id="apiKey">ds_live_9f8a2kLq_DevSpace_Gratis</div><br><button class="btn" onclick="generateKey()">Generate API Key Baru</button> <button class="btn-outline" onclick="copyKey()">Copy Key</button></div></div>
<div class="section" id="playground"><h2>🧪 Live Playground - Tempat Testing</h2><p>Ketik HTML di kiri, hasilnya langsung muncul di kanan.</p><div class="playground"><div><p>✍️ Kode Kamu:</p><textarea id="codeInput" oninput="runCode()"><h1 style="color:#7c5cff">Halo Fadli! 👋</h1><p>Ini website pertamaku di DevSpace!</p><button onclick="alert('Kamu keren!')">Klik Aku</button></textarea><br><br><button class="btn" onclick="runCode()">▶ Run Code</button> <button class="btn-outline" onclick="resetCode()">Reset</button></div><div><p>👀 Hasilnya:</p><iframe id="preview"></iframe></div></div></div>
<footer>© 2026 DevSpace by Fadli • Gratis Selamanya 💜</footer>
<script>
function runCode(){document.getElementById('preview').srcdoc=document.getElementById('codeInput').value;}
function resetCode(){document.getElementById('codeInput').value='<h1>Halo Dunia!</h1><p>Mulai ngoding di DevSpace</p>';runCode();}
function cekDomain(){let n=document.getElementById('domainInput').value.trim()||'fadli';document.getElementById('domainResult').innerText='Yeay! '+n+'.devspace.id TERSEDIA! 🎉';}
function generateKey(){document.getElementById('apiKey').innerText='ds_live_'+Math.random().toString(36).substring(2,10)+'_DevSpace_Gratis';}
function copyKey(){navigator.clipboard.writeText(document.getElementById('apiKey').innerText);alert('API Key berhasil dicopy!');}
runCode();
</script>
</body>
</html># DevSpace-