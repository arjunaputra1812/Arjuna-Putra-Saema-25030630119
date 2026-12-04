# Visualisasi dan Perhitungan Geometri dengan EMT
Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan perhitungan geometri, baik
secara numerik maupun analitik (seperti biasanya tentunya, menggunakan Maxima).
Fungsi-fungsi untuk visualisasi dan perhitungan geometeri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum menggunakan
fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
  setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang  

koordinat


  setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas
sumbu-x dan y adalah -r sd r


  plotPoint (P, "P"): menggambar titik P dan diberi label "P"


  plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label
"AB" sejauh d


  plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d


  plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"


  plotLabel (label, P, V, d): menuliskan label pada posisi P


Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
  turnLeft(v):   memutar vektor v ke kiri  
  turnRight(v):  memutar vektor v ke kanan  
  normalize(v): normal vektor v  
  crossProduct(v, w): hasil kali silang vektorv dan w.  
  lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh.  

ax+by=c.


  lineWithDirection(A,v): garis melalui A searah vektor v


  getLineDirection(g): vektor arah (gradien) garis g


  getNormal(g): vektor normal (tegak lurus) garis g


  getPointOnLine(g):  titik pada garis g


  perpendicular(A, g):  garis melalui A tegak lurus garis g


  parallel (A, g):  garis melalui A sejajar garis g


  lineIntersection(g, h):  titik potong garis g dan h


  projectToLine(A, g):   proyeksi titik A pada garis g


  distance(A, B):  jarak titik A dan B


  distanceSquared(A, B):  kuadrat jarak A dan B


  quadrance(A, B): kuadrat jarak A dan B


  areaTriangle(A, B, C):  luas segitiga ABC


  computeAngle(A, B, C):   besar sudut &lt;ABC


  angleBisector(A, B, C): garis bagi sudut &lt;ABC


  circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r


  getCircleCenter(c):  pusat lingkaran c


  getCircleRadius(c):  jari-jari lingkaran c


  circleThrough(A,B,C):  lingkaran melalui A, B, C


  middlePerpendicular(A, B): titik tengah AB


  lineCircleIntersections(g, c): titik potong garis g dan lingkran c


  circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan
c2


  planeThrough(A, B, C):  bidang melalui titik A, B, C


Fungsi-fungsi Khusus Untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
  getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan  

y dengan titik A pada


  sisi positif (kanan/atas) garis


  quad(A,B): kuadrat jarak AB


  spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni
sin(alpha)^2 dengan


  alpha sudut yang menghadap sisi a.


  crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga
dengan panjang sisi a, b, c.


  triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang memebntuk
suatu segitiga


  doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan
sa=sin(phi)^2 spread a.


## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah
menentukan rentang sumbu-sumbu koordinat. Semua objek geometri akan
digambar pada satu bidang koordinat, sampai didefinisikan bidang
koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Sekarang tentukan tiga titik dan plot (gambarkan) titik-titik
tersebut.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Kemudian tiga segmen.


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi-fungsi geometri tersebut mencakup fungsi untuk membuat garis
dan lingkaran. Format untuk garis adalah [a,b,c], yang
merepresentasikan garis dengan persamaan ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis tegak lurus melalui A terhadap BC.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Dan titik potongnya dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Plot itu


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/EMT4Geometry-001.png](images/EMT4Geometry-001.png)

Hitung luas ABC:


$$L_{\triangle ABC}= \frac{1}{2}AD.BC.$$\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi


    1.5

Cara lain menghitung luas segitigas ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

The angle at C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang, buatlah lingkaran luar segitiga tersebut.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/EMT4Geometry-003.png](images/EMT4Geometry-003.png)

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat lingkaran dalam adalah
titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

Tambahkan semuanya ke dalam plot (grafik).


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


![images/EMT4Geometry-004.png](images/EMT4Geometry-004.png)

## Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik
pusat lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


Koordinat Titik Sudut Segitiga ABC


\>A = [0, 0];

\>B = [6, 0];

\>C = [2, 4];


Panjang sisi-sisi segitiga


\>asisi = norm(B - C);

\>bsisi = norm(A - C);

\>csisi = norm(A - B); 


Semikeliling dan Luas Segitiga ABC


\>semi = (asisi + bsisi + csisi) / 2;

\>LABC = sqrt(semi \* (semi - asisi) \* (semi - bsisi) \* (semi - csisi));


## NOMOR 1: Menentukan 3 Titik Singgung Lingkaran Dalam (D, E, F)

\>D = A + (semi - asisi)/csisi \* (B - A);

\>D


    [2.40764,  0]

\>E = B + (semi - bsisi)/asisi \* (C - B);

\>E


    [3.45982,  2.54018]

\>F = C + (semi - csisi)/bsisi \* (A - C);

\>F


    [1.07673,  2.15346]

\>      


## NOMOR 2: Gambar Segitiga DEF & Menentukan Jenis Segitiga

Plot Segitiga Utama ABC


\>XABC = [A[1], B[1], C[1], A[1]];

\>YABC = [A[2], B[2], C[2], A[2]];


Plot Segitiga Utama ABC (Hitam)


\>clg; plot2d(XABC, YABC, a=-1, b=7, c=-1, d=5, color=1, thickness=2); insimg;


![images/EMT4Geometry-005.png](images/EMT4Geometry-005.png)

Vektor koordinat segitiga DEF


\>XDEF = [D[1], E[1], F[1], D[1]];

\>YDEF = [D[2], E[2], F[2], D[2]];


Plot Segitiga Kontak DEF (Merah)


\> plot2d(XDEF, YDEF, color=2, style="--", thickness=2, add=true);


Plot Titik-Titik Singgung


\>plot2d(D[1], D[2], points=true, color=2, add=true);

\>plot2d(E[1], E[2], points=true, color=2, add=true);

\>plot2d(F[1], F[2], points=true, color=2, add=true);


Label Titik


\>label("A", A[1]-0.3, A[2]-0.2);

\>label("B", B[1]+0.2, B[2]-0.2);

\>label("C", C[1], C[2]+0.3);

\>label("D", D[1], D[2]-0.4);

\>label("E", E[1]+0.3, E[2]+0.2);

\>label("F", F[1]-0.4, F[2]+0.2);

\>title("Nomor 2: Gambar Segitiga Titik Singgung DEF (Merah)");

\>insimg;


![images/EMT4Geometry-006.png](images/EMT4Geometry-006.png)

## NOMOR 3: Hitung Luas Segitiga DEF

\>dEF = norm(E - F);


Panjang sisi EF


\>dEF


    2.41426303784

\>dFD = norm(F - D);


Panjang sisi FD


\>dFD


    2.5315434062

\>dDE = norm(D - E);


Panjang sisi DE


\>dDE


    2.74947265751

\>semiDEF = (dEF + dFD + dDE) / 2;

\>LDEF = sqrt(semiDEF \* (semiDEF - dEF) \* (semiDEF - dFD) \* (semiDEF - dDE));


Luas segitiga DEF


\>LDEF


    2.82328885622

## NOMOR 4: Garis Bagi Sudut Ke-3 Melalui Pusat Lingkaran Dalam

\>I = (asisi\*A + bsisi\*B + csisi\*C) / (asisi + bsisi + csisi);

\>r = LABC / semi;

\>writeln("Koordinat Titik Pusat (I) :");


    Koordinat Titik Pusat (I) :

\>I


    [2.40764,  1.488]

## NOMOR 5: Gambar Jari-Jari Lingkaran Dalam

\>clg;


Plot Utama Segitiga ABC (Hitam)


\>plot2d(XABC, YABC, a=-1, b=7, c=-1, d=5, color=1, thickness=2);


Plot Lingkaran Dalam (Biru)


\>t = linspace(0, 2\*pi, 200);

\>plot2d(I[1] + r\*cos(t), I[2] + r\*sin(t), color=4, thickness=2, add=true);


Plot 3 Jari-Jari Lingkaran Dalam (ID, IE, IF) - Garis Biru


\>plot2d([I[1], D[1]], [I[2], D[2]], color=4, thickness=2, add=true);

\>plot2d([I[1], E[1]], [I[2], E[2]], color=4, thickness=2, add=true);

\>plot2d([I[1], F[1]], [I[2], F[2]], color=4, thickness=2, add=true);


Label Titik


\>label("I", I[1]+0.1, I[2]+0.1);

\>label("D", D[1], D[2]-0.3);

\>label("E", E[1]+0.2, E[2]+0.2);

\>label("F", F[1]-0.3, F[2]+0.2);

\>title("Nomor 5: Gambar Jari-Jari Lingkaran Dalam (ID, IE, IF)");

\>insimg;


![images/EMT4Geometry-007.png](images/EMT4Geometry-007.png)

\>writeln("Panjang Jari-Jari (r) :");


    Panjang Jari-Jari (r) :

\>r


    1.4880038797

## NOMOR 6: Hitung Luas Lingkaran Luar & Dalam serta Hubungannya

\>R = (asisi \* bsisi \* csisi) / (4 \* LABC); // Jari-jari lingkaran luar

\>LuasIncircle     = pi \* r^2;

\>LuasIncircle


    6.95597479727

\>LuasCircumcircle = pi \* R^2;

\>LuasCircumcircle


    31.4159265359

\>writeln("Luas Segitiga ABC :");


    Luas Segitiga ABC :

\>LABC


    12

Hubungan Antar-Luas


1. Pertidaksamaan Euler (R &gt;= 2r) menyebabkan Luas Lingkaran Luar
selalu minimal 4 KALI lebih besar daripada Luas Lingkaran Dalam.


2. Hubungan Luas Segitiga ABC dengan Luas Lingkaran Dalam


Luas(ABC) = sqrt(LuasIncircle / pi) * semi"


# Contoh 2: Geometri Simbolik

Kita dapat menghitung geometri eksak dan simbolik menggunakan Maxima.


Berkas `geometry.e` menyediakan fungsi-fungsi yang sama (bahkan lebih
banyak) di dalam Maxima. Selain itu, kita juga dapat menggunakan
komputasi simbolik.


\> 

\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi-fungsi untuk garis dan lingkaran bekerja persis seperti
fungsi-fungsi pada Euler, tetapi menghasilkan komputasi simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Kita dapat memperoleh persamaan untuk sebuah garis dengan mudah.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c


$$\left[ y=\frac{x}{2}+1 \right] $$![images/EMT4Geometry-009.png](images/EMT4Geometry-009.png)

\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)


$$\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-  {\it x_2}\right)\,{\it y_1}}{{\it x_2}-{\it x_1}} \right] $$![images/EMT4Geometry-011.png](images/EMT4Geometry-011.png)

\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)


$$\left({\it x_1}-1\right)\,y-x\,{\it y_1}=-{\it y_1}$$\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC


$$\left[ \frac{2}{5} , \frac{6}{5} \right] $$\>$distance(A,Q) // jarak AQ


$$\frac{3}{\sqrt{5}}$$\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C


$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right] $$\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari


$$1.178511301977579$$![images/EMT4Geometry-017.png](images/EMT4Geometry-017.png)

\>$computeAngle(A,C,B) // nilai <ACB


$$\arccos \left(\frac{4}{5}\right)$$\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB


$$y=x$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2  }{6} \right] $$\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

## Perpotongan Garis dan Lingkaran

Tentu saja, kita juga dapat mencari perpotongan antara garis dengan
lingkaran, maupun antara lingkaran dengan lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Perpotongan antara sebuah garis dan sebuah lingkaran akan
mengembalikan dua titik beserta jumlah titik perpotongannya.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/EMT4Geometry-021.png](images/EMT4Geometry-021.png)

Hal yang sama juga berlaku di Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}   , \sqrt{7}+1 \right]  \right] $$Akan ditunjukkan bahwa sudut-sudut yang menghadap bsuusr yang sama adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/EMT4Geometry-023.png](images/EMT4Geometry-023.png)

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melallui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan
garis sumbu (melalui titik tengah dan tegak lurus) AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/EMT4Geometry-024.png](images/EMT4Geometry-024.png)

Berikutnya, kita melakukan hal yang sama di Maxima menggunakan
koordinat umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan untuk titik-titik perpotongan tersebut cukup rumit. Namun,
kita dapat menyederhanakannya jika kita menyelesaikannya terhadap $y$.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}  ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}   \right] $$Hasil ini memang sama dengan garis sumbu (*middle perpendicular*),
yang dihitung dengan cara yang sama sekali berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}  ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}   \right] $$\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,  {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$Perhatikan hasil kali gradien garis g dan h adalah:


$$\frac{-(b_1-a_1)}{(b_2-a_2)}\times \frac{(b_2-a_2)}{(b_1-a_1)} = -1.$$Artinya kedua garis tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a,
b dan c adalah:


$$L = \sqrt{s(s-a)(s-b)(s-c)}\quad \text{ dengan } s=(a+b+c)/2,$$atau bisa ditulis dalam bentuk lain:


$$L = \frac{1}{4}\sqrt{(a+b+c)(b+c-a)(a+c-b)(a+b-c)}$$Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y),
b=AC, c=AB. Luas segitiga ABC adalah


$$L_{\triangle ABC}=\frac{1}{2}a\times y.$$Nilai y didapat dengan menyelesaikan sistem persamaan:


$$x^2+y^2=b^2, \quad (x-a)^2+y^2=c^2.$$\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/EMT4Geometry-033.png](images/EMT4Geometry-033.png)

\>&remvalue(a,b,c,x,y);

\>&assume(a\>0,b\>0,c\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                     2    2    2
                  - c  + b  + a
            [[x = --------------, y = 
                       2 a
              4      2  2      2  2    4      2  2    4
      sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    - --------------------------------------------------], 
                             2 a
            2    2    2
         - c  + b  + a
    [x = --------------, y = 
              2 a
            4      2  2      2  2    4      2  2    4
    sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    --------------------------------------------------]]
                           2 a
    

Ekstrak solusi y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


$$y=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a  \right)}\,\sqrt{c+b+a}}{2\,a}$$\> 


Kita memperoleh rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , c\right)=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+  a\right)\,\left(c+b-a\right)}\,\sqrt{c+b+a}}{4}$$\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


$${\it Luas}=\frac{3^{\frac{3}{2}}\,\sqrt{13}}{4}$$Tentu saja, setiap segitiga siku-siku merupakan kasus yang sudah
sangat dikenal.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    6

Dan juga jelas bahwa segitiga tersebut merupakan segitiga dengan luas
maksimum yang memiliki dua sisi dengan panjang 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)


![images/EMT4Geometry-037.png](images/EMT4Geometry-037.png)

Kasus umumnya juga berlaku.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


$$\left[ c=-\sqrt{b^2+a^2} , c=\sqrt{b^2+a^2} , c=0 \right] $$Sekarang mari kita cari himpunan semua titik di mana b + c = d untuk
suatu konstanta d. Sudah diketahui secara luas bahwa himpunan titik
ini membentuk sebuah elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


$$\left[ x=\frac{\left(d-c\right)^2-c^2+a^2}{2\,a} , y=\frac{\sqrt{-  \left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,\left(d-c  \right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a} \right] $$Dan buatlah fungsi dari persamaan ini.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


$$\frac{\sqrt{-\left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,  \left(d-c\right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a}$$![images/EMT4Geometry-041.png](images/EMT4Geometry-041.png)

Sekarang kita dapat menggambar himpunan titik tersebut. Sisi $b$
bervariasi dari 1 hingga 4. Sudah diketahui secara luas bahwa hasilnya
membentuk sebuah elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


![images/EMT4Geometry-042.png](images/EMT4Geometry-042.png)

Kita dapat memeriksa persamaan umum untuk elips ini, yaitu


$$\frac{(x-x_m)^2}{u^2}+\frac{(y-y_m)^2}{v^2}=1,$$di mana $(x_m, y_m)$ adalah titik pusatnya, sedangkan $u$ dan $v$
adalah setengah sumbunya (*half axes*).


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$$1$$Kita melihat bahwa tinggi segitiga, dan dengan demikian luasnya,
mencapai nilai maksimum untuk x = 0. Oleh karena itu, luas segitiga
dengan keliling a + b + c = d akan maksimum jika segitiga tersebut
berbentuk sama sisi. Kita ingin menurunkan pembuktian ini secara
analitis.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{d\,\left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{  \left(-d+2\,b+2\,a\right)\,d\,\left(d-2\,b\right)}{8}=0 , \frac{d\,  \left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{\left(-d+2\,b+2\,  a\right)\,d\,\left(d-2\,a\right)}{8}=0 \right] $$Kita mendapatkan beberapa titik minimum, yang berkaitan dengan
segitiga yang salah satu sisinya bernilai 0, serta solusi a = b = c =
d/3.


\>$solve(eqns,[a,b])


$$\left[ \left[ a=\frac{d}{3} , b=\frac{d}{3} \right]  , \left[ a=0   , b=\frac{d}{2} \right]  , \left[ a=\frac{d}{2} , b=0 \right]  ,   \left[ a=\frac{d}{2} , b=\frac{d}{2} \right]  \right] $$Terdapat pula metode Lagrange, yaitu memaksimumkan H(a,b,c)^2 terhadap
kendala a + b + c = d.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    
                         d      d
            [[a = 0, b = -, c = -, la = 0], 
                         2      2
         d             d                d      d
    [a = -, b = 0, c = -, la = 0], [a = -, b = -, c = 0, la = 0], 
         2             2                2      2
                                3
         d      d      d       d
    [a = -, b = -, c = -, la = ---]]
         3      3      3       108
    

Kita dapat membuat plot dari situasi tersebut.


Pertama-tama, tentukan titik-titiknya di Maxima.


\>A &= at([x,y],sol[2]); $A


$$\left[ \frac{-c^2+b^2+a^2}{2\,a} , \frac{\sqrt{-c^4+2\,b^2\,c^2+2\,  a^2\,c^2-b^4+2\,a^2\,b^2-a^4}}{2\,a} \right] $$\>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ a , 0 \right] $$![images/EMT4Geometry-049.png](images/EMT4Geometry-049.png)

Kemudian atur rentang plot, dan plot titik-titik tersebut.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


![images/EMT4Geometry-050.png](images/EMT4Geometry-050.png)

Plot segmen-segmen garisnya.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


![images/EMT4Geometry-051.png](images/EMT4Geometry-051.png)

Hitung garis sumbu (middle perpendicular) di Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Dan titik pusat lingkaran luarnya (center of the circumference).


\>U &= lineIntersection(h,g);


Kita mendapatkan rumus untuk jari-jari lingkaran luar tersebut
(circumcircle).


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$$\frac{i\,a\,b\,c}{\sqrt{c-b-a}\,\sqrt{c-b+a}\,\sqrt{c+b-a}\,\sqrt{c  +b+a}}$$Mari kita tambahkan lingkaran luar tersebut ke dalam plot.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


![images/EMT4Geometry-053.png](images/EMT4Geometry-053.png)

Dengan menggunakan geometri, kita menurunkan rumus sederhana


$$\frac{a}{\sin(\alpha)}=2r$$untuk jari-jari lingkaran luar tersebut. Kita dapat memeriksa apakah
rumus ini benar-benar berlaku menggunakan Maxima. Maxima hanya akan
dapat memfaktorkannya jika kita mengkuadratkan persamaan tersebut.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


$$-\frac{4\,a^2\,b^2\,c^2}{\left(c-b-a\right)\,\left(c-b+a\right)\,  \left(c+b-a\right)\,\left(c+b+a\right)}$$# Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis yang ditentukan dari sembarang segitiga yang
bukan segitiga sama sisi. Garis ini merupakan garis pusat segitiga,
dan melewati beberapa titik penting yang ditentukan dari segitiga
tersebut, termasuk titik tinggi (*orthocenter*), pusat lingkaran luar
(*circumcenter*), titik berat (*centroid*), titik Exeter, dan pusat
lingkaran sembilan titik (*nine-point circle*) segitiga.


Sebagai demonstrasi, kita akan menghitung dan memplot garis Euler pada
sebuah segitiga.


Pertama, kita mendefinisikan titik-titik sudut segitiga di Euler. Kita
menggunakan definisi yang dapat terlihat di dalam ekspresi simbolik.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk memplot objek-objek geometris, kita menyiapkan area plot, lalu
menambahkan titik-titik ke dalamnya. Semua plot objek geometris akan
ditambahkan ke dalam plot yang sedang aktif saat ini.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga tersebut.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/EMT4Geometry-056.png](images/EMT4Geometry-056.png)

Berikut adalah luas segitiga tersebut dengan menggunakan rumus
determinan. Tentu saja, kita harus mengambil nilai mutlak dari hasil
perhitungan ini.


\>$areaTriangle(A,B,C)


$$-\frac{7}{2}$$Kita dapat menghitung koefisien dari sisi c.


\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

Dan juga mendapatkan rumus untuk garis ini.


\>$getLineEquation(c,x,y)


$$3\,y-x=-2$$Untuk bentuk normal Hesse (*Hesse form*), kita perlu menentukan sebuah
titik sedemikian rupa sehingga titik tersebut berada di sisi positif
dari bentuk Hesse ini. Memasukkan koordinat titik tersebut akan
menghasilkan jarak positif ke garis tersebut.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


$$\frac{7}{\sqrt{10}}$$![images/EMT4Geometry-060.png](images/EMT4Geometry-060.png)

Sekarang kita menghitung lingkaran luar (circumcircle) dari segitiga
ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{  325}{98}$$\>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$Plot lingkaran tersebut beserta titik pusatnya. Cu dan U bersifat
simbolik. Kita mengevaluasi ekspresi-ekspresi ini untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


![images/EMT4Geometry-063.png](images/EMT4Geometry-063.png)

Kita dapat menghitung perpotongan garis-garis tinggi pada segitiga ABC
(titik tinggi atau *orthocenter*) secara numerik dengan perintah
berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$Sekarang kita dapat menghitung garis Euler dari segitiga tersebut.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$Tambahkan garis tersebut ke dalam plot kita.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/EMT4Geometry-066.png](images/EMT4Geometry-066.png)

Titik berat (*gravitational center* atau *centroid*) seharusnya
terletak pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$$-\frac{1}{2}=-\frac{1}{2}$$\>plotPoint(M(),"M"): // titik berat


![images/EMT4Geometry-068.png](images/EMT4Geometry-068.png)

Teori menyatakan kepada kita bahwa MH=2*MO. Kita perlu
menyederhanakannya menggunakan `radcan` untuk membuktikan hal ini.


\>$distance(M,H)/distance(M,O)|radcan


$$2$$Fungsi-fungsi yang tersedia juga mencakup fungsi untuk sudut.


\>$computeAngle(A,C,B), degprint(%())


$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$    60°15'18.43''

Persamaan untuk titik pusat lingkaran dalam (*incircle*) terlihat
kurang rapi.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15  \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{  13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$Mari kita hitung juga ekspresi untuk jari-jari lingkaran dalam
(*inscribed circle*).


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115  \,\sqrt{2}+614}}{7\,\sqrt{2}}$$\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Mari kita tambahkan ini ke dalam plot tersebut.


\>color(5); plotCircle(LD()):


![images/EMT4Geometry-073.png](images/EMT4Geometry-073.png)

## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x  \right)^2}=0$$Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


![images/EMT4Geometry-075.png](images/EMT4Geometry-075.png)

Ini seharusnya berupa suatu fungsi, namun penyelesai bawaan (*default
solver*) dari Maxima hanya dapat menemukan solusinya jika kita
menguadratkan persamaan tersebut. Akibatnya, kita mendapatkan solusi
palsu (*fake solution* atau solusi semu).


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Solusi pertama adalah


$$y=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$Menambahkan solusi pertama tersebut ke dalam plot menunjukkan bahwa
kurva itu memang lintasan yang kita cari. Teori menyatakan kepada kita
bahwa kurva tersebut merupakan sebuah parabola yang dirotasi.


\>plot2d(&rhs(akar[1]),add=1):


![images/EMT4Geometry-077.png](images/EMT4Geometry-077.png)

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$2.135605779339061$$![images/EMT4Geometry-080.png](images/EMT4Geometry-080.png)

\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,  \sqrt{70}}{10} \right] $$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB


$$2.135605779339061$$![images/EMT4Geometry-083.png](images/EMT4Geometry-083.png)

Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik T yang lain dan
ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.


# Contoh 5: Trigonometri Rasional

Hal ini terinspirasi oleh ceramah N.J. Wildberger. Dalam bukunya
"Divine Proportions", Wildberger mengusulkan untuk menggantikan konsep
klasik jarak dan sudut dengan *quadrance* (kuadrans) dan *spread*
(sebaran). Dengan menggunakan konsep-konsep ini, kita memang dapat
menghindari fungsi trigonometri dalam banyak contoh, dan tetap berada
dalam ranah "rasional".


Berikut ini, saya akan memperkenalkan konsep-konsep tersebut dan
menyelesaikan beberapa soal. Saya menggunakan komputasi simbolik
Maxima di sini, yang sebenarnya menyembunyikan keunggulan utama dari
trigonometri rasional, yaitu bahwa perhitungannya dapat dilakukan
hanya dengan kertas dan pensil. Anda dipersilakan untuk memeriksa
hasilnya tanpa bantuan komputer.


Intinya adalah bahwa komputasi rasional secara simbolik sering kali
menghasilkan bentuk yang sederhana. Sebaliknya, trigonometri klasik
menghasilkan bentuk trigonometri yang rumit, yang pada akhirnya hanya
dapat dievaluasi menjadi hampiran numerik saja.


\>load geometry;


Sebagai pengantar awal, kita menggunakan segitiga siku-siku dengan
proporsi Mesir yang terkenal, yaitu 3, 4, dan 5. Perintah-perintah
berikut adalah perintah Euler untuk memplot geometri bidang yang
terdapat di dalam berkas Euler `"geometry.e"`.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/EMT4Geometry-084.png](images/EMT4Geometry-084.png)

Tentu saja,


$$\sin(w_a)=\frac{a}{c},$$di mana wa adalah sudut di titik A. Cara yang biasa digunakan untuk
menghitung sudut ini adalah dengan mengambil invers dari fungsi sinus.
Hasilnya berupa sudut yang sulit dicerna, yang hanya dapat dicetak
dalam bentuk nilai hampiran saja.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berusaha menghindari hal ini.


Konsep pertama dalam trigonometri rasional adalah *quadrance*
(kuadrans), yang menggantikan jarak. Pada dasarnya, nilai ini hanyalah
kuadrat dari jarak tersebut. Selanjutnya, a, b, dan c menyatakan
kuadrans dari sisi-sisi segitiga tersebut.


Dengan demikian, teorema Pythagoras cukup menjadi a + b = c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

Konsep kedua dalam trigonometri rasional adalah *spread* (sebaran).
*Spread* mengukur bukaan di antara garis-garis. Nilainya adalah 0 jika
garis-garis tersebut sejajar, dan 1 jika garis-garis tersebut saling
tegak lurus. Nilai ini merupakan kuadrat dari sinus sudut antara kedua
garis tersebut.


*Spread* dari garis AB dan AC pada gambar di atas didefinisikan
sebagai


$$s_a = \sin(\alpha)^2 = \frac{a}{c},$$di mana a dan c adalah kuadrans dari sembarang segitiga siku-siku
dengan salah satu sudutnya berada di titik A.


\>sa &= a/c; $sa


$$\frac{9}{25}$$Tentu saja ini lebih mudah dihitung daripada sudut. Namun, Anda akan
kehilangan sifat bahwa sudut-sudut dapat dijumlahkan dengan mudah.


Tentu saja, kita dapat mengonversi nilai hampiran kita untuk sudut w_a
menjadi sebuah *spread*, dan mencetaknya dalam bentuk pecahan.


\>fracprint(sin(wa)^2)


    9/25

Aturan kosinus (*cosine law*) dalam trigonometri klasik diterjemahkan
menjadi "hukum silang" (*cross law*) berikut ini.


$$(c+b-a)^2 = 4 b c , (1-s_a)$$Di sini $a$, $b$, dan $c$ adalah kuadrans dari sisi-sisi sebuah
segitiga, dan $s_a$ adalah *spread* pada sudut A. Seperti biasa, sisi
$a$ berada di hadapan sudut A.


Hukum-hukum ini telah diimplementasikan di dalam berkas `geometry.e`
yang kita muat ke dalam Euler.


\>$crosslaw(aa,bb,cc,saa)


$$\left[ \left({\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left(  {\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left({\it bb}-{\it aa}+  \frac{5}{3\,\sqrt{2}}\right)^2 \right] =\left[ \frac{14\,{\it bb}\,  \left(1-{\it saa}\right)}{3} , \frac{14\,{\it bb}\,\left(1-{\it saa}  \right)}{3} , \frac{5\,2^{\frac{3}{2}}\,{\it bb}\,\left(1-{\it saa}  \right)}{3} \right] $$Dalam kasus kita, kita memperoleh


\>$crosslaw(a,b,c,sa)


$$1024=1024$$Mari kita gunakan hukum silang (*cross law*) ini untuk mencari
*spread* di titik A. Untuk melakukannya, kita buat persamaan hukum
silang untuk kuadrans a, b, dan c, lalu menyelesaikannya untuk nilai
*spread* s_a yang belum diketahui.


Anda dapat melakukannya dengan mudah secara manual menggunakan tangan,
tetapi di sini saya menggunakan Maxima. Tentu saja, kita mendapatkan
hasil yang sama seperti yang telah kita peroleh sebelumnya.


\>$crosslaw(a,b,c,x), $solve(%,x)


$$\left[ x=\frac{9}{25} \right] $$![images/EMT4Geometry-092.png](images/EMT4Geometry-092.png)

Kita sudah mengetahui hal ini sebelumnya. Definisi dari *spread*
sebenarnya merupakan kasus khusus dari hukum silang (*cross law*).


Kita juga dapat menyelesaikannya untuk nilai $a$, $b$, dan $c$ secara
umum. Hasilnya adalah sebuah rumus yang menghitung *spread* dari suatu
sudut pada segitiga apabila diketahui kuadrans dari ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ \left[ \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,  {\it aa}-84\right)\,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} ,   \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,{\it aa}-84\right)  \,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , \frac{15\,2^{\frac{  5}{2}}\,{\it bb}\,x+18\,{\it bb}^2+\left(-36\,{\it aa}-15\,2^{\frac{  3}{2}}\right)\,{\it bb}+18\,{\it aa}^2-15\,2^{\frac{3}{2}}\,{\it aa}  +25}{18} \right] =0 \right] $$Kita dapat membuat sebuah fungsi dari hasil tersebut. Fungsi semacam
itu sebenarnya sudah didefinisikan di dalam berkas `geometry.e` milik
Euler.


\>$spread(a,b,c)


$$\frac{9}{25}$$Sebagai contoh, kita dapat menggunakannya untuk menghitung sudut dari
sebuah segitiga dengan panjang sisi-sisi


$$a, \quad a, \quad \frac{4a}{7}$$Hasilnya bersifat rasional, yang tidak begitu mudah untuk didapatkan
apabila kita menggunakan trigonometri klasik.


\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$Ini adalah besar sudutnya dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lain

Sekarang, mari kita coba contoh yang lebih lanjut.


Kita tetapkan tiga titik sudut dari sebuah segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/EMT4Geometry-097.png](images/EMT4Geometry-097.png)

Dengan menggunakan teorema Pythagoras, sangat mudah untuk menghitung
jarak antara dua titik. Pertama-tama, saya akan menggunakan fungsi
`distance` dari berkas geometri milik Euler. Fungsi `distance` ini
menggunakan geometri klasik.


\>$distance(A,B)


$$\sqrt{10}$$Euler juga menyediakan fungsi untuk menghitung *quadrance* di antara
dua titik.


Pada contoh berikut, karena $c+b$ tidak sama dengan $a$, maka segitiga
tersebut bukanlah segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


$$17$$![images/EMT4Geometry-100.png](images/EMT4Geometry-100.png)

![images/EMT4Geometry-101.png](images/EMT4Geometry-101.png)

Pertama-tama, mari kita hitung sudut tradisionalnya. Fungsi
`computeAngle` menggunakan metode umum yang didasarkan pada hasil kali
titik (*dot product*) dari dua vektor. Hasilnya berupa suatu nilai
hampiran bilangan titik ambang (*floating point*).


$$A=<1,2>\quad B=<4,3>,\quad C=<0,4>$$$$\mathbf{a}=C-B=<-4,1>,\quad \mathbf{c}=A-B=<-3,-1>,\quad \beta=\angle ABC$$$$\mathbf{a}.\mathbf{c}=|\mathbf{a}|.|\mathbf{c}|\cos \beta$$$$\cos \angle ABC =\cos\beta=\frac{\mathbf{a}.\mathbf{c}}{|\mathbf{a}|.|\mathbf{c}|}=\frac{12-1}{\sqrt{17}\sqrt{10}}=\frac{11}{\sqrt{17}\sqrt{10}}$$\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$    32.4711922908

Dengan menggunakan pensil dan kertas, kita dapat melakukan hal yang
sama dengan hukum silang (*cross law*). Kita masukkan nilai kuadrans
a, b, dan c ke dalam hukum silang tersebut, lalu menyelesaikannya
untuk mencari nilai x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


$$\left[ x=\frac{49}{50} \right] $$![images/EMT4Geometry-108.png](images/EMT4Geometry-108.png)

Itulah yang dilakukan oleh fungsi `spread` yang didefinisikan di dalam
berkas "geometry.e".


\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$Maxima memperoleh hasil yang sama menggunakan trigonometri biasa, jika
kita memaksanya. Ia menyederhanakan suku `sin(arccos(...))` menjadi
hasil dalam bentuk pecahan. Sebagian besar siswa tidak akan mampu
melakukan hal ini.


\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$Setelah kita mendapatkan nilai *spread* pada titik B, kita dapat
menghitung tinggi ha pada sisi a. Ingatlah bahwa


$$s_b=\frac{h_a}{c}$$berdasarkan definisinya.


\>ha &= c\*sb; $ha


$$\frac{49}{17}$$Gambar berikut dibuat menggunakan program geometri C.a.R., yang dapat
menggambar *quadrance* dan *spread*.


image: (20) Rational_Geometry_CaR.png


Berdasarkan definisinya, panjang $h_a$ adalah akar kuadrat dari nilai
*quadrance*-nya.


\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$Sekarang kita dapat menghitung luas segitiga tersebut. Jangan lupa
bahwa kita sedang berurusan dengan *quadrance*!


\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$Rumus determinan yang biasa memberikan hasil yang sama.


\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$## Rumus Heron

Sekarang, mari kita selesaikan masalah ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama-tama, kita hitung nilai *spread* pada titik B untuk sebuah
segitiga dengan sisi-sisi $a$, $b$, dan $c$. Kemudian kita hitung
kuadrat luasnya (*"quadrea"*?), memfaktorkannya menggunakan Maxima,
dan kita akan mendapatkan rumus Heron yang terkenal itu.


Harus diakui, hal ini cukup sulit untuk dilakukan dengan pensil dan
kertas.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,  \left(c+b+a\right)}{16}$$![images/EMT4Geometry-117.png](images/EMT4Geometry-117.png)

## Aturan Tiga Spread (*The Triple Spread Rule*)

Kelemahan dari *spread* adalah nilai-nilainya tidak lagi dapat
dijumlahkan secara sederhana seperti halnya sudut.


Namun, ketiga *spread* pada sebuah segitiga memenuhi aturan *"triple
spread"* (tiga *spread*) berikut ini.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+  {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$Aturan ini berlaku untuk sembarang tiga sudut yang jumlahnya sama
dengan 180°.


$$\alpha+\beta+\gamma=\pi$$Karena nilai *spread* dari


$$\alpha, \pi-\alpha$$adalah sama, aturan tiga *spread* (*triple spread rule*) juga berlaku
jika


$$\alpha+\beta=\gamma$$Karena nilai *spread* dari sudut negatif juga sama, aturan tiga
*spread* tetap berlaku jika


$$\alpha+\beta+\gamma=0$$Sebagai contoh, kita dapat menghitung nilai *spread* dari sudut 60°.
Hasilnya adalah 3/4. Namun, persamaan tersebut memiliki solusi kedua,
yaitu ketika semua nilai *spread*-nya sama dengan 0.


\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$Nilai *spread* dari sudut 90° jelas adalah 1. Jika dua buah sudut
berjumlah 90°, nilai *spread* keduanya akan memenuhi persamaan tiga
*spread* (*triple spread*) dengan variabel $a, b, 1$. Melalui
perhitungan berikut, kita memperoleh $a+b=1$.


\>$triplespread(x,y,1), $solve(%,x)


$$\left[ x=1-y \right] $$![images/EMT4Geometry-125.png](images/EMT4Geometry-125.png)

Karena nilai *spread* dari $180^\circ - t$ sama dengan nilai *spread*
dari $t$, rumus tiga *spread* (*triple spread*) juga tetap berlaku
jika salah satu sudut merupakan hasil penjumlahan atau pengurangan
dari dua sudut lainnya.


Dengan demikian, kita dapat mencari nilai *spread* dari sudut ganda.
Perhatikan bahwa di sini terdapat dua solusi lagi. Kita jadikan hal
ini sebagai sebuah fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$    
                                - 4 (a - 1) a
    

## Garis Bagi Sudut (*Angle Bisectors*)

Ini adalah situasi yang sudah kita ketahui.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/EMT4Geometry-127.png](images/EMT4Geometry-127.png)

Mari kita hitung panjang garis bagi sudut (*angle bisector*) pada
titik A. Namun, kali ini kita ingin menyelesaikannya secara umum untuk
a, b, dan c.


\>&remvalue(a,b,c);


Jadi, pertama-tama kita hitung nilai *spread* dari sudut yang dibagi
dua pada titik A menggunakan rumus tiga *spread* (*triple spread
formula*).


Masalah pada rumus ini muncul kembali. Rumus tersebut menghasilkan dua
solusi. Kita harus memilih solusi yang tepat. Solusi yang satunya lagi
merujuk pada pembagian sudut luar sebesar 180^\circ - w_a.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a}$$![images/EMT4Geometry-129.png](images/EMT4Geometry-129.png)

![images/EMT4Geometry-130.png](images/EMT4Geometry-130.png)

Mari kita periksa untuk segitiga siku-siku Mesir (*Egyptian
triangle*).


\>$sa2 with [a=3^2,b=4^2]


$$\frac{1}{10}$$Kita dapat mencetak sudutnya di Euler, setelah mengubah nilai *spread*
tersebut ke dalam radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P adalah perpotongan antara garis bagi sudut tersebut dengan
sumbu-y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


![images/EMT4Geometry-132.png](images/EMT4Geometry-132.png)

Mari kita periksa sudut-sudut pada contoh spesifik kita.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang kita menghitung panjang garis bagi AP.


Kita menggunakan teorema sinus pada segitiga APC. Teorema ini
menyatakan bahwa


$$\frac{BC}{\sin(w_a)} = \frac{AC}{\sin(w_b)} = \frac{AB}{\sin(w_c)}$$berlaku pada sembarang segitiga. Kuadratkan persamaan tersebut, ini
berubah menjadi yang disebut "hukum sebaran"


$$\frac{a}{s_a} = \frac{b}{s_b} = \frac{c}{s_b}$$di mana a,b,c menyatakan kuadrans.


Karena spread CPA adalah 1-sa2, kita memperoleh darinya
bisa/1=b/(1-sa2) dan dapat menghitung bisa (kuadrans dari garis bagi
sudut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a}$$Mari kita periksa rumus ini untuk nilai-nilai Mesir kita.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung $P$ menggunakan rumus *spread*.


\>py&=factor(ratsimp(sa2\*bisa)); $py


$$-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+  a}+b+a}$$Nilainya sama dengan yang kita dapatkan menggunakan rumus-rumus
trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Tali Busur

Lihatlah situasi berikut ini.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


![images/EMT4Geometry-137.png](images/EMT4Geometry-137.png)

Kita dapat menggunakan Maxima untuk menyelesaikan rumus *triple
spread* bagi sudut-sudut di pusat $O$ terhadap $r$. Dengan demikian,
kita memperoleh rumus bagi jari-jari kuadratik lingkaran luar dalam
bentuk kuadrans dari sisi-sisinya.


Kali ini, Maxima menghasilkan beberapa akar kompleks, yang kita
abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}$$Kita bisa menjadikannya sebuah fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasilnya untuk titik-titik $A$, $B$, dan $C$ kita.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang 1.


\>periradius(a,b,c)


    1

Faktanya adalah bahwa *spread* CBA hanya bergantung pada b dan c.
Inilah teorema sudut tali busur.


\>$spread(b,a,c)\*rabc | ratsimp


$$\frac{b}{4}$$Bahkan *spread*-nya adalah b/(4r), dan kita melihat bahwa sudut tali
busur dari tali busur $b$ adalah setengah dari sudut pusat.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$$0$$# Contoh 6: Jarak Minimal pada Bidang

## Catatan pendahuluan

Fungsi yang mengaitkan setiap titik M pada bidang dengan jarak AM
antara titik tetap A dan M, memiliki garis-garis ketinggian (*level
lines*) yang cukup sederhana: lingkaran-lingkaran yang berpusat di A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="If you see ellipses, please set your window square"):


![images/EMT4Geometry-141.png](images/EMT4Geometry-141.png)

dan grafiknya juga cukup sederhana: bagian atas sebuah kerucut.


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/EMT4Geometry-142.png](images/EMT4Geometry-142.png)

Tentu saja nilai minimum 0 tercapai di $A$.


## Dua titik

Sekarang kita tinjau fungsi $MA+MB$ di mana $A$ dan $B$ adalah dua
titik (tetap). Merupakan "fakta yang terkenal" bahwa kurva-kurva
ketinggiannya adalah elips, dengan titik-titik fokusnya adalah $A$ dan
$B$; kecuali untuk nilai minimum $AB$ yang bernilai konstan pada ruas
garis $[AB]$:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/EMT4Geometry-143.png](images/EMT4Geometry-143.png)

Grafiknya lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/EMT4Geometry-144.png](images/EMT4Geometry-144.png)

Pembatasannya pada garis (AB) lebih terkenal:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/EMT4Geometry-145.png](images/EMT4Geometry-145.png)

## Tiga titik

Sekarang situasinya kurang sederhana: Agak kurang begitu terkenal
bahwa $MA+MB+MC$ mencapai minimumnya di satu titik pada bidang, tetapi
menentukannya kurang sederhana:


1. Jika salah satu sudut pada segitiga $ABC$ lebih dari 120° (misalnya
di A), maka minimumnya tercapai di titik itu sendiri (misalnya AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/EMT4Geometry-146.png](images/EMT4Geometry-146.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/EMT4Geometry-147.png](images/EMT4Geometry-147.png)

2. Namun jika semua sudut pada segitiga $ABC$ kurang dari 120°,
minimumnya berada pada suatu titik F di bagian dalam segitiga, yang
merupakan satu-satunya titik yang melihat sisi-sisi $ABC$ dengan sudut
yang sama (maka masing-masing 120°):


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/EMT4Geometry-148.png](images/EMT4Geometry-148.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/EMT4Geometry-149.png](images/EMT4Geometry-149.png)

Merupakan aktivitas yang menarik untuk membuat gambar di atas dengan
perangkat lunak geometri; misalnya, saya tahu sebuah perangkat lunak
yang ditulis dalam Java yang memiliki instruksi "garis kontur"
(*contour lines*)...


Semua hal di atas telah ditemukan oleh seorang hakim asal Prancis
bernama Pierre de Fermat; ia menulis surat kepada para amatir lainnya
seperti pastor Marin Mersenne dan Blaise Pascal yang bekerja di bagian
pajak penghasilan. Jadi titik tunggal $F$ sedemikian rupa sehingga
$FA+FB+FC$ bernilai minimal, disebut titik Fermat dari segitiga
tersebut. Namun tampaknya beberapa tahun sebelumnya, orang Italia
bernama Torriccelli telah menemukan titik ini sebelum Fermat
melakukannya! Bagaimanapun, tradisinya adalah menamai titik ini $F$...


## Empat titik

Langkah berikutnya adalah menambahkan titik ke-4 yaitu $D$ dan mencoba
meminimalkan $MA+MB+MC+MD$; misalkan Anda adalah seorang operator TV
kabel dan ingin mencari di ladang mana Anda harus meletakkan antena
Anda sehingga Anda dapat menyalurkan siaran ke empat desa dan
menggunakan panjang kabel sesedikit mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/EMT4Geometry-150.png](images/EMT4Geometry-150.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/EMT4Geometry-151.png](images/EMT4Geometry-151.png)

Masih terdapat sebuah nilai minimum dan nilai tersebut tidak tercapai
pada salah satu titik sudut A, B, C, maupun D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya dalam kasus ini, koordinat titik optimalnya bersifat
rasional atau mendekati rasional...


Sekarang ABCD adalah sebuah persegi; kita menduga bahwa titik
optimalnya akan menjadi pusat dari ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/EMT4Geometry-152.png](images/EMT4Geometry-152.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/EMT4Geometry-153.png](images/EMT4Geometry-153.png)

# Contoh 7: Bola Dandelin dengan Povray

Anda dapat menjalankan demonstrasi ini jika Anda telah menginstal
Povray, dan `pvengine.exe` berada di *path* program.


Pertama, kita menghitung jari-jari bola-bola tersebut.


Jika Anda melihat gambar di bawah ini, Anda melihat bahwa kita
memerlukan dua lingkaran yang menyinggung dua garis yang membentuk
kerucut, dan satu garis yang membentuk bidang yang memotong kerucut.


Kita menggunakan berkas `geometry.e` dari Euler untuk ini.


\>load geometry;


Pertama, dua garis yang membentuk kerucut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Lalu, garis ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Kita memplot semua yang sejauh ini ada.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/EMT4Geometry-154.png](images/EMT4Geometry-154.png)

Sekarang kita mengambil sebuah titik umum pada sumbu-y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jarak ke g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a  ^2+1\right)^2}}$$Hitung jarak ke g.


\>d &= distance(P,projectToLine(P,g)); $d


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{  25}}$$Dan temukan pusat dari kedua lingkaran tersebut, di mana
jarak-jaraknya sama.


\>sol &= solve(d1^2=d^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=  \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$Terdapat dua solusi.


Kita mengevaluasi solusi simboliknya, lalu menemukan kedua pusat dan
kedua jaraknya.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Plot lingkaran-lingkaran tersebut ke dalam gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/EMT4Geometry-158.png](images/EMT4Geometry-158.png)

## Plot dengan Povray

Selanjutnya kita memplot semuanya dengan Povray. Perhatikan bahwa Anda
dapat mengubah perintah apa pun dalam rangkaian perintah Povray
berikut, lalu menjalankan ulang semua perintah dengan Shift-Return.


Pertama, kita memuat fungsi-fungsi Povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Kita menyiapkan adegan (*scene*) dengan tepat.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Selanjutnya kita menuliskan kedua bola tersebut ke berkas Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Dan kerucutnya, transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita membuat sebuah bidang yang dibatasi pada kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita membuat dua titik pada lingkaran-lingkaran tersebut, di
mana kedua bola menyentuh kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Lalu kita membuat dua titik di mana kedua bola menyentuh bidang
tersebut. Titik-titik ini merupakan titik fokus (*foci*) dari elips
tersebut.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya kita menghitung perpotongan antara $P1P2$ dan bidang
tersebut.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita menghubungkan titik-titik tersebut dengan ruas-ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang kita membuat sebuah pita abu-abu, di mana kedua bola
menyentuh kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Mulai program Povray.


\>povend();


![images/EMT4Geometry-159.png](images/EMT4Geometry-159.png)

Untuk mendapatkan gambar *anaglyph* dari ini, kita perlu memasukkan
semuanya ke dalam sebuah fungsi adegan (*scene function*). Fungsi ini
nantinya akan digunakan dua kali.


\>function scene () ...


    global a,u,dd,g,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=g();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
    writeln(povpoint(P4,povlook(yellow)));
    t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
    writeln(povpoint(P5,povlook(yellow)));
    writeln(povsegment(P1,P2,povlook(yellow)));
    writeln(povsegment(P5,P3,povlook(yellow)));
    writeln(povsegment(P5,P4,povlook(yellow)));
    pcw=povcone([0,0,0],0,[0,0,a],1.01);
    pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc1],povlook(gray)));
    pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc2],povlook(gray)));
    endfunction
</pre>
Anda memerlukan kacamata merah/sian (*red/cyan glasses*) untuk
menikmati efek berikut.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


![images/EMT4Geometry-160.png](images/EMT4Geometry-160.png)

# Contoh 8: Geometri Bumi

Dalam *notebook* ini, kita ingin melakukan beberapa perhitungan sferis
(*spherical computations*). Fungsi-fungsinya terdapat di dalam berkas
`"spherical.e"` di folder `examples`. Kita perlu memuat berkas
tersebut terlebih dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita menggunakan vektor dengan dua
koordinat dalam satuan radian (utara dan timur, dengan nilai negatif
untuk selatan dan barat). Berikut adalah koordinat untuk Kampus FMIPA
UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Anda dapat mencetak posisi ini dengan `sposprint` (*spherical position
print*).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Mari kita tambahkan dua kota lagi, yaitu Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama, kita menghitung vektor dari satu kota ke kota lainnya pada
bola ideal. Vektor ini berupa `[heading, distance]` dalam satuan
radian. Untuk menghitung jarak di permukaan Bumi, kita mengalikannya
dengan jari-jari Bumi pada lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Ini adalah aproksimasi yang baik. Rutinitas berikutnya menggunakan
aproksimasi yang lebih baik lagi. Pada jarak yang pendek seperti ini,
hasilnya hampir sama.


\>esdist(FMIPA,Semarang)-\>" km"; // perkiraan jarak FMIPA-Semarang


Ada fungsi untuk menghitung arah (*heading*) yang memperhitungkan
bentuk elips Bumi. Sekali lagi, kita mencetak hasilnya dengan cara
yang lebih canggih (*advanced way*).


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut sebuah segitiga melebihi 180° pada permukaan bola.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Hal ini dapat digunakan untuk menghitung luas segitiga tersebut.
Catatan: Untuk segitiga yang kecil, perhitungan ini kurang akurat
karena adanya galat pengurangan (*subtraction error*) pada `asum-pi`.


\>(asum-pi)\*rearth(48°)^2-\>" km^2"; // perkiraan luas segitiga FMIPA-Solo-Semarang


Ada fungsi khusus untuk menghitung luas ini, yang menggunakan
rata-rata lintang segitiga untuk menghitung jari-jari Bumi serta
mengatasi galat pembulatan (*rounding errors*) pada segitiga yang
sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor ke posisi. Sebuah vektor berisi
arah (*heading*) dan jarak, keduanya dalam satuan radian. Untuk
mendapatkan vektor, kita menggunakan `svector`. Untuk menambahkan
vektor ke sebuah posisi, kita menggunakan `saddvector`.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi ini mengasumsikan bola yang ideal. Hal yang sama juga
berlaku pada permukaan Bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Beralih ke contoh yang lebih besar, Tugu Jogja dan Monas Jakarta
(menggunakan Google Earth untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya adalah 429,66 km. Kita mendapatkan
aproksimasi yang baik.


\>esdist(Tugu,Monas)-\>" km"; // perkiraan jarak Tugu Jogja - Monas Jakarta


Arahnya (*heading*) sama dengan yang dihitung di Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, kita tidak lagi mendapatkan posisi tujuan yang tepat jika
menambahkan arah (*heading*) dan jarak tersebut ke posisi awal. Hal
ini terjadi karena kita tidak menghitung fungsi inversnya secara
eksak, melainkan mengambil aproksimasi jari-jari Bumi di sepanjang
lintasan.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Namun, galatnya (*error*) tidaklah besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak bisa berlayar dengan arah (*heading*) yang sama
dari satu tujuan ke tujuan lainnya jika ingin menempuh jalur
terpendek. Bayangkan Anda terbang ke arah timur laut (NE) mulai dari
titik mana pun di Bumi; maka Anda akan berputar spiral menuju kutub
utara. Lingkaran besar (*great circles*) tidak mengikuti arah yang
konstan!


Perhitungan berikut menunjukkan bahwa kita akan meleset jauh dari
tujuan yang sebenarnya jika menggunakan arah yang sama selama
perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita menambahkan sepuluh kali sepersepuluh jarak tersebut,
dengan menggunakan arah (*heading*) menuju Monas yang kita peroleh di
Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya meleset jauh.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, mari kita ambil dua titik di Bumi pada lintang
yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Jalur terpendek dari P1 ke P2 bukanlah lingkaran lintang 30° melainkan
lintasan yang lebih pendek yang dimulai dengan arah 10° lebih ke utara
di P1.


\>sdegprint(esdir(P1,P2))


         79.69°

Namun, jika kita mengikuti pembacaan kompas ini, kita akan berputar
spiral menuju kutub utara! Jadi, kita harus menyesuaikan arah
(*heading*) kita di sepanjang perjalanan. Untuk tujuan kasar, kita
menyesuaikannya setiap 1/10 dari jarak total.


\>p=P1;  dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


         79.69°
         81.67°
         83.71°
         85.78°
         87.89°
         90.00°
         92.12°
         94.22°
         96.29°
         98.33°

Jaraknya juga tidak tepat, karena kita akan menambahkan sedikit galat
(*error*) jika mengikuti arah (*heading*) yang sama terlalu lama.


\>skmprint(esdist(p,P2))


         0.203km

Kita mendapatkan aproksimasi yang baik jika kita menyesuaikan arah
(*heading*) kita setelah setiap 1/100 dari total jarak dari Tugu ke
Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, kita dapat memperoleh urutan posisi GPS di
sepanjang lingkaran besar (*great circle*) menuju Monas dengan fungsi
`navigate`.


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


    S 7°46.998' E 110°21.966'
    S 7°37.422' E 110°0.573'
    S 7°27.829' E 109°39.196'
    S 7°18.219' E 109°17.834'
    S 7°8.592' E 108°56.488'
    S 6°58.948' E 108°35.157'
    S 6°49.289' E 108°13.841'
    S 6°39.614' E 107°52.539'
    S 6°29.924' E 107°31.251'
    S 6°20.219' E 107°9.977'
    S 6°10.500' E 106°48.717'

Kita menulis sebuah fungsi yang memplot Bumi, kedua posisi tersebut,
serta titik-titik posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Semuanya plot baru.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


![images/EMT4Geometry-161.png](images/EMT4Geometry-161.png)

Atau gunakan `plot3d` untuk mendapatkan tampilan *anaglyph* dari plot
tersebut. Ini terlihat sangat bagus dengan kacamata merah/sian
(*red/cyan*).


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/EMT4Geometry-162.png](images/EMT4Geometry-162.png)

\>clg;


# Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan
jarak titik pusat ke titik-titik sudut segi-n tersebut (jari-jari
lingkaran luar segi-n), r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah
* (360/n).

* 
Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n
* dan garis-garis yang melalui pusat dan saling membentuk sudut sebesar
* kelipatan (360/n).

* 
Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

* 
Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik
* pusat.

* 
Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


PARAMETER SEGI-N BERATURAN


\>O = [0, 0];    // Koordinat titik pusat (bisa diubah, misal [2, 3])

\>n = 5;         // Jumlah sisi (coba ubah ke 3, 4, 5, 6, 7, dst.)

\>r = 4;         // Jari-jari lingkaran luar (jarak pusat ke titik sudut)


PERHITUNGAN SUDUT &amp; KOORDINAT TITIK SUDUT


Besar sudut pusat masing-masing sisi dalam radian (360 derajat = 2*pi)


sudutpusat = 2 * pi / n


Menentukan sudut awal (theta0) sesuai petunjuk soal:


\>sudutpusat = 2 \* pi / n;

\>if mod(n, 2) == 1 then theta0 = pi / 2; else theta0 = 0; endif; // Jika n ganjil: salah satu titik sudut berada tepat di atas (90 derajat = pi/2) theta0 = pi / 2;  


Vektor sudut untuk seluruh titik sudut (ditambah sudut awal di akhir
agar segi-n tertutup) 


\>k = 0 : n;

\>theta = theta0 + k \* sudutpusat;


Menghitung koordinat X dan Y titik-titik sudut segi-n


\>X = O[1] + r \* cos(theta);

\>Y = O[2] + r \* sin(theta);


Menggambar Lingkaran Luar dan Segi-n Beraturan


\>batas = r + 1;


1. Lingkaran Luar (Garis Biru Putus-putus)


\>t = linspace(0, 2\*pi, 300);

\>plot2d(O[1] + r\*cos(t), O[2] + r\*sin(t), a=O[1]-batas, b=O[1]+batas, c=O[2]-batas, d=O[2]+batas, color=4, style="--", thickness=1);


2. Segi-n Beraturan (Garis Hitam Tebal)


\>plot2d(X, Y, color=1, thickness=2, add=true);


3. Titik-Titik Sudut &amp; Titik Pusat O (Merah)


\>plot2d(X[1:n], Y[1:n], points=true, color=2, add=true);

\>plot2d(O[1], O[2], points=true, color=2, add=true);


4. Garis bantu dari pusat O ke titik-titik sudut


\>for i = 1 to n; plot2d([O[1], X[i]], [O[2], Y[i]], color=8, style=":", add=true); end;

\>label("O", O[1] + 0.15, O[2] - 0.25);

\>title("Segi-" | n | " Beraturan (r = " | r | ")");

\>insimg;


![images/EMT4Geometry-163.png](images/EMT4Geometry-163.png)

2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan
tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


Diketahui 3 titik:


\>clg;

\>P1 = [-2, 6];

\>P2 = [1, 0];

\>P3 = [4, 12];


Bentuk matriks SPL dari 


$$y = a*x^2 + b*x + c$$\>M = [P1[1]^2, P1[1], 1; ...  
\>   P2[1]^2, P2[1], 1; ...  
\>   P3[1]^2, P3[1], 1];

\>Y = [P1[2]; P2[2]; P3[2]];


Selesaikan SPL untuk mendapatkan [a; b; c]


\>koef = M \\ Y;

\>a = koef[1]; b = koef[2]; c = koef[3];

\>"Persamaan parabola: y = " | a | "x^2 + " | b | "x + " | c


    Persamaan parabola: y = 1x^2 + -1x + 0

Gambar kurva parabola &amp; ketiga titiknya


\>xmin = min([P1[1], P2[1], P3[1]]) - 2;

\>xmax = max([P1[1], P2[1], P3[1]]) + 2;

\>x = linspace(xmin, xmax, 300);

\>y = a\*x^2 + b\*x + c;

\>plot2d(x, y, a=xmin, b=xmax, c=min(y)-2, d=max(y)+2, color=1, thickness=2);

\>plot2d([P1[1], P2[1], P3[1]], [P1[2], P2[2], P3[2]], points=true, color=2, add=true);

\>label("P1", P1[1]+0.15, P1[2]);

\>label("P2", P2[1]+0.15, P2[2]-0.6);

\>label("P3", P3[1]-0.4, P3[2]);

\>title("Parabola y = " | a | "x^2 + " | b | "x + " | c);

\>insimg;


![images/EMT4Geometry-165.png](images/EMT4Geometry-165.png)

3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya,
misalnya A, B, C, D.


   - Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung
(sisinya-sisintya merupakan garis singgung lingkaran yang sama yakni
lingkaran dalam segi-4 tersebut).


   - Suatu segi-4 merupakan segi-4 garis singgung apabila keempat
garis bagi sudutnya bertemu di satu titik.


   - Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar
lingkaran dalamnya.


   - Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis
singgung apabila hasil kali panjang sisi-sisi yang berhadapan sama.


\>A = [0, 0];

\>B = [5, 0];

\>C = [3.6, 5.83609458457]; // Jarak ke B = 6

\>D = [-0.27383287495, 2.98747875229]; // Jarak ke A = 3 dan ke C = 4


Hitung panjang keempat sisi


\>AB = norm(B - A);

\>BC = norm(C - B);

\>CD = norm(D - C);

\>DA = norm(A - D);  

\>"Panjang sisi: AB=" | AB | ", BC=" | BC | ", CD=" | CD | ", DA=" | DA


    Panjang sisi: AB=5, BC=6.00166643525, CD=4.80845019762, DA=3.0000022898

\>"Jumlah sisi berhadapan : AB + CD = " | (AB + CD) | "  vs  BC + DA = " | (BC + DA)


    Jumlah sisi berhadapan : AB + CD = 9.80845019762  vs  BC + DA = 9.00166872505

\>"Hasil kali berhadapan  : AB \* CD = " | (AB \* CD) | "  vs  BC \* DA = " | (BC \* DA)


    Hasil kali berhadapan  : AB * CD = 24.0422509881  vs  BC * DA = 18.0050130484

Vektor satuan arah tiap sisi untuk membentuk garis bagi sudut dalam


\>uAB = (B - A)/AB; uAD = (D - A)/DA;

\>uBA = (A - B)/AB; uBC = (C - B)/BC;

\>uCB = (B - C)/BC; uCD = (D - C)/CD;

\>uDC = (C - D)/CD; uDA = (A - D)/DA;


Vektor arah garis bagi sudut di masing-masing titik sudut


\>bisA = uAB + uAD; bisA = bisA / norm(bisA);

\>bisB = uBA + uBC; bisB = bisB / norm(bisB); 

\>bisC = uCB + uCD; bisC = bisC / norm(bisC);

\>bisD = uDC + uDA; bisD = bisD / norm(bisD);


Cari perpotongan garis bagi A dan B: A + t*bisA = B + s*bisB


\>Mint = [bisA[1], -bisB[1]; bisA[2], -bisB[2]];

\>ts = Mint \\ [B[1] - A[1]; B[2] - A[2]];

\>Ipusat = A + ts[1] \* bisA; // Kandidat pusat lingkaran dalam


Cek jarak I_pusat ke garis bagi C dan D (0 berarti semua bertemu di 1
titik)


\>jarakkebisC = abs((Ipusat[1]-C[1])\*bisC[2] - (Ipusat[2]-C[2])\*bisC[1]);

\>jarakkebisD = abs((Ipusat[1]-D[1])\*bisD[2] - (Ipusat[2]-D[2])\*bisD[1]);

\>syaratjumlah = abs((AB + CD) - (BC + DA));


Gambar segi-4 dan keempat garis bagi sudutnya


\>X = [A[1], B[1], C[1], D[1], A[1]];

\>Y = [A[2], B[2], C[2], D[2], A[2]];

\>plot2d(X, Y, a=-2, b=7, c=-1, d=7, color=1, thickness=2);

\>plot2d(X[1:4], Y[1:4], points=true, color=2, add=true);


Gambar keempat garis bagi sudut dari titik sudut menuju pusat I


\>plot2d([A[1], Ipusat[1]], [A[2], Ipusat[2]], color=8, style="--", add=true);

\>plot2d([B[1], Ipusat[1]], [B[2], Ipusat[2]], color=8, style="--", add=true);

\>plot2d([C[1], Ipusat[1]], [C[2], Ipusat[2]], color=8, style="--", add=true);

\>plot2d([D[1], Ipusat[1]], [D[2], Ipusat[2]], color=8, style="--", add=true);


Cek syarat segi-4 garis singgung &amp; gambar lingkaran dalam


\>rdalam = abs((Ipusat[1]-A[1])\*uAB[2] - (Ipusat[2]-A[2])\*uAB[1]);

\>t = linspace(0, 2\*pi, 300);

\>if (syaratjumlah < 1e-6) && (jarakkebisC < 1e-6) && (jarakkebisD < 1e-6) then "KESIMPULAN: Segi-4 ABCD adalah SEGI-4 GARIS SINGGUNG."; plot2d(Ipusat[1] + rdalam\*cos(t), Ipusat[2] + rdalam\*sin(t), color=4, thickness=2, add=true); plot2d(Ipusat[1], Ipusat[2], points=true, color=4, add=true); label("I", Ipusat[1]+0.15, Ipusat[2]+0.1); else "KESIMPULAN: Segi-4 ABCD BUKAN segi-4 garis singgung."; endif;

\>label("A", A[1]-0.3, A[2]-0.3);

\>label("B", B[1]+0.15, B[2]-0.3);

\>label("C", C[1]+0.15, C[2]+0.1);

\>label("D", D[1]-0.35, D[2]+0.1);

\>title("Segi-4 Garis Singgung & Lingkaran Dalam");

\>insimg();


![images/EMT4Geometry-166.png](images/EMT4Geometry-166.png)

4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang jumlah jarak ke P dan ke Q selalu sama
(konstan).


\>clg;


ELLIPS DENGAN DUA TITIK FOKUS P DAN Q


\>P = [-2, -1]; // Titik fokus pertama

\>Q = [4, 2]; // Titik fokus kedua

\>jumlahjarak = 10; // Konstanta 2a (harus lebih besar dari jarak |PQ|)


Hitung parameter geometris ellips


\>O = (P + Q) / 2; // Titik pusat ellips

\>c = norm(Q - P) / 2; // Jarak pusat ke masing-masing fokus

\>a = jumlahjarak / 2; // Sumbu semi-mayor

\>if a <= c then "Error: Jumlah jarak harus lebih besar daripada jarak antar fokus!"; else b = sqrt(a^2 - c^2); sudut = atan2(Q[2] - P[2], Q[1] - P[1]); t = linspace(0, 2\*pi, 400); x1 = a \* cos(t); y1 = b \* sin(t); X = O[1] + x1 \* cos(sudut) - y1 \* sin(sudut); Y = O[2] + x1 \* sin(sudut) + y1 \* cos(sudut); Tuji = [X[60], Y[60]]; cek = norm(Tuji - P) + norm(Tuji - Q); "Verifikasi |TP| + |TQ| = " | cek; batas = a + 2; plot2d(X, Y, a=O[1]-batas, b=O[1]+batas, c=O[2]-batas, d=O[2]+batas, color=1, thickness=2); plot2d([P[1], Q[1]], [P[2], Q[2]], points=true, color=2, add=true); plot2d([P[1], Tuji[1], Q[1]], [P[2], Tuji[2], Q[2]], color=4, style="--", add=true); plot2d(Tuji[1], Tuji[2], points=true, color=4, add=true); label("P", P[1]-0.3, P[2]-0.4); label("Q", Q[1]+0.2, Q[2]+0.1); label("T", Tuji[1], Tuji[2]+0.25); title("Ellips dengan Fokus P & Q (|TP| + |TQ| = " | jumlahjarak | ")"); insimg(); endif;


![images/EMT4Geometry-167.png](images/EMT4Geometry-167.png)

5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang selisih jarak ke P dan ke Q selalu sama
(konstan).


\>clg;


HIPERBOLA DENGAN DUA TITIK FOKUS P DAN Q


\>P = [-3, -1]; // Titik fokus pertama

\>Q = [3, 2]; // Titik fokus kedua

\>selisihjarak = 4; // Konstanta 2a (harus memenuhi 0 < 2a < |PQ|)


Hitung parameter geometris hiperbola


\>O = (P + Q) / 2; // Titik pusat hiperbola

\>c = norm(Q - P) / 2; // Jarak pusat ke masing-masing fokus

\>a = selisihjarak / 2; // Sumbu semi-transversal

\>if (a <= 0) || (a \>= c) then "Error: Selisih jarak harus di antara 0 dan jarak antar fokus!"; else b = sqrt(c^2 - a^2); sudut = atan2(Q[2] - P[2], Q[1] - P[1]); t = linspace(-1.6, 1.6, 300); x1 = a \* cosh(t); y1 = b \* sinh(t); X1 = O[1] + x1 \* cos(sudut) - y1 \* sin(sudut); Y1 = O[2] + x1 \* sin(sudut) + y1 \* cos(sudut); x2 = -a \* cosh(t); y2 = b \* sinh(t); X2 = O[1] + x2 \* cos(sudut) - y2 \* sin(sudut); Y2 = O[2] + x2 \* sin(sudut) + y2 \* cos(sudut); Tuji = [X1[210], Y1[210]]; cek = abs(norm(Tuji - P) - norm(Tuji - Q)); "Verifikasi ||TP| - |TQ|| = " | cek; batas = c + 4; plot2d(X1, Y1, a=O[1]-batas, b=O[1]+batas, c=O[2]-batas, d=O[2]+batas, color=1, thickness=2); plot2d(X2, Y2, color=1, thickness=2, add=true); plot2d([P[1], Q[1]], [P[2], Q[2]], points=true, color=2, add=true); plot2d([P[1], Tuji[1], Q[1]], [P[2], Tuji[2], Q[2]], color=4, style="--", add=true); plot2d(Tuji[1], Tuji[2], points=true, color=4, add=true); label("P", P[1]-0.4, P[2]-0.4); label("Q", Q[1]+0.2, Q[2]-0.4); label("T", Tuji[1]+0.2, Tuji[2]); title("Hiperbola dengan Fokus P & Q (||TP| - |TQ|| = " | selisihjarak | ")"); insimg(); endif;


![images/EMT4Geometry-168.png](images/EMT4Geometry-168.png)

