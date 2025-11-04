# kanzii
tugas array

Navigation Menu
Tugas-array-

Code
Issues
1
Tugas-array-
/README.md
GaniNord
GaniNord
7 hours ago
25 lines (17 loc) · 2.71 KB

Preview

Code

Blame
Tugas-array-
1.Mengapa kita memerlukan array?
Kita memerlukan array karena array memungkinkan kita menyimpan banyak data dengan tipe yang sama dalam satu wadah atau variabel. Dengan array, kita bisa mengelompokkan data yang berhubungan, seperti daftar nilai siswa, daftar nama, atau angka-angka hasil pengukuran. Ini jauh lebih efisien dibandingkan membuat banyak variabel satu per satu untuk setiap data. Jadi, array membantu pengelolaan data menjadi lebih rapi, mudah diakses, dan mudah diolah dalam program.

2.Bagaimana array menghemat variabel?
Array menghemat penggunaan variabel karena kita hanya perlu satu nama variabel untuk menampung banyak nilai. Misalnya, daripada membuat variabel nilai1, nilai2, nilai3, dan seterusnya, kita cukup membuat satu array bernama nilai[] yang berisi semua data tersebut. Hal ini tidak hanya menghemat penulisan kode, tapi juga memudahkan proses perulangan (looping) dan pengolahan data, terutama jika jumlah datanya besar.

3.Apa dampak data bertambah pada array?
Jika data yang disimpan dalam array semakin banyak, maka kapasitas array bisa menjadi penuh, apalagi jika ukuran array ditentukan di awal (seperti pada bahasa C atau Java). Dalam kasus seperti ini, programmer perlu menambah ukuran array atau membuat array baru yang lebih besar untuk menampung data tambahan. Pada bahasa pemrograman yang lebih fleksibel (seperti Python atau JavaScript), array bisa menyesuaikan ukurannya secara otomatis, namun tetap saja penambahan data yang besar bisa memengaruhi performa program.

4.Strategi menampilkan data tertentu dalam array
Untuk menampilkan data tertentu dari array, kita bisa mengaksesnya menggunakan indeks (nomor urut). Indeks ini menunjukkan posisi data di dlam array, biasanya dimulai dari 0. Misalnya, nilai[0] untuk data pertama atau nilai[3] untuk data keempat. Jika ingin menampilkan beberapa data sekaligus, kita bisa menggunakan perulangan (loop), seperti for atau while, untuk menelusuri seluruh isi array atau mencari elemen tertentu berdasarkan kriteria yang diinginkan

5.Kesalahan umum dalam penggunaan array
Kesalahan yang sering terjadi saat menggunakan array adalah mengakses indeks yang salah (misalnya memanggil indeks di luar jangkauan array) atau mengisi data dengan tipe yang tidak sesuai. Contohnya, jika array hanya untuk angka, tapi kita memasukkan teks, program bisa error. Kesalahan lainnya adalah lupa menginisialisasi array sebelum digunakan atau salah dalam menentukan ukuran array di awal. Hal-hal ini bisa menyebabkan bug atau bahkan crash pada program.

<title>Document</title> <script> const names= []; names.push("eko"); names.push("kurnianwan", "khannedy"); console.table(names);
names[0]= "budi";

console.table(names);
console.info(names.length)
</script>
