Hanya ada dua method static yang bisa digunakan untuk memformat object, yaitu `format` untuk memformat satu object dan `formatMany` untuk memformat banyak object sekaligus. Jika ingin memformat object yang sama berulang kali, sangat disarankan menggunakan fungsi `formatMany` untuk meminimalisir proses pengulangan yang mungkin akan selalu sama antar masing-masing object.

## format($name, $object[, $fetch=false])

Memformat satu object saja dan mengembalikan object setelah diformat sesuai dengan kententuan konfigurasi format.

```php
/**
 * @param string $name Nama format sesuai dengan yang dibuat di konfigurasi formatter
 * @param object $object Object yang ingin diformat.
 * @param boolean|array $fetch Opsi untuk mengisi kolom yang datanya disimpan
 *    di suatu tabel.
 * @return object hasil format object.
 */

$object = Model::get(10, false);
if($object){
    $object = Formatter::format('name', $object);
    // atau
    $object = Formatter::format('name', $object, true);
    // atau
    $object = Formatter::format('name', $object, ['user'=>true, 'categories'=>['user'=>true]]);
}
```

## formatMany($name, $objects[, $askey=false[, $fetch=false]]);

Adalah fungsi untuk memformat beberapa object sekaligus. Ini adalah fungsi yang sebaiknya digunakan jika akan memformat beberapa object dengan type yang sama berulang kali. Fungsi ini menerima array object sebagai parameter kedua, dan akan mengembalikan array object begitu object selesai diformat.

```php
/**
 * @param string $name Nama format sesuai dengan yang dibuat di konfigurasi formatter
 * @param array $objects Daftar object yang ingin diformat.
 * @param boolean|string $askey Opsi untuk men-set suatu properti object menjadi array key.
 * @param boolean|array $fetch Opsi untuk mengisi kolom yang datanya disimpan.
 *    di suatu tabel.
 * @return array hasil format object.
 */

$objects = Model::get([10,11]);
if($objects){
    $objects = Formatter::format('name', $objects);
    // atau
    $objects = Formatter::format('name', $objects, 'id');
    // atau
    $objects = Formatter::format('name', $objects, 'id', true);
    // atau
    $objects = Formatter::format('name', $objects, 'id', ['user'=>true, 'categories'=>['user'=>true]]);
}
```

## Parameter $fetch

Parameter ini menerima data dalam format boolean `true`/`false` atau array yang mendefinisikan semua fields format type.

Jika nilai parameter ini `false`, maka tidak ada eksternal data yang diambil dari tabel lain. Yang artinya, formatter dengan type `chain`, `object`, dan `partial` tidak akan di proses.

Jika nilai parameter ini `true`, maka semua data eksternal akan diambil dari table lain. Dan ketika object eksternal tersebut diformat, parameter `$fetch` akan di-set menjadi `false`, sehingga data eksternal-nya tidak akan diambil.

Ada kondisi dimana Anda mungkin ingin mengambil data eksternal dari data eksternal properti, contohnya, ketika sedang memformat `movie` yang memiliki properti `category`, Anda mungkin ingin mengambil informasi data user yang membuat category tersebut, sehingga bentuk parameter `fetch` bisa di set menjadi:

```
$fetch = [
    'category' => ['user']
];
```

Data yang dihasilkan dari bentuk fetch seperti diatas kurang lebih menjadi seperti di bawah:

```php
$movie = Formatter::format('movie', $movie, $fetch);
// [
//     ...
//     'category' => [
//         [
//             'id' => 1,
//             'user' => [
//                 'id' => 1
//                 ...
//             ]
//         ]
//     ...
//     ]
// ];
```

Lantas, bagaimana jika Anda ingin mengambil data sampai 3 atau 5 level? Nilai fetch bisa di set seperti di bawah untuk mengambil data sedalam apapun:

```php
$fetch = [
    'category' => [
        'parent' => [
            'user' => ['socials']
        ]
    ]
];
```

Pastikan Anda menggunakan deep-fetch seperti ini dengan bijak, karena proses seperti ini mungkin akan membutuhkan proses akses DB yang terlalu banyak.