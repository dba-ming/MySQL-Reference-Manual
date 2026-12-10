# 19.1 Key Concepts

> Chapter: Chapter 19 Using MySQL as a Document Store | Source PDF pages: 3260–3260

X DevAPI. X DevAPI offers a modern programming interface with a simple yet powerful design which
provides support for established industry standard concepts. See X DevAPI User Guide for in-depth
tutorials on using X DevAPI.
• The following MySQL products support the X Protocol and enable you to use X DevAPI in your chosen
language to develop applications that communicate with a MySQL Server functioning as a document
store.
• MySQL Shell provides implementations of X DevAPI in JavaScript and Python.
• Connector/C++
• Connector/J
• Connector/Node.js
• Connector/NET
• Connector/Python

## 19.1 Key Concepts

This section explains the concepts introduced as part of using MySQL as a document store.
Document
A Document is a set of key and value pairs, as represented by a JSON object. A Document is represented
internally using the MySQL binary JSON object, through the JSON MySQL datatype. The values of fields
can contain other documents, arrays, and lists of documents.
{
    "GNP": 4834,
    "_id": "00005de917d80000000000000023",
    "Code": "BWA",
    "Name": "Botswana",
    "IndepYear": 1966,
    "geography": {
        "Region": "Southern Africa",
        "Continent": "Africa",
        "SurfaceArea": 581730
    },
    "government": {
        "HeadOfState": "Festus G. Mogae",
        "GovernmentForm": "Republic"
    },
    "demographics": {
        "Population": 1622000,
        "LifeExpectancy": 39.29999923706055
    }
}
Collection
A Collection is a container that may be used to store Documents in a MySQL database.
CRUD Operations
Create, Read, Update and Delete (CRUD) operations are the four basic operations that can be performed
on a database Collection or Table. In terms of MySQL this means:
