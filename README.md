install binary sesuai OS.
jalankan, saat pertama kali jalan seharus nya akan terlihat seperti

![Descriptive alt text](png/REPL_hyprshot.png)

di terminal. itu normal, karena itu adalah antarmuka untuk REPL nya.

dari situ kita bisa mengevaluasi ekspresi ke bentuk AST, dengan cara menginputkan perintah `@:eval`
seperti contoh dibahwa ini

![Descriptive alt text](png/REPL-correct-input_hyprshot.png)

dan jika ada ekspresi yang salah maka output nya seharus nya akan terlihat seperti gambar di bahwa ini

![Descriptive alt text](png/REPL-incorret-input_hyprshot.png)

untuk sekarang ekspresi yang ada di program ini diantara lain ialah

* ekspresi aritmatika

  contoh `a + b` atau `(b / -f) + r * 100`

* ekspresi `if`

  contoh `if a + b > 0 && is_green {}`


* ekspresi `AccessMember`

  contoh `if objek.angka.any > 0 {}`


* ekspresi `MemberCall`

  contoh `if l(f(10)() + a) > 0 {}`

* ekspresi `Function`

  contoh
  ```
  function ab(l) {
    if l > 0 {
      dosomth()
    }
  }
  ```

dan jika kita menjalankan program dengan flag `--help` maka seharus nya akan terlihat seperti ini di terminal
```
Usage: UGC [--] [<flag>]

idk

Positional Arguments:
  flag

Options:
  --help, help      display usage information
```
`flag` dapat menentukan output dari program saat `@:eval` di jalankan.
untuk melihat program sekarang berjalan dalam flag apa cari teks `Running Flag: <flag>`.

flag yang ada diantara lain ialah
* `normal` - by default
* `verbose`
* `very_verbose`

untuk keluar dari program tinggal tekan `ctrl+c` untuk Linux atau Windows dan `Cmd+C` untuk MacOS.


  
