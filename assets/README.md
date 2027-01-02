<p align="center">
  <img src="../sambasku-v2.svg" alt="SambasKu" width="160" />
</p>

# Jelajah Sambas • Koleksi model

Buka file `.blend` langsung di Blender 4.3 atau lebih baru. Untuk satu objek, gunakan File, Import, glTF 2.0 dan pilih `.glb`. Model GLB dipakai proyek Godot di `../dev/godot/`. Three.js sudah deprecated.

- blender/ - tiga adegan hasil impor GLB dasar ke Blender, lengkap dengan posisi aslinya. Tidak mencakup perubahan saat game dijalankan.
- runtime/ - map.glb, jami.glb, bidar.glb. Avatar pemain di runtime/pemain/: male.glb dan female.glb. Pertahankan nama simpul, skala dan titik asal jika mengganti model. Pengunjung statis disaring oleh game.
- eksterior/ - satu contoh per jenis objek dari peta, dengan titik asal di tengah bawah. Beberapa objek seperti pagar dan lentera menyatu dalam satu mesh. Untuk semua variasi dan posisi gunakan map.blend.
- interior/rumah/ - rumah kampung low poly.
- interior/keraton/ - ruang keraton hasil ekspor dari kode.
- interior/jami/ - masjid empat pintu hasil ekspor dari game. Folder komponen memuat potongan dari model dasar sebelum perluasan, termasuk mimbar, saf, tangga dan kandil.
- karakter/ - model pemain versi awal, tujuh NPC dan 80 kombinasi lengkap dari lima warna baju, empat pilihan kopiah dan empat pilihan songket. Busana disertakan pada tubuh pemain. Gerak anggota badan dikendalikan kode, tanpa rig tulang atau klip animasi.
- kendaraan/ - sepeda, sampan dan perahu motor, ditambah speedboat, perahu kayu, perahu nelayan, kapal motor, motor roda tiga, pikap, truk kecil dan gerobak dorong. Folder komponen memuat lambung, rangka, roda, mesin dan muatan untuk dirakit.
- hewan/ - 16 hewan dengan animasi rangka. Belum dipakai game.
- kartu-aset.json - data tambahan untuk aset modular. Lihat bagian Aset modular.
- mancing/ - delapan ikan, tiga kael, tiga alat, ikon PNG 256 x 256 dan mancing.json berisi usulan kelangkaan, peluang, berat dan harga. Belum dipakai game.

Model terpisah adalah salinan statis untuk penggunaan ulang. Perubahan di sini tidak otomatis mengubah game. Efek air, label, interaksi, pencahayaan, bayangan dan tabrakan ditangani kode. Orientasi model hasil ekspor kode mengikuti sumbu lokal objek.

## Mancing

Satu mesh dan satu material per model, warna di vertex dengan nilai yang sama seperti material map.glb. Satuan meter, +z depan, +y atas. Ikan dibuat lebih besar dari aslinya supaya terbaca di kamera isometrik.

| Model | Titik asal | Animasi | Simpul penanda |
| --- | --- | --- | --- |
| ikan/ | tengah badan | Renang 1 dtk, Gelepar 0,5 dtk | Mulut |
| kael/kael-tajor | genggaman | Diam 2 dtk, Lentur 1 dtk | UjungTali, Tancap |
| kael/kael-uboran-joran | genggaman | Diam 2 dtk, Lentur 1 dtk, engkol ikut berputar | UjungTali, PeganganEngkol |
| kael/kael-uboran-tangan | tengah gelondong | Gulung 1 dtk | UjungTali |
| alat/pelampung | garis air | - | TaliAtas, TaliBawah |
| alat/kail-umpan | lubang tali | - | Tali, Kait |
| alat/ember | dasar | - | Isi |

Setel loop_mode animasi ke linear. Tali pancing digambar kode dari UjungTali ke TaliAtas. UjungTali ikut bergerak saat joran melentur.

## Aset modular

Hewan, tanaman, kendaraan dan potongan dermaga dibuat untuk dipakai di peta mana pun. Satuan meter, +z depan, +y atas, tanpa tekstur, warna sama dengan material map.glb. Data tiap aset ada di kartu-aset.json.

| Kunci | Arti |
| --- | --- |
| tempat | Tempat yang cocok: darat, pohon, udara, tepi_air, sungai, danau, parit, muara, laut |
| asal | Letak titik asal model |
| garis_air | Hewan air: turunkan model sebanyak ini supaya pas di permukaan |
| tabrak | Kotak tabrakan x0, y0, z0, x1, y1, z1. Tanpa kunci ini berarti bisa dilewati |
| sambung | Titik sambung. Dua potongan cocok kalau jenisnya sama. arah dalam derajat, 0 = +z, 90 = +x |
| penanda | Titik untuk kode, misalnya Kemudi, Pengemudi dan TitikMancing |
| animasi | Nama klip dan panjangnya dalam detik |
| dilindungi | Satwa dilindungi. Sebaiknya hanya untuk dilihat |

- Kendaraan punya dua berkas dengan bentuk sama. `nama.glb` untuk yang bergerak: warna di vertex, roda, setang, mesin dan baling-baling menjadi simpul sendiri. `nama-diam.glb` untuk digabung ke peta: satu material per warna.
- Potongan dermaga berukuran 2 x 2 m dan menyambung di tiap sisi, diputar kelipatan 90 derajat. dermaga-kampung dan dermaga-t adalah contoh rakitan.
- Padi juga petak 2 x 2 m. Gabungkan petaknya menjadi satu mesh. Jangan menamai simpulnya Tanaman, karena lingkungan.gd menambah rumput di sekitar simpul pendek dengan nama itu. Pakai nama lain, misalnya Sawah.
- Simpul bernama Perahu dinaikkan lingkungan.gd menurut dalamnya lunas.
- Setel loop_mode ke linear untuk animasi yang berulang, misalnya Jalan, Diam dan Renang.
