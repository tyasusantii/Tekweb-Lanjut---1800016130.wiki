TIA SUSANTI 1800016130 / TEKWEB LANJUT C / KELAS PRAKTIKUM TEKWEB LANJUT C

Langkah-langkah pengerjaan : APLIKASI BUKU ALAMAT

1. Langkah pertama kita harus memastikan sudah menginstal Angular pada node js

2. Kemudian, klik Windows dengan CTRL+R dan akan muncul Open cmd klik OK

![image](https://user-images.githubusercontent.com/62322069/79251217-103a0780-7eaa-11ea-9721-7a8da945f957.png)

3. Selanjutnya, ketik perintah ng new buku-alamat untuk menghasilkan folder baru bernama buku-alamat

![image](https://user-images.githubusercontent.com/62322069/79251954-167cb380-7eab-11ea-992c-4f01bafb607f.png)

4. Lalu, perintah ng new buku-alamat tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Maka ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman

![image](https://user-images.githubusercontent.com/62322069/79294401-4c985280-7f00-11ea-806a-9a58abf3aacc.png)

4. Lalu, akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS

![image](https://user-images.githubusercontent.com/62322069/79295119-1bb91d00-7f02-11ea-8d5d-beacf19949b9.png)

5. Setelah itu, hasil dari Which stylesheet format would you like to use?. Dan memilih CSS  maka seperti gambar berikut

![image](https://user-images.githubusercontent.com/62322069/79295268-7d798700-7f02-11ea-83d8-064dc652a7d2.png)

![image](https://user-images.githubusercontent.com/62322069/79301778-a276f580-7f14-11ea-9199-0ba58039296f.png)

6. Lalu, arahkan terminal ke folder yang telah dibuat tadi dengan perintah cd buku-alamat

![image](https://user-images.githubusercontent.com/62322069/79301984-24ffb500-7f15-11ea-94bb-972971b3f388.png)

7. Dan, ketikkan perintah ng serve tunggu hingga muncul "compiled successfully"

![image](https://user-images.githubusercontent.com/62322069/79302080-7d36b700-7f15-11ea-9bcf-2f5605ba3fc3.png)

8. Tanda proses ini berhasil adalah munculnya informasi "Compiled successfully"

![image](https://user-images.githubusercontent.com/62322069/79302100-8a53a600-7f15-11ea-8300-25922c8f68ab.png)

9. Setelah itu, buka browser dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200

![image](https://user-images.githubusercontent.com/62322069/79302185-d1da3200-7f15-11ea-80e5-6b4881e3cc4f.png)

10. Selanjutnya, pastikan terminal sudah mengarah pada folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan

![image](https://user-images.githubusercontent.com/62322069/79302617-15816b80-7f17-11ea-8641-ef8aa5b6f044.png)

11. Lalu, ketik ng @angular/material di cmd seperti gambar berikut

![image](https://user-images.githubusercontent.com/62322069/79303210-89704380-7f18-11ea-8de1-1be06dd3450d.png)

12. Setelah itu, pilih indigo/pink dan enter

![image](https://user-images.githubusercontent.com/62322069/79303402-056a8b80-7f19-11ea-9a4c-8bc3815a8897.png)

13. Buka aplikasi sublime

![image](https://user-images.githubusercontent.com/62322069/79304453-95a9d000-7f1b-11ea-907a-94539087c7e7.png)

14. Dan open file app.module.ts untuk memasukkan modul komponen Material Desain kedalam modul

![image](https://user-images.githubusercontent.com/62322069/79410009-7b2e3000-7fc9-11ea-9de8-b4a190011440.png)

15. Buka file app.component.html untuk memasukkan komponen desain pada file tersebut

![image](https://user-images.githubusercontent.com/62322069/79410081-a9ac0b00-7fc9-11ea-9604-63f8dfc3f5f4.png)

16. Lalu, buka app.component.css untuk menambahkan css

![image](https://user-images.githubusercontent.com/62322069/79410180-e5df6b80-7fc9-11ea-97bc-06099370de09.png)

17. Setelah itu, ketikkan button pada app.module.ts untuk menambahkan komponen button

![image](https://user-images.githubusercontent.com/62322069/79410257-12938300-7fca-11ea-9464-28e30882048e.png)

18. Kemudian, buka app.component.html untuk menambahkan button didalam toolbar

![image](https://user-images.githubusercontent.com/62322069/79410329-41a9f480-7fca-11ea-9b85-2cccc07f7a7c.png)

19. Selanjutnya, ke app.module.ts untuk menambahkan card, list, dan icon

![image](https://user-images.githubusercontent.com/62322069/79410386-75851a00-7fca-11ea-8b08-a72f49781334.png)

20. Lalu, desain card di bagian app.component.html dan masukkan gambar di src/assets jangan lupa sesuaikan alamatnya, dan tambahkan gambar dengan nama avatar.png

![image](https://user-images.githubusercontent.com/62322069/79410464-b2511100-7fca-11ea-91f7-7eed8e0905b0.png)

21. Tambahkan lagi css pada bagian app.component.css

![image](https://user-images.githubusercontent.com/62322069/79410586-0e1b9a00-7fcb-11ea-847f-4fb1fd21be65.png)

22. Langkah selanjutnya yaitu membuat list menu dengan menambahkan kode pada app.module.ts dan pada app.component.html, dengan kode yang berbeda

![image](https://user-images.githubusercontent.com/62322069/79410667-44f1b000-7fcb-11ea-9dc1-c3c1bfdc056c.png)

![image](https://user-images.githubusercontent.com/62322069/79410699-55a22600-7fcb-11ea-9926-f38cd525e026.png)

23. Kemudian, pada file app.module.ts tambahkan modul MatDialog, MatFormField, dan MatInput

![image](https://user-images.githubusercontent.com/62322069/79411456-12e14d80-7fcd-11ea-9714-ce44315d1f5f.png)

24. Setelah itu, kembali ke cmd untuk menambahkan komponent baru dengan perintah "ng generate" component tambah-alamat dan akan menambahkan komponen baru yang secara otomatis, maka secara otomatis akan menambahkan kode baru pada app.module.ts

25. Tambahkan komponen pada atribut entryComponents yang ada pada app.module.ts

26. Setelah itu, buka file tambah-alamat.component.html dan membuat kode html

![image](https://user-images.githubusercontent.com/62322069/79411621-77041180-7fcd-11ea-8715-6585aa28447d.png)

27. Lalu buka app.componenet.ts untuk menambahkan kode untuk menampilkan dialog

![image](https://user-images.githubusercontent.com/62322069/79411726-cd715000-7fcd-11ea-931a-3b0735a3c969.png)

28. Dan, tambahkan perintah "click" pada app.component.html

![image](https://user-images.githubusercontent.com/62322069/79411827-0e696480-7fce-11ea-9da9-5c016a528098.png)

29. Kemudian, kembali ke cmd dan ketikkan perintah ng generate component detail-alamat

30. Selanjutnya, buka file detail-alamat.component.html di sublime dan mengetikkan kode html

![image](https://user-images.githubusercontent.com/62322069/79413736-f516e700-7fd2-11ea-919b-5199030767b1.png)

31. Setelah itu, ke app.module.ts dan tambahkkan detailAlamatComponent pada entryComponenets

![image](https://user-images.githubusercontent.com/62322069/79412024-9fd8d680-7fce-11ea-8103-fc414c382b10.png)

32. Lalu, tambahkan tombol detail pada list menu yang ada di app.component.html

![image](https://user-images.githubusercontent.com/62322069/79412121-e7f7f900-7fce-11ea-8be6-265845ceaf60.png)

33. Kembali ke cmd dan mengetikkan perintah "ng g c dialog-konfirmasi"

34. Buka file app.module.ts dan pada entryComponent tambahkan atributDialogKonfirmasi, lalu import DialogKonfirmasiComponent pada app.component.ts, dan tambahkan fungsi untuk menampilkan dialog

![image](https://user-images.githubusercontent.com/62322069/79412308-576de880-7fcf-11ea-843a-1806fd897c6f.png)

![image](https://user-images.githubusercontent.com/62322069/79412436-b5023500-7fcf-11ea-99ce-af5eac971e46.png)

35. Selanjutnya, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html

36. Dan pada dialog-konfirmasi.ts tambahkan fungsi konfirmasi()

![image](https://user-images.githubusercontent.com/62322069/79412586-0f02fa80-7fd0-11ea-97e3-36d62dbd83a5.png)

37. Langkah selanjutnya jalankan apache dan mysql pada xampp, lalu pindahkan file aplikasi yang telah di download pada folder htdocs yang di xampp dan jangan lupa untuk di ekstrak kemudian rename menjadi rest-api

![image](https://user-images.githubusercontent.com/62322069/79407833-23d99100-7fc4-11ea-8a5f-686350f864ea.png)

38. Pasang http pada app.module.ts

![image](https://user-images.githubusercontent.com/62322069/79409773-ef1c0880-7fc8-11ea-845c-73f476d7b2fa.png)

39. Lalu, ke cmd dan ketikan perintah ng g service api

![image](https://user-images.githubusercontent.com/62322069/79408005-82067400-7fc4-11ea-8d9e-caaa077d9fc4.png)

40. Tuliskan kode dan fungsi pada api.service.ts

![image](https://user-images.githubusercontent.com/62322069/79409012-fb9f6180-7fc6-11ea-88da-6e853b3156c6.png)

![image](https://user-images.githubusercontent.com/62322069/79409238-9ef07680-7fc7-11ea-8e9a-5ff1f084a45d.png)

41. Setelah itu tambahkan kode pada file app.component.ts

![image](https://user-images.githubusercontent.com/62322069/79409403-16260a80-7fc8-11ea-9473-bd483d1daa4d.png)

42. Untuk mengecek status rest-api ketikkan http://localhost/rest-api/index.php/api/status , jika sudah terhubung maka akan ada output "ok"

43. Langkah selanjutnya yaitu buka pada browser dengan mengetik alamat localhost/phpmyadmin untuk membuat database dengan nama buku-alamat, lalu membuat table dengan nama table alamat dengan kolom yang berisikan (id, nama, hp, email, alamat, kota, propinsi, dan kode pos)

![image](https://user-images.githubusercontent.com/62322069/79412767-7de05380-7fd0-11ea-9442-e847793407d3.png)

44. Lalu, ke bagian sql dan ketikkan INSERT INTO alamat (id, nama, hp, email, alamat, kota, propinsi,kodepos) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');

![image](https://user-images.githubusercontent.com/62322069/79412926-cdbf1a80-7fd0-11ea-91a1-6f052a907423.png)

45. Setelah itu, buka file database.php di sublime dan pada atribut database isikan dengan buku_alamat

![image](https://user-images.githubusercontent.com/62322069/79413060-255d8600-7fd1-11ea-883f-0691c28f5667.png)

46. Selanjutnya, ubah kode pada api.service.ts, app.component.ts, dan app.component.html, dengan kode yang berbeda

47. Dan, menambahkan data baru dimulai dengan sesuaikan kode pada api.service.ts, tambah-alamat.component.html dan tambah-alamat.component.ts

48. Lalu, buka app.module.ts dan tambahkan form

![image](https://user-images.githubusercontent.com/62322069/79413174-6ce41200-7fd1-11ea-93ad-ee6124f81d1d.png)

49. Buka file app.component.ts dan sesuaikan kode untuk membuat data secara otomatis diperbarui ketika terdapat pembaharuan

![image](https://user-images.githubusercontent.com/62322069/79413275-acaaf980-7fd1-11ea-8a9b-062862a4c949.png)

50. Kemudian, pada file app.component.html sesuaiakan trigger pada tombol yang membuka dialog detail, dan buka app.component.ts, detail-alamat.component.ts, dan detail-alamat.componenet.html untuk menyesuaikan kode

51. Buka file app.component.html dan tambahkan parameter item pada edit alamat, dan item.id pada konfirmasi hapus

![image](https://user-images.githubusercontent.com/62322069/79413468-31961300-7fd2-11ea-8dad-e88974a2610e.png)

52. Selanjutnya, adalah menyesuaikan kode pada app.component.ts dan tambah-alamat component.ts

53. Setelah itu, membuat fungsi penghapusan data yang pertama perlu memodifikasi kode pada app.component.ts

![image](https://user-images.githubusercontent.com/62322069/79413594-8f2a5f80-7fd2-11ea-9f56-66a4baf982cd.png)

![image](https://user-images.githubusercontent.com/62322069/79413608-9a7d8b00-7fd2-11ea-8ef5-d8c5d0e19094.png)

- Dan berikut adalah hasil dari setiap coding:

APP.MODULE.TS

![image](https://user-images.githubusercontent.com/62322069/79309708-f093f500-7f24-11ea-89fe-85b5ed309a3b.png)

![image](https://user-images.githubusercontent.com/62322069/79310021-73b54b00-7f25-11ea-843d-54a182249e0d.png)

APP.COMPONENT.HTML

![image](https://user-images.githubusercontent.com/62322069/79310157-a95a3400-7f25-11ea-92e6-49604cbb7abc.png)

APP.COMPONENT.TS

![image](https://user-images.githubusercontent.com/62322069/79311050-102c1d00-7f27-11ea-92ea-4638e7cbef9c.png)

![image](https://user-images.githubusercontent.com/62322069/79311263-5e412080-7f27-11ea-979f-7861871ea6a8.png)

APP.COMPONENT.CSS

![image](https://user-images.githubusercontent.com/62322069/79311412-97799080-7f27-11ea-9a62-09861a5d03b7.png)

TAMBAH-ALAMAT.COMPONENT.HTML

![image](https://user-images.githubusercontent.com/62322069/79311623-ec1d0b80-7f27-11ea-8549-4c187d277329.png)

TAMBAH-ALAMAT.COMPONENT.TS

![image](https://user-images.githubusercontent.com/62322069/79311825-2f777a00-7f28-11ea-8c38-2a3bbbb9ebfb.png)

DETAIL-ALAMAT.COMPONENT.HTML

![image](https://user-images.githubusercontent.com/62322069/79311942-5e8deb80-7f28-11ea-86c3-3fd2a732e914.png)

DETAIL-ALAMAT.COMPONENT.TS

![image](https://user-images.githubusercontent.com/62322069/79312204-be849200-7f28-11ea-969c-0e5f6e599bb4.png)

DIALOG-KONFIRMASI.COMPONENT.HTML

![image](https://user-images.githubusercontent.com/62322069/79312378-fee41000-7f28-11ea-9f26-8dc01ab67e08.png)

DIALOG-KONFIRMASI.COMPONENT.TS

![image](https://user-images.githubusercontent.com/62322069/79312514-33f06280-7f29-11ea-97f1-30a9e6af2c98.png)

API.SERVICE.TS

![image](https://user-images.githubusercontent.com/62322069/79312655-67cb8800-7f29-11ea-8729-4d80e984d16a.png)

DATABASE.PHP

![image](https://user-images.githubusercontent.com/62322069/79343403-8c8b2400-7f58-11ea-8d6c-2b8c0f08e613.png)

Berikut adalah Hasil Pengerjaan

![image](https://user-images.githubusercontent.com/62322069/79315478-32c13480-7f2d-11ea-9599-85a3f62bd692.png)

![image](https://user-images.githubusercontent.com/62322069/79315602-5dab8880-7f2d-11ea-9e49-abf4b2d67b6a.png)

![image](https://user-images.githubusercontent.com/62322069/79315693-83d12880-7f2d-11ea-88ce-66cdeec03892.png)

![image](https://user-images.githubusercontent.com/62322069/79315784-a6634180-7f2d-11ea-93e7-2bcf76121384.png)

![image](https://user-images.githubusercontent.com/62322069/79315887-d01c6880-7f2d-11ea-85c2-bcf187d0599a.png)

![image](https://user-images.githubusercontent.com/62322069/79316015-f5a97200-7f2d-11ea-847d-18673f48f997.png)


MENDISTRIBUSIKAN APLIKASI KE WEBSITE

1. Pertama, ke cmd dan ketikkan peritan ng build --base-href ./

![image](https://user-images.githubusercontent.com/62322069/79316344-651f6180-7f2e-11ea-8d03-b8bf661f727f.png)

2. Selanjutnya, akan terbuat folder dist pada folder buku-alamat tadi

3. Kemudian, Pindahkan isi folder tersebut pada folder htdocs pada Xampp, dan rename dengan buku-alamat

4. Lalu, akses melalui browser dengan mengetikkan localhost/buku-alamat

berikut adalah hasilnya :

![image](https://user-images.githubusercontent.com/62322069/79316664-d3fcba80-7f2e-11ea-9ceb-d2240f732db8.png)














