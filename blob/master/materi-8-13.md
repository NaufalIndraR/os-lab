# Ringkasan Materi OS Lab (Pertemuan 8–13)

> [!NOTE]
> Yang bertanda ⭐ masuk kisi-kisi UASP.

## Sumber Modul

- [08-intro-cli.md](https://github.com/auriza/os-lab/blob/master/08-intro-cli.md)
- [09-file.md](https://github.com/auriza/os-lab/blob/master/09-file.md)
- [10-permission-pipe.md](https://github.com/auriza/os-lab/blob/master/10-permission-pipe.md)
- [11-text-process.md](https://github.com/auriza/os-lab/blob/master/11-text-process.md)
- [12-job-control.md](https://github.com/auriza/os-lab/blob/master/12-job-control.md)
- [13-shell-script.md](https://github.com/auriza/os-lab/blob/master/13-shell-script.md)

---

## Pertemuan 8: Intro CLI

**Fokus:** perintah dasar, info sistem, akun, dan komunikasi antar user.

### Perintah dasar

| Perintah | Fungsi | Contoh/Opsi |
| :--- | :--- | :--- |
| `ssh` | login ke komputer remote | `ssh user@host`, `-X` untuk aplikasi GUI |
| `echo` ⭐ | cetak teks satu baris | `echo -n "hi"` (tanpa newline) |
| `hostname` ⭐ | nama host sistem | `hostname -I` (alamat IP) |
| `uname` ⭐ | info kernel | `uname -a` (semua info) |
| `uptime` | lama sistem sudah menyala | `uptime` |
| `date` ⭐ | tanggal dan waktu | `date +%A` (nama hari), `date +%Y-%m-%d` |
| `cal` ⭐ | kalender | `cal 12 2026` (bulan tahun) |

### Akun

| Perintah | Fungsi | Contoh/Opsi |
| :--- | :--- | :--- |
| `whoami` | nama user efektif saat ini | `whoami` |
| `who` ⭐ | siapa yang sedang login | `-q` jumlah user login, `-w` status pesan (`+`, `-`, `?`) |
| `w` | siapa yang login dan apa yang sedang dijalankan | `w [USER]` |
| `last` | riwayat waktu login terakhir | `last` |
| `passwd` | ganti password | `passwd` |
| `adduser` | tambah user baru, atau tambah user ke grup | `sudo adduser USER` / `sudo adduser USER GROUP` |
| `deluser` | hapus user | `--remove-home` hapus direktori home juga |
| `logout` | keluar dari sistem | `logout` |

### Komunikasi

| Perintah | Fungsi |
| :--- | :--- |
| `write USER` | kirim pesan langsung ke user yang sedang login |
| `mesg y/n` | izinkan/tolak pesan masuk ke terminal |
| `mail` | kirim/baca email antar user. Kirim: `mail user`, isi Subject dan teks, akhiri dengan `Ctrl+D`. Baca: ketik `mail`, lalu `print 1`, `reply 1`, `delete 1`, `quit` |

### Lain-lain

- `sudo poweroff` mematikan sistem, `sudo reboot` restart.
- Shortcut: `Tab` auto-complete, `↑`/`↓` riwayat perintah, `Ctrl+D` akhiri input (EOF), `Ctrl+C` hentikan proses, `Ctrl+L` bersihkan layar, `Ctrl+W` hapus satu kata ke belakang.

**Tugas modul ini:** kirim email ke user `auriza`.

---

## Pertemuan 9: File dan Direktori

**Fokus:** navigasi, manipulasi file, dan penggunaan disk.

### Navigasi

| Perintah | Fungsi | Contoh/Opsi |
| :--- | :--- | :--- |
| `file` | tentukan jenis file | `file foto.png` |
| `pwd` ⭐ | cetak direktori saat ini | `pwd` |
| `cd` ⭐ | pindah direktori (default ke home) | `cd ..`, `cd ~`, `cd /etc` |
| `ls` ⭐ | isi direktori | `-a` semua, `-l` panjang, `-h` ukuran mudah dibaca, `-i` nomor inode |
| `tree` | isi direktori berbentuk pohon | `-L N` batas kedalaman, `-d` hanya direktori, `-h` ukuran |

### Manipulasi file

| Perintah | Fungsi | Contoh/Opsi |
| :--- | :--- | :--- |
| `touch` ⭐ | buat file kosong / update waktu akses | `touch a.txt` |
| `mkdir` ⭐ | buat direktori | `-p` buat parent sekalian |
| `cp` ⭐ | salin | `-r` direktori seisinya, `-i` konfirmasi, `-f` paksa |
| `mv` ⭐ | pindah / rename | `-i` konfirmasi, `-f` paksa |
| `rm` ⭐ | hapus file/direktori | `-r` rekursif, `-f` paksa, `-i` konfirmasi |
| `rmdir` ⭐ | hapus direktori kosong | `-p` hapus beserta parent-nya |

### Penggunaan disk

| Perintah | Fungsi | Opsi |
| :--- | :--- | :--- |
| `du` | estimasi ruang yang dipakai (rekursif) | `-h` human-readable, `-s` total saja, `-d N` kedalaman |
| `df` | ruang disk yang tersisa | `-h`, `-i` info inode, `-T` jenis filesystem |

### Konsep penting

- **Dotfile:** file berawalan titik, tersembunyi, biasanya file konfigurasi. Tampil dengan `ls -a`.
- **Simbol direktori:** `~` home, `.` direktori saat ini, `..` parent, `/` root.
- **Path:** *absolute* ditulis dari root (`/etc`), *relative* dari posisi sekarang (`../etc`).

**Tugas modul ini:** buat `public_html` di home, isi `index.html` dengan NIM dan nama.

---

## Pertemuan 10: Permission & Pipe

> [!WARNING]
> Modul 10 (`10-permission-pipe.md`) masih belum bisa diakses (GitHub error 4x), sehingga bagian ini disusun dari pengetahuan umum tentang topik *permission & pipe*. Cocokkan lagi dengan modul aslinya.

**Fokus:** hak akses file, link, dan menyambung perintah.

### Permission

`chmod` ⭐ mengubah hak akses. Tiga kelompok: `u` (owner), `g` (group), `o` (others). Tiga hak: `r=4`, `w=2`, `x=1`.

```bash
chmod +x script       # beri izin execute
chmod u+x script      # execute hanya owner
chmod go-w file       # cabut write dari group dan others
chmod 755 file        # rwxr-xr-x
chmod 644 file        # rw-r--r--
```

Baca `ls -l`: `-rwxr-xr--` = tipe file (`-`), owner `rwx`, group `r-x`, others `r--`.

### Link

`ln` ⭐ membuat link.

```bash
ln file hard          # hard link: data/inode sama
ln -s file soft       # symbolic link: shortcut ke path
```

Hapus file asli: hard link masih jalan, symbolic link rusak.

### Redirection dan pipe

| Simbol | Fungsi |
| :--- | :--- |
| `>` | arahkan output ke file (menimpa) |
| `>>` | arahkan output ke file (menambah) |
| `<` | ambil input dari file |
| `2>` | arahkan stderr (pesan error) ke file |
| `\|` | pipe: output perintah kiri jadi input perintah kanan |

```bash
ls > daftar.txt              # simpan hasil ls
cat /etc/passwd | wc -l      # hitung jumlah baris
tr a-z A-Z < /etc/motd       # input dari file
```

---

## Pertemuan 11: Pencarian dan Pemrosesan Teks

**Fokus:** mencari file, membaca/mengedit teks, dan filter pipeline. Ini modul terpenting buat soal.

### Pencarian

| Perintah | Fungsi | Opsi |
| :--- | :--- | :--- |
| `man` | manual perintah | `q` keluar, `/kata` cari, `n` berikutnya, `N` sebelumnya |
| `which` | lokasi file program | `which ls` |
| `locate` ⭐ | cari file lewat database (cepat) | `-c` hitung, `-i` abaikan besar/kecil |
| `find` ⭐ | cari file langsung di disk | `-name`, `-iname`, `-size +200M`, `-mtime -3`, `-atime +30`, `-empty`, `-type f/d/l` |
| `xargs` | ubah tiap baris input jadi argumen perintah | `find . -name '*.bak' \| xargs rm` |

Angka di `find`: `+N` lebih dari `N`, `-N` kurang dari `N`, `N` tepat `N`.

### Pager dan editor

- **pager (`less`):** baca file per halaman. `q` keluar, `/` cari.
- **editor (`nano`):** `^O` simpan, `^X` keluar.
- **`vi`:** editor untuk programmer.

### Pemrosesan teks

| Perintah | Fungsi | Opsi |
| :--- | :--- | :--- |
| `cat` ⭐ | tampilkan/gabung file | `cat a b > c` |
| `split` | pecah file | `-b` per byte, `-l` per baris |
| `head` ⭐ | bagian awal (default 10 baris) | `-n`, `-c` |
| `tail` ⭐ | bagian akhir (default 10 baris) | `-n`, `-c` |
| `sort` ⭐ | urutkan baris | `-n` numerik, `-r` terbalik, `-k` kolom, `-t` pemisah |
| `uniq` ⭐ | hapus duplikat berdekatan (sort dulu) | `-c` hitung, `-i` abaikan besar/kecil |
| `tr` ⭐ | ganti/hapus karakter (hanya dari stdin) | `-d` hapus, `-s` squeeze |
| `grep` ⭐ | cetak baris yang cocok pola | `-c`, `-i`, `-r`, `-v`, `-E` |
| `sed` ⭐ | cari dan ganti dengan regex | `sed 's/a/b/g'`, `-i` in-place, `-e`, `-E` |
| `cut` ⭐ | ambil kolom/karakter | `-d` delimiter, `-f` field, `-c` karakter |
| `paste` | gabung baris beberapa file jadi kolom | `-d` pemisah, `-s` jadi satu baris |
| `join` | gabung dua file berdasar kolom yang sama | `-1`, `-2` kolom join, `-t` pemisah |
| `diff` | bandingkan dua file | `-u` unified, `-y` side-by-side |
| `wc` ⭐ | hitung baris/kata/karakter | `-l`, `-w`, `-c` |

### Regex

- **Karakter:** `.` apa saja, `[abc]` salah satu, `[^abc]` selain itu, `[a-g]` rentang
- **Kelas:** `\w` kata, `\d` digit, `\s` spasi
- **Anchor:** `^` awal baris, `$` akhir baris
- **Jumlah:** `*` 0+, `+` 1+, `?` 0 atau 1, `{3}` tepat 3, `{3,}` 3+, `{3,5}` 3 sampai 5
- **Grup:** `(...)`, referensi balik `\1`

Contoh: `G64\d{6}` cocok dengan NIM S1 Ilkom IPB.

---

## Pertemuan 12: Proses dan Job

**Fokus:** memantau, mengendalikan proses, dan job di shell.

### Melihat proses

| Perintah | Fungsi | Opsi |
| :--- | :--- | :--- |
| `ps` ⭐ | snapshot proses | `-A` semua, `-F` format lengkap, `-L` info thread |
| `pstree` | pohon proses | `-n` urut PID, `-p` tampilkan PID |
| `top`/`htop` | monitor interaktif | `-u USER`, `-p PID` |
| `pidof` ⭐ | PID dari nama program | `pidof sleep` |
| `pgrep` | PID dari nama program | `-u USER`, `-g GROUP`, `-l` tampilkan nama |
| `pmap` | peta memori proses | `-x` extended |
| `lsof` | file yang dibuka proses | `lsof -p PID` |

Atribut di `top`: `PID`, `USER`, `PR`/`NI` (prioritas/nice), `VIRT` (memori virtual), `RES` (memori fisik), `SHR` (memori shared), `S` (status: `R` running, `S` sleeping, `D` waiting disk, `T` stopped).

### Mengendalikan proses

| Perintah | Fungsi |
| :--- | :--- |
| `kill` ⭐ | kirim sinyal ke PID (default `SIGTERM`): `-INT`, `-KILL`, `-STOP`, `-CONT` |
| `pkill` | kirim sinyal berdasarkan nama proses |
| `nice` ⭐ | jalankan dengan prioritas: `nice -n 10 cmd`. Rentang `-20` (tertinggi) sampai `19` (terendah), default `10` |
| `renice` ⭐ | ubah nice proses yang sudah jalan: `renice -n 5 PID` |
| `timeout` | batasi waktu jalan: `timeout 5 cmd` |
| `prlimit` | batasi resource proses: `-t` CPU, `-s` stack, `-v` memori, `-n` jumlah file |
| `time` | ukur waktu CPU program: `-p`, `-v` |
| `strace` | telusuri system call: `-c` ringkasan, `-f` ikut child, `-e` filter |
| `objdump` | info file objek: `-d` disassemble |

### Job control ⭐

| Sintaks | Fungsi |
| :--- | :--- |
| `cmd &` | jalankan di background |
| `jobs` | daftar job aktif |
| `fg %N` | job `N` ke foreground |
| `bg %N` | lanjutkan job `N` di background |
| `at HH:MM` | jadwalkan job (`-l` lihat antrian, `-r` hapus) |

Alur latihan: `cat /dev/random > rand.txt &` → `jobs` → `kill -STOP %1` → `bg %1` → `kill -TERM %1`.

---

## Pertemuan 13: Shell Script

**Fokus:** otomasi dengan script.

### Dasar script

```bash
#!/bin/sh
echo "Hello world, $USER"
exit 0
```

Langkah: tulis file → `chmod +x hello` → `./hello`.

### Variabel dan ekspansi

| Sintaks | Fungsi |
| :--- | :--- |
| `x="a"` | assign, tanpa spasi di sekitar `=`. Semua bertipe string |
| `$x`, `${x}` | baca nilai |
| `read var` | baca satu baris input |
| `*` `?` `[...]` `[!...]` | pathname expansion: banyak karakter, satu karakter, satu dari rentang, selain rentang |
| `${#web}` | panjang string |
| `${web%.ac.id}` | buang akhiran |
| `${web#cs.}` | buang awalan |
| `$(cmd)` | command substitution |
| `$((expr))` | aritmatika (`+ - * / %`, perbandingan, `&&`, `||`, `RANDOM`) |

### Parameter khusus

- `$0` nama program
- `$1` `$2` ... parameter
- `$@` semua parameter
- `$#` jumlah parameter
- `$?` exit status terakhir
- `$!` PID background terakhir
- `$$` PID shell

### Kontrol aliran

```bash
if [ -d $dir ]; then ... elif ...; then ... else ... fi

case $x in
    Sat|Sun) echo "weekend";;
    *) echo "weekday";;
esac

for i in $(seq 10); do ...; done
while [ cond ]; do ...; done
until [ cond ]; do ...; done

nama () { ...; }       # fungsi
```

`[ ]` wajib ada spasi di dalam. Operator test: `-f` file, `-d` direktori, `-r` readable, `-w` writable, `=` string sama, `-eq` `-lt` `-gt` angka. `seq 10` = `1..10`, `seq 1 2 10` = `1 3 5 7 9`.

### Latihan di modul (pipeline teks)

- `topwords` (5 kata terbanyak): `tr A-Z a-z | tr -s ' ' '\n' | sort | uniq -c | sort -nr | head -n 5`
- `top-ip-attack`: `zcat log` → `grep Failed` → ekstrak IP → `sort` → `uniq -c` → `sort -nr` → `head -n N`
- `check-no-mail`: bandingkan daftar pengirim (`grep 'From '`) dengan daftar user (`grep G64 /etc/passwd`) pakai `diff`
