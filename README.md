# Sev7en Club — English Star Jump

Game kuis Bahasa Inggris bertema naik tangga awan ke luar angkasa. Pemain menjawab
soal dengan memilih tangga kiri/kanan; jawaban benar menaikkan bintang satu tingkat,
jawaban salah membuat awan hancur, memotong poin **50%** (minimum 100), dan membuat
pemain jatuh **1 tangga (100 m)** ke pijakan aman sebelumnya. Bank soal berisi
**50 soal satu tema**, *Talking about My Living Room* (gabungan quiz_a 1–25 +
quiz_b 26–50).

Dunia permainan ditampilkan dalam **3D** memakai renderer software buatan sendiri:
proyeksi perspektif, painter's algorithm, dan shading toon digambar ke Canvas 2D —
tanpa WebGL, tanpa three.js, dan tanpa dependency. Tetap satu file HTML mandiri dan
jalan offline.

Ada dua mode: **solo** (satu perangkat) dan **mabar/VS** (maksimal 10 tim, satu kode
room, leaderboard live). Panel admin juga punya mode **tonton live** (spectator):
satu kamera per tim ditampilkan sekaligus, lengkap dengan skor dan status
online/offline. Di akhir setiap ronde server mengumumkan **pemenang resmi +
klasemen**, lalu room kembali ke lobby: host bisa memakai kode yang sama untuk
ronde berikutnya (**MAIN LAGI**) atau mematikan kodenya (**HAPUS ROOM**). Seluruh
project berjalan **tanpa database** — state room hanya di memori proses server.

- **Stack:** HTML + Canvas 2D dengan renderer 3D software buatan sendiri (vanilla JS,
  tanpa build step) + satu server WebSocket.
- **Runtime server:** Bun (satu proses: file statis + WebSocket) atau Node (`ws`).
- **Dependency npm:** 0 untuk runtime Bun. Node hanya butuh paket `ws`.

---

## Peta file

```
sev7en/
├── index.html                  # Landing: Main Sendiri / Gabung Room / Panel Admin
├── game.html                   # Game utama + mode mabar (VS)
├── star_pou_vs.html            # Harus identik dengan game.html (dijaga test)
├── star_pou_sky_climber.html   # Build solo tanpa blok VS
├── admin/index.html            # Panel admin: buat room, pantau tim & leaderboard, hasil/pemenang, main lagi, hapus room, tonton live
├── design/                     # Aset/eksperimen desain (disajikan di /design/)
├── tools/
│   ├── 3d-engine-spec.md       # Spesifikasi kerja renderer 3D (internal)
│   ├── capture3d.mjs           # Harness screenshot Edge headless untuk verifikasi visual
│   ├── sync-solo.mjs           # Bangun ulang build solo + salinan VS dari game.html
│   └── README.md               # Cara pakai harness screenshot
├── vs-server/
│   ├── server.bun.js           # Adapter Bun: static + WS (/ws, /vs-ws) + /health
│   ├── server.js               # Adapter Node: WS saja (fallback)
│   ├── room-manager.js         # Logika room/protokol (dipakai kedua adapter)
│   ├── config.js               # PORT & ADMIN_PASSWORD dari environment
│   └── server.bun.test.js      # Test integrasi Bun (21 test)
├── docs/                       # Dokumentasi rinci (lihat bagian akhir)
├── GAME_07_EnglishStarJump/    # Paket submission tugas akhir (dossier, screenshot, data, foto)
├── .nojekyll                   # Agar GitHub Pages menyajikan aset statis apa adanya
├── tests/                      # Unit test Node (node:test)
├── Dockerfile / docker-compose.yml
└── BUN.md / DOCKER.md
```

---

## Cara menjalankan

### Opsi A — Bun (disarankan, satu proses)

Mode solo juga tersaji di **GitHub Pages**: https://agungpajar.github.io/sev7en/ (tanpa server;
mode mabar tetap perlu server lokal/VPS).

Prasyarat: [Bun](https://bun.sh) 1.1+ (`bun --version`).

```bash
bun run start
```

Keluaran yang diharapkan:

```
sev7en-vs (Bun) on http://0.0.0.0:3001  static + WS /ws & /vs-ws  admin pass=sev***  maxTeams=10
```

Satu proses ini sudah menyajikan file game **dan** WebSocket. Tidak ada `npm install`.

| Perintah | Fungsi |
| --- | --- |
| `bun run start` | Produksi. Pakai ini saat bermain. |
| `bun run dev` | Watch mode; server restart saat file berubah. **Jangan saat bermain** — room hilang. |
| `bun run test:bun` | Test integrasi server (21 test). |
| `bun run start:node` | Jalankan adapter Node (WS saja). |

### Opsi B — Docker

```bash
docker compose up -d --build
```

Image kecil (runtime Bun + 11 file project, tanpa `node_modules`). Detail lengkap:
[DOCKER.md](DOCKER.md).

### Opsi C — Node (fallback, dua proses)

Node hanya menyediakan WebSocket, jadi file statis butuh server terpisah:

```bash
# terminal 1 — server realtime (WS di /ws)
cd vs-server
npm install
npm start

# terminal 2 — file statis (dari root project)
npx serve . -l 4173
```

Buka `http://localhost:4173/`. Client otomatis mencari WS ke `ws://localhost:3001/ws`
walau halaman disajikan dari port lain.

### Konfigurasi environment

| Variabel | Default | Keterangan |
| --- | --- | --- |
| `PORT` | `3001` | Port HTTP + WebSocket |
| `ADMIN_PASSWORD` | `sev7en-admin` | Password pembuatan room VS |
| `NODE_ENV` | – | `production` mematikan dev mode Bun |

```powershell
# PowerShell
$env:PORT=3001; $env:ADMIN_PASSWORD='rahasia'; bun run start
```

```bash
# bash
PORT=3001 ADMIN_PASSWORD=rahasia bun run start
```

> `vs-server/.env` **tidak** dimuat otomatis (tidak ada `dotenv`). Set lewat shell,
> PM2, atau `docker compose` (Compose membaca `.env` di root, lihat `.env.example`).

---

## Peta URL

| Halaman | URL | Keterangan |
| --- | --- | --- |
| Landing | `/` | Tiga pilihan: solo, gabung room, admin |
| Game + VS | `/game.html` | Mode solo dan mabar |
| Game versi solo | `/star_pou_sky_climber.html` | Tanpa blok VS |
| Panel admin | `/admin/` | Buat room, lihat tim, leaderboard, pemenang, main lagi, hapus room |
| Gabung via link | `/game.html?code=ABC123#join` | Dialog join terbuka, kode terisi |
| Gabung otomatis | `/game.html?code=ABC123&team=NAMA#join` | Kode + nama langsung join |
| Tonton live (spectator) | `/game.html?code=ABC123&spectate=1` | Butuh password admin; grid kamera semua tim |
| WebSocket | `/ws` (lokal), `/vs-ws` (nginx) | Protokol JSON |
| Health check | `/health` | `{"ok":true,"rooms":N}` |

Server hanya menyajikan **allowlist**: `index.html`, `game.html`,
`star_pou_vs.html`, `star_pou_sky_climber.html`, folder `admin/`, dan `design/`.
Source server, test, `.git`, dan path traversal → `404`.

---

## Alur permainan

```
        ┌──────────────┐        WebSocket (JSON)        ┌─────────────────────────┐
        │  admin/      │◄──────────────────────────────►│                         │
        │  (host)      │                                │   vs-server             │
        └──────────────┘                                │   RoomManager           │
        ┌──────────────┐                                │   rooms: Map<code,room> │
        │  game.html   │◄──────────────────────────────►│   (hanya di memori)     │
        │  (tim 1..10) │                                │                         │
        └──────────────┘                                └─────────────────────────┘
```

### 1. Alur solo

1. Buka `/` → klik **Main Sendiri** → `/game.html`.
2. Isi nama tim, lalu pilih **durasi** (2/3/5 menit atau tanpa batas). Materi
   otomatis **Talking about My Living Room** — satu-satunya tema (50 soal).
3. Klik **MULAI NAIK TANGGA**. Kamera 3D menampilkan pulau bumi; bintang mulai dari
   tanah dan dua awan jawaban muncul di atasnya.
4. Pilih dengan panah kiri/kanan (atau `A`/`D`, atau klik/tap awan).
5. Jawaban **benar**: naik satu tangga, `+100` poin, ditambah bonus streak `+20`
   untuk tiap jawaban benar beruntun setelahnya (maksimal `+100`).
6. Jawaban **salah**: awan hancur, streak kembali `0`, poin dipotong **50%**
   (minimum 100; skor 0 dan tepat 100 tidak terpotong) dengan teks melayang
   `-N POIN`, bintang jatuh turun **1 tangga (100 m)** ke pijakan aman sebelumnya
   (di tanah tetap di START), lalu soal baru muncul.
7. Ketinggian = `tangga × 100 m`. Zona berubah di tangga 4 (awan), 8 (senja),
   12 (luar angkasa); langit 3D bertransisi mengikuti ketinggian kamera, termasuk
   bintang, bulan, dan planet bercincin di zona paling atas.
8. Timer habis → modal hasil: total poin, ketinggian, jumlah tangga.

Mode solo tidak menyentuh WebSocket sama sekali.

### 2. Alur mabar (VS)

1. **Host** buka `/admin/`, isi password admin, pilih durasi (3/5/10 menit atau
   tanpa batas), klik **Buat Room**. Materi otomatis **Talking about My Living
   Room** (satu-satunya opsi). Bisa juga dari `/game.html` (kartu VS).
2. Server membuat kode **6 karakter** (tanpa `I`, `O`, `0`, `1`), status room
   `lobby`, kapasitas **10 tim**.
3. Host membagikan kode atau link. Link dibuat dari `location.origin`, jadi host
   sebaiknya membuka game lewat IP/domain yang bisa diakses tim (bukan `localhost`).
4. **Tim** membuka link → dialog join → isi nama (maks 24 karakter, harus unik di
   room itu) → server membalas `joined` dan menyiarkan `room_update` ke host +
   semua tim, sehingga semua saling melihat.
5. Selama `lobby`, tim baru masih boleh join. Setelah host menekan
   **MULAI MABAR**, join ditolak (`Room sudah mulai`) sampai pertandingan berakhir.
6. **Host** klik **MULAI MABAR** → server set status `playing`, menaikkan `round`,
   mereset skor/telemetri semua tim, lalu menyiarkan
   `game_start{materi, duration, serverTime, remaining, remainingMs, round}` ke
   **semua** client sekaligus.
7. Semua client memakai materi + durasi dari host (bukan pilihan lokal; materi
   satu tema Living Room), tetapi **pemilihan soal dilakukan per tim** dengan
   bobot anti-ulang, jadi urutan dan riwayat soal tiap tim berbeda.
8. **Host** bisa menekan **🔴 Tonton Live** di panel admin setelah room dibuat.
   Panel memasang overlay iframe (tombol **Reload** / **Buka Tab Baru** /
   **Tutup**) berisi `/game.html?code=<KODE>&spectate=1`; halaman itu menampilkan
   satu kamera 3D per tim (grid otomatis, tab tim, mode fokus, zoom 70%–240% per
   pemain) tanpa ikut bermain. Password admin diambil dari `sessionStorage`
   (`sev7en-admin-pass`).
9. Selama bermain, tiap client mengirim `score_update{score, floor, streak}`
   maksimal tiap **400 ms**, sekaligus `player_state` (telemetri kamera) sekitar
   **8×/detik** yang hanya diteruskan server ke observer admin. Server menyimpan
   nilai terakhir lalu menyiarkan `leaderboard` terurut **ketinggian lalu skor** ke
   host + semua tim; tampilan barisnya ketinggian dulu (mis. `500 m · 520 pts`).
10. **Akhir ronde** ditentukan server: otomatis pada `duration × 1000 + 1200 ms`
    (grace 1200 ms untuk menerima `finish` skor akhir), atau saat host menekan
    **AKHIRI & UMUMKAN PEMENANG** (untuk durasi Tanpa Batas, hanya lewat tombol
    ini). Server menghitung pemenang dari keadaan terakhir (**ketinggian → skor →
    nama**), menyiarkan `game_end{reason, endedAt, round, winner, tied, winners[],
    teams[]}`, lalu **mengembalikan room ke `lobby`**. Pemain melihat pemenang +
    klasemen dan menekan **KEMBALI KE LOBI**; spectator admin melihat kartu GAME
    OVER.
11. **Host** menekan **🔁 MAIN LAGI** untuk ronde berikutnya di lobby yang sama:
    `round` bertambah dan skor/floor/streak direset saat `start_game` berikutnya.
    Tim baru masih bisa join di antara ronde. Room hanya hilang lewat **HAPUS
    ROOM**, TTL **2 jam**, atau restart server.

> Tombol **AKHIRI & UMUMKAN PEMENANG** hanya aktif saat status `playing`.
> **HAPUS ROOM** mengirim `delete_room`: semua tim/observer menerima
> `room_deleted`, kode tidak bisa dipakai lagi. Untuk ronde berikutnya, gunakan
> **MAIN LAGI**, bukan membuat room baru.

### 3. Alur koneksi WebSocket & reconnect

Client mencoba endpoint berurutan sampai ada yang tersambung:

1. `ws(s)://host:port/ws` — halaman & server satu origin (termasuk akses LAN)
2. `ws://localhost:3001/ws` — halaman dibuka via `file://` / static server terpisah
3. `ws(s)://host:3001/ws` lalu `ws(s)://host/vs-ws` — static di port lain / produksi

| Kejadian | Perilaku |
| --- | --- |
| Koneksi putus (Wi-Fi/server restart) | Client reconnect tiap 2 detik selama masih punya kode room |
| Tim reconnect | Kirim `rejoin{code, teamId}` → server ikat ulang; entry tim **tidak** dihapus saat disconnect |
| Game sudah jalan saat rejoin | Server mengirim ulang `game_start` agar tim langsung ikut bermain |
| Host reconnect | Kirim `rejoin_host{code, adminPassword}` → kontrol host pulih, room tidak dibuat ulang |
| Host disconnect | Room tetap hidup (tanpa host) sampai TTL |
| Server mati total | Room hilang; host harus buat room baru |

### 4. Siklus status room

```
create_room ──► lobby ──start_game (round+1, reset skor)──► playing
                  ▲                                            │
                  │                                            ├─ score_update / player_state
                  │                                            ├─ finish (saat grace)
                  │                                            ├─ end_game (host) ─┐
                  │                                            └─ timer server    ─┤
                  │                                                                 ▼
                  └──────────── game_end (pemenang) + room_update ◄──── _finishMatch
                  │
                  ├── join_room (≤10, hanya saat lobby)
                  ├── delete_room (host) ──► room_deleted, kode mati
                  └── TTL 2 jam / restart server ──► dihapus
```

---

## Protokol singkat

Semua pesan JSON, satu field `type`.

| Client → server | Fungsi |
| --- | --- |
| `create_room` | `{adminPassword, materi, duration}` → `room_created{code, room}` |
| `join_room` | `{code, teamName}` → `joined{code, teamId, room}` |
| `rejoin` | `{code, teamId}` → `rejoined{room, round, lastResult}` (+ `game_start` bila sedang main) |
| `rejoin_host` | `{code, adminPassword}` → `rejoined_host{room, round, lastResult}` |
| `start_game` | Host saja, hanya saat room **bukan** `playing` → ronde baru: `round` +1, reset skor, broadcast `game_start{…, round}` |
| `score_update` | `{score, floor, streak}` → broadcast `leaderboard` |
| `finish` | Skor akhir tim saat timer lokal habis (hanya saat `playing`) → broadcast `leaderboard` |
| `end_game` | Host saja, hanya saat `playing` → hitung pemenang, broadcast `game_end` |
| `delete_room` | Host saja → hapus room, broadcast `room_deleted` |
| `spectate` | `{code, adminPassword}` → `spectate_ok{code, room, startedAt, duration, remaining, remainingMs, round, lastResult, observers}` + snapshot telemetri tiap tim |
| `spectate_leave` | Lepas observer dari room |
| `player_state` | Tim → `{s}`; server menyimpan snapshot lalu meneruskannya ke observer room itu saja |

| Server → client | Fungsi |
| --- | --- |
| `room_created` / `joined` / `rejoined` / `rejoined_host` | Konfirmasi + snapshot room (`rejoined`/`rejoined_host` + `round`/`lastResult`) |
| `room_update` | Daftar tim / status room berubah (join, disconnect, mulai, setelah `game_end`) |
| `game_start` | Ronde baru: `materi`, `duration`, `serverTime`, `remaining`/`remainingMs` (sisa waktu dari server; `null` = Tanpa Batas), `round` |
| `leaderboard` | Tim terurut **ketinggian lalu skor** (tampilan: `m` dulu, baru `pts`) |
| `game_end` | Hasil resmi (`MatchResult`): `reason` (`time`/`host`), `endedAt`, `round`, `winner`, `tied`, `winners[]`, `teams[]` ber-`rank` |
| `spectate_ok` | Konfirmasi observer + snapshot room & telemetri terakhir (+ `remaining`, `round`, `lastResult`) |
| `player_state` | Telemetri tim (`{teamId, s, t}`), relay hanya ke observer |
| `team_offline` | `{teamId}` — tim putus, pane spectator menandai offline |
| `room_deleted` | `{code, message}` — room dihapus host; kode tidak bisa dipakai lagi |
| `error` | `{message}` — mis. `Password admin salah`, `Room penuh (10 tim)`, `Tidak ada pertandingan yang berjalan` |

`remaining`/`remainingMs` adalah jam pertandingan dari server; client mengubahnya
menjadi deadline lokal sehingga timer pemain, leaderboard, dan admin spectator
menunjuk detik yang sama (tidak terpengaruh beda jam perangkat/latensi). Server
mengakhiri pertandingan otomatis pada `duration × 1000 + 1200 ms` (grace 1200 ms
untuk menerima `finish`), lalu mengembalikan room ke `lobby`; `end_game` dari host
memakai jalur yang sama.

Detail model data & pesan: [docs/08-arsitektur-dan-protokol.md](docs/08-arsitektur-dan-protokol.md).

---

## Testing

### Unit test (Node `node:test`)

Butuh **Node.js 22+** (global `WebSocket`). Jalankan semua dari root project:

```bash
npm test        # 5 file test game/renderer/struktur/landing (398 test), --test-isolation=none
npm run test:vs-server   # suite server WebSocket Node (84 test: 83 lulus, 1 gagal pre-existing)
```

Total Node: **482 test** — **481 lulus**, **1 gagal pre-existing** di
`tests/vs-server.test.js` (`supports rejoining a team after a disconnect`, yang
mengakses `serverTeam.ws._teamId` internal; sengaja tidak diubah). Suite klien
`tests/game-vs-client.test.js` sendiri berisi **111 test** (semua lulus).

Atau per file:

```bash
node --test --test-isolation=none tests/game-core.test.js
node --test --test-isolation=none tests/game-3d.test.js
node --test --test-isolation=none tests/game-vs-client.test.js
node --test --test-isolation=none tests/site-structure.test.js
node --test --test-isolation=none tests/landing.test.js
node --test --test-isolation=none tests/vs-server.test.js
```

> Flag `--test-isolation=none` wajib di lingkungan yang membatasi spawn proses;
> tanpa flag itu `node --test` bisa gagal karena sandbox, bukan karena test.

Test HTML menjalankan script asli dari `game.html` di sandbox DOM/canvas
(`tests/helpers/game-page.js`), jadi perubahan renderer ikut teruji tanpa GPU.
Test server menjalankan `vs-server` sungguhan di port acak. Cakupan tiap file ada di
[tests/README.md](tests/README.md).

### Test integrasi server (Bun)

```bash
bun test vs-server/server.bun.test.js     # 21 test: static, health, WS flow, rejoin
```

Mencakup: allowlist statis, `/health`, alur room lewat `/ws` dan `/vs-ws`,
multi-tim saling melihat, create → join → start → score → finish, `rejoin`,
`rejoin_host`, resume saat game berjalan, dan resolusi URL WS di client.

### Verifikasi visual 3D (screenshot)

Renderer software tidak cukup diuji unit test — pakai harness Edge headless:

```bash
# terminal 1 — server statis di root project
python -m http.server 4173

# terminal 2 — ambil screenshot beberapa skenario
node tools/capture3d.mjs \
  --url=http://127.0.0.1:4173/game.html \
  --out=.shots \
  --scenario=all
```

Skenario: `menu`, `solo-start`, `play`, `wrong`, `wrong-fall`, `mid`, `space`,
`climb-history`, `mobile-portrait`, `mobile-landscape`, `fps`. Hasil PNG masuk ke
`.shots/<timestamp>/` beserta `summary.json`. Skenario `fps` mengukur frame rate
renderer — pada mesin uji Edge headless tanpa GPU di 1280×800 hasilnya ±55–61 fps
(angka indikatif). Harness menggagalkan proses bila ada exception/page error;
`console.error` baru ikut menggagalkan dengan `--strict`. Panduan lengkap:
[10 · Renderer 3D](docs/10-renderer-3d.md#13-verifikasi-visual-dengan-screenshot)
dan [tools/README.md](tools/README.md).

> `game.html` adalah sumber kebenaran (`star_pou_vs.html` wajib identik, dan
> `star_pou_sky_climber.html` adalah build tanpa blok `@vs-only`). Setelah mengubah
> `game.html`, bangun ulang keduanya dengan `npm run sync:solo`
> (atau `node tools/sync-solo.mjs`); `--check` hanya memeriksa tanpa menulis.
> Ada test struktur yang memeriksa hasil build.

---

## Troubleshooting

| Gejala | Penyebab umum | Solusi |
| --- | --- | --- |
| `Tidak bisa konek ke server WS` | Server belum jalan / port beda | `bun run start`, cek `/health` |
| Tim saling tidak terlihat | Beda origin/server atau kode salah | Pastikan semua buka URL yang sama |
| HP tidak bisa join | Link dibagikan berisi `localhost` | Host buka game lewat IP LAN, mis. `http://192.168.100.17:3001/game.html` |
| Panel admin "Terputus" | Server tidak jalan / diblokir | Cek console browser (F12), pastikan port terbuka |
| Join ditolak `Room sudah mulai` | Game sudah dimulai | Tunggu ronde selesai (room kembali `lobby`) atau minta host memakai **MAIN LAGI** |
| Kode tidak bisa dipakai (`Room tidak ditemukan`) | Host menekan **HAPUS ROOM**, TTL 2 jam, atau server restart | Buat room baru; kode lama memang mati permanen |
| Pemenang belum muncul / layar masih **WAKTU HABIS** | `game_end` belum diterima, atau durasi Tanpa Batas | Tunggu ±1–2 detik; untuk Tanpa Batas tekan **AKHIRI & UMUMKAN PEMENANG** |
| Room hilang sendiri | Restart server / `bun run dev` / TTL 2 jam | Pakai `bun run start`, buat room baru |
| Port 3001 dipakai | Proses lama masih jalan | Hentikan proses itu atau ganti `PORT` |
| Pane **Tonton Live** kosong / “menunggu” | Tim belum mulai atau telemetri belum masuk | Tekan **MULAI MABAR**, tunggu tim menjawab soal pertama |
| Pane spectator **offline** | Socket tim putus atau telemetri berhenti >4 detik | Cek Wi-Fi perangkat tim; data terakhir tetap tampil sampai tim rejoin |
| **Tonton Live** terus minta password | `sessionStorage` hilang (tab baru/browser ditutup) atau password beda | Buka lewat tombol **Tonton Live**; isi password yang sama dengan saat buat room |
| Spectator patah-patah / fps rendah | Telemetri 8 Hz + renderer software untuk banyak kamera | Normal (±30 fps); kecilkan jendela, pakai mode fokus, tutup tab lain |
| Layar game hitam / gambar aneh | Exception di renderer 3D | Buka DevTools (F12), lihat console; panduan [renderer §14](docs/10-renderer-3d.md#14-troubleshooting-renderer) |
| Render tersendat / fps turun | Renderer software berjalan di CPU; jendela/zoom terlalu besar | Perkecil jendela, tutup tab berat; DPR otomatis dibatasi 2 |

Daftar lengkap: [docs/09-troubleshooting-faq.md](docs/09-troubleshooting-faq.md),
[BUN.md](BUN.md), [DOCKER.md](DOCKER.md).

---

## Batasan yang perlu diketahui

- **Tanpa database**: room, tim, skor, dan hasil ronde terakhir hanya di memori.
  Restart = reset.
- **Renderer software**: dunia 3D dihitung di CPU lalu digambar ke Canvas 2D —
  tanpa WebGL, tekstur, atau bayangan real-time. DPR dibatasi maksimal 2, dan
  kualitas/fps mengikuti kemampuan perangkat. Tampilan 3D tidak mengubah gameplay,
  skor, soal, HUD, maupun protokol VS.
- **Skor dari client** (client-authoritative, diklem ≥ 0). Pemenang dihitung server
  dari `floor` dan skor ini (ketinggian lebih dulu, baru poin), jadi cocok untuk
  kelas / kelompok tertutup, bukan kompetisi publik berhadiah.
- **Pemenang dari ketinggian**: tim dengan poin lebih besar bisa kalah bila
  ketinggiannya lebih rendah. Seri hanya bila `floor` dan skor sama.
- **Satu lobby, banyak ronde**: setelah `game_end` room kembali ke `lobby`; host
  memakai **MAIN LAGI** untuk ronde berikutnya (skor direset, `round` bertambah).
  Tidak ada riwayat skor antar-ronde — `lastResult` hanya menyimpan ronde terakhir.
- **HAPUS ROOM permanen**: kode room tidak bisa dipakai lagi setelah host menghapus
  room; semua tim/observer menerima `room_deleted`.
- **Spectator live** merender beberapa kamera 3D sekaligus di browser admin,
  dibatasi ±30 fps; telemetri 8 Hz diinterpolasi. Bukan rekaman: tutup tab admin
  = tidak ada playback dan riwayat gerakan hilang.
- **Maksimal 10 tim per room**, join hanya saat `lobby` (termasuk di antara ronde).
- **Soal hardcoded** di HTML, belum ada CRUD di panel admin →
  [docs/05-menambah-soal.md](docs/05-menambah-soal.md).
- Panel admin bukan sistem login: halaman publik, tetapi `create_room` butuh
  password.
- Jangan scale vertikal >1 replika tanpa sticky session: room tidak dibagi antar
  proses.

---

## Dokumentasi lanjutan

| Dokumen | Isi |
| --- | --- |
| [docs/01 · Mulai Cepat](docs/01-mulai-cepat.md) | Prasyarat, dua terminal (Node), peta URL |
| [docs/02 · Cara Main Solo](docs/02-cara-main-solo.md) | Kontrol, HUD, akhir permainan |
| [docs/03 · Panel Admin](docs/03-panel-admin.md) | Password, buat room, mulai mabar, hasil/pemenang, main lagi, hapus room, tonton live |
| [docs/04 · Mabar Multiplayer](docs/04-mabar-multiplayer.md) | Alur tim, aturan, akhir permainan & pemenang, ronde berulang, hapus room, reconnect |
| [docs/05 · Menambah Soal](docs/05-menambah-soal.md) | Struktur bank soal |
| [docs/06 · Mekanik & Skor](docs/06-mekanik-dan-skor.md) | Rumus poin, streak, zona |
| [docs/07 · Deploy VPS](docs/07-deploy-vps.md) | PM2, Nginx, WSS |
| [docs/08 · Arsitektur & Protokol](docs/08-arsitektur-dan-protokol.md) | Model data, pesan WS, rendering klien |
| [docs/09 · Troubleshooting & FAQ](docs/09-troubleshooting-faq.md) | Error & solusi |
| [docs/10 · Renderer 3D](docs/10-renderer-3d.md) | Kamera, proyeksi, zona, geometri, performa, screenshot |
| [BUN.md](BUN.md) | Menjalankan dengan Bun, pm2, nginx |
| [DOCKER.md](DOCKER.md) | Build image, compose, LAN, healthcheck |
