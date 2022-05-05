# Introduction
This page lists aggregate results of performing the connector's [[Test Catalog]] for different releases of SAP&reg; IDM and SAP&reg; BusinessObjects&trade; BI Platform (BOBJ). A result value of **PASS** means that **all** test cases of the catalog **passed**, while **FAIL** means that **at least one** test case **failed**. If additional information on failed tests is available, it is provided in the details table at the end of this page.

Any release combinations of IDM and BOBJ not listed here have not been tested, which means they may or may not work.

If you're using the connector on a release combination not listed here, please send your test results to contact@foxysoft.de. We'll publish them here. Should you find any issues, please report them using the projects's [issue tracker](../issues).

# Test Results Overview
Connector|IDM|DB|BOBJ|Tester|Date|Result
---|---|---|---|---|---|---
1.2.0-RC1|8.0 SP5|ORA|4.2 SP6|Foxysoft|2022-05-05|**PASS**
1.2.0-RC1|8.0 SP5|SYB|4.2 SP6|Foxysoft|2022-04-29|**PASS**
1.1.0-RC1|7.2 SP8|DB2|4.1 SP6|Foxysoft|2017-02-07|**PASS**
1.1.0-RC1|7.2 SP8|DB2|4.2 SP2|Foxysoft|2017-02-07|**PASS**
1.1.0-RC1|7.2 SP8|ORA|4.1 SP6|Foxysoft|2017-02-06|**PASS**
1.1.0-RC1|7.2 SP8|ORA|4.2 SP2|Foxysoft|2017-02-06|**PASS**
1.1.0-RC1|7.2 SP8|MSS|4.1 SP6|Foxysoft|2017-02-03|**PASS**
1.1.0-RC1|7.2 SP8|MSS|4.2 SP2|Foxysoft|2017-02-03|**PASS**
1.1.0-RC1|8.0 SP0|MSS|4.1 SP6|Foxysoft|2017-02-01|**PASS**
1.1.0-RC1|8.0 SP0|MSS|4.2 SP2|Foxysoft|2017-02-01|**PASS**
1.1.0-RC1|8.0 SP0|DB2|4.1 SP6|Foxysoft|2017-02-01|**FAIL [`[1]`](#c1)**
1.1.0-RC1|8.0 SP0|DB2|4.2 SP2|Foxysoft|2017-02-01|**FAIL [`[1]`](#c1)**
1.1.0-RC1|8.0 SP0|ORA|4.1 SP6|Foxysoft|2017-01-31|**PASS**
1.1.0-RC1|8.0 SP0|ORA|4.2 SP2|Foxysoft|2017-01-31|**PASS**
1.0.2|7.2 SP8|MSS|4.2 SP2|Foxysoft|2016-09-09|**PASS**
1.0.2|7.2 SP8|ORA|4.2 SP2|Foxysoft|2016-09-07|**PASS**
1.0.2|7.2 SP8|DB2|4.2 SP2|Foxysoft|2016-09-07|**PASS**
1.0.0|7.2 SP8|MSS|4.2 SP2|Foxysoft|2016-07-18|**PASS**
1.0.0|7.2 SP8|ORA|4.2 SP2|Foxysoft|2016-07-18|**PASS**
1.0.0|7.2 SP8|DB2|4.2 SP2|Foxysoft|2016-07-18|**PASS**

# Test Results Details
Comment ID|Description
---|---
<a name="c1">`[1]`</a>|Test cases M03, M04 and M05 fail; modify task doesn't fire for non-reference attributes in IDM 8.0 SP0 on DB2
