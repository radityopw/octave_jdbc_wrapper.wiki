# installasi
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

### jika menggunakan Ant

3. masuk dalam mode command line di subdirektori [java]/[OctaveJDBCWrapper]/ 

4. ketikkan `ant clean` lalu diikuti dengan `ant jar`

