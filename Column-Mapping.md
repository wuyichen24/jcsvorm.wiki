In jcsvorm, it uses *@CsvColumn* anntation to handle the mapping between a field in java and a column in CSV file and there are 2 ways to handle the mapping:
- Map by column name
- Map by column index

### Map by column name
In jcsvorm, you can use *name* parameter to handle the mapping between a field in java and a column in CSV file, like

**In Java**
```java
@CsvColumn(name = "first name")
private String firstName;
```

**In CSV**

| ... | first name | ... |
| - | - | - |
| ... |  Jack | ... |
| ... | Mary | ... |
| ... | Mike | ... |