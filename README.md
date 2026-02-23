<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>BAB Virus - Biologi</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">
  
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
      color: white;
      scroll-behavior: smooth;
    }

    header {
      text-align: center;
      padding: 40px 20px;
      background: rgba(0,0,0,0.5);
      backdrop-filter: blur(10px);
    }

    header h1 {
      font-size: 40px;
      color: #00f2ff;
      text-shadow: 0 0 15px #00f2ff;
    }

    nav {
      position: sticky;
      top: 0;
      background: rgba(0,0,0,0.7);
      display: flex;
      justify-content: center;
      gap: 20px;
      padding: 10px;
      z-index: 100;
    }

    nav a {
      color: #00f2ff;
      text-decoration: none;
      font-weight: 500;
      transition: 0.3s;
    }

    nav a:hover {
      color: white;
      text-shadow: 0 0 10px #00f2ff;
    }

    section {
      padding: 60px 20px;
      max-width: 900px;
      margin: auto;
    }

    section h2 {
      margin-bottom: 20px;
      color: #00f2ff;
      text-shadow: 0 0 10px #00f2ff;
    }

    .card {
      background: rgba(255,255,255,0.1);
      padding: 20px;
      border-radius: 15px;
      margin-bottom: 20px;
      box-shadow: 0 0 15px rgba(0,255,255,0.3);
      transition: 0.4s;
    }

    .card:hover {
      transform: translateY(-5px);
      box-shadow: 0 0 25px rgba(0,255,255,0.6);
    }

    ul {
      margin-left: 20px;
    }

    footer {
      text-align: center;
      padding: 20px;
      background: rgba(0,0,0,0.5);
      margin-top: 40px;
    }

    .fade {
      opacity: 0;
      transform: translateY(20px);
      transition: 1s;
    }

    .fade.show {
      opacity: 1;
      transform: translateY(0);
    }

    @media(max-width:600px){
      header h1 {
        font-size: 28px;
      }
    }
  </style>
</head>

<body>

<header>
  <h1>BAB Virus - Biologi</h1>
  <p>Materi Lengkap Tentang Virus</p>
</header>

<nav>
  <a href="#pengertian">Pengertian</a>
  <a href="#ciri">Ciri-ciri</a>
  <a href="#struktur">Struktur</a>
  <a href="#reproduksi">Reproduksi</a>
  <a href="#penyakit">Penyakit</a>
  <a href="#pencegahan">Pencegahan</a>
</nav>

<section id="pengertian" class="fade">
  <h2>1. Pengertian Virus</h2>
  <div class="card">
    <p>Virus adalah organisme mikroskopis yang bersifat parasit obligat, artinya hanya dapat hidup dan berkembang biak di dalam sel makhluk hidup lain.</p>
  </div>
</section>

<section id="ciri" class="fade">
  <h2>2. Ciri-ciri Virus</h2>
  <div class="card">
    <ul>
      <li>Berukuran sangat kecil (20-300 nm)</li>
      <li>Tersusun atas asam nukleat (DNA atau RNA)</li>
      <li>Memiliki kapsid (selubung protein)</li>
      <li>Tidak memiliki membran sel dan organel</li>
      <li>Hanya dapat hidup dalam sel inang</li>
    </ul>
  </div>
</section>

<section id="struktur" class="fade">
  <h2>3. Struktur Virus</h2>
  <div class="card">
    <p>Struktur virus terdiri dari:</p>
    <ul>
      <li>Asam Nukleat (DNA atau RNA)</li>
      <li>Kapsid (Selubung protein)</li>
      <li>Selubung tambahan (pada beberapa virus)</li>
    </ul>
  </div>
</section>

<section id="reproduksi" class="fade">
  <h2>4. Cara Reproduksi Virus</h2>
  <div class="card">
    <p>Virus berkembang biak dengan dua cara:</p>
    <ul>
      <li><b>Siklus Litik</b> → Menghancurkan sel inang</li>
      <li><b>Siklus Lisogenik</b> → DNA virus menyatu dengan DNA inang</li>
    </ul>
  </div>
</section>

<section id="penyakit" class="fade">
  <h2>5. Penyakit Akibat Virus</h2>
  <div class="card">
    <ul>
      <li>Influenza</li>
      <li>Demam Berdarah</li>
      <li>COVID-19</li>
      <li>HIV/AIDS</li>
      <li>Hepatitis</li>
    </ul>
  </div>
</section>

<section id="pencegahan" class="fade">
  <h2>6. Pencegahan Virus</h2>
  <div class="card">
    <ul>
      <li>Menjaga kebersihan diri</li>
      <li>Vaksinasi</li>
      <li>Mengonsumsi makanan bergizi</li>
      <li>Menggunakan masker saat sakit</li>
    </ul>
  </div>
</section>
<!-- Sifat-sifat Virus -->
<section id="sifat" class="fade">
  <h2>3. Sifat-sifat Virus</h2>
  <div class="card">
    <ul>
      <li>Bersifat aseluler (tidak memiliki sel)</li>
      <li>Dapat dikristalkan seperti benda mati</li>
      <li>Hanya memiliki satu jenis asam nukleat (DNA atau RNA)</li>
      <li>Spesifik terhadap inangnya</li>
      <li>Dapat bermutasi dengan cepat</li>
      <li>Tidak melakukan metabolisme sendiri</li>
      <li>Dapat menembus saringan bakteri (ultramikroskopis)</li>
    </ul>
  </div>
</section>

<!-- Siklus Litik -->
<section id="litik" class="fade">
  <h2>6. Siklus Litik</h2>
  <div class="card">
    <p>Siklus litik adalah proses reproduksi virus yang menyebabkan sel inang hancur.</p>
    <ol>
      <li><b>Adsorpsi</b> → Virus menempel pada sel inang.</li>
      <li><b>Penetrasi</b> → Materi genetik virus masuk ke dalam sel.</li>
      <li><b>Sintesis</b> → Virus mengambil alih sistem sel untuk membuat bagian-bagian virus baru.</li>
      <li><b>Perakitan</b> → Komponen virus dirakit menjadi virus baru.</li>
      <li><b>Lisis</b> → Sel inang pecah dan virus baru keluar.</li>
    </ol>
  </div>
</section>

<!-- Siklus Lisogenik -->
<section id="lisogenik" class="fade">
  <h2>7. Siklus Lisogenik</h2>
  <div class="card">
    <p>Siklus lisogenik adalah reproduksi virus tanpa langsung menghancurkan sel inang.</p>
    <ol>
      <li>Virus menempel dan memasukkan DNA ke dalam sel.</li>
      <li>DNA virus menyatu dengan DNA inang (membentuk profag).</li>
      <li>DNA virus ikut mengganda saat sel inang membelah.</li>
      <li>Dalam kondisi tertentu, virus dapat berubah ke siklus litik.</li>
    </ol>
  </div>
</section>
<footer>
  <p>Website Edukasi Biologi © 2026</p>
</footer>
<!-- Tanya Jawab Interaktif -->
<section id="tanya" class="fade">
  <h2>8. Tanya Jawab Tentang Virus</h2>
  <div class="card">
    
    <input type="text" id="pertanyaan" placeholder="Tulis pertanyaan tentang virus..." 
    style="width:100%; padding:10px; border-radius:10px; border:none; margin-bottom:10px;">

    <button onclick="jawabPertanyaan()" 
    style="padding:10px 20px; border:none; border-radius:10px; background:#00f2ff; color:black; font-weight:bold; cursor:pointer;">
    Tanya
    </button>

    <div id="jawaban" style="margin-top:20px; font-weight:300;"></div>

  </div>
</section>
  <!-- CHATBOT AI VIRUS -->
<section id="chatbot" class="fade">
  <h2>🤖 Chatbot AI Materi Virus</h2>
  <div class="card">

    <div id="chatBox" style="
      height:300px;
      overflow-y:auto;
      background:rgba(0,0,0,0.4);
      padding:15px;
      border-radius:15px;
      margin-bottom:10px;
    "></div>

    <input type="text" id="userInput" placeholder="Tanya tentang virus..."
      style="width:100%; padding:10px; border-radius:10px; border:none;"
      onkeypress="if(event.key==='Enter') kirimPesan()">

    <button onclick="kirimPesan()" 
      style="margin-top:10px; padding:10px 20px; border:none; border-radius:10px; background:#00f2ff; font-weight:bold; cursor:pointer;">
      Kirim
    </button>

  </div>
</section>
<script>
  const faders = document.querySelectorAll('.fade');

  const appearOptions = {
    threshold: 0.3
  };

  const appearOnScroll = new IntersectionObserver(function(entries, appearOnScroll){
    entries.forEach(entry => {
      if(!entry.isIntersecting){
        return;
      } else {
        entry.target.classList.add('show');
        appearOnScroll.unobserve(entry.target);
      }
    });
  }, appearOptions);

  faders.forEach(fader => {
    appearOnScroll.observe(fader);
  });
</script>
<script>
function jawabPertanyaan(){
  let input = document.getElementById("pertanyaan").value.toLowerCase();
  let output = document.getElementById("jawaban");

  if(input.includes("apa itu virus")){
    output.innerHTML = "Virus adalah organisme mikroskopis yang hanya dapat berkembang biak di dalam sel makhluk hidup.";
  }
  else if(input.includes("ciri")){
    output.innerHTML = "Ciri virus: berukuran sangat kecil, tidak memiliki sel, hanya memiliki DNA atau RNA, dan bersifat parasit obligat.";
  }
  else if(input.includes("litik")){
    output.innerHTML = "Siklus litik terdiri dari: adsorpsi, penetrasi, sintesis, perakitan, dan lisis.";
  }
  else if(input.includes("lisogenik")){
    output.innerHTML = "Siklus lisogenik adalah saat DNA virus menyatu dengan DNA inang dan tidak langsung menghancurkan sel.";
  }
  else if(input.includes("penyakit")){
    output.innerHTML = "Contoh penyakit akibat virus: Influenza, COVID-19, HIV/AIDS, Hepatitis, Demam Berdarah.";
  }
  else{
    output.innerHTML = "Maaf, pertanyaan belum tersedia dalam sistem. Coba gunakan kata kunci seperti: virus, ciri, litik, lisogenik, penyakit.";
  }
}
</script>
<script>
function jawabPertanyaan(){
  let input = document.getElementById("pertanyaan").value.toLowerCase();
  let output = document.getElementById("jawaban");

  if(input.includes("apa itu virus")){
    output.innerHTML = "Virus adalah organisme mikroskopis yang hanya dapat berkembang biak di dalam sel makhluk hidup.";
  }
  else if(input.includes("ciri")){
    output.innerHTML = "Ciri virus: berukuran sangat kecil, tidak memiliki sel, hanya memiliki DNA atau RNA, dan bersifat parasit obligat.";
  }
  else if(input.includes("litik")){
    output.innerHTML = "Siklus litik terdiri dari: adsorpsi, penetrasi, sintesis, perakitan, dan lisis.";
  }
  else if(input.includes("lisogenik")){
    output.innerHTML = "Siklus lisogenik adalah saat DNA virus menyatu dengan DNA inang dan tidak langsung menghancurkan sel.";
  }
  else if(input.includes("penyakit")){
    output.innerHTML = "Contoh penyakit akibat virus: Influenza, COVID-19, HIV/AIDS, Hepatitis, Demam Berdarah.";
  }
  else{
    output.innerHTML = "Maaf, pertanyaan belum tersedia dalam sistem. Coba gunakan kata kunci seperti: virus, ciri, litik, lisogenik, penyakit.";
  }
}
  </script>
  <script>
function kirimPesan(){
  let inputField = document.getElementById("userInput");
  let pesanUser = inputField.value.toLowerCase().trim();
  let chatBox = document.getElementById("chatBox");

  if(pesanUser === "") return;

  tambahPesan("Kamu", pesanUser, "#00f2ff");
  let jawaban = prosesAI(pesanUser);
  tambahPesan("AI Virus", jawaban, "white");

  inputField.value = "";
}

function tambahPesan(pengirim, pesan, warna){
  let chatBox = document.getElementById("chatBox");
  chatBox.innerHTML += `
    <div style="margin-bottom:10px;">
      <b style="color:${warna}">${pengirim}:</b><br>
      ${pesan}
    </div>
  `;
  chatBox.scrollTop = chatBox.scrollHeight;
}

function prosesAI(text){

  let jawaban = [];

  if(text.includes("apa") && text.includes("virus")){
    jawaban.push("Virus adalah organisme mikroskopis yang bersifat parasit obligat dan hanya dapat berkembang biak di dalam sel inang.");
  }

  if(text.includes("ciri") || text.includes("karakteristik")){
    jawaban.push("Ciri virus: sangat kecil, tidak memiliki sel, hanya memiliki DNA atau RNA, dan tidak melakukan metabolisme sendiri.");
  }

  if(text.includes("struktur")){
    jawaban.push("Struktur virus terdiri dari asam nukleat (DNA/RNA), kapsid, dan pada beberapa virus terdapat selubung tambahan (envelope).");
  }

  if(text.includes("sifat")){
    jawaban.push("Sifat virus: dapat dikristalkan, spesifik terhadap inang, mudah bermutasi, dan bersifat aseluler.");
  }

  if(text.includes("litik")){
    jawaban.push("Siklus litik terdiri dari: adsorpsi, penetrasi, sintesis, perakitan, dan lisis (sel inang hancur).");
  }

  if(text.includes("lisogenik")){
    jawaban.push("Siklus lisogenik terjadi saat DNA virus menyatu dengan DNA inang dan ikut bereplikasi tanpa langsung menghancurkan sel.");
  }

  if(text.includes("penyakit")){
    jawaban.push("Contoh penyakit akibat virus: Influenza, COVID-19, HIV/AIDS, Hepatitis, dan Demam Berdarah.");
  }

  if(text.includes("pencegahan") || text.includes("mencegah")){
    jawaban.push("Pencegahan virus dapat dilakukan dengan vaksinasi, menjaga kebersihan, pola hidup sehat, dan memakai masker saat sakit.");
  }

  if(jawaban.length === 0){
    return "Maaf, saya belum memahami pertanyaan itu. Coba gunakan kata seperti: virus, ciri, struktur, sifat, litik, lisogenik, penyakit, atau pencegahan.";
  }

  return jawaban.join("<br><br>");
}
</script>
</body>
</html>
<script>
function jawabPertanyaan(){
  let input = document.getElementById("pertanyaan").value.toLowerCase();
  let output = document.getElementById("jawaban");

  if(input.includes("apa itu virus")){
    output.innerHTML = "Virus adalah organisme mikroskopis yang hanya dapat berkembang biak di dalam sel makhluk hidup.";
  }
  else if(input.includes("ciri")){
    output.innerHTML = "Ciri virus: berukuran sangat kecil, tidak memiliki sel, hanya memiliki DNA atau RNA, dan bersifat parasit obligat.";
  }
  else if(input.includes("litik")){
    output.innerHTML = "Siklus litik terdiri dari: adsorpsi, penetrasi, sintesis, perakitan, dan lisis.";
  }
  else if(input.includes("lisogenik")){
    output.innerHTML = "Siklus lisogenik adalah saat DNA virus menyatu dengan DNA inang dan tidak langsung menghancurkan sel.";
  }
  else if(input.includes("penyakit")){
    output.innerHTML = "Contoh penyakit akibat virus: Influenza, COVID-19, HIV/AIDS, Hepatitis, Demam Berdarah.";
  }
  else{
    output.innerHTML = "Maaf, pertanyaan belum tersedia dalam sistem. Coba gunakan kata kunci seperti: virus, ciri, litik, lisogenik, penyakit.";
  }
}
</script>
