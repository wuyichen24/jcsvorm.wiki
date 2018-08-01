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

### The acceptable types of fields in the current version

Currently, jcsvorm accepts most of primitive types and their wrapper classes, and also it accepts String and time-related classes, there is the list of accepted types:

**Primitive Types**

| Primitive Type | Wrapper Class | 
| - | - |
| int | Integer |
| long | Long |
| double | Double |
| float | Float |
| short | Short |
| char | Character |
| boolean | Boolean |

**Other Types**

| Class | 
| - |
| String |
| java.util.Calendar |
| java.util.Date |
| java.sql.Date |
| java.sql.Timestamp |
| java.time.LocalDate | 
| java.time.LocalDateTime |

If you try to use this column mapping functionality on a field which the type is other than this list, the jcsvorm will throw exception.
