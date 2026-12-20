# sl-oj-lib-textfiles
Document updated 2026-12-19
Objo version: 26.11.8
Library version: 0.4

## Read and write CSV, TSV, ..

This repository contains the library, under 'Shared'; example and test projects under Projects.

## The library

### The TextFile information class: clTextFile
This class is used to open and close the text file. It is the parent of the CSVReader and the CSVWriter. It makes sure the file exists for CSVReader and removes an existing file for CSVWriter.

### The CSV Configuration class: clCSVConfiguration

An object of this class is used to pass configuration parameters to the CSVReader or the CSVWriter


| Parameter          | Default             | Role                                  | Limited to |
|--------------------|---------------------|---------------------------------------|:-----------|
| AllFieldsWithQuote | False               | All fields are surrounded with quotes | Writer     |
| HeaderLineCount    | 0                   | Number of lines to use as header      | Reader     |
| LineSeparator      | Depends on platform | Line separator                        | -          |
| QuoteCharacter     | "                   | Quote                                 | -          |
| FieldSeparator     | , or ;              | Field separator                       | -          |
|                    |                     |                                       |            |



### The CSV file reader class: clCSVFileReader

#### Handling of End of line (LineSeparator)
The standard textStream will treat CR and/or LF as a line ending, while the provided reader will treat CR and/or LF as part of the line if they are surrounded by double-quotes. 

#### Handling of field separator (FieldSeparator) and double-quote
Beside handling CR and or LF characters as described above, the CSVReader will:

- Split each line into fields
- Remove double quote around fields but properly preserve an escaped double quote
- Retains header fields on one or multiple rows


### The sorting interface: itfCSVLineSorter

The itfCSVLineSorter allows to filter the input data line before the reader attempts to split the line into fields. It returns one of the following sorting action:

- ignore the line
- pass the line as a data line (either header or actual data)
- add the line to a collection of metadata

The interface requires only one method:


```objo
IdentifyLine(prmSource As String, prmSourceLineNumber As integer) as RowHandling

```


### Example 1

||  |  |
|:--------------------------------------|---|---|
|  # File generated  2026-12-08 13:18:08 
|# Account nbre: 127351723572          |  |  |
| # Transactions since 2021-12-01       |  |  |
| # Transactions until 2021-12-31       |  |  |
|   Account                                    |  Date |  Transaction |
| Amazin | 2021-12-05 | 120.00 |
|Nice flower<br>XY Branch| 2021-12-08 | 33.05 |
| Amazin | 2021-12-15 | 21.12 |
| SomethingElse | 2021-12-18 | 34.00 |

Using the following customer sorter:

```objo
Pragma unused prmSourceLineNumber

If prmSource = "#" Then
  Return RowHandling.Ignore

ElseIf prmSource.Left(1) = "#" Then
  Return RowHandling.AddToMetaData # Metadata

Else
  Return RowHandling.IsDataLine # use line

End If

```

All line starting with '#' are accumulated as metadata, while other lines are returned to calls to ReadFields() which returns an array of string values.

If the number of header rows is not defined, it is zero by default and all rows are passed to ReadFields()

If the number of header rows is defined, the value of the headers are accumulated by the reader, they are not passed to ReadFields()

The field headers are retrieved using the following statement, assuming ts2 is an object of clCSVFileReader:

```objo
var headers() as string = ts2.LoadedHeaders()

```

The followig example sets the number of header rows and assigns a sorter, in this case the calling object is implementing the itfCSVLineSorter interface, i.e. implement the method IdentifyLine(), so we use 'self':

```objo
Var cs2 as new clCSVConfiguration()
cs2.SetFieldSeparator(",") # default will set separator to ';' if decimal separator is ','
cs2.SetHeaderLineCount(1)

Var ts2 As New clCSVFileReader(fs, cs2, self)
```
The clCSVConfiguration class provides two methods to simplify comnfiguration:
- SetStandardCSV()
- SetNativeCSV()


| Parameter              | Default                    | SetStandardCSV() | SetNativeCSV()             |
|------------------------|----------------------------|:-----------------|:---------------------------|
| All fields with quotes | False                      | False            | False                      |
| Field separator        | , or ; (if decimal is ',') | Comma ','        | , or ; (if decimal is ',') |
| Header count           | 0                          | 1                | 1                          |
| Line separator         | Native                     | Native           | Native                     |
| Quote character        | "                          | "                | "                          |

Note that using SetStandardCSV() may create issues on system configured with comma as decimal mark.

For example, the above configuration is equivalent to:
```objo
Var cs2 as new clCSVConfiguration()
cs2.SetStandardCSV()

Var ts2 As New clCSVFileReader(fs, cs2, self)
```

![Using CSVReader01](assets/Using%20CSVReader01.png)

![metadata_01](assets/metadata_01.png)

### Example 2, with two header rows

When someone export the file below to a CSV file, the header appears on two lines.
![Example 2 header rows](assets/Example%202%20header%20rows.png)

The CSV reader is configured as follow:

```objo
var cs2 as New clCSVConfiguration()
# default will set separator to ';' if decimal separator is ','
cs2.SetFieldSeparator(",") 
cs2.SetHeaderLineCount(2)

Var ts2 As New clCSVFileReader()
ts2.Configure(cs2)
ts2.SetLineSorter(Self)

ts2.open(fs)
```
This can also be written as:
```objo
var cs2 as New clCSVConfiguration()
# default will set separator to ';' if decimal separator is ','
cs2.SetFieldSeparator(",") 
cs2.SetHeaderLineCount(2)

# Passing the file system object to the constructor 
# causes the file to be immediately opened.
Var ts2 As New clCSVFileReader(fs, cs2, self)

```


Note that the line sorter and the handling of header are distinct features. If the source file does not contain anything disturbing the organisation in fields, the following configuration is enough:

```objo
var cs2 as New clCSVConfiguration()
# default will set separator to ';' if decimal separator is ','
cs2.SetFieldSeparator(",") 
cs2.SetHeaderLineCount(2)

Var ts2 As New clCSVFileReader(fs, cs2)
```
![Example 3 header rows](assets/Example%203%20header%20rows.png)

#### Reading full lines

The CSVReader can be configured to read full line, without splitting the line in fields. It still applies the rules described under 'Handling End of line'. Example:

```objo
Var cs2 As New clCSVConfiguration()
cs2.FileHasNoFields()

Var ts2 As New clCSVFileReader(fs, cs2)

While Not ts2.EndOfFile()
  var tempLine as string
  tempLine = ts2.ReadLine()
  ... do something with the line ...
Wend

ts2.Close()
```

### The CSV file writer class: clCSVFileWriter

The CSVWriter shares the CSV configuration object used in by the CSVReader.

Once the object is created, the header may be added before or after the file is opened. 
A header is added by calling AddHeaders().
Each call generates a header line, so usually a single call is enough.
If the method is called before the file is opened, the headers are cached and written when the file is opened.

Adding a header while the object has already started to write data rows, by calling WriteFields(), has not effect.

example:

```objo

var cs as New clCSVConfiguration()
cs.SetAllFieldsWithQuote(True)

Var tw As New clCSVFileWriter()


Var fld() As String

# create the header
fld.Clear()
fld.Append("Field1")
fld.Append("Field2")
fld.Append("Field3")
fld.Append("Field4")
fld.Append("Field5")

tw.AddHeaders(fld)

tw.Open(fs,cs) # this shoule cause the header to be written

```


To write unformatted line before the header (something the reader with a proper line sorter will intrepret as metadata)

```objo

Var tw As New clCSVFileWriter()

Var fld() As String

# create the header
fld.Clear()
....
tw.AddHeaders(fld)

# add metadata
tw.AddMetaData("#File created: " + DateTime.Now.ToSQLDateTime())
...
tw.open(fs)

```

Once the object is created, metadata may be added before or after the file is opened. 

A header is added by calling AddHeaders().
Each call to AddMetadata() creates one line.
If the method is called before the file is opened, the metadata are cached and written when the file is opened, before writing the header.

Adding  metadata while the object has already started to write data rows, by calling WriteFields(), has not effect.
