# Using XML in Oracle DB for Google Books

## Summary

I demonstrate how to upload and extract information from a Google Books bookshelf XML download.

## Table of Contents

* [About Google Books](#about-google-books)
* [Download Bookshelf](#download-bookshelf)
* [Analysis of XML Document](#analysis-of-xml-document)
  * [Size of XML Document](#size-of-xml-document)
  * [Distribution of XML Tags](#distribution-of-xml-tags)
  * [Logical Database Model of Google Books Bookshelf](#logical-database-model-of-google-books-bookshelf)
* [Load Bookshelf Into XE Database](#load-bookshelf-into-xe-database)
  * [Create User](#create-user)
  * [Create Directory](#create-directory)
  * [Create External Table](#create-external-table)
  * [Verify Creation of External Table](#verify-creation-of-external-table)
* [Examine Bookshelf Data](#examine-bookshelf-data)
  * [Extract Labels](#extract-labels)
  * [Extract Contributors](#extract-contributors)
* [References](#references)
  * [Oracle Manuals](#oracle-manuals)
  * [Oracle Support](#oracle-support)
  * [Wikipedia](#wikipedia)
  * [Other Web Pages](#other-web-pages)

## About Google Books

[Google Books](https://books.google.com.au) is a free product from Google that, according to [their about page](https://books.google.com/googlebooks/about/), allows you to:

> * __Search__: Book Search works just like web search. Try a search on Google Books or on Google.com. When we find a book with content that contains a match for your search terms, we'll link to it in your search results.
> * __Browse books online__: If the book is out of copyright, or the publisher has given us permission, you'll be able to see a preview of the book, and in some cases the entire text. If it's in the public domain, you're free to download a PDF copy.
> * __Buy books or borrow from the library__: If you find a book you like, click on the "Buy this book" and "Borrow this book" links to see where you can buy or borrow the print book. You can now also buy the ebook from the Google Play Store.
> * __Learn more fast__: We've created reference pages for every book so you can quickly find all kinds of relevant information: book reviews, web references, maps and more.

However, there is another feature that is not mentioned in the about page: a private library. Once you signs in with a Google account, you can access your [library](https://books.google.com.au/books).

Within your private library, you can create multiple bookshelves. A bookshelf is created through the _New Shelf_ button on the main page to _Your Library_ (see below).

![Screenshot showing "New Shelf" button within the main menu for "Your Library" in "Google Books"](google_books_new_shelf.png)

For example, I have created several bookshelves, one of which is called `Database`. Into that bookshelf, I had added references to various books about databases. References to books can be added either in bulk through a list of ISBNs, or through searching within Google Books. See screenshot below for location of tool to _Add by ISBN or ISSN_ within the _Database_ bookshelf:

![screenshot of bookshelf tools menu](google_books_add_by_isbn_to_bookshelf.png)

## Download Bookshelf

I exported my Database bookshelf from [Google Books](https://books.google.com) (using the _Export as XML_ tool from the same menu to _Add by ISBN or ISSN_ as shown above) into `Database.xml`, which I renamed to `Database_20240309.xml`. The first few lines of this file are (some details are blurred):

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<library>
  <list_title>Database</list_title>
  <blurb></blurb>
  <url>https://books.google.com.au/books?uid=*******************&amp;as_coll=****</url>
  <books>
    <book>
      <id>G9AJA91PL54C</id>
      <url>https://books.google.com.au/books?id=G9AJA91PL54C</url>
      <title>Oracle Core: Essential Internals for DBAs and Developers</title>
      <contributor>Jonathan Lewis</contributor>
      <identifier>
        <type>ISBN</type>
        <value>1430239549</value>
      </identifier>
      <labels />
    </book>
    <book>
      <id>45fR_OeonfMC</id>
      <url>https://books.google.com.au/books?id=45fR_OeonfMC</url>
      <title>Effective Oracle by Design</title>
      <contributor>Thomas Kyte</contributor>
      <identifier>
        <type>ISBN</type>
        <value>0072230657</value>
      </identifier>
      <labels>
        <label>Oracle</label>
        <label>Database</label>
      </labels>
    </book>
    ...
    </book>
  </books>
</library>
```

Note that there is no schema published for this downloaded file.

## Analysis of XML Document

I examine the XML document to determine its overall size and structure. I devise a bare bones logical ER diagram.

### Size of XML Document

The size of this file is determined as follows:

```bash
[oracle@xe xml]$ wc -c Database_20240309.xml
11895 Database_20240309.xml
```

### Distribution of XML Tags

To see what tags are used in the XML document, I ran the following code to create a Markdown table skeleton:

```bash
sed --quiet \
    --regexp-extended \
    --expression='s!\s*<([^</> ]+).*!\1!p' Database_20240309.xml | \
    sort | \
    uniq --count | \
    awk '{ print $2, "|", $1, "|" }'
```

The results are presented as follows:

Tag | Num Occurrences | Comment
--- | ---: | ---
blurb | 1 | Mandatory attribute of the root element, `<library>`.
book | 29 | Element that describes a book.
books | 1 | Mandatory attribute of the root element, `<library>`. It is a sequence of one or more `<book>` elements.
contributor | 29 | This is a mandatory attribute of `<book>`, and contains a comma-separated list of authors.
id | 29 | This is the primary key for the `<book>` element.
identifier | 25 | This is an optional structured type consisting of a pair of `<type>` and `<value>` tags.
label | 38 | Classification of the book. A book can have zero or more such labels.
labels | 29 | Mandatory element of the `<book>` element, and contains a sequence of zero or more `<label>` elements.
library | 1 | Root element of entire XML document.
list_title | 1 | Mandatory attribute of root element, `<library>`. It is the name of the bookshelf that is displayed by Google Books.
title | 29 | Mandatory attribute of `<book>` element, and is the title of the book.
type | 25 | Part of the `<identifier>` element. Seems to always to be 'ISBN'. Not all books have an ISBN for some reason.
url | 30 | Tag is used in both the `<library>` and `<book>` elements. This tag is mandatory for both elements.
value | 25 | Part of the `<identifier>` element. It is the [ISBN](https://en.wikipedia.org/wiki/ISBN) of the book. Not all books have an ISBN for some reason.

There are 29 books currently in this bookshelf. I used this frequency and the frequency of each tags to classify the above tags, after inspection of the XML document, as follows:

* A frequency of one (1) indicates that the tag belongs to the root element, `<library>`. These are identified as:
  * `blurb`
  * `books`
  * `list_title`
* A frequency of 29 indicates that the tag is a mandatory attribute of the `<book>` element. These are identified as:
  * `contributor`
  * `id`
  * `labels`
  * `title`
* A frequency of 30 indicates that the tag is a mandatory attribute of book the `<book>` and `<library>` elements. This is identified as:
  * `url`
* A frequency less than 29 indicates a possible optional tag for the `<book>` element. These are identified as:
  * `identifier`
  * `type`
  * `value`
* Other tags which have a frequency gather than 30. This is identified as:
  * `label`

### Logical Database Model of Google Books Bookshelf

From this distribution of extracted tags, I infer that the logical model for this Google Books bookshelf is:

![Logical database model for Google Books bookshelf](XMLTYPE_DEMO_Logical.png)

In other words, a library consists of three (3) mandatory attributes (blurb, list title, and URL). Within a library, there are one or more books. Each book has four (4) mandatory attributes (contributpr, ID, title, and URL), and two (2) optional attributes (a structured type called 'identifier' and a list of labels). The structured type, 'identifier', descibes how the book is identified. Usually, this is an ISBN. Each label is a single word.

## Load Bookshelf Into XE Database

I created a user and database directory for demonstrating the load and access to an XML document.

### Create User

I created a user using the following SQL using a user with DBA access:

```sql
-- USER SQL
CREATE USER "DB_BOOKS" IDENTIFIED BY "&pw."  
DEFAULT TABLESPACE "USER"
TEMPORARY TABLESPACE "TEMP";

-- QUOTAS
ALTER USER "DB_BOOKS" QUOTA UNLIMITED ON "DB_BOOKS";

-- SYSTEM PRIVILEGES
GRANT CREATE MATERIALIZED VIEW TO "DB_BOOKS" ;
GRANT CREATE VIEW TO "DB_BOOKS" ;
GRANT CREATE SESSION TO "DB_BOOKS" ;
GRANT CREATE TABLE TO "DB_BOOKS" ;
```

### Create Directory

I created a directory for use by SQL\*Loader to hold the source file and SQL\*Loader logs.

```bash
mkdir -p /opt/oracle/xml
```

I used the following SQL to register this directory to the XE database, and to give the user, `BOOKS`, the necessary privileges to use this directory with SQL\*Loader.

```sql
CREATE OR REPLACE DIRECTORY xml_dir AS '/opt/oracle/xml';
GRANT READ, WRITE ON DIRECTORY xml_dir TO "DB_BOOKS";
```

The `WRITE` privilege on the directory is needed because the log files for SQL\*Loader (aka `ORACLE_LOADER`) are written to the same directory, by default.

### Create External Table

The downloaded bookself was copied to the `/opt/oracle/xml` directory.

I used the following SQL as the `BOOKS` database user to create an external table, called `DATABASE_BOOKSHELF_EXT`, that loads the XML from the file `/opt/oracle/xml/Database_20240309.xml` starting at the `<books>` tag:

```sql
CREATE TABLE "DB_BOOKS"."DATABASE_BOOKSHELF_EXT" 
   ("OBJECT_VALUE" CLOB
   ) 
   ORGANIZATION EXTERNAL 
    ( TYPE ORACLE_LOADER
      DEFAULT DIRECTORY "XML_DIR"
      ACCESS PARAMETERS
      ( records
    xmltag ("books")
    FIELDS NOTRIM MISSING FIELD VALUES ARE NULL (
      object_value char(1000000)
    )
  )
      LOCATION
       ( 'Database_20240309.xml'
       )
    )
   REJECT LIMIT UNLIMITED ;
```

The directory, `XML_DIR`, points to `/opt/oracle/xml`, as described above in [Create Directory](#create-directory).

I am extracting the XML document starting at the `<books>` tag instead of the real root element, `<library>`, as I am only instead in the books, rather than the whole bookshelf.

The specified size of 1,000,000 characters for the `OBJECT_VALUE` column is more than enough to load the XML document. ([Size of XML Documents](#size-of-xml-document) says that the size is under 13,000 characters.)

The `LOCATION` parameter specifies the name of the XML document to be loaded from the `/opt/oracle/xml` directory.

### Verify Creation of External Table

I used the following SQL to confirm that the XML is accessible and that the loaded XML document has the expected root element.

```sql
SELECT
    xmltype(e.object_value).getrootelement()
FROM
    DATABASE_BOOKSHELF_EXT e;
```

__Note__: I had to cast the CLOB column, `OBJECT_VALUE`, to `XMLTYPE` in order to use XML functions.

The result is:

```text
XMLTYPE(E.OBJECT_VALUE).GETROOTELEMENT()

books
```

## Examine Bookshelf Data

To see what data had been loaded, I ran the following SQL:

```sql
SELECT
    b.*
FROM
    database_bookshelf_ext e,
    XMLTABLE ( '/books/book'
            PASSING xmltype(e.object_value)
        COLUMNS
            "ID" VARCHAR2(16) PATH 'id',
            url VARCHAR2(512) PATH 'url',
            title VARCHAR2(1024) PATH 'title',
            contributer VARCHAR2(1024) PATH 'contributor',
            isbn VARCHAR2(16) PATH 'identifier/value'
    )                      b;
```

The first five (5) rows are:

ID | URL | TITLE | CONTRIBUTER | ISBN
 --- | --- | --- | --- | ---
G9AJA91PL54C | `https://books.google.com.au/books?id=G9AJA91PL54C` | Oracle Core: Essential Internals for DBAs and Developers | Jonathan Lewis | 1430239549
45fR_OeonfMC | `https://books.google.com.au/books?id=45fR_OeonfMC` | Effective Oracle by Design | Thomas Kyte | 0072230657
1Aqw6mrxz5AC | `https://books.google.com.au/books?id=1Aqw6mrxz5AC` | Expert Oracle Exadata | Kerry Osborne, Randy Johnson, Tanel Põder | 1430233923
lA3QygAACAAJ | `https://books.google.com.au/books?id=lA3QygAACAAJ` | Seven Databases in Seven Weeks: A Guide to Modern Databases and the NoSQL Movement | Eric Redmond, Jim R. Wilson | 1934356921
-0QPlh0stXAC | `https://books.google.com.au/books?id=-0QPlh0stXAC` | Data Architecture: From Zen to Reality | Charles Tupper | 0123851270

### Extract Labels

When I try:

```sql
SELECT
    l.*
FROM
    database_bookshelf_ext e,      EXECUTE IMMEDIATE l_cmd;

    XMLTABLE ( '/books/book'
            PASSING xmltype(e.object_value)
        COLUMNS
            "ID" VARCHAR2(16) PATH 'id',
            label VARCHAR2(16) PATH 'labels/label'
    )                      l;
```

I get the following error message:

```text
  2    3    4    5    6    7    8    9   10  ERROR:
ORA-19279: XPTY0004 - XQuery dynamic type mismatch: expected singleton sequence
- got multi-item sequence



no rows selected
```

There is a hit from [Oracle Support](https://support.oracle.com) matching this error message: [ORA-19279 XQuery dynamic type mismatch expected singleton sequence - got multi-item sequence (Doc ID 1505158.1)](https://support.oracle.com/epmos/faces/DocContentDisplay?id=1505158.1). Based on the example provided in that support note:

```sql
SELECT
    l.*
FROM
  database_bookshelf_ext e,
  XMLTABLE (
    'for $i in /books/book/labels/label
      return <row>
        {
          $i/../../id,
          $i
        }
      </row>'
    PASSING xmltype(e.object_value)
    COLUMNS
      "ID" VARCHAR2(16) PATH 'id',
      label VARCHAR2(16) PATH 'label'
    )                      l;
```

The first few rows returned are:

```text
ID               LABEL
---------------- --------------------------------
45fR_OeonfMC     Oracle
45fR_OeonfMC     Database
suhSAAAAMAAJ     Database
suhSAAAAMAAJ     Security      EXECUTE IMMEDIATE l_cmd;

OhNBJ8_wMLwC     Oracle
OhNBJ8_wMLwC     Database
OhNBJ8_wMLwC     Security
2egNzTk871wC     Database
2egNzTk871wC     Relational Theory
2egNzTk871wC     Logic
2ImPFP6Yk64C     Database
```

### Extract Contributors

Following on from my success in extracting the labels from the uploaded XML document, I tried the following SQL to extract individual contributors:

```sql
SELECT
    c.*
  FROM
    database_bookshelf_ext e,
    XMLTABLE (
      'for $b in /books/book/contributor[text()]
        let $list := ora:tokenize($b, ","),
            $cnt  := count($list)
        for $c at $r in $list where $r < $cnt
          return $c'
    PASSING xmltype(e.object_value)
    COLUMNS
      contributor VARCHAR2(512) PATH '.'
    ) c;
```

This query failed with:

```text
SELECT
*
ERROR at line 1:
ORA-00604: error occurred at recursive SQL level 1
ORA-19176: FORX0003: regular expression matches zero-length string
```

The problem is caused by books with a single contributor. That is, there is no comma for the following contributor elements:

```bash
grep -E '<contributor>[^,]+</contributor>' /opt/oracle/xml/Database_20240309.xml
```

with the result:

```text
      <contributor>Jonathan Lewis</contributor>
      <contributor>Thomas Kyte</contributor>
      <contributor>Charles Tupper</contributor>
      <contributor>Fabian Pascal</contributor>
      <contributor>S.M. Deen</contributor>
      <contributor>John G. Hughes</contributor>
      <contributor>Clare Churcher</contributor>
      <contributor>C.J. Date</contributor>
      <contributor>David Litchfield</contributor>
      <contributor>C. J. Date</contributor>
      <contributor>Edward Whalen</contributor>
      <contributor>Ron Ben-Natan</contributor>
      <contributor>James Luetkehoelter</contributor>
      <contributor>Christopher Date</contributor>
      <contributor>C.J. Date</contributor>
      <contributor>Dan Tow</contributor>
      <contributor>Sajal Dam</contributor>
      <contributor>Sam R. Alapati</contributor>
      <contributor>Thomas Kyte</contributor>
```

__Note__: There are two (2) C.J. Dates (the other is 'C. J. Date'). There are some data quality issues with Google Books.

My XQUERY knowledge is too limited to get around this issue. All of the examples that I have encountered so far getting around this issue by appending a comma to the contributor element text, such as shown by [Splitting Strings using XMLTable and FLWOR expressions](https://riptutorial.com/oracle/example/13696/splitting-strings-using-xmltable-and-flwor-expressions). I consider this to be a kludge. I will have to do a two-step process:

1. Extract the text of the contributor element into a SQL view
1. Use SQL to extract the individual contributors.

According to [Chris Saxon](https://blogs.oracle.com/authors/chris-saxon) in his post, [How to split comma separated value strings into rows in Oracle Database](https://blogs.oracle.com/sql/post/split-comma-separated-values-into-rows-in-oracle-database), the secret is to use `regexp_substr` looping      EXECUTE IMMEDIATE l_cmd;
 through a `CONNECT BY`. However, this solution only works for a single row table.

Based on the example from [13.5.3 Pipelined Table Functions as Transformation Functions](https://docs.oracle.com/en/database/oracle/oracle-database/21/lnpls/plsql-optimization-and-tuning.html#GUID-6C5DE334-7A63-41A3-BB4C-7B32CBF5607E)

First, I create the package defeinition:

```sql
CREATE OR REPLACE PACKAGE contributor_pkg AUTHID current_user IS
    TYPE contributor_list_type IS RECORD (
        "ID"             VARCHAR2(32),
        contributor_list VARCHAR2(1024)
    );
    TYPE contributor_type IS RECORD (
        "ID"        VARCHAR2(32),
        contributor VARCHAR2(64)
    );
    TYPE contributor_tab IS
        TABLE OF contributor_type;
    FUNCTION get_contributor (
        p_csr sys_refcursor
    ) RETURN contributor_tab
        PIPELINED;

END contributor_pkg;
/
```

The actual implementation uses Chris Saxon's idea but within a PL/SQL FOR loop:

```sql
CREATE OR REPLACE PACKAGE BODY contributor_pkg IS

    FUNCTION get_contributor (
        p_csr SYS_REFCURSOR
    ) RETURN contributor_tab
        PIPELINED
    IS
        out_rec           contributor_type;
        in_rec            contributor_list_type;
        l_num_contributor NUMBER := 0;
        l_idx_contributor NUMBER := 0;
    BEGIN
        LOOP
            FETCH p_csr INTO in_rec;  -- input row
            EXIT WHEN p_csr%notfound;
            out_rec.id := in_rec.id;
            l_num_contributor := regexp_count(in_rec.contributor_list, '[^,]+');
            FOR l_idx_contributor IN 1..l_num_contributor LOOP
                out_rec.contributor := ltrim(regexp_substr(in_rec.contributor_list, '[^,]+', 1, l_idx_contributor));
                PIPE ROW ( out_rec );
            END LOOP;

        END LOOP;

        CLOSE p_csr;
        RETURN;
    END get_contributor;

END contributor_pkg;
/
```

This worked as verified by:

```sql
SELECT
    *
FROM
    TABLE ( contributor_pkg.get_contributor(CURSOR(
        SELECT
            c.*
        FROM
            database_bookshelf_ext e, XMLTABLE('/books/book'
                    PASSING xmltype(e.object_value)
                COLUMNS
                    "ID" VARCHAR2(32) PATH 'id',
                    contributors VARCHAR2(1024) PATH 'contributor'
            )                      c
    )) );
```

The results are:

```text
ID            CONTRIBUTOR
G9AJA91PL54C  Jonathan Lewis
45fR_OeonfMC  Thomas Kyte
1Aqw6mrxz5AC  Kerry Osborne
1Aqw6mrxz5AC  Randy Johnson
1Aqw6mrxz5AC  Tanel Põder
lA3QygAACAAJ  Eric Redmond
lA3QygAACAAJ  Jim R. Wilson
-0QPlh0stXAC  Charles Tupper
t9ZQAAAAMAAJ  Fabian Pascal
2dsUS-64JmIC  S.M. Deen
g5lLCV2mCnwC  John G. Hughes
r1OpkDVDDmwC  Clare Churcher
grTubz0fjSEC  C.J. Date
grTubz0fjSEC  Hugh Darwen
grTubz0fjSEC  Nikos A. Lorentzos
grTubz0fjSEC  Nikos Lorentzos
FU7uuHc3oNcC  C.J. Date
X85QAAAAMAAJ  C. J. Date
X85QAAAAMAAJ  Hugh Darwen
rdBQAAAAMAAJ  C. J. Date
rdBQAAAAMAAJ  Hugh Darwen
suhSAAAAMAAJ  David Litchfield
suhSAAAAMAAJ  Chris Anley
suhSAAAAMAAJ  John Heasman
suhSAAAAMAAJ  Bill Grindlay
OhNBJ8_wMLwC  David Litchfield
2egNzTk871wC  C. J. Date
2ImPFP6Yk64C  Edward Whalen
-uYZcnEt4uQC  Lex deHaan
-uYZcnEt4uQC  Toon Koppelaars
TD5eibhYyd8C  Ron Ben-Natan
v43VNrxWo70C  James Luetkehoelter
y_eVBB5qdwMC  Christopher Date
406_pJtiJ6sC  C.J. Date
dOYPtfVqS_MC  Dan Tow
yK9wRfYX9nkC  Sajal Dam
RRsHc7iXcyAC  Sam R. Alapati
GjYTbJTIr54C  Steve Shaw
GjYTbJTIr54C  Julian Dyke
EmvWP1vgTsYC  Rick Greenwald
EmvWP1vgTsYC  Robert Stackowiak
EmvWP1vgTsYC  Jonathan Stern
3aEIIqRHkY8C  Matthew Hart
3aEIIqRHkY8C  Robert G. Freeman
TmPoYfpeJAUC  Thomas Kyte
```

## References

### Oracle Manuals

* [Oracle® Database PL/SQL Language Reference 21c](https://docs.oracle.com/en/database/oracle/oracle-database/21/lnpls/#Oracle%C2%AE-Database)
  * [13 PL/SQL Optimization and Tuning](https://docs.oracle.com/en/database/oracle/oracle-database/21/lnpls/plsql-optimization-and-tuning.html#GUID-12C08950-12A4-45F4-92F1-49B19417BCD5)
    * [13.5 Chaining Pipelined Table Functions for Multiple Transformations](https://docs.oracle.com/en/database/oracle/oracle-database/21/lnpls/plsql-optimization-and-tuning.html#GUID-ED557894-EC08-47E0-A629-0E4AEDDBB77B)
      * [13.5.3 Pipelined Table Functions as Transformation Functions](https://docs.oracle.com/en/database/oracle/oracle-database/21/lnpls/plsql-optimization-and-tuning.html#GUID-6C5DE334-7A63-41A3-BB4C-7B32CBF5607E)

### Oracle Support

* [ORA-19279 XQuery dynamic type mismatch expected singleton sequence - got multi-item sequence (Doc ID 1505158.1)](https://support.oracle.com/epmos/faces/DocContentDisplay?id=1505158.1)

### Wikipedia

* [ISBN](https://en.wikipedia.org/wiki/ISBN)

### Other Web Pages

* [Google Books](https://books.google.com)
* [How to split comma separated value strings into rows in Oracle Database](https://blogs.oracle.com/sql/post/split-comma-separated-values-into-rows-in-oracle-database)
* [Splitting Strings using XMLTable and FLWOR expressions](https://riptutorial.com/oracle/example/13696/splitting-strings-using-xmltable-and-flwor-expressions)
