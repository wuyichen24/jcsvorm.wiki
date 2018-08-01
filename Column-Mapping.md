In jcsvorm, it uses *@CsvColumn* annotation to handle the mapping between a field in java and a column in CSV file. 
There are 2 ways to handle the mapping:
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

|...|first name | ... |
| - | - | - |
| ... |  Jack | ... |
| ... | Mary | ... |
| ... | Mike | ... |

Please know that the value in the *name* parameter is case-sensitive.

### Map by column index
For some CSV files, it is possible that it doesn't contain the header line. But you still can use column index to handle the mapping, like

**In Java**
```java
@CsvColumn(pos = 0)
private String firstName;

@CsvColumn(pos = 1)
private String lastName;
```

**In CSV**

| ... | ... | ... | ... |
| - | - | - | - |
| ... |  Jack | Motis |... |
| ... | Mary | Sabery |... |
| ... | Mike | Uiler |... |

Please know that *pos* parameter is 0-base.