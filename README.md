# sl-oj-lib-textfiles
Document updated 2026-12-08
Objo version: 26.11.8
Library version: 0.0

## Read and write CSV, TSV, ..

This repository contains the library, under 'Shared' and a test project under Projects.

Note: Writers will come in a future version.

## The library

### The Text file reader class: clTextFileReader
This class implement a reader for a text file. The main difference with the default text reader provided by the standard textStream object is the handling of CR or LF within a line.
The standard textStream will treat CR and/or LF as a line ending, while the provded reader will treat CR and/or LF as part of the line if they are surrounded by double-quotes. 

Reading a text file with a TextStream object is typically:

The code is very similar to the part using the standard reader of TextStream:

```objo
Var ts1 As New TextStream(fs)

While Not ts1.EndOfFile
  linecount += 1
  Var index As Integer = listbox1.AddRow(linecount.ToString())
  Listbox1.SetCellText(index, 1, ts1.ReadLine())

Wend

ts1.Close()
```
When the file contains CR and/or in the data rows, as line 2 and line 3 in this example,this gives:

![Using TextStream](assets/Using%20TextStream.png)

The following code, used in the examples, 

```objo

Var ts2 As New clTextFileReader(fs)

While Not ts2.EndOfFile()
  linecount += 1
  Var index As Integer = Listbox2.AddRow(linecount.ToString())
  listbox2.SetCellText(index, 1, ts2.ReadLine())
Wend

ts2.Close()
```
The CR and/or LF are retainde in the data lines:
![Using TextFileReader](assets/Using%20TextFileReader.png)


### The CSV file reader class: clCSVFileReader
The class clCSVFileReader goes one step further to help extract data from a CSV file:

- Preserves the behaviour of clTextFileReader regarding CR and LF
- Split each line into fields
- Remove double quote around fields but properly preserve an escaped double quote
- Retains header fields on one or multiple rows


### The sorting interface: itfLineSorter

The itfLineSorter allows to filter the input data line before the reader attempts to split the line into fields. It returns one of the following sorting action:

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
var headers() as string = ts2.GetLoadedHeaders()

```

The followig example sets the number of header rows and assigns a sorter, in this case the calling object is implementing itfLineSorter, so we use 'self':

```objo
Var ts2 As New clCSVFileReader(fs)
ts2.SetFieldSeparator(",") # default will set separator to ';' if decimal separator is ','
ts2.SetLineSorter(Self)
ts2.SetHeaderLineCount(1)
```

![Using CSVReader01](assets/Using%20CSVReader01.png)

![metadata_01](assets/metadata_01.png)

### Example 2, with two header rows

When someone export the file below to a CSV file, the header appears on two lines.
![Example 2 header rows](assets/Example%202%20header%20rows.png)

The CSV reader is configured as follow:

```objo
Var ts2 As New clCSVFileReader(fs)
# default will set separator to ';' if decimal separator is ','
ts2.SetFieldSeparator(",") 
ts2.SetLineSorter(Self)
ts2.SetHeaderLineCount(2)
```

Note that the line sorter and the handling of header are distinct features. If the source file does not contain anything disturbing the organisation in fields, the following configuration is enough:

```objo
Var ts2 As New clCSVFileReader(fs)
# default will set separator to ';' if decimal separator is ','
ts2.SetFieldSeparator(",") 
ts2.SetHeaderLineCount(2)
```
![Example 3 header rows](assets/Example%203%20header%20rows.png)
