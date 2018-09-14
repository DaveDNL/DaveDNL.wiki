This article gives the steps to add a Trusted SSL Certificate to Sophos United Threat Management (UTM) 9.

Step 1 - Combine Generated Cert with CA Cert/s
* `cat cabundle.crt certificate.crt > combined.crt`

Step 2 - Convert CRT to P12
* `openssl pkcs12 -export -in combined.crt -inkey [private key file name].key -out [your filename].p12`<br>

**A Password Must be Entered** Or when you attempt to upload the certificate to the UTM it will error.

Step 3 - Import on your UTM
1. Open UTM Web Console
1. Browse to Webserver Protection | Certificate Management | Certificates
1. Select New Certificate
1. Name the Certificate
 i.e. www.domain.com
1. Select Method | Upload
1. Select File Type | PKCS#12 (Cert+CA)
1. Select File
1. Browse to file folder icon
1. Select Choose File
1. Browse local system for .p12 file
1. Select Open | Start Upload
1. Enter Password set during conversion
1. Save

Step 4 - Activate the certificate for your admin portal
1. Click on Management
1. WebAdmin Settings
1. HTTPS Certificate
1. Under "Choose WebAdmin/User Portal Certificate" you select the imported certificate