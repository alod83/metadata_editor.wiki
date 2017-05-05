``# Welcome to WeME wiki page!

## Introduction
Within the field of Digital Humanities, a great effort has been made to digitise documents and collections in order to build catalogues and exhibitions on the Web. We present WeME, a Web application for building a knowledge base, which can be used to describe digital documents. WeME can be used by different categories of users: archivists/librarians and scholars. WeME extracts information from some well-known Linked Data nodes, i.e. DBpedia and GeoNames, as well as traditional Web sources, i.e. VIAF.

## Online Version
You can check out the online version of the Application [here](#..).

## Installation
To run WeME on your PC, you need to install a Web Server, i.e. [XAMPP](https://www.apachefriends.org/index.html), and create a database to manage the data. Then, you can download our Dump file, containing the database structure with all the tables.

## Data Types
Allowed resources are a subset of the [Europeana Data Model (EDM)](http://pro.europeana.eu/files/Europeana_Professional/Share_your_data/Technical_requirements/EDM_Documentation/EDM_Mapping_Guidelines_v2.3_112016.pdf) ontology: _person_, _place_ and _cultural heritage object_ (CHO). We choose EDM to represent our data because it defines relations among resources in a very efficient way: a CHO is related to a person, if the person is its author, as well as a place is related to a CHO, if the CHO was created in that place.

## Layout
### Homepage
The homepage
![WeME Homepage Layout](http://i64.tinypic.com/2naqlqd.png)
`<iframe width="630" height="394" src="https://www.useloom.com/embed/b08898f995e64384a8a1759126b3317a" frameborder="0" allowfullscreen></iframe>`