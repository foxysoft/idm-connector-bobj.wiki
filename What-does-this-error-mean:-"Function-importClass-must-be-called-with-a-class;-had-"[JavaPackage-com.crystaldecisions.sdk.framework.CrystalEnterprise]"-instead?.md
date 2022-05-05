# Symptom
The SAP BOBJ 4.2 - Initial Load job fails with error messages from all **Read BOBJ ...** passes. An example error message is:
````
FromGeneric.init got exception, returning false

java.lang.Throwable: Function importClass must be called with a class; had "[JavaPackage com.crystaldecisions.sdk.framework.CrystalEnterprise]" instead.
````

# Reason and Prerequisites
This error message indicates that a Java class from the SAP BI Platform Java SDK cannot be loaded by the SAP IDM dispatcher at runtime. The most likely reason is that the additional JAR files required from the SAP BI Platform Java SDK have not been added to the SAP IDM dispatcher's Java classpath.

# Solution
Obtain the required JAR files from the SAP BI Platform Java SDK as described in the [installation tutorial for 8.0](https://blogs.sap.com/2017/02/08/installing-the-sap-businessobjects-connector-on-sap-idm-8.0/) and move them into a separate directory on the SAP IDM runtime.

Then modify your dispatcher scripts to include this directory in the SAP IDM dispatcher's Java classpath. More detailed instructions for a setup that is known to work on all database platforms, including Sybase ASE, can be found in this [comment](https://github.com/foxysoft/idm-connector-bobj/issues/10#issuecomment-1113193148).
****