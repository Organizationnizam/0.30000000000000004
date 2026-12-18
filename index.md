---
layout: home
---

# Matematika Titik Mengambang

Bahasa pemrograman Anda tidak rusak, melainkan melakukan perhitungan floating point. Komputer hanya dapat menyimpan bilangan bulat secara bawaan, jadi mereka membutuhkan cara untuk merepresentasikan bilangan desimal.
Representasi ini tidak sepenuhnya akurat,
`0.1 + 0.2 != 0.3`.

## Mengapa ini terjadi?

Sebenarnya ini cukup menarik. Ketika Anda memiliki sistem base-10 (seperti sistem kita), sistem tersebut hanya dapat menyatakan pecahan yang menggunakan faktor prima dari basisnya. Faktor prima dari 10 adalah 2 dan 5. Jadi 1/2, 1/4, 1/5, 1/8 dan 1/10 semuanya dapat dinyatakan dengan jelas karena penyebutnya menggunakan faktor prima 10. Sebaliknya, 1/3, 1/6, 1/7, dan 1/9 semuanya merupakan desimal berulang karena penyebutnya menggunakan faktor prima.

Dalam biner (or base-2), Satu-satunya faktor prima adalah 2, jadi Anda hanya dapat menyatakan pecahan yang penyebutnya hanya memiliki 2 sebagai faktor prima. Dalam biner, 1/2, 1/4, 1/8 semuanya akan dinyatakan dengan jelas sebagai desimal, sedangkan 1/5 atau  So 0.1 and 0.2 (1/10 and 1/5), sementara desimal bersih
dalam sebuah sistem base-10, adalah desimal berulang dalam sistem base-2 komputer
menggunakan. Saat Anda melakukan perhitungan matematika pada desimal berulang ini, Anda akan mendapatkan
sisa yang terbawa saat Anda mengkonversi nilai komputer base-2 (biner)
mengubah angka menjadi format yang lebih mudah dibaca manusia base-10 perwakilan.

Berikut beberapa contoh pengiriman `.1 + .2` ke output standar dalam berbagai
bahasa.

Baca selengkapnya:  
- [Wikipedia Bahasa Indonesia](https://id.wikipedia.org/wiki/Aritmetika_titik_kambang)
- [IEEE 754](https://standards.ieee.org/standard/754-2008.html)
- [Stack Overflow](http://stackoverflow.com/questions/588004/is-javascripts-math-broken/588014)
- [What Every Computer Scientist Should Know About Floating-Point
  Arithmetic](http://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)
