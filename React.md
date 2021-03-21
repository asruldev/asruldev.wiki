[![React Badge](https://img.shields.io/badge/-React-61DBFB?style=for-the-badge&labelColor=black&logo=react&logoColor=61DBFB)](https://github.com/asruldev/asruldev/wiki/React)

Selamat siang teman-teman, saya ingin bercerita bahwa saya belajar react sudah lama sekali sejak 2018 tetapi react itu tidak berhenti saat itu juga beberapa kali terjadi update dan saya sudah sangat ketinggalan, maka dari itu hari ini (Minggu, 21 Maret 2020) saya akann belajar kembali framework **react**. Berharap saya masih dapat mengikutinya dengan baik karena react sudah lebih modern yang didalamnya telah ada hooks sehingga functional component sangat powerfull untuk digunakan. Semoga kita dapat mennikmati materi ini 🙏🏻

Pada tulisan ini saya tulis dari dasar, sehingga Anda tidak perlu khawatir untuk tidak dapat mengikutinya. 💯 

### Daftar Isi

- [x] Apa itu React
- [x] Install CRA
- [ ] React Component
- [ ] Value pada Component
- [ ] Style React
- [ ] Event Klik
- [ ] Hooks
- [ ] useState

### Apa itu React

React adalah library javascript yang digunakan untuk membuat website yang interaktif menggunakan _user interface_ dan menjadikannya sangat sederhana sebagai _single page application_ (SPA).
Saya sarankan sebelum mengikuti tulisan ini unntuk belajar HTML, CSS, dan Javascript dasarr terlebih dahulu, karena materi itu akan sangat membantu suksesnya untuk belajar react seperti saat membuat template dalam bentuk react component, memberi _style_, dan beberapa aksi atau logika.

### Install CRA

Ada banyak cara untuk membuat project react, tapi saya akan menggunakan create-react-app atau CRA yang merupakan tool cli untuk menggenerate project boilerplate dari react yang telah tersedia config babble dan webpack yang berfungsi untuk melakukan compile kode-kode react dan JSX nantinya saat production ke kode yang benar-benar javascript. Untuk menggunakan CRA, dibutuhkan nodejs yanng telah terinstall di komputer saya sarankan versinya diatas versi 6. 

Generate project CRA dengan perintah berikut pada terminal Anda 🚌

```bash
npx create-react-app my-web
```

Perhatikan gambar berikut.

![CRA](https://github.com/AsrulLove/img-db/blob/master/asruldev/cra.png?raw=true)

Setelah selesai maka akan didapatkan folder dengan nama **my-web** dan isinya merupakan boilerplate react start, perhatikan struktur folder hasil generate dari CRA.

![CRA struktur](https://github.com/AsrulLove/img-db/blob/master/asruldev/struktur-cra.png?raw=true)

Didalamnya terdapat folder node_modules, public, dan src. Folder tempat kerja yang akan kita gunakan adalah folder scr dengan diawali file index.js.
