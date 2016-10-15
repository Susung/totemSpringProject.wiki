This project was designed to send data from client to server via REST using Spring Framework (4.3.3).

##Client
The Client reads the .csv file specified by the user and sends each data to the address of the server by sending HTTP POST of JSON datatype using RestController provided by Spring framework. The client uses OpenCSV library to parse through rows easily.

##Server
###Cassandra
While the server is running, if HTTP POST request is received, it will take the data and save it to Cassandra Database, partitioned by the Date from UNIX Time field from data. Since multiple rows can have same Date field, composite primary key of (Date,time,model) is used. The model refers to the device name. Since there is slight possibility that a data row can have same date and UNIX Time but different device name, 3 columns were used for primary key.

###Mysql
To aggregate and take the average of data in 15 minute intervals while still receiving data, the server stores in memory value of rows of the interval of the data it received. If a data that is not part of the interval that server was keeping track of arrives, new interval is created and the previous interval is saved to the MySql database. Primary key of Interval and device name is used for this database.

###Graph
To display graph datasets in a website, I used Thymeleaf template engine. The webpage makes HTTP GET request to the server with a parameter device name. The server will return in JSON format rows of data that has the device name from MySQL database. The website parses through the data and maps it to the graph using HighCharts