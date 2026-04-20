## On your Server Manager:
Go to Manage, then using the Add Roles and Features tab, install the Active Directory Certificate Services feature. In the ADCS tab select Certificate Authority and Certificate Authority Web Enrollment. Navigate to Install.<br>

After Installation you can navigate to your notifications (the flag icon) and configure your ADCS. In Role Services select Certification Authority and Certification Authority Web Enrollment. The rest will be the default options.<br>

Navigate to localhost/CertSrv<br>
_If you can't access /CertSrv..._<br>
I ran into the issue where it required SSL but when I tried https, localhost refused to connect.<br>
To Fix: go to Server Manager -> IIS -> IIS Manager -> Sites -> Default Web Site -> CertServ -> SSL Settings -> Uncheck "Require SSL"<br>

