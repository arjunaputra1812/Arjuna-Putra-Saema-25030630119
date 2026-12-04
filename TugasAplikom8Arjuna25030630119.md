# EMT untuk Statistika
Dalam buku catatan (*notebook*) ini, kami mendemonstrasikan plot
statistik utama, uji statistik, dan distribusi di Euler.


Mari kita mulai dengan beberapa statistika deskriptif. Ini bukan
pengantar statistika, jadi Anda mungkin memerlukan sedikit latar
belakang pengetahuan untuk memahami detailnya.


Asumsikan pengukuran berikut ini. Kita ingin menghitung nilai
rata-rata (*mean*) dan simpangan baku (*standard deviation*) yang
terukur.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Kita dapat membuat plot kotak-garis (*box-and-whiskers plot*) untuk
data tersebut. Dalam kasus kita, tidak ada pencilan (*outliers*).


\>aspect(1.75); boxplot(M):


![images/EMT4Statistika-001.png](images/EMT4Statistika-001.png)

Kita menghitung probabilitas bahwa suatu nilai lebih besar dari 1005,
dengan mengasumsikan nilai-nilai yang terukur berasal dari distribusi
normal.


Semua fungsi untuk distribusi di Euler diakhiri dengan ...dis dan
menghitung distribusi probabilitas kumulatif (*cumulative probability
distribution* / CPF).


$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$Kita mencetak hasilnya dalam % dengan akurasi 2 digit menggunakan
fungsi print.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Untuk contoh berikutnya, kita mengasumsikan jumlah pria berikut ini
dalam rentang ukuran yang diberikan.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut adalah plot dari distribusi tersebut.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/EMT4Statistika-003.png](images/EMT4Statistika-003.png)

Kita dapat memasukkan data mentah tersebut ke dalam sebuah tabel.


Tabel merupakan suatu metode untuk menyimpan data statistik. Tabel
kita harus berisi tiga kolom: Awal rentang, akhir rentang, dan jumlah
pria dalam rentang tersebut.


Tabel dapat dicetak dengan tajuk (*header*). Kita menggunakan vektor
string untuk mengatur tajuknya.


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

Jika kita membutuhkan nilai rata-rata dan statistik lainnya dari
ukuran-ukuran tersebut, kita perlu menghitung titik tengah dari
rentang yang ada. Kita dapat menggunakan dua kolom pertama dari tabel
kita untuk keperluan ini.


Simbol "|" digunakan untuk memisahkan kolom, fungsi "writetable"
digunakan untuk menulis tabel, dengan opsi "labc" untuk menentukan
tajuk (*header*) kolom.


\>(T[,1]+T[,2])/2 // the midpoint of each interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Namun, jauh lebih mudah untuk melipat (*fold*) rentang-rentang
tersebut menggunakan vektor [1/2,1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rata-rata (*mean*) dan simpangan
(*deviation*) dari sampel dengan frekuensi yang diberikan.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Mari kita tambahkan distribusi normal dari nilai-nilai tersebut ke
plot batang di atas. Rumus distribusi normal dengan rata-rata (*mean*)
m dan simpangan baku (*standard deviation*) d adalah:


$$y=\frac{1}{d\sqrt{2\pi}}e^{\frac{-(x-m)^2}{2d^2}}.$$Karena nilainya berada di antara 0 dan 1, untuk memplotnya pada plot
batang, nilai tersebut harus dikalikan dengan 4 kali total jumlah
data.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/EMT4Statistika-005.png](images/EMT4Statistika-005.png)

# Tabel

Di dalam direktori buku catatan (*notebook*) ini, Anda akan menemukan
sebuah berkas yang berisi tabel. Data tersebut merepresentasikan hasil
dari sebuah survei. Berikut adalah empat baris pertama dari berkas
tersebut. Data ini berasal dari buku daring bahasa Jerman berjudul
"Einführung in die Statistik mit R" karya A. Handl.


\>printfile("table.dat",4);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

Tabel tersebut berisi 7 kolom yang terdiri atas angka atau token
(string). Kita ingin membaca tabel tersebut dari berkas. Pertama, kita
menggunakan terjemahan kita sendiri untuk token-token tersebut.


Untuk melakukan ini, kita mendefinisikan sekumpulan token. Fungsi
strtokens() mengambil vektor string dari token-token pada sebuah
string yang diberikan.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang kita membaca tabel dengan terjemahan-terjemahan ini.


Argumen tok2, tok4, dll. adalah terjemahan dari kolom-kolom tabel
tersebut. Argumen-argumen ini tidak ada di dalam daftar parameter
readtable(), sehingga Anda perlu menyediakannya dengan ":=".


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;


Untuk mencetak, kita perlu menentukan sekumpulan token yang sama. Kita
hanya mencetak empat baris pertama.


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n

Titik-titik "." merepresentasikan nilai yang tidak tersedia.


Jika kita tidak ingin menentukan token-token untuk terjemahan terlebih
dahulu, kita hanya perlu menentukan kolom mana yang berisi token dan
bukan angka.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


Fungsi readtable() sekarang mengembalikan sekumpulan token.


\>tok


    m
    n
    f
    y
    g
    vg

Tabel tersebut berisi entri-entri dari berkas dengan token-token yang
telah diterjemahkan menjadi angka.


String khusus NA="." ditafsirkan sebagai "Not Available" (Tidak
Tersedia), dan mendapatkan nilai NAN (*not a number* / bukan angka) di
dalam tabel. Terjemahan ini dapat diubah menggunakan parameter NA dan
NAval.


\>MT[1]


    [1,  1,  30,  2,  NAN,  1.8,  2]

Berikut adalah isi tabel dengan angka-angka yang belum diterjemahkan.


\>writetable(MT,wc=5)


        1    1   30    2    .  1.8    2
        2    3   23    4    5  1.8    2
        3    3   26    4    5  1.8    4
        4    1   33    2    .  2.8    2
        5    1   37    2    .  1.8    2
        6    1   28    4    5  2.8    4
        7    3   31    4    6  2.8    2
        8    1   23    2    .  0.8    2
        9    3   24    4    6  1.8    4
       10    1   26    2    .  1.8    2
       11    3   23    4    6  1.8    4
       12    1   32    4    5  1.8    2
       13    1   29    4    6  1.8    4
       14    3   25    4    5  1.8    4
       15    3   31    4    5  0.8    2
       16    1   26    4    5  2.8    2
       17    1   37    2    .  3.8    2
       18    1   38    4    5    .    2
       19    3   29    2    .  3.8    2
       20    3   28    4    6  1.8    2
       21    3   28    4    1  2.8    4
       22    3   28    4    6  1.8    4
       23    3   38    4    5  2.8    2
       24    3   27    4    1  1.8    4
       25    1   27    2    .  2.8    4

Untuk kemudahan, Anda dapat memasukkan keluaran (*output*) dari
readtable() ke dalam sebuah daftar (*list*).


\>Table={{readtable("table.dat",ctok=ctok)}};


Dengan menggunakan kolom-kolom token yang sama serta token-token yang
dibaca dari berkas, kita dapat mencetak tabel tersebut. Kita dapat
menentukan ctok, tok, dll., atau menggunakan daftar (*list*) Table.


\>writetable(Table,ctok=ctok,wc=5);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n
         11    f   23       y         vg  1.8       y
         12    m   32       y          g  1.8       n
         13    m   29       y         vg  1.8       y
         14    f   25       y          g  1.8       y
         15    f   31       y          g  0.8       n
         16    m   26       y          g  2.8       n
         17    m   37       n          .  3.8       n
         18    m   38       y          g    .       n
         19    f   29       n          .  3.8       n
         20    f   28       y         vg  1.8       n
         21    f   28       y          m  2.8       y
         22    f   28       y         vg  1.8       y
         23    f   38       y          g  2.8       n
         24    f   27       y          m  1.8       y
         25    m   27       n          .  2.8       y

Fungsi tablecol() mengembalikan nilai-nilai dari kolom-kolom tabel,
melewati baris mana pun yang memiliki nilai NAN ("." di dalam berkas),
serta indeks dari kolom-kolom yang berisi nilai-nilai tersebut.


\>{c,i}=tablecol(MT,[5,6]);


Kita dapat menggunakan ini untuk mengekstrak kolom-kolom dari tabel
tersebut untuk membuat tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


        Person Evaluation       Tip
             2          g       1.8
             3          g       1.8
             6          g       2.8
             7         vg       2.8
             9         vg       1.8
            11         vg       1.8
            12          g       1.8
            13         vg       1.8
            14          g       1.8
            15          g       0.8
            16          g       2.8
            20         vg       1.8
            21          m       2.8
            22         vg       1.8
            23          g       2.8
            24          m       1.8

Tentu saja, dalam hal ini kita perlu mengekstrak tabel itu sendiri
dari daftar (*list*) Table.


\>MT=Table[1];


Tentu saja, kita juga dapat menggunakannya untuk menentukan nilai
rata-rata (*mean*) dari suatu kolom atau nilai statistik lainnya.


\>mean(tablecol(MT,6))


    2.175

Fungsi getstatistics() mengembalikan elemen-elemen di dalam sebuah
vektor beserta jumlah kemunculannya (*counts*). Kita menerapkannya
pada nilai "m" dan "f" di kolom kedua dari tabel kita.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    [1,  3]
    [12,  13]

Kita dapat mencetak hasilnya di dalam sebuah tabel baru.


\>writetable(count',labr=tok[xu])


             m        12
             f        13

Fungsi selecttable() mengembalikan tabel baru dengan nilai-nilai pada
satu kolom yang dipilih dari sebuah vektor indeks. Pertama, kita
mencari indeks dari dua nilai kita di dalam tabel token.


\>v:=indexof(tok,["g","vg"])


    [5,  6]

Sekarang kita dapat memilih baris-baris tabel yang memiliki salah satu
nilai dari `v` pada baris ke-5-nya.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


Sekarang kita dapat mencetak tabel tersebut, dengan nilai-nilai yang
telah diekstrak dan diurutkan pada kolom ke-5.


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


     Person    Sex    Age Titanic Evaluation    Tip Problem
          2      f     23       y          g    1.8       n
          3      f     26       y          g    1.8       y
          6      m     28       y          g    2.8       y
         18      m     38       y          g      .       n
         16      m     26       y          g    2.8       n
         15      f     31       y          g    0.8       n
         12      m     32       y          g    1.8       n
         23      f     38       y          g    2.8       n
         14      f     25       y          g    1.8       y
          9      f     24       y         vg    1.8       y
          7      f     31       y         vg    2.8       n
         20      f     28       y         vg    1.8       n
         22      f     28       y         vg    1.8       y
         13      m     29       y         vg    1.8       y
         11      f     23       y         vg    1.8       y

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom dari
tabel tersebut. Jadi, kita mengekstrak kolom ke-2 dan ke-4 lalu
mengurutkan tabelnya.


\>i=sortedrows(MT,[2,4]);  ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         y
             m         y
             m         y
             m         y
             m         y
             f         n
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y

Dengan getstatistics(), kita juga dapat menghubungkan jumlah
kemunculan (*counts*) pada dua kolom tabel satu sama lain.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


                       n         y
             m         7         5
             f         1        12

Sebuah tabel dapat ditulis ke dalam sebuah berkas (*file*).


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


Kemudian kita dapat membaca tabel tersebut dari berkas (*file*).


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       n         y
             m         7         5
             f         1        12

Dan menghapus berkas (*file*) tersebut.


\>fileremove(filename);


# Distribusi

Dengan plot2d, terdapat metode yang sangat mudah untuk memplot
distribusi data eksperimental.


\>p=normal(1,1000); //1000 random normal-distributed sample p

\>plot2d(p,distribution=20,style="\\/"); // plot the random sample p

\>plot2d("qnormal(x,0,1)",add=1): // add the standard normal distribution plot


![images/EMT4Statistika-006.png](images/EMT4Statistika-006.png)

Perhatikan perbedaan antara diagram batang (*bar plot* - sampel) dan
kurva normal (distribusi sebenarnya). Masukkan kembali ketiga perintah
tersebut untuk melihat hasil pengambilan sampel lainnya.


Berikut adalah perbandingan dari 10 simulasi yang masing-masing
terdiri dari 1000 nilai berdistribusi normal menggunakan apa yang
disebut diagram kotak (*box plot*). Diagram ini menampilkan median,
kuartil 25% dan 75%, nilai minimum dan maksimum, serta pencilan
(*outliers*).


\>p=normal(10,1000); boxplot(p):


![images/EMT4Statistika-007.png](images/EMT4Statistika-007.png)

Untuk menghasilkan bilangan bulat acak, Euler memiliki fungsi
`intrandom`. Mari kita simulasikan lemparan dadu dan memplot
distribusinya.


Kita menggunakan fungsi `getmultiplicities(v,x)`, yang menghitung
seberapa sering elemen-elemen dari `v` muncul di dalam `x`. Kemudian
kita memplot hasilnya menggunakan `columnsplot()`.


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


![images/EMT4Statistika-008.png](images/EMT4Statistika-008.png)

Sementara `intrandom(n,m,k)` mengembalikan bilangan bulat yang
terdistribusi secara seragam dari 1 hingga `k`, dimungkinkan juga
untuk menggunakan distribusi bilangan bulat lain yang diberikan dengan
menggunakan `randpint()`.


Pada contoh berikut, probabilitas untuk 1, 2, dan 3 masing-masing
adalah 0,4, 0,1, dan 0,5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat menghasilkan nilai acak dari lebih banyak distribusi.
Lihatlah pada bagian referensi (*reference*).


Sebagai contoh, kita mencoba distribusi eksponensial. Suatu variabel
acak kontinu X dikatakan memiliki distribusi eksponensial jika PDF-nya
diberikan oleh


$$f_X(x)=\lambda e^{-\lambda x},\quad x>0,\quad \lambda>0,$$

dengan parameter


$$\lambda=\frac{1}{\mu},\quad \mu \text{ adalah nilai rata-rata (mean), dan dinotasikan sebagai } X \sim \text{Exponential}(\lambda).$$\>plot2d(randexponential(1,1000,2),\>distribution):


![images/EMT4Statistika-011.png](images/EMT4Statistika-011.png)

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi
(*distribution function*) dan inversnya.


\>plot2d("normaldis",-4,4): 


![images/EMT4Statistika-012.png](images/EMT4Statistika-012.png)

Berikut adalah salah satu cara untuk memplot kuantil (*quantile*).


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/EMT4Statistika-013.png](images/EMT4Statistika-013.png)

$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$

Probabilitas berada di area hijau adalah sebagai berikut.


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Ini dapat dihitung secara numerik dengan integral berikut.


$$\int_2^5 \frac{1}{1.5\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{x-1}{1.5})^2}\ dx.$$\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari kita bandingkan distribusi binomial dengan distribusi normal yang
memiliki nilai rata-rata (*mean*) dan simpangan baku (*deviation*)
yang sama. Fungsi `invbindis()` menyelesaikan interpolasi linear di
antara nilai-nilai bilangan bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi `qdis()` adalah kepadatan (*density*) dari distribusi
chi-kuadrat (*chi-square distribution*). Seperti biasa, Euler
memetakan vektor ke fungsi ini. Dengan demikian, kita dapat memperoleh
plot dari semua distribusi chi-kuadrat dengan derajat 5 hingga 30
dengan mudah melalui cara berikut.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/EMT4Statistika-016.png](images/EMT4Statistika-016.png)

Euler memiliki fungsi-fungsi yang akurat untuk mengevaluasi
distribusi. Mari kita periksa `chidis()` dengan sebuah integral.


Penamaannya diupayakan agar konsisten. Sebagai contoh,


* 
distribusi chi-kuadrat (*chi-square distribution*) adalah
* `chidis()`,

* 
fungsi inversnya adalah `invchidis()`,

* 
kepadatannya (*density*) adalah `qchidis()`.


Komplemen dari distribusi tersebut (ekor atas / *upper tail*) adalah
`chicdis()`.


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# Distribusi Diskrit

Untuk mendefinisikan distribusi diskrit Anda sendiri, Anda dapat
menggunakan metode berikut.


Pertama, kita menetapkan fungsi distribusinya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya adalah dengan probabilitas `wd[i+1]-wd[i]`, kita menghasilkan
nilai acak `i`.


Ini hampir merupakan distribusi seragam (*uniform distribution*). Mari
kita definisikan generator bilangan acak untuk ini. Fungsi `find(v,x)`
mencari nilai `x` di dalam vektor `v`. Fungsi ini juga berlaku untuk
vektor `x`.


\>function wrongdice (n,m) := find(wd,random(n,m))


Galatnya sangat halus sehingga kita baru dapat melihatnya jika
menggunakan iterasi yang sangat banyak.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/EMT4Statistika-017.png](images/EMT4Statistika-017.png)

Berikut adalah fungsi sederhana untuk memeriksa distribusi seragam
(*uniform distribution*) dari nilai 1...K di dalam `v`. Kita menerima
hasilnya jika untuk semua frekuensi berlaku


$$\left|f_i-\frac{1}{K}\right| < \frac{\delta}{\sqrt{n}}.$$\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Memang benar, fungsi tersebut menolak distribusi seragam (*uniform
distribution*).


\>checkrandom(wrongdice(1,1000000))


    0

Dan fungsi tersebut menerima generator acak bawaan (*built-in random
generator*).


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Pertama terdapat
`binomialsum()`, yang mengembalikan probabilitas munculnya `i` atau
kurang kejadian sukses (*hits*) dari `n` percobaan (*trials*).


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi Beta invers digunakan untuk menghitung selang kepercayaan
Clopper-Pearson (*Clopper-Pearson confidence interval*) untuk
parameter `p`. Tingkat kepercayaan bawaannya adalah `alpha`.


Arti dari selang ini adalah jika `p` berada di luar selang tersebut,
maka hasil pengamatan sebesar 410 dari 1000 merupakan kejadian yang
jarang terjadi (*rare*).


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah-perintah berikut adalah cara langsung untuk mendapatkan hasil
di atas. Namun untuk `n` yang besar, penjumlahan langsung menjadi
tidak akurat dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Sebagai informasi tambahan, `invbinsum()` menghitung invers dari
`binomialsum()`.


\>invbindis(0.75,1000,0.4)


    409.932733047

Dalam permainan Bridge, kita mengasumsikan terdapat 5 kartu yang
tersisa (dari total 52 kartu) di dua tangan (*two hands*, 26 kartu).
Mari kita hitung probabilitas terjadinya distribusi yang lebih buruk
dari 3:2 (misalnya 0:5, 1:4, 4:1, atau 5:0).


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Terdapat juga simulasi untuk distribusi multinomial (*multinomial
distributions*).


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

# Memplot Data

Untuk memplot data, kita akan mencoba menggunakan hasil pemilu Jerman
sejak tahun 1990, yang diukur berdasarkan jumlah kursi (*seats*).


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Untuk partai-partainya, kita menggunakan string nama-nama partai.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Mari kita cetak persentasenya dengan rapi.


Pertama, kita mengekstrak kolom-kolom yang diperlukan. Kolom 3 hingga
7 adalah jumlah kursi masing-masing partai, dan kolom 2 adalah jumlah
total kursi. Kolom 1 adalah tahun pemilu.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Kemudian kita mencetak statistik tersebut dalam bentuk tabel. Kita
menggunakan nama-nama tersebut sebagai header kolom, dan tahun sebagai
header baris. Lebar bawaan (*default*) untuk kolom adalah `wc=10`,
tetapi kita lebih memilih keluaran yang lebih padat. Kolom-kolom
tersebut akan diperlebar untuk menyesuaikan label kolom, jika
diperlukan.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut mengekstrak jumlah persentase dari dua
partai besar, yang menunjukkan bahwa partai-partai kecil telah
memperoleh pijakan di parlemen hingga tahun 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Terdapat juga plot statistik sederhana. Kita menggunakannya untuk
menampilkan garis dan titik secara bersamaan. Alternatifnya adalah
memanggil `plot2d` dua kali dengan `&gt;add`.


\>statplot(YT,BT1,"b"):


![images/EMT4Statistika-019.png](images/EMT4Statistika-019.png)

Tentukan beberapa warna untuk masing-masing partai.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Sekarang kita dapat memplot hasil pemilu tahun 2009 serta perubahannya
ke dalam satu plot menggunakan `figure`. Kita dapat menambahkan vektor
kolom (*vector of columns*) ke masing-masing plot.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


![images/EMT4Statistika-020.png](images/EMT4Statistika-020.png)

Plot data (*data plots*) menggabungkan baris-baris data statistik ke
dalam satu plot.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/EMT4Statistika-021.png](images/EMT4Statistika-021.png)

Plot kolom 3D (*3D columns plot*) menampilkan baris-baris data
statistik dalam bentuk kolom. Kita menyediakan label untuk baris dan
kolom tersebut. `angle` merupakan sudut pandang (*viewing angle*).


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


![images/EMT4Statistika-022.png](images/EMT4Statistika-022.png)

Representasi lainnya adalah plot mosaik (*mosaic plot*). Perhatikan
bahwa kolom-kolom pada plot ini merepresentasikan kolom-kolom matriks
di sini. Karena panjangnya label `CDU/CSU`, kita menggunakan jendela
(*window*) yang lebih kecil dari biasanya.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/EMT4Statistika-023.png](images/EMT4Statistika-023.png)

Kita juga dapat membuat diagram lingkaran (*pie chart*). Karena warna
hitam dan kuning membentuk koalisi, kita mengurutkan ulang
elemen-elemennya.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/EMT4Statistika-024.png](images/EMT4Statistika-024.png)

Berikut adalah jenis plot lainnya.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/EMT4Statistika-025.png](images/EMT4Statistika-025.png)

Beberapa jenis plot pada `plot2d` sangat cocok untuk statistika.
Berikut adalah plot impuls (*impulse plot*) dari data acak yang
terdistribusi secara seragam pada interval [0,1].


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/EMT4Statistika-026.png](images/EMT4Statistika-026.png)

Namun untuk data yang terdistribusi secara eksponensial, kita mungkin
memerlukan plot logaritmik (*logarithmic plot*).


\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/EMT4Statistika-027.png](images/EMT4Statistika-027.png)

Fungsi `columnsplot()` lebih mudah digunakan karena hanya memerlukan
sebuah vektor nilai. Selain itu, fungsi ini dapat mengatur labelnya
sesuai dengan apa pun yang kita inginkan, sebagaimana yang telah kita
demonstrasikan sebelumnya dalam tutorial ini.


Berikut adalah aplikasi lainnya, di mana kita menghitung jumlah
karakter dalam sebuah kalimat dan memplot statistiknya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/EMT4Statistika-028.png](images/EMT4Statistika-028.png)

Kita juga dapat mengatur sumbu-sumbunya (*axes*) secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


![images/EMT4Statistika-029.png](images/EMT4Statistika-029.png)

Berikut adalah cara untuk memplot frekuensi angka-angka dalam sebuah
vektor.


Kita membuat sebuah vektor yang berisi bilangan acak bulat dari 1
hingga 6.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Kemudian ekstrak angka-angka unik yang ada di dalam `v`.


\>vu:=unique(v)


    [3,  5,  6,  8]

Dan plot frekuensinya ke dalam sebuah plot kolom (*columns plot*).


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/EMT4Statistika-030.png](images/EMT4Statistika-030.png)

Kita ingin mendemonstrasikan berbagai fungsi untuk distribusi empiris
(*empirical distribution*) dari nilai-nilai tersebut.


\>x=normal(1,20);


Fungsi `empdist(x,vs)` memerlukan larik nilai yang sudah diurutkan.
Jadi, kita harus mengurutkan `x` terlebih dahulu sebelum dapat
menggunakannya.


\>xs=sort(x);


Kemudian kita memplot distribusi empiris (*empirical distribution*)
dan beberapa batang densitas (*density bars*) ke dalam satu plot.
Alih-alih menggunakan plot batang (*bar plot*) untuk distribusinya,
kali ini kita menggunakan plot gigi gergaji (*sawtooth plot*).


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


![images/EMT4Statistika-031.png](images/EMT4Statistika-031.png)

Plot sebar (*scatter plot*) mudah dibuat di Euler menggunakan plot
titik (*point plot*) biasa. Grafik berikut menunjukkan bahwa X dan X+Y
jelas berkorelasi positif.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/EMT4Statistika-032.png](images/EMT4Statistika-032.png)

Sering kali, kita ingin membandingkan dua sampel dari distribusi yang
berbeda. Hal ini dapat dilakukan dengan plot kuantil-kuantil
(*quantile-quantile-plot*).


Sebagai pengujian, kita mencoba distribusi Student-t dan distribusi
eksponensial.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/EMT4Statistika-033.png](images/EMT4Statistika-033.png)

Plot tersebut dengan jelas menunjukkan bahwa nilai-nilai yang
terdistribusi normal cenderung lebih kecil pada bagian ujung-ujung
ekstremnya.


Jika kita memiliki dua distribusi dengan ukuran yang berbeda, kita
dapat memperluas distribusi yang lebih kecil atau menyusutkan
distribusi yang lebih besar. Fungsi berikut sangat cocok untuk
keduanya. Fungsi ini mengambil nilai-nilai median dengan persentase
antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari kita bandingkan dua distribusi yang sama.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/EMT4Statistika-034.png](images/EMT4Statistika-034.png)

# Regresi dan Korelasi

Regresi linear dapat dilakukan dengan menggunakan fungsi `polyfit()`
atau berbagai fungsi `fit` lainnya.


Sebagai permulaan, kita mencari garis regresi untuk data univariat
dengan `polyfit(x,y,1)`.


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

Kita ingin membandingkan pencocokan tanpa bobot (*non-weighted fit*)
dan pencocokan berbobot (*weighted fit*). Pertama, koefisien dari
pencocokan linear.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Sekarang koefisien dengan bobot yang menekankan nilai-nilai terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Kita menggabungkan semuanya ke dalam satu plot untuk titik-titik data
dan garis-garis regresinya, serta untuk bobot yang digunakan.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/EMT4Statistika-035.png](images/EMT4Statistika-035.png)

Untuk contoh lainnya, kita membaca data survei siswa, usia mereka,
usia orang tua mereka, serta jumlah saudara kandung dari sebuah file.


Tabel ini berisi huruf "m" dan "f" pada kolom kedua. Kita menggunakan
variabel `tok2` untuk mengatur terjemahan yang tepat, alih-alih
membiarkan fungsi `readtable()` mengumpulkan terjemahannya secara
otomatis.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


        Person       Sex       Age    Mother    Father  Siblings
             1         m        29        58        61         1
             2         f        26        53        54         2
             3         m        24        49        55         1
             4         f        25        56        63         3
             5         f        25        49        53         0
             6         f        23        55        55         2
             7         m        23        48        54         2
             8         m        27        56        58         1
             9         m        25        57        59         1
            10         m        24        50        54         1
            11         f        26        61        65         1
            12         m        24        50        52         1
            13         m        29        54        56         1
            14         m        28        48        51         2
            15         f        23        52        52         1
            16         m        24        45        57         1
            17         f        24        59        63         0
            18         f        23        52        55         1
            19         m        24        54        61         2
            20         f        23        54        55         1

Bagaimana usia-usia tersebut saling bergantung satu sama lain?
Gambaran awal dapat diperoleh dari plot sebar berpasangan (*pairwise
scatterplot*).


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


![images/EMT4Statistika-036.png](images/EMT4Statistika-036.png)

Jelas bahwa usia ayah dan ibu saling bergantung satu sama lain. Mari
kita tentukan dan plot garis regresinya.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    [17.3789,  0.740964]

Model ini jelas keliru. Garis regresinya akan menjadi $s = 17 +
0,74t$, di mana $t$ adalah usia ibu dan $s$ adalah usia ayah. Selisih
usia mungkin sedikit bergantung pada usia, tetapi tidak sebanyak itu.


Sebaliknya, kita menduga fungsi seperti $s = a + t$. Maka $a$ adalah
rata-rata dari $s - t$. Nilai ini merupakan rata-rata selisih usia
antara ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


    3.65

Mari kita plot hal ini ke dalam satu plot sebar (*scatter plot*).


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


![images/EMT4Statistika-037.png](images/EMT4Statistika-037.png)

Berikut adalah diagram kotak (*box plot*) dari kedua usia tersebut.
Hal ini hanya menunjukkan bahwa usia keduanya memang berbeda.


\>boxplot(cs,["mothers","fathers"]):


![images/EMT4Statistika-038.png](images/EMT4Statistika-038.png)

Menarik bahwa selisih mediannya tidak sebesar selisih rata-ratanya.


\>median(cs[2])-median(cs[1])


    1.5

Koefisien korelasi menunjukkan adanya korelasi positif.


\>correl(cs[1],cs[2])


    0.7588307236

Korelasi peringkat merupakan ukuran untuk kesamaan urutan pada kedua
vektor. Nilainya juga cukup positif.


\>rankcorrel(cs[1],cs[2])


    0.758925292358

# Membuat Fungsi Baru

Tentu saja, bahasa EMT dapat digunakan untuk memprogram fungsi-fungsi
baru. Misalnya, kita mendefinisikan fungsi kemencengan (*skewness*).


$$\text{sk}(x) = \dfrac{\sqrt{n} \sum_i (x_i-m)^3}{\left(\sum_i
(x_i-m)^2\right)^{3/2}}$$


di mana $m$ adalah rata-rata (*mean*) dari $x$.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Seperti yang Anda lihat, kita dapat dengan mudah menggunakan bahasa
matriks untuk mendapatkan implementasi yang sangat singkat dan
efisien. Mari kita coba fungsi ini.


\>data=normal(20); skew(normal(10))


    -0.198710316203

Berikut adalah fungsi lainnya, yang disebut koefisien kemencengan
Pearson (*Pearson skewness coefficient*).


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# Simulasi Monte Carlo

Euler dapat digunakan untuk mensimulasikan kejadian acak. Kita telah
melihat contoh-contoh sederhana di atas. Berikut adalah contoh
lainnya, yang mensimulasikan pelemparan 3 dadu sebanyak 1.000 kali,
dan menanyakan distribusi dari hasil penjumlahannya.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [5,  17,  35,  44,  75,  97,  114,  116,  143,  116,  104,  53,  40,
    22,  13,  6]

Kita dapat memplot ini sekarang.


\>columnsplot(fs,lab=3:18):


![images/EMT4Statistika-039.png](images/EMT4Statistika-039.png)

Untuk menentukan distribusi yang diharapkan memang tidak begitu mudah.
Kita menggunakan rekursi tingkat lanjut untuk hal ini.


Fungsi berikut menghitung banyaknya cara angka k dapat
direpresentasikan sebagai penjumlahan dari n bilangan dalam rentang 1
hingga m. Fungsi ini bekerja secara rekursif dengan cara yang jelas.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Berikut adalah hasil untuk tiga kali pelemparan dadu.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Kita menambahkan nilai-nilai yang diharapkan ke dalam plot.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/EMT4Statistika-040.png](images/EMT4Statistika-040.png)

Untuk simulasi lainnya, simpangan dari nilai rata-rata n variabel acak
berdistribusi normal 0-1 adalah 1/\sqrt{n}.


\>longformat; 1/sqrt(10)


    0.316227766017

Mari kita periksa hal ini dengan sebuah simulasi. Kita menghasilkan
10.000 kali 10 vektor acak.


\>M=normal(10000,10); dev(mean(M)')


    0.319493614817

\>plot2d(mean(M)',\>distribution):


![images/EMT4Statistika-041.png](images/EMT4Statistika-041.png)

Median dari 10 bilangan acak berdistribusi normal $0$-$1$ memiliki
simpangan yang lebih besar.


\>dev(median(M)')


    0.374460271535

Karena kita dapat dengan mudah menghasilkan jalan acak (*random
walk*), kita dapat mensimulasikan proses Wiener. Kita mengambil 1.000
langkah dari 1.000 proses. Kemudian kita memplot simpangan baku dan
rata-rata dari langkah ke-$n$ proses-proses ini bersama dengan
nilai-nilai yang diharapkan dalam warna merah.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/EMT4Statistika-042.png](images/EMT4Statistika-042.png)

# Pengujian

Pengujian merupakan alat yang penting dalam statistika. Di Euler,
banyak pengujian telah diimplementasikan. Semua pengujian ini
mengembalikan tingkat kesalahan (*error*) yang kita terima jika kita
menolak hipotesis nol.


Sebagai contoh, kita menguji pelemparan dadu untuk distribusi seragam
(*uniform distribution*). Pada 600 kali pelemparan, kita memperoleh
nilai-nilai berikut, yang kemudian kita masukkan ke dalam uji
*chi-square*.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Uji *chi-square* juga memiliki mode yang menggunakan simulasi Monte
Carlo untuk menguji statistik tersebut. Hasilnya seharusnya hampir
sama. Parameter `&gt;p` menginterpretasikan vektor `y` sebagai vektor
probabilitas.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.526

Kesalahan (*error*) ini terlalu besar. Jadi, kita tidak dapat menolak
distribusi seragam. Hal ini tidak membuktikan bahwa dadu kita adil
(*fair*), tetapi kita tidak dapat menolak hipotesis kita.


Selanjutnya, kita menghasilkan 1.000 lemparan dadu menggunakan
generator bilangan acak, dan melakukan pengujian yang sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.528028118442

Mari kita uji nilai rata-rata 100 dengan uji-*t* (*t-test*).


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0218365848476

Fungsi `ttest()` membutuhkan nilai rata-rata, simpangan baku, jumlah
data, dan nilai rata-rata yang akan diuji.


Sekarang mari kita periksa dua pengukuran untuk rata-rata yang sama.
Kita menolak hipotesis bahwa keduanya memiliki rata-rata yang sama,
jika hasilnya kurang dari 0,05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.38722000942

Jika kita menambahkan bias pada salah satu distribusi, kita akan
mendapatkan lebih banyak penolakan. Ulangi simulasi ini beberapa kali
untuk melihat efeknya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    5.60009101758e-07

Pada contoh berikutnya, kita menghasilkan 20 lemparan dadu acak
sebanyak 100 kali dan menghitung jumlah angka satu di dalamnya.
Rata-rata harus terdapat $20/6 = 3,3$ angka satu.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.28

Sekarang kita membandingkan jumlah angka satu dengan distribusi
binomial. Pertama, kita memplot distribusi dari angka satu tersebut.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/EMT4Statistika-043.png](images/EMT4Statistika-043.png)

\>t=count(R,21);


Kemudian kita menghitung nilai-nilai yang diharapkan.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Kita harus mengumpulkan beberapa angka untuk mendapatkan kategori yang
cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji *chi-square* menolak hipotesis bahwa distribusi kita adalah
distribusi binomial, jika hasilnya kurang dari 0,05.


\>chitest(t1,b1)


    0.53921579764

Contoh berikut berisi hasil dari dua kelompok orang (katakanlah pria
dan wanita) yang memilih salah satu dari enam partai.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kita ingin menguji independensi pilihan suara terhadap jenis kelamin.
Uji tabel *chi-square* ($\chi^2$) melakukan hal ini. Hasilnya terlalu
besar untuk menolak independensi. Jadi, kita tidak dapat mengatakan
apakah pilihan suara bergantung pada jenis kelamin berdasarkan data
ini.


\>tabletest(A)


    0.990701632326

Berikut adalah tabel yang diharapkan, jika kita mengasumsikan
frekuensi pemilihan yang teramati.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Kita dapat menghitung koefisien kontingensi terkoreksi. Karena
nilainya sangat mendekati 0, kita menyimpulkan bahwa pilihan suara
tidak bergantung pada jenis kelamin.


\>contingency(A)


    0.0427225484717

# Beberapa Pengujian Lainnya

Selanjutnya, kita menggunakan analisis varians (uji-F) untuk menguji
tiga sampel data yang berdistribusi normal untuk nilai rata-rata yang
sama. Metode ini disebut ANOVA (*analysis of variance*). Di Euler,
fungsi `varanalysis()` digunakan.


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Ini berarti kita menolak hipotesis nilai rata-rata yang sama. Kita
melakukannya dengan probabilitas kesalahan sebesar 1,3%.


Terdapat juga uji median (*median test*), yang menolak sampel data
dengan distribusi rata-rata yang berbeda dengan menguji median dari
sampel gabungan.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Pengujian kesamaan lainnya adalah uji peringkat (*rank test*). Uji ini
jauh lebih tajam (*sharper*) dibandingkan uji median.


\>ranktest(a,b)


    0.00199969612469

Pada contoh berikut, kedua distribusi memiliki nilai rata-rata yang
sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.129608141484

Mari kita coba mensimulasikan dua perlakuan (*treatment*) $a$ dan $b$
yang diterapkan pada orang-orang yang berbeda.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji tanda (*signum test*) menentukan apakah a lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Ini merupakan kesalahan yang terlalu besar. Kita tidak dapat menolak
hipotesis bahwa a sama baiknya dengan b.


Uji Wilcoxon lebih tajam (*sharper*) dibandingkan uji ini, tetapi
bergantung pada nilai kuantitatif dari selisih tersebut.


\>wilcoxon(a,b)


    0.0296680599405

Mari kita coba dua pengujian lagi menggunakan deret (*series*) yang
dibangkitkan.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0068706451766

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

# Bilangan Acak

Berikut adalah pengujian untuk pembangkit bilangan acak (*random
number generator*). Euler menggunakan pembangkit yang sangat baik,
sehingga kita tidak perlu mengkhawatirkan adanya masalah.


Pertama, kita membangkitkan sepuluh juta bilangan acak dalam interval
[0,1].


\>n:=10000000; r:=random(1,n);


Selanjutnya, kita menghitung jarak antara dua bilangan yang kurang
dari 0,05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Akhirnya, kita memplot jumlah kemunculan setiap jarak, dan
membandingkannya dengan nilai yang diharapkan.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/EMT4Statistika-044.png](images/EMT4Statistika-044.png)

Hapus data tersebut.


\>remvalue n;


# Pengantar untuk Pengguna Proyek R

Jelas bahwa EMT tidak bersaing dengan R sebagai paket statistik.
Namun, tersedia juga banyak prosedur dan fungsi statistik di EMT.
Jadi, EMT dapat memenuhi kebutuhan dasar tersebut. Bagaimanapun juga,
EMT dilengkapi dengan paket numerik dan sistem aljabar komputer.


*Notebook* ini ditujukan bagi Anda yang sudah terbiasa dengan R,
tetapi perlu mengetahui perbedaan sintaksis antara EMT dan R. Kami
mencoba memberikan gambaran umum tentang hal-hal yang jelas maupun
yang kurang jelas yang perlu Anda ketahui.


Selain itu, kita juga akan melihat cara untuk bertukar data di antara
kedua sistem tersebut.


Perlu dicatat bahwa ini masih dalam tahap pengembangan (*work in
progress*).


# Sintaksis Dasar

Hal pertama yang dipelajari di R adalah membuat vektor. Di EMT,
perbedaan utamanya adalah operator `:` dapat menerima ukuran langkah
(*step size*). Selain itu, operator ini memiliki prioritas pengikatan
(*binding power*) yang rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi `c()` tidak tersedia. Anda dapat menggunakan vektor untuk
menggabungkan (*concatenate*) elemen-elemen.


Contoh berikut, seperti halnya banyak contoh lainnya, berasal dari
dokumen *"Introduction to R"* yang disertakan bersama proyek R. Jika
Anda membaca PDF tersebut, Anda akan melihat bahwa saya mengikuti alur
pembahasannya dalam tutorial ini.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator titik dua (*colon operator*) dengan ukuran langkah (*step
size*) pada EMT digantikan oleh fungsi `seq()` di R. Kita dapat
menuliskan fungsi ini di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi `rep()` dari R tidak tersedia di EMT. Untuk input berupa
vektor, fungsi tersebut dapat dituliskan sebagai berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Perlu dicatat bahwa `=` atau `:=` digunakan untuk penugasan
(*assignment*). Operator `-&gt;` digunakan untuk satuan (*units*) di EMT.


\>125km -\> " miles"


    77.6713990297 miles

Operator `&lt;-` untuk penugasan (*assignment*) memang membingungkan, dan
bukanlah ide yang baik di R. Ekspresi berikut akan membandingkan `a`
dan `-4` di EMT.


\>a=2; a<-4


    0

Di R, ekspresi `"a&lt;-4&lt;3"` dapat berfungsi, tetapi `"a&lt;-4&lt;-3"` tidak.
Saya juga pernah mengalami ambiguitas serupa di EMT, namun berusaha
menghilangkannya secara bertahap.


EMT dan R sama-sama memiliki vektor bertipe boolean. Namun di EMT,
angka 0 dan 1 digunakan untuk merepresentasikan *false* dan *true*. Di
R, nilai *true* dan *false* tetap dapat digunakan dalam aritmetika
biasa persis seperti di EMT.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT menampilkan pesan kesalahan (*error*) atau menghasilkan nilai NAN
tergantung pada pengaturan *flag* `"errors"`.


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

*String* pada R dan EMT pada dasarnya sama. Keduanya menggunakan
*locale* saat ini, bukan Unicode.


Di R tersedia berbagai paket untuk Unicode. Di EMT, sebuah *string*
dapat berupa *string* Unicode. *String* Unicode dapat diterjemahkan ke
pengkodean lokal dan sebaliknya. Selain itu, `u"..."` dapat memuat
entitas HTML.


\>u"&#169; Ren&eacut; Grothmann"


    Â© RenÃ© Grothmann

Ekspresi berikut mungkin tampil atau tidak tampil dengan benar di
sistem Anda sebagai huruf A dengan titik dan garis di atasnya. Hal ini
bergantung pada *font* yang Anda gunakan.


\>chartoutf([480])


    Ç 

Penggabungan *string* (*string concatenation*) dilakukan dengan
operator `+` atau `|`. Operasi ini dapat menyertakan angka, yang akan
dicetak sesuai format yang sedang aktif.


\>"pi = "+pi


    pi = 3.14159265359

# Pengindeksan (*Indexing*)

Sebagian besar waktu, hal ini akan bekerja seperti di R.


Namun, EMT akan menafsirkan indeks negatif dari bagian belakang
vektor, sedangkan R menafsirkan `x[n]` sebagai `x` tanpa elemen ke-n.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku khas R tersebut dapat dicapai di EMT dengan fungsi `drop()`.


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Vektor logika tidak diperlakukan secara berbeda sebagai indeks di EMT,
berbeda dengan di R. Anda perlu mengekstrak elemen-elemen yang bukan
nol terlebih dahulu di EMT.


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Sama seperti di R, vektor indeks dapat memuat elemen yang berulang
(*repetitions*).


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Namun, nama untuk indeks tidak dimungkinkan di EMT. Untuk sebuah paket
statistik, hal ini sering kali diperlukan guna mempermudah akses ke
elemen-elemen vektor.


Untuk meniru perilaku ini, kita dapat mendefinisikan sebuah fungsi
seperti berikut.


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; sel(x,["first","third"],s)


    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    [10.4,  3.1]

# Tipe Data (*Data Types*)

EMT memiliki tipe data yang lebih tetap (*fixed*) dibandingkan R. Di
R, vektor dapat tumbuh secara dinamis (*growing vectors*). Anda dapat
menyiapkan vektor numerik kosong `v` dan langsung menetapkan nilai
pada elemen `v[17]`. Hal ini tidak dimungkinkan di EMT.


Cara berikut tergolong kurang efisien.


\>v=[]; for i=1 to 10000; v=v|i; end;


EMT kini akan menyusun vektor dengan `v` dan `i` yang ditambahkan di
*stack* lalu menyalin vektor tersebut kembali ke variabel global `v`.


Cara yang lebih efisien adalah dengan mendefinisikan ukuran vektor
terlebih dahulu (*pre-define*).


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe data di EMT, Anda dapat menggunakan fungsi seperti
`complex()`. 


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke *string* hanya dimungkinkan untuk tipe data elementer
saja. Format yang sedang aktif digunakan untuk penggabungan *string*
(*string concatenation*) sederhana. Namun, tersedia fungsi-fungsi
seperti `print()` atau `frac()`.


Untuk vektor, Anda dapat dengan mudah menulis fungsi Anda sendiri.


\>function tostr (v) ...


    s="[";
    loop 1 to length(v);
       s=s+print(v[#],2,0);
       if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

Untuk komunikasi dengan Maxima, tersedia fungsi `convertmxm()`, yang
juga dapat digunakan untuk memformat sebuah vektor sebagai keluaran
(*output*).


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Untuk LaTeX, perintah `tex` dapat digunakan untuk memperoleh kode
perintah LaTeX.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Faktor dan Tabel (*Factors and Tables*)

Dalam *Introduction to R*, terdapat contoh yang menggunakan apa yang
disebut faktor (*factors*).


Berikut adalah daftar wilayah (*territories*) dari 30 negara bagian
(*states*).


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Misalkan kita memiliki data pendapatan (*incomes*) yang bersesuaian di
setiap negara bagian tersebut.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Sekarang, kita ingin menghitung rata-rata pendapatan di tiap wilayah.
Sebagai program statistik, R memiliki fungsi `factor()` dan `tappy()`
(umumnya merujuk pada `tapply()`) untuk keperluan ini.


EMT dapat melakukannya dengan mencari indeks wilayah di dalam daftar
wilayah yang unik (*unique*).


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Pada tahap tersebut, kita dapat menulis fungsi *loop* kita sendiri
untuk melakukan pemrosesan hanya bagi satu faktor saja.


Atau, kita dapat meniru fungsi `tapply()` dengan cara seperti berikut.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Cara tersebut memang agak kurang efisien karena menghitung wilayah
unik untuk setiap `i`, tetapi tetap berfungsi.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Perlu dicatat bahwa pendekatan tersebut berlaku untuk setiap vektor
wilayah yang diberikan.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Kini, paket statistik di EMT mendefinisikan tabel (*tables*) sama
seperti di R. Fungsi `readtable()` dan `writetable()` dapat digunakan
untuk *input* dan *output*.


Dengan demikian, kita dapat mencetak rata-rata pendapatan negara
bagian di tiap wilayah dengan tampilan yang mudah dibaca (*friendly*).


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Kita juga dapat mencoba meniru perilaku R secara lengkap.


Faktor-faktor tersebut sebaiknya disimpan secara jelas di dalam sebuah
koleksi (*collection*) beserta tipe dan kategorinya (*states* dan
*territories* pada contoh kita). Untuk EMT, kita menambahkan indeks
yang telah dihitung terlebih dahulu (*pre-computed indices*).


\>function makef (t) ...


    ## Factor data
    ## Returns a collection with data t, unique data, indices.
    ## See: tapply
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Kini elemen ketiga dari koleksi tersebut akan berisi indeks-indeksnya.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Kini kita dapat meniru `tapply()` dengan cara berikut. Fungsi tersebut
akan mengembalikan tabel sebagai koleksi dari data tabel dan judul
kolom (*column headings*).


\>function tapply (t:vector,tf,f$:call) ...


    ## Makes a table of data and factors
    ## tf : output of makef()
    ## See: makef
    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
       ind=nonzeros(f==i);
       if length(ind)==0 then x[i]=NAN;
       else x[i]=f$(t[ind]);
       endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
Di sini kita belum menambahkan banyak pemeriksaan tipe data (*type
checking*). Tindakan pencegahan yang ada hanya menangani kategori
(faktor) yang tidak memiliki data. Namun, panjang `t` dan kebenaran
struktur koleksi `tf` sebaiknya tetap diperiksa.


Tabel ini dapat dicetak sebagai tabel menggunakan `writetable()`.


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Array

EMT hanya memiliki dua dimensi untuk *array*. Tipe datanya disebut
matriks (*matrix*). Namun, menulis fungsi untuk dimensi yang lebih
tinggi atau pustaka C untuk keperluan tersebut tergolong mudah.


R memiliki lebih dari dua dimensi. Di R, *array* merupakan vektor
dengan atribut dimensi.


Di EMT, vektor adalah matriks dengan satu baris. Vektor tersebut dapat
diubah menjadi matriks menggunakan `redim()`.


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Ekstraksi baris dan kolom, atau sub-matriks (*sub-matrices*), sangat
mirip dengan di R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Namun, di R kita dapat menetapkan sebuah daftar indeks tertentu pada
vektor menjadi satu nilai sekaligus. Di EMT, hal serupa hanya dapat
dilakukan menggunakan *loop*.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Kita menunjukkan hal ini untuk memperlihatkan bahwa matriks dilewatkan
secara referensi (*passed by reference*) di EMT. Jika Anda tidak ingin
mengubah matriks asli `M`, Anda perlu menyalinnya di dalam fungsi.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

*Outer product* di EMT hanya dapat dilakukan antarvektor. Operasi ini
berlangsung otomatis karena bahasa matriksnya. Satu vektor perlu
berbentuk vektor kolom dan yang lainnya berbentuk vektor baris.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Dalam PDF pengantar untuk R terdapat sebuah contoh yang menghitung
distribusi dari `ab - cd` untuk `a`, `b`, `c`, dan `d` yang dipilih
secara acak dari `0` sampai `n`. Solusi di R adalah membentuk matriks
berdimensi 4 dan menjalankan `table()` di atasnya.


Tentu saja, hal ini dapat dicapai dengan *loop*. Namun, *loop* tidak
efisien di EMT maupun di R. Di EMT, kita bisa menulis *loop* tersebut
dalam C dan itu akan menjadi solusi tercepat.


Akan tetapi, kita ingin meniru perilaku R. Untuk itu, kita perlu
meratakan (*flatten*) hasil perkalian `ab` dan membuat matriks dari
`ab - cd`.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/EMT4Statistika-045.png](images/EMT4Statistika-045.png)

Selain multiplisitas eksak, EMT dapat menghitung frekuensi di dalam
vektor.


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara paling mudah untuk memplot hal ini sebagai sebuah distribusi
adalah sebagai berikut.


\>plot2d(q,distribution=11):


![images/EMT4Statistika-046.png](images/EMT4Statistika-046.png)

Namun, kita juga dapat menghitung jumlah (*count*) pada interval yang
dipilih terlebih dahulu. Tentu saja, cara berikut menggunakan
`getfrequencies()` secara internal.


Karena fungsi `histo()` mengembalikan frekuensi, kita perlu
menskalakannya agar luas integral di bawah grafik batang (*bar graph*)
sama dengan 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/EMT4Statistika-047.png](images/EMT4Statistika-047.png)

# List

EMT memiliki dua jenis *list*. Salah satunya adalah *list* global yang
dapat diubah (*mutable*), dan yang lainnya adalah tipe *list* yang
tidak dapat diubah (*immutable*). Di sini kita tidak membahas *list*
global.


Tipe *list* yang tidak dapat diubah di EMT disebut koleksi
(*collection*). Strukturnya menyerupai *struct* di C, tetapi
elemen-elemennya hanya diberi nomor dan tidak dinamai.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Saat ini elemen-elemen tersebut belum memiliki nama, meskipun nama
dapat diatur untuk keperluan khusus. Elemen-elemen tersebut diakses
menggunakan angka.


\>(L[4])[2]


    1992

# Input dan Output Berkas (Membaca dan Menulis Data)

Anda sering kali ingin mengimpor matriks data dari sumber lain ke EMT.
Tutorial ini menjelaskan berbagai cara untuk melakukannya. Fungsi yang
sederhana antara lain `writematrix()` dan `readmatrix()`.


Mari kita tunjukkan cara membaca dan menulis vektor bilangan riil ke
sebuah berkas.


\>a=random(1,100); mean(a), dev(a),


    0.49815
    0.28037

Untuk menulis data ke sebuah berkas, kita menggunakan fungsi
`writematrix()`.


Karena pengantar ini kemungkinan besar berada di direktori tempat
pengguna tidak memiliki akses tulis, kita menulis data tersebut ke
direktori *home* pengguna. Untuk *notebook* milik sendiri, hal ini
tidak diperlukan karena berkas data akan ditulis ke direktori yang
sama.


\>filename="test.dat";


Sekarang kita menulis vektor kolom `a'` ke berkas tersebut. Hal ini
menghasilkan satu angka pada setiap baris berkas.


\>writematrix(a',filename);


Untuk membaca data tersebut, kita menggunakan `readmatrix()`.


\>a=readmatrix(filename)';


Dan hapus berkas tersebut.


\>fileremove(filename);

\>mean(a), dev(a),


    0.49815
    0.28037

Fungsi `writematrix()` atau `writetable()` dapat dikonfigurasi untuk
bahasa lain.


Misalnya, jika Anda menggunakan sistem bahasa Indonesia (tanda desimal
berupa koma), Excel Anda membutuhkan nilai dengan koma desimal yang
dipisahkan oleh titik koma (`;`) dalam berkas CSV (bawaannya adalah
nilai yang dipisahkan koma / *comma-separated values*). Berkas
`"test.csv"` berikut akan muncul di folder Anda saat ini.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


Sekarang Anda dapat langsung membuka berkas ini menggunakan Excel
berbahasa Indonesia.


\>fileremove(filename);


Terkadang kita memiliki *string* dengan *token* seperti berikut ini.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Untuk melakukan tokenisasi pada hal ini, kita mendefinisikan sebuah
vektor *token*.


\>tok:=["f","m"]


    f
    m

Kemudian kita dapat menghitung berapa kali setiap *token* muncul di
dalam *string* tersebut, lalu memasukkan hasilnya ke dalam sebuah
tabel.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Tuliskan tabel tersebut dengan *header* *token*.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Untuk keperluan statistik, EMT dapat membaca dan menulis tabel.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


Berkas tersebut terlihat seperti ini.


\>printfile(file)


    A,B,C
    0.7003664386138074,0.1875530821001213,0.3262339279660414
    0.5926249243193858,0.1522927283984059,0.368140583062521
    0.8065535209872989,0.7265910840408142,0.7332619844597152
    

Fungsi readtable() dalam bentuknya yang paling sederhana dapat membaca
berkas ini dan mengembalikan sebuah collection berisi nilai serta
baris heading.


\>L=readtable(file,\>list);


Collection ini dapat dicetak menggunakan writetable() langsung ke
notebook atau ke sebuah berkas.


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

Matriks nilai adalah elemen pertama dari L. Perlu dicatat bahwa mean()
pada EMT menghitung nilai rata-rata dari baris-baris sebuah matriks.


\>mean(L[1])


      0.40472 
      0.37102 
      0.75547 

# Berkas CSV

Pertama, mari kita tulis sebuah matriks ke dalam sebuah berkas. Untuk
keluarannya, kita membuat sebuah berkas di direktori kerja saat ini.


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Berikut adalah isi dari berkas tersebut.


\>printfile(file)


    0.8221197733097619,0.821531098722547,0.7771240608094004
    0.8482947121863489,0.3237767724883862,0.6501422353377985
    0.1482301827518109,0.3297459716109594,0.6261901074210923
    

Berkas CSV ini dapat dibuka di Excel pada sistem berbahasa Inggris
hanya dengan klik ganda. Jika Anda mendapatkan berkas seperti ini pada
sistem berbahasa Jerman, Anda perlu mengimpor data tersebut ke Excel
dengan memperhatikan tanda titik desimal (*decimal dot*).


Namun, titik desimal juga merupakan format bawaan untuk EMT. Anda
dapat membaca matriks dari sebuah berkas menggunakan `readmatrix()`.


\>readmatrix(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Anda dapat menulis beberapa matriks ke dalam satu berkas. Perintah
`open()` dapat membuka sebuah berkas untuk ditulis menggunakan
parameter `"w"`. Bawaannya adalah `"r"` untuk membaca.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


Matriks-matriks tersebut dipisahkan oleh sebuah baris kosong. Untuk
membaca matriks-matriks tersebut, buka berkas dan panggil
`readmatrix()` beberapa kali.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

Di Excel atau program lembar sebar serupa, Anda dapat mengekspor
matriks sebagai CSV (*comma separated values*). Di Excel 2007, gunakan
*save as* dan *other formats*, lalu pilih CSV. Pastikan tabel saat ini
hanya berisi data yang ingin Anda ekspor.


Berikut adalah contohnya.


\>printfile("excel-data.csv")


    Could not open the file
    excel-data.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

Seperti yang Anda lihat, sistem Jerman saya menggunakan titik koma
(`;`) sebagai pemisah dan koma desimal (*decimal comma*). Anda dapat
mengubah hal ini di pengaturan sistem atau di Excel, tetapi sebenarnya
hal tersebut tidak diperlukan untuk membaca matriks ke dalam EMT.


Cara termudah untuk membacanya ke dalam Euler adalah menggunakan
`readmatrix()`. Semua koma akan diganti menjadi titik dengan parameter
`&gt;comma`. Untuk CSV berbahasa Inggris, cukup hilangkan parameter ini.


\>M=readmatrix("excel-data.csv",\>comma)


            0      1000      1000 
            1    1051.3    1072.5 
            2    1105.2    1150.3 
            3    1161.8    1233.7 
            4    1221.4    1323.1 
            5      1284    1419.1 
            6    1349.9      1522 
            7    1419.1    1632.3 
            8    1491.8    1750.7 
            9    1568.3    1877.6 
           10    1648.7    2013.8 

Mari kita plot data ini.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/EMT4Statistika-048.png](images/EMT4Statistika-048.png)

Ada cara yang lebih mendasar untuk membaca data dari sebuah berkas.
Anda dapat membuka berkas tersebut dan membaca angkanya baris demi
baris. Fungsi `getvectorline()` akan membaca angka-angka dari satu
baris data. Secara bawaan, fungsi ini mengharapkan tanda titik desimal
(*decimal dot*). Namun, fungsi ini juga dapat menggunakan koma desimal
(*decimal comma*), jika Anda memanggil `setdecimaldot(",")` sebelum
menggunakan fungsi ini.


Fungsi berikut adalah contoh untuk hal ini. Prosesnya akan berhenti di
akhir berkas atau pada baris kosong.


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    return M;
    close(file);
    endfunction
</pre>
\>myload(file)


      0.82212         0   0.82153         0   0.77712 
      0.84829         0   0.32378         0   0.65014 
      0.14823         0   0.32975         0   0.62619 

Anda juga dapat membaca seluruh angka di dalam berkas tersebut
menggunakan `getvector()`.


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.82212         0   0.82153 
            0   0.77712   0.84829 
            0   0.32378         0 

Dengan cara ini, sangat mudah untuk menyimpan sebuah vektor nilai satu
nilai di setiap baris dan membaca kembali vektor tersebut.


\>v=random(1000); mean(v)


    0.50303

\>writematrix(v',file); mean(readmatrix(file)')


    0.50303

# Menggunakan Tabel

Tabel dapat digunakan untuk membaca atau menulis data numerik. Sebagai
contoh, kita menulis sebuah tabel dengan header baris dan kolom ke
dalam sebuah berkas.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.09,      0.39,      0.86
          0.39,      0.86,      0.71
           0.2,      0.02,      0.83

Ini dapat diimpor ke Excel.


Untuk membaca berkas tersebut di EMT, kita menggunakan `readtable()`.


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.09      0.39      0.86
          0.39      0.86      0.71
           0.2      0.02      0.83

# Menganalisis Satu Baris

Anda bahkan dapat mengevaluasi setiap baris secara manual. Misalkan,
kita memiliki baris dengan format berikut.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

Pertama, kita dapat melakukan tokenisasi (*tokenize*) pada baris
tersebut.


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Kemudian kita dapat mengevaluasi setiap elemen pada baris tersebut
menggunakan evaluasi yang sesuai.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Menggunakan ekspresi reguler (*regular expressions*), kita dapat
mengekstrak hampir segala informasi dari satu baris data.


Misalkan kita memiliki baris berikut pada sebuah dokumen HTML.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

Untuk mengekstraknya, kita menggunakan ekspresi reguler yang mencari:


 - tanda kurung siku tutup (`&gt;`),  
 - string apa pun yang tidak mengandung tanda kurung siku dengan  

*sub-match* `(...)`,


 - tanda kurung siku buka dan tutup menggunakan solusi terpendek,


 - sekali lagi string apa pun yang tidak mengandung tanda kurung siku,


 - dan tanda kurung siku buka (`&lt;`).


Ekspresi reguler memang agak sulit dipelajari, tetapi sangat ampuh.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


Hasilnya berupa posisi kecocokan (*match*), string yang cocok, serta
sebuah vektor string untuk *sub-match*.


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Berikut adalah sebuah fungsi yang membaca semua item numerik di antara
`&lt;td&gt;` dan `&lt;/td&gt;`.


\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

# Membaca dari Web

Sebuah situs web atau berkas dengan URL dapat dibuka di EMT dan dibaca
baris demi baris.


Pada contoh ini, kita membaca versi saat ini dari situs EMT. Kita
menggunakan ekspresi reguler untuk memindai `"Version ..."` pada
sebuah *heading*.


\>function readversion () ...


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

# Input and Output of Variables

You can write a variable in the form of an Euler definition to a file or to the command line.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Untuk pengujian, kita membuat sebuah berkas Euler di direktori kerja
EMT.


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];

Sekarang kita dapat memuat berkas tersebut. Berkas ini akan
mendefinisikan matriks M.


\>load(file); show M,


    M = 
      0.59918   0.79603 
      0.51672   0.29967 

Ngomong-ngomong, jika writevar() digunakan pada sebuah variabel,
fungsi ini akan mencetak definisi variabel tersebut beserta nama
variabelnya.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];
    inch$ = 0.0254;

Kita juga dapat membuka berkas baru atau menambahkan data ke berkas
yang sudah ada. Pada contoh ini, kita menambahkan data ke berkas yang
telah dibuat sebelumnya.


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.30287   0.15372 
       0.7504   0.75401 
    M2 = 
      0.27213 
     0.053211 
      0.70249 

Untuk menghapus berkas apa pun, gunakan `fileremove()`.


\>fileremove(file);


Sebuah vektor baris di dalam berkas tidak memerlukan tanda koma jika
setiap angkanya berada pada baris baru. Mari kita buat berkas seperti
itu dengan menulis setiap baris satu per satu menggunakan `writeln()`.


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.344851384551
    0.0807510017715
    0.876519562911
    0.754157709472
    0.688392638934
    ];

\>load(file); M


    [0.34485,  0.080751,  0.87652,  0.75416,  0.68839]

# 3 Latihan Soal

## 1. Statistik Deskriptif



Diberikan data nilai ujian 10 siswa: 72, 85, 90, 68, 78, 85, 92, 74,
80, 85. Hitung rata-rata (mean), median, standar deviasi sampel, serta
kuartil ke-1 dan ke-3


\>x = [72, 85, 90, 68, 78, 85, 92, 74, 80, 85];

\>ratarata = mean(x)


    80.9

\>nilaitengah = median(x)


    82.5

\>simpanganbaku = dev(x)


    7.8804

\>kuartil = quartiles(x)


    [68,  74,  82.5,  85,  92]

## 2. Regresi Linear Sederhana dan Koefisien Korelasi



Data jam belajar (x) dan skor latihan (y) dari 6 peserta adalah:


$$x = [2, 4, 5, 7, 8, 10]$$$$y = [55, 62, 68, 75, 79, 88]$$

Tentukan koefisien korelasi Pearson, persamaan garis regresi linear


$$y = a + bx,$$

dan prediksi nilai y saat x = 6.


\>x = [2, 4, 5, 7, 8, 10];

\>y = [55, 62, 68, 75, 79, 88];

\>n = cols(x);

\>covxy = sum((x - mean(x)) .\* (y - mean(y))) / (n - 1);

\>r = covxy / (dev(x) \* dev(y))


    0.99843

\>b = covxy / (dev(x)^2)


    4.119

\>a = mean(y) - b \* mean(x)


    46.452

\>prediksi6 = a + b \* 6


    71.167

## 3. Peluang Distribusi Normal



Tinggi badan mahasiswa berdistribusi normal dengan rata-rata 168cm dan
standar deviasi 6cm. Hitung peluang seorang mahasiswa memiliki tinggi
kurang dari atau sama dengan 174cm, serta tinggi di antara 162cm dan
174cm.


\>mu = 168; sigma = 6;

\>pkurang174 = normaldis((174 - mu) / sigma)


    0.84134

\>pantara = normaldis((174 - mu) / sigma) - normaldis((162 - mu) / sigma)


    0.68269

