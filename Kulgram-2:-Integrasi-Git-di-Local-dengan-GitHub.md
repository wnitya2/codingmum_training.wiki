# Integrasi Git di local komputer dan GitHub repo di internet

Yang dibutuhkan:
- GitHub Desktop (~ 90MB)

## 1. Setup GitHub Desktop di local komputer

#### 1.1. Download GitHub Desktop
https://desktop.github.com/
<br/><br/>
![](https://i.imgur.com/yMuuzu2.png)
### 1.2. Install GitHub Desktop
Dengan menginstall GitHub Desktop, maka program Git juga otomatis terinstall.
Ikuti langkah-langkah instalasi. Setelah sukses diinstal, halaman depan GitHub Desktop akan terlihat seperti ini
<br/> 
<img src="https://i.imgur.com/DMYiM7b.png"></img>
### 1.3. Sign In dengan akun GitHub.
Pilih: File > Options > Accounts > Sign in <br/>
Login dengan akun GitHub yang sudah dibuat sebelumnya. <br/>
Ini akan mengintegrasi GitHub Desktop dengan repository GitHub kita di cloud
<br/><br/>
<img src="https://i.imgur.com/xp96zdD.png"></img>

## 2. Meng-clone repo dari GitHub ke local komputer

### 2.1. Siapkan folder di local komputer 
Buatlah folder di local komputer yang nantinya akan menjadi tempat untuk menaruh repo dari github
<br/>Contohnya, di _d:/CodingMum_
<br/><img src="https://i.imgur.com/1IOeDvj.png"></img>
### 2.2. Copy url repo yang akan di clone
Buka halaman repository yang sebelumnya kita buat di github.com
<br/> Pilih Clone or download > Clone with HTTPS
<br/> Copy URL link nya
<img src="https://i.imgur.com/3m2Otip.png"></img> 
### 2.3. Clone repo di cloud
Pilih _Clone Repository from the internet_
<br/>Pilih Tab _URL_
<br/>Isikan URL link repo git, dan path local folder yang sudah disiapkan
<br/>Klik _Clone_
<br/><img src="https://i.imgur.com/t52hWu4.png">
<br/>Setelah proses clone berhasil, maka artinya kita berhasil menduplikasi repo dari github.com di internet ke local komputer kita. Selamat!
<br/>Maka tampilan di GitHub Desktop akan seperti ini. Secara default, kita akan masuk ke _master_ branch
<br/><img src="https://i.imgur.com/zYtw41w.png"></img>
<br/>Sekarang cek local folder yang sebelumnya disiapkan (pada contoh ini _d:/CodingMum_)
<br/>Local folder tersebut akan berisi file-file yang berhasil kita copy dari repo github.
<br/>Terlihat ada folder tersembunyi _.git_ Ini menandakan bahwa directory _d:/CodingMum/codingmum_training_ adalah folder yang berupa repo git di local
<br/><img src="https://i.imgur.com/tDeQNuA.png"></img>

## 3. Push dari local komputer ke repo github
Bisa lihat tutorialnya di video ini<br/>
https://www.youtube.com/watch?v=u0Mo3QL5pAs&feature=youtu.be

## 4. Membuat Branch dan PR (Pull Request)
Bisa lihat tutorialnya di video ini<br/>
https://www.youtube.com/watch?v=NDdyiCKX4wI&feature=youtu.be