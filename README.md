<!DOCTYPE html><html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Undangan Akad Nikah | Sugi & Dwik</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;600&family=Poppins:wght@300;400&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(#f9f5ef, #efe7da);
      color: #4a3b2c;
      text-align: center;
      overflow-x: hidden;
    }
    .cover, .main { min-height: 100vh; display: flex; align-items: center; justify-content: center; }
    .cover {
      flex-direction: column;
      padding: 40px 20px;
    }
    .hidden { display: none; }
    h1 {
      font-family: 'Playfair Display', serif;
      font-size: 36px;
      margin: 10px 0;
    }
    .btn {
      margin-top: 25px;
      padding: 12px 28px;
      border-radius: 30px;
      border: none;
      background: #c2a46d;
      color: white;
      font-size: 14px;
      cursor: pointer;
    }
    .btn:hover { background: #b0925e; }
    .container {
      padding: 40px 20px;
      max-width: 600px;
      margin: auto;
    }
    .card {
      background: #ffffffcc;
      border-radius: 16px;
      padding: 25px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.1);
      margin-bottom: 30px;
    }
  </style>
</head>
<body><!-- COVER --><section class="cover" id="cover">
  <div>Bismillahirrahmanirrahim</div>
  <h1>Sugi Hartoyo<br>&<br>Dwik Yana Saputri</h1>
  <p>Kepada Yth.<br><strong id="namaTamu">Tamu Undangan</strong></p>
  <button class="btn" onclick="bukaUndangan()">Buka Undangan</button>
</section><!-- MAIN UNDANGAN --><section class="main hidden" id="main">
  <div class="container">
    <p>Dengan memohon rahmat dan ridha Allah SWT,<br>
    kami mengundang Bapak/Ibu/Saudara/i untuk menghadiri acara akad nikah kami:</p><h1>Sugi Hartoyo</h1>
<h1>&</h1>
<h1>Dwik Yana Saputri</h1>

<div class="card">
  <strong>Selasa, 28 Juli 2026</strong>
  <p>🕗 Pukul 08.00 WIB</p>
  <p>📍 Masjid Islamic Muara Dua</p>
  <a class="btn" href="https://www.google.com/maps/search/Masjid+Islamic+Muara+Dua" target="_blank">Buka Lokasi</a>
</div>

<p>Merupakan suatu kehormatan dan kebahagiaan bagi kami<br>
apabila Bapak/Ibu/Saudara/i berkenan hadir untuk memberikan doa restu.</p>

<p><em>Wassalamu’alaikum warahmatullahi wabarakatuh</em></p>

  </div>
</section><!-- AUDIO --><audio id="musik" loop>
  <source src="https://cdn.pixabay.com/audio/2022/10/03/audio_0a7a2b7d5b.mp3" type="audio/mpeg">
</audio><script>
  function bukaUndangan() {
    document.getElementById('cover').classList.add('hidden');
    document.getElementById('main').classList.remove('hidden');
    document.getElementById('musik').play();
  }

  const params = new URLSearchParams(window.location.search);
  const nama = params.get('to');
  if (nama) {
    document.getElementById('namaTamu').innerText = nama.replace(/\+/g, ' ');
  }
</script></body>
</html>
