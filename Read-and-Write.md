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

#### *required* parameter
If one column is mandatory, you can use *required* parameter to do the check, like 
```
@CsvColumn(name = "Salary", required = true)
private int salary;
```
When you read a CSV file, but the *Salary* column is missing in the CSV file, the function will throw an exception.

#### Parse a date time column
If one column is in any time-related format, you can use *format* parameter to specify the format of date time for parsing it, like
```java
@CsvColumn(pos = 2, format="yyyy-MM-dd")
private Date dob;
```

### Write
#### The order of columns
There are 2 ways you can decide the order of the columns in your CSV file.
- Based on the *pos* parameters in the @CsvColumn annotation.
- Based on the order of header list as you provided.

#### Based on *pos* parameter
If you want to write a CSV file and use *pos* parameter to decide the order of columns, you can need to call the function like
```java
CsvFactory.writeCsv(stringList, "data/output.csv", HeaderOption.WITH_HEADER);
```
There are three parameters:
- The first parameter is the list of objects you want to export.
- The second parameter is the path of the CSV file.
- The third parameter is the header option.

For writing a CSV file by *pos* parameters, there are some rules for *pos* parameters:
- The *pos* parameters should start at 0.
- The *pos* parameters should be ordinal numbers and sequential.
- The *pos* parameters should not be repeated.
For example:
```
0,1,2,3,4,5     // ok
-3,-1,0         // not good, pos doesn't start from 0
0,1,2,3,5       // not good, pos is not sequential
0,1,2,3,3,4,5   // not good, pos is repeated
```

#### Based on the order of header list
You can also provide a list of header names when you try to write a CSV file, the order of columns in the CSV will be based on the order of headers in the list, like
```java
List<String> headerList = Arrays,asList("header1", "header2", "header3")
CsvFactory.writeCsv(userList, "data/output2.csv", headerList, HeaderOption.WITH_HEADER);
```
You can see there is one more parameter *headerList*. You can put few headers into the list so that only selected columns will be exported. Please make sure that each name in the header list should be mapped to the *name* parameter in the *@CsvColumn* annotation, any unmapped name will cause the function to throw an exception.

#### Write a date time column
You can also use *format* parameter to specify how to write that date time column, like
```java
@CsvColumn(name = "Birthday", format="yyyy-MM-dd")
private Date dob;
```
So the CSV file will look like

| ... | Birthday | ... |
| - | - | - |
| ... | 1965-12-19 | ... |
| ... | 1978-03-20 | ... |
| ... | 1999-01-24 | ... |