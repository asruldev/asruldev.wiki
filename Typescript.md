[![Typescript Badge](https://img.shields.io/badge/-Typescript-007acc?style=for-the-badge&labelColor=black&logo=typescript&logoColor=007acc)](https://github.com/asruldev/asruldev/wiki/Typescript) 

Syukur Alhamdulillah, saya diajak pak [Astomo](https://wa.me/6285659249959) untuk mengisi materi Typescript di grub komunitas miliknya. Karena itulah kita akhirnya hari ini bisa belajar bersama.

<details>
<summary>✅ Episode 1 - Sabtu, 20 Maret 2021 @ 21:00 wib</summary>

**Link**: https://meet.google.com/npm-ozjz-gdm

**Materi**:

- [x] [Intro Sebelum ke Typescript](https://github.com/asruldev/asruldev/wiki/Typescript#intro-sebelum-ke-typescript)
- [x] [Install Typescript](https://github.com/asruldev/asruldev/wiki/Typescript#install-typescript)
- [x] [Ts Node](https://github.com/asruldev/asruldev/wiki/Typescript#ts-node)
- [x] [Tipe Data Typescript](https://github.com/asruldev/asruldev/wiki/Typescript#tipe-data)
- [x] [Array di Typescript](https://github.com/asruldev/asruldev/wiki/Typescript#array)
- [x] [Tuples](https://github.com/asruldev/asruldev/wiki/Typescript#tuples)


***

### Intro Sebelum ke Typescript

Sebelum berlarut ke Typescript mari kita sedikit mengulang pelajaran javascript karena typescript tidak terlepas dari pemahaman javascript, kalau kita cek ke web resmi [typescript](https://typescriptlang.org) maka akan banyak sekali javascript munncul karena typescript adalah superset dari javascript.

![Typescript Lang](https://github.com/AsrulLove/img-db/blob/master/asruldev/ts-web.png?raw=true)

Kode yang ada dii javascript akann tersedia pada typescript tapi bukan sebaliknya kode typescript belum tentu ada pada javascript.

:books: Cek materi javascript [disini](https://github.com/asruldev/asruldev/wiki/Javascript)

### Install Typescript

Typescript akan di_compile_ ke javascript, karena hal tersebut maka typescript bisa di jalankan (_runing_) setelah mendapatkann hasil _compil_. _Compiler_ tersebut dinamakan **Typesctipt Compiler** atau TSC. Cara install TSC adalah dengan perintah `npm install -g typescript`.

![Typescript compiler](https://github.com/AsrulLove/img-db/blob/master/asruldev/install-typescript.png?raw=true)

Saat melakukan install ada `-g` yang artinya install yang dilakukan bukan di project tapi di machine kita atau global pada sistem operasi tersebut.

Saat tulisan ini dibuat versi typescript adalah `4.2.3`, bisa dicek versinya jika sudah terinstal dengan perintah `tsc -v`. Perhatikan gambar berikut.

![tsc version](https://github.com/AsrulLove/img-db/blob/master/asruldev/tsc-v.png?raw=true) 

#### Hello World

Setelah Typescript sudah terinstall, saatya melakukan ritual pertama yaitu ritual **Hello World!** (ini kebiasaan enntah sejak kapan, tapi yasudahlah).

Buat folder dengan nama **belajar-ts** (bebas sih sebenarnya)
Buat file dengan nama index.ts lalu tulis kode program didalamnya

```typescript
console.log('Hello world!')
```

Jalankan dengan perintah berikut di terminal sesuai letak file

```bash
tsc index.ts
```

Secara otomatis typescript akan mennghasilkan file javascript yang siap untuk dijalakan dengan perinntah berikut.

```bash
node index.js
```

Lebih jelasnya perhatikan gambar berikut.

![TSC Hello World](https://github.com/AsrulLove/img-db/blob/master/asruldev/tsc-compiler.png?raw=true)


[💻](https://www.typescriptlang.org/play?#code/MYewdgziA2CmB00QHMAUBGADJglEA) Coding time >>>>>>

### TS Node

TS Node adalah tools yang digunakan untuk tahap development agar kode `.ts` tidak perlu di compile dapat dijalankan secara langsung. Cara install TS Node seperti berikut:

```bash
npm install -g ts-node
```

Lalu cara gunakannya dengan perintah berikut:

```bash
ts-node <file.ts>
```

Selengkapnya cek di [sini](https://www.npmjs.com/package/ts-node)

### Tipe Data

Javascript adalah berupa _dynamically-typed languages_ atau bisa dikatakan bahasa pemrograman yang tidak mengutamakan tipe data. Tidak perlu mendeklarasikan jenis tipe data dari suatu variabel setiap saat. Tipe data akan dideklarasikan secara otomatis diawal program dijalankan. Dengan kata lain memungkinkan untuk menggunakan nama peubah yang sama dengan jenis data yang berbeda. Tetapi pada typescript jenis tipe data itu sangat penting.

Kode Javascript
```js
let foo = 42;        // foo saat ini adalah angka
foo = 'bar';         // foo saat ini adalah string
foo = true;          // foo saat ini adalah boolean
```


Kode Typescript
```ts
let foo = 42;        // foo saat ini adalah angka
foo = 'bar';         // dapat pesan error: Type 'string' is not assignable to type 'number'
foo = true;          // dapat pesan error: Type 'boolean' is not assignable to type 'number'
```

Pada typescript variable yang tidak diberi nilai sejak awal maka harus diberi jenis tipe data seperti berikut.

```ts
let language: string = 'TypeScript';
```

[💻](https://www.typescriptlang.org/play?#code/MYewdgziA2CmB00QHMAUBGADJglEA) Coding time >>>>>>

***


Mari kita lihat tipe data pada javascript dan typescript pada tabel berikut.

**Tipe Data Primitif**

| No. |Javascript |Typescript|Keterangan                     |
|:---:|-----------|----------|-------------------------------|
| 1   | undefined | undefined|typeof instance === "undefined"|
| 2   | boolean   | boolean  |typeof instance === "boolean"  |
| 3   | number    | number   |typeof instance === "number"   |
| 4   | string    | string   |typeof instance === "string"   |
| 5   | bigint    | bigint   |typeof instance === "bigint"   |
| 6   | symbol    | symbol   |typeof instance === "symbol"   |

**Tipe Data Struktural**
Tipe data 2 yaitu:
1. Object
2. Function

**Tipe Data Struktural tapi Primitif**
`null` adalah tipe data jika dicek tipenya berupa object tapi merupakan tipe primitif, ini merupakan bug yang telah terjadi dari awal javascript yang dibiarkan begitu saja karena jika diubah akan memakann banyak waktu karena akan sangat banyak yang harus dikerjakan.
Lebih lanjut [baca disini](https://qastack.id/programming/18808226/why-is-typeof-null-object)

**Tipe Data tambahan Typescript**
* any
* union
* intersection
* enum
* void
* advance

Referensi 📚 
- [Tipe data Javascript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)
- [Tipe data Typescript](https://www.typescriptlang.org/docs/handbook/basic-types.html)
 
### Array
Pada array typescript ada 2 cara untuk menentukan array, yaitu:  

**Array<T>**, dengan tambahan type yang bisa didefinisikan ulang untuk tipe data yang akan disimpan pada array tersebut, contohnya:

```ts
let students: Array<string>
students = ['Asrul Harahap', 'Anis Fikriyyah', 'Ghazalla Tisha']
```

Menambahkan []ke tipe elemen array yang diharapkan. Misalnya, jika ingin mengetik array yang memiliki banyak nilai angka, Anda dapat melakukannya seperti ini:

```ts
let numbers: number[]
numbers = [2, 3, 5, 7, 11]
```

[💻](https://www.typescriptlang.org/play?#code/MYewdgziA2CmB00QHMAUBGADJglEA) Coding time >>>>>>

***

### Tuples
Tuple adalah array dengan jumlah elemen tertentu. Salah satu kasus penggunaan umum untuk ini adalah menyimpan koordinat 2D dalam format [x, y]. 

```ts
const position: [number, number] = [19287, 24987];
```

Jika Anda mencoba meneruskan lebih sedikit, atau lebih, dari jumlah elemen yang diharapkan tuple, TypeScript akan menampilkan error.

[💻](https://www.typescriptlang.org/play?#code/MYewdgziA2CmB00QHMAUBGADJglEA) Coding time >>>>>>

***
</details>


✅ Episode 2 - Sabtu, 27 Maret 2021 @ 21:00 wib

**Link**: https://meet.google.com/npm-ozjz-gdm

**Materi**:

- [x] [Tipe Object](https://github.com/asruldev/asruldev/wiki/Typescript#tipe-object)
- [x] [Tipe Enum](https://github.com/asruldev/asruldev/wiki/Typescript#tipe-enum)
- [x] [Tipe Union](https://github.com/asruldev/asruldev/wiki/Typescript#tipe-union)
- [x] [Tipe Function](https://github.com/asruldev/asruldev/wiki/Typescript#tipe-function)
- [x] [Tipe Never](https://github.com/asruldev/asruldev/wiki/Typescript#tipe-never)


***

### Tipe Object

Pada javascript/typescript cara mendasarkan untuk mengelompokkan dan menyebarkan data adalah dengan melalui object.

```ts
type Person = {
  name: string;
  age: number;
  role: number;
  location?: [number, number];
}

const person1: Person = {
  name: 'Asrul Harahap',
  age: 18,
  role: 5,
}

const person2: Person = {
  name: 'Anis Fikriyyah',
  age: 17,
  role: 100,
  location: [10.829,  -12.00243]
}
```
[💻](https://www.typescriptlang.org/play?#code/MYewdgziA2CmB00QHMAUBGADJglEA) Coding time >>>>>>

***

### Tipe Enum

Enum adalah salah satu dari sedikit fitur yang dimiliki TypeScript yang bukan merupakan ekstensi tipe dari JavaScript.

Enum memungkinkan developer untuk mendefinisikan satu set konstanta. Menggunakan enum bisa memudahkan untuk mendokumentasikan maksud, atau membuat sekumpulan kasus yang berbeda.

```ts
enum Role {
  ADMIN,
  AUTHOR,
  READ_ONLY,
}

type Person = {
  name: string;
  age: number;
  role: Role;
  location?: [number, number];
};

const person1: Person = {
  name: 'Asrul Harahap',
  age: 18,
  role: Role.ADMIN,
}
```

[💻](https://www.typescriptlang.org/play?#code/MYewdgziA2CmB00QHMAUBGADJglEA) Coding time >>>>>>

***

### Tipe Union

TypeScript memungkinkan untuk menggunakan lebih dari satu tipe data untuk variabel atau parameter pada fungsi. Itulah mengapa disebut dengan **union**. Untuk melakukan ini gunnakan karakter pipe ( `|` ) untuk memisahkan tipe data pertama dan selanjutnya.

```typescript
function checkCode(code: string | number) {
  if(typeof(code) === 'number') {
    console.log('Kode berupa number.')
  } else if(typeof(code) === 'string') {
    console.log('Kode berupa string.')
  }
}

checkCode(123)
checkCode("ASRUL")
```

Dari contoh tersebut kita tahu bahwa parameter yang dapat dikirimkan hanya berupa string atau number saja.

[💻](https://www.typescriptlang.org/play?#code/MYewdgziA2CmB00QHMAUBGADJglEA) Coding time >>>>>>

***


### Tipe Function

Function yang hanya melakukan eksekusi tanpa balikan dapat menggunakan `void` dan jika ada data yanng dikembalikan atau di return maka dapat disesuiaikan tipenya.

```typescript
function sayHello(name: string): void {
  console.log("Helo, " + name)
}

function add(num1: nnumber, num2: number): nnumber {
  return num1 + num2
}
```

Jika mendeklarasikan variable yang digunakan nantinya dalam bentuk Function maka dapat ditulis seperhi berikut.

```
let pejumlahan: Function
penjumlahan = add
console.log(penjumlahan(1, 8))
```

atau bisa juga seperi berikut

```typescript
let jumlahkan = (a: number, b: number) => number
jumlahkan = add
```


[💻](https://www.typescriptlang.org/play?#code/MYewdgziA2CmB00QHMAUBGADJglEA) Coding time >>>>>>

***

### Tipe Never

TypeScript memperkenalkan tipe baru yaitu `never`, yang menunjukkan nilai yang tidak akan pernah terjadi.

Jenis tidak pernah digunakan saat yakin bahwa sesuatu tidak akan pernah terjadi. Misalnya, saat menulis fungsi yang tidak akan kembali ke titik akhirnya atau selalu memunculkan pengecualian.

```typescript
function generateError(message: string, code: number): never {
  throw {message, errCode: code}
}
```

[💻](https://www.typescriptlang.org/play?#code/MYewdgziA2CmB00QHMAUBGADJglEA) Coding time >>>>>>

***
