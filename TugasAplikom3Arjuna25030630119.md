# EMT untuk Perhitungan Aljabar
Pada notebook ini Anda belajar menggunakan EMT untuk melakukan berbagai perhitungan
terkait dengan materi atau topik dalam Aljabar. Kegiatan yang harus Anda lakukan adalah
sebagai berikut:


* 
Membaca secara cermat dan teliti notebook ini;

* 
Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;

* 
Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara meng-ENTER setiap
* perintah EMT yang ada (pindahkan kursor ke baris perintah)

* 
Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan
* keterangan/penjelasan tambahan terkait hasilnya.

* 
Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal Aljabar dari file
* PDF yang saya berikan;

* 
Memberi catatan hasilnya.

* 
Jika perlu tuliskan soalnya pada teks notebook (menggunakan format LaTeX).

* 
Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik dengan format
* LaTeX. (Seperti contoh-contoh pada notebook ini.)


## Contoh pertama

Menyederhanakan bentuk aljabar:


\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


$$-\frac{42}{x\,y^4}$$Menjabarkan:


\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


$${\it expand}\left(\left(-\frac{1}{y^9}-7\,x^2\right)\,\left(y^5+  \frac{6}{x^3}\right)\right)=-7\,x^2\,y^5-\frac{1}{y^4}-\frac{6}{x^3  \,y^9}-\frac{42}{x}$$## Baris Perintah

Sebuah baris perintah Euler terdiri dari satu atau beberapa perintah
Euler yang diikuti oleh tanda titik koma ";" atau tanda koma ",".
Tanda titik koma mencegah pencetakan hasil. Tanda koma setelah
perintah terakhir dapat dihilangkan.


Baris perintah berikut hanya akan mencetak hasil dari ekspresi
tersebut, bukan penetapan (*assignment*) atau perintah formatnya.


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Perintah harus dipisahkan dengan spasi. Baris perintah berikut
mencetak kedua hasilnya.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Baris perintah dijalankan sesuai urutan pengguna menekan tombol
*Return* (Enter). Jadi, Anda akan mendapatkan nilai baru setiap kali
menjalankan baris kedua.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

Jika dua baris dihubungkan dengan tanda "...", kedua baris tersebut
akan selalu dijalankan secara bersamaan.


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Ini juga merupakan cara yang baik untuk membagi perintah yang panjang
ke dalam dua baris atau lebih. Anda dapat menekan Ctrl+Return untuk
membagi baris menjadi dua pada posisi kursor saat ini, atau Ctrl+Back
untuk menggabungkan baris-baris tersebut.


Untuk melipat (*fold*) semua baris ganda (*multi-line*), tekan Ctrl+L.
Baris-baris berikutnya hanya akan terlihat jika salah satunya sedang
aktif (*memiliki fokus*). Untuk melipat satu baris ganda saja, awali
baris pertama dengan "%+ ".


\>%+ x=4+5; ...  
\>    // This line will not be visible once the cursor is off the line


Baris yang diawali dengan tanda %% akan sepenuhnya tidak terlihat.


    81

Euler mendukung perulangan (*loop*) dalam baris perintah, selama
perulangan tersebut muat dalam satu baris tunggal atau satu baris
ganda (*multi-line*). Dalam program, pembatasan ini tentu saja tidak
berlaku. Untuk informasi lebih lanjut, lihat pengantar berikut.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Tidak masalah untuk menggunakan baris ganda (*multi-line*). Pastikan
baris tersebut diakhiri dengan tanda " ...".


\>x := 1.5; // comments go here before the ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Struktur kondisional juga dapat digunakan.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Saat menjalankan perintah, kursor dapat berada di posisi mana saja
pada baris perintah tersebut. Anda dapat kembali ke perintah
sebelumnya atau melompat ke perintah berikutnya menggunakan tombol
panah. Atau, Anda dapat mengeklik bagian komentar di atas perintah
untuk menuju ke perintah tersebut.


Saat Anda menggerakkan kursor di sepanjang baris, pasangan tanda
kurung buka dan kurung tutup akan disorot. Perhatikan juga baris
status (*status line*). Setelah tanda kurung buka dari fungsi sqrt(),
baris status akan menampilkan teks bantuan untuk fungsi tersebut.
Jalankan perintah menggunakan tombol *Return* (Enter).


\>sqrt(sin(10°)/cos(20°))


    0.429875017772

Untuk melihat bantuan bagi perintah terbaru, buka jendela bantuan
dengan menekan F1. Di sana, Anda dapat memasukkan teks untuk dicari.
Pada baris yang kosong, bantuan untuk jendela bantuan itu sendiri yang
akan ditampilkan. Anda dapat menekan tombol *Escape* (Esc) untuk
mengosongkan baris, atau untuk menutup jendela bantuan.


Anda dapat mengeklik ganda pada perintah mana pun untuk membuka
bantuan bagi perintah tersebut. Cobalah mengeklik ganda pada perintah
exp di bawah ini dalam baris perintah.


\>exp(log(2.5))


    2.5

Anda juga dapat menyalin dan menempel di Euler. Gunakan Ctrl-C dan
Ctrl-V untuk melakukannya. Untuk menandai teks, seret tetikus
(*mouse*) atau gunakan tombol Shift bersamaan dengan tombol panah
kursor mana pun. Selain itu, Anda juga dapat menyalin tanda kurung
yang disorot.


## Sintaksis Dasar

Euler mengenal fungsi-fungsi matematika pada umumnya. Seperti yang
telah Anda lihat di atas, fungsi trigonometri bekerja dalam satuan
radian atau derajat. Untuk mengonversi ke derajat, tambahkan simbol
derajat (dengan tombol F7) pada nilainya, atau gunakan fungsi rad(x).
Fungsi akar kuadrat disebut sqrt di Euler. Tentu saja, x^(1/2) juga
dapat digunakan.


Untuk menetapkan nilai variabel, gunakan "=" atau ":=". Demi
kejelasan, pengantar ini menggunakan bentuk yang kedua. Spasi tidak
berpengaruh, tetapi spasi di antara perintah tetap diperlukan.


Beberapa perintah dalam satu baris dipisahkan dengan tanda "," atau
";". Tanda titik koma menyembunyikan keluaran (*output*) dari perintah
tersebut. Pada akhir baris perintah, tanda "," diasumsikan ada secara
otomatis jika tanda ";" tidak ditulis.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaksis pemrograman untuk ekspresi. Untuk memasukkan


$$e^2 \cdot \left( \frac{1}{3+4 \log(0.6)}+\frac{1}{7} \right)$$Anda harus mengatur tanda kurung yang tepat dan menggunakan tanda /
untuk pecahan. Perhatikan tanda kurung yang disorot sebagai bantuan.
Perlu dicatat bahwa konstanta Euler e dinamai E di EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi yang rumit seperti


$$\left(\frac{\frac17 + \frac18 + 2}{\frac13 + \frac12}\right)^2 \pi$$Anda perlu memasukkannya dalam bentuk sebaris (*line form*).


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Berikan tanda kurung dengan cermat di sekitar sub-ekspresi yang perlu
dihitung terlebih dahulu. EMT membantu Anda dengan menyorot ekspresi
yang diakhiri oleh tanda kurung tutup tersebut. Anda juga harus
memasukkan nama "pi" untuk huruf Yunani pi.


Hasil dari perhitungan ini adalah bilangan titik ambang (*floating
point*). Secara baku (*default*), hasil ini dicetak dengan akurasi
sekitar 12 digit. Pada baris perintah berikut, kita juga akan
mempelajari cara merujuk pada hasil sebelumnya di dalam baris yang
sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Sebuah perintah Euler dapat berupa ekspresi maupun perintah primitif.
Ekspresi tersusun dari operator dan fungsi. Jika diperlukan, ekspresi
harus memuat tanda kurung untuk memaksa urutan eksekusi yang tepat.
Jika ragu, menambahkan tanda kurung adalah ide yang baik. Perlu
dicatat bahwa EMT menampilkan pasangan tanda kurung buka dan kurung
tutup saat baris perintah sedang disunting.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik di Euler meliputi


+ tanda plus uner (*unary*) atau operator penjumlahan


* 
tanda minus uner (*unary*) atau operator pengurangan
* *, /
* . perkalian matriks
* a^b pangkat untuk a positif atau b bilangan bulat (ab juga berfungsi)
* n! operator faktorial


dan masih banyak lagi.


Berikut adalah beberapa fungsi yang mungkin Anda perlukan. Masih
banyak fungsi lainnya.


sin,cos,tan,atan,asin,acos,rad,deg


log,exp,log10,sqrt,logbase


bin,logbin,logfac,mod,floor,ceil,round,abs,sign


conj,re,im,arg,conj,real,complex


beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle


bitand,bitor,bitxor,bitnot


Beberapa perintah memiliki nama lain (*alias*), misalnya ln untuk log.


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30°)


    0.5

Pastikan untuk menggunakan tanda kurung biasa (*parentheses* / *round
brackets*), setiap kali ada keraguan mengenai urutan eksekusi!
Ekspresi berikut tidak sama dengan (2^3)^4, yang merupakan urutan baku
(*default*) untuk 2^3^4 di EMT (beberapa sistem numerik melakukannya
dengan urutan sebaliknya).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Bilangan Riil

Tipe data utama di Euler adalah bilangan riil. Bilangan riil
direpresentasikan dalam format IEEE dengan akurasi sekitar 16 digit
desimal.


\>longest 1/3


         0.3333333333333333 

Representasi biner internalnya memakan memori sebesar 8 bita (*byte*).


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## String (Untaian Karakter)

Sebuah *string* di Euler didefinisikan menggunakan tanda "...".


\>"A string can contain anything."


    A string can contain anything.

*String* dapat digabungkan menggunakan tanda | atau +. Cara ini juga
berlaku untuk angka, yang dalam hal ini akan dikonversi menjadi
*string*.


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi *print* juga dapat mengonversi angka menjadi *string*. Fungsi
ini dapat menerima parameter jumlah digit dan jumlah tempat desimal (0
untuk keluaran yang padat), serta satuan secara opsional.


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Terdapat sebuah *string* khusus bernama *none*, yang tidak akan
dicetak. Nilai ini dikembalikan oleh beberapa fungsi ketika hasilnya
tidak diperlukan (nilai ini juga dikembalikan secara otomatis jika
suatu fungsi tidak memiliki pernyataan *return*).


\>none


Untuk mengonversi *string* menjadi angka, cukup evaluasi *string*
tersebut. Cara ini juga berlaku untuk ekspresi (lihat di bawah).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor *string*, gunakan notasi vektor [...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor *string* kosong dilambangkan dengan [none]. Vektor *string*
dapat digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

*String* dapat memuat karakter Unicode. Secara internal, *string* ini
berisi kode UTF-8. Untuk menghasilkan *string* semacam itu, gunakan
u"..." beserta salah satu entitas HTML (*HTML entities*).


*String* Unicode dapat digabungkan seperti halnya *string* lainnya.


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    Î± = 45Â°

I


Pada bagian komentar, entitas yang sama seperti a, ß, dan sebagainya
juga dapat digunakan. Ini bisa menjadi alternatif cepat selain LaTeX.
(Detail selengkapnya mengenai komentar ada di bawah).


Terdapat beberapa fungsi untuk membuat atau menganalisis *string*
Unicode. Fungsi `strtochar()` akan mengenali *string* Unicode dan
menerjemahkannya dengan tepat.


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

Hasilnya adalah sebuah vektor yang berisi angka-angka Unicode. Fungsi
kebalikannya adalah `chartoutf()`.


\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ãœ is a German letter

Fungsi `utf()` dapat menerjemahkan *string* yang memuat entitas HTML
di dalam sebuah variabel menjadi *string* Unicode.


\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have Î±=Î².

Entitas numerik (*numerical entities*) juga dapat digunakan.


\>u"&#196;hnliches"


    Ã„hnliches

## Nilai Boolean

Nilai boolean direpresentasikan dengan 1=benar (*true*) atau 0=salah
(*false*) di Euler. *String* dapat dibandingkan, sama seperti angka.


\>2<1, "apel"<"banana"


    0
    1

"and" adalah operator "&amp;&amp;" dan "or" adalah operator "||", seperti pada
bahasa C. (Kata "and" dan "or" hanya dapat digunakan dalam kondisi
untuk pernyataan "if".)


\>2<E && E<3


    1

Operator boolean mematuhi aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Anda dapat menggunakan fungsi `nonzeros()` untuk mengekstrak elemen
tertentu dari sebuah vektor. Pada contoh tersebut, kita menggunakan
fungsi kondisional `isprime(n)`.


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Format Keluaran

Format keluaran bawaan EMT mencetak 12 digit. Untuk memastikan kita
melihat format bawaan tersebut, kita mengatur ulang (*reset*)
formatnya.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan *double*
dengan ketelitian sekitar 16 digit desimal. Untuk melihat seluruh
digit tersebut, gunakan perintah `longestformat`, atau gunakan
operator `longest` untuk menampilkan hasilnya dalam format terpanjang.


\>longest pi


          3.141592653589793 

Berikut adalah representasi heksadesimal internal dari sebuah bilangan
*double*.


\>printhex(pi)


    3.243F6A8885A30*16^0

\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Format bawaannya adalah `format(12)`.


\>format(12); 1/3


         0.333333333333 

Fungsi-fungsi seperti `shortestformat`, `shortformat`, dan
`longformat` bekerja pada vektor dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format bawaan untuk skalar adalah `format(12)`. Namun, pengaturan ini
dapat diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi `longestformat` juga mengatur format untuk skalar.


\>longestformat; pi


    3.141592653589793

Sebagai referensi, berikut adalah daftar format keluaran yang paling
penting.


`shortestformat` `shortformat` `longformat`, `longestformat`


`format(length,digits)` `goodformat(length)`


`fracformat(length)`


`defformat`


Akurasi internal EMT adalah sekitar 16 tempat desimal, yang merupakan
standar IEEE. Angka-angka disimpan dalam format internal ini.


Namun, format keluaran EMT dapat diatur secara fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Format bawaannya adalah `defformat()`.


\>defformat; // default


Terdapat operator singkat yang hanya mencetak satu nilai saja.
Operator `longest` akan mencetak semua digit valid dari sebuah angka.


\>longest pi^2/2


          4.934802200544679 

Terdapat juga operator singkat untuk mencetak hasil dalam format
pecahan (*fractional*). Kita sudah menggunakannya di atas.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menggunakan cara biner untuk menyimpan angka,
nilai 0.1 tidak akan direpresentasikan secara tepat. Galat (*error*)
tersebut sedikit demi sedikit terakumulasi, seperti yang Anda lihat
pada komputasi berikut.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Namun, dengan format bawaan `longformat`, Anda tidak akan menyadari
hal ini. Demi kenyamanan, keluaran untuk angka yang sangat kecil akan
ditampilkan sebagai 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Ekspresi

String atau nama dapat digunakan untuk menyimpan ekspresi matematika
yang dapat dievaluasi oleh EMT. Untuk melakukannya, gunakan tanda
kurung setelah ekspresi tersebut. Jika Anda bermaksud menggunakan
string sebagai ekspresi, ikuti konvensi penamaan seperti "fx" atau
"fxy", dan sebagainya. Ekspresi memiliki prioritas lebih tinggi
daripada fungsi.


Variabel global dapat digunakan dalam evaluasi tersebut.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter ditetapkan ke `x`, `y`, dan `z` secara berurutan. Parameter
tambahan dapat ditambahkan menggunakan parameter yang ditetapkan
(*assigned parameters*).


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perhatikan bahwa ekspresi akan selalu menggunakan variabel global,
meskipun terdapat variabel di dalam fungsi dengan nama yang sama.
(Jika tidak demikian, evaluasi ekspresi di dalam fungsi dapat
memberikan hasil yang sangat membingungkan bagi pengguna yang
memanggil fungsi tersebut.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // computes 4\*3^2 not 5\*3^2


    36

Jika Anda ingin menggunakan nilai lain untuk `at` selain nilai
globalnya, Anda perlu menambahkan `at=value`.


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai referensi, kami mencatat bahwa koleksi panggilan (*call
collections*, yang dibahas di bagian lain) dapat berisi ekspresi.
Jadi, kita dapat membuat contoh di atas menjadi seperti berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam `x` sering digunakan layaknya fungsi.


Perhatikan bahwa mendefinisikan sebuah fungsi dengan nama yang sama
seperti ekspresi simbolik global akan menghapus variabel tersebut
untuk menghindari kebingungan antara ekspresi simbolik dan fungsi.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Berdasarkan konvensi, ekspresi simbolik atau numerik sebaiknya diberi
nama `fx`, `fxy`, dan sebagainya. Skema penamaan ini sebaiknya tidak
digunakan untuk fungsi.


\>fx &= diff(x^x,x); $&fx


$$x^{x}\,\left(\log x+1\right)$$Bentuk khusus dari ekspresi memungkinkan variabel apa pun menjadi
parameter tak bernama (*unnamed parameter*) dalam evaluasi ekspresi
tersebut, tidak hanya terbatas pada `x`, `y`, dan sebagainya. Untuk
melakukannya, awali ekspresi dengan `@(variabel) ...`.


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Hal ini memungkinkan kita untuk memanipulasi ekspresi dalam variabel
lain bagi fungsi-fungsi EMT yang membutuhkan ekspresi dalam `x`.


Cara paling mendasar untuk mendefinisikan fungsi sederhana adalah
dengan menyimpan rumusnya ke dalam ekspresi simbolik atau numerik.
Jika variabel utamanya adalah `x`, ekspresi tersebut dapat dievaluasi
layaknya sebuah fungsi.


Seperti yang Anda lihat pada contoh berikut, variabel global tetap
terlihat selama proses evaluasi.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam ekspresi dapat ditentukan saat evaluasi
menggunakan parameter yang ditetapkan (*assigned parameter*).


\>fx(0.5,a=1.1)


    -0.425

Sebuah ekspresi tidak harus bersifat simbolik. Hal ini diperlukan jika
ekspresi tersebut memuat fungsi-fungsi yang hanya dikenal di dalam
kernel numerik, dan tidak dikenal di dalam Maxima.


# Matematika Simbolik

EMT melakukan matematika simbolik dengan bantuan Maxima. Untuk
detailnya, mulailah dengan tutorial berikut, atau telusuri referensi
untuk Maxima. Pengguna tingkat lanjut Maxima perlu memperhatikan bahwa
terdapat perbedaan sintaksis antara sintaksis asli Maxima dengan
sintaksis bawaan ekspresi simbolik di EMT.


Matematika simbolik terintegrasi secara mulus ke dalam Euler
menggunakan tanda `&amp;`. Setiap ekspresi yang diawali dengan `&amp;` adalah
ekspresi simbolik. Ekspresi tersebut akan dievaluasi dan dicetak oleh
Maxima.


Pertama-tama, Maxima memiliki aritmetika "tak terbatas" (*infinite
arithmetic*) yang mampu menangani angka-angka yang sangat besar.


\>$&44!


$$2658271574788448768043625811014615890319638528000000000$$Dengan cara ini, Anda dapat menghitung hasil yang besar secara tepat.
Mari kita hitung


$$C(44,10) = \frac{44!}{34! \cdot 10!}$$\>$& 44!/(34!\*10!) // nilai C(44,10)


$$2481256778$$Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk hal ini
(begitu pula dengan bagian numerik pada EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


$$2481256778$$Untuk mempelajari lebih lanjut tentang fungsi tertentu, klik dua kali
pada fungsi tersebut. Misalnya, cobalah mengklik dua kali pada
`&amp;binomial` di baris perintah sebelumnya. Tindakan ini akan membuka
dokumentasi Maxima sebagaimana disediakan oleh pembuat program
tersebut.


Anda akan mengetahui bahwa rumus berikut ini juga berlaku.


$$C(x,3)=\frac{x!}{(x-3)!3!}=\frac{(x-2)(x-1)x}{6}$$\>$binomial(x,3) // C(x,3)


$$\frac{\left(x-2\right)\,\left(x-1\right)\,x}{6}$$Jika Anda ingin mengganti `x` dengan nilai tertentu, gunakan `with`.


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


$$120$$Dengan cara itu, Anda dapat menggunakan solusi dari suatu persamaan ke
dalam persamaan lainnya.


Ekspresi simbolik dicetak oleh Maxima dalam bentuk 2D. Alasan di balik
hal ini adalah adanya penanda simbolik khusus (*special symbolic
flag*) di dalam string tersebut.


Sebagaimana yang telah Anda lihat pada contoh-contoh sebelumnya dan
yang akan datang, jika Anda telah menginstal LaTeX, Anda dapat
mencetak ekspresi simbolik menggunakan LaTeX. Jika tidak, perintah
berikut akan memunculkan pesan kesalahan.


Untuk mencetak ekspresi simbolik dengan LaTeX, gunakan tanda `$` di
depan `&amp;` (atau Anda dapat menghilangkan `&amp;`) sebelum perintah. Jangan
jalankan perintah Maxima dengan tanda `$` jika Anda belum menginstal
LaTeX.


\>$(3+x)/(x^2+1)


$$\frac{x+3}{x^2+1}$$Ekspresi simbolik diurai (*parsed*) oleh Euler. Jika Anda memerlukan
sintaksis yang kompleks dalam satu ekspresi, Anda dapat mengapit
ekspresi tersebut dengan tanda kutip `"..."`. Menggunakan lebih dari
satu ekspresi sederhana memang dimungkinkan, tetapi sangat tidak
disarankan.


\>&"v := 5; v^2"


    
                                      25
    

Sebagai pelengkap, kami mencatat bahwa ekspresi simbolik dapat
digunakan di dalam program, tetapi perlu diapit oleh tanda kutip.
Selain itu, jauh lebih efektif untuk memanggil Maxima pada waktu
kompilasi (*compile time*) jika memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


$$4\,\left(x+1\right)^3$$![images/EMT4aljabar-015.png](images/EMT4aljabar-015.png)

Sekali lagi, tanda `%` merujuk pada hasil sebelumnya.


Untuk mempermudah, kita simpan solusinya ke dalam sebuah variabel
simbolik. Variabel simbolik didefinisikan dengan menggunakan `&amp;=`.


\>fx &= (x+1)/(x^4+1); $&fx


$$\frac{x+1}{x^4+1}$$Ekspresi simbolik dapat digunakan di dalam ekspresi simbolik lainnya.


\>$&factor(diff(fx,x))


$$\frac{-3\,x^4-4\,x^3+1}{\left(x^4+1\right)^2}$$Input langsung perintah Maxima juga tersedia. Awali baris perintah
dengan `::`. Sintaksis Maxima tersebut disesuaikan dengan sintaksis
EMT (disebut sebagai "mode kompatibilitas").


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda seorang ahli dalam Maxima, Anda mungkin ingin menggunakan
sintaksis asli dari Maxima. Anda dapat melakukannya dengan menggunakan
`:::`.


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

$$x^3\,e^{x}$$Variabel-variabel tersebut dapat digunakan dalam ekspresi simbolik
lainnya. Perhatikan bahwa pada perintah berikut, ruas kanan dari `&amp;=`
dievaluasi terlebih dahulu sebelum ditetapkan ke `Fx`.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    

$$125\,e^5$$    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk evaluasi sebuah ekspresi dengan nilai variabel tertentu, Anda
dapat menggunakan operator `with`.


Baris perintah berikut juga menunjukkan bahwa Maxima dapat
mengevaluasi sebuah ekspresi secara numerik menggunakan `float()`.


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


$$x\,\left(x^2+6\,x+6\right)\,e^{x}$$Untuk mendapatkan kode LaTeX dari sebuah ekspresi, Anda dapat
menggunakan perintah `tex`.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi sama seperti ekspresi numerik.


\>fx(0.5)


    0.206090158838

Dalam ekspresi simbolik, cara ini tidak berfungsi karena Maxima tidak
mendukungnya. Sebagai gantinya, gunakan sintaksis `with` (bentuk yang
lebih rapi dari perintah `at(...)` pada Maxima).


\>$&fx with x=1/2


$$\frac{\sqrt{e}}{8}$$Penetapan nilai (*assignment*) tersebut juga dapat bersifat simbolik.


\>$&fx with x=1+t


$$\left(t+1\right)^3\,e^{t+1}$$Perintah `solve` menyelesaikan ekspresi simbolik untuk suatu variabel
di Maxima. Hasilnya berupa vektor solusi.


\>$&solve(x^2+x=4,x)


$$\left[ x=\frac{-\sqrt{17}-1}{2} , x=\frac{\sqrt{17}-1}{2} \right] $$Bandingkan dengan perintah numerik `solve` di Euler, yang memerlukan
nilai awal (*start value*), dan secara opsional nilai target (*target
value*).


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari solusi simbolik dapat dihitung dengan mengevaluasi
hasil simbolik tersebut. Euler akan mengabaikan (*read over*)
penetapan nilai seperti `x=` dan seterusnya. Jika Anda tidak
memerlukan hasil numerik tersebut untuk perhitungan lebih lanjut, Anda
juga dapat membiarkan Maxima yang mencari nilai numeriknya.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


$$\left[ x=-\sqrt{5}-1 , x=\sqrt{5}-1 \right] $$    [-3.23607,  1.23607]

$$\left[ x=-3.23606797749979 , x=1.23606797749979 \right] $$Untuk mendapatkan solusi simbolik tertentu, seseorang dapat
menggunakan `with` dan sebuah indeks.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


$$\frac{\sqrt{5}-1}{2}$$![images/EMT4aljabar-027.png](images/EMT4aljabar-027.png)

Untuk menyelesaikan sistem persamaan, gunakan vektor persamaan.
Hasilnya berupa vektor solusi.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


$$2$$![images/EMT4aljabar-029.png](images/EMT4aljabar-029.png)

Ekspresi simbolik dapat memiliki *flag* (penanda), yang menunjukkan
perlakuan khusus dalam Maxima. Beberapa *flag* juga dapat digunakan
sebagai perintah, sementara yang lainnya tidak. *Flag* ditambahkan
dengan tanda `|` (bentuk yang lebih rapi dari `ev(...,flags)`).


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan


$$\frac{3\,x^2}{x+1}-\frac{x^3-1}{\left(x+1\right)^2}$$\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan


$$\frac{2\,x^3+3\,x^2+1}{x^2+2\,x+1}$$\>$&factor(%)


$$\frac{2\,x^3+3\,x^2+1}{\left(x+1\right)^2}$$# Fungsi

Di EMT, fungsi adalah program yang didefinisikan dengan perintah
`function`. Fungsi ini dapat berupa fungsi satu baris maupun fungsi
multibaris.


Fungsi satu baris dapat bersifat numerik atau simbolik. Fungsi satu
baris numerik didefinisikan dengan menggunakan `:=`.


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran umum, kami menampilkan semua kemungkinan definisi
untuk fungsi satu baris. Sebuah fungsi dapat dievaluasi sama seperti
fungsi bawaan Euler lainnya.


\>f(2)


    4.472135955

Fungsi ini juga akan berfungsi untuk vektor, mengikuti bahasa matriks
Euler, karena ekspresi yang digunakan dalam fungsi tersebut telah
divektorisasi (*vectorized*).


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat diplot. Alih-alih ekspresi, kita hanya perlu memberikan
nama fungsinya.


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus
diberikan dalam bentuk *string*.


\>solve("f",1,y=1)


    0.786151377757

By default, if you need to overwrite a built-in function, you must add the
keyword "overwrite". Overwriting built-in functions is dangerous and can
cause problems for other functions depending on them.


You can still call the built-in function as "_...", if it is function in the
Euler core.


\>function overwrite sin (x) := \_sin(x°) // redine sine in degrees

\>sin(45)


    0.707106781187

Sebaiknya kita hapus pendefinisian ulang `sin` ini.


\>forget sin; sin(pi/4)


    0.707106781187

## Parameter Bawaan (*Default Parameters*)

Fungsi numerik dapat memiliki parameter bawaan (*default parameter*).


\>function f(x,a=1) := a\*x^2


Omitting this parameter uses the default value.


\>f(4)


    16

Mengaturnya akan menimpa nilai bawaan tersebut.


\>f(4,5)


    80

Parameter yang ditetapkan nilainya (*assigned parameter*) juga akan
menimpanya. Hal ini digunakan oleh banyak fungsi Euler seperti
`plot2d`, `plot3d`.


\>f(4,a=1)


    16

Jika sebuah variabel bukan merupakan parameter, variabel tersebut
harus bersifat global. Fungsi satu baris dapat melihat (mengakses)
variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Namun, parameter yang ditetapkan nilainya (*assigned parameter*) akan
menimpa nilai global tersebut.


Jika argumen tersebut tidak ada dalam daftar parameter yang telah
ditentukan sebelumnya (*pre-defined parameters*), argumen itu harus
dideklarasikan dengan `:=`!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan dengan `&amp;=`. Fungsi tersebut
didefinisikan di Euler maupun Maxima, dan berfungsi di kedua
lingkungan tersebut. Ekspresi pendefinisinya dijalankan melalui Maxima
sebelum pendefinisian dilakukan.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


$$x^3-x\,e^ {- x }$$Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


$$\frac{e^ {- \frac{4}{3} }}{3}+\frac{16}{3}$$![images/EMT4aljabar-035.png](images/EMT4aljabar-035.png)

Fungsi tersebut juga dapat digunakan dalam ekspresi numerik. Tentu
saja, hal ini hanya akan berfungsi jika EMT dapat menginterpretasikan
semua yang ada di dalam fungsi tersebut.


\>g(5+g(1))


    178.635099908

Fungsi tersebut dapat digunakan untuk mendefinisikan fungsi atau
ekspresi simbolik lainnya.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


$$\frac{e^ {- c }\,\left(c^4\,e^{c}+4\,c+4\right)}{4}$$\>solve(&g(x),0.5)


    0.703467422498

Hal berikut ini juga dapat berfungsi, karena Euler menggunakan
ekspresi simbolik di dalam fungsi `g`, apabila Euler tidak menemukan
variabel simbolik `g` dan terdapat fungsi simbolik `g`.


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)


$$\left(2\,x-1\right)^{n}$$\>function Q(x,n) &= (x+2)^n; $&Q(x,n)


$$\left(x+2\right)^{n}$$\>$&P(x,4), $&expand(%)


$$16\,x^4-32\,x^3+24\,x^2-8\,x+1$$![images/EMT4aljabar-040.png](images/EMT4aljabar-040.png)

\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)


$$16\,x^4-31\,x^3+30\,x^2+4\,x+9$$![images/EMT4aljabar-042.png](images/EMT4aljabar-042.png)

\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)


$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$![images/EMT4aljabar-044.png](images/EMT4aljabar-044.png)

![images/EMT4aljabar-045.png](images/EMT4aljabar-045.png)

\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)


$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$![images/EMT4aljabar-047.png](images/EMT4aljabar-047.png)

![images/EMT4aljabar-048.png](images/EMT4aljabar-048.png)

\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)


$$\frac{\left(2\,x-1\right)^4}{x+2}$$![images/EMT4aljabar-050.png](images/EMT4aljabar-050.png)

![images/EMT4aljabar-051.png](images/EMT4aljabar-051.png)

\>function f(x) &= x^3-x; $&f(x)


$$x^3-x$$Dengan `&amp;=`, fungsi tersebut bersifat simbolik, dan dapat digunakan
dalam ekspresi simbolik lainnya.


\>$&integrate(f(x),x)


$$\int {\left(5\,x\right)(x)}{\;dx}$$Dengan `:=`, fungsi tersebut bersifat numerik. Contoh yang baik adalah
integral tentu seperti


$$f(x) = \int_1^x t^t , dt,$$yang tidak dapat dievaluasi secara simbolik.


Jika kita mendefinisikan ulang fungsi tersebut dengan kata kunci
`map`, fungsi ini dapat digunakan untuk vektor `x`. Secara internal,
fungsi tersebut dipanggil untuk semua nilai `x` satu per satu, dan
hasilnya disimpan ke dalam sebuah vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai bawaan (*default value*) untuk
parameternya.


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi tersebut dapat dipanggil dengan atau tanpa parameter
`base`.


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, dimungkinkan juga untuk menggunakan parameter yang
ditetapkan nilainya (*assigned parameters*).


\>mylog(E^2,base=E)


    2

Sering kali, kita ingin menggunakan fungsi untuk vektor di satu
tempat, dan untuk elemen individual di tempat lain. Hal ini
dimungkinkan dengan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


$$y^2-x\,y+y+x^2$$![images/EMT4aljabar-056.png](images/EMT4aljabar-056.png)

Fungsi simbolik semacam itu dapat digunakan untuk variabel simbolik.


Namun, fungsi tersebut juga dapat digunakan untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Terdapat juga fungsi simbolik murni, yang tidak dapat digunakan secara
numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


$$0$$![images/EMT4aljabar-058.png](images/EMT4aljabar-058.png)

Namun tentu saja, fungsi tersebut dapat digunakan dalam ekspresi
simbolik atau dalam pendefinisian fungsi simbolik.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


$$10\,\left(y^2+x\right)^3\,\left(9\,y^2+x+2\right)$$Sebagai ringkasan


* 
`&amp;=` mendefinisikan fungsi simbolik,

* 
`:=` mendefinisikan fungsi numerik,

* 
`&amp;&amp;=` mendefinisikan fungsi simbolik murni.


# Menyelesaikan Ekspresi

Ekspresi dapat diselesaikan secara numerik maupun secara simbolik.


Untuk menyelesaikan ekspresi sederhana dengan satu variabel, kita
dapat menggunakan fungsi `solve()`. Fungsi ini memerlukan nilai awal
untuk memulai pencarian. Secara internal, `solve()` menggunakan metode
sekan (*secant method*).


\>solve("x^2-2",1)


    1.41421356237

Hal ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi
berikut.


\>$&solve(x^2=2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(x^2-2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(a\*x^2+b\*x+c=0,x)


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,  a\,c}-b}{2\,a} \right] $$\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


$$\left[ \left[ x=-\frac{c\,e}{b\,\left(d-5\right)-a\,e} , y=\frac{c  \,\left(d-5\right)}{b\,\left(d-5\right)-a\,e} \right]  \right] $$\>px &= 4\*x^8+x^7-x^4-x; $&px


$$4\,x^8+x^7-x^4-x$$Sekarang kita mencari titik di mana nilai polinomial tersebut adalah
2. Pada fungsi `solve()`, nilai target bawaan (*default*) `y=0` dapat
diubah menggunakan variabel yang ditetapkan nilainya (*assigned
variable*).


Kita menggunakan `y=2` dan memeriksanya dengan mengevaluasi polinomial
tersebut pada hasil sebelumnya.


\>solve(px,1,y=2), px(%)


    Variable or function px not found.
    Error in:
    solve(px,1,y=2), px(%) ...
            ^

Menyelesaikan ekspresi simbolik dalam bentuk simbolik akan
mengembalikan sebuah daftar solusi. Kita menggunakan penyelesai
simbolik (*symbolic solver*) `solve()` yang disediakan oleh Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


$$\left[ x=\frac{1-\sqrt{5}}{2} , x=\frac{\sqrt{5}+1}{2} \right] $$Cara termudah untuk mendapatkan nilai numeriknya adalah dengan
mengevaluasi solusi tersebut secara numerik layaknya sebuah ekspresi.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk menggunakan solusi tersebut secara simbolik dalam ekspresi lain,
cara termudah adalah dengan menggunakan `with`.


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


$$0$$![images/EMT4aljabar-067.png](images/EMT4aljabar-067.png)

Menyelesaikan sistem persamaan secara simbolik dapat dilakukan dengan
vektor persamaan dan penyelesai simbolik (*symbolic solver*)
`solve()`. Jawabannya berupa daftar dari daftar persamaan (*list of
lists of equations*).


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


$$\left[ \left[ x=-1 , y=3 \right]  , \left[ x=1 , y=1 \right]  ,   \left[ x=0 , y=2 \right]  \right] $$Fungsi `f()` dapat melihat variabel global. Namun, sering kali kita
ingin menggunakan parameter lokal.


$$a^x-x^a = 0.1$$with a=3. 


\>function f(x,a) := x^a-a^x;


Salah satu cara untuk meneruskan parameter tambahan ke `f()` adalah
dengan menggunakan daftar (*list*) yang berisi nama fungsi dan
parameter-parameternya (cara lainnya adalah menggunakan parameter
titik koma).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Hal ini juga berlaku untuk ekspresi. Namun dalam kasus tersebut,
elemen daftar bernama (*named list element*) harus digunakan.
(Selengkapnya mengenai daftar (*list*) dapat dilihat pada tutorial
tentang sintaks EMT).


\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

# Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya,
melainkan dengan bantuan Maxima, artinya secara eksak (simbolik).
Perintah Maxima yang digunakan adalah fourier_elim(), yang harus
dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0


$$\left[ 1<x \right] \lor \left[ x<-1 \right] $$\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0


$$\left[ -1<x , x<1 \right] $$\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0


$$\left[ -1<x , x<1 \right] \lor \left[ 1<x \right] \lor \left[ x<-1   \right] $$\>$&fourier\_elim([x # 6],[x])


$$\left[ x<6 \right] \lor \left[ 6<x \right] $$\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian


$${\it emptyset}$$\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R


$${\it universalset}$$\>$&fourier\_elim([x^3 - 1 \> 0],[x])


$$\left[ 1<x , x^2+x+1>0 \right] \lor \left[ x<1 , -x^2-x-1>0   \right] $$\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


$$\left[ 1-2\,\cos x>0 \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan


$$\left[ y-5<x , x<y+7 , 10<y \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])


$$\left[ {\it max}\left(10 , x-7\right)<y , y<x+5 , 5<x \right] $$\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])


$$\left[ y+8<x , x<5-y , y<-\frac{3}{2} \right] $$\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])


$$\left[ y+8<x \right] \lor \left[ x<{\it min}\left(1 , 5-y\right)   \right] $$\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


$$\left[ x=12 \right] \lor \left[ 12<x \right] \lor \left[ x<9   \right] $$# Bahasa Matriks

Dokumentasi inti EMT memuat pembahasan mendetail mengenai bahasa
matriks Euler.


Vektor dan matriks dimasukkan menggunakan tanda kurung siku, dengan
elemen-elemen dipisahkan oleh tanda koma, dan baris-baris dipisahkan
oleh tanda titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Hasil kali matriks (*matrix product*) dilambangkan dengan tanda titik.


\>b=[3;4]


                3 
                4 

\>b' // transpose b


    [3,  4]

\>inv(A) //inverse A


               -2             1 
              1.5          -0.5 

\>A.b //perkalian matriks


               11 
               25 

\>A.inv(A)


                1             0 
                0             1 

Poin utama dari bahasa matriks adalah bahwa semua fungsi dan operator
bekerja elemen demi elemen.


\>A.A


                7            10 
               15            22 

\>A^2 //perpangkatan elemen2 A


                1             4 
                9            16 

\>A.A.A


               37            54 
               81           118 

\>power(A,3) //perpangkatan matriks


               37            54 
               81           118 

\>A/A //pembagian elemen-elemen matriks yang seletak


                1             1 
                1             1 

\>A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)


         0.333333      0.666667 
             0.75             1 

\>A\\b // hasilkali invers A dan b, A^(-1)b 


               -2 
              2.5 

\>inv(A).b


               -2 
              2.5 

\>A\\A   //A^(-1)A


                1             0 
                0             1 

\>inv(A).A


                1             0 
                0             1 

\>A\*A //perkalin elemen-elemen matriks seletak


                1             4 
                9            16 

Ini bukanlah hasil kali matriks (*matrix product*), melainkan
perkalian elemen demi elemen. Hal yang sama juga berlaku untuk vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operannya berupa vektor atau skalar, operan tersebut
akan diperluas secara alami (*expanded in the natural way*).


\>2\*A


                2             4 
                6             8 

Misalnya, jika operannya adalah vektor kolom, elemen-elemennya akan
diterapkan ke semua baris pada A.


\>[1,2]\*A


                1             4 
                3             8 

Jika operannya berupa vektor baris, elemen-elemennya akan diterapkan
ke semua kolom pada A.


\>A\*[2,3]


                2             6 
                6            12 

Kita dapat membayangkan perkalian ini seolah-olah vektor baris v telah
digandakan untuk membentuk matriks dengan ukuran yang sama seperti A.


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Hal ini juga berlaku untuk dua vektor di mana yang satu adalah vektor
baris dan yang lainnya adalah vektor kolom. Kita menghitung `i*j`
untuk `i,j` dari 1 hingga 5. Triknya adalah mengalikan `1:5` dengan
transposnya. Bahasa matriks Euler secara otomatis menghasilkan tabel
nilai.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

Sekali lagi, ingatlah bahwa ini bukanlah hasil kali matriks (*matrix
product*)!


\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

Bahkan operator seperti `&lt;` atau `==` bekerja dengan cara yang sama.


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

Misalnya, kita dapat menghitung jumlah elemen yang memenuhi kondisi
tertentu menggunakan fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator perbandingan, seperti '==', yang memeriksa
kesamaan.


Kita mendapatkan vektor yang berisi 0 dan 1, di mana 1 melambangkan
nilai benar (true).


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor semacam itu, fungsi 'nonzeros' memilih elemen-elemen yang
bukan nol.


Dalam kasus ini, kita mendapatkan indeks dari semua elemen yang lebih
besar dari 50.


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, kita dapat menggunakan vektor indeks ini untuk mendapatkan
nilai-nilai yang bersesuaian pada `t`.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, mari kita cari semua bilangan kuadrat dari 1 hingga
1000 yang kongruen dengan 5 modulo 11 dan 3 modulo 13.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya efektif untuk komputasi bilangan bulat
(*integer*). Secara internal, EMT menggunakan titik ambang presisi
ganda (*double precision floating point*). Namun, fitur ini sering
kali sangat berguna.


Kita dapat memeriksa keprimaan suatu bilangan. Mari kita cari tahu
berapa banyak bilangan kuadrat ditambah 1 yang merupakan bilangan
prima.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya bekerja untuk vektor. Untuk matriks, tersedia
fungsi mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

Fungsi ini mengembalikan indeks dari elemen-elemen yang bukan nol.


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks ini dapat digunakan untuk menetapkan elemen-elemen
tersebut ke suatu nilai tertentu.


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi `mset()` juga dapat menetapkan elemen-elemen pada indeks
tersebut sesuai dengan entri dari matriks lainnya.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Dan dimungkinkan juga untuk mendapatkan elemen-elemen tersebut dalam
bentuk vektor.


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi lain yang berguna adalah `extrema`, yang mengembalikan nilai
minimum dan maksimum pada setiap baris matriks beserta posisinya.


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

Kita dapat menggunakan ini untuk mengekstrak nilai maksimum pada
setiap baris.


\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Namun dengan `mget()`, kita dapat mengekstrak indeks-indeks tersebut
dan menggunakan informasi ini untuk mengekstrak elemen-elemen pada
posisi yang sama dari matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Fungsi Matriks Lainnya (Membangun Matriks)

Untuk membangun sebuah matriks, kita dapat menumpuk satu matriks di
atas matriks lainnya. Jika keduanya tidak memiliki jumlah kolom yang
sama, matriks yang lebih pendek akan diisi dengan nilai 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Demikian pula, kita dapat menggabungkan satu matriks dengan matriks
lainnya secara berdampingan, jika keduanya memiliki jumlah baris yang
sama.


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika keduanya tidak memiliki jumlah baris yang sama, matriks yang
lebih pendek akan diisi dengan nilai 0.


Terdapat pengecualian untuk aturan ini. Sebuah bilangan riil yang
digabungkan ke sebuah matriks akan digunakan sebagai kolom yang
seluruhnya diisi dengan bilangan riil tersebut.


\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

Dimungkinkan untuk membuat sebuah matriks dari vektor baris dan vektor
kolom.


\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

Tujuan utama dari hal ini adalah untuk menginterpretasikan sebuah
vektor ekspresi bagi vektor kolom.


\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

Untuk mengetahui ukuran dari matriks A, kita dapat menggunakan
fungsi-fungsi berikut.


\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

Untuk vektor, tersedia fungsi `length()`.


\>length(2:10)


    9

Terdapat banyak fungsi lain yang dapat menghasilkan matriks.


\>ones(2,2)


                1             1 
                1             1 

Ini juga dapat digunakan dengan satu parameter. Untuk mendapatkan
vektor dengan angka selain 1, gunakan cara berikut.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Selain itu, sebuah matriks yang berisi bilangan acak dapat dihasilkan
menggunakan fungsi `random` (distribusi seragam) atau `normal`
(distribusi Gauß).


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Dengan fungsi berikut, kita dapat menggunakan ini dan fungsi `dup`
untuk menulis fungsi `rep()`, yang mengulang sebuah vektor sebanyak
`n` kali.


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita uji.


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi `multdup()` menduplikasi elemen-elemen dari sebuah vektor.


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi `flipx()` dan `flipy()` membalik urutan baris atau kolom dari
sebuah matriks. Artinya, fungsi `flipx()` membalikkan matriks secara
horizontal.


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk rotasi, Euler menyediakan fungsi `rotleft()` dan `rotright()`.


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Fungsi khusus lainnya adalah drop(v,i), yang menghapus elemen-elemen
dengan indeks pada i dari vektor v.


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Perhatikan bahwa vektor `i` dalam `drop(v,i)` merujuk pada indeks dari
elemen-elemen di dalam `v`, bukan nilai dari elemen-elemen tersebut.
Jika Anda ingin menghapus elemen tertentu, Anda perlu menemukan
elemen-elemen tersebut terlebih dahulu. Fungsi `indexof(v,x)` dapat
digunakan untuk menemukan elemen `x` di dalam vektor `v` yang sudah
terurut.


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti yang dapat Anda lihat, tidak menjadi masalah jika menyertakan
indeks yang berada di luar jangkauan (seperti 0), indeks ganda, atau
indeks yang tidak terurut.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Terdapat beberapa fungsi khusus untuk mengatur diagonal atau untuk
menghasilkan matriks diagonal.


Kita mulai dengan matriks identitas.


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Kemudian kita atur diagonal bawah (-1) menjadi `1:4`.


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perhatikan bahwa kita tidak mengubah matriks `A`. Kita mendapatkan
matriks baru sebagai hasil dari fungsi `setdiag()`.


Berikut adalah fungsi yang menghasilkan matriks tridiagonal.


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal dari sebuah matriks juga dapat diekstrak dari matriks
tersebut. Untuk mendemonstrasikannya, kita menyusun ulang vektor 1:9
menjadi matriks 3x3.


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita dapat mengekstrak diagonalnya.


\>d=getdiag(A,0)


    [1,  5,  9]

Misalnya, kita dapat membagi matriks tersebut dengan diagonalnya.
Bahasa matriks secara otomatis memastikan bahwa vektor kolom `d`
diterapkan pada matriks baris demi baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vektorisasi

Hampir semua fungsi di Euler juga dapat bekerja untuk masukan matriks
dan vektor, kapan pun hal itu masuk akal.


Misalnya, fungsi `sqrt()` menghitung akar kuadrat dari semua elemen
pada vektor atau matriks tersebut.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Dengan demikian, Anda dapat dengan mudah membuat tabel nilai. Ini
adalah salah satu cara untuk memplot sebuah fungsi (alternatif lainnya
menggunakan ekspresi).


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan ini dan operator titik dua `a:delta:b`, vektor nilai fungsi
dapat dihasilkan dengan mudah.


Pada contoh berikut, kita menghasilkan vektor nilai `t[i]` dengan
jarak 0,1 dari -1 hingga 1. Kemudian kita menghasilkan vektor nilai
dari fungsi


$$s = t^3-t$$\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT memperluas operator untuk skalar, vektor, dan matriks dengan cara
yang jelas.


Misalnya, perkalian vektor kolom dengan vektor baris akan diperluas
menjadi matriks jika suatu operator diterapkan. Pada contoh berikut,
`v'` adalah vektor hasil transpos (sebuah vektor kolom).


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perhatikan bahwa hal ini sangat berbeda dari perkalian matriks.
Perkalian matriks dilambangkan dengan tanda titik "." dalam EMT.


\>(1:5).(1:5)'


    55

Secara bawaan, vektor baris dicetak dalam format ringkas.


\>[1,2,3,4]


    [1,  2,  3,  4]

Untuk matriks, operator khusus . melambangkan perkalian matriks, dan
A' melambangkan transpos. Matriks 1x1 dapat digunakan persis seperti
bilangan riil.


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk mentranspos sebuah matriks, kita menggunakan tanda apostrof
(`'`).


\>v=1:4; v'


                1 
                2 
                3 
                4 

Jadi, kita dapat menghitung perkalian matriks A dengan vektor b.


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perhatikan bahwa `v` masih merupakan vektor baris. Jadi, `v'.v`
berbeda dengan `v.v'`.


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

v.v' menghitung kuadrat dari norma v untuk vektor baris v. Hasilnya
adalah vektor 1x1, yang berfungsi persis seperti bilangan riil.


\>v.v'


    30

Terdapat juga fungsi `norm` (bersama dengan banyak fungsi Aljabar
Linear lainnya).


\>norm(v)^2


    30

Operators and functions obey the matrix language of Euler.


Here is a summary of the rules.


* 
A function applied to a vector or matrix is applied to each element.


* 
An operator operating on two matrices of same size is applied pairwise to
* the elements of the matrices.


* 
If the two matrices have different dimensions, both are expanded in a
* sensible way, so that they have the same size.


E.g., a scalar value times a vector multiplies the value with each element of
the vector. Or a matrix times a vector (with *, not .) expands the vector to
the size of the matrix by duplicating it.


The following is a simple case with the operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut adalah kasus yang lebih rumit. Perkalian vektor baris dengan
vektor kolom memperluas keduanya dengan cara menduplikasi.


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perhatikan bahwa perkalian skalar menggunakan perkalian matriks, bukan
tanda `*`!


\>v.v'


    14

Terdapat banyak fungsi untuk matriks. Kami memberikan daftar singkat.
Anda sebaiknya merujuk pada dokumentasi untuk informasi lebih lanjut
mengenai perintah-perintah ini.


`sum`, `prod` menghitung jumlah dan hasil kali dari baris-baris


`cumsum`, `cumprod` melakukan hal yang sama secara kumulatif


menghitung nilai ekstrem dari setiap baris


`extrema` mengembalikan sebuah vektor dengan informasi nilai ekstrem


`diag(A,i)` mengembalikan diagonal ke-`i`


`setdiag(A,i,v)` mengatur diagonal ke-`i`


`id(n)` matriks identitas


`det(A)` determinan


`charpoly(A)` polinomial karakteristik


`eigenvalues(A)` nilai eigen


\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

Operator `:` menghasilkan vektor baris dengan jarak yang sama, secara
opsional disertai dengan ukuran langkah.


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor, terdapat operator `|` dan `_`.


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen-elemen dari sebuah matriks dirujuk dengan `A[i,j]`.


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

Untuk vektor baris atau vektor kolom, `v[i]` adalah elemen ke-`i` dari
vektor tersebut. Untuk matriks, sintaks ini mengembalikan seluruh
baris ke-`i` dari matriks tersebut.


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks juga dapat berupa vektor baris dari indeks. `:` melambangkan
semua indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkat untuk `:` adalah dengan menghilangkan indeksnya sama
sekali.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk keperluan vektorisasi, elemen-elemen dari sebuah matriks dapat
diakses seolah-olah elemen-elemen tersebut adalah vektor.


\>A{4}


    4

Sebuah matriks juga dapat diratakan (*flattened*) menggunakan fungsi
`redim()`. Hal ini diimplementasikan di dalam fungsi `flatten()`.


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk menggunakan matriks sebagai tabel, mari kita atur ulang ke
format bawaan (*default*), dan hitung tabel nilai sinus dan kosinus.
Perhatikan bahwa sudut dinyatakan dalam radian secara bawaan.


\>defformat; w=0°:45°:360°; w=w'; deg(w)


                0 
               45 
               90 
              135 
              180 
              225 
              270 
              315 
              360 

Sekarang kita menambahkan kolom ke dalam sebuah matriks.


\>M = deg(w)|w|cos(w)|sin(w)


                0             0             1             0 
               45      0.785398      0.707107      0.707107 
               90        1.5708             0             1 
              135       2.35619     -0.707107      0.707107 
              180       3.14159            -1             0 
              225       3.92699     -0.707107     -0.707107 
              270       4.71239             0            -1 
              315       5.49779      0.707107     -0.707107 
              360       6.28319             1             0 

Dengan menggunakan bahasa matriks, kita dapat menghasilkan beberapa
tabel dari beberapa fungsi sekaligus.


Pada contoh berikut, kita menghitung `t[j]^i` untuk `i` dari `1`
hingga `n`. Kita memperoleh sebuah matriks, di mana setiap barisnya
adalah tabel dari `t^i` untuk satu nilai `i`. Artinya, matriks
tersebut memiliki elemen-elemen:


$$a_{i,j} = t_j^i, \quad 1 \le j \le 101, \quad 1 \le i \le n$$Sebuah fungsi yang tidak dapat bekerja untuk masukan vektor harus
"divektorisasi" (*vectorized*). Hal ini dapat dicapai dengan kata
kunci `map` dalam definisi fungsi. Dengan demikian, fungsi tersebut
akan dievaluasi untuk setiap elemen dari parameter vektor.


Integrasi numerik `integrate()` hanya bekerja untuk batas interval
skalar. Oleh karena itu, kita perlu melakukan vektorisasi terhadapnya.


\>function map f(x) := integrate("x^x",1,x)


Kata kunci `map` memvektorisasi fungsi tersebut. Fungsi ini sekarang
akan bekerja untuk vektor angka.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Submatriks dan Elemen Matriks

Untuk mengakses elemen matriks, gunakan notasi tanda kurung siku.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses satu baris penuh dari sebuah matriks.


\>A[2]


    [4,  5,  6]

Dalam kasus vektor baris atau vektor kolom, sintaks ini mengembalikan
sebuah elemen dari vektor tersebut.


.


\>v=1:3; v[2]


    2

Untuk memastikan Anda mendapatkan baris pertama pada matriks berukuran
`1xn` dan `mxn`, tentukan semua kolom dengan menggunakan indeks kedua
yang kosong.


\>A[2,]


    [4,  5,  6]

Jika indeksnya berupa vektor dari indeks, Euler akan mengembalikan
baris-baris yang bersesuaian dari matriks tersebut.


Di sini kita menginginkan baris pertama dan kedua dari `A`.


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat menyusun ulang `A` menggunakan vektor dari indeks.
Lebih tepatnya, kita tidak mengubah `A` di sini, melainkan menghitung
versi `A` yang telah disusun ulang.


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Trik pengindeksan ini juga berlaku untuk kolom.


Contoh ini memilih semua baris dari `A` serta kolom kedua dan ketiga.


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Sebagai singkatan, `:` melambangkan semua indeks baris atau kolom.


\>A[:,3]


                3 
                6 
                9 

Sebagai alternatif, biarkan indeks pertama kosong.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga dapat mengambil baris terakhir dari `A`.


\>A[-1]


    [7,  8,  9]

Sekarang mari kita ubah elemen-elemen dari `A` dengan menetapkan nilai
tertentu pada sebuah submatriks dari `A`. Hal ini benar-benar mengubah
matriks `A` yang tersimpan.


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat menetapkan sebuah nilai pada suatu baris dari `A`.


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan dapat menetapkan nilai pada sebuah submatriks asalkan
submatriks tersebut memiliki ukuran yang sesuai.


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa jalan pintas diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Sebuah peringatan: Indeks yang berada di luar batas akan mengembalikan
matriks kosong, atau pesan galat, bergantung pada pengaturan sistem.
Pengaturan bawaannya adalah pesan galat. Namun, perlu diingat bahwa
indeks negatif dapat digunakan untuk mengakses elemen-elemen matriks
dengan menghitung dari bagian akhir.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4] ...
        ^

# Pengurutan dan Pengacakan

Fungsi `sort()` mengurutkan sebuah vektor baris.


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Sering kali kita perlu mengetahui indeks dari vektor yang telah
diurutkan pada vektor aslinya. Hal ini dapat digunakan untuk menyusun
ulang vektor lain dengan cara yang sama.


Mari kita acak sebuah vektor.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks-indeks tersebut memuat urutan yang sesuai dari `v`.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Ini juga berlaku untuk vektor string.


\>s=["a","d","e","a","aa","e"]


    a
    d
    e
    a
    aa
    e

\>{ss,ind}=sort(s); ss


    a
    a
    aa
    d
    e
    e

Seperti yang Anda lihat, posisi entri ganda bersifat agak acak.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi `unique` mengembalikan daftar terurut dari elemen-elemen unik
suatu vektor.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Ini juga berlaku untuk vektor string.


\>unique(s)


    a
    aa
    d
    e

# Aljabar Linear

EMT memiliki banyak fungsi untuk menyelesaikan sistem linear, sistem
jarang (sparse), atau masalah regresi.


Untuk sistem linear `Ax=b`, Anda dapat menggunakan algoritma Gauss,
matriks invers, atau pencocokan linear (*linear fit*). Operator `A\b`
menggunakan salah satu versi dari algoritma Gauss.


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

Untuk contoh lainnya, kita membangkitkan matriks berukuran 200x200
beserta jumlah dari baris-barisnya. Kemudian, kita menyelesaikan
`Ax=b` menggunakan matriks invers. Kita mengukur galatnya sebagai
simpangan maksimum dari semua elemen terhadap 1, yang tentu saja
merupakan solusi yang benar.


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

Jika sistem tersebut tidak memiliki solusi, pencocokan linear (*linear
fit*) akan meminimalkan norma dari galat `Ax-b`.


\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Determinan dari matriks ini adalah 0.


\>det(A)


    0

# Matriks Simbolik

Maxima memiliki matriks simbolik. Tentu saja, Maxima dapat digunakan
untuk masalah aljabar linear sederhana semacam itu. Kita dapat
mendefinisikan matriks untuk Euler dan Maxima menggunakan `&amp;:=`, lalu
menggunakannya dalam ekspresi simbolik. Bentuk `[...]` yang biasa
digunakan untuk mendefinisikan matriks juga dapat dipakai di Euler
untuk mendefinisikan matriks simbolik.


\>A &= [a,1,1;1,a,1;1,1,a]; $A


$$\begin{pmatrix}a & 1 & 1 \\ 1 & a & 1 \\ 1 & 1 & a \\ \end{pmatrix}$$\>$&det(A), $&factor(%)


$$\left(a-1\right)^2\,\left(a+2\right)$$![images/EMT4aljabar-087.png](images/EMT4aljabar-087.png)

\>$&invert(A) with a=0


$$\begin{pmatrix}-\frac{1}{2} & \frac{1}{2} & \frac{1}{2} \\ \frac{1  }{2} & -\frac{1}{2} & \frac{1}{2} \\ \frac{1}{2} & \frac{1}{2} & -  \frac{1}{2} \\ \end{pmatrix}$$\>A &= [1,a;b,2]; $A


$$\begin{pmatrix}1 & a \\ b & 2 \\ \end{pmatrix}$$Seperti halnya semua variabel simbolik, matriks-matriks ini dapat
digunakan dalam ekspresi simbolik lainnya.


\>$&det(A-x\*ident(2)), $&solve(%,x)


$$\left[ x=\frac{3-\sqrt{4\,a\,b+1}}{2} , x=\frac{\sqrt{4\,a\,b+1}+3  }{2} \right] $$![images/EMT4aljabar-091.png](images/EMT4aljabar-091.png)

Nilai eigen juga dapat dihitung secara otomatis. Hasilnya berupa
sebuah vektor yang berisi dua vektor, yaitu nilai eigen dan
multiplisitasnya.


\>$&eigenvalues([a,1;1,a])


$$\left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]  \right] $$Untuk mengekstrak vektor eigen tertentu diperlukan pengindeksan yang
cermat.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


$$\left[ \left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]    \right]  , \left[ \left[ \left[ 1 , -1 \right]  \right]  , \left[   \left[ 1 , 1 \right]  \right]  \right]  \right] $$    
                                   [1, - 1]
    

Matriks simbolik dapat dievaluasi di Euler secara numerik, sama
seperti ekspresi simbolik lainnya.


\>A(a=4,b=5)


                1             4 
                5             2 

Dalam ekspresi simbolik, gunakan `with`.


\>$&A with [a=4,b=5]


$$\begin{pmatrix}1 & 4 \\ 5 & 2 \\ \end{pmatrix}$$Pengaksesan baris matriks simbolik bekerja persis seperti pada matriks
numerik.


\>$&A[1]


$$\left[ 1 , a \right] $$Sebuah ekspresi simbolik dapat memuat penetapan nilai (assignment).
Dan hal itu mengubah matriks A.


\>&A[1,1]:=t+1; $&A


$$\begin{pmatrix}t+1 & a \\ b & 2 \\ \end{pmatrix}$$Terdapat fungsi-fungsi simbolik di Maxima untuk membuat vektor dan
matriks. Untuk hal ini, silakan merujuk pada dokumentasi Maxima atau
tutorial mengenai Maxima di EMT.


\>v &= makelist(1/(i+j),i,1,3); $v


$$\left[ \frac{1}{j+1} , \frac{1}{j+2} , \frac{1}{j+3} \right] $$\>B &:= [1,2;3,4]; $B, $&invert(B)


$$\begin{pmatrix}-2 & 1 \\ \frac{3}{2} & -\frac{1}{2} \\   \end{pmatrix}$$![images/EMT4aljabar-099.png](images/EMT4aljabar-099.png)

Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi
lebih lanjut mengenai Maxima, lihat pengantar tentang Maxima.


\>$&invert(B)()


               -2             1 
              1.5          -0.5 

Euler juga memiliki fungsi tangguh `xinv()`, yang melakukan upaya
komputasi lebih besar dan menghasilkan nilai yang lebih akurat.


Perhatikan bahwa dengan `&amp;:=`, matriks `B` telah didefinisikan sebagai
matriks simbolik dalam ekspresi simbolik dan sebagai matriks numerik
dalam ekspresi numerik. Jadi, kita dapat menggunakannya di sini.


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Misalnya, nilai eigen dari `A` dapat dihitung secara numerik.


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

Atau secara simbolik. Lihat tutorial mengenai Maxima untuk detail
mengenai hal ini.


\>$&eigenvalues(@A)


$$\left[ \left[ \frac{15-3\,\sqrt{33}}{2} , \frac{3\,\sqrt{33}+15}{2}   , 0 \right]  , \left[ 1 , 1 , 1 \right]  \right] $$# Nilai Numerik dalam Ekspresi Simbolik

Ekspresi simbolik hanyalah sebuah untai (*string*) yang berisi suatu
ekspresi. Jika kita ingin mendefinisikan suatu nilai baik untuk
ekspresi simbolik maupun untuk ekspresi numerik, kita harus
menggunakan `&amp;:=`.


\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

Masih terdapat perbedaan antara bentuk numerik dan bentuk simbolik.
Saat memindahkan matriks ke dalam bentuk simbolik, pendekatan pecahan
akan digunakan untuk bilangan riil.


\>$&A


$$\begin{pmatrix}1 & \frac{1146408}{364913} \\ 4 & 5 \\ \end{pmatrix}$$Untuk menghindari hal ini, tersedia fungsi `"mxmset(variable)"`.


\>mxmset(A); $&A


$$\begin{pmatrix}1 & 3.141592653589793 \\ 4 & 5 \\ \end{pmatrix}$$Maxima juga dapat melakukan komputasi dengan bilangan titik ambang
(*floating-point*), dan bahkan dengan bilangan titik ambang besar
(*bigfloat*) hingga 32 digit. Namun, proses evaluasinya jauh lebih
lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


$$1.414213562373095$$![images/EMT4aljabar-104.png](images/EMT4aljabar-104.png)

Presisi bilangan titik ambang besar (*bigfloat*) tersebut dapat
diubah.


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Sebuah variabel numerik dapat digunakan dalam ekspresi simbolik apa
pun dengan menggunakan `"@var"`.


Perhatikan bahwa hal ini hanya diperlukan jika variabel tersebut telah
didefinisikan dengan `":="` atau `"="` sebagai variabel numerik.


\>B:=[1,pi;3,4]; $&det(@B)


$$-5.424777960769379$$# Demo - Suku Bunga

Di bawah ini, kita menggunakan Euler Math Toolbox (EMT) untuk
penghitungan suku bunga. Kita melakukannya secara numerik maupun
simbolik untuk menunjukkan bagaimana Euler dapat digunakan untuk
menyelesaikan permasalahan dunia nyata.


Misalkan Anda memiliki modal awal sebesar 5000 (katakanlah dalam
dolar).


\>K=5000


    5000

Sekarang kita asumsikan suku bunga sebesar 3% per tahun. Mari kita
tambahkan satu bunga sederhana dan hitung hasilnya.


\>K\*1.03


    5150

Euler juga akan memahami sintaks berikut ini.


\>K+K\*3%


    5150

Namun, lebih mudah menggunakan faktornya


\>q=1+3%, K\*q


    1.03
    5150

Untuk 10 tahun, kita cukup mengalikan faktor-faktor tersebut dan
mendapatkan nilai akhir dengan bunga majemuk.


\>K\*q^10


    6719.58189672

Untuk keperluan kita, kita dapat mengatur formatnya menjadi 2 digit di
belakang titik desimal.


\>format(12,2); K\*q^10


        6719.58 

Mari kita cetak nilai tersebut yang dibulatkan menjadi 2 digit dalam
sebuah kalimat lengkap.


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil antara dari tahun ke-1
hingga tahun ke-9? Untuk hal ini, bahasa matriks Euler sangat
membantu. Anda tidak perlu menulis perulangan (*loop*), melainkan
cukup memasukkan


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana keajaiban ini bekerja? Pertama, ekspresi `0:10` menghasilkan
sebuah vektor bilangan bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Kemudian, semua operator dan fungsi dalam Euler dapat diterapkan pada
vektor secara elemen demi elemen. Jadi


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

merupakan vektor dari faktor-faktor $q^0$ hingga $q^{10}$. Vektor ini
dikalikan dengan $K$, sehingga kita memperoleh vektor nilai-nilainya.


\>VK=K\*q^(0:10);


Tentu saja, cara yang realistis untuk menghitung suku bunga ini adalah
dengan membulatkannya ke sen terdekat setelah setiap tahun. Mari kita
tambahkan sebuah fungsi untuk hal ini.


\>function oneyear (K) := round(K\*q,2)


Mari kita bandingkan kedua hasil tersebut, dengan dan tanpa
pembulatan.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Kini tidak ada rumus sederhana untuk tahun ke-n, dan kita harus
melakukan perulangan (*loop*) selama tahun-tahun tersebut. Euler
menyediakan banyak solusi untuk hal ini.


Cara termudah adalah dengan fungsi `iterate`, yang melakukan iterasi
pada suatu fungsi yang diberikan sebanyak beberapa kali.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kita dapat mencetaknya dengan cara yang mudah dibaca, menggunakan
format kita dengan jumlah angka desimal yang tetap.


\>VKr'


        5000.00 
        5150.00 
        5304.50 
        5463.64 
        5627.55 
        5796.38 
        5970.27 
        6149.38 
        6333.86 
        6523.88 
        6719.60 

Untuk mendapatkan elemen tertentu dari vektor, kita menggunakan indeks
di dalam tanda kurung siku.


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

Yang mengejutkan, kita juga dapat menggunakan vektor indeks. Ingatlah
bahwa `1:3` menghasilkan vektor `[1,2,3]`.


Mari kita bandingkan elemen terakhir dari nilai yang dibulatkan dengan
nilai penuhnya.


\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

Perbedaannya sangat kecil.


# Penyelesaian Persamaan

Sekarang kita akan menggunakan fungsi yang lebih lanjut, yang
menambahkan sejumlah uang tertentu setiap tahunnya.


\>function onepay (K) := K\*q+R


Kita tidak perlu menentukan `q` atau `R` untuk pendefinisian fungsi
tersebut. Hanya saat kita menjalankan perintahnya, kita harus
mendefinisikan nilai-nilai ini. Kita pilih `R=200`.


\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Bagaimana jika kita mengurangi jumlah yang sama setiap tahunnya?


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Kita dapat melihat bahwa jumlah uangnya terus berkurang. Jelas saja,
jika kita hanya mendapatkan bunga sebesar 150 pada tahun pertama,
tetapi mengambil 200, kita akan kehilangan uang setiap tahunnya.


Bagaimana kita dapat menentukan berapa tahun uang tersebut akan
bertahan? Kita harus menulis sebuah perulangan (*loop*) untuk hal ini.
Cara termudah adalah dengan melakukan iterasi cukup lama.


\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Dengan menggunakan bahasa matriks, kita dapat menentukan nilai negatif
pertama dengan cara berikut.


\>min(nonzeros(VKR<0))


          48.00 

Alasannya adalah karena `nonzeros(VKR&lt;0)` mengembalikan sebuah vektor
indeks $i$, di mana `VKR[i]&lt;0`, dan `min` menghitung indeks
terkecilnya.


Karena vektor selalu dimulai dari indeks 1, maka jawabannya adalah 47
tahun.


Fungsi `iterate()` memiliki satu trik lagi. Fungsi ini dapat menerima
kondisi akhir (*end condition*) sebagai argumen. Kemudian, fungsi
tersebut akan mengembalikan nilai akhir beserta jumlah iterasinya.


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

Mari kita coba menjawab pertanyaan yang lebih ambigu. Asumsikan kita
mengetahui bahwa nilainya adalah 0 setelah 50 tahun. Berapakah suku
bunganya?


Ini adalah pertanyaan yang hanya dapat dijawab secara numerik. Di
bawah ini, kita akan menurunkan rumus-rumus yang diperlukan. Anda akan
melihat bahwa tidak ada rumus sederhana untuk menghitung suku bunga
tersebut. Namun untuk saat ini, kita mengincar solusi numerik terlebih
dahulu.


Langkah pertama adalah mendefinisikan sebuah fungsi yang melakukan
iterasi sebanyak $n$ kali. Kita menambahkan semua parameter ke dalam
fungsi ini.


\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


Iterasinya sama persis seperti di atas


$$x_{n+1} = x_n \cdot \left(1+ \frac{P}{100}\right) + R$$Namun, kita tidak lagi menggunakan nilai global dari `R` dalam
ekspresi kita. Fungsi-fungsi seperti `iterate()` memiliki trik khusus
di Euler. Anda dapat meneruskan nilai-nilai variabel di dalam ekspresi
sebagai parameter titik koma (*semicolon parameters*). Dalam hal ini
adalah `P` dan `R`.


Selain itu, kita hanya tertarik pada nilai terakhirnya saja. Jadi,
kita mengambil indeks `[-1]`.


Mari kita coba lakukan pengujian.


\>f(5000,-200,3,47)


         -19.83 

Sekarang kita dapat menyelesaikan permasalahan kita.


\>solve("f(5000,-200,x,50)",3)


           3.15 

Rutin `solve` menyelesaikan `expression=0` untuk variabel `x`.
Jawabannya adalah 3,15% per tahun. Kita mengambil nilai awal sebesar
3% untuk algoritma tersebut. Fungsi `solve()` selalu membutuhkan
sebuah nilai awal.


Kita dapat menggunakan fungsi yang sama untuk menyelesaikan pertanyaan
berikut: Berapa banyak yang dapat kita ambil per tahun agar modal awal
habis setelah 20 tahun dengan asumsi suku bunga sebesar 3% per tahun.


\>solve("f(5000,x,3,20)",-200)


        -336.08 

Perhatikan bahwa Anda tidak dapat menyelesaikan persamaan untuk
mencari jumlah tahun, karena fungsi kita mengasumsikan $n$ sebagai
nilai bilangan bulat (*integer*).


## Solusi Simbolik untuk Masalah Suku Bunga

Kita dapat menggunakan bagian simbolik dari Euler untuk mempelajari
masalah ini. Pertama-tama, kita mendefinisikan fungsi `onepay()` kita
secara simbolik.


\>function op(K) &= K\*q+R; $&op(K)


$$R+q\,K$$Kita sekarang dapat melakukan iterasi terhadap hal ini.


\>$&op(op(op(op(K)))), $&expand(%)


$$q^3\,R+q^2\,R+q\,R+R+q^4\,K$$![images/EMT4aljabar-109.png](images/EMT4aljabar-109.png)

Kita melihat adanya sebuah pola. Setelah $n$ periode, kita mendapatkan


$$K_n = q^n K + R (1+q+\ldots+q^{n-1}) = q^n K + \frac{q^n-1}{q-1} R$$

Rumus tersebut merupakan rumus deret geometri, yang sudah dikenal oleh
Maxima.


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


$$\sum_{k=0}^{n-1}{q^{k}}=\frac{q^{n}-1}{q-1}$$Ini agak rumit. Penjumlahan tersebut dievaluasi dengan bendera
(*flag*) `"simpsum"` untuk menyederhanakannya menjadi bentuk hasil
bagi.


Mari kita buat sebuah fungsi untuk hal ini.


\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K  \,\left(\frac{P}{100}+1\right)^{n}$$Fungsi tersebut melakukan hal yang sama seperti fungsi `f` kita
sebelumnya. Namun, fungsi ini jauh lebih efektif.


\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

Kita sekarang dapat menggunakannya untuk menanyakan waktu $n$.
Kapankah modal kita akan habis? Tebakan awal kita adalah 30 tahun.


\>solve("fs(5000,-330,3,x)",30)


          20.51 

Jawaban ini menyatakan bahwa nilainya akan menjadi negatif setelah 21
tahun.


Kita juga dapat menggunakan sisi simbolik dari Euler untuk menghitung
rumus-rumus pembayaran.


Asumsikan kita mendapatkan pinjaman sebesar $K$, dan melakukan
pembayaran sebanyak $n$ kali sebesar $R$ (dimulai setelah tahun
pertama) yang menyisakan sisa utang sebesar $K_n$ (pada saat
pembayaran terakhir dilakukan). Rumus untuk hal ini sudah jelas yaitu


\>equ &= fs(K,R,P,n)=Kn; $&equ


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K  \,\left(\frac{P}{100}+1\right)^{n}={\it Kn}$$Biasanya rumus ini dinyatakan dalam bentuk


$$i = \frac{P}{100}$$\>equ &= (equ with P=100\*i); $&equ


$$\frac{\left(\left(i+1\right)^{n}-1\right)\,R}{i}+\left(i+1\right)^{  n}\,K={\it Kn}$$Kita dapat menyelesaikan persamaan tersebut untuk mencari nilai
cicilan $R$ secara simbolik.


\>$&solve(equ,R)


$$\left[ R=\frac{i\,{\it Kn}-i\,\left(i+1\right)^{n}\,K}{\left(i+1  \right)^{n}-1} \right] $$Seperti yang dapat Anda lihat dari rumus tersebut, fungsi ini
menghasilkan galat titik ambang (*floating point error*) untuk nilai
$i=0$. Meskipun demikian, Euler tetap memplot grafiknya.


Tentu saja, kita memiliki limit berikut.


\>$&limit(R(5000,0,x,10),x,0)


$$\lim_{x\rightarrow 0}{R\left(5000 , 0 , x , 10\right)}$$Jelas bahwa tanpa bunga, kita harus melunasi sebanyak 10 kali angsuran
sebesar 500.


Persamaan tersebut juga dapat diselesaikan untuk mencari nilai $n$.
Bentuknya akan terlihat lebih rapi jika kita menerapkan beberapa
penyederhanaan padanya.


\>fn &= solve(equ,n) | ratsimp; $&fn


$$\left[ n=\frac{\log \left(\frac{R+i\,{\it Kn}}{R+i\,K}\right)}{  \log \left(i+1\right)} \right] $$# 5 Soal beserta penyelesaiannya

## Soal 1: Mencari Suku Bunga ($P$) secara Numerik

Seorang investor memiliki modal awal sebesar $K = 100.000$. Setiap
tahun ia melakukan penarikan dana tetap sebesar $R = -5.000$ (tanda
negatif menunjukkan penarikan). Setelah $n = 50$ tahun, modal tersebut
tepat habis ($K_{50} = 0$). Berapa persen suku bunga tahunan ($P$)
yang dibutuhkan agar skenario ini terpenuhi? (Gunakan tebakan awal $P
= 3\%$).


$$K_n = K\left(1 + \frac{P}{100}\right)^n + R \frac{\left(1 + \frac{P}{100}\right)^n - 1}{\frac{P}{100}} = 0$$$$100.000\left(1 + \frac{P}{100}\right)^{50} - 5.000 \frac{\left(1 + \frac{P}{100}\right)^{50} - 1}{\frac{P}{100}} = 0$$\>function f(K,P,R,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1];

\>solve("f(100000,x,-5000,50)",3)


           4.43 

Hasil: 4.4329 (Suku bunga tahunan yang dibutuhkan adalah sebesar
$4,43\%$ per tahun).


## Soal 2 Matriks: Sistem Persamaan Linear, Determinan, dan Invers.

$$\text{Diketahui matriks koefisien } A \text{ dan vektor konstanta } b \text{ berikut:}$$$$A = \begin{pmatrix} 4 & -1 & 1 \\ -1 & 3 & -2 \\ 1 & -2 & 3 \end{pmatrix}, \quad b = \begin{pmatrix} 8 \\ -1 \\ 6 \end{pmatrix}$$$$\text{Tentukan: (1) Determinan } \det(A) \text{, (2) Matriks invers } A^{-1} \text{, (3) Solusi } x \text{ dari sistem } Ax = b$$\>A = [4, -1, 1; -1, 3, -2; 1, -2, 3];

\>b = [8; -1; 6];

\>det(A)


    18

\>inv(A)


         0.277778     0.0555556    -0.0555556 
        0.0555556      0.611111      0.388889 
       -0.0555556      0.388889      0.611111 

\>x = A\\b


          1.83333 
          2.16667 
          2.83333 

## Soal 3 Pertidaksamaan: Kuadrat dan Rasional

$$\text{Tentukan himpunan penyelesaian dari dua pertidaksamaan berikut dalam bilangan riil } (x \in \mathbb{R}):$$$$\text{1. Pertidaksamaan Kuadrat: } x^2 - 4x - 5 \le 0$$$$\text{2. Pertidaksamaan Rasional: } \frac{x + 2}{x - 3} > 2$$\>&load(solve\_rat\_ineq);

\>&solve\_rat\_ineq(x^2 - 4\*x - 5 <= 0)


    
                             [[x &gt;= - 1, x &lt;= 5]]
    

$$\text{Kesimpulan: Himpunan penyelesaian untuk bilangan riil } x \text{ berada pada interval tertutup } [-1, 5] \text{ atau dapat dituliskan sebagai } \{x \in \mathbb{R} \mid -1 \le x \le 5\}.$$\>&solve\_rat\_ineq((x + 2)/(x - 3) \> 2)


    
                               [[x &gt; 3, x &lt; 8]]
    

$$\text{Kesimpulan: Himpunan penyelesaian untuk bilangan riil } x \text{ berada pada interval terbuka } (3, 8) \text{ atau dapat dituliskan sebagai } \{x \in \mathbb{R} \mid 3 < x < 8\} \text{ (dengan syarat penyebut } x \neq 3\text{).}$$## Soal 4 Persamaan: Kuadrat dan Raisonal

$$\text{Tentukan himpunan penyelesaian dari dua persamaan berikut dalam bilangan riil } (x \in \mathbb{R}):$$$$\text{1. Persamaan Kuadrat: } 2x^2 - 5x - 3 = 0$$$$\text{2. Persamaan Rasional: } \frac{3x - 1}{x + 2} = 2$$\>&solve(2\*x^2 - 5\*x - 3 = 0, x)


    
                                             1
                               [x = 3, x = - -]
                                             2
    

$$\text{Kesimpulan 1: Himpunan penyelesaian untuk bilangan riil } x \text{ dari persamaan kuadrat tersebut adalah } \left\{-\frac{1}{2}, 3\right\} \text{ atau dapat dituliskan sebagai } x = -\frac{1}{2} \text{ dan } x = 3.$$\>&solve((3\*x - 1)/(x + 2) = 2, x)


    
                                   [x = 5]
    

$$\text{Kesimpulan 2: Himpunan penyelesaian untuk bilangan riil } x \text{ dari persamaan rasional tersebut adalah } \{5\} \text{ atau } x = 5 \text{ (dengan syarat penyebut } x \neq -2\text{).}$$## Soal 5 Vektorisasi: Evaluasi Fungsi, Operasi Elemen-demi-Elemen,

dan Akumulasi


$$\text{Diberikan vektor titik } x = [1, 2, 3, 4, 5] \text{ dan fungsi } f(x) = \frac{x^2 + 2x}{x + 1}.$$$$\text{1. Hitunglah nilai vektor } y = f(x) \text{ secara langsung menggunakan operasi vektorisasi (tanpa perulangan/loop).}$$$$\text{2. Hitunglah jumlah total seluruh elemen vektor } y \text{ tersebut } \left(\sum_{i=1}^{5} y_i\right).$$\>x = 1:5


    [1,  2,  3,  4,  5]

\>y = (x^2 + 2\*x)/(x + 1)


    [1.5,  2.66667,  3.75,  4.8,  5.83333]

$$\text{Kesimpulan 1: Dengan operasi vektorisasi pada } x = [1, 2, 3, 4, 5]\text{, diperoleh vektor hasil } y = [1,5;\; 2,6667;\; 3,75;\; 4,8;\; 5,8333] \text{ atau dalam pecahan eksak } \left[\frac{3}{2}, \frac{8}{3}, \frac{15}{4}, \frac{24}{5}, \frac{35}{6}\right].$$\>total = sum(y)


    18.55

$$\text{Kesimpulan 2: Jumlah total seluruh elemen pada vektor } y \text{ adalah } \sum_{i=1}^{5} y_i = 18,55 \text{ atau } \frac{371}{20}.$$