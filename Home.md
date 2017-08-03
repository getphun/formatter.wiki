Adalah library yang bertugas memformat satu atau beberapa object agar struktur object tersebut siap digunakan di view atau respon API. Library ini mengubah `date Text` menjadi `Date`, `text Text` menjadi `Text`, `int Text` menjadi `Number`, dan `text Media` menjadi `Media`. Library ini juga bisa menghapus kolom yang tidak ingin ditampilkan pada hasil object, mengambil data kolom dari tabel lain, atau membentuk router dari properti object.

1. [Types](Types)
1. [Penggunaan](Penggunaan)

Konfigurasi formatter disimpan di konfigurasi aplikasi dengan nama `formatter`, dan di bawah ini adalah struktur lengkap formatter sebuah object.

```php
// ./etc/config.php

return [
    'name' => 'Phun',
    ...

    'formatter' => [
        'movie' => [
            'featured'  => 'boolean',
            'created'   => 'date',
            'protected' => 'delete',
            'trailer'   => 'embed',
            'cinema'    => 'location',
            'cover'     => 'media',
            'screenshut'=> 'media-list',
            'pageviews' => 'number',
            'preface'   => 'text',

            'credits'   => [
                'type'      => 'multiple-object',
                'separator' => ',',
                'model'     => 'User\\Model\\User'
            ],

            'category'  => [
                'type'      => 'chain',
                'model'     => 'Movie\\Model\\MovieCategory',
                'chain'     => [
                    'model'     => 'Movie\\Model\\MovieCategoryChain',
                    'object'    => 'movie',
                    'parent'    => 'movie_category'
                ],
                'field'     => [                        // optional
                    'name'      => 'name',
                    'type'      => 'text'               // optional
                ],
                'format'    => 'movie_category'         // optional
            ],

            'type'      => [
                'type'      => 'enum',
                'form'      => [
                    'name'      => 'movie',
                    'field'     => 'type'
                ]
            ],

            'title'     => [
                'type'      => 'join',
                'fields'    => ['Watch ', '@name', ' streaming']
            ],
            
            'vendor'    => [
                'type'      => 'object',
                'model'     => 'Movie\\Model\\MovieVendor',
                'field'     => [                        // optional
                    'name'      => 'name',
                    'type'      => 'text'               // optional
                ],
                'format'    => 'movie-vendor'           // optional
            ],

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
            
            'page'      => [
                'type'      => 'router',
                'params'    => [
                    'for'       => 'siteMovieSingle'
                ]
            ]
        ]
    ]
];
```

Keterangan masing-masing type bisa dilihat di bagian [Types](Types).

Pada dasarnya, library ini bisa digunakan darimana saja. Tapi sebagian besar kondisi, developer membutuhkan library ini di kontroler. Cara penggunaan nya adalah sebagai berikut:

```php
<?php

...
public function indexAction(){
    
    // Mengambil semua movie dengan nama memiliki teks marvel
    $movies = \Movie\Model\Movie::get([name LIKE '%marvel%']);
    if($movies)
        $movies = \Formatter::formatMany('movie', $movies, false, true);

    // Mengambil satu film dengan id 10
    $movie = \Movie\Model\Movie::get(10, false);
    if($movie)
        $movie = \Formatter::format('movie', $movie, false, true);
}
...
```

Cara penggunaan formatter dan parameternya bisa dilihat lebih lengkap di [Penggunaan](Penggunaan).