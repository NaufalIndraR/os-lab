# Jawaban Latihan Pertemuan 13: Shell Script

Sumber modul: [13-shell-script.md](https://github.com/auriza/os-lab/blob/master/13-shell-script.md)

Pada modul 13 terdapat 3 soal latihan *shell scripting* berbasis pipeline pemrosesan teks:
1. `topwords` — 5 kata dengan frekuensi terbanyak dari `stdin`
2. `top-ip-attack` — $n$ alamat IP penyerang SSH terbanyak dari `auth.log.gz`
3. `check-no-mail` — daftar praktikan yang belum mengumpulkan tugas email

> [!TIP]
> Setelah membuat tiap script, beri izin eksekusi terlebih dahulu:
> ```bash
> chmod +x topwords top-ip-attack check-no-mail
> ```

---

## 1. `topwords` (5 Kata Terbanyak)

### Soal
Buat program `topwords` untuk mencetak 5 kata dengan frekuensi kemunculan terbanyak dari input `stdin`.

Contoh penggunaan:
```bash
man ls | ./topwords
```

### Script (`topwords`)
```sh
#!/bin/sh
tr 'A-Z' 'a-z' \
    | tr -cs 'a-z' '\n' \
    | grep -v '^$' \
    | sort \
    | uniq -c \
    | sort -nr \
    | head -n 5 \
    | sed 's/^ *//'
```

### Penjelasan Pipeline
1. `tr 'A-Z' 'a-z'` — ubah semua huruf kapital menjadi huruf kecil agar kata seperti `The` dan `the` dihitung sama.
2. `tr -cs 'a-z' '\n'` — ubah semua karakter selain `a-z` (spasi, tanda baca, angka, newline) menjadi satu newline (`\n`) sehingga menjadi satu kata per baris.
3. `grep -v '^$'` — buang baris kosong agar tidak ikut terhitung.
4. `sort` — urutkan kata (syarat wajib sebelum `uniq`).
5. `uniq -c` — gabungkan kata berurutan yang sama sekaligus hitung jumlahnya.
6. `sort -nr` — urutkan secara numerik (`-n`) dari terbesar ke terkecil (`-r`).
7. `head -n 5` — ambil 5 kata teratas.
8. `sed 's/^ *//'` — rapikan spasi di awal baris output `uniq -c`.

---

## 2. `top-ip-attack` (Identifikasi IP Penyerang SSH)

### Soal
Periksa file log terkompresi `auth.log.gz` dan tampilkan $n$ alamat IP penyerang terbanyak pada layanan SSH beserta jumlah percobaannya.

Contoh penggunaan:
```bash
./top-ip-attack auth.log.gz 3
```

Contoh output:
```text
116.31.116.52 3859
221.194.47.229 1882
221.194.47.208 1819
```

### Script (`top-ip-attack`)
```sh
#!/bin/sh
if [ $# -lt 1 ]; then
    echo "Usage: $0 <logfile.gz> [n]"
    exit 1
fi

logfile="$1"
n="${2:-5}"

zcat "$logfile" \
    | grep 'Failed' \
    | grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' \
    | sort \
    | uniq -c \
    | sort -nr \
    | head -n "$n" \
    | sed -E 's/^[[:space:]]*([0-9]+) (.+)/\2 \1/'
```

### Penjelasan Pipeline
1. `logfile="$1"` dan `n="${2:-5}"` — ambil argumen ke-1 sebagai file log, dan argumen ke-2 sebagai jumlah IP yang ditampilkan (default `5` jika tidak diisi).
2. `zcat "$logfile"` — baca isi file `.gz` tanpa harus mengekstraknya terlebih dahulu.
3. `grep 'Failed'` — saring baris log login SSH yang gagal.
4. `grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}'` — ekstrak hanya alamat IPv4 dari tiap baris (aman terhadap variasi format log seperti ada/tidaknya `invalid user`).
5. `sort | uniq -c | sort -nr` — urutkan IP, hitung frekuensinya, lalu urutkan dari frekuensi tertinggi.
6. `head -n "$n"` — ambil $n$ baris teratas.
7. `sed -E 's/^[[:space:]]*([0-9]+) (.+)/\2 \1/'` — ubah urutan `<jumlah> <IP>` menjadi `<IP> <jumlah>` sesuai contoh output modul.

---

## 3. `check-no-mail` (Cek Praktikan yang Belum Kirim Email)

### Soal
Bandingkan daftar pengirim email di file `auriza.mbox` dengan daftar seluruh user praktikan (mengandung `G64` di file `passwd` / `/etc/passwd`) menggunakan `diff` untuk menampilkan user yang **belum** mengumpulkan tugas email.

Contoh penggunaan:
```bash
./check-no-mail
```

### Script (`check-no-mail` — kompatibel `#!/bin/sh`)
```sh
#!/bin/sh
mbox="${1:-auriza.mbox}"

if [ -n "$2" ]; then
    passwd_file="$2"
elif [ -f "passwd" ]; then
    passwd_file="passwd"
else
    passwd_file="/etc/passwd"
fi

sent=$(mktemp)
users=$(mktemp)
trap 'rm -f "$sent" "$users"' EXIT

grep '^From ' "$mbox" | cut -d' ' -f2 | cut -d'@' -f1 | sort -u > "$sent"
grep 'G64' "$passwd_file" | cut -d: -f1 | sort -u > "$users"

diff "$sent" "$users" | grep '^> ' | cut -d' ' -f2
```

### Alternatif Singkat (`#!/bin/bash` dengan Process Substitution)
Jika dijalankan memakai `bash`, proses bisa ditulis tanpa file sementara:
```bash
#!/bin/bash
diff \
    <(grep '^From ' auriza.mbox | cut -d' ' -f2 | cut -d'@' -f1 | sort -u) \
    <(grep 'G64' /etc/passwd | cut -d: -f1 | sort -u) \
    | grep '^> ' | cut -d' ' -f2
```

### Penjelasan Pipeline
1. `grep '^From ' "$mbox" | cut -d' ' -f2 | cut -d'@' -f1 | sort -u` — ambil baris header amplop mbox (`From ...`), ambil kolom ke-2 (username/email pengirim), buang bagian `@host` jika ada, lalu urutkan tanpa duplikat (`-u`).
2. `grep 'G64' "$passwd_file" | cut -d: -f1 | sort -u` — ambil seluruh akun yang memiliki identitas `G64`, ambil kolom ke-1 (username, dipisahkan `:`), lalu urutkan tanpa duplikat.
3. `diff "$sent" "$users" | grep '^> ' | cut -d' ' -f2` — `diff` menandai baris yang hanya ada di file kedua (`$users`) dengan awalan `> `. Artinya user tersebut terdaftar di `passwd` tetapi belum ada di `auriza.mbox`.
