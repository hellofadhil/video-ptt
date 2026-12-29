# Kerangka Utama Proyek: Video Edukasi "Model Telekomunikasi" (HyperFrames)

Dokumen ini menjadi acuan tunggal (*source of truth*) arah kreatif dan arsitektur teknis sebelum penulisan kode HyperFrames, penyusunan transkrip bertimestamp, maupun proses render.

> **Status Proyek:** Keputusan Terkunci — Siap Kurasi Aset / Lanjut Bagian 2  
> **Dasar Visual:** Analisis langsung dari video referensi [video.mp4](file:///C:/Users/User/Videos/ptt/assets/video/referensi/video.mp4) (`Material Raqil`, durasi ±01:34, vertikal 9:16 — diadaptasi ke kanvas **16:9 1920×1080**)  
> **Konteks Repo Existing:** Workspace memiliki kerangka awal HyperFrames landscape `1920×1080` di [index.html](file:///C:/Users/User/Videos/ptt/index.html) (`Model Telekomunikasi — Kelompok 7 PTT`), [hyperframes.json](file:///C:/Users/User/Videos/ptt/hyperframes.json), `assets/vendor/gsap.min.js`, dan intro terpisah [scene-0-intro.html](file:///C:/Users/User/Videos/ptt/compositions/scene-0-intro.html) yang tetap dipertahankan sebelum Bagian 1.

---

## 1. Identitas & Arah Video

### 1.1 Identitas Proyek
| Komponen | Rumusan |
| :--- | :--- |
| **Judul Materi** | Model Telekomunikasi (*Pengenalan Teknik Telekomunikasi*) |
| **Tujuan Pembelajaran** | Setelah menonton, audiens mampu: (1) membedakan komunikasi dasar dan telekomunikasi, (2) mengidentifikasi komponen utama Model Telekomunikasi (*Source, Transmitter, Channel/Noise, Receiver, Destination*), dan (3) memetakan model tersebut ke contoh sehari-hari (telepon, chat, radio/TV, internet). |
| **Target Audiens** | Mahasiswa tahun pertama / pelajar SMA-SMK / masyarakat umum yang baru mengenal konsep Teknik Telekomunikasi (familiar dengan meme internet & budaya kuliah Indonesia). |
| **Tone Narasi** | Santai, lugas, dan *conversational* (gaya kakak tingkat / teman sekelompok yang jago menyederhanakan teori). Tidak menggurui, tidak terlalu formal, namun istilah teknis tetap presisi. |
| **Kadar Humor** | **70% edukasi jernih : 30% bumbu meme & reaksi.** Meme wajib berfungsi sebagai *jembatan analogi* atau *pelepas penat* setelah kalimat teori — bukan sekadar tempelan acak yang memutus fokus. |
| **Target Durasi** | **10–11 menit** total, dibagi menjadi **7 bagian modular** (±1–2 menit per bagian) agar mudah direvisi, di-preview, dan dirender per bab. |

### 1.2 Bedah Langsung Video Referensi (`assets/video/referensi/video.mp4`)
Hasil pengamatan frame demi frame dari video referensi (±94 detik):

- **Panggung Berlapis di Atas Latar Gelap:** Latar utama hitam pekat (`#000000`), sementara materi berada di area panggung tengah-atas. Terdapat **3 karakter panggung** yang berganti cepat:
  1. **Papan Tulis Klasik** (biru-navy tua `#2B3553` berbingkai kayu cokelat) untuk pengantar & perbandingan visual (`00:07–00:24`).
  2. **Kanvas Putih Bersih (`#FFFFFF`)** untuk diagram teknis minimalis: node lingkaran biru ber-outline hitam, **garis putus-putus vertikal merah**, panah lengkung merah, dan label pendek seperti `"Kejauhan"` atau `"Eak"` (`00:25–00:36`, `00:44–01:12`).
  3. **Dark Cutout Stage (`#000000`)** untuk membandingkan 2 objek foto *cutout* langsung sebelum presenter muncul (`01:13–01:16`).
- **Trik Interaksi Visual Khas:**
  - *Prop tangan PNG* masuk dari tepi kanvas untuk "menarik/menggeser" diagram teknis (`00:31–00:35`, `01:10–01:12`) atau memberi gestur angka `"2"` (`00:54`).
  - *Meme terintegrasi ke dalam diagram*: misalnya stiker `"BATAS SUCI"` muncul tepat di sela dua garis diagram (`01:03`), atau gambar `"orang ketiga"` transparan di belakang diagram (`01:05`), atau ikon `plasticizer` muncul di atas telapak tangan presenter lalu *spin* masuk ke diagram (`00:57–00:58`).
  - *Visual crossfade/ghosting*: meme `"dipikir secara logika"` sempat *semi-transparan* di belakang diagram teknis saat kembali ke materi (`00:38`).
- **Presenter Cutout Multi-Pose:** Satu orang dengan kostum konsisten di tepi bawah-tengah, berganti **±7 pose** mengikuti intonasi setiap 2–4 detik (mikir, telapak terbuka, dua tangan menjelaskan, menunjuk diagram, menunjuk kepala, satu jari `"ide"`, menopang objek di telapak tangan).
- **Subtitle:** 1 kata per tampil (*word-by-word*), huruf kapital tebal putih ber-outline hitam tebal, posisi tetap di bawah (±78–85% tinggi layar).
- **Ritme Pergantian:** Hampir tidak ada frame diam >2–3 detik. Jika latar tidak ganti, elemen mikro tetap hidup (garis putus-putus bertambah satu per satu, label pop-in, pose presenter ganti).

### 1.3 Adaptasi Energi Video Pendek ke Durasi 10–11 Menit
Gaya TikTok/Reels berdurasi 90 detik akan membuat penonton **kelelahan (*visual fatigue*)** jika ditembakkan dengan intensitas 100% selama 11 menit penuh. Strategi adaptasi:

| Aspek | Di Video Referensi (1,5 Menit) | Adaptasi Proyek Ini (10–11 Menit) |
| :--- | :--- | :--- |
| **Tempo Beat** | 1–2 detik *non-stop* | **2–4 detik per beat** pada penjelasan teori, lalu **1–2 detik** khusus saat *hook*, *punchline* meme, dan *list* cepat. |
| **Ruang Bernapas (*Breathing Room*)** | Hampir nol jeda | Setiap akhir sub-bab (tiap 60–90 detik), beri **transisi 1,5–2 detik** (*chapter card* singkat / papan tulis bersih) agar otak penonton sempat menyimpan konsep. |
| **Frekuensi Meme** | Muncul hampir tiap 8–12 detik | **1 meme penuh setiap 20–35 detik**, plus **micro-humor** (label kocak kecil ala `"Eak"` / tangan PNG) di dalam diagram tanpa memutus alur. |
| **Pengulangan Pacing** | Datar tinggi (*all gas*) | **Gelombang Energi (*Wave Pacing*):** Hook tinggi → Penjelasan rapi (sedang) → Analogi/Meme (puncak) → Diagram bertahap (sedang-fokus) → Mini-recap (turun sebentar). |
| **Variasi Panggung** | Sering pindah setiap beberapa detik | Tahan satu panggung (misal Kanvas Putih Diagram) selama **12–25 detik** untuk satu konsep utuh, tetapi **tambahkan elemen baru** tiap 2–4 detik (*progressive build*). |

```mermaid
flowchart LR
    B1["Bag 1: Hook & Konsep Komunikasi (~0:53)"] --> B2["Bag 2: Sejarah & Lahirnya Telkom (~1:29)"]
    B2 --> B3["Bag 3: Kompleksitas & 6 Pola (~1:21)"]
    B3 --> B4["Bag 4: Jarak & Telekomunikasi (~1:03)"]
    B4 --> B5["Bag 5: 5 Komponen & Protokol (~0:58)"]
    B5 --> B6["Bag 6: Model Shannon-Weaver (~2:10)"]
    B6 --> B7["Bag 7: Karir Telkom & Penutup (~2:45)"]
```

---

## 2. Roadmap Bab (Outline 10–11 Menit)

Total target: **~10 menit 45 detik** (fleksibel 10–11 menit). **Bagian 1 dan Bagian 2** sudah memiliki naskah final; Bagian 3–7 adalah usulan struktur pedagogis untuk diisi naskah asli pada tahap berikutnya.

| Bagian | Judul Bab | Estimasi Durasi | Status Naskah | Fokus Materi & Tujuan | Momen Meme / Analogi Potensial |
| :---: | :--- | :---: | :---: | :--- | :--- |
| **Bagian 1** | **Pembuka & Apa Itu Komunikasi?** | `~00:55 – 01:05` | **Naskah Final** *(diinput user)* | Pengantar topik, definisi komunikasi, istilah *sumber* & *penerima*, 3 cara komunikasi manusia (suara, visual, tulisan), simulasi obrolan langsung (*otak → mulut → udara → telinga → otak*). | Meme *"tunggu dulu"*, `"sesimpel itu"`, *"POV: Ngobrol langsung"*, animasi gelombang suara masuk telinga. |
| **Bagian 2** | **Sejarah Singkat & Lahirnya Teknik Telekomunikasi** *(Fadhil)* | `~01:25 – 01:35` | **Naskah Final** *(diinput user)* | Solusi jarak jauh klasik (surat & jasa pos + kelebihan/kekurangannya), peran 4 ilmuwan (Ampère, Faraday, Maxwell, Hertz), prinsip elektromagnetika & eksperimen Hertz tanpa kabel, ragam perangkat (PSTN, HT, radio FM, TV, seluler), definisi Teknik Telekomunikasi, serta rumpun Teknik Elektro (*wired* vs *wireless*). | Meme menunggu surat darurat (*skeleton waiting*), `"big brain"` elektromagnetika, label `"TANPA KABEL! ⚡"` pada cincin penerima Hertz. |
| **Bagian 3** | **Kompleksitas & Enam Pola Komunikasi** *(Dhika)* | `~01:21` *(142,80–223,55s)* | **Naskah Final** *(diinput user)* | 4 pertanyaan kompleksitas komunikasi, serta 6 pola komunikasi berdasarkan jumlah pihak: 1-ke-1, 1-ke-beberapa, 1-ke-semua, beberapa-ke-1, beberapa-ke-beberapa, dan semua-ke-semua beserta contoh nyata. | Meme *Charlie Day conspiracy board*, megaphone/kelas penuh, Spider-Man menunjuk grup. |
| **Bagian 4** | **Dari Komunikasi Biasa Menuju Telekomunikasi** *(Yehezkiel)* | `~01:03` *(223,55–286,70s)* | **Naskah Final** *(diinput user)* | Faktor jarak geografis, asal kata *tele* (jauh) vs *para* (dekat/paralel), pengertian sempit (manusia) vs era modern mesin-ke-mesin (robot, sensor, drone), hingga definisi luas telekomunikasi. | Meme *Mr. Worldwide*, robot/mesin M2M, Drake *Sempit vs Luas*. |
| **Bagian 5** | **Lima Komponen Komunikasi & Protokol** *(Yehezkiel)* | `~00:58` *(286,70–344,80s)* | **Naskah Final** *(diinput user)* | 5 komponen wajib: *Sumber, Informasi, Media Transmisi, Penerima,* dan *Protokol* (tata cara penyampaian). Studi kasus bahasa: *"Selamat Pagi"* vs *"Good Morning"* hingga pentingnya koneksi utuh kelima komponen. | Meme *Confused Math Lady*, *Visible Confusion / Obi-Wan* (beda bahasa), *It's All Coming Together (Kronk)*. |
| **Bagian 6** | **Model Komunikasi Shannon–Weaver** | `~02:10` *(naskah siap di naskahhhhh.txt)* | *Siap dilanjutkan* | Blok *Source → Encoder → Channel (+Noise petir) → Decoder → Sink*, plus jalur *feedback* dua arah. | Diagram blok putih bersih + petir noise! |
| **Bagian 7** | **Peluang Karir Teknik Telekomunikasi & Penutup** | `~02:45` *(naskah siap di naskahhhhh.txt)* | *Siap dilanjutkan* | 4 kategori industri & peran utama: System/Core, Network, RF, Field, Satellite, Server Admin, Cybersecurity, dll. | Kartu profesi & penutup Kelompok 7. |

> **Catatan Modularitas:** Setiap bagian dirender sebagai sub-komposisi terpisah (`bagian_01`, `bagian_02`, ..., `bagian_07`). Revisi satu bab tidak perlu me-render ulang 10 menit penuh; penggabungan akhir dan polesan BGM/ducking/SFX komedi dilakukan secara *hybrid* di CapCut (atau digabung otomatis saat final).

---

## 3. Konsep Visual & Sistem Layout Reusable

### 3.1 Palet Warna & Gaya Panggung
Menggabungkan kejelasan visual ala referensi dengan aksen merah yang sudah terasa di template proyek existing:

| Token | Hex | Peran Visual |
| :--- | :--- | :--- |
| `--stage-black` | `#000000` | Latar utama di luar papan/kanvas, zona subtitle, dan *Dark Cutout Stage* (terkunci sesuai referensi). |
| `--canvas-white` | `#FFFFFF` | Panggung utama **Kanvas Diagram Bersih** (wajib putih murni agar `mix-blend-mode: multiply` bekerja mulus tanpa terlihat batas kotak foto). |
| `--board-navy` | `#24304E` | Panggung **Papan Tulis Klasik** dengan border kayu `#7C4D2B` (opsional untuk *intro*, *chapter card*, atau perbandingan santai). |
| `--ink-dark` | `#111827` | Garis utama ikon SVG, border node, dan teks penjelasan di atas kanvas putih. |
| `--accent-red` | `#DC2626` | **Warna aksi utama** (terinspirasi panah merah referensi & `--color-traffic` proyek existing): panah alur, garis putus-putus transmisi/ikatan, *highlight* istilah kunci. |
| `--accent-blue` | `#2563EB` | Node/ikon aktif (`Sumber`, gelombang sinyal awal, kotak komponen). |
| `--accent-green` | `#16A34A` | Status berhasil / tujuan tercapai (`Penerima`, `Destination`, centang benar). |
| `--accent-amber` | `#F59E0B` | Peringatan, *highlight* contoh, atau label *punchline* kecil. |

### 3.2 Aturan Tipografi
| Elemen | Gaya Font (Usulan) | Spesifikasi Visual | Catatan Keterbacaan |
| :--- | :--- | :--- | :--- |
| **Subtitle Narasi** | `Montserrat ExtraBold` / `Outfit Black` *(all-caps atau title-case tebal)* | Putih `#FFFFFF`, `-webkit-text-stroke: 3px #000000` *(paint-order: stroke fill)*, `text-shadow` halus bawah. Tanpa kotak background. **Mode default:** *dynamic chunk / karaoke* **2–4 kata per tampil** dengan kata aktif disorot warna kuning (`#FACC15`) atau merah (`#DC2626`). **Pengecualian:** 1 kata besar khusus momen *hook* / *punchline*. | Ukuran **64–78 px** di `16:9 (1920×1080)` (bisa naik hingga **88–96 px** untuk *punchline* 1 kata). Selalu berada di *safe zone* bawah. |
| **Judul Bab / Header Panggung** | `Outfit ExtraBold` | Gelap di atas kanvas putih, atau putih/kuning (`#FACC15`) dengan outline hitam di atas papan tulis/video. | Maksimal 4–6 kata per baris. |
| **Label Diagram SVG** | `Plus Jakarta Sans Bold` / `Open Sans Bold` | Teks kecil tegas (24–34 px di 16:9), putih ber-outline hitam tipis **atau** pill warna solid (`#DC2626` / `#111827`) dengan teks putih. | Gunakan untuk label node (`SUMBER`, `PENERIMA`, `GETARAN UDARA`) dan celetukan mikro (`"nah ini!"`, `"nyampe!"`). |
| **Teks Overlay Meme** | `Impact` / `Montserrat Black` / `Arial Bold` (gaya klasik POV) | Sesuai template meme: putih outline hitam untuk *caption* bawah/atas, atau hitam polos di bar putih atas ala meme `POV: ...`. | Singkat, langsung terbaca dalam < 1,2 detik. |

### 3.3 Aturan Diagram SVG & Optimasi Aset (`mix-blend-mode: multiply`)
1. **Kesederhanaan SVG:**
   - Stroke konsisten `4–6px` (`stroke-linecap="round"`, `stroke-linejoin="round"`).
   - Panah utama menggunakan garis lengkung/lurus merah (`#DC2626`) dengan animasi `stroke-dashoffset` (tergambar mengikuti narasi) — bukan sekadar muncul polos.
   - Garis hubungan/transmisi/sinyal memakai **garis putus-putus** (`stroke-dasharray="14 10"`) yang bisa berjalan (`dashoffset` animasi deterministik via GSAP).
   - Bentuk *wave* (gelombang suara/sinyal): kurva sinus SVG sederhana yang bergerak halus atau membesar (*scale*) di antara mulut dan telinga.
2. **Aturan Aset Latar Putih (`mix-blend-mode: multiply`):**
   - Setiap gambar stok/foto/meme berlatar putih bersih (`#FFFFFF` merata) yang ditaruh di atas **Kanvas Putih** otomatis memakai class `.asset-multiply { mix-blend-mode: multiply; }`.
   - Efek: latar putih aset "melebur" transparan dengan kanvas putih, sehingga tidak perlu *remove background* manual untuk semua properti/ikon.
   - **Pengecualian (Wajib PNG Transparan):** Aset **pose presenter cutout**, **tangan PNG** yang melintasi garis warna, **ikon yang diletakkan di atas Papan Tulis Navy / Dark Stage / Meme**, wajib menggunakan PNG transparan (`bg_mode: "transparent"`).
   - *Tips saat kurasi:* Untuk aset `white-multiply`, hindari gambar yang latar belakangnya abu-abu tipis (`#EFEFEF`) atau punya bayangan studio luas; jika terpaksa, beri penyesuaian kontras ringan `filter: brightness(1.06) contrast(1.08);` saat implementasi CSS nanti.

### 3.4 Mekanisme Pergantian Pose Karakter / Presenter Cutout
Mengacu pada gaya video referensi dengan sumber aset **karakter stok / manekin konsisten** (bukan foto anggota kelompok) agar kurasi cepat:
- **Posisi Standar (`16:9` — `1920×1080`):** Samping kiri-bawah atau kanan-bawah (tinggi ±42–55% layar), tidak menutupi tengah kanvas diagram. Khusus pada layout meme `L5`, presenter diperkecil atau diletakkan di sudut ekstrem bawah agar tidak menutupi wajah/subjek meme maupun teks overlay.
- **Daftar Pose Standar (Set Reusable untuk Seluruh 10–11 Menit):**
  1. `wave` — Menyapa / pembuka / penutup
  2. `explain_hands` — Dua tangan terbuka menjelaskan definisi
  3. `point_up` — Satu jari telunjuk ke atas (poin penting / penomoran)
  4. `point_side` — Menunjuk ke arah diagram / kartu visual di samping atau atas
  5. `think` — Tangan di dagu / ekspresi bertanya (*"apa sih...?"*)
  6. `palm_present` — Telapak terbuka menyodorkan/memperkenalkan topik atau objek
  7. `shock` — Kaget / melotot (untuk *twist*, *noise*, atau punchline)
  8. `thumbs_up` / `smirk` — Setuju / kesimpulan beres / penutup ringan
- **Trigger Pergantian:** Pose berganti mengikuti perubahan intonasi atau frasa (setiap 1–2 beat, bukan setiap kata). Pergantian menggunakan *instant swap* atau *pop mikro* deterministik (`scale: 0.96 -> 1`, `y: 12 -> 0` selama `0.15s`, `ease: "back.out(2)"`) agar terasa hidup namun tidak memusingkan.
- **Tips Kurasi Karakter Stok/Manekin:** Pilih 1 seri karakter/manekin dengan gaya pakaian & pencahayaan seragam (misal `3d white mannequin`, `business presenter cutout`, atau `cartoon mascot`) dan **wajib PNG transparan (`transparent`)**.

### 3.5 Lima Preset Layout Reusable

| Kode Preset | Nama Preset | Karakter Panggung & Komposisi | Kapan Dipakai | Animasi Khas (GSAP/SVG) |
| :--- | :--- | :--- | :--- | :--- |
| **`L1_WHITEBOARD`** | **Papan Tulis / Kanvas Diagram** | Panggung utama (Kanvas Putih `#FFFFFF` untuk diagram teknis bersih, atau varian `chalkboard` navy `#24304E` untuk pembuka/definisi klasik). Tanpa presenter, atau presenter mini di pojok. | Diagram lengkap, definisi formal, *progressive build* komponen. | Node `scale` pop-in (`back.out`), panah merah `stroke-dashoffset`, garis putus-putus aktif, label muncul bertahap. |
| **`L2_HOST_POPUP`** | **Karakter + Pop-up Visual** | Presenter cutout aktif di bawah/samping; objek foto (`prop`), ikon, atau judul pendek muncul di ruang kosong utama (kanvas putih atau *dark stage*). | Sapaan pembuka, memperkenalkan istilah baru, transisi antar poin. | Pose swap + `y` spring halus; objek *pop-in* dengan sedikit rotasi (`-4deg -> 0deg`) sinkron dengan kata kunci. |
| **`L3_COMPARE_SPLIT`** | **Perbandingan Kiri-Kanan** | Layar panggung terbagi 2 zona simetris (kiri vs kanan) atau 3 kolom mini untuk daftar cepat. Garis pemisah putus-putus merah di tengah. Varian `dark` meniru `01:13–01:15` referensi. | Membandingkan *Sumber vs Penerima*, *Suara vs Visual vs Tulisan*, *Analog vs Digital*, *Komunikasi Langsung vs Telekomunikasi*. | Sisi kiri masuk duluan, sisi kanan menyusul sesuai narasi; panah penunjuk / badge `"VS"` memantul. |
| **`L4_PROCESS_FLOW`** | **Alur Proses Animasi** | Kanvas putih penuh **horizontal (`16:9`)** untuk rangkaian **node → panah → media → node** (3–5 tahap). Opsional tangan PNG kecil di tepi. | Alur *otak → mulut → gelombang udara → telinga → otak*, dan blok *Model Telekomunikasi* di Bagian 3–5. | *Camera pan/zoom* ringan mengikuti tahap aktif, paket/ikon pesan bergerak sepanjang *path*, node aktif menyala (*scale 1.08*), gelombang berdenyut. |
| **`L5_MEME_OVERLAY`** | **Sisipan Meme + Teks Overlay** | Varian `fullscreen` (meme memenuhi area panggung 1–2 detik) atau `ghost_in_diagram` (meme disisipkan di sela/di belakang diagram ala `"BATAS SUCI"` di referensi). | Analogi lucu, reaksi setelah definisi berat, *hook*, atau penekanan *punchline*. | *Hard cut* tajam atau *zoom punch* (`1.0 -> 1.08`), teks overlay *slam* cepat; kembali ke diagram dengan *wipe* atau *crossfade* singkat. |

---

## 4. Rancangan Alur Data & Folder Proyek

### 4.1 Arsitektur Alur Produksi (Manual Kurasi + Keyword Lokal + Hybrid CapCut)

```mermaid
flowchart TD
    A["Naskah + Rekaman Voiceover per Bab"] --> B["Transkrip Bertimestamp (transcript_bagian_01.json)"]
    C["Kurasi Aset Manual (Pinterest/Google)"] --> D["assets/poses, props, icons, memes"]
    D --> E["assets_index.json (Path + Tags + bg_mode)"]
    B --> F["scenes_bagian_01.json (Beat, Layout, Tag Query, SVG Spec)"]
    E --> F
    F --> G["Validasi Lokal: Match Keyword -> Path / Tandai MISSING"]
    G --> H["Komposisi HyperFrames (HTML/CSS/SVG/GSAP)"]
    H --> I["Preview & Snapshot -> Render MP4 per Bab"]
    I --> J["Finishing Hybrid di CapCut (BGM, Ducking, SFX Komedi)"]
```

### 4.2 Struktur Folder Proyek
Menggabungkan kategori aset manual yang diminta dengan struktur HyperFrames existing di `C:\Users\User\Videos\ptt`:

```text
ptt/
├── AGENTS.md
├── kerangka_video.md                  # Dokumen ini (blueprint proyek)
├── hyperframes.json
├── package.json
├── index.html                         # Root timeline (bisa memuat 1 bab untuk preview/render modular)
│
├── assets/
│   ├── video/
│   │   └── referensi/
│   │       └── video.mp4              # Referensi gaya visual (sudah ada)
│   ├── poses/                         # Cutout PNG transparan presenter/karakter (multi-pose)
│   ├── props/                         # Foto objek nyata / stok (latar putih multiply atau PNG)
│   ├── icons/                         # Ikon teknis / anatomi sederhana (otak, mulut, telinga, dll.)
│   ├── memes/                         # Meme reaksi & template (JPG/PNG/GIF/MP4 pendek)
│   ├── audio/                         # Rekaman voiceover per file bab (bagian_01_vo.wav, bagian_02_vo.wav, dst.)
│   ├── sfx/                           # (Opsional) SFX ringan jika ditaruh di HyperFrames
│   ├── images/                        # Aset umum existing (logo.png, dll.)
│   ├── footage/                       # Footage kamera existing (IMG_1014.mp4)
│   └── vendor/
│       └── gsap.min.js                # Engine animasi lokal (sudah ada)
│
├── data/                              # [Rencana] Data terstruktur tanpa hardcode ke HTML
│   ├── assets_index.json              # Indeks seluruh aset lokal + tags/keyword
│   ├── transcript_bagian_01.json      # Transkrip level kata bertimestamp (dari Whisper/transkripsi)
│   └── scenes_bagian_01.json          # Definisi beat, layout, pose, aset, SVG, SFX cue
│
├── compositions/                      # Sub-komposisi HyperFrames per bab & komponen reusable
│   ├── scene-0-intro.html             # Intro terpisah existing (tetap disimpan, dicek keserasiannya saat gabung)
│   ├── bagian-01.html                 # [Nanti] Render bab 1
│   └── components/                    # [Nanti] Preset layout L1–L5 & subtitle reusable
│
└── renders/                           # Output MP4 per bab (siap masuk CapCut)
```

### 4.3 Konvensi Penamaan File Aset (Reusable Lintas Bab/Video)
Format: `<kategori_pendek>_<deskripsi_objek>_<ekspresi_atau_varian>.<ext>`  
Semua huruf kecil, pemisah *underscore* (`_`), bahasa Inggris atau Indonesia konsisten tanpa spasi dan **dilarang memakai nomor scene** (`scene3_gambar1.png` ❌).

- **Benar ✅:** `pose_host_explain_hands.png`, `icon_brain_blue_side.png`, `prop_hand_pointing_right.png`, `prop_envelope_letter.jpg`, `meme_cat_shocked_siapa_sangka.jpg`.
- **Salah ❌:** `bag1_beat4.png`, `gambar_baru_final2.jpg`, `Screenshot 2026-12-24.png`.

### 4.4 Rancangan Skema `data/assets_index.json`
Setiap aset terdaftar dengan `tags` agar skrip/generator adegan cukup melakukan pencocokan *keyword lokal*. Jika tidak ada aset yang cocok dengan `tag_query`, slot tersebut ditandai **`MISSING`** dan daftar aset yang perlu dicari langsung terlihat jelas.

```json
{
  "version": "1.0",
  "naming_rule": "descriptive_content_no_scene_number",
  "assets": [
    {
      "id": "pose_host_wave",
      "path": "assets/poses/pose_host_wave.png",
      "category": "poses",
      "tags": ["pose", "host", "wave", "halo", "intro", "sapa"],
      "bg_mode": "transparent",
      "status": "MISSING",
      "search_hint": "person waving hello happy cutout png"
    },
    {
      "id": "icon_brain_side",
      "path": "assets/icons/icon_brain_side.png",
      "category": "icons",
      "tags": ["brain", "otak", "ide", "pikiran", "source", "sumber"],
      "bg_mode": "white-multiply",
      "status": "MISSING",
      "search_hint": "human brain icon simple vector white background"
    },
    {
      "id": "prop_envelope_letter",
      "path": "assets/props/prop_envelope_letter.jpg",
      "category": "props",
      "tags": ["letter", "surat", "tulisan", "envelope", "pesan", "written"],
      "bg_mode": "white-multiply",
      "status": "READY",
      "search_hint": "sealed paper envelope letter stock photo white background"
    },
    {
      "id": "meme_cat_shocked",
      "path": "assets/memes/meme_cat_shocked.jpg",
      "category": "memes",
      "tags": ["meme", "shocked", "cat", "kaget", "siapa sangka", "surprised"],
      "bg_mode": "opaque",
      "status": "MISSING",
      "search_hint": "shocked staring cat meme close up"
    }
  ]
}
```

**Penjelasan field `bg_mode` & `status`:**
- `transparent`: PNG tanpa latar (wajib untuk `poses`, tangan PNG, atau aset di atas Papan Tulis Navy / *Dark Stage*).
- `white-multiply`: Foto/ikon berlatar putih bersih yang otomatis memakai CSS `mix-blend-mode: multiply` di atas Kanvas Putih.
- `opaque`: Gambar/meme berlatar penuh (ditampilkan sebagai *card* penuh atau persegi berbingkai).
- `status`: `"READY"` (file sudah ada di folder), `"MISSING"` (belum dikurasi — slot tetap bisa di-*render* sementara sebagai *placeholder wireframe* berlabel `[MISSING: id_aset]` agar timeline tetap bisa diuji sebelum aset lengkap!).

### 4.5 Rancangan Skema `data/scenes_bagian_01.json`
Siap diisi nilai `start` dan `end` (dalam detik) begitu rekaman audio & transkrip Bagian 1 tersedia:

```json
{
  "chapter_id": "bagian_01",
  "title": "Pengenalan: Apa Itu Komunikasi?",
  "audio_src": "assets/audio/bagian_01_vo.wav",
  "transcript_src": "data/transcript_bagian_01.json",
  "total_duration": null,
  "beats": [
    {
      "beat_id": "B01-01",
      "start": null,
      "end": null,
      "estimated_sec": 2.5,
      "text": "Halo semuanya!",
      "layout": "L2_HOST_POPUP",
      "stage_variant": "chalkboard",
      "pose_id": "pose_host_wave",
      "asset_slots": [
        {
          "role": "hero_popup",
          "tag_query": ["wave", "halo", "intro"],
          "resolved_asset_id": "MISSING",
          "fallback_label": "HALO SEMUANYA!"
        }
      ],
      "svg_animation": "none",
      "overlay_text": "HALO!",
      "sfx_cue": "pop_hi"
    },
    {
      "beat_id": "B01-18",
      "start": null,
      "end": null,
      "estimated_sec": 3.0,
      "text": "ide di otak sumber keluar lewat mulut,",
      "layout": "L4_PROCESS_FLOW",
      "stage_variant": "whiteboard",
      "pose_id": null,
      "asset_slots": [
        { "role": "node_1", "tag_query": ["brain", "otak"], "resolved_asset_id": "icon_brain_side" },
        { "role": "node_2", "tag_query": ["mouth", "mulut", "speaking"], "resolved_asset_id": "MISSING" }
      ],
      "svg_animation": "draw_red_arrow_node1_to_node2 + pulse_idea_spark",
      "overlay_text": "OTAK → MULUT",
      "sfx_cue": "whoosh_soft"
    }
  ]
}
```

> **Catatan `sfx_cue`:** Diisi label singkat seperti `pop_hi`, `whoosh_soft`, `vine_boom`, `ding` untuk memudahkan penempatan SFX komedi pada tahap polesan *hybrid* di CapCut (atau otomatis dipetakan ke folder `assets/sfx/` bila suatu saat diinginkan).

---

## 5. Storyboard & Daftar Keyword — Bagian 1

**Naskah Bagian 1** (±138 kata, estimasi durasi **~55–60 detik** pada kecepatan narasi edukasi santai ±140–150 kata/menit). Dipecah menjadi **20 beat** bertempo rata-rata **2–4 detik/beat**.

> **Singkatan Preset:** `L1` = Papan Tulis / Kanvas Diagram · `L2` = Karakter + Pop-up Visual · `L3` = Perbandingan Kiri-Kanan · `L4` = Alur Proses Animasi · `L5` = Sisipan Meme + Teks Overlay.

### 5.1 Tabel Storyboard & Keyword Kurasi

| ID Beat & Estimasi | Potongan Naskah | Preset Layout & Pose | Konsep Visual / Animasi SVG + Teks Overlay | Keyword Pencarian (Pinterest / Google) | Usulan Nama File & Folder |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **B01-01** *(~2,0s)* | "Halo semuanya!" | **`L2`** (`chalkboard`)<br>Pose: `wave` | Presenter muncul *pop-in* dari bawah menyapa. Balon teks / judul singkat `"HALO!"` memantul di papan tulis navy. | `happy person waving hello cutout png` | `assets/poses/pose_host_wave.png` |
| **B01-02** *(~3,5s)* | "Hari ini kami akan menjelaskan sebuah topik yang berjudul Model Telekomunikasi." | **`L1`** (`chalkboard`)<br>Pose: `palm_present` | Judul besar putih-kuning di papan tulis: **"MODEL TELEKOMUNIKASI"** + sublabel `"Pengenalan Teknik Telekomunikasi"`. Garis bawah merah SVG tergambar + ikon menara sinyal kecil melompat masuk. **Wajib `transparent` PNG** *(jangan `white-multiply`)* karena di atas papan navy gelap. | `telecommunication tower signal icon transparent png` | `assets/icons/icon_telecom_tower.png` *(`transparent`)* |
| **B01-03** *(~3,0s)* | "Nah, sebelum masuk ke pengenalan dan konsep telekomunikasi," | **`L5`** (`fullscreen`)<br>Pose: *hide* | Transisi cepat *wipe* kiri→kanan. Meme *"tunggu sebentar / hold up"* muncul 2–3 detik. **Teks overlay:** `"Tunggu dulu..."` (putih outline hitam). | `wait a minute hold up meme png` | `assets/memes/meme_hold_up_wait.jpg` |
| **B01-04** *(~3,0s)* | "kita perlu kenal dulu nih sama yang namanya komunikasi." | **`L2`** (`whiteboard`)<br>Pose: `point_up` | Kembali ke kanvas putih bersih. Kata besar **"KOMUNIKASI"** muncul di tengah, dikelilingi 2 gelembung obrolan SVG yang saling mendekat & tersambung garis putus-putus merah. | `two speech bubbles chat icon simple white background` | `assets/icons/icon_speech_bubbles_pair.png` |
| **B01-05** *(~2,5s)* | "Jadi, apa sih komunikasi itu?" | **`L2`** (`whiteboard`)<br>Pose: `think` | Teks **"APA ITU KOMUNIKASI?"** + 3 tanda tanya merah (`? ? ?`) SVG bergoyang ringan di sekitar kepala presenter. | `person thinking hand on chin confused cutout png` | `assets/poses/pose_host_think.png` |
| **B01-06** *(~3,5s)* | "Sederhananya, komunikasi adalah cara untuk menyampaikan ide," | **`L2`** (`whiteboard`)<br>Pose: `explain_hands` | Lampu bohlam ide kuning muncul *pop-in* di atas presenter, dengan garis sinar SVG berdenyut keluar. Label kecil: `"IDE"`. | `yellow lightbulb idea icon flat white background` | `assets/icons/icon_lightbulb_idea.png` |
| **B01-07** *(~3,0s)* | "pesan, atau informasi yang ada di pikiran seseorang" | **`L4`** (`whiteboard`)<br>Pose: `explain_hands` | Progressive build di samping lampu: ikon amplop pesan (`PESAN`) & dokumen/file (`INFORMASI`) muncul berjejer, lalu ketiga ikon tertarik masuk ke siluet **kepala/otak** (*`SVG scale-in`*). | `human head silhouette brain side view icon white background` | `assets/icons/icon_head_brain_side.png` |
| **B01-08** *(~2,5s)* | "ke orang lain." | **`L4`** (`whiteboard`)<br>Pose: `point_side` | Kepala/orang kedua muncul di sisi kanan kanvas. **Panah lengkung merah SVG** tergambar dari orang kiri ke kanan membawa titik ikon pesan. | `simple person talking icon minimalist white background` | `assets/icons/icon_person_minimal_right.png` |
| **B01-09** *(~2,5s)* | "Pihak yang menyampaikan disebut sumber," | **`L3`** (`whiteboard`)<br>Pose: `point_side` | Layar dibagi 2 kolom (garis putus-putus vertikal merah di tengah). **Kiri aktif (biru terang):** foto/ilustrasi orang berbicara + badge merah besar **`SUMBER`**. Kanan masih redup/abu-abu. | `person speaking megaphone stock photo white background` | `assets/props/prop_person_speaking_megaphone.jpg` |
| **B01-10** *(~2,5s)* | "sedangkan pihak yang menerima disebut penerima." | **`L3`** (`whiteboard`)<br>Pose: `point_side` *(flip/swap)* | Kiri agak mengecil, **Kanan aktif (hijau):** foto/ilustrasi orang mendengarkan + badge hijau besar **`PENERIMA`**. Keduanya kini terlihat jelas berhadapan. | `person listening hand on ear stock photo white background` | `assets/props/prop_person_listening_ear.jpg` |
| **B01-11** *(~3,5s)* | "Intinya, komunikasi adalah proses memindahkan ide atau pesan dari sumber ke penerima—" | **`L1`** (`whiteboard`)<br>Pose: *hide (fokus diagram)* | Diagram bersih penuh: kotak biru **`SUMBER`** ── `[panah merah SVG putus-putus]` ── kotak hijau **`PENERIMA`**. Ikon amplop/bohlam meluncur mulus dari kiri ke kanan di sepanjang garis panah. | `simple mail envelope icon red white background` | `assets/icons/icon_envelope_message.png` |
| **B01-12** *(~2,5s)* | "dan itulah tujuan utamanya." | **`L5`** (`ghost_in_diagram` / `fullscreen`)<br>Pose: `thumbs_up` | Diagram tetap sejenak lalu **meme "big brain / mind blown / sesimpel itu"** muncul singkat (atau semi-transparan di belakang label **`SESIMPEL ITU!`**). Centang hijau SVG pop-in di atas `PENERIMA`. | `guy pointing at head think about it meme png` | `assets/memes/meme_think_about_it_logic.jpg` |
| **B01-13** *(~2,5s)* | "Nah, manusia punya beberapa cara untuk melakukannya." | **`L2`** (`chalkboard`)<br>Pose: `point_up` | Transisi cepat *wipe*. Papan tulis menampilkan 3 kotak kosong bernomor `1`, `2`, `3` berjejer (*teaser* untuk 3 beat berikutnya). **Wajib `transparent` PNG** *(jangan `white-multiply`)* agar tidak muncul kotak putih di atas papan navy gelap. | `human hand holding up three fingers cutout transparent png` | `assets/props/prop_hand_three_fingers.png` *(`transparent`)* |
| **B01-14** *(~3,0s)* | "Bisa lewat suara, contohnya saat kita bercakap-cakap;" | **`L3`** (`whiteboard`, *kolom 1/3*)<br>Pose: *hide* | **Kolom 1 aktif:** label **`1. SUARA`**, foto dua orang ngobrol + animasi garis gelombang suara SVG kecil memancar di antara mereka. | `two friends talking face to face stock photo white background` | `assets/props/prop_two_people_talking.jpg` |
| **B01-15** *(~3,0s)* | "lewat visual, seperti bahasa isyarat;" | **`L3`** (`whiteboard`, *kolom 2/3*)<br>Pose: *hide* | **Kolom 2 aktif** (kolom 1 tetap tampil): label **`2. VISUAL`**, foto gestur bahasa isyarat / ikon mata + garis fokus merah SVG. | `sign language hand gesture photo white background` | `assets/props/prop_sign_language_hands.jpg` |
| **B01-16** *(~3,0s)* | "atau lewat tulisan, misalnya surat." | **`L3`** (`whiteboard`, *kolom 3/3*)<br>Pose: *hide* | **Kolom 3 aktif** (ketiganya kini lengkap sejajar): label **`3. TULISAN`**, foto amplop surat & pena + animasi efek *stamp* kecil `"SENT"`. | `sealed paper envelope letter stock photo white background` | `assets/props/prop_envelope_letter.jpg` |
| **B01-17** *(~3,5s)* | "Biar kebayang, coba lihat waktu kita ngobrol langsung:" | **`L5`** (`fullscreen`)<br>Pose: `palm_present` *(sudut bawah, skala kecil)* | Cut singkat ke meme/ilustrasi lucu *"mari membayangkan / focus"* 1,5–2 detik, lalu cepat *wipe* ke kanvas putih kosong. **Teks overlay:** `"POV: Ngobrol langsung"` (di bar atas meme). **Aturan tata letak:** pose `palm_present` ditempatkan di **pojok kanan-bawah / kiri-bawah skala kecil (≤35% tinggi)** di luar *safe zone* tengah meme sehingga **tidak menutupi teks overlay maupun area utama meme**. | `spongebob imagination rainbow meme template` | `assets/memes/meme_imagination_spongebob.jpg` |
| **B01-18** *(~3,0s)* | "ide di otak sumber keluar lewat mulut," | **`L4`** (`whiteboard`)<br>Pose: *hide (fokus alur)* | **Animasi Alur — Tahap 1 & 2:** Kanvas putih horizontal berisi slot alur 5 langkah. Node 1 **`OTAK (SUMBER)`** menyala dengan ikon lampu ide kecil → **panah lengkung merah SVG** menggambar ke Node 2 **`MULUT`**. | `human brain icon simple vector white background`<br>`open mouth speaking icon vector white background` | `assets/icons/icon_brain_side.png`<br>`assets/icons/icon_mouth_speaking.png` |
| **B01-19** *(~3,0s)* | "berubah jadi getaran di udara," | **`L4`** (`whiteboard`)<br>Pose: *hide (fokus alur)* | **Animasi Alur — Tahap 3:** Dari mulut, muncul **3 kurva gelombang sinus SVG berwarna biru/merah** merambat ke kanan melalui area tengah bertuliskan label kecil **`GETARAN DI UDARA`** (garis putus-putus vertikal tipis sebagai penanda "medium udara"). | `sound wave frequency icon minimal white background` | `assets/icons/icon_sound_wave.png` *(opsional — lebih tajam murni SVG!)* |
| **B01-20** *(~4,0s)* | "lalu ditangkap telinga sampai akhirnya pesannya masuk ke otak penerima." | **`L4`** (`whiteboard`)<br>Pose: `explain_hands` *(muncul kecil di pojok di 1,5s terakhir)* | **Animasi Alur — Tahap 4 & 5:** Gelombang sampai ke Node 4 **`TELINGA`** (animasi *pulse/shake* lembut saat "menangkap" gelombang) → **panah merah SVG** tergambar masuk ke Node 5 **`OTAK (PENERIMA)`**. Ikon lampu ide menyala hijau di atas otak penerima + badge kecil `"NYAMPE! ✓"`. | `human ear listening side icon vector white background` | `assets/icons/icon_ear_side.png` |

*(Catatan: Beat **B01-18 s.d. B01-20** membentuk **satu sequence kanvas putih utuh** selama ~10 detik ala diagram `Material Raqil`—tanpa ganti background, tapi elemen terus bertambah dan bergerak setiap 2–3 detik. Di akhir beat B01-20, diagram ini juga menjadi jembatan sempurna ke Bagian 2: "Nah, tapi gimana kalau jaraknya jauh...?").*

### 5.2 Rekap Checklist Aset yang Perlu Dikurasi untuk Bagian 1

#### A. Set Pose Presenter Stok / Manekin (`assets/poses/` — Wajib PNG Transparan)
| ID / Nama File | Dipakai di Beat | Status |
| :--- | :--- | :---: |
| `pose_host_wave.png` | B01-01 | `MISSING` |
| `pose_host_palm_present.png` | B01-02, B01-17 *(skala kecil sudut bawah di B01-17)* | `MISSING` |
| `pose_host_think.png` | B01-05 | `MISSING` |
| `pose_host_explain_hands.png` | B01-06, B01-07, B01-20 | `MISSING` |
| `pose_host_point_side.png` | B01-08, B01-09, B01-10 *(bisa mirror CSS untuk arah kiri)* | `MISSING` |
| `pose_host_point_up.png` | B01-04, B01-13 | `MISSING` |
| `pose_host_thumbs_up.png` | B01-12 *(reusable untuk penutup bab lain)* | `MISSING` |

#### B. Ikon, Properti & Meme (`assets/icons/`, `assets/props/`, `assets/memes/`)
- **Wajib PNG Transparan (`transparent` — dipakai di atas Papan Tulis Navy):** `icon_telecom_tower.png` *(B01-02)*, `prop_hand_three_fingers.png` *(B01-13)*.
- **Ikon (`white-multiply` atau `transparent`):** `icon_speech_bubbles_pair.png`, `icon_lightbulb_idea.png`, `icon_head_brain_side.png`, `icon_person_minimal_right.png`, `icon_envelope_message.png`, `icon_brain_side.png`, `icon_mouth_speaking.png`, `icon_ear_side.png` *(gelombang suara diutamakan murni SVG agar mudah dianimasikan).*
- **Properti (`white-multiply`):** `prop_person_speaking_megaphone.jpg`, `prop_person_listening_ear.jpg`, `prop_two_people_talking.jpg`, `prop_sign_language_hands.jpg`, `prop_envelope_letter.jpg`.
- **Meme (`opaque`):** `meme_hold_up_wait.jpg`, `meme_think_about_it_logic.jpg`, `meme_imagination_spongebob.jpg`.

---

## 5B. Storyboard & Daftar Keyword — Bagian 2 *(Sejarah Singkat & Lahirnya Teknik Telekomunikasi — Fadhil)*

**Naskah Bagian 2** (±235 kata, estimasi durasi **~86–92 detik / ±1 menit 30 detik** pada kecepatan narasi edukasi santai ±145–155 kata/menit). Dipecah menjadi **27 beat** bertempo **2–4,5 detik/beat**.

### 5B.1 Tabel Storyboard & Keyword Kurasi — Bagian 2

| ID Beat & Estimasi | Potongan Naskah | Preset Layout & Pose | Konsep Visual / Animasi SVG + Teks Overlay | Keyword Pencarian (Pinterest / Google) | Usulan Nama File & Folder |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **B02-01** *(~3,0s)* | "Untuk menjangkau jarak yang jauh tersebut," | **`L2`** (`whiteboard`)<br>Pose: `point_side` | Dua ikon manusia dipisah lebar di kiri dan kanan kanvas (reuse `icon_person_minimal_right.png`, di-mirror), dihubungkan garis putus-putus merah panjang + label `"JAUH BANGET!"`. | *(Reuse dari Bagian 1)* | `assets/icons/icon_person_minimal_right.png` |
| **B02-02** *(~3,5s)* | "manusia sepanjang sejarah terus mengembangkan berbagai peralatan dan metode." | **`L4`** (`whiteboard`)<br>Pose: *hide* | Garis linimasa horizontal SVG tergambar cepat dari kiri ke kanan melewati 3 ikon evolusi: sinyal asap → surat (`reuse`) → menara sinyal (`reuse`). | `campfire smoke signal icon minimal white background` | `assets/icons/icon_smoke_signal.png` |
| **B02-03** *(~3,5s)* | "Salah satu contoh klasiknya adalah surat yang dikirimkan melalui jasa pengiriman pos." | **`L2`** (`whiteboard`)<br>Pose: `palm_present` | Reuse amplop surat (`prop_envelope_letter.jpg`) terhubung panah merah SVG ke foto kotak pos merah / ikon kantor pos. Label: `"JASA POS"`. | `red mailbox postbox stock photo white background` | `assets/props/prop_mail_box_red.jpg` |
| **B02-04** *(~3,0s)* | "Jika kita amati, kelemahan utama cara ini adalah waktu tempuhnya yang lambat" | **`L2`** (`whiteboard`)<br>Pose: `think` | Amplop bergerak *super lambat* sepanjang garis waktu sambil ditemani foto siput di bawahnya + jam dinding SVG berputar pelan. Badge merah: `"LAMBAT!"`. | `garden snail side view stock photo white background` | `assets/props/prop_snail_slow.jpg` |
| **B02-05** *(~3,0s)* | "sehingga kurang sesuai untuk informasi yang mendesak." | **`L5`** (`fullscreen`)<br>Pose: `shock` *(sudut bawah skala kecil ≤32%)* | Hard cut meme menunggu terlalu lama. **Teks overlay:** `"POV: Nunggu balesan surat darurat"`. Pose `shock` diletakkan di pojok kanan-bawah di luar *safe zone* tengah sehingga tidak menutupi meme/teks. | `skeleton waiting on bench meme template` | `assets/memes/meme_skeleton_waiting.jpg` |
| **B02-06** *(~3,5s)* | "Meski demikian, pada era sekarang surat melalui pos tetap diperlukan dalam kondisi tertentu—" | **`L1`** (`chalkboard`)<br>Pose: `point_up` | Papan tulis navy bersih menampilkan judul **`"TAPI MASIH PERLU?"`** dengan garis bawah merah SVG + tanda tanya berubah menjadi centang hijau SVG. *(Tanpa aset `white-multiply` di atas papan gelap.)* | *(Murni tipografi + SVG)* | — |
| **B02-07** *(~3,5s)* | "misalnya untuk pengiriman dokumen fisik atau berkas resmi." | **`L3`** (`whiteboard`)<br>Pose: *hide* | Split kiri-kanan garis putus-putus merah. **Kiri:** dokumen fisik/kontrak berstempel (`"DOKUMEN FISIK"`). **Kanan:** paket kardus pengiriman (`"BERKAS RESMI"`). | `official document contract paper stamp white background`<br>`brown cardboard shipping parcel box white background` | `assets/props/prop_official_document.jpg`<br>`assets/props/prop_cardboard_parcel.jpg` |
| **B02-08** *(~3,5s)* | "Perkembangan besar baru terjadi seiring kemajuan ilmu pengetahuan" | **`L1`** (`chalkboard`)<br>Pose: `palm_present` | Chapter card papan tulis navy: **`"TITIK BALIK SAINS"`** + sublabel `"Era Elektromagnetika (Abad ke-19)"`. Animasi garis bawah merah + percikan listrik SVG kuning menyala. | *(Murni tipografi + SVG)* | — |
| **B02-09** *(~2,5s)* | "berkat temuan para ilmuwan seperti Ampere," | **`L3`** (`whiteboard`, *grid 1/4*)<br>Pose: *hide* | Grid 4 kartu potret sejajar horizontal. **Kartu 1 pop-in:** potret berbingkai rapi (`opaque`) + label **`"AMPÈRE"`**. | `andre marie ampere portrait historical painting` | `assets/props/prop_scientist_ampere.jpg` |
| **B02-10** *(~2,0s)* | "Faraday," | **`L3`** (`whiteboard`, *grid 2/4*)<br>Pose: *hide* | **Kartu 2 pop-in** di sebelah Ampère: potret berbingkai (`opaque`) + label **`"FARADAY"`**. | `michael faraday portrait historical photo` | `assets/props/prop_scientist_faraday.jpg` |
| **B02-11** *(~2,0s)* | "Maxwell," | **`L3`** (`whiteboard`, *grid 3/4*)<br>Pose: *hide* | **Kartu 3 pop-in** di sebelah Faraday: potret berbingkai (`opaque`) + label **`"MAXWELL"`**. | `james clerk maxwell portrait historical photo` | `assets/props/prop_scientist_maxwell.jpg` |
| **B02-12** *(~2,5s)* | "dan Heinrich Hertz." | **`L3`** (`whiteboard`, *grid 4/4*)<br>Pose: *hide* | **Kartu 4 pop-in** dengan border merah aktif sedikit lebih besar (*zoom 1.06*, jembatan ke eksperimen berikutnya) + label **`"HEINRICH HERTZ"`**. | `heinrich hertz portrait historical photo` | `assets/props/prop_scientist_hertz.jpg` |
| **B02-13** *(~4,0s)* | "Dari penemuan tersebut, manusia melihat bahwa hukum-hukum pada listrik dan magnet—atau elektromagnetika—" | **`L1`** (`whiteboard`)<br>Pose: `explain_hands` | Persamaan visual bersih: **`[LISTRIK — ikon petir SVG]`** `+` **`[MAGNET — ikon magnet U]`** `→` badge merah besar **`ELEKTROMAGNETIKA`**. | `red horseshoe magnet icon flat white background` | `assets/icons/icon_magnet_horseshoe.png` |
| **B02-14** *(~2,5s)* | "dapat dimanfaatkan untuk keperluan telekomunikasi." | **`L5`** (`ghost_in_diagram`)<br>Pose: `thumbs_up` *(sudut bawah kecil ≤32%)* | Meme reaksi ide jenius tampil singkat 1,5–2 detik (semi-transparan di belakang label atau full frame singkat) dengan **teks overlay:** `"Sains + Magnet = Sinyal!"`. Pose `thumbs_up` di pojok bawah agar tidak menutupi teks/meme. | `big brain expanding mind meme template` | `assets/memes/meme_big_brain_mind.jpg` |
| **B02-15** *(~4,5s)* | "Melalui eksperimen Hertz, dapat terlihat bagaimana baterai dan kumparan induksi tegangan tinggi di sisi pemancar (transmitter)" | **`L4`** (`whiteboard`, *Hertz 1/3*)<br>Pose: *hide* | **Sequence Kanvas Putih Eksperimen Hertz (Tahap 1):** Sisi kiri menampilkan kotak biru **`PEMANCAR (TRANSMITTER)`** berisi ikon baterai + **kumparan induksi & *spark gap* murni SVG** (lilitan tembaga + percikan kuning-merah berdenyut). | `simple battery power icon vector white background` | `assets/icons/icon_battery_simple.png` |
| **B02-16** *(~4,0s)* | "menghasilkan gelombang yang merambat melintasi ruang" | **`L4`** (`whiteboard`, *Hertz 2/3*)<br>Pose: *hide* | **Tahap 2:** Dari *spark gap* kiri, **gelombang elektromagnetik SVG** (kurva sinus merah-biru ganda) merambat ke kanan melintasi area tengah dengan garis putus-putus vertikal tipis berlabel **`RUANG BEBAS`**. | *(Murni animasi SVG)* | — |
| **B02-17** *(~4,5s)* | "hingga diterima oleh cincin penerima (receiver) tanpa sambungan kabel." | **`L4`** (`whiteboard`, *Hertz 3/3*)<br>Pose: `shock` *(pojok bawah di 1,5s terakhir)* | **Tahap 3:** Di sisi kanan, **cincin tembaga bercelah murni SVG** menyala hijau saat gelombang tiba dan memunculkan percikan kecil! Label: **`CINCIN PENERIMA (RECEIVER)`** + stiker merah kecil miring **`"TANPA KABEL! ⚡"`**. | *(Murni SVG; pose `shock` dari set poses)* | `assets/poses/pose_host_shock.png` |
| **B02-18** *(~3,5s)* | "Dari prinsip elektromagnetika inilah berkembang berbagai perangkat telekomunikasi," | **`L2`** (`whiteboard`)<br>Pose: `point_up` | Teks besar **`"PERANGKAT TELEKOMUNIKASI"`** di tengah atas kanvas putih dengan 5 panah cabang merah SVG mengarah ke bawah (menyiapkan 5 slot perangkat). | *(Murni tipografi + SVG)* | — |
| **B02-19** *(~2,5s)* | "seperti telepon analog atau PSTN," | **`L4`** (`whiteboard`, *showcase 1/5*)<br>Pose: *hide* | **Slot 1 pop-in:** telepon kabel analog (`white-multiply`) + label **`PSTN / ANALOG`**. | `classic corded landline telephone stock photo white background` | `assets/props/prop_landline_phone.jpg` |
| **B02-20** *(~2,5s)* | "Handy Talkie (HT)," | **`L4`** (`whiteboard`, *showcase 2/5*)<br>Pose: *hide* | **Slot 2 pop-in:** perangkat HT / walkie-talkie (`white-multiply`) + label **`HT`**. | `two way radio walkie talkie stock photo white background` | `assets/props/prop_walkie_talkie.jpg` |
| **B02-21** *(~2,0s)* | "radio FM," | **`L4`** (`whiteboard`, *showcase 3/5*)<br>Pose: *hide* | **Slot 3 pop-in:** radio FM portable (`white-multiply`) + label **`RADIO FM`**. | `portable fm radio receiver stock photo white background` | `assets/props/prop_radio_fm.jpg` |
| **B02-22** *(~2,0s)* | "televisi," | **`L4`** (`whiteboard`, *showcase 4/5*)<br>Pose: *hide* | **Slot 4 pop-in:** unit televisi (`white-multiply`) + label **`TELEVISI`**. | `modern flat screen television front view white background` | `assets/props/prop_television_set.jpg` |
| **B02-23** *(~2,5s)* | "hingga jaringan seluler." | **`L4`** (`whiteboard`, *showcase 5/5*)<br>Pose: *hide* | **Slot 5 pop-in:** smartphone + reuse `icon_telecom_tower.png` (`transparent` tetap tajam di kanvas putih) + label **`SELULER`**. | `modern smartphone front view stock photo white background` | `assets/props/prop_smartphone_front.jpg` |
| **B02-24** *(~4,5s)* | "Adapun cabang keteknikan yang mempelajari cara menyampaikan informasi dari satu titik—yakni sumber atau pemancar—ke titik lain sebagai penerima" | **`L1`** (`whiteboard`)<br>Pose: *hide* | Diagram blok ringkas (sejalan dengan B01-11): kotak biru **`SUMBER / PEMANCAR`** ── `[panah merah SVG + gelombang]` ── kotak hijau **`PENERIMA`**. | *(Reuse `icon_envelope_message.png` + SVG)* | `assets/icons/icon_envelope_message.png` |
| **B02-25** *(~3,5s)* | "dengan menggunakan prinsip elektromagnetika dikenal sebagai Teknik Telekomunikasi." | **`L1`** (`chalkboard`)<br>Pose: `palm_present` | Papan tulis navy menampilkan definisi tegas: **`TEKNIK TELEKOMUNIKASI`** + garis bawah merah SVG + sublabel `"Elektromagnetika → Informasi Jarak Jauh"`. *(Tanpa aset `white-multiply`.)* | *(Murni tipografi + SVG)* | — |
| **B02-26** *(~3,5s)* | "Karena bertumpu pada listrik dan magnet, bidang ini berada satu rumpun dengan Teknik Elektro," | **`L2`** (`whiteboard`)<br>Pose: `explain_hands` | Diagram pohon/cabang SVG sederhana: kotak induk **`TEKNIK ELEKTRO`** (petir + reuse `icon_magnet_horseshoe.png`) bercabang ke **`TEKNIK TELEKOMUNIKASI`** + badge hijau `"SATU RUMPUN ✓"`. | *(Reuse `icon_magnet_horseshoe.png` + SVG)* | — |
| **B02-27** *(~3,5s)* | "baik untuk transmisi berkabel (wired) maupun nirkabel (wireless)." | **`L3`** (`whiteboard`)<br>Pose: `point_side` | Split kiri-kanan garis putus-putus merah. **Kiri (`WIRED / BERKABEL`):** foto kabel jaringan/koaksial (`white-multiply`). **Kanan (`WIRELESS / NIRKABEL`):** reuse `icon_telecom_tower.png` + animasi gelombang sinyal Wi-Fi SVG. | `ethernet network cable coil stock photo white background` | `assets/props/prop_network_cable_wired.jpg` |

*(Sequence **B02-15 s.d. B02-17** = 1 kanvas putih utuh ±13 detik untuk eksperimen Hertz; Sequence **B02-18 s.d. B02-23** = 1 kanvas putih *progressive showcase* ±15 detik untuk 5 perangkat telekomunikasi — keduanya menjaga ritme dinamis tanpa memicu *visual fatigue*!)*

### 5B.2 Rekap Checklist Aset Bagian 2

#### A. Aset Reusable dari Bagian 1 (Tidak Perlu Cari Ulang!)
- **Poses (`assets/poses/`):** `pose_host_point_side.png`, `pose_host_palm_present.png`, `pose_host_think.png`, `pose_host_point_up.png`, `pose_host_explain_hands.png`, `pose_host_thumbs_up.png`.
- **Ikon & Properti:** `icon_person_minimal_right.png`, `icon_telecom_tower.png` *(`transparent`)*, `icon_envelope_message.png`, `prop_envelope_letter.jpg`.

#### B. Aset Baru yang Perlu Dikurasi untuk Bagian 2
- **Pose Baru (`assets/poses/` — Wajib PNG Transparan):**
  - `pose_host_shock.png` *(B02-05, B02-17 — juga reusable untuk bagian Noise di Bagian 4!)*
- **Ikon Baru (`assets/icons/` — `white-multiply`):**
  - `icon_smoke_signal.png`, `icon_magnet_horseshoe.png`, `icon_battery_simple.png`.
- **Properti Baru (`assets/props/` — `white-multiply`):**
  - `prop_mail_box_red.jpg`, `prop_snail_slow.jpg`, `prop_official_document.jpg`, `prop_cardboard_parcel.jpg`, `prop_landline_phone.jpg`, `prop_walkie_talkie.jpg`, `prop_radio_fm.jpg`, `prop_television_set.jpg`, `prop_smartphone_front.jpg`, `prop_network_cable_wired.jpg`.
- **Potret Ilmuwan (`assets/props/` — `opaque`, tampil dalam bingkai kartu rapi):**
  - `prop_scientist_ampere.jpg`, `prop_scientist_faraday.jpg`, `prop_scientist_maxwell.jpg`, `prop_scientist_hertz.jpg`.
- **Meme Baru (`assets/memes/` — `opaque`):**
  - `meme_skeleton_waiting.jpg`, `meme_big_brain_mind.jpg`.

> **Catatan Efisiensi:** Tidak ada aset `white-multiply` baru yang dipasang di atas `chalkboard` navy (B02-06, B02-08, dan B02-25 murni menggunakan tipografi + SVG + pose transparan).

---

## 6. Keputusan Proyek Terkunci

Kelima keputusan kunci pra-produksi telah dikonfirmasi dan berlaku untuk seluruh bab (Bagian 1–7):

| # | Keputusan | Pilihan Final | Catatan Implementasi |
| :---: | :--- | :--- | :--- |
| **1** | **Rasio Layar** | **`16:9 Landscape (1920×1080)`** | Mengikuti repo existing [index.html](file:///C:/Users/User/Videos/ptt/index.html); lega untuk diagram alur horizontal dan nyaman ditonton 10–11 menit. |
| **2** | **Cutout Presenter** | **Pilihan B — Karakter Stok / Manekin Konsisten** | Menggunakan satu seri karakter/manekin PNG transparan lintas pose (bukan foto anggota kelompok) agar kurasi cepat & seragam. |
| **3** | **Gaya Subtitle** | **Pilihan B — 2–4 Kata per Tampil (*Dynamic Chunk / Karaoke*)** | Kata aktif disorot warna kuning (`#FACC15`) atau merah (`#DC2626`). Pengecualian: **1 kata besar** diizinkan khusus momen *hook* / *punchline*. |
| **4** | **Tema Visual Panggung** | **Pilihan A — Mengikuti Referensi** | Latar utama hitam pekat (`#000000`), Kanvas Diagram putih murni (`#FFFFFF`), Papan Tulis navy (`#24304E`), dan aksen utama merah (`#DC2626`). Aset di atas papan navy wajib PNG transparan (`transparent`), bukan `white-multiply`. |
| **5** | **Intro & Format Audio** | **Intro Terpisah + Audio per Bab** | [scene-0-intro.html](file:///C:/Users/User/Videos/ptt/compositions/scene-0-intro.html) tetap disimpan sebagai intro sebelum Bagian 1 (keserasiannya dicek saat penggabungan). Voiceover direkam terpisah per file bab (`assets/audio/bagian_01_vo.wav`, `bagian_02_vo.wav`, dst.). |
