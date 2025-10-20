# 🎮 Rock Paper Scissors - The Ultimate Version

[![Python Version](https://img.shields.io/badge/python-3.6%2B-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![AI Powered](https://img.shields.io/badge/AI-Markov%20Chain-orange.svg)]()

Sebuah implementasi canggih dari permainan klasik Rock-Paper-Scissors dengan berbagai tingkat kesulitan AI, termasuk algoritma pembelajaran mesin menggunakan Markov Chain!

## 📋 Daftar Isi

- [Fitur](#-fitur)
- [Mode Permainan](#-mode-permainan)
- [Instalasi](#-instalasi)
- [Cara Menggunakan](#-cara-menggunakan)
- [Teknologi](#-teknologi)
- [Algoritma AI](#-algoritma-ai)
- [Struktur Kode](#-struktur-kode)
- [Contoh Output](#-contoh-output)
- [Kontribusi](#-kontribusi)
- [Lisensi](#-lisensi)

## ✨ Fitur

- 🤖 **5 Mode AI Berbeda** - Dari random hingga impossible!
- 🧠 **Machine Learning** - Menggunakan Markov Chain untuk memprediksi pola pemain
- 📊 **Statistik Detail** - Lacak performa Anda di setiap mode
- 🎭 **Mode Rahasia** - Rock-Paper-Scissors-Lizard-Spock (Big Bang Theory)
- 🤺 **Bot Battle** - Saksikan dua AI bertarung satu sama lain
- 🎨 **Interface Colorful** - Dengan ANSI color codes untuk pengalaman lebih baik
- 💾 **Session Statistics** - Statistik terakumulasi selama sesi bermain

## 🎯 Mode Permainan

### 1. 🟢 Beginner Mode (Easy)
**AI Strategi:** Random
- AI memilih secara acak setiap putaran
- Peluang menang: ~33% (fair game)
- Cocok untuk: Pemula yang ingin berlatih

### 2. 🟡 Intermediate Mode
**AI Strategi:** Algorithm-based Pattern Detection
- Mendeteksi jika pemain sering mengulang pilihan
- Menyesuaikan strategi berdasarkan hasil sebelumnya
- Melacak winning streak dan mengubah taktik
- Peluang menang: ~30-40% (tergantung pola pemain)
- Cocok untuk: Pemain yang ingin tantangan sedang

**Algoritma:**
```python
- Deteksi streak: Jika pemain mengulang pilihan 3x+
- Counter strategy: Memilih yang mengalahkan pilihan pemain
- Adaptive mode: Berubah ke random jika terlalu dominan
```

### 3. 🟠 Expert Mode
**AI Strategi:** Markov Chain Machine Learning
- Mempelajari pola transisi pemain (pilihan sebelumnya → pilihan sekarang)
- Membangun model probabilistik dari riwayat permainan
- Prediksi berdasarkan 3 transition matrices (win, lose, tie)
- Peluang menang: ~20-35% (semakin lama bermain, semakin pintar AI)
- Cocok untuk: Pemain berpengalaman yang suka tantangan

**Cara Kerja:**
```
Tracking: Rock → Paper (setelah menang)
Building: Probability matrix dari semua transisi
Predicting: Pilihan berikutnya berdasarkan pola historis
Countering: Memilih yang mengalahkan prediksi
```

### 4. 🔴 Super Hard Mode
**AI Strategi:** Psychic (Impossible to Win)
- AI "melihat" pilihan pemain sebelum bermain
- Selalu memilih counter yang sempurna
- Mode untuk testing atau challenge ekstrem
- Peluang menang: 0% (impossible!)
- Cocok untuk: Yang suka tantangan... mustahil 😈

### 5. 🎭 Big Bang Mode (Hidden)
**AI Strategi:** Markov Chain + RPSLS Rules
- Rock-Paper-Scissors-Lizard-Spock (5 pilihan)
- Rules dari TV Series "The Big Bang Theory"
- Menggunakan advanced Markov Chain untuk 5x5 matrix
- Easter egg: "Bazinga!" references
- Unlock: Masukkan "73" saat memilih mode

**RPSLS Rules:**
```
✊ Rock crushes Scissors & Lizard
✋ Paper covers Rock & disproves Spock
✌️  Scissors cuts Paper & decapitates Lizard
🦎 Lizard eats Paper & poisons Spock
🖖 Spock vaporizes Rock & smashes Scissors
```

### 6. 🤖 Bot Battle Mode
**Simulation:** Algorithm AI vs Markov Chain AI
- 100,000 rounds otomatis
- Perbandingan performa dua algoritma
- Statistik lengkap win rate
- Cocok untuk: Analisis dan pembelajaran algoritma

## 🚀 Instalasi

### Prerequisites
- Python 3.6 atau lebih tinggi
- Tidak memerlukan library eksternal (pure Python!)

### Langkah Instalasi

1. **Clone repository**
```bash
git clone https://github.com/shidqisyaffa/Rock-Paper-Scissors---The-Ultimate-Version.git
cd rock-paper-scissors-ultimate
```
Atau untuk Jupyter Notebook:

```bash
jupyter notebook Rock Paper Scissors Game.ipynb
```

## 📖 Cara Menggunakan

### Gameplay

1. **Pilih Mode** dari menu utama (1-5)
2. **Masukkan Pilihan:**
   - `0` = Rock (Batu)
   - `1` = Paper (Kertas)
   - `2` = Scissors (Gunting)
   - `5` = Exit (Keluar)
3. **Lihat Hasil** dan statistik
4. **Lanjut bermain** atau kembali ke menu

### Unlock Hidden Mode

Cara 1: Masukkan `73` saat memilih mode
Cara 2: Perhatikan hint "Bazinga!" 😉

### Contoh Session

```
╔═══════════════════════════════════════════════════════════╗
║    ROCK PAPER SCISSORS - THE ULTIMATE VERSION             ║
╚═══════════════════════════════════════════════════════════╝

Select mode (1-5) or 0 to exit: 3

=== EXPERT MODE (Markov Chain AI) ===

0: Rock, 1: Paper, 2: Scissors
> 0

You chose: Rock
Machine chose: Scissors
Result: You Win!

0: Rock, 1: Paper, 2: Scissors, 5: Exit
> 1

You chose: Paper
Machine chose: Rock
Result: You Win!
```

## 🛠 Teknologi

### Core Technologies
- **Python 3.6+** - Bahasa pemrograman utama
- **Random Module** - Untuk AI random dan probabilistic selection
- **ANSI Escape Codes** - Untuk colored terminal output

### Algoritma & Konsep

#### 1. Markov Chain
```python
P(next_move | current_state, result) = transition_probability
```
- First-order Markov Chain
- State space: {Rock, Paper, Scissors}
- Separate matrices untuk Win/Lose/Tie scenarios

#### 2. Pattern Recognition
- Streak detection (consecutive same moves)
- Win rate tracking
- Adaptive counter-strategies

#### 3. Game Theory
- Nash Equilibrium pada mode random
- Exploitative play pada mode learning
- Minimax-inspired decision making

## 📂 Struktur Kode

```
rock-paper-scissors-ultimate/
│
├── Rock Paper Scissors Game.ipynb   # File Jupyter Notebook utama yang berisi:
│   │
│   ├── Cell 1: Imports, Konstanta, dan GameStats Class
│   ├── Cell 2: MarkovChain Class
│   ├── Cell 3: Fungsi Game Logic (check_win, get_input, update_stats, dll.)
│   ├── Cell 4: Mode Permainan Dasar (easy_mode, intermediate_mode, expert_mode)
│   ├── Cell 5: Mode Permainan Lanjutan (super_hard_mode, bigbang_mode, bot_battle)
│   └── Cell 6: Fungsi Menu Utama (main_menu) dan Eksekusi
│
├── README.md                # File dokumentasi ini
└── LICENSE                  # Lisensi MIT
```

### Class Structure

```python
GameStats
├── easy: dict
├── intermediate: dict
├── expert: dict
├── hard: dict
├── bigbang: dict
└── hidden_found: bool

MarkovChain
├── __init__(choices)
├── update(prev, curr, result)
├── predict(prev, result)
└── _build_matrix(trans_dict)
```

### Function Overview

| Function | Purpose | AI Level |
|----------|---------|----------|
| `easy_mode()` | Random AI | None |
| `intermediate_mode()` | Pattern detection AI | Medium |
| `expert_mode()` | Markov Chain AI | High |
| `super_hard_mode()` | Impossible AI | Max |
| `bigbang_mode()` | RPSLS + ML | High |
| `bot_battle()` | AI vs AI simulation | - |

## 📊 Contoh Output

### Game Session
```
You chose: Rock
Machine chose: Paper
Result: You Lose!

=== Your Stats ===

You won 15 times!
You lost 12 times!
You tied 3 times!
Win rate: 50.00% on Expert Mode
```

### Final Statistics
```
╔════════════════════════════════════╗
║       FINAL STATISTICS             ║
╚════════════════════════════════════╝

Easy Mode:
Win rate: 35.00% (7/20 games)

Intermediate Mode:
Win rate: 42.86% (12/28 games)

Expert Mode:
Win rate: 31.25% (10/32 games)

Super Hard Mode:
Win rate: 0.00% (0/15 games)

Big Bang Mode:
Win rate: 28.57% (4/14 games)
```

### Bot Battle Results
```
=== BOT BATTLE MODE ===
After 100000 rounds:

Bot 1 (Algorithm): Won 33247, Lost 33891, Tied 32862
Bot 2 (Markov Chain): Won 33891, Lost 33247, Tied 32862

Winner: Bot 2 (Markov Chain AI) with 50.58% win rate!
```

## 🧪 Testing & Analysis

### Markov Chain Effectiveness

Berdasarkan 100k rounds simulation:
- **vs Random AI**: ~50% win rate (expected: 50%)
- **vs Pattern Players**: ~55-65% win rate
- **vs Algorithm AI**: ~48-52% win rate

### Algorithm Performance

| Mode | Avg Win Rate | Learning Curve | Memory Usage |
|------|-------------|----------------|--------------|
| Random | 33.3% | Flat | O(1) |
| Algorithm | 35-45% | Slow | O(1) |
| Markov Chain | 45-55% | Fast | O(n²) |

## 📚 Referensi

- [Markov Chain Theory](https://en.wikipedia.org/wiki/Markov_chain)
- [Rock-Paper-Scissors Statistics](https://www.wrpsa.com/)
- [Big Bang Theory RPSLS](https://the-big-bang-theory.com/rock-paper-scissors-lizard-spock/)
- [Game Theory in RPS](https://www.tandfonline.com/doi/abs/10.1080/00029890.2016.1144120)

## 👨‍💻 Author

**shidqisyaffa**
- GitHub: [@shidqisyaffa](https://github.com/shidqisyaffa)

## 📄 Lisensi

Project ini dilisensikan di bawah MIT License - lihat file [LICENSE](LICENSE) untuk detail.

## 🙏 Acknowledgments

- Terinspirasi dari klasik Rock-Paper-Scissors
- Big Bang Theory untuk RPSLS variant
- Komunitas Python untuk dokumentasi yang luar biasa
- Sheldon Cooper untuk "Bazinga!" 😄

## 🌟 Star History

Jika project ini membantu Anda, berikan ⭐ di GitHub!

---

**Made with ❤️ and lots of ☕**

*"Rock breaks scissors, scissors cuts paper, paper covers rock, Markov Chain beats them all!"*