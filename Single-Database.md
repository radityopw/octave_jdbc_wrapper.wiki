# Menghubungkan ke single database

## Requirement

sebelum membaca dokumen ini, harap menginstall dahulu, yang dapat anda baca di https://github.com/radityopw/octave_jdbc_wrapper/wiki/Install

## Setting Java Path di Octave

Untuk Membuat koneksi ke single database, caranya cukup mudah, tahap pertama dengan melakukan setting java path di octave

1. edit file radityopw_query_setpath.m pada subdirectory [octave]
2. masukkan lokasi driver JDBC yang telah didownload sebelumnya dengan mengetikkan `javaaddpath("lokasi .jar");` misalnya `javaaddpath("C:\\workspaces\\lib\\mysql_jdbc\\mysql-connector-java-5.1.23-bin.jar");`
3. masukan lokasi OctaveJDBCWrapper yang telah di build ke dalam .jar sebelumnya , contoh `javaaddpath("C:\\Users\\radity\\Documents\\penelitian\\qrsDetection\\OctaveJDBCWrapper\\java\\OctaveJDBCWrapper\\dist\\OctaveJDBCWrapper.jar");`

## Setting koneksi ke database




