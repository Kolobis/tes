# Tugas Textual
## Rizky Kharisma - rzky.kharisma@gmail.com - 0858 7646 9115
---
### 1. Pseudocode & Flowchart : Cara mengoperasikan sepeda onthel/kayuh

**Pseudocode:**
```
Start
    Periksa Kondisi Sepeda (rem, pedal, stang, sadel)
    If kondisi baik :
        Duduk di sadel
        Letakan kaki di pedal
        Letakan tangan di stang
        Loop :
            Kayuh pedal secara bergantian
            jaga keseimbangan
            arahkan stang sesuai jalan
            if ingin berhenti ?:
                kaki berhenti mengayuh
                gunakan rem
            Else :
                lanjut kayuh pedal
            
    Else :
        Perbaiki sepeda sebelum digunakan
Stop
```

**Flowchart**
```mermaid
flowchart TD
    A([Start]) --> B[Periksa kondisi sepeda]
    B --> C{Kondisi baik?}
    C -- No --> D[Perbaiki sepeda]
    D --> E([Stop])
    C -- Yes --> F[Duduk di sadel]
    F --> G[Letakkan kaki pada pedal]
    G --> H[Tangan memegang setang]
    H --> I[[Loop: Kayuh pedal bergantian]]
    I --> J[Jaga keseimbangan]
    J --> K[Arahkan setang]
    K --> L{Ingin berhenti?}
    L -- No --> I
    L -- Yes --> M[kaki berhenti mengayuh]
    M -->N[Gunakan rem ]
    N --> E([

Stop])
```
---

### 2. Pseudocode algoritma menghitung luas kulit dari bentuk tabung

Formula luas kulit tabung :  

$$
L =  2\pi r (r+t)
$$
``
note
``
>L = Luas Kulit
>r = rusuk
>t = tinggi


**Pseudocode:**
```
Start
  Input r
  Input t
  luas = (2 * pi * r * (r + t)
  Output luas
Stop
```
---
### 3. Ubah kode ke pseudocode
```
Start
  Input jumlah_deret (n)
  Tampilkan "Deret Fibonacci hingga n adalah:"

  Definisi fungsi Fibonacci(x):
      Jika x <= 1:
          return x
      else:
          return Fibonacci(x-1) + Fibonacci(x-2)

   Loop 
   Untuk i dari 0 hingga n-1 lakukan:
      hitung = Fibonacci(i)
      tampilkan hitung

Stop
```
