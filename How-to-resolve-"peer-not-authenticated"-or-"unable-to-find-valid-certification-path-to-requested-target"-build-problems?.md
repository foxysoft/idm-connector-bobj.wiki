# Reasons and Prerequisites
These messages occur whenever Maven tries to download dependencies from remote repositories via HTTPS, but the local Java Runtime Environment used by Maven does not trust the remote server certificate. The root cause behind this problem is that the local JRE does not have and hence does not trust the root CA certificate which is at the end of the remote server's certification path.
# Solution
## Manual Approach
With a little proficiency in PKI concepts and the openssl tool, you can fix this problem manually using these steps:
* Retrieve the remote server's certificate chain using `openssl s_client -showcerts ...`
* Check which CA issued the last certificate from the remote certificate chain using `openssl x509 -text ...`
* Find this certificate, typically a self-signed root CA certificate, in your operating system's trusted CA certificate store
* Import the root CA certificate into the JRE and hence make it trusted using `keytool -import ...`

## Semi-automatic Approach
Use the script **mvn_import_cacert** included in src/scripts of this project's source distribution starting from version 1.0.2 to automate the above steps. Supply the hostname of the Maven repository that gives the error, e.g.

    ./mvn_import_cacert repo.maven.apache.org

or

    ./mvn_import_cacert oss.sonatype.og

You will be prompted for the password of the JRE's cacert keystore. The default password is **changeit**

## Dependencies
mvn_import_cacert requires the following packages:
* Perl 5
* OpenSSL
* Maven
* ca-certificates or openssl-certs, depending on distribution

In Ubuntu/Debian, use the following command to install all prerequisites:

    sudo apt-get install perl openssl maven ca-certificates

The script has been tested on Windows **with Cygwin** (not ActiveState Perl), Ubuntu and SLES. Other Linux distros and Unix flavours may work as well.
## Usage
    Usage: ./mvn_import_cacert [OPTION]... HOSTNAME[:PORT]

    Import trusted CA certificate from local storage into Java runtime
    so that HOSTNAME's SSL/TLS server certificate can be validated

    Arguments:
        HOSTNAME         Hostname of Maven repository
        PORT             HTTPS port of Maven repository. Default: 443

    Options:
        -d, --dirs       Directories to search for local CA certificates.
                         Default: /etc/ssl/certs
                         This option can be specified multiple times, e.g.
                         -d /usr/share/ca-certificates -d /etc/pki

        -v, --verbose    Turn on debugging messages on STDERR

        -h, --help       Display this help message and exit

    Examples:
        mvn_import_cacert oss.sonatype.org

            Retrieve SSL certificate chain from oss.sonatype.org:443.
            Look up corresponding root CA certficate in the default
            local directory /etc/ssl/certs and import it into the
            jre/lib/security/cacerts keystore of the Java runtime.

        mvn_import_cacert private.mycompany.internal:8443 \
            -d /usr/local/share/ca-certificates

            Same for a private Intranet Maven repository using
            a non-standard HTTPS port. Looks for a matching root
            CA certificate underneath /usr/local/share/ca-certificates
            instead of the default directory.