# MT-VPN

Klien VPN dan proxy Android dari **MakhlukTunnel**, menggunakan core
**mt-box berbasis Rust**. Kelola profil, pilih transport dan routing, gunakan
VPN atau proxy lokal, serta pantau trafik dalam satu aplikasi.

MT-VPN tidak menyediakan akun, kredensial, atau server. Gunakan endpoint dan
layanan yang Anda miliki atau berhak gunakan.

## Unduh dan mulai

Unduh APK dari [GitHub Releases](https://github.com/MakhlukTunnel/mtvpn/releases).
Pilih arsitektur APK yang cocok dengan perangkat, misalnya ARM64
(`arm64-v8a`) atau ARM32 (`armeabi-v7a`), sesuai varian yang tersedia pada rilis.
Minimum **Android 7.0/API 24**. Dukungan fitur tetap bergantung pada versi
Android, ROM, izin, jaringan, dan server.

1. Pasang APK dan buat profil manual, impor URI/file, atau pindai QR.
2. Periksa server, kredensial, keamanan, dan transport.
3. Pilih mode **VPN**, **Proxy**, atau **VPN + Proxy**, lalu pilih profil.
4. Mulai koneksi dan berikan izin VPN Android bila diminta.
5. Buka **Log** atau uji profil bila koneksi gagal.

Auto ModPes dan monitor RAM/CPU bersifat opsional. Aplikasi tidak meminta
Root/Shizuku/helper ADB untuk koneksi VPN biasa.

## Protokol dan transport

| Protokol | Transport yang tersedia |
| --- | --- |
| SSH | RAW/TCP, HTTP Custom, WebSocket, SlowDNS/DNSTT |
| VLESS | RAW/TCP, WebSocket, HTTPUpgrade, gRPC, XHTTP, mKCP, SlowDNS/DNSTT |
| VMess | RAW/TCP, WebSocket, HTTPUpgrade, gRPC, XHTTP, mKCP, SlowDNS/DNSTT |
| Trojan | RAW/TCP, WebSocket, HTTPUpgrade, gRPC, XHTTP, mKCP, SlowDNS/DNSTT |
| SOCKS5 | RAW/TCP, WebSocket, HTTPUpgrade, gRPC, XHTTP, mKCP, SlowDNS/DNSTT |
| HTTP CONNECT | RAW/TCP, WebSocket, HTTPUpgrade, gRPC, XHTTP, mKCP, SlowDNS/DNSTT |
| Hysteria 2 | Transport Hysteria 2 berbasis QUIC/TLS |
| MASQUE | CONNECT-IP melalui HTTP/3 atau HTTP/2 dengan TLS |

Tersedia **8 protokol profil dan 10 jenis transport**. Pilihan TLS, REALITY, UDP, Mux, dan mask mengikuti kompatibilitas masing-masing protokol/transport serta konfigurasi server. SSH menggunakan HTTP Custom untuk payload HTTP dan WebSocket untuk server dengan framing WebSocket; HTTPUpgrade bukan transport SSH.

## Tiga mode koneksi

- **VPN/TUN:** trafik aplikasi diarahkan melalui VPN sesuai routing dan filter aplikasi.
- **Proxy tanpa VPN:** menjalankan listener SOCKS5, HTTP, atau keduanya tanpa membuat antarmuka VPN Android.
- **VPN + Proxy:** menjalankan VPN dan listener proxy menggunakan core serta konfigurasi outbound yang sama.
- Alamat listen dan port proxy dapat diatur, dengan pilihan autentikasi username/password.
- Akses proxy dari LAN/Wi-Fi/hotspot dapat diaktifkan secara eksplisit. Default listener hanya menerima koneksi lokal.
- SOCKS mendukung UDP ASSOCIATE; HTTP CONNECT hanya membawa TCP. Dukungan UDP akhir tetap mengikuti outbound yang digunakan.

Perangkat lain harus mengatur proxy ke IP dan port ponsel. Mode ini tidak otomatis mengalihkan seluruh trafik hotspot ke VPN pada perangkat non-root.

## Pengelolaan profil

- Buat akun melalui editor GUI atau gunakan editor JSON lengkap. Selector protokol pada form buat/edit mencakup SSH, VLESS, VMess, Trojan, Hysteria 2, SOCKS5, HTTP CONNECT, dan MASQUE; mode MASQUE/WARP tetap tersedia.
- Edit, duplikasi, hapus dengan konfirmasi, dan pilih profil untuk koneksi.
- Placeholder ID/UUID/password dihapus. Petunjuk **SNI / onering:real:bug (kosong = alamat server)** dan label panjang ditampilkan dengan pembungkusan baris agar terbaca.
- Cari berdasarkan nama, server, atau grup; gunakan grup, favorit, dan filter protokol.
- Ubah urutan profil dan tombol filter protokol dengan drag-and-drop.
- Uji HTTPS profil satu per satu atau secara massal, kemudian urutkan berdasarkan hasil latensi melalui tombol **Latecy**.
- Deteksi dan hapus konfigurasi duplikat.
- Validasi konfigurasi dengan core sebelum profil disimpan.
- Simpan hingga **64 profil** di katalog lokal terenkripsi menggunakan Android Keystore dan AES-GCM.

## Impor, ekspor, QR, dan backup

- Impor URI SSH, VLESS, VMess, Trojan, Hysteria 2, SOCKS5, HTTP/HTTPS, dan MASQUE.
- Dukungan tautan mencakup `ssh://`, `vless://`, `vmess://`, `trojan://`, `hy2://`, `hysteria2://`, `socks://`, `socks5://`, `http://`, `https://`, dan `masque://`.
- Impor lewat clipboard, file, tautan aplikasi yang terdaftar, kamera QR, atau gambar QR dari galeri.
- **Impor → Dari clipboard** membuka modal dengan textarea untuk satu atau banyak URI. Tombol **Dari clipboard** membaca clipboard, mendeteksi format, memvalidasi, dan menyimpan otomatis; teks yang ditempel manual disimpan lewat tombol **Impor**. URI standar dan link `mtvpn://` terenkripsi dapat dicampur satu per baris. Daftar Base64 dan array JSON juga diterima; entri gagal, duplikat, atau melebihi kapasitas dilaporkan.
- **Ekspor → Ke clipboard:** pilih URI standar tanpa enkripsi atau link terenkripsi. URI standar memakai skema protokol biasa tanpa prefix MT-VPN; konfigurasi yang tidak dapat diwakili secara utuh, termasuk LoadBalance, menampilkan pesan untuk memakai link terenkripsi atau file JSON/.mt.
- **Bagikan terenkripsi:** tautan berformat **`mtvpn://<payload>`**, menggunakan AES-256-GCM dengan kunci bawaan aplikasi dan tanpa password.
- Ekspor file sebagai JSON konfigurasi core, JSON profil lengkap, atau byte terenkripsi **`.mt`**.
- Impor file menerima satu/banyak URI, daftar Base64, JSON profil/array JSON, teks tautan terenkripsi, dan byte terenkripsi. Profil langsung divalidasi lalu disimpan tanpa membuka halaman import tambahan; kegagalan ditampilkan sebagai pesan error.
- QR mendukung satu gambar atau beberapa bagian untuk profil yang lebih besar.
- Sharing profil lengkap mempertahankan pengaturan transport lanjutan, routing, DNS, metadata profil, dan anggota LoadBalance.
- Backup/restore seluruh katalog dan pengaturan koneksi tersedia melalui file **`.mtb`** dengan password; format ini terpisah dari sharing profil tanpa password.

Kunci sharing tanpa password tertanam di aplikasi, sehingga enkripsi tersebut bukan perlindungan rahasia dari orang yang memiliki aplikasinya. Perlakukan setiap profil yang dibagikan sebagai data yang memuat kredensial.

## LoadBalance dan failover

- Buat profil kelompok dari beberapa akun dengan konfigurasi anggota yang tersimpan di dalam profil.
- Pembuatan kelompok sederhana menyediakan mode latensi terendah dan bergiliran.
- Pengaturan lanjutan balancer menyediakan **random, roundRobin, leastPing, dan leastLoad**, sesuai validator core.
- Atur selector anggota, fallback, URL pemeriksaan, interval, dan opsi observatory/kesehatan yang tersedia.
- Lihat status kesehatan dan ubah pilihan outbound dari panel **Mesin & routing**.
- Impor/ekspor kelompok mempertahankan konfigurasi seluruh anggota dan fallback; tidak membutuhkan katalog sumber.
- Batas kelompok mengikuti maksimum **16 outbound**, termasuk outbound tambahan untuk chaining. Pembuat kelompok tidak menerima kelompok bertingkat.

## Auto reconnect dan Auto ModPes

- Auto reconnect dengan jeda, batas percobaan, dan pemeriksaan kegagalan beruntun yang dapat diatur.
- Penanganan perubahan jaringan serta opsi melanjutkan VPN setelah reboot.
- Reconnect manual tersedia dari halaman utama. Setelah VPN berhasil terhubung, aplikasi menampilkan notifikasi singkat sukses berwarna yang sama dengan halaman Log saat halaman utama/log berada di foreground.
- **Auto ModPes** untuk pemulihan radio tersedia melalui **Root, Shizuku, atau helper ADB**, sesuai izin dan dukungan perangkat.
- Pada profil biasa, pemulihan mengikuti pengaturan reconnect yang dipilih.
- Pada LoadBalance, seluruh anggota diperiksa sebelum core dihentikan, termasuk ketika ada override outbound.
- Selama **minimal satu anggota masih terhubung**, Auto ModPes dibatalkan dan tunnel dipertahankan.
- Auto ModPes baru diizinkan jika **seluruh anggota terkonfirmasi gagal**. Hasil yang belum diketahui hanya mengizinkan reconnect biasa, tanpa reset radio.
- Pemulihan dapat dibatalkan ketika pengguna menghentikan koneksi.

Mode Root/Shizuku/ADB membutuhkan penyiapan izin yang sesuai; pemulihan radio tidak aktif hanya karena aplikasinya dipasang.

## SSH dan custom payload

- Autentikasi SSH dengan password atau private key.
- Pengaturan timeout, keep-alive, kompresi, TLS/SNI, dan UDPGW server.
- HTTP Custom dengan payload string atau objek; pengaturan split delay, response timeout, serta pilihan membaca respons sebelum memulai SSH.
- Field payload konsisten memakai **`rawRequest`** pada HTTP Custom, WebSocket, dan HTTPUpgrade.
- Generator payload dengan mode Standard, CONNECT untuk SSH HTTP Custom, serta Enhanced GET + PATCH.
- Pilihan metode HTTP, host/path, header tambahan, User-Agent, dan marker split sesuai transport.
- Token payload HTTP Custom mencakup tujuan, SNI, port, newline, rotate/random, dan pemisahan pengiriman yang didukung core.
- Banner SSH dapat ditampilkan sebagai teks atau menggunakan format HTML.
- Pemulihan sesi SSH terbatas untuk kegagalan putus/sesi yang memenuhi kebijakan reconnect core.

UDP SSH memerlukan UDPGW yang sesuai di server; aplikasi tidak menyediakan UDPGW server secara otomatis.

## Pengaturan transport lanjutan

- **WebSocket:** host/path, header, heartbeat, early data, dan custom payload.
- **HTTPUpgrade:** host/path, header, dan custom payload dengan pengaturan waktu.
- **HTTP Custom:** host/path, payload, pemisahan kirim, timeout, dan kebijakan pembacaan respons.
- **gRPC:** service name, authority, multi-mode, timeout, dan pengaturan window yang didukung.
- **XHTTP:** auto/packet-up/stream-up/stream-one, header, extra, rentang parameter, padding, XMUX, serta konfigurasi download terpisah.
- **mKCP:** MTU, TTI, kapasitas, window, dan opsi terkait.
- **SlowDNS/DNSTT:** domain, public key Noise, daftar resolver, resolver UDP/DoT/DoH, port, jenis record termasuk auto, batas UDP, dan nama resolver.
- **Hysteria 2:** autentikasi, pengaturan QUIC/congestion, receive window, idle/keep-alive, mask, dan port hopping pada kombinasi yang didukung.
- **MASQUE:** HTTP/2 atau HTTP/3, host/path, autentikasi, header, XMUX, dan opsi WARP.
- **WARP pada MASQUE:** pilih MASQUE biasa atau WARP langsung di editor profil. Mode WARP menampilkan private key P-256, public key endpoint, serta alamat tunnel IPv4/IPv6, dan menggantikan autentikasi username/password. Konfigurasi yang sudah tersimpan dimuat kembali saat diedit. Aplikasi tidak mendaftarkan akun WARP.
- Pengaturan socket, chaining outbound, dan FinalMask tersedia melalui editor yang sesuai atau JSON, dengan validasi kompatibilitas oleh core.

## TLS, REALITY, VLESS Encryption, dan mask

- TLS dengan SNI, fingerprint, ALPN, pin sertifikat SHA-256, dan pembatasan nama sertifikat pada jalur yang mendukungnya.
- Ambil fingerprint sertifikat dari endpoint yang dapat dijangkau, lalu simpan pin untuk profil.
- REALITY pada kombinasi RAW/gRPC/XHTTP yang didukung, termasuk public key, short ID, fingerprint, serta opsi verifikasi ML-DSA-65.
- VLESS Vision dan VLESS Encryption **`mlkem768x25519plus`**, termasuk pilihan RTT, obfuscation, padding, dan rangkaian public key yang didukung.
- VMess AEAD dengan pilihan cipher yang didukung core.
- Mux/XUDP untuk protokol yang mendukungnya, termasuk concurrency dan kebijakan UDP port 443.
- TCP FinalMask: fragment dan header-custom.
- UDP FinalMask: noise, header-custom, Salamander/Gecko, header mKCP legacy, xdns, realm, dan udphop, dengan batas urutan dan kompatibilitas transport.
- Opsi OneRing dan `allowInsecure` tersedia pada kombinasi yang diizinkan. Opsi tersebut menonaktifkan verifikasi sertifikat; gunakan hanya jika memahami konsekuensinya.

## DNS, routing, dan filter aplikasi

- **DNS lewat tunnel sebagai default**, dengan opsi DNS sistem.
- IPv4 + IPv6, IPv4 saja, atau IPv6 saja; DNS berbasis IP, DoH, dan DoT sesuai konfigurasi core.
- Cache DNS, fallback, hosts, strategi query, serta pengaturan per-server dan FakeIP IPv4 pada editor lanjutan.
- Hingga **8 server DNS**, dengan pemilihan domain/IP, timeout, dan kebijakan query yang didukung.
- Pilihan memakai DNS dan routing milik profil agar tidak ditimpa pengaturan global dasar.
- Aturan routing berurutan: domain, IP/CIDR, port, jaringan, alamat sumber/lokal, inbound, protokol, user/email, serta selector lanjutan yang didukung.
- Tujuan direct, block, outbound tertentu, atau balancer; bypass LAN dan pemblokiran domain tersedia.
- Impor file geodata yang didukung untuk aturan domain/IP.
- Sniffing HTTP, TLS/SNI, dan QUIC untuk routing, dengan mode route-only serta pengecualian domain/IP.
- Filter aplikasi VPN: semua aplikasi, hanya aplikasi terpilih, atau semua kecuali aplikasi terpilih.
- Verifikasi UID tambahan tersedia untuk mode aplikasi terpilih pada **Android 10+**.

## Ping, log, dan monitor koneksi

- Ping otomatis dan refresh manual dengan interval, target, serta timeout yang dapat diatur.
- Mode **HTTP/HTTPS lewat tunnel** untuk menguji respons melalui core.
- Mode **TCP server profil** untuk mengukur koneksi ke port server; pengukuran ini tidak memakai payload/login dan tidak memicu reconnect.
- Hasil ping ditampilkan pada indikator dengan riwayat sampel.
- Pengujian HTTPS berkala dan kesehatan native dapat dipilih sesuai pengaturan ping/reconnect.
- Log aplikasi dan native dengan filter **INFO, ERROR, DEBUG, atau Semua**, pencarian, salin, hapus, serta pilihan mengikuti pesan terbaru.
- Saat berpindah dari halaman profil ke halaman Log, filter awalnya **INFO**.
- Pengumpulan log dapat dimatikan tanpa menghapus riwayat yang sudah ada.
- Diagnostik TCP/UDP tambahan dapat diaktifkan saat dibutuhkan.
- Statistik durasi, upload/download, kecepatan trafik, koneksi aktif, dan riwayat yang tersedia dari runtime.
- Detail serta pemutusan satu atau seluruh aliran dari monitor koneksi/panel mesin.
- **Pemantauan RAM/CPU opsional dan default nonaktif**. Statistik trafik dan ping tetap dapat digunakan.

## Tampilan dan integrasi Android

- Tema terang, gelap, atau mengikuti sistem.
- Bahasa Indonesia, English, atau mengikuti bahasa sistem; teks antarmuka ID/EN dikelola lewat resource XML dengan key dan placeholder yang selaras.
- Kategori Pengaturan awalnya tertutup, termasuk **Tampilan**, dan baru terbuka setelah diketuk.
- Navigasi halaman profil dan Log melalui swipe.
- Service foreground dan notifikasi untuk sesi yang berjalan.
- Quick Settings tile untuk kontrol koneksi.
- Panduan akses latar belakang dan pengaturan baterai perangkat.
- Pengaturan MTU TUN dan jumlah worker runtime **1–8**, default satu worker.
- Menu **Cek pembaruan** untuk memeriksa rilis GitHub.
- Halaman Tentang, panduan, kredit, serta lisensi yang dapat dibaca offline.
- Menutup tampilan aplikasi tidak otomatis menghentikan sesi VPN/proxy yang sedang berjalan.

## Batas dukungan

- MT-VPN adalah aplikasi klien; tidak menyediakan implementasi server atau akun gratis.
- Pembaruan subscription otomatis tidak tersedia; impor massal dilakukan manual.
- Shadowsocks dan WireGuard outbound tidak tersedia. Dukungan WARP melalui MASQUE bukan WireGuard outbound.
- Dukungan transport/keamanan bukan berarti semua kombinasinya dapat dipakai; konfigurasi harus lolos validasi dan sesuai server.
- Sumber aplikasi dan core menggunakan lisensi **MPL-2.0**, dengan atribusi dan lisensi terpisah untuk dependency pihak ketiga.

## Bantuan dan laporan masalah

Sebelum melapor, periksa endpoint, masa berlaku akun, protokol, dan transport.
Uji profil dan baca filter ERROR pada halaman Log.

Laporkan masalah melalui [Issues](https://github.com/MakhlukTunnel/mtvpn/issues)
dengan versi aplikasi, ABI perangkat, versi Android/ROM, protokol/transport,
langkah reproduksi, dan log yang sudah dibersihkan dari kredensial. Jangan
lampirkan profil, key WARP/SSH, UUID, password, atau link `mtvpn://` pribadi.

- Telegram: [@mehonk_cs](https://t.me/mehonk_cs)
- Channel: [@makhluktunnel_ch](https://t.me/makhluktunnel_ch)

## Source dan lisensi

Source aplikasi MT-VPN dan core mt-box berada di
[MakhlukTunnel/xray-rust](https://github.com/MakhlukTunnel/xray-rust).
Instruksi build dan dokumentasi pengembangan mengikuti repositori source
tersebut. Repositori MT-VPN menyediakan halaman unduhan rilis dan panduan
penggunaan aplikasi.

Source menggunakan [Mozilla Public License 2.0](https://github.com/MakhlukTunnel/xray-rust/blob/main/LICENSE).
Atribusi dan lisensi komponen/data pihak ketiga tetap berlaku; teks lisensi
yang dibundel tersedia di **Tentang → Kredit & lisensi** pada aplikasi.
