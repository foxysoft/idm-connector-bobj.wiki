# Reasons and Prerequisites
These messages occur whenever Maven tries to download dependencies from remote repositories via HTTPS, but the local Java Runtime Environment used by Maven does not trust the remote server certificate. The root cause behind this problem is that the local JRE does not have and hence does not trust the root CA certificate which is at the end of the remote server's certification path.
# Solution
If you feel comfortable with PKI concepts, you can fix this problem manually using these steps:
* Retrieve the remote server's certificate chain using `openssl s_client -showcerts ...`
* Check which CA issued the last certificate from the remote certificate chain using `openssl x509 -text ...`
* Find this certificate, typically a self-signed root CA certificate, in your operating system's trusted CA certificate store
* Import the root CA certificate into the JRE and hence make it trusted using `keytool -import ...`

Alternatively, you can use the Perl script **mvn_import_cacert** included in src/scripts of this project's source distribution starting from version 1.0.3. The script will automate all of the steps above. This script has the following dependencies:

* Perl 5.6 or higher
* openssl
* mvn

The script has been tested on Windows **with Cygwin** (not ActiveState Perl) and on Ubuntu. Other Linux distros and Unix flavours may work as well.
## Usage
    mvn_import_cacert <hostname>
If all goes well and a matching CA certificate has been found in your operating system's CA certificate store, you will be prompted for the password of the JRE's trusted CA certificate store. The default password is **changeit**