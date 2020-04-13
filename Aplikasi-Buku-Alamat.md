
***
Membuat Project Baru Angular Buku-Alamat

***


Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs. Jika menggunakan Windows perintahnya berikut:
* ng new buku-alamat

***
Dari perintah tersebut akan menghasilkan output:
* Would you like to add Angular routing? (y/N).
Maka  ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.

![01](https://user-images.githubusercontent.com/62318676/78795261-02364380-79df-11ea-9267-e0463d0f9307.png) 

![02](https://user-images.githubusercontent.com/62318676/78795267-04000700-79df-11ea-81a9-c49179f1ac89.png)

Perintah ng new buku-alamat akan menghasilkan folder baru bernama **buku-alamat**.
<img width="394" alt="03" src="https://user-images.githubusercontent.com/62318676/78795272-04989d80-79df-11ea-8e97-7ed99bade12e.PNG">

Menerapkan Template dalam Aplikasi

**Memasang beberapa komponen UI kedalam aplikasi**

Memasukkan modul komponen Material Desain kedalam modul app.module.ts. Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:

<img width="529" alt="09" src="https://user-images.githubusercontent.com/62318676/78869508-e67a7e00-7a6e-11ea-9e7d-b42ce09043de.PNG">

Memasukkan komponen desain pada app.component.html :

<img width="331" alt="10" src="https://user-images.githubusercontent.com/62318676/78869509-e7abab00-7a6e-11ea-976a-5e1d4f50c9ff.PNG">

 

***

Kemudian buka cmd baru, lalu masuk ke dalam folder yang sudah kita buat tadi dengan menuliskan perintah cd alamat-buku , Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut:

![04](https://user-images.githubusercontent.com/62318676/78795247-fcd8f900-79de-11ea-9de8-71e7387353b9.png)

Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut:

![05](https://user-images.githubusercontent.com/62318676/78796844-17ac6d00-79e1-11ea-98b9-59c48a44c38f.png)
 
Berikut outputnya :

<img width="535" alt="isi folder" src="https://user-images.githubusercontent.com/62318676/78795258-019dad00-79df-11ea-91d5-a7a4f5063f66.PNG">

***

Kemudian, memasang template untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:
* ng add @angular/material

kemudian pilih sesuai dengan yang kita inginkan
![06](https://user-images.githubusercontent.com/62318676/78795254-006c8000-79df-11ea-9742-6bd4a3ef058d.png)
***

**Memasang Template**
Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:

* ng add @angular/material
<img width="313" alt="07" src="https://user-images.githubusercontent.com/62318676/78869504-e4b0ba80-7a6e-11ea-90f9-6d6caf142a45.PNG">

MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi.

<img width="341" alt="08" src="https://user-images.githubusercontent.com/62318676/78869506-e5e1e780-7a6e-11ea-95b4-04f9627615a7.PNG">

***

Membuat Desain UI

Desain User Interface (UI) yang akan kita buat adalah seperti pada gambar berikut:

<img width="960" alt="ui" src="https://user-images.githubusercontent.com/62318676/78900714-6f121200-7aa1-11ea-9b14-a0b9331e56d1.PNG">

***

Membuat Toolbar

Tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:

* Tambahkan CSS pada file app.component.css dengan kode berikut ini:

<img width="523" alt="11" src="https://user-images.githubusercontent.com/62318676/78873117-871f6c80-7a74-11ea-8265-385a0afe81c7.PNG">

* Tambahkan modul komponen Button pada app.module.ts
<img width="425" alt="12" src="https://user-images.githubusercontent.com/62318676/78873118-88509980-7a74-11ea-8602-b2709817abb7.PNG">

* Tambahkan button pada app.component.html didalam Toolbar
<img width="385" alt="13" src="https://user-images.githubusercontent.com/62318676/78873124-88e93000-7a74-11ea-83d8-35c3d44a6ce8.PNG">

**Membuat Card Daftar Alamat**
* Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
<img width="404" alt="14" src="https://user-images.githubusercontent.com/62318676/78901114-10996380-7aa2-11ea-9d08-c03ed1941bcc.PNG">

* Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets.
<img width="447" alt="15" src="https://user-images.githubusercontent.com/62318676/78901119-11ca9080-7aa2-11ea-85e2-2c0049269498.PNG">

* Menambahkan CSS pada app.component.css.
<img width="500" alt="16" src="https://user-images.githubusercontent.com/62318676/78901121-142cea80-7aa2-11ea-9e22-02fd1502d319.PNG">


***

**Membuat List Menu**
<img width="874" alt="17" src="https://user-images.githubusercontent.com/62318676/78901569-b4830f00-7aa2-11ea-98e6-9cbc905882d5.PNG">


* Pada app.module.ts :
<img width="384" alt="18" src="https://user-images.githubusercontent.com/62318676/78901402-7be33580-7aa2-11ea-957a-ce5eec8ac09b.PNG">

* Pada app.component.html:
<img width="470" alt="19" src="https://user-images.githubusercontent.com/62318676/78901404-7c7bcc00-7aa2-11ea-8819-cc5b547aea77.PNG">


***
Dialog Penambahan Alamat

<img width="948" alt="20" src="https://user-images.githubusercontent.com/62318676/78903069-d9788180-7aa4-11ea-96d2-02647805367c.PNG">

Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut:


Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts

<img width="528" alt="21" src="https://user-images.githubusercontent.com/62318676/78903076-db424500-7aa4-11ea-9795-e4bc7cb79dca.PNG">


Membuat Component baru untuk membuat desain dialog seperti berikut:

<img width="425" alt="22" src="https://user-images.githubusercontent.com/62318676/78903079-dbdadb80-7aa4-11ea-9bf4-f029b31ae302.PNG">


Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:

<img width="528" alt="23" src="https://user-images.githubusercontent.com/62318676/78903082-dd0c0880-7aa4-11ea-86c6-a63502de8f4c.PNG">

Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.

<img width="467" alt="24" src="https://user-images.githubusercontent.com/62318676/78903088-dd0c0880-7aa4-11ea-8209-16a9ee668f28.PNG">

Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:

<img width="335" alt="25" src="https://user-images.githubusercontent.com/62318676/78903054-d4b3cd80-7aa4-11ea-9a49-07362c5298cc.PNG">

<img width="556" alt="25b" src="https://user-images.githubusercontent.com/62318676/78903059-d67d9100-7aa4-11ea-945c-b4d67f51380e.PNG">

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.

<img width="537" alt="26" src="https://user-images.githubusercontent.com/62318676/78903061-d7162780-7aa4-11ea-9c6e-c01bb72c053a.PNG">

Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar:

<img width="479" alt="27" src="https://user-images.githubusercontent.com/62318676/78903064-d8475480-7aa4-11ea-87e3-c87bbfa66eae.PNG">


***
Dialog Detail Alamat

<img width="960" alt="28" src="https://user-images.githubusercontent.com/62318676/78905211-d6cb5b80-7aa7-11ea-8713-05daa748488c.PNG">

Komponen baru dengan menuliskan perintah berikut ini pada terminal.

<img width="414" alt="29" src="https://user-images.githubusercontent.com/62318676/78905304-fa8ea180-7aa7-11ea-9b80-ca76c7581d09.PNG">

Tambahkan kode HTML berikut ini pada detail-alamat.component.html:

<img width="419" alt="30" src="https://user-images.githubusercontent.com/62318676/78905382-172ad980-7aa8-11ea-8c63-cc70d1ca981f.PNG">

Komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts.Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.

<img width="502" alt="31" src="https://user-images.githubusercontent.com/62318676/78905458-388bc580-7aa8-11ea-9af5-3d063e0940ec.PNG">

Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

<img width="477" alt="32" src="https://user-images.githubusercontent.com/62318676/78905462-3a558900-7aa8-11ea-8b23-3e87a30279cd.PNG">


***

Membuat Dialog Konfirmasi Hapus Data

<img width="960" alt="33" src="https://user-images.githubusercontent.com/62318676/78906242-4b52ca00-7aa9-11ea-8d28-a6790c5fe9f6.PNG">

Membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.

<img width="449" alt="serve" src="https://user-images.githubusercontent.com/62318676/78906301-6291b780-7aa9-11ea-91ad-2de6d27f8f77.PNG">

Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.


<img width="563" alt="34" src="https://user-images.githubusercontent.com/62318676/78906410-7fc68600-7aa9-11ea-8bab-4a157bee2fe4.PNG">

Menambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html

<img width="549" alt="35" src="https://user-images.githubusercontent.com/62318676/78906414-80f7b300-7aa9-11ea-81d3-24183abdeaf7.PNG">

Menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

<img width="492" alt="36" src="https://user-images.githubusercontent.com/62318676/78906418-81904980-7aa9-11ea-8a26-fc43b1358efd.PNG">


***
Membuat API menggunakan Codeigniter
* Instalasi Codeigniter
Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.

<img width="521" alt="38" src="https://user-images.githubusercontent.com/62318676/78992067-a4336880-7b64-11ea-8003-3504b16fa3fb.PNG">

Pastikan isinya seperti gambar di bawah:

<img width="529" alt="39" src="https://user-images.githubusercontent.com/62318676/78992072-a5fd2c00-7b64-11ea-925b-ec43407ee97d.PNG">

* Mengatur Koneksi HTTP Angular
Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:

<img width="539" alt="40" src="https://user-images.githubusercontent.com/62318676/78992288-14da8500-7b65-11ea-91dd-57e38354c782.PNG">

Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.

<img width="355" alt="41" src="https://user-images.githubusercontent.com/62318676/78992292-160bb200-7b65-11ea-8a72-dee165c1bf19.PNG">

Tuliskan kode berikut ini pada file api.service.ts.


<img width="452" alt="42" src="https://user-images.githubusercontent.com/62318676/78992276-1146fe00-7b65-11ea-91ae-74dd1b20be51.PNG">

Membuat fungsi pada api.service.ts. Perhatikan kode berikut:

<img width="478" alt="43" src="https://user-images.githubusercontent.com/62318676/78994137-92a08f80-7b69-11ea-91f9-a9130cd9666d.PNG">

Memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.

<img width="501" alt="44" src="https://user-images.githubusercontent.com/62318676/78994139-946a5300-7b69-11ea-982a-a5e6cc29da36.PNG">

Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:

![45](https://user-images.githubusercontent.com/62318676/78994148-98967080-7b69-11ea-9ce6-bb8f5796a35f.jpg)

***
Menampilkan Data Server

Menyediakan Data pada API

Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.

![php](https://user-images.githubusercontent.com/62318676/79032539-8f40ee80-7bd1-11ea-9622-3a7251a254d4.png)

Membuat data sample dengan mengeksekusi kode sql berikut ini:

 INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');

Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

<img width="447" alt="51" src="https://user-images.githubusercontent.com/62318676/79032642-476e9700-7bd2-11ea-8ac9-637a86eae269.PNG">

Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

<img width="456" alt="52a" src="https://user-images.githubusercontent.com/62318676/79032645-489fc400-7bd2-11ea-9e8f-d4e48a1be46a.PNG">

<img width="494" alt="52b" src="https://user-images.githubusercontent.com/62318676/79032646-49d0f100-7bd2-11ea-8867-51d35f6ed730.PNG">

***
Menampilkan Data pada Aplikasi Angular

Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:

<img width="545" alt="53" src="https://user-images.githubusercontent.com/62318676/79032712-da0f3600-7bd2-11ea-9be7-f3977233e6d3.PNG">

kedua, Update file app.component.ts.

<img width="512" alt="54" src="https://user-images.githubusercontent.com/62318676/79032713-db406300-7bd2-11ea-89f1-e34c14b076dc.PNG">

Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.

![55](https://user-images.githubusercontent.com/62318676/79032758-33776500-7bd3-11ea-8745-64afececf869.png)

![56](https://user-images.githubusercontent.com/62318676/79032770-468a3500-7bd3-11ea-88c9-9ebad5482030.png)

Update file app.component.html sehingga seperti pada kode berikut:

<img width="520" alt="57" src="https://user-images.githubusercontent.com/62318676/79032875-fd86b080-7bd3-11ea-9485-6bfcd02f5f12.PNG">

Melakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.

<img width="960" alt="ui" src="https://user-images.githubusercontent.com/62318676/79032894-1db66f80-7bd4-11ea-8fb6-a6b1b30b93e2.PNG">


***
Menambahkan Data Baru

Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:

<img width="462" alt="46" src="https://user-images.githubusercontent.com/62318676/79033186-40e21e80-7bd6-11ea-9f6a-a1bf59278135.PNG">

Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:

<img width="428" alt="47" src="https://user-images.githubusercontent.com/62318676/79033188-42134b80-7bd6-11ea-91ef-555445ed245e.PNG">

Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:

<img width="501" alt="48a" src="https://user-images.githubusercontent.com/62318676/79033189-43dd0f00-7bd6-11ea-838f-cb2d1030b17f.PNG">

<img width="555" alt="48b" src="https://user-images.githubusercontent.com/62318676/79033190-4475a580-7bd6-11ea-8df9-0090960f2fc7.PNG">

Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:

<img width="460" alt="49" src="https://user-images.githubusercontent.com/62318676/79033215-a0402e80-7bd6-11ea-9cde-2c83bb3f187e.PNG">

Membuat List Daftar Alamat Otomatis Diperbarui

<img width="500" alt="50" src="https://user-images.githubusercontent.com/62318676/79033216-a0d8c500-7bd6-11ea-8243-acb9add49ae4.PNG">

***

Menampilkan Data

Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.

<img width="528" alt="16 1" src="https://user-images.githubusercontent.com/62318676/79033260-16dd2c00-7bd7-11ea-8e27-2134defdfaed.PNG">

Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut:

<img width="545" alt="16 2" src="https://user-images.githubusercontent.com/62318676/79033262-18a6ef80-7bd7-11ea-8cef-21661cd30d8b.PNG">

Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:

<img width="534" alt="16 3" src="https://user-images.githubusercontent.com/62318676/79033264-19d81c80-7bd7-11ea-902b-88213368a741.PNG">

Keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:

<img width="516" alt="16 4" src="https://user-images.githubusercontent.com/62318676/79033265-1b094980-7bd7-11ea-87c2-2e53e0aea0d8.PNG">

***
 Memperbarui Data

Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).

<img width="514" alt="17 1" src="https://user-images.githubusercontent.com/62318676/79033353-c9ad8a00-7bd7-11ea-83bb-00c24130937e.PNG">

Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:

<img width="527" alt="17 2" src="https://user-images.githubusercontent.com/62318676/79033355-cadeb700-7bd7-11ea-8b95-3e9b6217fbc5.PNG">

Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:

<img width="554" alt="17 3 1" src="https://user-images.githubusercontent.com/62318676/79033357-cb774d80-7bd7-11ea-8fdc-5bd1b26bb4bd.PNG">

<img width="459" alt="17 3 2" src="https://user-images.githubusercontent.com/62318676/79033358-cc0fe400-7bd7-11ea-9637-f10a51a0be2e.PNG">

Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:

<img width="480" alt="17 4" src="https://user-images.githubusercontent.com/62318676/79033352-c87c5d00-7bd7-11ea-85b6-28e243dbd1f0.PNG">

***
Menghapus Data

melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:

<img width="483" alt="18 1" src="https://user-images.githubusercontent.com/62318676/79033434-83a4f600-7bd8-11ea-844f-42df7d995cef.PNG">

Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.

<img width="542" alt="18 2" src="https://user-images.githubusercontent.com/62318676/79033435-856eb980-7bd8-11ea-9d75-ca1df0c7e52d.PNG">

***
Mendistribusikan Aplikasi ke Website

Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:

<img width="303" alt="19 2" src="https://user-images.githubusercontent.com/62318676/79033533-19408580-7bd9-11ea-958a-fabd8e355951.PNG">

Perintah tersebut akan menciptakan folder dist pada proyek Angular.

<img width="532" alt="19 1" src="https://user-images.githubusercontent.com/62318676/79103355-99601a00-7d96-11ea-8fab-71ca63690b1e.PNG">

***


***
Problem pada saar pengerjaan tugas :
1. Pada saat pembuatan folder detail-alamat terjadi kesalahan sehingga harus delete folder tersebut dan ulang dari folder sebelumnya.
2. Pada saat menampilkan Status "OK" pada Network  dan di perbaiki pada file Api.php, dan di tambah-data.componen.ts