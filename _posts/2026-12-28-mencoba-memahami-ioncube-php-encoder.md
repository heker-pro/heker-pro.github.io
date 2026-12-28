

Ketika melakukan research CWP web panel, ternyata code di packing menggunakan ioncube dan ketika saya melihat itu ternyata ioncube tidak se sederhana itu. Untuk melakukan unpacking kita perlu mengerti dulu mengenai internal zend engine yang merupakan mesin compiler dan eksekusi dari PHP.

Sebenarnya ada artikel terkait unpacking ioncube ini [riset dari dustri](https://dustri.org/b/unpacking-ioncube.html), tapi untuk memahaminya saya sama sekali tidak mempunyai mental model yang cukup. Tapi sederhananya, ioncube adalah zend extension yang dijalankan ketika runtime, jadi script yang di packing dengan ioncube ketika dijalankan akan memuat semacam shared library(.so) yang dimana .so ini berperan untuk melakukan decrypting dan melakukan eksekusi pada script.

### Topik yang menarik

Sebenarnya topik yang menarik untuk digali lebih lanjut, tapi ada batasan kemampuan yang saya miliki, saya sendiri pernah melakukan debugging zend engine dan membuat module sederhana ketika belajar terkait CVE php2shell yang sempat booming dan ternyata memang struktur zend engine sangat rumit dan banyak abstraksi yang belum sepenuhnya saya pahami. Sebenarnya juga ada refrensi lain yang dipublikasi di blackhat abu dhabi tahun 2012 dan presentasi ini juga membahas cara kerja dari ioncube

[blackhat abu dhabi](https://media.blackhat.com/ad-12/Saher/bh-ad-12-stealing-from-thieves-Saher-slides.pdf)

Jadi yang saya pahami untuk sekarang ini, PHP mempunyai semacam VM(stack based) untuk mentranslasikan interpreter code di high level ke native code yang dapat dijalankan oleh CPU. Jadi PHP punya intruksi khusus sendiri pada low levelnya. ketika kita menulis seperti ini :

```php
<?php

$a = 5 + 5; 
```

PHP akan mengubah menjadi sebuah token, dan token ini yang di identifikasi agar dapat dibaca oleh parser(AST) dan AST dikirimkan ke Zend Compiler lalu diubah menjadi Opcode dan Opcode ini yang nanti akan dikirimkan ke Zend Executor untuk dieksekusi dan diubah ke intruksi native CPU.

[refrensinya ada disini ya](https://php.github.io/php-src/introduction/high-level-overview.html?utm_source=chatgpt.com)

- source_code :
- |> tokenizer -- tokens
- |> parser -- ast 
- |> compiler -- opcodes 
- |> interpreter

#### Tokenizer 

Pada intruksi add diatas, php akan mengubah bentuk code ke suatu token seperti ini 
```php
T_OPEN_TAG => <?php
T_VARIABLE => $a
T_WHITESPACE =>
=
T_WHITESPACE =>
T_LNUMBER => 5
T_WHITESPACE =>
+
T_WHITESPACE =>
T_LNUMBER => 5
;
```

#### Parser dan AST
Lalu ketika sudah menjadi sebuah token, tugas parser disini untuk memahami bagian dari keseluruhan token misalkan disana ada operasi dari +(add) yang disini tugas parser untuk mengetahui jika 5 + 5 harus dihitung sebelum dimasukan ke variable $a


#### Lalu disini baru compiler

Dari parser itu akan di konversi ke opcode yang nanti akan di eksekusi oleh zend_vm_execute. Jadi contoh dari opcode php seperti ini 

```php
0000 ASSIGN CV0($a) int(5)
0001 ASSIGN CV1($b) int(5)
0002 ADD    CV2($result) CV0($a) CV1($b)
0003 ECHO   CV2($result)
0004 RETURN int(1)
```

Contoh diatas hanya ilustratif, jadi opcode tersebut akan melakukan penambahan pada variable $a dan $b yang nanti akan dimasukan kedalam $result yang kemudian di echo / print. Sekarang opcode sudah siap dieksekusi oleh Zend VM.

#### Lalu bagaimana ioncube bekerja ?
Sejujurnya saya sendiri tidak mencoba untuk melakukan reversing mandiri pada loader dari ioncube. Karena saya rasa pemahaman akan internal dari PHP sendiri masih sangat terbatas dan bahkan AI juga tidak terlalu membantu untuk memperkuat mental model saya karena materinya sangat kompleks sehingga sepertinya perlu chunking materi pembelajarannya untuk memahami semuanya dan tidak memungkinkan dengan kebut 1 malam(seperti saya ujian sekolah dulu wkwk). 

[https://xenops.ae/blog/breaking-the-cube](artikel lain yang menjelaskan breaking ioncube)

Pada artikel ini juga penulis menjelaskan menemukan semacam kunci global key sepanjang 16 byte untuk XOR pada data. Jadi jika saya rangkum mungkin penjelasannya versi saya seperti ini : 

Misalkan kita mempunyai ioncube code 
```php
<?php
// Stub loader
// ...

// Payload
HR+cPup6CO3h4OgtzdsaeyPLIV7+ChEh...
```

Disini terdapat custom base64 + lapisan container yang digenerate oleh ioncube. Jadi gini, pada PHP normal source code diubah menjadi struktur zend_op_array yang digunakan untuk menyimpan opcode 

```c
struct zend_op_array {
    zend_op *opcodes;
    int last;
    // compiled variables
    // literals
    // function metadata
};
```

zend_op berisi opcode seperti ZEND_ADD(pertambahan), ZEND_RETURN(untuk return function), ZEND_ECHO(untuk print data) dan lain lain. Disana juga terdapat zend_op yang menampung opcode dengan konseptualnya :
```c
struct zend_op {
    void *handler;
    // operand 1
    // operand 2
    // result
};
```

Handler ini seperti yang kita bahas berisikan intruksi dari opcode tapi pada ioncube handler disimpan pada pointer dalam keadaan yang terenkripsi 

```
handler[i] = enc[i] ^ (int32(key_table[i]) x 0x01010101)
```

Jadi disini handler akan menunjuk ke function yang di enkripsi yang ditentukan oleh ioncube tapi untuk mekanisme dari keseluruhan reversing sampai mendapatkan opcode asli masih membingungkan tapi tetap saja sepertinya topik ini akan sangat menarik untuk research di lain waktu


#### Kesimpulan
Berawal dari research CWP berujung melihat implementasi internal dari ioncube karena rasa penasaran, meskipun tidak sepenuhnya memahami tapi saya semakin sadar jika hal ini sangat kompleks dan memerlukan effort untuk dipelajari dan sekaligus menjadi refleksi bahwa sebenarnya banyak hal yang tidak saya pahami dan semoga menjadi insight yang bermanfaat

