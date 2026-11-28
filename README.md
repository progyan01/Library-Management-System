# Library Management System

A Java command-line program for managing library items, members, and loans. Each run starts with an empty library on day 0.

## Run the program

Open a terminal in the project folder with a JDK installed. The program reads one command per line. Use uppercase command names and separate fields with `|`. Titles and names can contain spaces.

### Windows (PowerShell)

```powershell
javac -d build src/*.java
java -cp build Main
```

Press Enter after each command. To finish, press Ctrl+Z on a new line, then Enter.

To run the sample after compiling, use

```powershell
Get-Content tests/sample.in | java -cp build Main
```

### Linux

Compile and start an interactive session.

```bash
mkdir -p build
javac -d build src/*.java
java -cp build Main
```

Press Enter after each command. To finish, press Ctrl+D on an empty line.

To run the sample after compiling, redirect the input file into the program.

```bash
java -cp build Main < tests/sample.in
```

## Commands

| Command | What it does |
| --- | --- |
| `ADD_BOOK\|id\|title\|author` | Add a book. |
| `ADD_MAGAZINE\|id\|title\|issue` | Add a magazine. |
| `ADD_REFERENCE\|id\|title\|author` | Add a reference book for use in the library. |
| `ADD_MEMBER\|id\|name\|type` | Register a `STUDENT`, `STAFF`, or `FACULTY` member. |
| `BORROW\|memberId\|itemId` | Borrow an item and print its due day. |
| `RETURN\|itemId` | Return an item and print its fine. |
| `ADVANCE\|days` | Move the library clock forward by the given number of days. |
| `SEARCH\|text` | Find titles containing the text, ignoring case. |
| `LOANS\|memberId` | List a member's current loans and due days. |
| `OVERDUE` | List overdue loans, days late, and current fines. |
| `INVENTORY` | List all items and their borrowing status. |

## Example

Enter these commands in a fresh run

```text
ADD_BOOK|B1|Data Structures|Sen
ADD_MEMBER|S1|Ananya Rao|STUDENT
BORROW|S1|B1
ADVANCE|16
RETURN|B1
```

Expected output

```text
OK
OK
OK due on day 14
OK today is day 16
OK fine 4
```

The book was two days late at 2 rupees per day.
