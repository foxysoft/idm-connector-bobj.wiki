No. As of connector version 1.1.x, it does **not** work with SAP&reg; IDM running on SAP&reg; Sybase ASE out-of-the-box.

One of the issues is **ASE's missing support for Common Table Expressions**, an SQL:1999 feature used by the connector. However, ASE provides so-called "SQL Derived Tables" (see [Sybase Transact-SQL User's Guide](https://www.google.com/search?q=sybase+dc32300+filetype%3Apdf)) which can be used to replace the connector's CTEs. Hence, any developer proficient in SQL can customize the connector on a project basis to make it work on Sybase as well.

Future connector releases may provide better support for ASE, but there is no concrete timetable.