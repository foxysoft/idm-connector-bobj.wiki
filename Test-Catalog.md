This is a catalog of manual tests for the connector's functionality.

If you have performed all test cases for a release combination not yet listed on [[Test Results]], please let us know and send your results to contact@foxysoft.de.

Test Case ID|Test Case Title|How to Verify
:---|:---|:---
D01|**IDM 8.0: Import release package** |Use DevStudio for package import
D02|**IDM 8.0: Create repository from release package** |Use /idm/admin to verify initial load job assigned
D03|**IDM 8.0: Import test package** |Build with "-P test"; use DevStudio for package import
D04|**IDM 8.0: Create repository from test package** |Use /idm/admin to verify initial load and test job assigned
D70|**IDM 7.2: Import global scripts** |Use MMC to display source code of fx_* scripts
D71|**IDM 7.2: Import tasks** |Use MMC to display BOBJ tasks
D72|**IDM 7.2: Create repository** |Use MMC repository wizard with BOBJ repository template
D73|**IDM 7.2: Import initial load job** |Use MMC repository wizard with BOBJ job template
M01|**Perform initial load** |Use /idm to search and display details of BOBJ groups
M02|**Create new user** |Log on to BOBJ as new user
M03|**Modify user master data** |Display user master data in CMC
M04|**Enable/disable user** |Display user aliases in CMC and check all are enabled/disabled
M05|**Set user's password** |Log on to BOBJ using new password
M06|**Add user to group** |Display user's "Member of" in CMC
M07|**Remove user from group** |Display user's "Member of" in CMC
M08|**Delete user** |User no longer shows up in list of all users in CMC