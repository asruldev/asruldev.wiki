Storybook adalah tool yang digunakan unntuk melakukan dokumentasi terhadap komponen-komponen untuk front end, sehingga ketika bekerja tim dapat dengan mudah menyesuaikan diri tanpa harus bolak-balik bertanya yang akhirnya mendapatkan waktu yang singkat dalam mengerjakan tugas.

### Install React

Agar mempersingkat tulisan ini saya tidak benar-benar membangun web dengan React dari dasar tapi menggunakan bantuan tool yang namanya CRA yang saya rasa ini cukup untuk starter kit atau bilerplate web menggunakan react. Berikut cara membuat project dan install react.

```
npx create-react-app sb-asrul
```

Setelah berhasil selanjjutnya silahkan masuk ke direktory **sb-asrul** dan uji dengann `npm start`.

### Install Storybook

Cara install stroryboook, pastikan terminal telah berada pada posisi di dalam folder `sb-asrul` (sesuaikan dengan milikmu). Kemudian ketikkan perinntah berikut.

```
npx -p @storybook/cli sb init
```

Tunggu hingga selesai, jika sudah selesai maka dapat di uji dengan cara:

```
npm run storybook
```

Instalasi telah berhasil, maka setiap file dengan akhiran `*.stories.js` akan ditampilkan di halaman storybook. Untuk panduann penulisan dokumentasi component di storybook bisa membaca [ini](https://storybook.js.org/) dan telah disediakan beberapa contoh oleh storybook saat berhasil diinstall pada folder `src/stories/*`. Thanks 👍🏻 