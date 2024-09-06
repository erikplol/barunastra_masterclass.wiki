## Daftar Isi

- [Pengertian](#pengertian)
- [Pedefinisian](#pendefinisian)
- [Parameter](#parameter)
- [Return](#return)
- [Scope](#scope)
- [Rekursif](#rekursif)
- [Lambda](#lambda)

# Pengenalan
Fungsi adalah sebuah kumpulan statement untuk melakukan tugas spesifik, yang bisa membutuhkan input ataupun tidak, untuk menghasilkan output yang sesuai.

Secara umum, fungsi dibedakan menjadi dua, yakni fungsi Standard Library dan fungsi yang dibuat pengguna. Fungsi Standard Library adalah fungsi bawaan yang telah disertakan dalam library standar, misal fungsi print() dan input() yang ada di library dasar python. Sedangkan fungsi yang dibuat oleh pengguna (user-defined) adalah fungsi yang sengaja dibuat oleh pengguna untuk memenuhi keperluan pengguna dalam membuat program.

Pada pembuatan program yang kompleks dan memiliki banyak fitur, kita diharuskan menggunakan fungsi karena banyak yang harus ditulis dan kode akan menjadi sulit dibaca dan dirawat (maintenance). Dengan fungsi, kita dapat memecah program besar menjadi sub program yang lebih sederhana. Fungsi juga bisa digunakan ketika ingin menjalankan serangkaian perintah secara berulang kali, terkadang dengan input yang berbeda, dengan tujuan tidak mengulang penulisan kode berkali-kali, serta apabila nantinya program mengalami bug akan mempermudah proses perbaikan.

# Pendefinisian
Sebelum fungsi dapat digunakan dan bisa dipanggil, perlu dilakukan pendefinisan terlebih dahulu. Pendefinisian ditujukan untuk mendefinisikan apa yang fungsi tersebut lakukan ketika fungsi tersebut dipanggil.

Fungsi pada Python, dibuat dengan kata kunci `def` kemudian diikuti dengan nama fungsinya dengan format seperti ini
```python
def nama_fungsi():
    [statement_1]
    [statement_2]
    ...
    ...
```

kemudian jika kita ingin menggunakannya kita cukup memanggil nama fungsi yang disertai dengan `()`, kita bisa memanggilnya sebanyak yang kita inginkan
contoh jika kita ingin memanggil suatu fungsi sebanyak tiga kali:
```python
def contoh_fungsi():
    print("Halo ini contoh fungsi")

contoh_fungsi()
contoh_fungsi()
contoh_fungsi()
```

# Parameter
Parameter adalah variabel yang menampung nilai untuk diproses di dalam fungsi. Parameter pada fungsi bersifat layaknya input yang diberikan kepada sebuah fungsi. Jumlah parameter pada sebuah fungsi bisa dibuat sebanyak-banyaknya sesuai kebutuhan.

format penulisan fungsi menggunakan parameter adalah seperti berikut
```python
def nama_fungsi(parameter_1, paramater_2, ...):
    [statement_1]
    [statement_2]
    ...
    ...
```

Untuk memanggil fungsi yang memiliki parameter maka di dalam tanda `()` dituliskan nilai/variabel/objek untuk dijadikan parameter yang kita sebut dengan argumen dan tiap argumen dipisahkan dengan tanda koma (`,`). Argumen-argumen yang dimasukkan harus sesuai dengan tipe data parameter fungsinya.
contoh:
```python
def luas_segitiga(alas, tinggi):
    luas = (alas * tinggi) / 2
    print("Luas segitiga: ", luas);

luas_segitiga(4, 6)
```
# Return
Fungsi yang tidak mengembalikan nilai biasanya disebut dengan prosedur. Namun, kadang kita butuh hasil proses dari fungsi untuk digunakan pada proses berikutnya. Maka fungsi harus mengembalikan nilai dari hasil pemrosesannya. Cara mengembalikan nilai adalah menggunakan kata kunci `return` lalu diikuti dengan nilai atau variabel yang akan dikembalikan.

format penulisan fungsi yang mengembalikan nilai
```python
def nama_fungsi(parameter_1, parameter_2, ...)
    [statement_1]
    [statement_2]
    ...
    ...
    return [nilai/variabel]
```

contoh:
```python
def luas_persegi(sisi):
    return (sisi * sisi)

def volume_kubus(sisi):
    volume = luas_persegi(sisi) * sisi
    return volume

print("Volume Kubus: ", volume_kubus(5));
```
Pada contoh di atas, kita melakukan pemanggilan fungsi `luas_persegi()` untuk menghitung volume persegi yang kemudian kita panggil pada fungsi `print()`

# Scope
Saat kita menggunakan fungsi, maka kita juga harus mengetahui yang namanya variabel Global dan Lokal.
Variabel Global adalah variabel yang bisa diakses dari semua fungsi, sedangkan variabel lokal hanya bisa diakses di dalam fungsi tempat ia berada saja.

Pada Python, urutan pengaksesan variabel (scope) dikenal dengan sebutan LGB (Local, Global, dan Build-in). Jadi program python mulai mencari vairabel lokal terlebih dahulu, kalau ada maka itu yang digunakan. Tapi kalau tidak ada, pencarian terus ke Global, dan Build-in. Variabel Build-in adalah variabel yang sudah ada di dalam Python.

Contoh program:
```python
# membuat variabel global
nama = "Aurora"
role = "Mage"

def hero():
    # ini variabel lokal
    nama = "Balmon"
    role = "Fighter"
    # mengakses variabel lokal
    print("Nama: ", nama)
    print("Versi: ", role)


# mengakses variabel global
print("Nama: ", nama)
print("Versi: ", role)

# memanggil fungsi hero()
hero()
```
Variabel nama yang berada di dalam fungsi hero() adalah variabel lokal. Jadi, saat kita memanggil fungsi hero() maka nilai yang akan tampil adalah nilai yang ada di dalam fungsi hero().

Kenapa tidak tampil yang global? 

Karena Python mulai mencari dari lokal, ke global, dan build-in. Kalau di tiga tempat itu tidak ditemukan, maka biasanya akan terjadi `NameError` atau `variabel tidak ditemukan`.

# Rekursif
Rekursi merujuk kepada definisi suatu hal yang dilakukan secara berulang-ulang.

![rekursif](https://github.com/Sirund/materi_python/assets/120204570/7054d281-800e-41f0-b723-8d346bfe9cdd)

Gambar diatas juga merupakan salah satu representasi definisi dari rekursi. Di dalam dunia pemrograman istilah rekursi digunakan untuk menggambarkan fungsi yang bersifat rekursif. Fungsi yang bersifat rekursif adalah fungsi yang memanggil dirinya sendiri didalam fungsi tersebut. 

Perhatikan contoh program rekusif sederhana dibawah
```python 
def fungsiRekursif():
    print("Hello, ini fungsi rekursif")
    fungsiRekursif()

fungsiRekursif()
```
Program diatas akan terus mencetak tanpa henti karena fungsi tersebut tidak tahu kapan dirinya harus berhenti untuk memanggil dirinya sendiri. Karena dari itu kita perlu base case pada sebuah fungsi rekursif.

Base Case adalah sebuah kasus atau kondisi yang kita berikan kepada sebuah fungsi rekursif untuk berhenti memanggil dirinya lagi atau disebut juga terminating condition.

Recursive Case adalah kasus dimana sebuah fungsi diharuskan untuk memanggil dirinya sendiri, dalam kata lain sebuah fungsi tersebut belum mencapai base case-nya.

contohnya dalam kasus perpangkatan, a pangkat b berarti a akan dikali dengan a sebanyak b kali. Dalam rekursif bisa dibilang kalau a akan dikali dengan a sampai b menjadi 0 dengan b berkurang 1 setiap a dikalikan. Maka base case-nya adalah `b = 0` dengan recursive case-nya adalah `a * pangkat(a, b-1)`. Berikut ini adalah program lengkapnya
```python
def pangkat(a, b):
    if b == 0:
        return 1
    return (a * pangkat(a, b - 1))

print("2 pangkat 3 =", pangkat(2, 3))
```

# Lambda
Lambda expression dalam Python adalah cara singkat untuk membuat fungsi kecil yang dapat digunakan tanpa harus mendefinisikan fungsi secara terpisah dengan kata kunci `def`. Berkat lambda, kita bisa membuat fungsi tanpa nama atau dikenal juga dengan __anonymous function__.

Lambda expression sering digunakan saat kita hanya membutuhkan fungsi sederhana dan tidak ingin menulis definisi fungsi yang lengkap. Ini sangat berguna saat kita ingin menggunakan fungsi sebagai argumen ke fungsi lain atau saat kita ingin membuat fungsi sederhana secara langsung tanpa mendefinisikannya secara terpisah.

format penulisan lambda expression
```python
lambda parameter : [statemennt]
```
Lambda bisa memiliki lebih dari satu argumen atau parameter, tapi hanya bisa memiliki satu ekspresi atau isi.

contoh program
```python
salam = lambda nama: print(f"Halo {nama}") 

salam("Dunia")
salam("Semuanya")
salam("Pak Ustadz")
```

Karena `lambda` adalah anonymous function, ia akan bebas menggunakan nama apa saja. Dengan kata lain, fungsi lambda bisa disimpan di variabel mana pun.

contoh jika kita memasukka `lambda` dalam variabel
```python
greeting = lambda name: print(f"Hello, {name}")
sapa = greeting
greeting("Andi")
sapa("Neli")
```

Kelebihan fungsi lambda dibandingkan def adalah bisa kita eksekusi langsung dan hasilnya bisa langsung disimpan dalam suatu variabel.
```python
print((lambda x,y: x**2 + y**2)(4,6))

hasil = (lambda x,y: x**2 + y**2)(4,6)
print(hasil)
```
Tanda kurung yang mengapit fungsi lambda artinya kita akan langsung mengeksekusi fungsi tersebut. Lalu kurung berikutnya akan berisi parameter.

Angka 4 dan 6 adalah parameter x dan y yang akan diberikan kepada fungsi lambda. Maka kita akan langsung mendapatkan hasilnya, yakni: 4**2 + 6**2 = 52.