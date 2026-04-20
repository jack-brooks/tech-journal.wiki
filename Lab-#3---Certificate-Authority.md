## On your Server Manager:
Go to Manage, then using the Add Roles and Features tab, install the Active Directory Certificate Services feature. In the ADCS tab select Certificate Authority and Certificate Authority Web Enrollment. Navigate to Install.<br>

After Installation you can navigate to your notifications (the flag icon) and configure your ADCS. In Role Services select Certification Authority and Certification Authority Web Enrollment. The rest will be the default options.<br>

Navigate to localhost/CertSrv<br>
_If you can't access /CertSrv..._<br>
I ran into the issue where it required SSL but when I tried https, localhost refused to connect.<br>
To Fix: go to Server Manager -> IIS -> IIS Manager -> Sites -> Default Web Site -> CertServ -> SSL Settings -> Uncheck "Require SSL"<br>
<img width="1343" height="762" alt="image" src="https://github.com/user-attachments/assets/40400c32-7f6b-44b5-8086-034b02c84a84" /><br>

Once you've reached /CertSrv go to your rocky machine, or SSH into it.<br>
Install Apache or Nginx, I used Apache.<br>