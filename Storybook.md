Storybook adalah tool yang digunakan unntuk melakukan dokumentasi terhadap komponen-komponen untuk front end, sehingga ketika bekerja tim dapat dengan mudah menyesuaikan diri tanpa harus bolak-balik bertanya yang akhirnya mendapatkan waktu yang singkat dalam mengerjakan tugas.

### Install React

Agar mempersingkat tulisan ini saya tidak benar-benar membangun web dengan React dari dasar tapi menggunakan bantuan tool yang namanya CRA yang saya rasa ini cukup untuk starter kit atau bilerplate web menggunakan react. Berikut cara membuat project dan install react.

```
npx create-react-app sb-asrul
```

Setelah berhasil selanjjutnya silahkan masuk ke direktory **sb-asrul** dan uji dengann `npx start`.

### Install Storybook

Cara install stroryboook, pastikan terminal telah berada pada posisi di dalam folder `sb-asrul` (sesuaikan dengan milikmu). Kemudian ketikkan perinntah berikut.

```
npx -p @storybook/cli sb init
```

Tunggu hingga selesai, jika sudah selesai maka dapat di uji dengan cara:

```
npx run storybook
```