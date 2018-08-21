Di bawah adalah semua type-type format yang dikenali oleh library Formatter sampai saat ini. Jika membutuhkan formatter spesial dimana type format tidak tersedia, disarankan membuat formatter sendiri yang ter-extends dari library ini.

1. [boolean](#boolean)
1. [chain](#chain)
1. [date](#date)
1. [delete](#delete)
1. [embed](#embed)
1. [enum](#enum)
1. [handler](#handler)
1. [inject](#inject)
1. [join](#join)
1. [json](#join)
1. [location](#location)
1. [media](#media)
1. [media-list](#media-list)
1. [multiple-enum](#multiple-enum)
1. [multiple-object](#multiple-object)
1. [multiple-text](#multiple-text)
1. [number](#number)
1. [object](#object)
1. [partial](#partial)
1. [text](#text)
1. [router](#router)

## boolean

Mencoba mengubah nilai properti menjadi type `boolean`. Yaitu nilai `1`, `true`, `on`, `yes` akan mengembalikan `true`, selebihnya akan mengembalikan nilai `false`.

```php
'featured' => 'boolean'
```

## date

Mencoba mengubah nilai properti menjadi type internal `DateTime` yang memiliki beberapa properti dan method seperti `value`, `time`, dan `format()`.

```php
'created' => 'date'
```

## delete

Menghapus properti dari object. Biasanya digunakan untuk properti `password` atau properti rahasia lainnya.

```php
'password' => 'delete'
```

## embed

Mencoba memparse text input agar kemudian bisa di print dengan format embed atau video. Format type ini bisa menerima URL video seperti video youtube, dan lain-lain. Begitu properti di format, memanggil sub-properti `html` akan mengembalikan text HTML embed script.

```php
'video' => 'embed'
```

## handler

Mengambil data dengan memanggil `class::method` yang tersedia. Format type ini akan dipanggil satu per satu.

```php
'product' => [
    'type' => 'handler',
    'class' => 'NameSpace\\Class',
    'method' => 'staticMethod'
]
```

## location

Mencoba memparse text input yang mengharapkan berbentuk `latitude,longitude`. Yaitu poin latitude dilanjutkan dengan koma dan dilanjutkan dengan poin longitude. Properti dengan type ini kemudian memiliki sub-properti `html` yang akan mengembalikan text HTML embed script. Type format ini membutuhkan module `setting` yang menyimpan informasi data google map api key ( `google_map_api_key` ).

```php
'place' => 'location'
```

## media

Mencoba mengubah nilai input menjadi object `Media` yang mana kemudian akan memiliki magic properti untuk mengeset ukuran file gambar. Contohnya dengan perintah `$movie->cover->_100x100` akan membentuk URL yang mengarah ke file cover dengan ukuran 100x100 pixel.

```php
'cover' => 'media'
```

## media-list

Hampir sama dengan type `media`, hanya saja data yang diinput mengharapkan daftar media gambar yang dipisahkan dengan koma.

```php
'preview' => 'media-list'
```

## multiple-object

Adalah format untuk mengambil beberapa object dari tabel lain, dimana nilai dari object utama adalah string list id yang dipisahkan oleh suatu karakter.

```php
'vendors'    => [
    'type'      => 'multiple-object',
    'separator' => ',',
    'model'     => 'Movie\\Model\\MovieVendor',
    'format'    => 'movie-vendor' // optional
]
```

## multiple-enum

Adalah format untuk mengambil beberapa nilai enum dari form lain atau dari opsi yang disediakan, di mana nilai dari object utama adalah string list enum yang dipisahkan oleh suatu karakter.

```php
'rating' => [
    'type'      => 'multiple-enum',
    'separator' => ',',
    'options' => [
        1 => 'Lorem',
        2 => 'Ipsum'
    ],
    'form' => [
        'name'  => 'movie-rating',
        'field' => 'rating'
    ]
]
```

## multiple-text

Adalah type yang akan menjadikan nilai string field menjadi array text yang dipisahkan oleh suatu pemisah. Nilai `separator` `PHP_EOL` adalah nilai spesial dimana semua karakter new line dari semua os ( `\n`, `\r\n`, `\r` ) akan disama ratakan.

```php
'close_to' => [
    'type' => 'multiple-text',
    'separator' => 'PHP_EOL'
]
```

## number

Adalah type yang akan mengubah nilai input menjadi type `Number` yang memiliki sub-properti format untuk memformat nilai number. Contohnya `$this->pageviews->format()`.

```php
'pageviews' => 'number'
```

## text

Adalah type yang mengubah nilai input menjadi type `Text` yang memiliki beberapa method seperti `chars()`, `words()`, dan properti `value`, `safe`, dan `clean`.

1. `chars(x)` Mengambil x karakter dari properti `_clean`.
1. `words(x)` Mengambil x kata dari properti `_clean`.
1. `value` Mengambil nilai original text.
1. `safe` Mengambil nilai original text setelah di htmlspecialchars.
1. `clean` Mengambil nilai original text setelah penghilangan tag HTML.

```php
'content' => 'text'
```

## chain

Adalah type yang bertugas mengambil data dari eksternal tabel yang digabungkan dengan tabel chain. Beberapa contoh penggunaan type ini adalah pada `movie_category` yang dihubungkan dengan tabel `movie_category_chain`. Hal ini karena satu movie mungkin memiliki beberapa category, dan `movie_category_chain`-lah yang menghubungkan keduanya. Type ini menerima opsi `field` yang menentukan jika hanya ingin mengambil satu properti dari object eksternal ( ex: `movie_category` ). Type ini juga menerima opsi `format` untuk memformat object yang didapat dari tabel eksternal.

```php
'category' => [
    'type'      => 'chain',
    'model'     => 'Movie\\Model\\MovieCategory',
    'chain'     => [
        'model'     => 'Movie\\Model\\MovieCategoryChain',
        'object'    => 'movie',
        'parent'    => 'movie_category'
    ],
    'field'     => [                   // optional
        'name'      => 'name',
        'type'      => 'text'          // optional
    ],
    'format'    => 'movie_category'    // optional
]
```

## enum

Adalah type yang mencoba mengambil nilai label dari opsi yang disediakan oleh form field atau opsi yang disediakan, jika property `form` ada, maka opsi akan diambil dari form, jika tidak ada dan property `options` ada, maka nilai dari property tersebut yang akan digunakan.

```php
'status'      => [
    'type'      => 'enum',
    'options' => [
        1 => 'Lorem',
        2 => 'Ipsum'
    ],
    'form'      => [
        'name'      => 'movie',
        'field'     => 'type'
    ]
]
```

## inject

Adalah type untuk menambahkan satu kolom pada object dengan mengambil data dari suatu callback.

```php
'non_exists_field' => [
    'type' => 'inject',
    'class' => 'Class',
    'method' => 'method'
],
```

## json

Adalah type untuk menjadikan json string menjadi php object array.

## join

Adalah type yang menggabungkan field-field object dengan string lainnya.

```php
'title'     => [
    'type'      => 'join',
    'fields'    => ['Watch ', '@name', ' streaming']
],
```

## object

Adalah type yang mengambil data dari eksternal tabel dimana id row tabel external adalah nilai dari properti object itu sendiri. Contoh penggunaan type ini adalah pada saat pengambilan data user pada object movie dimana object movie memiliki properti `user` yang menyimpan informasi user id. Sama seperti type `chain`, type ini juga menerima opsi `field` untuk mengambil hanya satu properti object external saja. Type ini juga menerima opsi `format` untuk memformat object yang didapat dari tabel eksternal.

```php
'vendor'    => [
    'type'      => 'object',
    'model'     => 'Movie\\Model\\MovieVendor',
    'field'     => [                        // optional
        'name'      => 'name',
        'type'      => 'text'               // optional
    ],
    'format'    => 'movie-vendor'           // optional
],
```

## partial

Adalah type yang mengambil data dari eksternal tabel yang biasanya adalah data partial dari object utama. Type ini mengambil data dari tabel lain dimana penghubung antar tabel berada di tabel eksternal.

```php
'about'     => [
    'type'      => 'partial',
    'model'     => 'Movie\\Model\\MovieAbout',
    'object'    => 'movie',
    'field'     => [                        // optional
        'name'      => 'about',
        'type'      => 'text'               // optional
    ],
    'format'    => 'movie-about'            // optional
],
```

## router

Adalah type yang menggenerasi URL dari data router.

```php
'page'      => [
    'type'      => 'router',
    'params'    => [
        'for'       => 'siteMovieSingle'
    ]
]
```