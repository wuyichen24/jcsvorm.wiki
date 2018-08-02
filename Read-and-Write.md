### Before Read or Write
Before you read or write a CSV file, you have to specify the CSV is with the header line or not, like 
```java
HeaderOption.WITH_HEADER      // with header line
HeaderOption.WITHOUT_HEADER   // without header line
```

### Read
For reading a CSV file, you just need to make a function call, like:
```java
List<Student> userList = CsvFactory.readCsv(Student.class, "data/data_with_header.csv", HeaderOption.WITH_HEADER);
```
There are three parameters:
- The first parameter is the Java class you want to map to.
- The second parameter is the path of the CSV file you want to read.
- The third parameter is the header option.

For reading a CSV file, there are 2 rules for the parameters in the @CsvColumn annotation.
- If you specify a CSV file has a header line, the @CsvColumn must have at least one parameter, either *name* or *pos*. But if both *name* and *pos* have been specified, the *name* parameter has higher priority and will be used for mapping the columns.
- If you specify a CSV file doesn't have a header line, the @CsvColumn must have *pos* parameter, but *name* parameter is optional.