# Overview
SP Pull Docs is simple tool for migrate all documents from MS SQL Server database with SharePoint documents to file system.

## How to
### Prerequisities
* MS SQL Server Manangement Studio
* Access to filesystem on computer where is placed SharePoint DB

### Executing script
* Download script [here](https://github.com/pokornylukas/sp-pull-docs/blob/master/Script.sql)
* Run MS SQL Server Management Studio
* Open script.sql
* Execute script by pushing F5 key on your keyboard
* Wait until script finish (I have tested it on 8 GB DB, with 80 000 files and it's runs about 1 hour)