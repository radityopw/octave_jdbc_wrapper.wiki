# Installasi
## Kebutuhan tools
install dahulu tools berikut : 

1. [JDK] (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

2. [Apache Ant] (http://ant.apache.org/) atau [Netbeans IDE] (https://netbeans.org/)

3. [Octave] (https://www.gnu.org/software/octave/)

4. Driver Spesifik JDBC , misalnya untuk [mysql] (https://dev.mysql.com/downloads/connector/j/) atau [oracle] (http://www.oracle.com/technetwork/database/features/jdbc/index-091264.html) atau [sqlserver] (https://msdn.microsoft.com/en-us/sqlserver/aa937724.aspx) [sqlserver - jtds] (http://jtds.sourceforge.net/). 

untuk driver JDBC anda dapat mengunduh dan menggunakan lebih dari 1 driver yang dibutuhkan.

## Membuat OctaveJdbcWrapper JAR 

1. lakukan clone pada projek octaveJDBCWrapper https://github.com/radityopw/octave_jdbc_wrapper.git. maka di dalam direktori anda akan ada 2 subdirektori yaitu [java] dan [octave]

2. masuk ke dalam subdirektori [java]/[OctaveJDBCWrapper]/ 

3. [ jika menggunakan ant ] masuk dalam mode command line di subdirektori [java]/[OctaveJDBCWrapper]/ 

4. [ jika menggunakan ant ] ketikkan `ant clean` lalu diikuti dengan `ant jar`. langsung ke no 7

5. [ jika menggunakan netbeans ] buka netbeans IDE dan buka project [OctaveJDBCWrapper] di dalam subdirektori [java]

6. [ jika menggunakan netbeans ] klik kanan pada project dan pilih `clean and build`

7. maka di dalam subdirektori [java]/[OctaveJDBCWrapper]/ akan ada file [dist]/OctaveJDBCWrapper.jar

## Setting path di Octave

1. setelah melakukan git clone pada https://github.com/radityopw/octave_jdbc_wrapper.git. Maka anda juga akan mendapatkan subdirectory [octave] selain subdirectory [java]

2. di dalam subdirectory tersebut terdapat script yang berguna sebagai interface ke OctaveJDBCWrapper

3. buka Octave dan ketikkan addpath("< Lokasi subdirectory [octave] >");