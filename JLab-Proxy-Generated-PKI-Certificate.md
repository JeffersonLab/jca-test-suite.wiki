Jefferson Lab has a proxy server which intercepts TLS requests and generates a "fake" certificate in order to read all traffic.  This causes issues with lots of software including the Gradle build tool, as it will attempt to download dependencies for a project (libraries) from the Internet and this will often fail because a bogus PKI certificate is detected.  The error looks like this:

> Exception in thread "main" javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target

In this case the fix is to add the JLab self-signed certificate to the Java trust store.  This can be done like so (assumes Windows):

> {JAVA_HOME}\bin\keytool.exe -importcert -file JLabCA.crt -alias JLab -keystore {JAVA_HOME}\lib\security\cacerts

The JLabCA.crt can be download from here: http://pki.jlab.org/JLabCA.crt