# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan tentang cara menggambar berbagaikurva dan
grafik 2D dengan software EMT. EMT menyediakan fungsi plot2d() untuk
menggambar berbagai kurva dan grafik dua dimensi (2D).


## Plot Dasar



Terdapat fungsi-fungsi plot yang sangat mendasar. Ada koordinat layar
(screen coordinates), yang rentangnya selalu dari 0 hingga 1024 pada
setiap sumbunya, tidak peduli apakah layarnya berbentuk persegi atau
tidak. Dan ada koordinat plot (plot coordinates), yang dapat diatur
menggunakan setplot(). Pemetaan di antara kedua koordinat tersebut
bergantung pada jendela plot saat ini. Misalnya, fungsi bawaan
shrinkwindow() menyisakan ruang untuk label sumbu dan judul plot.


Pada contoh tersebut, kita hanya menggambar beberapa garis acak dalam
berbagai warna. Untuk detail mengenai fungsi-fungsi ini, pelajari
fungsi-fungsi inti (core functions) dari EMT.


\>clg; // clear screen

\>window(0,0,1024,1024); // use all of the window

\>setplot(0,1,0,1); // set plot coordinates

\>hold on; // start overwrite mode

\>n=100; X=random(n,2); Y=random(n,2);  // get random points

\>colors=rgb(random(n),random(n),random(n)); // get random colors

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot

\>hold off; // end overwrite mode

\>insimg; // insert to notebook


![images/EMT4Plot2D-001.png](images/EMT4Plot2D-001.png)

\>pereset;


    Variable pereset not found!
    Error in:
    pereset; ...
           ^

Grafik perlu ditahan (hold), karena perintah plot() akan membersihkan
jendela plot.


Untuk menghapus semua yang telah kita lakukan, kita menggunakan
reset(). 


Untuk menampilkan gambar hasil plot di layar notebook, perintah
plot2d() dapat diakhiri dengan titik dua (:). Cara lain adalah
perintah plot2d() diakhiri dengan titik koma (;), kemudian menggunakan
perintah insimg() untuk menampilkan gambar hasil plot.


Sebagai contoh lain, kita menggambar sebuah plot sebagai sisipan
(inset) di dalam plot lainnya. Hal ini dilakukan dengan mendefinisikan
jendela plot yang lebih kecil. Perhatikan bahwa jendela ini tidak
menyediakan ruang untuk label sumbu di luar jendela plot. Kita harus
menambahkan sedikit margin sesuai kebutuhan. Perhatikan juga bahwa
kita menyimpan dan memulihkan jendela penuh, serta menahan (hold) plot
saat ini selagi kita menggambar plot sisipannya.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/EMT4Plot2D-002.png](images/EMT4Plot2D-002.png)

\>hold off;

\>window(ow);


Plot dengan banyak gambar (multiple figures) dibuat dengan cara yang
sama. Terdapat fungsi utilitas figure() untuk keperluan ini.


## Aspek Plot (Plot Aspect)

Plot bawaan (default) menggunakan jendela plot berbentuk persegi. Anda
dapat mengubahnya dengan fungsi aspect(). Jangan lupa untuk mengatur
ulang (reset) aspeknya setelah selesai. Anda juga dapat mengubah
pengaturan bawaan ini melalui menu dengan memilih "Set Aspect" ke
rasio aspek tertentu atau sesuai dengan ukuran jendela grafik saat
ini.


Namun, Anda juga dapat mengubahnya hanya untuk satu plot saja. Untuk
itu, ukuran area plot saat ini diubah, dan jendelanya diatur
sedemikian rupa sehingga label memiliki ruang yang cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/EMT4Plot2D-003.png](images/EMT4Plot2D-003.png)

\>aspect();

\>reset;


Fungsi reset() memulihkan pengaturan awal (default) plot termasuk
rasio aspeknya.


# Plot 2D di Euler

EMT Math Toolbox memiliki fitur plot dalam 2D, baik untuk data maupun
fungsi. EMT menggunakan fungsi plot2d. Fungsi ini dapat menggambar
grafik fungsi dan data.


Dimungkinkan juga untuk membuat plot di Maxima menggunakan Gnuplot
atau di Python menggunakan Matplotlib (Math Plot Lib).


Euler dapat menggambar plot 2D untuk:


- ekspresi,


* 
fungsi,

* 
variabel, atau kurva berparameter,


* 
vektor nilai x-y,


* 
sebaran titik (clouds of points) pada bidang,

* 

* kurva implisit dengan garis ketinggian (levels) atau daerah ketinggian
* (level regions),


* 
fungsi kompleks.


Gaya plot (plot styles) mencakup berbagai gaya untuk garis dan titik,
diagram batang (bar plots), dan plot berarsir (shaded plots).


# Plot Ekspresi atau Variabel

Sebuah ekspresi tunggal dalam variabel "x" (misalnya "4*x^2") atau
nama sebuah fungsi (misalnya "f") akan menghasilkan grafik dari fungsi
tersebut.


Berikut adalah contoh paling dasar, yang menggunakan rentang bawaan
(default) dan mengatur rentang y yang sesuai agar pas dengan plot
fungsi tersebut.


Catatan: Jika Anda mengakhiri baris perintah dengan tanda titik dua
(:), plot akan disisipkan ke dalam jendela teks. Jika tidak, tekan TAB
untuk melihat plot apabila jendela plot tertutup.


\>plot2d("x^2"):


![images/EMT4Plot2D-004.png](images/EMT4Plot2D-004.png)

\>aspect(1.5); plot2d("x^3-x"):


![images/EMT4Plot2D-005.png](images/EMT4Plot2D-005.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris


![images/EMT4Plot2D-006.png](images/EMT4Plot2D-006.png)

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya gambar plot
menggunakan sumbu X dengan rentang nilai dari -2 sampai dengan 2. Untuk mengubah
rentang nilai X dan Y, Anda dapat menambahkan nilai-nilai batas X (dan Y) di
belakang ekspresi yang digambar.


The plot range is set with the following assigned parameters


* 
a,b: x-range (default -2,2)

* 
c,d: y-range (default: scale with values)

* 
r: alternatively a radius around the plot center

* 
cx,cy: the coordinates of the plot center (default 0,0)


\>plot2d("x^3-x",-1,2):


![images/EMT4Plot2D-007.png](images/EMT4Plot2D-007.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]


![images/EMT4Plot2D-008.png](images/EMT4Plot2D-008.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/EMT4Plot2D-009.png](images/EMT4Plot2D-009.png)

Alternatif dari penggunaan tanda titik dua adalah perintah
`insimg(lines)`, yang menyisipkan plot dengan menempati sejumlah baris
teks yang ditentukan.


Pada bagian pengaturan (*options*), plot dapat diatur agar muncul:


* 
di jendela terpisah yang ukurannya dapat diubah (*resizable
* window*),

* 
di dalam jendela notebook.


Gaya tampilan yang lebih beragam dapat diperoleh dengan menggunakan
perintah-perintah plot yang spesifik.


Bagaimanapun juga, tekan tombol **Tab** (*tabulator key*) untuk
melihat plot apabila jendelanya tertutup/tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah
`figure()`. Pada contoh tersebut, kita memplot `x^1` hingga `x^4` ke
dalam 4 bagian jendela. Perintah `figure(0)` mengembalikan jendela ke
pengaturan awal (*default*).


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/EMT4Plot2D-010.png](images/EMT4Plot2D-010.png)

Pada `plot2d()`, terdapat gaya alternatif yang tersedia dengan
parameter `grid=x`. Sebagai gambaran umum, kita menampilkan berbagai
gaya kisi (*grid*) tersebut dalam satu gambar (lihat bagian bawah
untuk perintah `figure()`). Gaya `grid=0` tidak disertakan. Gaya
tersebut tidak menampilkan kisi (*grid*) maupun bingkai (*frame*).


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/EMT4Plot2D-011.png](images/EMT4Plot2D-011.png)

Jika argumen pada `plot2d()` berupa sebuah ekspresi yang diikuti oleh
empat buah angka, angka-angka tersebut merupakan rentang (*range*)
sumbu x dan y untuk plot tersebut.


Sebagai alternatif, `a`, `b`, `c`, `d` dapat ditentukan sebagai
parameter yang ditetapkan secara langsung seperti `a=...`, dan
seterusnya.


Pada contoh berikut, kita mengubah gaya kisi (*grid style*),
menambahkan label, dan menggunakan label vertikal untuk sumbu y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/EMT4Plot2D-012.png](images/EMT4Plot2D-012.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/EMT4Plot2D-013.png](images/EMT4Plot2D-013.png)

Gambar-gambar yang dihasilkan dengan menyisipkan plot ke dalam jendela
teks akan disimpan di direktori yang sama dengan file notebook, yang
secara bawaan (*default*) berada di dalam subdirektori bernama
"images". Gambar-gambar tersebut juga digunakan saat melakukan ekspor
ke HTML.


Anda dapat dengan mudah menandai gambar mana saja dan menyalinnya ke
papan klip (*clipboard*) menggunakan **Ctrl-C**. Tentu saja, Anda juga
dapat mengekspor grafik saat ini menggunakan fungsi-fungsi yang ada di
menu *File*.


Fungsi atau ekspresi di dalam `plot2d` dievaluasi secara adaptif.
Untuk kecepatan yang lebih tinggi, matikan plot adaptif dengan
parameter `&lt;adaptive` dan tentukan jumlah subinterval dengan `n=...`.
Hal ini hanya diperlukan pada kasus-kasus yang jarang terjadi saja.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/EMT4Plot2D-014.png](images/EMT4Plot2D-014.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/EMT4Plot2D-015.png](images/EMT4Plot2D-015.png)

Perhatikan bahwa $x^x$ tidak terdefinisi untuk $x \le 0$. Fungsi
`plot2d` menangkap kesalahan (*error*) ini, dan mulai memplot segera
setelah fungsi tersebut terdefinisi. Hal ini berlaku untuk semua
fungsi yang menghasilkan nilai `NAN` di luar daerah definisinya
(*range of definition*).


\>plot2d("log(x)",-0.1,2):


![images/EMT4Plot2D-016.png](images/EMT4Plot2D-016.png)

Parameter `square=true` (atau `&gt;square`) memilih rentang-y (*y-range*)
secara otomatis sehingga hasilnya berupa jendela plot berbentuk
persegi. Perhatikan bahwa secara bawaan (*default*), Euler menggunakan
ruang persegi di dalam jendela plot.


\>plot2d("x^3-x",\>square):


![images/EMT4Plot2D-017.png](images/EMT4Plot2D-017.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/EMT4Plot2D-018.png](images/EMT4Plot2D-018.png)

Jika Anda memerlukan lebih banyak ruang untuk label sumbu y
(*y-labels*), panggil `shrinkwindow()` dengan parameter `smaller`,
atau tetapkan nilai positif untuk `"smaller"` di dalam `plot2d()`.


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


![images/EMT4Plot2D-019.png](images/EMT4Plot2D-019.png)

Ekspresi simbolik juga dapat digunakan, karena ekspresi tersebut
disimpan sebagai ekspresi string sederhana.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/EMT4Plot2D-020.png](images/EMT4Plot2D-020.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a; // define expression

\>plot2d(expr,-2,2): // plot from -2 to 2


![images/EMT4Plot2D-021.png](images/EMT4Plot2D-021.png)

\>plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)


![images/EMT4Plot2D-022.png](images/EMT4Plot2D-022.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // add another plot


![images/EMT4Plot2D-023.png](images/EMT4Plot2D-023.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle


![images/EMT4Plot2D-024.png](images/EMT4Plot2D-024.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // keep plot square


![images/EMT4Plot2D-025.png](images/EMT4Plot2D-025.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/EMT4Plot2D-026.png](images/EMT4Plot2D-026.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/EMT4Plot2D-027.png](images/EMT4Plot2D-027.png)

# Fungsi dalam Satu Parameter

Fungsi penggambaran (*plotting*) yang paling penting untuk plot bidang
(2D) adalah `plot2d()`. Fungsi ini diimplementasikan dalam bahasa
Euler pada file `"plot.e"`, yang dimuat secara otomatis saat program
dijalankan.


Berikut adalah beberapa contoh yang menggunakan fungsi. Sebagaimana
biasanya di EMT, pada fungsi yang beroperasi untuk fungsi atau
ekspresi lain, Anda dapat meneruskan parameter tambahan (selain `x`)
yang bukan merupakan variabel global ke dalam fungsi tersebut
menggunakan parameter titik koma (*semicolon parameters*) atau dengan
koleksi panggilan (*call collection*).


\>function f(x,a) := x^2/a+a\*x^2-x; // define a function

\>a=0.3; plot2d("f",0,1;a): // plot with a=0.3


![images/EMT4Plot2D-028.png](images/EMT4Plot2D-028.png)

\>plot2d("f",0,1;0.4): // plot with a=0.4


![images/EMT4Plot2D-029.png](images/EMT4Plot2D-029.png)

\>plot2d({{"f",0.2}},0,1): // plot with a=0.2


![images/EMT4Plot2D-030.png](images/EMT4Plot2D-030.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot with 0.1


![images/EMT4Plot2D-031.png](images/EMT4Plot2D-031.png)

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/EMT4Plot2D-032.png](images/EMT4Plot2D-032.png)

Berikut adalah ringkasan fungsi-fungsi yang dapat diterima:


* 
ekspresi atau ekspresi simbolik dalam variabel `x`

* 
fungsi atau fungsi simbolik berdasarkan namanya seperti `"f"`

* 
fungsi simbolik cukup dengan namanya saja `f`


Fungsi `plot2d()` juga menerima fungsi simbolik. Untuk fungsi
simbolik, menggunakan namanya saja sudah dapat berfungsi.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/EMT4Plot2D-033.png](images/EMT4Plot2D-033.png)

Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabelnya
saja sudah cukup untuk memplotnya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/EMT4Plot2D-034.png](images/EMT4Plot2D-034.png)

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/EMT4Plot2D-035.png](images/EMT4Plot2D-035.png)

Untuk gaya garis (*line style*), tersedia berbagai pilihan opsi:


* 
`style="..."`: Pilih dari `"-"`, `"--"`, `"-."`, `"."`, `".-."`,
* `"-.-"`.

* 
`color`: Lihat bagian di bawah ini untuk daftar warna.

* 
`thickness`: Nilai bawaannya (*default*) adalah 1.


Warna dapat dipilih sebagai salah satu dari warna bawaan (*default*),
atau sebagai warna RGB:


* 
`0..15`: indeks warna bawaan (*default*).

* 
konstanta warna: `white`, `black`, `red`, `green`, `blue`, `cyan`,
* `olive`, `lightgray`, `gray`, `darkgray`, `orange`, `lightgreen`,
* `turquoise`, `lightblue`, `lightorange`, `yellow`.

* 
`rgb(red,green,blue)`: parameter berupa bilangan real dalam rentang
* `[0,1]`.


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/EMT4Plot2D-036.png](images/EMT4Plot2D-036.png)

Berikut adalah tampilan dari warna-warna yang telah ditentukan
sebelumnya (*predefined colors*) pada EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/EMT4Plot2D-037.png](images/EMT4Plot2D-037.png)

Namun, Anda dapat menggunakan warna apa saja.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/EMT4Plot2D-038.png](images/EMT4Plot2D-038.png)

# Menggambar Beberapa Kurva pada bidang koordinat yang sama

Untuk memplot lebih dari satu fungsi (fungsi majemuk) ke dalam satu
jendela, hal ini dapat dilakukan dengan beberapa cara. Salah satu
metodenya adalah menggunakan parameter `&gt;add` pada beberapa
pemanggilan fungsi `plot2d` di semua baris perintah, kecuali pada
pemanggilan yang pertama. Kita sudah menggunakan fitur ini pada
contoh-contoh sebelumnya.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/EMT4Plot2D-039.png](images/EMT4Plot2D-039.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/EMT4Plot2D-040.png](images/EMT4Plot2D-040.png)

Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/EMT4Plot2D-041.png](images/EMT4Plot2D-041.png)

Kita menambahkan titik potong beserta labelnya (pada posisi `"cl"`
untuk rata tengah-kiri / *center left*), lalu menyisipkan hasilnya ke
dalam *notebook*. Kita juga menambahkan judul (*title*) pada plot
tersebut.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/EMT4Plot2D-042.png](images/EMT4Plot2D-042.png)

Pada demo berikut ini, kita memplot fungsi $\text{sinc}(x) =
\sin(x)/x$ beserta ekspansi Taylor ke-8 dan ke-16 nya. Kita menghitung
ekspansi ini menggunakan Maxima melalui ekspresi simbolik.


Plot ini dibuat melalui perintah multi-baris (*multi-line command*)
berikut dengan tiga kali pemanggilan fungsi `plot2d()`. Pemanggilan
kedua dan ketiga menggunakan penanda (*flag*) `&gt;add`, yang membuat
kedua plot tersebut mengikuti rentang sumbu dari plot sebelumnya.


Kita juga menambahkan kotak label (*label box*) untuk menjelaskan
fungsi-fungsi tersebut.


\>$taylor(sin(x)/x,x,0,4)


$$\frac{x^4}{120}-\frac{x^2}{6}+1$$\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/EMT4Plot2D-044.png](images/EMT4Plot2D-044.png)

Pada contoh berikut, kita menghasilkan polinomial Bernstein
(*Bernstein-Polynomials*).


$$B_i(x) = \binom{n}{i} x^i (1-x)^{n-i}$$\>plot2d("(1-x)^10",0,1); // plot first function

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


![images/EMT4Plot2D-046.png](images/EMT4Plot2D-046.png)

Metode kedua adalah menggunakan sepasang matriks nilai-x dan matriks
nilai-y yang berukuran sama.


Kita menghasilkan sebuah matriks nilai dengan satu polinomial
Bernstein di setiap barisnya. Untuk melakukan hal ini, kita cukup
menggunakan vektor kolom dari $i$. Silakan lihat bagian pengantar
mengenai bahasa matriks (*matrix language*) untuk mempelajari detail
lebih lanjut.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n is row vector, k is column vector

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y is a matrix then

\>plot2d(x,y):


![images/EMT4Plot2D-047.png](images/EMT4Plot2D-047.png)

Perhatikan bahwa parameter warna (`color`) dapat berupa sebuah vektor.
Jika demikian, setiap warna akan digunakan untuk masing-masing baris
pada matriks tersebut.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/EMT4Plot2D-048.png](images/EMT4Plot2D-048.png)

Metode lainnya adalah menggunakan vektor ekspresi (*string*). Anda
kemudian dapat menggunakan larik (*array*) warna, larik gaya garis
(*style*), dan larik ketebalan garis (*thickness*) dengan panjang yang
sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 


![images/EMT4Plot2D-049.png](images/EMT4Plot2D-049.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions


![images/EMT4Plot2D-050.png](images/EMT4Plot2D-050.png)

Kita bisa mendapatkan vektor semacam itu dari Maxima menggunakan
`makelist()` dan `mxm2str()`.


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // make list


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // get a vector of strings from the symbolic vector


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot functions


![images/EMT4Plot2D-051.png](images/EMT4Plot2D-051.png)

Alternatif lainnya adalah menggunakan bahasa matriks (*matrix
language*) dari Euler.


Jika suatu ekspresi menghasilkan sebuah matriks fungsi, dengan satu
fungsi pada setiap barisnya, semua fungsi tersebut akan diplot ke
dalam satu grafik yang sama.


Untuk melakukan hal ini, gunakan vektor parameter dalam bentuk vektor
kolom (*column vector*). Jika sebuah larik (*array*) warna
ditambahkan, larik warna tersebut akan diterapkan untuk setiap baris
pada plot.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/EMT4Plot2D-052.png](images/EMT4Plot2D-052.png)

Ekspresi dan fungsi satu baris (*one-line functions*) dapat membaca
variabel global.


Jika Anda tidak dapat menggunakan variabel global, Anda perlu
menggunakan fungsi dengan parameter tambahan, lalu meneruskan
parameter tersebut sebagai parameter titik koma (*semicolon
parameter*).


Pastikan untuk meletakkan semua parameter yang ditetapkan nilainya di
bagian akhir perintah `plot2d`. Pada contoh tersebut, kita meneruskan
`a=5` ke fungsi `f`, yang kemudian diplot dari `-10` hingga `10`.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/EMT4Plot2D-053.png](images/EMT4Plot2D-053.png)

Sebagai alternatif, gunakan sebuah koleksi (*collection*) yang berisi
nama fungsi beserta semua parameter tambahannya. Daftar khusus ini
disebut sebagai koleksi panggilan (*call collections*), dan merupakan
cara yang lebih disarankan untuk meneruskan argumen ke suatu fungsi
yang mana fungsi tersebut juga diteruskan sebagai argumen ke fungsi
lain.


Pada contoh berikut, kita menggunakan perulangan (*loop*) untuk
memplot beberapa fungsi (lihat tutorial mengenai pemrograman untuk
perulangan).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/EMT4Plot2D-054.png](images/EMT4Plot2D-054.png)

Kita bisa mendapatkan hasil yang sama dengan cara berikut menggunakan
bahasa matriks (*matrix language*) dari EMT. Setiap baris pada matriks
`f(x,a)` merepresentasikan satu fungsi. Selain itu, kita juga dapat
mengatur warna untuk setiap baris matriks tersebut. Klik dua kali pada
fungsi `getspectral()` untuk melihat penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/EMT4Plot2D-055.png](images/EMT4Plot2D-055.png)

Label Teks (*Text Labels*)


Dekorasi sederhana pada plot dapat berupa:


* 
Judul grafik menggunakan `title="..."`

* 
Label sumbu-x dan sumbu-y menggunakan `xl="..."`, `yl="..."`

* 
Label teks tambahan menggunakan `label("...",x,y)`


Perintah `label` akan memplot teks ke dalam grafik yang sedang aktif
pada koordinat plot `(x,y)`. Perintah ini juga dapat menerima argumen
posisi (*positional argument*).


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/EMT4Plot2D-056.png](images/EMT4Plot2D-056.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


![images/EMT4Plot2D-057.png](images/EMT4Plot2D-057.png)

Terdapat juga fungsi `labelbox()`, yang dapat menampilkan daftar
fungsi beserta keterangannya. Fungsi ini menerima vektor string
(*string*) dan vektor warna (*color*), dengan masing-masing satu
elemen untuk setiap fungsinya.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


![images/EMT4Plot2D-058.png](images/EMT4Plot2D-058.png)

Secara bawaan (*default*), kotak label tersebut tertambat (*anchored*)
di pojok kanan atas, tetapi menambahkan penanda `&gt;left` akan
menambatkannya di pojok kiri atas. Anda dapat memindahkannya ke posisi
mana pun yang Anda inginkan. Posisi tambatan (*anchor position*)
mengacu pada sudut kanan atas kotak tersebut, dan angka koordinatnya
merupakan pecahan (*fraction*) dari ukuran jendela grafik. Lebar
kotaknya akan menyesuaikan secara otomatis.


Untuk plot titik (*point plots*), kotak label ini juga dapat
digunakan. Tambahkan parameter `&gt;points`, atau sebuah vektor penanda
(*flags*), masing-masing satu untuk setiap label.


Pada contoh berikut, hanya terdapat satu fungsi. Oleh karena itu, kita
dapat langsung menggunakan string alih-alih vektor string. Kita juga
mengatur warna teksnya menjadi hitam untuk contoh ini.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/EMT4Plot2D-059.png](images/EMT4Plot2D-059.png)

Gaya plot seperti ini juga tersedia pada fungsi `statplot()`. Seperti
halnya pada `plot2d()`, warna juga dapat diatur untuk setiap baris
pada plot tersebut. Masih ada berbagai jenis plot khusus lainnya untuk
keperluan statistik (lihat tutorial mengenai statistik).


\>statplot(1:10,random(2,10),color=[red,blue]):


![images/EMT4Plot2D-060.png](images/EMT4Plot2D-060.png)

Fitur serupa lainnya adalah fungsi `textbox()`.


Secara bawaan (*default*), lebar kotak teks ini mengikuti lebar
maksimum dari baris-baris teks yang ada di dalamnya. Namun, lebarnya
juga dapat diatur secara manual oleh pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/EMT4Plot2D-061.png](images/EMT4Plot2D-061.png)

Label teks, judul, kotak label (*label boxes*), serta elemen teks
lainnya dapat memuat string Unicode (*Unicode strings*) (lihat bagian
sintaksis EMT untuk informasi lebih lanjut mengenai string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/EMT4Plot2D-062.png](images/EMT4Plot2D-062.png)

Label pada sumbu-x dan sumbu-y dapat diatur menjadi vertikal, begitu
pula dengan sumbunya sendiri.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/EMT4Plot2D-063.png](images/EMT4Plot2D-063.png)

## LaTeX

Anda juga dapat memplot rumus LaTeX jika telah memasang sistem LaTeX
di komputer Anda. Saya merekomendasikan MiKTeX. Jalur (*path*) menuju
berkas biner `"latex"` dan `"dvipng"` harus terdaftar di dalam *system
path*, atau Anda perlu mengatur konfigurasi LaTeX tersebut melalui
menu opsi (*options menu*).


Perlu diperhatikan bahwa proses penguraian (*parsing*) LaTeX berjalan
cukup lambat. Jika Anda ingin menggunakan LaTeX di dalam plot animasi,
sebaiknya panggil fungsi `latex()` satu kali sebelum perulangan
(*loop*) dimulai, lalu gunakan hasilnya (berupa gambar dalam bentuk
matriks RGB).


Pada plot berikut, kita menggunakan LaTeX untuk label sumbu-x dan
sumbu-y, label teks biasa, kotak label (*label box*), serta judul
plot.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/EMT4Plot2D-064.png](images/EMT4Plot2D-064.png)

Sering kali, kita menginginkan jarak skala yang tidak seragam
(*non-conformal spacing*) serta label teks khusus pada sumbu-x. Kita
dapat menggunakan fungsi `xaxis()` dan `yaxis()` sebagaimana yang akan
ditunjukkan nanti.


Cara termudah untuk melakukannya adalah dengan membuat plot kosong
berbingkai menggunakan parameter `grid=4`, kemudian menambahkan garis
kisi (*grid*) secara manual dengan fungsi `ygrid()` dan `xgrid()`.
Pada contoh berikut, kita menggunakan tiga string LaTeX sebagai label
pada sumbu-x menggunakan fungsi `xtick()`.


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/EMT4Plot2D-065.png](images/EMT4Plot2D-065.png)

Tentu saja, fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter `"map"` membantu agar fungsi tersebut dapat digunakan untuk
vektor. Untuk pembuatan plotnya sendiri, hal ini sebenarnya tidak
diperlukan. Namun, untuk menunjukkan bahwa vektorisasi
(*vectorization*) itu berguna, kita menambahkan beberapa titik utama
ke dalam plot pada `x=-1`, `x=0`, dan `x=1`.


Pada plot berikut, kita juga menyisipkan beberapa kode LaTeX. Kita
menggunakannya untuk dua buah label dan satu kotak teks (*text box*).
Tentu saja, Anda hanya dapat menggunakan fitur LaTeX ini jika sistem
LaTeX sudah terpasang dengan benar di komputer Anda.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


![images/EMT4Plot2D-066.png](images/EMT4Plot2D-066.png)

Interaksi Pengguna (*User Interaction*)


Saat memplot sebuah fungsi atau ekspresi, parameter `&gt;user`
memungkinkan pengguna untuk memperbesar (*zoom*) dan menggeser
(*shift*) plot menggunakan tombol panah (*cursor keys*) atau tetikus
(*mouse*). Pengguna dapat melakukan hal-hal berikut:


* 
memperbesar atau memperkecil tampilan dengan tombol `+` atau `-`

* 
menggeser posisi plot menggunakan tombol panah (*cursor keys*)

* 
memilih area jendela plot tertentu menggunakan tetikus (*mouse*)

* 
mengatur ulang (*reset*) tampilan dengan tombol spasi (*space*)

* 
keluar dari mode interaksi dengan tombol *enter* (*return*)


Tombol spasi akan mengembalikan tampilan plot ke jendela plot semula.


Saat memplot data, penanda `&gt;user` hanya akan membuat program menunggu
hingga pengguna menekan sembarang tombol (*key stroke*).


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):


![images/EMT4Plot2D-067.png](images/EMT4Plot2D-067.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


![images/EMT4Plot2D-068.png](images/EMT4Plot2D-068.png)

Berikut ini adalah contoh cara interaksi pengguna tingkat lanjut
(lihat tutorial mengenai pemrograman untuk detail selengkapnya).


Fungsi bawaan `mousedrag()` menunggu peristiwa (*event*) dari tetikus
(*mouse*) atau papan ketik (*keyboard*). Fungsi ini melaporkan kondisi
saat tombol tetikus ditekan (*mouse down*), tetikus digerakkan (*mouse
moved*), tombol tetikus dilepas (*mouse up*), serta penekanan tombol
papan ketik (*key presses*). Fungsi `dragpoints()` memanfaatkan
mekanisme ini, sehingga memungkinkan pengguna untuk menyeret (*drag*)
titik mana pun di dalam plot.


Pertama-tama, kita memerlukan sebuah fungsi plot. Sebagai contoh, kita
akan melakukan interpolasi pada 5 titik menggunakan polinomial. Fungsi
ini harus menggambar plot ke dalam area plot yang tetap (*fixed plot
area*).


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter titik koma (*semicolon parameters*) pada fungsi
`plot2d` (`d` dan `xp`), yang diteruskan ke dalam evaluasi fungsi
`interp()`. Tanpa cara ini, kita harus menulis fungsi `plotinterp()`
terlebih dahulu dengan mengakses nilai-nilai tersebut secara global.


Sekarang kita akan membangkitkan beberapa nilai acak (*random
values*), lalu membiarkan pengguna menyeret titik-titik tersebut.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/EMT4Plot2D-069.png](images/EMT4Plot2D-069.png)

Terdapat juga sebuah fungsi yang memplot fungsi lain yang bergantung
pada suatu vektor parameter, dan memungkinkan pengguna untuk
menyesuaikan (*adjust*) parameter-parameter tersebut.


Pertama-tama, kita memerlukan fungsi plotnya terlebih dahulu.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Kemudian kita memerlukan nama-nama untuk parameter tersebut, nilai
awal, serta matriks rentang berukuran `nx2`, dan secara opsional baris
judul (*heading line*).


Terdapat penggeser interaktif (*interactive sliders*) yang nilainya
dapat diatur oleh pengguna. Fungsi `dragvalues()` menyediakan fitur
ini.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


![images/EMT4Plot2D-070.png](images/EMT4Plot2D-070.png)

Nilai yang digeser juga dapat dibatasi hanya pada bilangan bulat
(*integers*). Sebagai contoh, kita akan menulis sebuah fungsi plot
yang menggambar polinomial Taylor berderajat `n` untuk fungsi kosinus
(*cosine*).


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang kita memungkinkan nilai derajat `n` bervariasi dari 0 hingga
20 dalam 20 langkah (*stops*). Hasil dari fungsi `dragvalues()`
digunakan untuk menggambar sketsa dengan nilai `n` tersebut, lalu
menyisipkan plotnya ke dalam buku catatan (*notebook*).


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


![images/EMT4Plot2D-071.png](images/EMT4Plot2D-071.png)

Berikut ini adalah demonstrasi sederhana dari fungsi tersebut.
Pengguna dapat menggambar di atas jendela plot dengan meninggalkan
jejak titik-titik (*trace of points*).


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


Gaya Plot 2D (*Styles of 2D Plots*)


Secara bawaan (*default*), EMT menghitung tanda skala sumbu (*axis
ticks*) secara otomatis dan menambahkan label pada setiap tanda skala
tersebut. Hal ini dapat diubah menggunakan parameter `grid`. Gaya
bawaan dari sumbu dan label juga dapat dimodifikasi. Selain itu, label
serta judul dapat ditambahkan secara manual. Untuk mengembalikan
pengaturan ke gaya bawaan, gunakan fungsi `reset()`.


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis

\> figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis

\> figure(3); plot2d("x^3-x",grid=2); ... // default ticks

\> figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels inside

\> figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels

\> figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin

\> figure(7); plot2d("x^3-x",grid=6); ... // axes only

\> figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis

\> figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis

\> figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside

\> figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only

\> figure(0):


![images/EMT4Plot2D-072.png](images/EMT4Plot2D-072.png)

Parameter `&lt;frame` berfungsi untuk menonaktifkan bingkai (*frame*),
sedangkan `framecolor=blue` mengatur warna bingkai menjadi biru.


Jika Anda ingin membuat tanda skala (*ticks*) sendiri, Anda dapat
menggunakan parameter `style=0`, lalu menambahkan elemen lainnya
secara manual setelahnya.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid


![images/EMT4Plot2D-073.png](images/EMT4Plot2D-073.png)

Untuk judul plot (*plot title*) dan label sumbu (*labels of the
axes*), lihat contoh berikut ini.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // set the text color to black

\>title(latex("y=e^x")); // title above the plot

\>xlabel(latex("x")); // "x" for x-axis

\>ylabel(latex("y"),\>vertical); // vertical "y" for y-axis

\>label(latex("(0,1)"),0,1,color=blue): // label a point


![images/EMT4Plot2D-074.png](images/EMT4Plot2D-074.png)

Sumbu-sumbu tersebut dapat digambar secara terpisah menggunakan fungsi
`xaxis()` dan `yaxis()`.


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/EMT4Plot2D-075.png](images/EMT4Plot2D-075.png)

Teks pada plot dapat diatur menggunakan fungsi `label()`. Pada contoh
berikut, `"lc"` berarti *lower center* (tengah bawah). Parameter ini
mengatur posisi label relatif terhadap koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // compute point of minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there


![images/EMT4Plot2D-076.png](images/EMT4Plot2D-076.png)

Terdapat juga kotak teks (*text boxes*).


\>plot2d(&f(x),-1,1,-2,2); // function

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // derivative

\>labelbox(["f","f'"],["-","--"],[black,red]): // label box


![images/EMT4Plot2D-077.png](images/EMT4Plot2D-077.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/EMT4Plot2D-078.png](images/EMT4Plot2D-078.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


![images/EMT4Plot2D-079.png](images/EMT4Plot2D-079.png)

Untuk kendali yang lebih mendetail lagi, sumbu x dan sumbu y dapat
dibuat secara manual.


Perintah `fullwindow()` akan memperluas jendela plot karena kita tidak
lagi memerlukan ruang untuk label di luar jendela plot. Gunakan
`shrinkwindow()` atau `reset()` untuk mengembalikannya ke pengaturan
awal (*default*).


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


![images/EMT4Plot2D-080.png](images/EMT4Plot2D-080.png)

Berikut adalah contoh lainnya, di mana string Unicode digunakan
beserta sumbu-sumbu yang diletakkan di luar area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/EMT4Plot2D-081.png](images/EMT4Plot2D-081.png)

# Memplot Data 2D (*Plotting 2D Data*)

Jika `x` dan `y` adalah vektor data, data tersebut akan digunakan
sebagai koordinat x dan y dari sebuah kurva. Dalam hal ini, nilai
batas `a`, `b`, `c`, dan `d`, atau radius `r` dapat ditentukan secara
manual, atau jendela plot akan menyesuaikan ukurannya secara otomatis
terhadap data tersebut. Sebagai alternatif, parameter `&gt;square` dapat
diatur untuk mempertahankan rasio aspek persegi (*square aspect
ratio*).


Memplot sebuah ekspresi sebenarnya hanyalah bentuk singkat dari plot
data. Untuk plot data, Anda memerlukan satu atau lebih baris nilai x,
serta satu atau lebih baris nilai y. Dari rentang dan nilai-nilai x
tersebut, fungsi `plot2d` akan menghitung data yang akan diplot,
secara bawaan (*default*) dengan evaluasi fungsi secara adaptif. Untuk
plot titik (*point plots*) gunakan `&gt;points`, sedangkan untuk gabungan
garis dan titik gunakan `&gt;addpoints`.


Namun, Anda juga dapat memasukkan data secara langsung.


* 
Gunakan vektor baris (*row vectors*) untuk `x` dan `y` bagi satu
* fungsi.

* 
Matriks untuk `x` dan `y` akan diplot baris demi baris.


Berikut adalah contoh penggunaan satu baris untuk `x` dan `y`.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/EMT4Plot2D-082.png](images/EMT4Plot2D-082.png)

Data juga dapat diplot sebagai titik-titik (*points*). Gunakan
`points=true` untuk melakukan hal ini. Plot ini bekerja seperti
poligon, tetapi hanya menggambar titik-titik sudutnya saja.


* 
`style="..."`: Pilih dari `"[]"`, `"&lt;&gt;"`, `"o"`, `"."`, `".."`,
* `"+"`, `"*"`, `"[]#"`, `"&lt;&gt;#"`, `"o#"`, `"..#"`, `"#"`, `"|"`.


Untuk memplot sekumpulan titik, gunakan `&gt;points`. Jika parameter
warna berupa vektor warna, setiap titik akan mendapatkan warna yang
berbeda. Untuk matriks koordinat dan vektor kolom, warna tersebut
berlaku pada baris-baris matriks.


Parameter `&gt;addpoints` menambahkan titik-titik pada segmen garis untuk
plot data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // add points


![images/EMT4Plot2D-083.png](images/EMT4Plot2D-083.png)

\>p=polyfit(xdata,ydata,1); // get regression line

\>plot2d("polyval(p,x)",\>add,color=red): // add plot of line


![images/EMT4Plot2D-084.png](images/EMT4Plot2D-084.png)

# Menggambar Daerah Yang Dibatasi Kurva

Plot data pada dasarnya adalah poligon. Kita juga dapat menggambar
kurva maupun kurva yang diisi warna/arsiran (*filled curves*).


* 
`filled=true` mengisi bagian dalam plot.

* 
`style="..."`: Pilih dari `"#"`, `"/"`, `"\"`, `"\/"`.

* 
`fillcolor`: Lihat bagian sebelumnya untuk daftar warna yang
* tersedia.


Warna isian ditentukan oleh argumen `"fillcolor"`, dan parameter
opsional `&lt;outline` mencegah penggambaran garis batas (*boundary*)
untuk semua gaya kecuali gaya bawaan (*default*).


\>t=linspace(0,2pi,1000); // parameter for curve

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) and y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot curve

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // fill curve

\>figure(0):


![images/EMT4Plot2D-085.png](images/EMT4Plot2D-085.png)

Pada contoh-contoh berikut, kita akan memplot sebuah elips yang terisi
(*filled ellipse*) dan dua buah segi enam yang terisi (*filled
hexagons*) menggunakan kurva tertutup dengan 6 titik serta gaya
pengisian (*fill style*) yang berbeda-beda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/EMT4Plot2D-086.png](images/EMT4Plot2D-086.png)

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/EMT4Plot2D-087.png](images/EMT4Plot2D-087.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/EMT4Plot2D-088.png](images/EMT4Plot2D-088.png)

Contoh lainnya adalah segi tujuh (*septagon*), yang kita buat
menggunakan 7 titik pada lingkaran satuan (*unit circle*).


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/EMT4Plot2D-089.png](images/EMT4Plot2D-089.png)

Berikut adalah himpunan nilai maksimum dari empat pertidaksamaan
linear yang kurang dari atau sama dengan 3, yaitu $A[k] \cdot v \le 3$
untuk semua baris pada matriks $A$. Untuk mendapatkan sudut-sudut yang
tajam dan rapi, kita menggunakan nilai $n$ yang relatif besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/EMT4Plot2D-090.png](images/EMT4Plot2D-090.png)

Keunggulan utama dari bahasa matriks adalah kemampuannya untuk
menghasilkan tabel fungsi dengan mudah.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);


Sekarang kita memiliki vektor nilai `x` dan `y`. Fungsi `plot2d()`
dapat memplot nilai-nilai tersebut sebagai kurva yang menghubungkan
titik-titiknya. Plot ini juga dapat diisi warna (*filled*). Dalam
kasus ini, hal tersebut menghasilkan tampilan yang menarik berkat
aturan lilitan (*winding rule*) yang digunakan untuk proses
pengisiannya.


\>plot2d(x,y,<grid,<frame,\>filled):


![images/EMT4Plot2D-091.png](images/EMT4Plot2D-091.png)

Sebuah vektor interval diplot terhadap nilai-nilai `x` sebagai daerah
yang terisi warna (*filled region*) di antara batas bawah dan batas
atas interval tersebut.


Fitur ini sangat berguna untuk memplot galat (*error*) hasil
komputasi, dan dapat juga digunakan untuk memplot galat statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/EMT4Plot2D-092.png](images/EMT4Plot2D-092.png)

Jika `x` adalah vektor yang sudah terurut (*sorted vector*), dan `y`
adalah vektor interval, maka fungsi `plot2d` akan memplot rentang
interval yang terisi warna (*filled ranges*) pada bidang koordinat.
Gaya pengisian (*fill styles*) yang digunakan sama dengan gaya
pengisian pada poligon.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/EMT4Plot2D-093.png](images/EMT4Plot2D-093.png)

Dimungkinkan juga untuk mengisi daerah nilai (*fill regions of
values*) bagi suatu fungsi tertentu. Untuk melakukan hal ini,
parameter `level` harus berupa matriks berukuran $2 \times n$. Baris
pertama berisi batas-batas bawah (*lower bounds*), sedangkan baris
kedua berisi batas-batas atas (*upper bounds*).


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/EMT4Plot2D-094.png](images/EMT4Plot2D-094.png)

Kita juga dapat mengisi rentang nilai seperti


$$-1 \le (x^2+y^2)^2-x^2+y^2 \le 0.$$\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/EMT4Plot2D-096.png](images/EMT4Plot2D-096.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/EMT4Plot2D-097.png](images/EMT4Plot2D-097.png)

# Grafik Fungsi Parametrik

Nilai x tidak perlu diurutkan. (x,y) sekadar mendeskripsikan sebuah
kurva. Jika x diurutkan, kurva tersebut merupakan grafik dari suatu
fungsi.


Pada contoh berikut, kita memplot spiral


$$\gamma(t) = t \cdot (\cos(2\pi t),\sin(2\pi t))$$Kita perlu menggunakan titik yang sangat banyak agar terlihat mulus,
atau menggunakan fungsi adaptive() untuk mengevaluasi ekspresi
tersebut (lihat fungsi adaptive() untuk detail lebih lanjut).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/EMT4Plot2D-099.png](images/EMT4Plot2D-099.png)

Sebagai alternatif, dimungkinkan juga untuk menggunakan dua ekspresi
untuk kurva. Berikut ini memplot kurva yang sama seperti di atas.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):


![images/EMT4Plot2D-100.png](images/EMT4Plot2D-100.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/EMT4Plot2D-101.png](images/EMT4Plot2D-101.png)

Pada contoh berikutnya, kita memplot kurva


$$\gamma(t) = (r(t) \cos(t), r(t) \sin(t))$$dengan


$$r(t) = 1 + \dfrac{\sin(3t)}{2}.$$\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/EMT4Plot2D-104.png](images/EMT4Plot2D-104.png)

# Menggambar Grafik Bilangan Kompleks

Larik bilangan kompleks juga dapat diplot. Titik-titik kisi kemudian
akan dihubungkan. Jika jumlah garis kisi ditentukan (atau vektor 1x2
dari garis kisi) pada argumen cgrid, hanya garis-garis kisi tersebut
yang akan terlihat.


Matriks bilangan kompleks akan otomatis diplot sebagai kisi pada
bidang kompleks.


Pada contoh berikut, kita memplot bayangan dari lingkaran satuan di
bawah fungsi eksponensial. Parameter cgrid menyembunyikan sebagian
dari kurva kisi tersebut.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/EMT4Plot2D-105.png](images/EMT4Plot2D-105.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/EMT4Plot2D-106.png](images/EMT4Plot2D-106.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/EMT4Plot2D-107.png](images/EMT4Plot2D-107.png)

Vektor bilangan kompleks akan otomatis diplot sebagai kurva pada
bidang kompleks dengan bagian real dan bagian imajiner.


Pada contoh berikut, kita memplot lingkaran satuan dengan


$$\gamma(t) = e^{it}$$\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/EMT4Plot2D-109.png](images/EMT4Plot2D-109.png)

# Plot Statistik

Terdapat banyak fungsi yang dikhususkan untuk plot statistik. Salah
satu plot yang sering digunakan adalah plot kolom.


Jumlah kumulatif dari nilai-nilai berdistribusi normal 0-1
menghasilkan jalan acak.


\>plot2d(cumsum(randnormal(1,1000))):


![images/EMT4Plot2D-110.png](images/EMT4Plot2D-110.png)

Menggunakan dua baris akan menampilkan jalan acak dalam dua dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):


![images/EMT4Plot2D-111.png](images/EMT4Plot2D-111.png)

\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/EMT4Plot2D-112.png](images/EMT4Plot2D-112.png)

Ini juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):


![images/EMT4Plot2D-113.png](images/EMT4Plot2D-113.png)

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):


![images/EMT4Plot2D-114.png](images/EMT4Plot2D-114.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/EMT4Plot2D-115.png](images/EMT4Plot2D-115.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):


![images/EMT4Plot2D-116.png](images/EMT4Plot2D-116.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/EMT4Plot2D-117.png](images/EMT4Plot2D-117.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


![images/EMT4Plot2D-118.png](images/EMT4Plot2D-118.png)

Untuk memplot distribusi statistik eksperimental, Anda dapat
menggunakan distribution=n dengan plot2d.


\>w=randexponential(1,1000); // exponential distribution

\>plot2d(w,\>distribution): // or distribution=n with n intervals


![images/EMT4Plot2D-119.png](images/EMT4Plot2D-119.png)

Atau Anda dapat menghitung distribusi dari data tersebut dan memplot
hasilnya dengan &gt;bar pada plot3d, atau dengan plot kolom.


\>w=normal(1000); // 0-1-normal distribution

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v

\>plot2d(x,y,\>bar):


![images/EMT4Plot2D-120.png](images/EMT4Plot2D-120.png)

Fungsi statplot() mengatur gaya tampilan menggunakan string sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):


![images/EMT4Plot2D-121.png](images/EMT4Plot2D-121.png)

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/EMT4Plot2D-122.png](images/EMT4Plot2D-122.png)

Selain itu, data dapat diplot sebagai batang. Dalam hal ini, x harus
diurutkan dan lebih panjang satu elemen daripada y. Batang-batang
tersebut akan membentang dari x[i] hingga x[i+1] dengan nilai y[i].
Jika x memiliki ukuran yang sama dengan y, ukurannya akan diperpanjang
sebanyak satu elemen dengan jarak interval terakhir.


Gaya pengisian (fill styles) dapat digunakan sama seperti di atas.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/EMT4Plot2D-123.png](images/EMT4Plot2D-123.png)

Data untuk plot batang (bar=1) dan histogram (histogram=1) dapat
diberikan secara eksplisit dalam xv dan yv, atau dapat dihitung dari
distribusi empiris dalam xv dengan &gt;distribution (atau
distribution=n). Histogram dari nilai-nilai xv akan dihitung secara
otomatis dengan &gt;histogram. Jika &gt;even ditentukan, nilai-nilai xv akan
dihitung dalam interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):


![images/EMT4Plot2D-124.png](images/EMT4Plot2D-124.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/EMT4Plot2D-125.png](images/EMT4Plot2D-125.png)

\>columnsplot(m,k):


![images/EMT4Plot2D-126.png](images/EMT4Plot2D-126.png)

\>plot2d(random(600)\*6,histogram=6):


![images/EMT4Plot2D-127.png](images/EMT4Plot2D-127.png)

Untuk distribusi, terdapat parameter distribution=n, yang menghitung
nilai secara otomatis dan mencetak distribusi relatif dengan n
sub-interval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/EMT4Plot2D-128.png](images/EMT4Plot2D-128.png)

Dengan parameter even=true, ini akan menggunakan interval bilangan
bulat.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/EMT4Plot2D-129.png](images/EMT4Plot2D-129.png)

Perlu diperhatikan bahwa terdapat banyak plot statistik yang mungkin
berguna. Silakan lihat tutorial mengenai statistika.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):


![images/EMT4Plot2D-130.png](images/EMT4Plot2D-130.png)

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


![images/EMT4Plot2D-131.png](images/EMT4Plot2D-131.png)

Terdapat juga banyak plot khusus untuk statistika. Diagram kotak
(boxplot) menampilkan kuartil dari distribusi ini beserta banyak
pencilan (outlier). Berdasarkan definisi, pencilan dalam diagram kotak
adalah data yang melebihi 1,5 kali rentang 50% tengah dari plot
tersebut.


\>M=normal(5,1000); boxplot(quartiles(M)):


![images/EMT4Plot2D-132.png](images/EMT4Plot2D-132.png)

# Fungsi Implisit

Plot implisit menampilkan garis ketinggian (level lines) yang
menyelesaikan f(x,y)=level, di mana "level" dapat berupa nilai tunggal
atau vektor nilai. Jika level="auto", akan terdapat garis ketinggian
sejumlah nc yang tersebar merata di antara nilai minimum dan maksimum
fungsi tersebut. Warna yang lebih gelap atau lebih terang dapat
ditambahkan dengan &gt;hue untuk menunjukkan nilai fungsi. Untuk fungsi
implisit, xv harus berupa fungsi atau ekspresi dari parameter x dan y,
atau sebagai alternatif, xv dapat berupa matriks nilai.


Euler dapat menandai garis ketinggian


$$f(x,y) = c$$dari fungsi apa pun.


Untuk menggambar himpunan f(x,y)=c bagi satu atau lebih konstanta c,
Anda dapat menggunakan plot2d() dengan plot implisitnya pada bidang
datar. Parameter untuk c adalah level=c, di mana c dapat berupa vektor
dari garis-garis ketinggian. Selain itu, skema warna dapat digambar
pada latar belakang untuk menunjukkan nilai fungsi di setiap titik
pada plot. Parameter "n" menentukan tingkat kehalusan plot tersebut.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):


![images/EMT4Plot2D-134.png](images/EMT4Plot2D-134.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=0): // Solutions of f(x,y)=0


![images/EMT4Plot2D-135.png](images/EMT4Plot2D-135.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // nice


![images/EMT4Plot2D-136.png](images/EMT4Plot2D-136.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // nicer


![images/EMT4Plot2D-137.png](images/EMT4Plot2D-137.png)

Ini juga berlaku untuk plot data. Namun, Anda harus menentukan rentang
untuk label sumbunya.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/EMT4Plot2D-138.png](images/EMT4Plot2D-138.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):


![images/EMT4Plot2D-139.png](images/EMT4Plot2D-139.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/EMT4Plot2D-140.png](images/EMT4Plot2D-140.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/EMT4Plot2D-141.png](images/EMT4Plot2D-141.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/EMT4Plot2D-142.png](images/EMT4Plot2D-142.png)

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/EMT4Plot2D-143.png](images/EMT4Plot2D-143.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/EMT4Plot2D-144.png](images/EMT4Plot2D-144.png)

Dimungkinkan juga untuk mengisi himpunan


$$a \le f(x,y) \le b$$dengan rentang ketinggian (level range).


Dimungkinkan pula untuk mengisi wilayah nilai bagi fungsi tertentu.
Untuk melakukan hal ini, level harus berupa matriks berukuran 2xn.
Baris pertama merupakan batas bawah dan baris kedua berisi batas atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/EMT4Plot2D-146.png](images/EMT4Plot2D-146.png)

Plot implisit juga dapat menampilkan rentang ketinggian (level). Untuk
itu, level harus berupa matriks interval ketinggian berukuran 2xn, di
mana baris pertama berisi nilai awal dan baris kedua berisi nilai
akhir dari setiap interval. Sebagai alternatif, vektor baris sederhana
dapat digunakan untuk level, dan parameter dl akan memperluas
nilai-nilai ketinggian tersebut menjadi interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/EMT4Plot2D-147.png](images/EMT4Plot2D-147.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/EMT4Plot2D-148.png](images/EMT4Plot2D-148.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/EMT4Plot2D-149.png](images/EMT4Plot2D-149.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


![images/EMT4Plot2D-150.png](images/EMT4Plot2D-150.png)

Dimungkinkan juga untuk menandai suatu wilayah


$$a \le f(x,y) \le b.$$Hal ini dilakukan dengan menambahkan parameter level yang memiliki dua
baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/EMT4Plot2D-152.png](images/EMT4Plot2D-152.png)

Dimungkinkan untuk menentukan ketinggian (level) tertentu. Misalnya,
kita dapat memplot solusi dari persamaan seperti


$$x^3-xy+x^2y^2=6$$\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/EMT4Plot2D-154.png](images/EMT4Plot2D-154.png)

\>function starplot1 (v, style="/", color=green, lab=none) ...


      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Tidak ada kisi (grid) maupun tanda skala sumbu (axis ticks) di sini.
Selain itu, kita menggunakan jendela penuh untuk plot tersebut.


Kita memanggil perintah reset sebelum menguji plot ini untuk
mengembalikan pengaturan default grafik. Hal ini tidak diperlukan jika
Anda sudah yakin bahwa plot Anda berfungsi.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/EMT4Plot2D-155.png](images/EMT4Plot2D-155.png)

Terkadang, Anda mungkin ingin memplot sesuatu yang tidak dapat
dilakukan secara langsung oleh plot2d, tetapi hampir bisa.


Pada fungsi berikut, kita akan membuat plot impuls logaritmik. plot2d
dapat membuat plot logaritmik, namun tidak untuk batang impuls.


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita uji fungsi tersebut dengan nilai-nilai yang terdistribusi
secara eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/EMT4Plot2D-156.png](images/EMT4Plot2D-156.png)

Mari kita animasikan kurva 2D menggunakan plot langsung. Perintah
`plot(x,y)` cukup memplot kurva ke dalam jendela plot.
`setplot(a,b,c,d)` mengatur jendela ini.


Fungsi `wait(0)` memaksa plot untuk langsung muncul pada jendela
grafik. Jika tidak digunakan, penggambaran ulang akan terjadi pada
interval waktu yang jarang.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan sembarang tombol untuk menghentikan animasi ini.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Plot Logaritmik

EMT menggunakan parameter "logplot" untuk skala logaritmik.


Plot logaritmik dapat digambar menggunakan skala logaritmik pada sumbu
y dengan `logplot=1`, menggunakan skala logaritmik pada sumbu x dan y
dengan `logplot=2`, atau pada sumbu x saja dengan `logplot=3`.


* 
`logplot=1`: logaritmik-y

* 
`logplot=2`: logaritmik-x-y

* 
`logplot=3`: logaritmik-x


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/EMT4Plot2D-157.png](images/EMT4Plot2D-157.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/EMT4Plot2D-158.png](images/EMT4Plot2D-158.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/EMT4Plot2D-159.png](images/EMT4Plot2D-159.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/EMT4Plot2D-160.png](images/EMT4Plot2D-160.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/EMT4Plot2D-161.png](images/EMT4Plot2D-161.png)

Ini juga berlaku pada plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/EMT4Plot2D-162.png](images/EMT4Plot2D-162.png)

\>       


# Beberapa Contoh Penyelesaian Masalah Menggambar Kurva

## Soal 1:



Gambarlah grafik fungsi kubik


$$f(x) = x^3 - 3x$$dan fungsi linear


$$g(x) = x$$pada interval


$$x \in [-2.5, 2.5]$$dalam satu bidang koordinat yang sama. Berikan warna yang berbeda
untuk masing-masing kurva serta tampilkan kisi (grid) untuk mengamati
titik-titik potong kedua kurva tersebut.


\>reset;

\>plot2d("x^3 - 3\*x", a=-2.5, b=2.5, color=blue, thickness=2, grid=7, ...  
\>   xl="Sumbu X", yl="Sumbu Y", title="Perpotongan Kurva f(x) dan g(x)"):


![images/EMT4Plot2D-166.png](images/EMT4Plot2D-166.png)

\>plot2d("x", \>add, color=red, style="--", thickness=2):


![images/EMT4Plot2D-167.png](images/EMT4Plot2D-167.png)

\>label("f(x) = x^3 - 3x", -1.8, 2.5, color=blue); ...  
\>   label("g(x) = x", 1.5, 1.0, color=red):


![images/EMT4Plot2D-168.png](images/EMT4Plot2D-168.png)

Dengan menggunakan parameter `&gt;add`, kedua kurva


$$f(x) = x^3 - 3x$$dan


$$g(x) = x$$berhasil digabungkan dalam satu jendela grafik. Secara visual maupun
analitis,


$$x^3 - 3x = x \iff x(x^2 - 4) = 0$$terlihat bahwa kedua kurva berpotongan tepat di tiga titik koordinat,
yaitu


$$(-2, -2), \quad (0, 0), \quad \text{dan} \quad (2, 2).$$## Soal 2



Gambarkan kurva implisit yang merupakan himpunan penyelesaian dari
persamaan aljabar


$$x^3 - xy + x^2y^2 = 6$$pada domain


$$x \in [-3, 3]$$dan


$$y \in [-3, 3]$$dengan tingkat kehalusan kurva


$$n = 100.$$\>reset;

\>plot2d("x^3 - x\*y + x^2\*y^2", r=3, level=6, n=100, grid=7, ...  
\>   color=green, thickness=2, title="Kurva Implisit x^3 - xy + x^2y^2 = 6"):


![images/EMT4Plot2D-177.png](images/EMT4Plot2D-177.png)

Persamaan implisit


$$f(x,y) = c$$yang sulit diubah ke bentuk eksplisit


$$y = f(x)$$dapat digambar secara langsung di EMT menggunakan parameter `level=6`
untuk mendefinisikan konstanta ruas kanan


$$c = 6.$$Penggunaan `n=100` memastikan kontur kurva


$$x^3 - xy + x^2y^2 = 6$$terbentuk secara halus dan akurat di seluruh kuadran pada rentang


$$[-3, 3].$$# Rujukan Lengkap Fungsi plot2d()

  function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..  
  logplot, grid, frame, framecolor, square, color, thickness, style, ..  
  auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..  
  distribution, even, steps, own, adaptive, hue, level, contour,  ..  
  nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..  
  contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..  
  cgrid, vertical, smaller, dl, niveau, levels)  

Multipurpose plot function for plots in the plane (2D plots). This function can do
plots of functions of one variables, data plots, curves in the plane, bar plots, grids
of complex numbers, and implicit plots of functions of two variables.


Parameters




x,y       : equations, functions or data vectors


a,b,c,d   : Plot area (default a=-2,b=2)


r         : if r is set, then a=cx-r, b=cx+r, c=cy-r, d=cy+r


            r can be a vector [rx,ry] or a vector [rx1,rx2,ry1,ry2].


xmin,xmax : range of the parameter for curves


auto      : Determine y-range automatically (default)


square    : if true, try to keep square x-y-ranges


n         : number of intervals (default is adaptive)


grid      : 0 = no grid and labels,


            1 = axis only,


            2 = normal grid (see below for the number of grid lines)


            3 = inside axis


            4 = no grid


            5 = full grid including margin


            6 = ticks at the frame


            7 = axis only


            8 = axis only, sub-ticks


frame     : 0 = no frame


framecolor: color of the frame and the grid


margin    : number between 0 and 0.4 for the margin around the plot


color     : Color of curves. If this is a vector of colors,


            it will be used for each row of a matrix of plots. In the case of


            point plots, it should be a column vector. If a row vector or a


            full matrix of colors is used for point plots, it will be used for


            each data point.


thickness : line thickness for curves


            This value can be smaller than 1 for very thin lines.


style     : Plot style for lines, markers, and fills.


            For points use


            "[]", "&lt;&gt;", ".", "..", "...",


            "*", "+", "|", "-", "o"


            "[]#", "&lt;&gt;#", "o#" (filled shapes)


            "[]w", "&lt;&gt;w", "ow" (non-transparent)


            For lines use


            "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"


            For filled polygons or bar plots use


            "#", "#O", "O", "/", "\", "\/",


            "+", "|", "-", "t"


points    : plot single points instead of line segments


addpoints : if true, plots line segments and points


add       : add the plot to the existing plot


user      : enable user interaction for functions


delta     : step size for user interaction


bar       : bar plot (x are the interval bounds, y the interval values)


histogram : plots the frequencies of x in n subintervals


distribution=n : plots the distribution of x with n subintervals


even      : use inter values for automatic histograms.


steps     : plots the function as a step function (steps=1,2)


adaptive  : use adaptive plots (n is the minimal number of steps)


level     : plot level lines of an implicit function of two variables


outline   : draws boundary of level ranges.




If the level value is a 2xn matrix, ranges of levels will be drawn


in the color using the given fill style. If outline is true, it


will be drawn in the contour color. Using this feature, regions of


f(x,y) between limits can be marked.




hue       : add hue color to the level plot to indicate the function


            value


contour   : Use level plot with automatic levels


nc        : number of automatic level lines


title     : plot title (default "")


xl, yl    : labels for the x- and y-axis


smaller   : if &gt;0, there will be more space to the left for labels.


vertical  :


  Turns vertical labels on or off. This changes the global variable


  verticallabels locally for one plot. The value 1 sets only vertical


  text, the value 2 uses vertical numerical labels on the y axis.


filled    : fill the plot of a curve


fillcolor : fill color for bar and filled curves


outline   : boundary for filled polygons


logplot   : set logarithmic plots


            1 = logplot in y,


            2 = logplot in xy,


            3 = logplot in x


own       :


  A string, which points to an own plot routine. With &gt;user, you get


  the same user interaction as in plot2d. The range will be set


  before each call to your function.


maps      : map expressions (0 is faster), functions are always mapped.


contourcolor : color of contour lines


contourwidth : width of contour lines


clipping  : toggles the clipping (default is true)


title     :


  This can be used to describe the plot. The title will appear above


  the plot. Moreover, a label for the x and y axis can be added with


  xl="string" or yl="string". Other labels can be added with the


  functions label() or labelbox(). The title can be a unicode


  string or an image of a Latex formula.


cgrid     :


  Determines the number of grid lines for plots of complex grids.


  Should be a divisor of the the matrix size minus 1 (number of


  subintervals). cgrid can be a vector [cx,cy].


Overview


The function can plot


* 
expressions, call collections or functions of one variable,

* 
parametric curves,

* 
x data against y data,

* 
implicit functions,

* 
bar plots,

* 
complex grids,

* 
polygons.


If a function or expression for xv is given, plot2d() will compute


values in the given range using the function or expression. The


expression must be an expression in the variable x. The range must


be defined in the parameters a and b unless the default range


[-2,2] should be used. The y-range will be computed automatically,


unless c and d are specified, or a radius r, which yields the range


[-r,r] for x and y. For plots of functions, plot2d will use an


adaptive evaluation of the function by default. To speed up the


plot for complicated functions, switch this off with &lt;adaptive, and


optionally decrease the number of intervals n. Moreover, plot2d()


will by default use mapping. I.e., it will compute the plot element


for element. If your expression or your functions can handle a


vector x, you can switch that off with &lt;maps for faster evaluation.


Note that adaptive plots are always computed element for element. 


If functions or expressions for both xv and for yv are specified,


plot2d() will compute a curve with the xv values as x-coordinates


and the yv values as y-coordinates. In this case, a range should be


defined for the parameter using xmin, xmax. Expressions contained


in strings must always be expressions in the parameter variable x.


