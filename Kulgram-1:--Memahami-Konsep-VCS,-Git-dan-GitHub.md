> Ini adalah materi yang disampaikan pada sesi Kulgram (Kuliah Telegram) di Kelas KCMI (Komunitas Coding Mum Indonesia) Newbie.
> Tanggal 31 Januari 2020

# Memahami Konsep Visual Control System (VCS), Git dan GitHub

# Daftar Isi
[1. Analogi Problem](https://github.com/wnitya2/codingmum_training/wiki/Kulgram-1%3A--Memahami-Konsep-VCS%2C-Git-dan-GitHub/_edit#1-problem-yang-umum-terjadi-jika-tidak-menggunakan-version-control-system-vcs)
<br/>
&ensp;[1.1. Revisi](https://github.com/wnitya2/codingmum_training/wiki/Kulgram-1%3A--Memahami-Konsep-VCS%2C-Git-dan-GitHub/_edit#1-problem-yang-umum-terjadi-jika-tidak-menggunakan-version-control-system-vcs)
<br/>
&ensp;[1.2. Kolaborasi](https://github.com/wnitya2/codingmum_training/wiki/Kulgram-1%3A--Memahami-Konsep-VCS%2C-Git-dan-GitHub/_edit#1-problem-yang-umum-terjadi-jika-tidak-menggunakan-version-control-system-vcs)
<br/>
[2. Berkenalan dengan Git dan GitHub](https://github.com/wnitya2/codingmum_training/wiki/Kulgram-1%3A--Memahami-Konsep-VCS%2C-Git-dan-GitHub/_edit#2-berkenalan-dengan-git-dan-github)
<br/>
&ensp;[2.1. Git](https://github.com/wnitya2/codingmum_training/wiki/Kulgram-1%3A--Memahami-Konsep-VCS%2C-Git-dan-GitHub/_edit#21-git)
<br/>
&ensp;[2.2. GitHub](https://github.com/wnitya2/codingmum_training/wiki/Kulgram-1%3A--Memahami-Konsep-VCS%2C-Git-dan-GitHub/_edit#22-github)
<br/>
&ensp;[2.3. Istilah-istilah seputar Git dan GitHub](https://github.com/wnitya2/codingmum_training/wiki/Kulgram-1%3A--Memahami-Konsep-VCS%2C-Git-dan-GitHub/_edit#23-istilah-istilah-seputar-git--github)
<br/>
[Tantangan](https://github.com/wnitya2/codingmum_training/wiki/Kulgram-1%3A--Memahami-Konsep-VCS%2C-Git-dan-GitHub/_edit#tantangan)

## 1. Problem yang umum terjadi jika tidak menggunakan Version Control System (VCS)
Sebelum masuk ke penjabaran mengenai konsep dan definisi Git dan VCS, untuk memudahkan, kita mulai dulu dengan masuk ke analogi masalah atau problemnya.

### 1.1. Problem Pertama: Revisi
Mungkin kita pernah mengalamai hal seperti ini; kita sedang membuat laporan dengan judul file 'LAPORAN-KEUANGAN.docx'. 
Dalam proses pengerjaan laporan tersebut, seringkali kita perlu untuk membuat beberapa kali revisi, dengan mengharuskan kita untuk tetap memiliki file-file versi sebelumnya (karena diperlukan untuk referensi)
Maka yang biasanya dilakukan adalah membuat file baru:
<img src="https://i.imgur.com/j5WHrLK.png=50x50" width="700" height="250"></img>

Ujung-ujungnya, hanya untuk satu laporan saja, file yang kita buat bisa sangaaat banyak sampai membuat bingung.

Diatas tadi adalah cara yang biasa kita lakukan secara manual untuk mengelola versi dari sebuah file. Dengan kata lain, cara kita mengontrol versi file belum dilakukan dengan baik.
Karena itulah, kita membutuhkan sebuah sistem yang dapat mempermudah dalam mengelola dan mengontrol versi-versi file.

Inilah mengapa kita menggunakan Version Control System (VCS). Dengan menggunakan VCS, tidak akan ada lagi file-file dengan aneka macam penamaan yang aneh-aneh tersebut. 

Dengan VCS, file yang kita simpan hanya satu saja yaitu:
'LAPORAN-KEUANGAN.docx'

tapi VCS akan menyimpan data revisi-revisi dari file sedemikian rupa sehingga kita bisa dengan mudah mengakses dan membandingkan tiap versi file yang berbeda.

<img src="https://i.imgur.com/ko7tFUM.png" width="700" height="300"></img>

### 1.2 Problem Kedua: Kolaborasi
Apakah pernah terbayangkan di dalam proses pembuatan sebuah website/project yang besar (contoh: facebook, twitter, gojek, dll) bagaimana cara orang-orang bekerja dan berkolabasi?
Untuk suatu halaman website saja, seringkali banyak programmer yang ikut mengerjakan. Padahal file yang diedit hanya satu (misal: index.html) tapi yang mengerjakan bisa 10 orang.

Misalnya di file index.html:
- Programmer A mengedit di baris ke 1
- Programmer B mengedit juga di baris ke 1
- Programmer C menambah image
- Programmer D menghapus baris ke 20

<img src="https://i.imgur.com/r3CrTQa.png"></img>

Perubahan-perubahan tersebut nantinya mesti digabungkan (di merge). Bagaimana caranya supaya tidak tumpang tindih satu sama lain dan proses kolaborasi ini berjalan dengan baik?
Tentunya kalau ditangani secara manual, prosesnya akan sangat merepotkan. 

Version Control System (VCS) dapat membantu memecahkan masalah kolaborasi ini. 
VCS memiliki informasi tentang hal-hal berikut:
- Kapan dan oleh siapa file dibuat
- Siapa yang mengubah/menghapus di baris tertentu dan kapan waktunya
- dst..
Sehingga proses kolaborasi bisa berjalan dengan baik

<img src="https://i.imgur.com/cg6S18R.png"></img>

## 2. Berkenalan Dengan Git dan GitHub

Git dan GitHub adalah 2 hal yang berbeda, dan ini kadang membuat bingung karena sering tertukar atau menganggap dua hal tersebut adalah sama, padahal berbeda.

### 2.1. Git
Git mulai dikembangkan pada tahun 2015 oleh Linus Torvalds (pendiri Linux) yang pada awalnya digunakan untuk menunjang pengembangan kernel Linux.
Git merupakan salah satu Version Control System. Git adalah VCS yang terdistribusi untuk mengelola perubahan file.

VCS banyak macamnya, salah satunya Git. Dan tentu saja selain Git, ada berbagai VCS yang lain seperti: Mercurial, TFS, Subversion, dll.

Jadi, Version Control System (VCS) adalah istilah besarnya, sedangkan Git adalah salah satu produk software/tool yang memiliki fitur-fitur sebagai Version Control System.

Note: Git adalah VCS yang terdistribusi, sedangkan beberapa VCS lain seperti Subversion adalah VCS yang terpusat (centralized).
Perbedaan antara VCS terdistribusi/tersebar (distributed) dan VCS yang terpusat (centralized) bisa dibaca di artikel yg akan saya bagikan nanti.

### 2.2. GitHub
Jika Git adalah sebuah tool atau alat untuk mengelola riwayat file, maka GitHub adalah layanan hosting untuk repositori Git.
Jadi mereka adalah hal yang berbeda. Git adalah alat, sedangkan GitHub adalah layanan web untuk menggunakan Git. 

Tanpa layanan GitHub, pada dasarnya kita harus mengoperasikan Git di local komputer kita menggunakan Command Line Interface (CLI), atau bisa juga menginstall aplikasi desktop Git.

Dengan adanya layangan Github yang berbasis web/cloud, maka akan lebih mumudahkan untuk berkolaborasi. Karena GitHub mempunyai fitur extra seperti project management, issue tracking, dan menyediakan wiki untuk dokumentasi.

<img src="https://i.imgur.com/i9XlkQy.png"></img>

### 2.3. Istilah-istilah seputar Git & GitHub

Moms, sebelumnya saya rekomendasikan untuk menyimak artikel dan video berikut:
* https://www.youtube.com/watch?v=lTMZxWMjXQU
* https://www.petanikode.com/git-untuk-pemula/
* https://git-scm.com/book/id/v2/Memulai-Tentang-Version-Control (untuk perbedaan VCS terpusat dan VCS terdistribusi)

istilah-istilah dalam Git:
- repository/repo: folder project berisi file-file atau source code
- commit: rekaman/snapshot dari repo setelah kita menyimpan perubahan-perubahan kita
- hash: penanda unik pada sebuah commit (berupa gabungan huruf dan nomor yang acak dan panjang)
- checkout: berpindah ke sebuah commit
- branch: cabang bebas dari sebuah commit
- merge: menggabungkan branch
- remote: sumber yang memiliki repo
- clone: mengambil repo dari remote
- push: mengirimkan commit
- pull: mengambil commit dari repo

Kalau masih bingung dengan istilah-istilah diatas, jangan kuatir moms. Nanti seiring kita coba praktek bersama, akan terbiasa jg karena sebenarnya tidak terlalu sulit kalau sudah dipraktekkan :)

## Tantangan
1. Membuat akun dan repository di github.com
* Nama repository boleh bebas (contoh: codingmum_training_git)
* Referensi: https://www.youtube.com/watch?v=Q3Id0DgcrXY

2. Melakukan commit untuk menambah/merubah file
* Buat file baru di repository, index.html
* Isi dari index.html bisa copy paste dari ini (atau kalau mau bikin sendiri juga boleh): https://github.com/wnitya2/codingmum_training/blob/master/index.html
* Edit isi dari index.html. Tak masalah kalau belum paham keseluruhan sintaksnya. Coba-coba saja edit isinya :D. Boleh tampilkan biodata sederhana

3. Mempublish website sendiri di GitHub Pages
* Referensi: https://www.youtube.com/watch?v=BA_c3bGQXlQ
* Infokan link github dan website yang telah di publish di Group KCMI Newbie

Have fun! Mari bermain2 di GitHub