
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
Membuat Toolbar

Tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:

* Tambahkan CSS pada file app.component.css dengan kode berikut ini:

<img width="523" alt="11" src="https://user-images.githubusercontent.com/62318676/78873117-871f6c80-7a74-11ea-8265-385a0afe81c7.PNG">

* Tambahkan modul komponen Button pada app.module.ts
<img width="425" alt="12" src="https://user-images.githubusercontent.com/62318676/78873118-88509980-7a74-11ea-8602-b2709817abb7.PNG">

* Tambahkan button pada app.component.html didalam Toolbar
<img width="385" alt="13" src="https://user-images.githubusercontent.com/62318676/78873124-88e93000-7a74-11ea-83d8-35c3d44a6ce8.PNG">

