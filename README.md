<h1 align="center">Fortune Teller Bot</h1>

<p align="center">
  Multimodal AI Telegram bot offering coffee cup photo readings, 3-card Tarot spreads, daily horoscopes, dream interpretation, and Yes/No oracle guidance.<br />
  <em>Kahve fincanı fotoğrafı yorumlama, 3 kartlı Tarot açılımı, günlük burç, rüya tabiri ve Evet/Hayır sarkaçı sunan yapay zekâlı Telegram fal botu.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.12+" />
  <img src="https://img.shields.io/badge/Google%20Gemini-Auto%20Flash%20%2B%20Vision-F38020?style=flat-square&logo=google&logoColor=white" alt="Google Gemini Flash + Vision" />
  <img src="https://img.shields.io/badge/Telegram-Webhook%20%26%20Polling-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Bot" />
  <img src="https://img.shields.io/badge/Render-Web%20Service-46E3B7?style=flat-square&logo=render&logoColor=black" alt="Render" />
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

<p align="center">
  <a href="#english"><img src="https://img.shields.io/badge/Language-English-5E81AC?style=flat-square" alt="English" /></a>
  <a href="#türkçe"><img src="https://img.shields.io/badge/Dil-T%C3%BCrk%C3%A7e-3B4252?style=flat-square" alt="Türkçe" /></a>
</p>

---

## English

### ✨ Features
- **Coffee Cup Photo Reading (Gemini Vision):** Send a photo of your Turkish coffee cup to get an interpretation of shapes and symbols visible in the grounds.
- **3-Card Tarot Spread (`/tarot`):** Draws 3 unique Major Arcana cards (**Past / Present / Future**, Upright or Reversed) tailored to your question.
- **Daily Tarot Card (`/gunun_karti`):** Deterministic daily card energy tied to each user and calendar day.
- **12 Zodiac Signs (`/burc`):** Interactive keyboard menu for all 12 signs with Turkish/English alias support.
- **Yes/No Pendulum (`/evethayir`) &amp; Dream Interpretation (`/ruya`):** Fast oracle answers with short-term conversation memory (`/sifirla` to reset).
- **Auto Gemini Flash Discovery &amp; Failover:** Queries active `Gemini Flash` models via lightweight REST requests and fails over cleanly on 404/429 responses.
- **Render 24/7 Webhook &amp; Actions Runner:** Serves `/webhook` and `GET /health` on `$PORT` (`10000` in Docker), with optional GitHub Actions keep-alive (`RENDER_URL`) or standalone `--once` polling (`ENABLE_ACTIONS_POLLING=true`).

### 💬 Telegram Commands

| Command | Description |
| :--- | :--- |
| `/start` | Starts the bot and opens the interactive menu |
| `/tarot [question]` | Draws a 3-card Past / Present / Future Tarot spread |
| `/gunun_karti` *(or `/kart`)* | Draws your deterministic daily Tarot card |
| `/kahve` *(or send a photo)* | Multimodal Turkish coffee cup photo reading |
| `/burc` *(or `/burc akrep`)* | Opens the 12-sign menu or fetches a zodiac reading |
| `/evethayir <question>` | Mystic Yes/No pendulum response |
| `/ruya <dream>` | Interprets symbols in your dream |
| `/sifirla` | Clears short-term conversation memory |
| `/yardim` | Shows usage guide |

### 📋 Prerequisites
- Telegram Bot Token from [@BotFather](https://t.me/BotFather)
- Free API key from [Google AI Studio](https://aistudio.google.com/app/apikey)
- Render account, GitHub Actions, Docker, or Python `3.12+`

### 🚀 Quick Start
- **Option A — Deploy 24/7 on Render (Recommended):** Fork this repo, create a Web Service from `render.yaml` on [Render.com](https://render.com), set `TELEGRAM_TOKEN` and `GEMINI_API_KEY`, and optionally set GitHub Actions variable `RENDER_URL` for 14-minute `/health` keep-alive pings.
- **Option B — Serverless via GitHub Actions:** Set `TELEGRAM_TOKEN` + `GEMINI_API_KEY` in Secrets and `ENABLE_ACTIONS_POLLING=true` in Repository Variables, then enable the `Fortune Teller Bot Runner` workflow.
- **Option C — Local / Docker:**
```bash
git clone https://github.com/ysfsturan/Fortune_Teller_Bot.git
cd Fortune_Teller_Bot
python -m venv .venv
pip install -r requirements.txt
cp .env.example .env   # add TELEGRAM_TOKEN and GEMINI_API_KEY
python main.py
```

Or run with Docker:
```bash
docker build -t fortune-teller-bot .
docker run --rm --env-file .env -p 10000:10000 fortune-teller-bot
```

Run unit tests:
```bash
python -m unittest discover -s tests -v
```

---

## Türkçe

### ✨ Özellikler
- **Fotoğrafla Kahve Falı (Gemini Vision):** Kapattığın kahve fincanının fotoğrafını doğrudan bota gönder; telvedeki sembolleri inceleyip yorumlasın.
- **3 Kartlı Tarot Açılımı (`/tarot`):** 22 Büyük Arkana destesinden **Geçmiş / Şimdi / Gelecek** için Düz veya Ters 3 kart çekip soruna özel yorum yazar.
- **Günün Kartı (`/gunun_karti`):** Sana ve bugüne özel gün boyu tutarlı tarot kartı enerjisi verir.
- **12 Burç Yorumu (`/burc`):** Etkileşimli burç butonlarıyla tek dokunuşta günlük astroloji rehberliği sağlar.
- **Evet / Hayır Sarkaçı (`/evethayir`) &amp; Rüya Tabiri (`/ruya`):** Kısa sohbet hafızalı (`/sifirla` ile temizlenir) hızlı yanıtlar sunar.
- **Otomatik Aktif Gemini Flash Keşfi:** Google AI üzerinden güncel `Flash` modellerini otomatik bulur; `404`/`429` durumunda sıradaki modele otomatik geçer.
- **Render Webhook + Sağlık Ucu (`/health`) &amp; Actions Keep-Alive:** `$PORT` (Docker'da `10000`) üzerinde `/health` ve gizli doğrulamalı `/webhook` uçları açar.

### 💬 Telegram Komutları

| Komut | Açıklama |
| :--- | :--- |
| `/start` | Botu başlatır ve etkileşimli ana menüyü açar |
| `/tarot [soru]` | Geçmiş / Şimdi / Gelecek 3 kartlı Tarot açılımı yapar |
| `/gunun_karti` *(veya `/kart`)* | Bugüne özel tarot kartını çeker |
| `/kahve` *(veya doğrudan fotoğraf)* | Kahve fincanı fotoğrafıyla görsel fal yorumu yapar |
| `/burc` *(veya `/burc akrep`)* | Burç seçim menüsünü açar veya doğrudan yorum getirir |
| `/evethayir <soru>` | Mistik sarkaçtan Evet / Hayır yanıtı alır |
| `/ruya <rüya>` | Rüyandaki sembolleri yorumlar |
| `/sifirla` | Sohbet geçmişini temizler |
| `/yardim` | Kullanım rehberini gösterir |

### 📋 Gereksinimler
- [@BotFather](https://t.me/BotFather) üzerinden Telegram Bot Token
- [Google AI Studio](https://aistudio.google.com/app/apikey) üzerinden Gemini API Anahtarı
- Render hesabı, GitHub Actions, Docker veya Python `3.12+`

### 🚀 Kurulum ve Hızlı Başlangıç
- **Yöntem 1 — Render.com Üzerinde 7/24 Çalıştırma (Önerilen):** Repoyu Fork'layıp [`render.yaml`](render.yaml) üzerinden Web Service oluşturun (`TELEGRAM_TOKEN`, `GEMINI_API_KEY`). Uykuya geçmemesi için GitHub **Variables** altına `RENDER_URL` eklerseniz Actions her 14 dakikada bir `/health` yoklaması atar.
- **Yöntem 2 — Yalnızca GitHub Actions (Sunucusuz):** Secrets içine `TELEGRAM_TOKEN`, `GEMINI_API_KEY` ve Variables içine `ENABLE_ACTIONS_POLLING=true` ekleyip `Fortune Teller Bot Runner` iş akışını açın.
- **Yöntem 3 — Kendi Bilgisayarında / Docker:**
```bash
git clone https://github.com/ysfsturan/Fortune_Teller_Bot.git
cd Fortune_Teller_Bot
python -m venv .venv
pip install -r requirements.txt
copy .env.example .env   # TELEGRAM_TOKEN ve GEMINI_API_KEY ekle
python main.py
```

Docker ile çalıştırmak için:
```bash
docker build -t fortune-teller-bot .
docker run --rm --env-file .env -p 10000:10000 fortune-teller-bot
```

Testleri çalıştırmak için:
```bash
python -m unittest discover -s tests -v
```

---

## 📁 Proje Yapısı / Project Structure

```text
Fortune_Teller_Bot/
├── .github/
│   └── workflows/
│       ├── bot-runner.yml      # Scheduled keep-alive / --once polling runner
│       └── ci.yml              # Unit test CI workflow
├── src/
│   ├── bot.py                  # Core commands, vision & fortune handlers
│   ├── config.py               # Environment & webhook configuration
│   ├── gemini_client.py        # Gemini Flash auto-discovery & vision REST client
│   ├── mystic_data.py          # Major Arcana cards & zodiac metadata
│   ├── server.py               # HTTP /webhook & /health server
│   └── telegram_client.py      # Telegram Bot API client
├── tests/
│   └── test_fortune_bot.py     # Unit tests
├── .env.example
├── .gitignore
├── Dockerfile
├── main.py
├── render.yaml
├── requirements.txt
└── README.md
```

## ⚠️ Yasal Uyarı / Disclaimer

Bu bot eğlence ve kişisel farkındalık amacıyla yapay zekâ dil ve görsel modelleri kullanılarak geliştirilmiştir; üretilen yanıtlar tıbbi, hukuki, psikolojik veya finansal tavsiye niteliği taşımaz.  
*(Generated for entertainment and reflection only; responses do not constitute medical, legal, psychological, or financial advice.)*

---

<p align="center">
  Made w/❤️ by <strong>Yusuf Sami Turan</strong> ·
  <a href="https://ysfsturan.github.io/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/yusufsamituran/">LinkedIn</a>
</p>
