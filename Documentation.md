* _NOTE: This is a "work in progress" document and will take a few weeks to be fully filled out. Most things listed in this document will become full pages of their own and linked here in the very near future._

# PUDL Documentation

## What is PUDL
PUDL stands for "_PHP Universal Database Library_" and can simply be described as "_PDO on crack._" PUDL provides a straightforward API for connecting to various databases using the available PHP underlaying APIs. Additionally, PUDL provides APIs for automatically generating SQL queries as well as processing the resulting data.

## Getting Started

### Creating an instance of the initial PUDL object
Class		| Information
------------|--------
pudl		| The core shared API
pudlMySql	| Legacy MySQL
pudlMySqli	| Modern MySQL, MariaDB, and Percona
pudlGalera	| MySqli interface extended with Galera multi-master clustering
pudlMsSql	| Microsoft SQL Server
pudlPgSql	| PostgreSQL
pudlSqlite	| Local Sqlite file
pudlOdbc	| Open Database Connectivity
pudlShell	| API accessed via piped connections on a local shell
pudlWeb		| API accessed via HTTP(s) 
pudlPdo		| PHP's built in PDO
pudlNull	| Think /dev/null, no connection made, all API return default value

### Basic Queries

## API Documentation
### Classes

### Interfaces
* pudlData
* pudlHelper
* pudlId
* pudlValue

### Constants
* PUDL_ main PUDL constants
* PUDL_X_ constants used for exceptions
* GALERA_ constants used for Galera cluster status

### Importing / Exporting
* pudlImport
* pudlImportCsv
* pudlImportExcel
* pudlExportExcel

## Object-Relational Mapping (ORM)
* [pudlObject](https://github.com/darkain/pudl/wiki/pudlObject) - a basic object that acts like a PHP Array
* pudlOrm - a hybrid between pudlObject and the main PUDL interface
* pudlCollection - a collection of pudlOrm objects