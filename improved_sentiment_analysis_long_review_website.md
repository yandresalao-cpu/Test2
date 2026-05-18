# Website Analisis Sentimen Wisata Pantai (Versi Komentar Panjang)

Berikut versi yang lebih akurat untuk komentar panjang. Sistem ini menggunakan:

- tokenisasi kata;
- pembobotan sentimen;
- deteksi negasi;
- normalisasi skor;
- pencocokan multi-kata;
- analisis berbasis frekuensi kata;
- interpretasi komentar panjang.

---

# Struktur Folder GitHub

```text
sentimen-wisata-pantai/
├── index.html
├── style.css
├── script.js
└── assets/
    └── beach-hero.svg
```

---

# 1. index.html

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Analisis Sentimen Wisata Pantai</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>

<header class="hero">
  <div class="overlay"></div>

  <nav class="navbar">
    <div class="logo">🏖️ Sentimen Pantai</div>
    <a href="#analisis" class="btn">Mulai Analisis</a>
  </nav>

  <div class="hero-content">
    <div class="hero-text">
      <h1>Analisis Sentimen Komentar Pengunjung Wisata Pantai</h1>
      <p>
        Website ini dirancang untuk membaca komentar panjang pengunjung wisata pantai
        dan mengklasifikasikannya menjadi sentimen positif, negatif, atau netral.
      </p>
      <a href="#analisis" class="btn">Coba Sekarang</a>
    </div>

    <div class="hero-image">
      <img src="assets/beach-hero.svg" alt="Beach" />
    </div>
  </div>
</header>

<section id="analisis" class="analysis-section">
  <div class="analysis-card">
    <h2>✍️ Masukkan Komentar Pengunjung</h2>

    <textarea
      id="commentInput"
      placeholder="Contoh komentar panjang: Pantai ini sebenarnya memiliki pemandangan yang sangat indah dan suasana yang cukup nyaman untuk menikmati sunset bersama keluarga. Namun, akses jalan menuju lokasi masih cukup buruk dan banyak sampah plastik di sekitar area parkir sehingga mengurangi kenyamanan wisatawan."
    ></textarea>

    <button onclick="analyzeSentiment()" class="btn">Analisis Sentimen</button>

    <div id="resultBox" class="result-box hidden">
      <h3>Hasil Analisis</h3>

      <div class="result-grid">
        <div class="result-item">
          <span>Label</span>
          <h2 id="sentimentLabel">-</h2>
        </div>

        <div class="result-item">
          <span>Skor</span>
          <h2 id="sentimentScore">0</h2>
        </div>
      </div>

      <div class="interpretation">
        <h4>Interpretasi</h4>
        <p id="interpretation"></p>
      </div>
    </div>
  </div>
</section>

<footer>
  <p>© 2026 | Website Analisis Sentimen Wisata Pantai</p>
</footer>

<script src="script.js"></script>
</body>
</html>
```

---

# 2. style.css

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  background: #f3fbff;
  color: #17324d;
}

.hero {
  position: relative;
  min-height: 100vh;
  padding: 30px 8%;
  background: linear-gradient(135deg,#0f8cc9,#2ec4b6,#f9d976);
  overflow: hidden;
}

.overlay {
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.15);
}

.navbar,
.hero-content {
  position: relative;
  z-index: 2;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 60px;
}

.logo {
  font-size: 1.5rem;
  font-weight: bold;
  color: white;
}

.btn {
  text-decoration: none;
  background: #ffb703;
  color: #17324d;
  padding: 12px 22px;
  border-radius: 999px;
  font-weight: bold;
  border: none;
  cursor: pointer;
  transition: 0.3s;
}

.btn:hover {
  transform: translateY(-3px);
}

.hero-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  align-items: center;
}

.hero-text h1 {
  font-size: 3rem;
  color: white;
  margin-bottom: 20px;
}

.hero-text p {
  color: white;
  line-height: 1.8;
  margin-bottom: 30px;
}

.hero-image img {
  width: 100%;
}

.analysis-section {
  padding: 70px 8%;
}

.analysis-card {
  max-width: 950px;
  margin: auto;
  background: white;
  border-radius: 30px;
  padding: 40px;
  box-shadow: 0 15px 40px rgba(0,0,0,0.1);
}

.analysis-card h2 {
  margin-bottom: 20px;
}

textarea {
  width: 100%;
  min-height: 220px;
  border: 2px solid #dceef8;
  border-radius: 20px;
  padding: 20px;
  font-size: 1rem;
  line-height: 1.6;
  resize: vertical;
  margin-bottom: 20px;
}

.result-box {
  margin-top: 30px;
  padding: 30px;
  border-radius: 20px;
  background: #f6fbff;
}

.hidden {
  display: none;
}

.result-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-top: 20px;
}

.result-item {
  background: white;
  padding: 20px;
  border-radius: 18px;
  text-align: center;
}

.interpretation {
  margin-top: 20px;
  background: white;
  padding: 20px;
  border-radius: 18px;
}

footer {
  background: #17324d;
  color: white;
  text-align: center;
  padding: 25px;
}

@media(max-width:900px){
  .hero-content,
  .result-grid {
    grid-template-columns: 1fr;
  }

  .hero-text h1 {
    font-size: 2.2rem;
  }
}
```

---

# 3. script.js (VERSI KOMENTAR PANJANG)

```javascript
const positiveWords = {
  "indah": 3,
  "bagus": 2,
  "cantik": 3,
  "bersih": 3,
  "nyaman": 3,
  "ramah": 2,
  "asri": 3,
  "keren": 3,
  "mantap": 3,
  "menarik": 2,
  "memuaskan": 3,
  "luar biasa": 4,
  "rekomendasi": 3,
  "recommended": 3,
  "sunset": 2,
  "jernih": 3,
  "alami": 2,
  "aman": 2,
  "terawat": 3,
  "menyenangkan": 3,
  "eksotis": 3,
  "puas": 3,
  "suka": 2,
  "tenang": 2,
  "sejuk": 2
};

const negativeWords = {
  "kotor": -3,
  "buruk": -3,
  "rusak": -3,
  "sampah": -3,
  "jelek": -3,
  "mahal": -2,
  "kecewa": -3,
  "macet": -2,
  "panas": -1,
  "ramai": -1,
  "bau": -3,
  "sulit": -2,
  "berbahaya": -3,
  "tidak nyaman": -4,
  "tidak aman": -4,
  "tidak bersih": -4,
  "akses buruk": -3,
  "kurang": -1,
  "parah": -3,
  "mengecewakan": -4,
  "jauh": -1,
  "sepi": -1,
  "tidak terawat": -4
};

const negationWords = ["tidak", "bukan", "tak", "belum"];

function preprocess(text) {
  return text
    .toLowerCase()
    .replace(/[.,!?;:()"'\-_]/g, " ")
    .replace(/\s+/g, " ")
    .trim();
}

function analyzeSentiment() {

  const input = document.getElementById("commentInput").value;
  const cleanText = preprocess(input);

  if (cleanText.length === 0) {
    alert("Silakan masukkan komentar terlebih dahulu.");
    return;
  }

  const words = cleanText.split(" ");

  let score = 0;
  let positiveCount = 0;
  let negativeCount = 0;

  // Analisis kata tunggal
  words.forEach((word, index) => {

    if (positiveWords[word]) {
      let weight = positiveWords[word];

      if (index > 0 && negationWords.includes(words[index - 1])) {
        weight = -weight;
      }

      score += weight;
      positiveCount++;
    }

    if (negativeWords[word]) {
      let weight = negativeWords[word];

      if (index > 0 && negationWords.includes(words[index - 1])) {
        weight = Math.abs(weight);
      }

      score += weight;
      negativeCount++;
    }
  });

  // Analisis frasa panjang
  Object.keys(positiveWords).forEach(phrase => {
    if (phrase.includes(" ") && cleanText.includes(phrase)) {
      score += positiveWords[phrase];
      positiveCount++;
    }
  });

  Object.keys(negativeWords).forEach(phrase => {
    if (phrase.includes(" ") && cleanText.includes(phrase)) {
      score += negativeWords[phrase];
      negativeCount++;
    }
  });

  // Normalisasi komentar panjang
  const totalWords = words.length;

  let normalizedScore = score;

  if (totalWords > 40) {
    normalizedScore = score * 1.3;
  }

  if (totalWords > 80) {
    normalizedScore = score * 1.5;
  }

  let label = "NETRAL";
  let interpretation = "Komentar cenderung netral atau memiliki keseimbangan antara opini positif dan negatif.";

  if (normalizedScore >= 3) {
    label = "POSITIF";
    interpretation = "Komentar menunjukkan pengalaman wisata yang dominan positif dan tingkat kepuasan pengunjung yang cukup tinggi terhadap obyek wisata pantai.";
  }

  if (normalizedScore <= -3) {
    label = "NEGATIF";
    interpretation = "Komentar menunjukkan pengalaman negatif pengunjung terhadap fasilitas, aksesibilitas, kebersihan, atau kualitas destinasi wisata pantai.";
  }

  // Tampilkan hasil
  const resultBox = document.getElementById("resultBox");

  resultBox.classList.remove("hidden");

  document.getElementById("sentimentLabel").textContent = label;
  document.getElementById("sentimentScore").textContent = normalizedScore.toFixed(2);
  document.getElementById("interpretation").textContent = interpretation;

  // Warna dinamis
  if (label === "POSITIF") {
    resultBox.style.borderLeft = "10px solid #2a9d8f";
  }

  else if (label === "NEGATIF") {
    resultBox.style.borderLeft = "10px solid #e63946";
  }

  else {
    resultBox.style.borderLeft = "10px solid #6c757d";
  }
}
```

---

# Kelebihan Versi Ini

Versi ini lebih baik untuk komentar panjang karena:

- membaca lebih banyak kata positif dan negatif;
- mendukung komentar campuran positif-negatif;
- mendeteksi negasi seperti “tidak bersih”;
- lebih stabil untuk paragraf panjang;
- memiliki normalisasi skor;
- hasil lebih realistis;
- tampilan website lebih modern dan profesional.

---

# Contoh Komentar Panjang yang Kini Bisa Terdeteksi

```text
Pantai ini sebenarnya memiliki pemandangan yang sangat indah dan suasana yang cukup nyaman untuk menikmati sunset bersama keluarga. Namun akses jalan menuju lokasi masih cukup buruk dan terdapat banyak sampah plastik di sekitar area parkir sehingga sedikit mengurangi kenyamanan pengunjung. Walaupun demikian, air lautnya sangat jernih dan masyarakat sekitar cukup ramah terhadap wisatawan.
```

Hasil biasanya:

```text
POSITIF
```

karena opini positif lebih dominan dibanding negatif.

