# Menghubungkan ke single database

## Requirement

sebelum membaca dokumen ini, harap menginstall dahulu, yang dapat anda baca di https://github.com/radityopw/octave_jdbc_wrapper/wiki/Install

## Setting Java Path di Octave

Untuk Membuat koneksi ke single database, caranya cukup mudah, tahap pertama dengan melakukan setting java path di octave

1. edit file radityopw_query_setpath.m pada subdirectory [octave]
2. masukkan lokasi driver JDBC yang telah didownload sebelumnya dengan mengetikkan `javaaddpath("lokasi .jar");` misalnya `javaaddpath("C:\\workspaces\\lib\\mysql_jdbc\\mysql-connector-java-5.1.23-bin.jar");`
3. masukan lokasi OctaveJDBCWrapper yang telah di build ke dalam .jar sebelumnya , contoh `javaaddpath("C:\\Users\\radity\\Documents\\penelitian\\qrsDetection\\OctaveJDBCWrapper\\java\\OctaveJDBCWrapper\\dist\\OctaveJDBCWrapper.jar");`

## Setting koneksi ke database

Setelah melakukan setting java path, selanjutnya anda dapat melakukan setting koneksi pada database

1. edit file radityopw_query_init.m pada subdirectory [octave]
2. edit variabel `radityopw_query_driver` untuk memberi class driver yang akan digunakan, misalnya `radityopw_query_driver = "com.mysql.jdbc.Driver";`
3. edit variabel `radityopw_query_url` untuk menuliskan JDBC URL, biasanya JDBC url berisi nama database, port dan ip server yang akan digunakan, misalnya `radityopw_query_url = "jdbc:mysql://localhost:3306/cdcol";`
4. edit variabel `radityopw_query_user` untuk menentukan user name apa yang akan digunakan untuk berhubungan dengan database, misalnya `radityopw_query_user = "root";`
5. edit variabel `radityopw_query_password = "";` untuk mengisi password , misalnya `radityopw_query_password = "";`

## Mencoba query

### Membuat objek connect 

anda dapat membuat object connect dengan mengetikkan `conn = radityopw_query_simple_connect();`

### Mencoba Select

untuk melakukan select cukup mudah anda cukup melakukan `res = radityopw_query_select(conn,"SELECT * FROM cds");`. Untuk melihat hasilnya cukup ketikkan `res` , maka anda akan melihat hasil dari query anda.

bahkan jika anda melakukan `res = radityopw_query_select(conn,"SELECT * FROM cds LIMIT 1");` , maka `res` akan menampilkan 1 buah baris dari database anda.

### Mencoba Insert / update / delete

untuk melakukan proses insert / update / delete , caranya tidak terlalu berbeda yaitu dengan mengetikkan 
`res = radityopw_query_non_select(conn,"INSERT INTO cds(col1,col2) values ('val1','val2')");`. `res` di sini akan bertipe boolean jika di Java , true jika berhasil, dan false jika gagal. Untuk di Octave akan bernilai 1 (True) dan 0 (False)