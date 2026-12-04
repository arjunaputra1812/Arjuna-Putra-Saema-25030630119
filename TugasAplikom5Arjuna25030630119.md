# Menggambar Plot 3D dengan EMT
Ini adalah pengantar tentang plot 3D di Euler. Kita memerlukan plot 3D
untuk memvisualisasikan fungsi dua variabel.


Euler menggambar fungsi-fungsi tersebut menggunakan algoritma
pengurutan (*sorting algorithm*) untuk menyembunyikan bagian yang
berada di latar belakang. Secara umum, Euler menggunakan proyeksi
sentral. Pengaturan standarnya (*default*) adalah dari kuadran x-y
positif ke arah titik asal x=y=z=0, namun `angle=0°` melihat ke arah
sumbu-y. Sudut pandang dan ketinggiannya dapat diubah.


Euler dapat memplot:


* 
permukaan dengan bayangan (*shading*) serta garis level atau rentang
* level,

* 
kumpulan titik (*clouds of points*),

* 
kurva parametrik,

* 
permukaan implisit.


Plot 3D dari suatu fungsi menggunakan perintah `plot3d`. Cara termudah
adalah dengan memplot ekspresi dalam variabel x dan y. Parameter `r`
mengatur rentang plot di sekitar titik (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/EMT4Plot3D-001.png](images/EMT4Plot3D-001.png)

\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/EMT4Plot3D-002.png](images/EMT4Plot3D-002.png)

Silakan lakukan modifikasi agar gambar "talang bergelombang" tersebut tidak lurus melainkan melengkung/melingkar, baik
melingkar secara mendatar maupun melingkar turun/naik (seperti papan peluncur pada kolam renang. Temukan rumusnya.


# Fungsi Dua Variabel

Untuk membuat grafik dari suatu fungsi, gunakan:


* 
ekspresi sederhana dalam variabel x dan y,

* 
nama dari sebuah fungsi dua variabel,

* 
atau matriks data.


Pengaturan standarnya (*default*) adalah jaring kawat terisi (*filled
wire grid*) dengan warna yang berbeda pada kedua sisinya. Perlu
diperhatikan bahwa jumlah standar interval kisi (*grid*) adalah 10,
tetapi plot tersebut menggunakan jumlah standar 40x40 persegi panjang
untuk membentuk permukaannya. Pengaturan ini dapat diubah:


* 
`n=40`, `n=[40,40]`: jumlah garis kisi (*grid lines*) di setiap arah

* 
`grid=10`, `grid=[10,10]`: jumlah garis kisi (*grid lines*) di
* setiap arah.


Kita menggunakan pengaturan standar `n=40` dan `grid=10`.


\>plot3d("x^2+y^2"):


![images/EMT4Plot3D-003.png](images/EMT4Plot3D-003.png)

Interaksi pengguna dimungkinkan dengan menggunakan parameter `&gt;user`.
Pengguna dapat menekan tombol-tombol berikut:


* 
kiri, kanan, atas, bawah (*left, right, up, down*): memutar sudut
* pandang

* 
+, -: memperbesar (*zoom in*) atau memperkecil (*zoom out*) tampilan

* 
a: menghasilkan gambar anaglif (*anaglyph* — lihat di bawah)

* 
l: mengaktifkan/menonaktifkan pemutaran sumber cahaya (*toggle
* turning the light source* — lihat di bawah)

* 
spasi (*space*): mengatur ulang ke tampilan standar (*default*)

* 
enter (*return*): mengakhiri interaksi


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Turn with the vector keys (press return to finish)"):


![images/EMT4Plot3D-004.png](images/EMT4Plot3D-004.png)

Rentang plot untuk fungsi dapat ditentukan dengan:


* 
`a,b`: rentang sumbu-x (*x-range*)

* 
`c,d`: rentang sumbu-y (*y-range*)

* 
`r`: persegi simetris di sekitar titik (0,0)

* 
`n`: jumlah subinterval untuk plot.


Terdapat beberapa parameter untuk menskalakan fungsi atau mengubah
tampilan grafik:


 `fscale`: menskalakan nilai fungsi (pengaturan standarnya adalah  

`&lt;fscale`).


 `scale`: angka atau vektor 1x2 untuk menskalakan ke arah sumbu-x dan
sumbu-y.


 `frame`: jenis bingkai (pengaturan standarnya adalah `1`).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/EMT4Plot3D-005.png](images/EMT4Plot3D-005.png)

Tampilan dapat diubah dengan berbagai cara:


* 
`distance`: jarak pandang ke plot.

* 
`zoom`: nilai perbesaran (*zoom*).

* 
`angle`: sudut terhadap sumbu-y negatif dalam radian.

* 
`height`: ketinggian pandangan dalam radian.


Nilai standar (*default*) dapat diperiksa atau diubah menggunakan
fungsi `view()`. Fungsi ini mengembalikan parameter-parameter tersebut
sesuai urutan di atas.


\>view


    [5,  2.6,  2,  0.4]

Jarak yang lebih dekat membutuhkan perbesaran (*zoom*) yang lebih
kecil. Efeknya lebih mirip seperti lensa sudut lebar (*wide angle
lens*).


Pada contoh berikut, `angle=0` dan `height=0` melihat dari arah
sumbu-y negatif. Dalam kasus ini, label sumbu untuk y disembunyikan.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


![images/EMT4Plot3D-006.png](images/EMT4Plot3D-006.png)

Plot selalu mengarah ke bagian tengah kubus plot (*plot cube*). Anda
dapat memindahkan titik tengah tersebut menggunakan parameter
`center`.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


![images/EMT4Plot3D-007.png](images/EMT4Plot3D-007.png)

Plot tersebut diskalakan agar muat ke dalam kubus satuan (*unit cube*)
untuk ditampilkan. Jadi, tidak perlu mengubah jarak (*distance*) atau
perbesaran (*zoom*) bergantung pada ukuran plot. Namun, label-labelnya
tetap mengacu pada ukuran yang sebenarnya.


Jika Anda menonaktifkan pengaturan ini dengan `scale=false`, Anda
perlu memastikan bahwa plot tetap muat di dalam jendela pembuatan plot
dengan cara mengubah jarak pandang atau perbesaran, serta memindahkan
titik tengahnya (*center*).


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


![images/EMT4Plot3D-008.png](images/EMT4Plot3D-008.png)

Plot polar juga tersedia. Parameter `polar=true` akan menggambar plot
polar. Fungsinya harus tetap berupa fungsi dari x dan y. Parameter
`fscale` menskalakan fungsi dengan skalanya sendiri. Jika tidak
digunakan, fungsi akan diskalakan agar muat ke dalam sebuah kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/EMT4Plot3D-009.png](images/EMT4Plot3D-009.png)

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


![images/EMT4Plot3D-010.png](images/EMT4Plot3D-010.png)

Parameter `rotate` memutar sebuah fungsi dalam variabel x mengelilingi
sumbu-x.


* 
`rotate=1`: Menggunakan sumbu-x

* 
`rotate=2`: Menggunakan sumbu-z


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/EMT4Plot3D-011.png](images/EMT4Plot3D-011.png)

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/EMT4Plot3D-012.png](images/EMT4Plot3D-012.png)

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/EMT4Plot3D-013.png](images/EMT4Plot3D-013.png)

\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/EMT4Plot3D-014.png](images/EMT4Plot3D-014.png)

Berikut adalah plot dengan tiga fungsi.


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/EMT4Plot3D-015.png](images/EMT4Plot3D-015.png)

# Plot Kontur

Untuk plot tersebut, Euler menambahkan garis kisi (*grid lines*).
Sebagai gantinya, kita dapat menggunakan garis level dan rona satu
warna (*one-color hue*) atau rona berwarna spektral (*spectral colored
hue*). Euler dapat menggambar ketinggian fungsi pada suatu plot dengan
efek bayangan (*shading*). Di semua plot 3D, Euler dapat menghasilkan
gambar anaglif merah/sian (*red/cyan anaglyphs*).


* 
`&gt;hue`: Mengaktifkan bayangan cahaya alih-alih jaring kawat
* (*wires*).

* 
`&gt;contour`: Memplot garis kontur otomatis pada plot.

* 
`level=...` (atau `levels`): Vektor nilai untuk garis-garis kontur.


Pengaturan standarnya (*default*) adalah `level="auto"`, yang
menghitung beberapa garis level secara otomatis. Seperti yang terlihat
pada plot, level-level tersebut sebenarnya merupakan rentang level.


Gaya standar tersebut dapat diubah. Untuk plot kontur berikut, kita
menggunakan kisi yang lebih halus sebesar 100x100 titik, menskalakan
fungsi serta plotnya, dan menggunakan sudut pandang yang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):


![images/EMT4Plot3D-016.png](images/EMT4Plot3D-016.png)

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


![images/EMT4Plot3D-017.png](images/EMT4Plot3D-017.png)

Bayangan standar (*default shading*) menggunakan warna abu-abu. Namun,
rentang warna spektral juga tersedia:


* 
`&gt;spectral`: Menggunakan skema warna spektral standar (*default*)

* 
`color=...`: Menggunakan warna-warna khusus atau skema spektral
* tertentu


Untuk plot berikut, kita menggunakan skema spektral standar dan
memperbanyak jumlah titik agar mendapatkan tampilan yang sangat halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/EMT4Plot3D-018.png](images/EMT4Plot3D-018.png)

Alih-alih menggunakan garis level otomatis, kita juga dapat menentukan
nilai-nilai garis level secara manual. Cara ini akan menghasilkan
garis-garis level yang tipis alih-alih rentang level.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/EMT4Plot3D-019.png](images/EMT4Plot3D-019.png)

Pada plot berikut, kita menggunakan dua pita level (*level bands*)
yang sangat lebar, yaitu dari -0.1 hingga 1, dan dari 0.9 hingga 1.
Nilai ini dimasukkan sebagai matriks dengan batas-batas level sebagai
kolomnya.


Selain itu, kita juga menambahkan lapisan kisi (*grid*) dengan 10
interval di setiap arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


![images/EMT4Plot3D-020.png](images/EMT4Plot3D-020.png)

Pada contoh berikut, kita memplot himpunan di mana:


$$f(x,y) = x^y-y^x = 0$$Kita menggunakan satu garis tipis tunggal untuk garis levelnya.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/EMT4Plot3D-022.png](images/EMT4Plot3D-022.png)

Dimungkinkan untuk menampilkan bidang kontur (*contour plane*) di
bawah plot. Warna dan jaraknya terhadap plot dapat ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/EMT4Plot3D-023.png](images/EMT4Plot3D-023.png)

Berikut adalah beberapa gaya tambahan. Kita selalu menonaktifkan
bingkai (*frame*), dan menggunakan berbagai skema warna untuk plot dan
kisinya (*grid*).


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


![images/EMT4Plot3D-024.png](images/EMT4Plot3D-024.png)

Terdapat beberapa skema spektral lainnya yang diberi nomor 1 hingga 9.
Namun, Anda juga dapat menggunakan `color=value`, di mana nilainya
dapat berupa:


* 
`spectral`: untuk rentang warna dari biru ke merah

* 
`white`: untuk rentang warna yang lebih pudar/lembut

* 
`yellowblue`, `purplegreen`, `blueyellow`, `greenred`

* 
`blueyellow`, `greenpurple`, `yellowblue`, `redgreen`


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/EMT4Plot3D-025.png](images/EMT4Plot3D-025.png)

Sumber cahaya dapat diubah menggunakan tombol `l` dan tombol panah
(*cursor keys*) selama interaksi pengguna. Pengaturan ini juga dapat
ditentukan melalui parameter berikut:


* 
`light`: arah datangnya cahaya

* 
`amb`: cahaya sekitar (*ambient light*) dengan nilai antara 0 dan 1


Perlu dicatat bahwa program ini tidak membedakan sisi-sisi pada plot
dan tidak menghasilkan bayangan (*shadows*). Untuk mendapatkan efek
tersebut, Anda memerlukan Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Press l and cursor keys (return to exit)"):


![images/EMT4Plot3D-026.png](images/EMT4Plot3D-026.png)

Parameter `color` mengubah warna permukaan (*surface*). Warna dari
garis-garis level (*level lines*) juga dapat diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/EMT4Plot3D-027.png](images/EMT4Plot3D-027.png)

The color 0 gives a special rainbow effect.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/EMT4Plot3D-028.png](images/EMT4Plot3D-028.png)

Permukaan (*surface*) tersebut juga dapat dibuat transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/EMT4Plot3D-029.png](images/EMT4Plot3D-029.png)

# Plot Implisit

Terdapat juga plot implisit dalam tiga dimensi. Euler menghasilkan
irisan (*cuts*) yang menembus objek-objek tersebut. Fitur-fitur pada
`plot3d` mencakup plot implisit. Plot ini menampilkan himpunan nol
(*zero set*) dari suatu fungsi dengan tiga variabel.


Solusi dari


$$f(x,y,z) = 0$$dapat divisualisasikan dalam bentuk irisan yang sejajar dengan bidang
x-y, bidang x-z, dan bidang y-z.


* 
`implicit=1`: irisan sejajar dengan bidang y-z

* 
`implicit=2`: irisan sejajar dengan bidang x-z

* 
`implicit=4`: irisan sejajar dengan bidang x-y


Jumlahkan nilai-nilai ini jika Anda menginginkannya. Pada contoh ini,
kita memplot


$$M = { (x,y,z) : x^2+y^3+zy=1 }$$\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/EMT4Plot3D-032.png](images/EMT4Plot3D-032.png)

\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user): 


![images/EMT4Plot3D-033.png](images/EMT4Plot3D-033.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/EMT4Plot3D-034.png](images/EMT4Plot3D-034.png)

# Memplot Data 3D

Sama seperti `plot2d`, `plot3d` juga dapat menerima data. Untuk objek
3D, Anda perlu menyediakan matriks nilai x, y, dan z, atau tiga fungsi
maupun ekspresi `fx(x,y)`, `fy(x,y)`, `fz(x,y)`.


$$\gamma(t,s) = (x(t,s),y(t,s),z(t,s))$$Karena x, y, dan z berupa matriks, kita mengasumsikan bahwa `(t,s)`
berjalan melalui kisi persegi (*square grid*). Hasilnya, Anda dapat
memplot gambar persegi panjang dalam ruang.


Anda dapat menggunakan bahasa matriks Euler untuk menghasilkan
koordinat-koordinat tersebut secara efektif.


Pada contoh berikut, kita menggunakan vektor nilai `t` dan vektor
kolom nilai `s` untuk memparameterisasi permukaan bola. Pada gambar
tersebut, kita dapat menandai wilayah tertentu, yang dalam kasus ini
adalah wilayah kutub (*polar region*).


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


![images/EMT4Plot3D-036.png](images/EMT4Plot3D-036.png)

Berikut adalah contohnya, yang merupakan grafik dari suatu fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/EMT4Plot3D-037.png](images/EMT4Plot3D-037.png)

Namun, kita dapat membuat berbagai macam permukaan. Berikut adalah
permukaan yang sama sebagai sebuah fungsi


$$x = y , z$$\>plot3d(t\*s,t,s,angle=180°,grid=10):


![images/EMT4Plot3D-039.png](images/EMT4Plot3D-039.png)

Dengan usaha lebih, kita dapat menghasilkan banyak permukaan.


Pada contoh berikut, kita membuat tampilan berbayang (*shaded view*)
dari sebuah bola yang terdistorsi. Koordinat umum untuk bola adalah


$$\gamma(t,s) = (\cos(t)\cos(s),\sin(t)\sin(s),\cos(s))$$dengan


$$0 \le t \le 2\pi, \quad \frac{-\pi}{2} \le s \le \frac{\pi}{2}.$$Kita mendistorsinya dengan faktor


$$d(t,s) = \frac{\cos(4t)+\cos(8s)}{4}.$$\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/EMT4Plot3D-043.png](images/EMT4Plot3D-043.png)

Tentu saja, awan titik (*point cloud*) juga dimungkinkan. Untuk
memplot data titik dalam ruang, kita memerlukan tiga vektor untuk
koordinat titik-titiknya.


Gaya tampilannya sama seperti pada `plot2d` dengan menggunakan
`points=true;`


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/EMT4Plot3D-044.png](images/EMT4Plot3D-044.png)

Dimungkinkan juga untuk memplot sebuah kurva dalam ruang 3D. Dalam
kasus ini, lebih mudah untuk menghitung titik-titik kurva tersebut
terlebih dahulu (*precompute*). Untuk kurva pada bidang, kita
menggunakan urutan koordinat dan parameter `wire=true`.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/EMT4Plot3D-045.png](images/EMT4Plot3D-045.png)

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/EMT4Plot3D-046.png](images/EMT4Plot3D-046.png)

\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/EMT4Plot3D-047.png](images/EMT4Plot3D-047.png)

EMT juga dapat memplot dalam mode anaglyph. Untuk melihat plot seperti
ini, Anda memerlukan kacamata merah/sian (*red/cyan glasses*).


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


![images/EMT4Plot3D-048.png](images/EMT4Plot3D-048.png)

Sering kali, skema warna spektral digunakan untuk plot. Hal ini
bertujuan untuk mempertegas ketinggian pada grafik fungsi tersebut.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


![images/EMT4Plot3D-049.png](images/EMT4Plot3D-049.png)

Euler juga dapat memplot permukaan terparameterisasi (*parameterized
surfaces*), ketika parameternya berupa nilai x, y, dan z dari citra
kisi persegi panjang (*rectangular grid*) dalam ruang.


Untuk demo berikut, kita menyiapkan parameter u dan v, lalu
menghasilkan koordinat ruang dari kedua parameter tersebut.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/EMT4Plot3D-050.png](images/EMT4Plot3D-050.png)

Berikut adalah contoh yang lebih rumit, yang akan tampak memukau jika
dilihat menggunakan kacamata merah/sian (*red/cyan glasses*).


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/EMT4Plot3D-051.png](images/EMT4Plot3D-051.png)

# Plot Statistik

Diagram batang (*bar plots*) juga dimungkinkan. Untuk membuatnya, kita
harus menyediakan:


* 
`x`: vektor baris (*row vector*) dengan $n+1$ elemen

* 
`y`: vektor kolom (*column vector*) dengan $n+1$ elemen

* 
`z`: matriks nilai berukuran $n \times n$.


Ukuran `z` boleh lebih besar, tetapi hanya nilai sebesar $n \times n$
yang akan digunakan.


Pada contoh ini, pertama-tama kita menghitung nilai-nilainya. Kemudian
kita menyesuaikan `x` dan `y`, sehingga vektor-vektor tersebut
berpusat tepat pada nilai yang digunakan.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


![images/EMT4Plot3D-052.png](images/EMT4Plot3D-052.png)

Permukaan (*surface*) pada suatu plot juga dapat dipisahkan menjadi
dua bagian atau lebih.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/EMT4Plot3D-053.png](images/EMT4Plot3D-053.png)

Jika Anda memuat atau menghasilkan matriks data `M` dari sebuah file
dan perlu memplotnya dalam bentuk 3D, Anda dapat menskalakan matriks
tersebut ke rentang `[-1,1]` menggunakan `scale(M)`, atau menskalakan
matriks tersebut dengan parameter `&gt;zscale`. Cara ini juga dapat
digabungkan dengan faktor penskalaan individual yang diterapkan
sebagai tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):


![images/EMT4Plot3D-054.png](images/EMT4Plot3D-054.png)

\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/EMT4Plot3D-055.png](images/EMT4Plot3D-055.png)

# Permukaan Benda Putar

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/EMT4Plot3D-056.png](images/EMT4Plot3D-056.png)

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


$$\left(y^2+x^2-1\right)^3-x^2\,y^3$$Kita ingin memutar kurva hati (*heart curve*) mengelilingi sumbu-y.
Berikut adalah ekspresi yang mendefinisikan kurva hati tersebut:


$$f(x,y)=(x^2+y^2-1)^3-x^2.y^3.$$Selanjutnya, kita tetapkan


$$x=r.cos(a),\quad y=r.sin(a).$$\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


$$\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(  3\,a\right)-2\,\sin a\right)\,r^5}{16}$$Hal ini memungkinkan kita untuk mendefinisikan fungsi numerik yang
mencari nilai `r`, jika nilai `a` diketahui. Dengan fungsi tersebut,
kita dapat memplot bentuk hati yang diputar tersebut sebagai sebuah
permukaan parametrik (*parametric surface*).


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


![images/EMT4Plot3D-061.png](images/EMT4Plot3D-061.png)

Berikut adalah plot 3D dari bangun di atas yang diputar mengelilingi
sumbu-z. Kita akan mendefinisikan fungsi yang mendeskripsikan objek
tersebut.


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


![images/EMT4Plot3D-062.png](images/EMT4Plot3D-062.png)

# Plot 3D Khusus

Fungsi `plot3d` memang sangat berguna, tetapi belum memenuhi semua
kebutuhan. Selain rutinitas dasar lainnya, Anda juga dapat membuat
plot berbingkai (*framed plot*) dari objek apa pun yang Anda inginkan.


Meskipun Euler bukanlah program khusus 3D, perangkat lunak ini dapat
menggabungkan beberapa objek dasar. Kita akan mencoba
memvisualisasikan sebuah paraboloid beserta garis singgungnya
(*tangent*).


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Sekarang `framedplot()` menyediakan bingkai-bingkai (*frames*)
tersebut dan mengatur tampilan (*views*) grafiknya.


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/EMT4Plot3D-063.png](images/EMT4Plot3D-063.png)

Dengan cara yang sama, Anda dapat memplot bidang kontur (*contour
plane*) secara manual. Perlu dicatat bahwa `plot3d()` mengatur jendela
tampilan ke `fullwindow()` secara bawaan (*default*), sedangkan
`plotcontourplane()` mengasumsikan pengaturan tersebut sudah aktif.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


![images/EMT4Plot3D-064.png](images/EMT4Plot3D-064.png)

# Animasi

Euler dapat menggunakan *frame* (bingkai) untuk menghitung animasi
terlebih dahulu (*pre-compute*).


Salah satu fungsi yang memanfaatkan teknik ini adalah `rotate`. Fungsi
ini dapat mengubah sudut pandang dan menggambar ulang plot 3D. Fungsi
ini memanggil `addpage()` untuk setiap plot baru, dan akhirnya
menganimasikan plot-plot tersebut.


Silakan pelajari kode sumber (*source*) dari `rotate` untuk melihat
detail selengkapnya.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/EMT4Plot3D-065.png](images/EMT4Plot3D-065.png)

# Menggambar Povray

Dengan bantuan file Euler `povray.e`, Euler dapat menghasilkan file
Povray. Hasilnya sangat indah untuk dilihat.


Anda perlu menginstal Povray (32bit atau 64bit) dari
[http://www.povray.org/](http://www.povray.org/), lalu memasukkan
sub-direktori "bin" dari Povray ke dalam *environment path*, atau
mengatur variabel `defaultpovray` dengan jalur lengkap (*full path*)
yang mengarah ke `pvengine.exe`.


Antarmuka Povray pada Euler menghasilkan file-file Povray di direktori
*home* pengguna, lalu memanggil Povray untuk mengurai (*parse*)
file-file tersebut. Nama file bawaannya adalah `current.pov`, dan
direktori bawaannya adalah `eulerhome()`, yang biasanya terletak di
`c:\Users\Username\Euler`. Povray akan menghasilkan file PNG yang
kemudian dapat dimuat oleh Euler ke dalam *notebook*. Untuk
membersihkan file-file ini, gunakan fungsi `povclear()`.


Fungsi `pov3d` memiliki konsep yang sama dengan `plot3d`. Fungsi ini
dapat menghasilkan grafik dari fungsi $f(x,y)$, atau sebuah permukaan
dengan koordinat `X,Y,Z` dalam bentuk matriks, termasuk garis
ketinggian (*level lines*) opsional. Fungsi ini menjalankan
*raytracer* secara otomatis, dan memuat adegan (*scene*) tersebut ke
dalam *notebook* Euler.


Selain `pov3d()`, terdapat banyak fungsi yang menghasilkan objek-objek
Povray. Fungsi-fungsi ini mengembalikan *string* yang berisi kode
Povray untuk objek-objek tersebut. Untuk menggunakan fungsi-fungsi
ini, mulailah file Povray dengan `povstart()`. Kemudian gunakan
`writeln(...)` untuk menuliskan objek-objek ke dalam file adegan.
Terakhir, akhiri file dengan `povend()`. Secara bawaan, *raytracer*
akan berjalan, dan gambar PNG akan disisipkan ke dalam *notebook*
Euler.


Fungsi-fungsi objek memiliki parameter yang disebut `look`, yang
memerlukan sebuah *string* berisi kode Povray untuk tekstur dan
penyelesaian akhir (*finish*) dari objek tersebut. Fungsi `povlook()`
dapat digunakan untuk menghasilkan *string* ini. Fungsi ini memiliki
parameter untuk warna, transparansi, *Phong Shading*, dan lain-lain.


Perhatikan bahwa ruang Povray memiliki sistem koordinat yang berbeda.
Antarmuka ini menerjemahkan semua koordinat ke dalam sistem Povray.
Jadi, Anda dapat tetap berpikir dalam sistem koordinat Euler dengan
sumbu-z mengarah vertikal ke atas, serta sumbu x, y, z mengikuti
aturan tangan kanan (*right hand sense*).


Anda perlu memuat file povray terlebih dahulu.


\>load povray;


Pastikan direktori `bin` Povray sudah ada di dalam *path* sistem. Jika
belum, ubah variabel berikut agar berisi jalur (*path*) menuju file
eksekusi (*executable*) povray.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Sebagai gambaran awal, kita akan memplot sebuah fungsi sederhana.
Perintah berikut akan menghasilkan file povray di direktori pengguna
Anda, lalu menjalankan Povray untuk melakukan proses *ray tracing*
pada file tersebut.


Jika Anda menjalankan perintah berikut, antarmuka grafis (GUI) Povray
akan terbuka, menjalankan file tersebut, dan menutupnya secara
otomatis. Demi alasan keamanan, Anda akan ditanya apakah Anda
mengizinkan file `.exe` tersebut untuk dijalankan. Anda dapat menekan
tombol batal (*cancel*) untuk menghentikan pertanyaan serupa
selanjutnya. Anda mungkin juga perlu menekan OK pada jendela Povray
untuk menyetujui dialog awal (*start-up dialog*) dari Povray.


\>plot3d("x^2+y^2",zoom=2):


![images/EMT4Plot3D-066.png](images/EMT4Plot3D-066.png)

\>pov3d("x^2+y^2",zoom=3);


![images/EMT4Plot3D-067.png](images/EMT4Plot3D-067.png)

Kita dapat membuat fungsi tersebut menjadi transparan dan menambahkan
penyelesaian akhir (*finish*) yang lain. Kita juga dapat menambahkan
garis ketinggian (*level lines*) pada plot fungsi tersebut.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


![images/EMT4Plot3D-068.png](images/EMT4Plot3D-068.png)

Terkadang, kita perlu mencegah penskalaan otomatis pada fungsi
tersebut dan menskalakannya secara manual.


Kita akan memplot himpunan titik-titik pada bidang kompleks, di mana
hasil kali jarak titik-titik tersebut ke 1 dan -1 sama dengan 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


![images/EMT4Plot3D-069.png](images/EMT4Plot3D-069.png)

# Memplot dengan Koordinat

Alih-alih menggunakan fungsi, kita dapat memplot menggunakan
koordinat. Seperti pada `plot3d`, kita memerlukan tiga matriks untuk
mendefinisikan objek tersebut.


Pada contoh ini, kita akan memutar sebuah fungsi mengelilingi sumbu-z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


![images/EMT4Plot3D-070.png](images/EMT4Plot3D-070.png)

Pada contoh berikut, kita akan memplot gelombang teredam (*damped
wave*). Kita menghasilkan gelombang tersebut menggunakan bahasa
matriks dari Euler.


Kita juga akan menunjukkan bagaimana objek tambahan dapat dimasukkan
ke dalam adegan `pov3d`. Untuk cara pembuatan objek, silakan lihat
contoh-contoh berikutnya. Perlu dicatat bahwa `plot3d` menskalakan
plot sehingga muat ke dalam kubus satuan (*unit cube*).


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


![images/EMT4Plot3D-071.png](images/EMT4Plot3D-071.png)

Dengan metode bayangan (*shading*) tingkat lanjut dari Povray, jumlah
titik yang sangat sedikit pun dapat menghasilkan permukaan yang sangat
halus. Trik ini hanya akan terlihat jelas pada bagian tepi
(*boundaries*) dan bayangan.


Untuk melakukan hal ini, kita perlu menambahkan vektor normal di
setiap titik matriks.


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

Persamaan permukaannya adalah `[x,y,Z]`. Kita menghitung kedua
turunannya terhadap x dan y, lalu mengambil hasil kali silangnya
(*cross product*) sebagai vektor normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Kita mendefinisikan vektor normal sebagai hasil kali silang (*cross
product*) dari turunan-turunan tersebut, lalu mendefinisikan fungsi
koordinatnya.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Kita hanya menggunakan 25 titik.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


![images/EMT4Plot3D-072.png](images/EMT4Plot3D-072.png)

Berikut adalah simpul *Trefoil* (*Trefoil knot*) yang dibuat oleh A.
Busser di Povray. Terdapat versi yang lebih baik dari contoh ini di
bagian contoh.


  <a href="`Examples\Trefoil Knot.html">Trefoil Knot`</a>  

Agar tampilan terlihat bagus tanpa perlu menggunakan terlalu banyak
titik, kita menambahkan vektor normal di sini. Kita menggunakan Maxima
untuk menghitung vektor normal tersebut secara otomatis. Pertama, kita
definisikan ketiga fungsi untuk koordinatnya sebagai ekspresi
simbolik.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Kemudian, kita definisikan kedua vektor turunannya terhadap x dan y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Sekarang adalah vektor normalnya, yang merupakan hasil kali silang
(*cross product*) dari kedua turunan tersebut.


\>dn &= crossproduct(dx,dy);


Sekarang kita mengevaluasi semua ini secara numerik.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor normal merupakan hasil evaluasi dari ekspresi simbolik `dn[i]`
untuk `i=1,2,3`. Sintaks untuk melakukan hal ini adalah
`&amp;"expression"(parameters)`. Ini merupakan alternatif dari metode pada
contoh sebelumnya, di mana kita mendefinisikan ekspresi simbolik `NX`,
`NY`, dan `NZ` terlebih dahulu.


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


![images/EMT4Plot3D-073.png](images/EMT4Plot3D-073.png)

Kita juga dapat menghasilkan kisi (*grid*) dalam ruang 3D.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


![images/EMT4Plot3D-074.png](images/EMT4Plot3D-074.png)

Dengan menggunakan `povgrid()`, kita juga dapat membuat berbagai
kurva.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


![images/EMT4Plot3D-075.png](images/EMT4Plot3D-075.png)

# Objek Povray

Sebelumnya, kita menggunakan `pov3d` untuk memplot permukaan.
Antarmuka Povray di Euler juga dapat menghasilkan objek Povray.
Objek-objek ini disimpan sebagai string di dalam Euler dan perlu
ditulis ke dalam berkas (*file*) Povray.


Kita memulai keluaran tersebut dengan perintah `povstart()`.


\>povstart(zoom=4);


Pertama-tama, kita mendefinisikan ketiga silinder tersebut dan
menyimpannya ke dalam variabel bertipe string di Euler.


Fungsi-fungsi seperti `povx()` dan sejenisnya hanya mengembalikan
vektor `[1,0,0]`, yang sebenarnya juga bisa langsung digunakan sebagai
penggantinya.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String tersebut berisi kode Povray, yang pada tahap ini belum perlu
kita pahami secara mendalam.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti yang Anda lihat, kita telah menambahkan tekstur pada
objek-objek tersebut dalam tiga warna yang berbeda.


Hal ini dilakukan menggunakan fungsi `povlook()`, yang menghasilkan
string berisi kode Povray terkait. Kita dapat menggunakan warna bawaan
(*default*) Euler, atau mendefinisikan warna kita sendiri. Kita juga
dapat menambahkan efek transparansi maupun mengubah pencahayaan
sekitar (*ambient light*).


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita mendefinisikan objek irisan (*intersection*), lalu
menuliskan hasilnya ke dalam berkas (*file*).


\>writeln(povintersection([c1,c2,c3]));


Irisan dari tiga silinder memang sulit untuk dibayangkan secara
visual, jika Anda belum pernah melihat bentuknya sebelumnya.


\>povend;


![images/EMT4Plot3D-076.png](images/EMT4Plot3D-076.png)

Fungsi-fungsi berikut menghasilkan sebuah fraktal secara rekursif.


Fungsi pertama menunjukkan bagaimana Euler menangani objek Povray
sederhana. Fungsi `povbox()` mengembalikan sebuah string yang berisi
koordinat kotak (*box*), tekstur, dan tampilan akhir (*finish*).


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">     if n==1 then writeln(onebox(x,y,z,h));
     else
       h=h/3;
       fractal(x,y,z,h,n-1);
       fractal(x+2*h,y,z,h,n-1);
       fractal(x,y+2*h,z,h,n-1);
       fractal(x,y,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z,h,n-1);
       fractal(x+2*h,y,z+2*h,h,n-1);
       fractal(x,y+2*h,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z+2*h,h,n-1);
       fractal(x+h,y+h,z+h,h,n-1);
     endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


![images/EMT4Plot3D-077.png](images/EMT4Plot3D-077.png)

Selisih (*difference*) memungkinkan kita untuk memotong satu objek
menggunakan objek lainnya. Sama seperti irisan (*intersection*), fitur
ini merupakan bagian dari objek CSG (*Constructive Solid Geometry*)
pada Povray.


\>povstart(light=[5,-5,5],fade=10);


Untuk demonstrasi ini, kita mendefinisikan sebuah objek langsung di
dalam Povray, alih-alih menggunakan string di Euler. Definisi tersebut
akan langsung ditulis ke dalam berkas (*file*).


Koordinat kotak (*box*) yang bernilai `-1` di sini hanyalah bentuk
singkat dari vektor `[-1,-1,-1]`.


\>povdefine("mycube",povbox(-1,1));


Kita dapat menggunakan objek ini di dalam fungsi `povobject()`, yang
akan mengembalikan sebuah string seperti biasa.


\>c1=povobject("mycube",povlook(red));


Kita menghasilkan kubus kedua, lalu memutar (*rotate*) dan
menskalakannya (*scale*) sedikit.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Kemudian kita mengambil selisih (*difference*) dari kedua objek
tersebut.


\>writeln(povdifference(c1,c2));


Sekarang tambahkan tiga sumbu (*axes*).


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


![images/EMT4Plot3D-078.png](images/EMT4Plot3D-078.png)

# Fungsi Implisit

Povray dapat memplot himpunan di mana $f(x,y,z)=0$, sama seperti
parameter implisit pada `plot3d`. Namun, hasilnya terlihat jauh lebih
baik.


Sintaks untuk fungsi-fungsi ini sedikit berbeda. Anda tidak dapat
menggunakan keluaran dari Maxima maupun ekspresi Euler.


$$((x^2+y^2-c^2)^2+(z^2-1)^2)*((y^2+z^2-c^2)^2+(x^2-1)^2)*((z^2+x^2-c^2)^2+(y^2-1)^2)=d $$\>povstart(angle=70°,height=50°,zoom=4);

\>c=0.5; d=0.05;

\>povdefine("c",""+c);

\>povdefine("d",""+d);

\>writeln(povsurface("(pow(pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d",povlook(red),maxgradient=50));

\>povend();


    Error : Povray error!
    
    Error generated by error() command
    
    povray:
        error("Povray error!");
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


![images/EMT4Plot3D-080.png](images/EMT4Plot3D-080.png)

\>povstart(angle=70°,height=50°,zoom=4);


Buat permukaan implisit. Perhatikan perbedaan sintaks pada ekspresi
tersebut.


\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


![images/EMT4Plot3D-081.png](images/EMT4Plot3D-081.png)

# Objek Mesh

Dalam contoh ini, kita akan menunjukkan cara membuat objek *mesh* dan
menggambarnya beserta informasi tambahan.


Kita ingin memaksimalkan $xy$ dengan syarat $x+y=1$, serta
mendemonstrasikan persinggungan garis-garis kontur (*level lines*).


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


Kita tidak dapat menyimpan objek tersebut di dalam sebuah string
seperti sebelumnya karena ukurannya terlalu besar. Oleh karena itu,
kita mendefinisikan objek tersebut di dalam berkas Povray menggunakan
`#declare`. Fungsi `povtriangle()` melakukan hal ini secara otomatis.
Fungsi ini juga dapat menerima vektor normal, sama seperti `pov3d()`.


Kode berikut mendefinisikan objek *mesh* tersebut dan langsung
menuliskannya ke dalam berkas.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita mendefinisikan dua cakram (*discs*), yang nantinya akan
diiriskan (*intersected*) dengan permukaan tersebut.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tuliskan permukaan tersebut dikurangi kedua cakram (*discs*) itu.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Tuliskan kedua perpotongan (*intersections*) tersebut.


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Tuliskan sebuah titik pada nilai maksimumnya (*maximum*).


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Tambahkan sumbu-sumbu koordinat dan selesaikan.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


![images/EMT4Plot3D-082.png](images/EMT4Plot3D-082.png)

# Anaglyph di Povray

Untuk menghasilkan anaglif (*anaglyph*) bagi kacamata merah/sian
(*red/cyan*), Povray harus dijalankan dua kali dari posisi kamera yang
berbeda. Proses ini menghasilkan dua berkas Povray dan dua berkas PNG,
yang kemudian dimuat menggunakan fungsi `loadanaglyph()`.


Tentu saja, Anda memerlukan kacamata merah/sian untuk melihat
contoh-contoh berikut dengan baik.


Fungsi `pov3d()` memiliki opsi sederhana untuk menghasilkan anaglif.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


![images/EMT4Plot3D-083.png](images/EMT4Plot3D-083.png)

Jika Anda membuat sebuah adegan (*scene*) dengan objek-objek, Anda
perlu memasukkan proses pembuatan adegan tersebut ke dalam sebuah
fungsi, lalu menjalankannya dua kali dengan nilai yang berbeda untuk
parameter anaglif (*anaglyph*).


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90°));
      cly=povobject(cl,rotate=yrotate(90°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
Fungsi `povanaglyph()` melakukan semua ini. Parameter-parameternya
merupakan gabungan dari parameter pada `povstart()` dan `povend()`.


\>povanaglyph("myscene",zoom=4.5);


![images/EMT4Plot3D-084.png](images/EMT4Plot3D-084.png)

# Mendefinisikan Objek Sendiri

Antarmuka Povray di Euler berisi banyak objek. Namun, Anda tidak
terbatas hanya pada objek-objek tersebut. Anda dapat membuat objek
sendiri yang menggabungkan objek lain, atau membuat objek yang
sepenuhnya baru.


Kita akan mendemonstrasikan sebuah torus. Perintah Povray untuk objek
ini adalah `"torus"`. Jadi, kita mengembalikan sebuah string berisi
perintah ini beserta parameter-parameternya. Perhatikan bahwa posisi
torus selalu berpusat di titik asal (*origin*).


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Ini adalah torus pertama kita.


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Mari kita gunakan objek ini untuk membuat torus kedua yang digeser
(*translated*) dan diputar (*rotated*).


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang kita menempatkan objek-objek ini ke dalam sebuah adegan
(*scene*). Untuk tampilannya, kita menggunakan *Phong Shading*.


\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
`&gt;povend();`


memanggil program Povray. Namun, jika terjadi kesalahan (*error*),
program tersebut tidak menampilkan pesan kesalahannya. Oleh karena
itu, sebaiknya Anda menggunakan


`&gt;povend(&lt;exit);`


jika ada sesuatu yang tidak berfungsi. Perintah ini akan membiarkan
jendela Povray tetap terbuka.


\>povend(h=320,w=480);


![images/EMT4Plot3D-085.png](images/EMT4Plot3D-085.png)

Berikut adalah contoh yang lebih mendetail. Kita menyelesaikan


$$Ax \le b, \quad x \ge 0, \quad c.x \to \text{Max.}$$dan menampilkan titik-titik layak (*feasible points*) serta nilai
optimumnya dalam sebuah plot 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama, mari kita periksa apakah contoh ini memiliki solusi sama
sekali.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Ya, contoh ini memiliki solusi.


Selanjutnya kita mendefinisikan dua objek. Yang pertama adalah bidang


$$a \cdot x \le b$$\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Kemudian kita mendefinisikan irisan (*intersection*) dari semua
setengah ruang (*half spaces*) dan sebuah kubus.


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
Sekarang kita dapat memplot adegan (*scene*) tersebut.


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>  
Berikut adalah sebuah lingkaran di sekitar titik optimum.


\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));


Dan sebuah panah (*arrow*, kemungkinan salah ketik dari *error* pada
teks asli) ke arah titik optimum.


\>writeln(povarrow(x,c\*0.5,povlook(red)));


Kita menambahkan teks ke layar. Teks hanyalah sebuah objek 3D. Kita
perlu menempatkan dan memutarnya sesuai dengan sudut pandang kita.


\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


![images/EMT4Plot3D-088.png](images/EMT4Plot3D-088.png)

# Contoh Lainnya

Anda dapat menemukan beberapa contoh lainnya untuk Povray di Euler
dalam file-file berikut.


  <a href="Examples/Dandelin Spheres.html">Examples/Dandelin Spheres</a>  

  <a href="Examples/Donat Math.html">Examples/Donat Math</a>  

  <a href="Examples/Trefoil Knot.html">Examples/Trefoil Knot</a>  

  <a href="Examples/Optimization by Affine Scaling.html">Examples/Optimization by Affine Scaling</a>  

# Beberapa Contoh Penyelesaian Masalah Kurva/plot 3D

## Soal 1



Gambarkan grafik permukaan 3D dari fungsi dua variabel


$$f(x,y) = \sin(x) \cdot \cos(y)$$pada interval tertutup


$$-3 \le x \le 3, \quad -3 \le y \le 3$$\>aspect(1.5); // Mengatur rasio aspek tampilan

\>x = -3:0.2:3; y = x'; // Membuat grid koordinat x dan y

\>z = sin(x) \* cos(y); // Menghitung nilai ketinggian z

\>plot3d(x, y, z, \>hue, \>spectral, grid=10, title="Plot Permukaan 3D"):


![images/EMT4Plot3D-091.png](images/EMT4Plot3D-091.png)

Kesimpulan: plot3d(x, y, z) secara otomatis membentuk jaring permukaan
(mesh) dari perkalian matriks koordinat bidang datar x dan y.
Penambahan atribut visual seperti &gt;hue dan &gt;spectral sangat efektif
untuk memetakan variasi ketinggian nilai z melalui gradasi warna.


## Soal 2



Gambarkan kurva ruang 3D yang didefinisikan oleh sistem persamaan
parametrik


$$x(t) = \cos(t), \quad y(t) = \sin(t), \quad z(t) = \frac{t}{5}$$

untuk batasan parameter


$$0 \le t \le 6\pi$$\>t = linspace(0, 6\*pi, 300); // Membuat 300 titik parameter t

\>x = cos(t);

\>y = sin(t);

\>z = t / 5;

\>plot3d(x, y, z, \>wire, linewidth=2, color=blue, title="Kurva Helix 3D"):


![images/EMT4Plot3D-094.png](images/EMT4Plot3D-094.png)

Kesimpulan: Untuk menggambar lintasan kurva 1 dimensi di dalam ruang
3D (seperti helix), parameter &gt;wire wajib disertakan dalam fungsi
plot3d. Tanpa opsi tersebut, EMT akan mencoba menghubungkan
titik-titik menjadi bidang tertutup, bukan garis lintasan.


## Soal 3



Gambarkan permukaan tertutup berbentuk torus dengan persamaan
parametrik


$$X(u,v) = (R + r\cos(v))\cos(u), \quad Y(u,v) = (R + r\cos(v))\sin(u), \quad Z(u,v) = r\sin(v)$$dengan nilai jari-jari utama dan jari-jari tabung


$$R = 3, \quad r = 1, \quad 0 \le u, v \le 2\pi$$\>u = linspace(0, 2\*pi, 60); // Sudut lingkaran utama

\>v = linspace(0, 2\*pi, 40)'; // Sudut penampang tabung (vektor kolom)

\>R = 3; r = 1;

\>X = (R + r\*cos(v)) \* cos(u);

\>Y = (R + r\*cos(v)) \* sin(u);

\>Z = r \* sin(v) \* ones(size(u));

\>plot3d(X, Y, Z, \>hue, scale=4, title="Torus Parametrik 3D"):


![images/EMT4Plot3D-097.png](images/EMT4Plot3D-097.png)

Kesimpulan: Bentuk objek 3D berongga atau tertutup (seperti torus)
dapat dibangun dengan mengalikan vektor baris dan vektor kolom dari
dua sudut parameter independen ($u$ dan $v$). Teknik vektorisasi ini
menghasilkan matriks koordinat penuh tanpa perlu menggunakan
perulangan (loop) manual.


## Soal 4



Gambarkan permukaan bola dalam ruang 3D yang memenuhi persamaan
implisit


$$x^2 + y^2 + z^2 = 4$$pada domain kotak batas


$$x, y, z \in [-2.5, 2.5]$$\>expr &= "x^2 + y^2 + z^2 - 4"; // Mendefinisikan fungsi f(x,y,z) = 0  

\>plot3d(expr, xmin=-2.5, xmax=2.5, ymin=-2.5, ymax=2.5, zmin=-2.5, zmax=2.5, \>implicit, title="Plot Implisit Bola"):


![images/EMT4Plot3D-100.png](images/EMT4Plot3D-100.png)

Kesimpulan: Opsi &gt;implicit memungkinkan EMT memvisualisasikan
persamaan yang sulit atau tidak bisa diubah ke bentuk eksplisit $z =
f(x,y)$. Namun, metode ini mewajibkan pendefinisian batas kotak ruang
(xmin hingga zmax) sebagai area pencarian titik nol persamaan.


