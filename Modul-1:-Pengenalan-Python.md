## Daftar Isi

- [Urgensi Bahasa Pemrograman Python](#urgensi-bahasa-pemrograman-python)
- [Instalasi di Windows](#instalasi-di-windows)
- [Aturan Dasar Python](#aturan-dasar-python)
    + [Penulisan Statement](#penulisan-statement)
    + [Penulisan String](#penulisan-string)
    + [Penuilsan Case](#penuilsan-case)
    + [Penulisan Blok Program](#penulisan-blok-program)
    + [Cara Penulisan Komentar](#cara-penulisan-komentar)
- [Variabel dan Tipe Data](#variabel-dan-tipe-data)
    + [Format Penulisan Variabel](#format-penulisan-variabel)
    + [Aturan Penulisan Variabel](#aturan-penulisan-variabel)
    + [Menghapus Variabel](#menghapus-variabel)
    + [Tipe Data](#tipe-data)
    + [Jenis-jenis Tipe Data](#jenis-jenis-tipe-data)
    + [Konversi Tipe Data](#konversi-tipe-data)
- [Input dan Output](#input-dan-output)
- [Operator](#operator)
    + [Operator Aritmatika](#operator-aritmatika)
    + [Operator Penugasan](#operator-penugasan)
    + [Operator Pembanding](#operator-pembanding)
    + [Operator Logika](#operator-logika)
    + [Operator Bitwise](#operator-bitwise)
    + [Operator Ternary](#operator-ternary)
    

## Urgensi Bahasa Pemrograman Python

### Apa itu Python?
Python adalah bahasa pemrograman yang populer. Bahasa ini dibuat oleh Guido van Rossum, dan dirilis pada tahun 1991.
Bahasa ini digunakan untuk:
- pengembangan web (sisi server),
- pengembangan perangkat lunak,
- matematika,
- skrip sistem.

### Apa yang dapat dilakukan Python?
- Python dapat digunakan di server untuk membuat aplikasi web.
- Python dapat digunakan bersama perangkat lunak untuk membuat alur kerja.
- Python dapat terhubung ke sistem basis data. Python juga dapat membaca dan memodifikasi file.
- Python dapat digunakan untuk menangani data besar dan melakukan matematika yang kompleks.
- Python dapat digunakan untuk pembuatan prototipe cepat, atau untuk pengembangan perangkat lunak yang siap produksi.

### Mengapa Python?
- Python dapat digunakan di berbagai platform (Windows, Mac, Linux, Raspberry Pi, dll).
- Python memiliki sintaks yang sederhana yang mirip dengan bahasa Inggris.
- Python memiliki sintaksis yang memungkinkan pengembang untuk menulis program dengan lebih sedikit baris daripada beberapa bahasa pemrograman lainnya.
- Python berjalan pada sistem interpreter, yang berarti kode dapat dieksekusi segera setelah ditulis. Ini berarti pembuatan prototipe bisa dilakukan dengan sangat cepat.
- Python dapat diperlakukan dengan cara prosedural, berorientasi objek atau fungsional.

### Hal-hal yang perlu diketahui
- Python dirancang untuk mudah dibaca, dan memiliki beberapa kemiripan dengan bahasa Inggris dengan pengaruh matematika.
- Python menggunakan baris baru untuk menyelesaikan sebuah perintah, berbeda dengan bahasa pemrograman lain yang sering menggunakan titik koma atau tanda kurung.
- Python mengandalkan indentasi, menggunakan spasi, untuk mendefinisikan ruang lingkup; seperti ruang lingkup loop, fungsi, dan kelas. Bahasa pemrograman lain sering menggunakan tanda kurung kurawal untuk tujuan ini.

## Aturan Dasar Python
Sebelum kita mulai ngoding ada beberapa aturan dalam bahasa pemrograman pyhton yang perlu kita perhatikan. 

### Penulisan Statement
Statement adalah sebuah intruksi atau kalimat perintah yang akan dieksekusi oleh komputer.

contoh:
```python
print("Hello World")
hari = "selasa"
```

Penulisan satu statement tidak diakhiri dengan tanda titik-koma.
Tetapi jika kita ingin menulis banyak statement kita harus mengakhirinya dengan tanda titik-koma.

contoh:
```python
print("Hello"); print("World")
hari = "senin"; tahun = 2024
```
Walaupun tidak dianjurkan untuk menulis lebih dari satu statement dalam satu baris. Karena akan sulit dibaca.

### Penulisan String
String adalah teks atau kumpulan dari karakter.
String dalam pemrograman biasanya ditulis dengan dibungkus menggunakan tanda petik.
Bisa menggunakan tanda petik tunggal maupun ganda.

contoh:
```python
judul = "Belajar Pemrograman Python"
bulan = 'Februari'
```

atau kita juga bisa menggunakan triple tanda petik
contoh:
```python
judul = """Belajar Pemrograman Python"""
bulan = '''Februari'''
```

### Penuilsan Case
Case adalah cara penulisan huruf besar dan huruf kecil dalam identifier seperti variabel, fungsi, atau nama file.

Penulisan sintaks dalam Python bersifat case sensitive, artinya huruf besar dan huruf kecil dianggap berbeda.
contoh:
```python
judul = "Belajar Dasa-dasar Python"
Judul = 'Belajar Membuat Program Python'
```
dalam contoh diatas `judul` dianggap berbeda dengan `Judul`

### Penulisan Blok Program
Blok program adalah kumpulan dari beberpaa statement yang digabungkan dalam satu blok.
Penulisan blok program harus ditambahkan indentasi (spasi 2x/4x atau tab).

contoh yang salah:
```python
## blok percabangan if
if username == 'CSSMoRa':
print("Selamat Datang Admin")

## blok percabangan for
for i in range(10):
print i
```

contoh yang benar:
```python
## blok percabangan if
if username == 'CSSMoRa':
    print("Selamat Datang Admin")

## blok percabangan for
for i in range(10):
    print i
```
ada beberapa macam blok dalam python, yaitu
* Blok Percabangan
* Blok Perulangan
* Blok Fungsi
* Blok Class
* Blok Exception
* Blok With

### Cara Penulisan Komentar
Komentar merupakan baris kode yang tidak akan dieksekusi. Komentar digunakan untuk memberikan informasi tambahan dan untuk menonaktifkan kode. Ada beberapa cara menulis komentar pada pemrograman Python.

1. Menggunakan Tanda Pagar (#)
contoh:
```python
# ini adalah komentar
# menggunakan tanda pagar
```
2. Menggunakan tanda petik
Selain untuk mengapit teks (string), tanda petik juga dapat digunakan untuk membuat komentar.
contoh:
```python
" ini komentar menggunakan tanda petik ganda"
' yang ini menggunakan petik tunggal'
```
Penulisan komentar menggunakan tanda petik kurang direkomendasikan, biasanya orang lebih memilih meggunakan tanda pagar
3. Menggunakan Triple Tanda Petik
Sedangkan triple tanda petik biasanya digunakan untuk menuliskan dokumentasi.
contoh:
```python
class Pagar:
    """kelas pagar digunakan untuk membuat objek pagar. Dibuat hanya sebagai contoh"""
    def __init__(self, warna, tinggi, bahan):
        self.warna = warna
        self.tinggi = tinggi
        self.bahan = bahan

## Mengakses dokumentasi kelas
print Pagar.__doc__
input('\ntekan [enter] untuk melihat bantuan (dokumentasi) kelas: ')
help(Pagar) # untuk melihat dokumentasi kelas
```
## Variabel dan Tipe Data
Variabel adalah suatu tempat untuk menyimpan data, sedangkan tipe data adalah jenis data yang tersimpan dalam variabel.

Variabel bersifat mutable, artinya nilainya bisa berubah-ubah.

![contoh_variabel_dan_tipe_data](https://github.com/Sirund/materi_python/assets/120204570/3a2bf2e6-eb3c-4759-b56a-9ea25cc3ea1f)

### Format Penulisan Variabel 
Format penulisan variabel adalah seperti ini
```python
nama_variabel = [nilai]
```

contoh:
```python
hari = "selasa"
tanggal = 19
```
Kita bisa melihat isi dari suatu variabel dengan menggunakan fungsi `print()`.

### Aturan Penulisan Variabel
1. Nama variabel boleh diawali menggunakan huruf atau garis bawah (_), contoh: nama, _nama, namaKu, nama_variabel.
2. Karakter selanjutnya dapat berupa huruf, garis bawah (_) atau angka, contoh: __nama, n2, nilai1.
3. Karakter pada nama variabel bersifat sensitif (case-sensitif). Artinya huruf besar dan kecil dibedakan. Misalnya, variabel_Ku dan variabel_ku, keduanya adalah variabel yang berbeda.
4. Nama variabel tidak boleh menggunakan kata kunci yang sudah ada dalam python seperti if, while, for, dsb.

### Menghapus Variabel 
Ketika sebuah variabel tidak dibutuhkan lagi, maka kita bisa menghapusnya dengan fungsi `del()`.

contoh:
```python
nama = "CSSMoRa"
print(nama)
del(nama)
print(nama)
```
### Tipe data
Cara mengisi nilai variabel ditentukan dengan jenis datanya, misalkan untuk tipe data teks (string) maka harus diapit dengan tanda petik ("..."). Sedangkan untuk angka (integer) dan boolean tidak perlu diapit dengan tanda petik.

contoh:
```python
nama = "CSSMoRa ITS"
tahun = 2024
jarak = 108.23
```
Nanti Python akan seara otomatis mengenali tipe data apa yang tersimpan dalam sebuah variabel.

Untuk memeriksa tipe data pada suatu variabel, kita bisa menggunakan fungsi `type()`.

### Jenis-jenis Tipe Data
Secara umum, tipe data primitif dalam python dibagi menjadi tiga jenis:

1. Tipe data angka
2. Tipe data teks
3. Tipe data boolean

- Tipe Data Angka
Tipe data angka dibagi menjadi beberapa jenis lagi:

    + int (Integer): bilangan bulat, contoh 32, 22, 12, 10, dsb.
    + float: bilangan pecahan, contoh 1.3, 4.2, 22.3, dsb.

- Tipe Data Teks
Tipe data teks dibagi menjadi dua jenis lagi:

    + Char: Karakter, contoh 'R'.
    + String: Kumpulan karakter, contoh "aku lagi makan".

Penulisan tipe data teks harus diapit dengan tanda petik. Bisa menggunakan petik tunggal ('...'), ganda ("..."), dan tiga ('''...''' atau """...""").

- Tipe data boolean
Tipe data boolean adalah tipe data yang hanya memiliki dua nilai yaitu `True` dan `False` atau `0` dan `1`.

Penulisan `True` dan `False`, huruf pertamnya harus kapital dan tanpa tanda petik.

contoh:
```pyhton
belajar = True
malas = 0 # sebenarnya tipenya int, tapi bisa juga dianggap bool yaitu flase
```

berikut adalah contoh sederhana membuat program dengan menggunakan variabel dan tipe data.
```python
nama = "Hartono"
alamat = 'Mataram'
umur = 19
tinggi = 170.5
menikah = False
# mencetak isi variabel
print "Nama : ", nama
print "Alamat : ", alamat
print "Umur : ", umur
print "Tinggi : ", tinggi
```

### Konversi Tipe Data
Meskipun Python telah otomatis mendeteksi tipe data yang tersimpan dalam variabel, tapi ada kalanya kita perlu melakukan konversi tipe data.

Misalkan, pada contoh berikut ini:
```python
a = 10
b = 3
c = a / b
print(c)
```
Hasilnya akan menjadi 3, kenapa?

Karena tipe data-nya masih integer yang mana dalam integer angka dibelakang koma tidak akan dianggap

Agar bisa menghasilkan koma kita harus merubah tipe variabel a dan b menjadi bilangan pecahan (float) dulu, baru setelah itu dibagi.
```python
a = 10
b = 3
c = float(a) / float(b)
print(c)
```
Fungsi `float()` akan mengubah nilai a menjadi 10.0 dan b menjadi 3.0.

Fungsi-fungsi untuk mengubah tipe data:

1. `int()` untuk mengubah menjadi integer;
2. `long()` untuk mengubah menjadi integer panjang;
3. `float()` untuk mengubah menjadi float;
4. `bool()` untuk mengubah menjadi boolean;
5. `chr()` untuk mengubah menjadi karakter;
6. `str()` untuk mengubah menjadi string.
7. `bin()` untuk mengubah menjadi bilangan Biner.
8. `hex()` untuk mengubah menjadi bilangan Heksadesimal.
9. `oct()` untuk mengubah menjadi bilangan okta.

## Input dan Output
Input berasal dari kata in dan put dimana kita meletakkan sesuatu ke dalam atau bisa kita sebut dengan memasukkan. Input bertugas untuk memasukkan suatu data dimana data itu akan di proses oleh program.

Input dalam python juga berbeda tergantung dari tipe data dan juga versi dari python nya sendiri jika pada python 2 maka untuk tipe data integer atau biasa disebut sebagai angka maka kita dapat menggunakan input 
```python
angka1 = int(input("Masukkan angka pertama "))
angka2 = int(input("Masukkan angka kedua "))
```

jika kita memasukkan angka
```
1
2
```
maka nanti hasil yang dikeluarkan adalah
```
1 2
```
tetapi jika tipe data String atau biasa disebut kalimat maka dia harus menggunakan raw_input untuk mengambil data nya.

```python
nama = raw_input("Siapa nama kamu: ")
```
Berbeda jika kita menggunakan python versi 3 maka kita sudah bisa melakukan input data hanya dengan perintah input saja.
```python
nama = input("Siapa namamu? ")
```

jika kita memasukkan nama
```
vernon
```
maka nanti hasil nya akan mengeluarkan nama yang kita tuliskan.
```
vernon
```
Untuk output biasa kita sebut sebagai mengeluarkan. Output bertugas untuk menampilkan hasil dari proses yang dijalankan di program. Untuk output tidak memiliki perbedaan di python versi 2 maupun 3.
```python
angka1 = int(input("Masukkan angka pertama "))
angka2 = int(input("Masukkan angka kedua "))

hasil = angka1 + angka2

print ("Hasil dari penjumlahan kedua angka adalah ", hasil)
```
jika kita memasukkan angka
```
1
2
```
maka hasil output nya adalah 
```
Hasil dari penjumlahan kedua angka adalah 3
```


## Operator
Operator adalah simbol-simbol yang digunakan untuk menyatakan suatu operasi atau manipulasi data. Operator dalam python ada 6.

### Operator aritmatika

Operator ini paling sering digunakan dalam pemrograman untuk melakukan operasi dasar atau biasa disebut operasi aritmatika.

| Operator    | Simbol |
|-------------|--------|
| Penjumlahan |    +   |
| Pengurangan |    -   |
| Perkalian   |    *   |
| Pembagian   |    /   |
| Sisa Bagi   |    %   |
| Pemangkatan |   **   |

```python
angka1 = int(input("Masukkan angka pertama "))
angka2 = int(input("Masukkan angka kedua "))

hasil = angka1 + angka2

print ("Hasil dari penjumlahan kedua angka adalah ", hasil)

hasil = angka1 - angka2

print ("Hasil dari pengurangan kedua angka adalah ", hasil)

hasil = angka1 * angka2

print ("Hasil dari perkalian kedua angka adalah ", hasil)

hasil = angka1 / angka2

print ("Hasil dari pembagian kedua angka adalah ", hasil)

hasil = angka1 % angka2

print ("Hasil dari sisa bagi kedua angka adalah ", hasil)

hasil = angka1 ** angka2

print ("Hasil dari perpangkatan kedua angka adalah ", hasil)
```

jika kita melakukan input

```
100
5
```
maka hasil dari outputnya adalah

```
Hasil dari penjumlahan kedua angka adalah  105       
Hasil dari pengurangan kedua angka adalah  95        
Hasil dari perkalian kedua angka adalah  500
Hasil dari pembagian kedua angka adalah  20.0        
Hasil dari sisa bagi kedua angka adalah  0
Hasil dari perpangkatan kedua angka adalah  10000000000
```

### Operator Penugasan

Operator ini digunakan untuk menyimpan atau memberikan tugas operasi.



| Operator    | Simbol |
|-------------|--------|
| Pengisian   |    =   |
| Penjumlahan |    +=  |
| Pengurangan |    -=  |
| Perkalian   |    *=  |
| Pembagian   |    /=  |
| Sisa Bagi   |    %=  |
| Pemangkatan |   **=  |

contoh dari pengaplikasian operator diatas adalah

```python
angka1 = int(input("Masukkan angka pertama "))
angka1 += 5
print (angka1)
```
jika kita melakukan input

```
10
```
maka hasil outputnya adalah

```
15
```
operator tersebut dapat diartikan sebagai

```
angka1 = angka1 + 5
```
yang artinya operator tersebut mengubah nilai awal dari angka1

### Operator Pembanding

Operator ini digunakan untuk membandingkan data dengan menghasilkan nilai `TRUE` atau `FALSE`

| Operator                  | Simbol |
|---------------------------|--------|
| Lebih Besar               |    >   |
| Lebih Kecil               |    <   |
| Sama Dengan               |    ==  |
| Tidak Sama Dengan         |    !=  |
| Lebih Besar Sama Dengan   |    >=  |
| Lebih Kecil Sama Dengan   |    <=  |

Contoh dari penggunaan operator pembanding

```python
angka1 = int(input("Masukkan angka pertama "))
angka2 = int(input("Masukkan angka kedua "))

hasil = angka1 > angka2
print ("Apakah Angka pertama lebih besar dari Angka kedua? \n %r" % (hasil))

hasil = angka1 < angka2
print ("Apakah Angka pertama lebih besar dari Angka kedua? \n %r" % (hasil))

hasil = angka1 != angka2
print ("Apakah Angka pertama lebih besar dari Angka kedua? \n %r" % (hasil))
```
Input

```
10
2
```

Output

```
Apakah Angka pertama lebih besar dari Angka kedua?
 True
Apakah Angka pertama lebih besar dari Angka kedua?
 False
Apakah Angka pertama lebih besar dari Angka kedua?
 True
```


### Operator Logika

| Operator         | Simbol |
|------------------|--------|
| Logika AND       |   and  |
| Logika OR        |   or   |
| Negasi/Kebalikan |   not  |

Contoh dari penggunaan Operator Logika 

```python
logika1 = True
logika2 = False

hasil = logika1 and logika2
print("Apa hasil dari True AND False \n %r" % (hasil))

hasil = logika1 or logika2
print("Apa hasil dari True OR False \n %r" % (hasil))

hasil = not logika2
print("Apa hasil dari True NOT False \n %r" % (hasil))
```

Output

```
Apa hasil dari True AND False?
 False
Apa hasil dari True OR False?
 True
Apa hasil dari NOT False?
 True
```

### Operator Bitwise

Operator ini digunakan untuk melakukan operasi berdasarkan bilangan biner.

| Operator                  | Simbol |
|---------------------------|--------|
| AND                       |    &   |
| OR                        |    |   |
| XOR                       |    ^   |
| Negasi/kebalikan          |    ~   |
| Left Shift                |    <<  |
| Right Shift               |    >>  |

Contoh Penggunaan Operator dalam code

```python
angka1 = int(input("Masukkan angka pertama "))
angka2 = int(input("Masukkan angka kedua "))

hasil = angka1 & angka2
print("Hasil dari operasi AND adalah %s" %  (hasil))

hasil = angka1 | angka2
print("Hasil dari operasi OR adalah %s" %  (hasil))

hasil = angka1 ^ angka2
print("Hasil dari operasi XOR adalah %s" %  (hasil))

hasil = ~ angka2
print("Hasil dari operasi Negasi angka2 adalah %s" %  (hasil))

hasil = angka1 << angka2
print("Hasil dari operasi Left Shift adalah %s" %  (hasil))

hasil = angka1 >> angka2
print("Hasil dari operasi Right Shift adalah %s" %  (hasil))
```
jika kita melakukan input angka

```
70
52
```

Output dari code diatas

```
Hasil dari operasi AND adalah 4
Hasil dari operasi OR adalah 118
Hasil dari operasi XOR adalah 114
Hasil dari operasi Negasi angka2 adalah -53
Hasil dari operasi Left Shift adalah 315251973915934720
Hasil dari operasi Right Shift adalah 0
```


### Operator Ternary

Operator ini biasa digunakan seperti percabangan cara penggunaaannya  di bahasa pemrograman lain adalah dengan menggunakan tanda tanya `?` dan titik dua `:`. Sedangkan python tidak memiliki operator tenary oleh karena itu kita bisa menggunakan IF/ELSE


















