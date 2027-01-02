<p align="center">
  <img src="sambasku-v2.svg" alt="SambasKu" width="160" />
</p>

# SambasKu • Bejanjang Lok!

Engine game: **Godot 4.8** di [`dev/godot/`](dev/godot/). Three.js di `dev/game/` adalah prototipe. Status: **deprecated**.

Sesi online memakai **relay Rust** di repo terpisah [`sambasku/relay`](https://github.com/sambasku/relay). API hanya mengeluarkan tiket. Relay yang meneruskan posisi dan chat pemain.

Koleksi 273 model GLB dan tiga berkas Blender untuk dunia isometrik Sambas. [Katalog JSON](catalog.json) mencatat ukuran, jumlah mesh, animasi, dan SHA-256 setiap GLB.

| Folder | Isi |
| --- | --- |
| [Godot](dev/godot) | Proyek game. Sumber kebenaran gameplay |
| [Model game](assets/runtime) | Peta, Masjid Jami', avatar di pemain/, dan sampan Bidar |
| [Blender](assets/blender) | Peta, masjid, dan rumah kampung |
| [Eksterior](assets/eksterior) | Keraton, masjid, kampung, vegetasi, sungai, dan bangku senja |
| [Interior](assets/interior) | Rumah, ruang Keraton, masjid empat pintu, dan komponen terpisah |
| [Karakter](assets/karakter) | NPC dan variasi busana statis |
| [Kendaraan](assets/kendaraan) | Sepeda, sampan, perahu, speedboat, kapal motor, pikap, truk, motor roda tiga, gerobak, dan komponennya |
| [Hewan](assets/hewan) | 16 hewan beranimasi: ternak, peliharaan, satwa liar, dan hewan buas |
| [Mancing](assets/mancing) | Ikan, kael, perlengkapan, ikon inventori, dan usulan data |
| [Prototipe web](dev/README.md) | Three.js. Jangan dikembangkan |

Buka berkas `.blend` di Blender 4.3, atau impor `.glb` lewat File, Import, glTF 2.0. Untuk Godot, impor GLB ke proyek `dev/godot`. Lihat [catatan model](assets/README.md) sebelum mengganti aset game.

## Untuk agen AI

Baca ini sebelum mengubah game atau aset.

1. Engine produksi adalah Godot 4.8, renderer mobile, proyek di `dev/godot/`. Scene pembuka: `boot.tscn`. Gameplay: `main.gd` merakit `player.gd`, `camera.gd`, `city_map.gd`, `terrain.gd`, `townsfolk.gd`, `audio.gd`, `hud.gd`, `online.gd`, dan `portal.gd`. Geratak Sabo: `lingkungan.gd`. Animasi tokoh ada di `hero.gd`. Pengaturan: `settings.gd`, `options.gd`, `help_form.gd`, `report.gd`.
2. Three.js (`dev/game/`, `dev/server/`, `dev/game/dist/`) adalah prototipe lama. Jangan menambah fitur, memperbaiki bug gameplay, atau menganggap kode itu sumber kebenaran.
3. Kalau perilaku Godot belum lengkap, bandingkan dengan prototipe hanya sebagai acuan, lalu tulis di Godot.
4. Aset produksi ada di `assets/` dan `catalog.json`. Jangan menduplikasi GLB ke `dev/game/` untuk fitur baru.
5. Aplikasi SambasKu membuka Godot lewat `BejanjangLokActivity`. Paket peta diunduh, lalu dimuat `boot.gd` dari `--pack=`. Tiket online dari API. Posisi dan chat pemain lewat relay Rust (`sambasku/relay`), bukan lewat API, Turso, atau `dev/server/`.
6. Repo ini hanya branch `main`. Jangan menambah engine ketiga.

Aturan lengkap: [AGENTS.md](AGENTS.md).

## Jalankan Godot

Butuh Godot 4.8. Dari root repo ini:

```bash
godot --path dev/godot
```

Bake peta (mesh per petak) sebelum main di editor, kalau folder `dev/godot/baked/` masih kosong:

```bash
godot --headless --path dev/godot --script tools/bake.gd
```

Tanpa argumen, game jalan offline. Untuk uji online, kirim argumen setelah `--`:

```bash
godot --path dev/godot -- --api=https://sambasku-staging.iamutaki.com --relay=wss://relay-sambasku.iamutaki.com --ticket=TICKET
```

Paket opsional: `--id=sambas --pack=/path/ke/maps-sambas.pck`. `--city=` masih dibaca selama migrasi.

## Relay online (Rust)

Pemain saling melihat lewat layanan **SambasKu Relay**. Kode ada di repo [`sambasku/relay`](https://github.com/sambasku/relay), bahasa **Rust**, jalan di VPS dengan Docker. Di monorepo SambasKu foldernya `relay/`.

Alur singkat:

1. Game minta tiket ke API: `POST /api/v1/bejanjang-lok/ticket`.
2. API mengembalikan `ticket` dan `relay_url` (staging: `wss://relay-sambasku.iamutaki.com`).
3. Godot `online.gd` membuka WebSocket ke `{relay_url}/ws`.
4. Relay memverifikasi tiket, lalu meneruskan pose dan chat. Posisi tidak disimpan di database.

Tanpa `--relay=` dan `--ticket=`, game tetap jalan offline. Server Node di `dev/server/` milik prototipe Three.js. Jangan dipakai untuk sesi online.

Detail kunci, tes, dan rilis image: [sambasku/relay](https://github.com/sambasku/relay). Kontrak tiket: docs API Bejanjang Lok di monorepo.

## Prototipe Three.js (deprecated)

Folder `dev/game/` dan `dev/server/` disimpan sebagai arsip prototipe web. Jangan dipakai untuk kerja baru. Catatan lama ada di [dev/README.md](dev/README.md).

## Konvensi paket peta

`sambas` adalah **id paket**, bukan label administratif. Satu id = satu PCK yang diunduh aplikasi. Geratak Sabo bukan paket sendiri: itu peta ekstra di dalam id `sambas`.

Path tidak memakai kata `kota` atau `kecamatan`. Folder id wajib, supaya dua PCK tidak saling menimpa di `res://` (iOS tidak mematikan mesin).

Layout:

```text
maps/sambas/map.json
maps/sambas/map.scn
maps/sambas/map-geratak-sabo.scn
baked/
```

| File | Wajib | Arti |
| --- | --- | --- |
| `map.json` | ya | Metadata paket. Field `format` harus sama dengan `FORMAT` di `boot.gd`. |
| `map.scn` | ya | Peta spawn. |
| `map-<slug>.scn` | tidak | Peta ekstra. Slug: huruf kecil, angka, tanda hubung. |

Dilarang: `geratak-sabo.scn` tanpa awalan `map-`; `map-sambas.scn` sebagai peta spawn; `map-istana.scn` untuk Geratak Sabo (`istana` = sayap Keraton di peta spawn); `maps/map-<nama>.scn` tanpa folder id.

Kode dan shader ikut aplikasi (`bejanjang_boot.pck`). Paket unduhan hanya peta, `map.json`, dan `baked/`.

Parameter tidak memakai kata `city`. Id paket dikirim sebagai `--id=`. Jangan `--map=`: `map` sudah nama file peta.

| Tempat | Nama |
| --- | --- |
| Godot CLI | `--id=sambas` |
| Packer | `pack_release.py --id sambas` |
| Workflow | input `id` |
| Pointer | `active.json` key `maps` |
| Jembatan aplikasi | channel `id` |

`--pack=`, `--api=`, `--relay=`, `--ticket=` tetap.

Migrasi: boot masih membaca `--city=`, folder `kota/<id>/`, dan `kota.json`. Pointer live `metadata/active.json` tetap schema 3 sampai rilis paket baru. Jangan terbitkan `maps-sambas.pck` sebelum aplikasi yang paham format 3 ada di lapangan.

## Release untuk aplikasi

Aplikasi SambasKu mengunduh satu paket per id (`maps-<id>.pck`) dari GitHub Release, bukan dari clone git. Paket lama `kota-<id>.pck` masih bisa dibuka selama migrasi.
Repo ini hanya branch `main`. Tag `vN` bukan branch.

Rilis resmi: tab **Actions**, **Release asset-3d pack**, **Run workflow** (pilih `main` dan id paketnya).
Versi naik otomatis. Setiap run membuat rilis baru, jadi jalankan hanya kalau isi paket berubah. Id lain di `active.json` tidak ikut berubah.

Paket lokal (tanpa Release). Butuh Godot 4.8 di `PATH`, atau isi env `GODOT`:

```bash
python3 scripts/pack_release.py --id sambas
```

Output: `out/maps-sambas.pck` dan `out/active.json`.

Pointer klien: `metadata/active.json` di `main`. Action yang menulis dan push pointer itu setelah Release sukses.

### Menambah id paket

Id default (tempat pemain mendarat) adalah `sambas`. Untuk id baru, misalnya `singkawang`:

1. Buat `dev/godot/maps/singkawang/map.json` dan `map.scn`. Id hanya huruf kecil dan angka.
2. Tambah preset ekspor untuk id itu, dan kecualikan folder id lain di semua preset paket.
3. Tambah id di pilihan workflow `.github/workflows/release-pack.yml`.
4. Tambah id di `CITIES` relay.

Peta ekstra: tambah `map-<slug>.scn` di folder id yang sama. Jangan buat paket unduhan terpisah untuk area di dalam id itu.

Belum per id: `tools/bake.gd` serta aturan pijakan di `terrain.gd` (masjid, taman, dermaga, percabangan sungai) masih khusus Sambas.

Tes pindah paket tanpa mematikan mesin (yang terjadi di iOS), setelah bake:

```bash
godot --headless --path dev/godot --script tools/test_kota.gd
```

Tes portal Geratak Sabo:

```bash
godot --headless --path dev/godot --script tools/test_sabo.gd
```

Tes panel pengaturan (tab, kualitas render, volume musik):

```bash
godot --headless --path dev/godot --script tools/test_settings.gd
```

Tes script:

```bash
python3 -m unittest discover -s scripts/tests -v
```
