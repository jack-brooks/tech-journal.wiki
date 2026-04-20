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
Also install mod_ssl as well as openssl.<br>
Add ports 80 and 443<br>
<img width="736" height="90" alt="image" src="https://github.com/user-attachments/assets/e21bc313-6853-49f8-a56d-46d6dd8b70b3" /><br>
Start and enable Apache with systemctl:<br>
<img width="629" height="48" alt="image" src="https://github.com/user-attachments/assets/b3586c0d-210a-4e6e-afe2-178cf0f0f894" /><br>
Update your firewall:<br>
<img width="882" height="135" alt="image" src="https://github.com/user-attachments/assets/4f172d78-a340-44c1-ad44-387560480d77" /><br>

Now, we are going to create a Certificate Signing Request using OpenSSL<br>
COMMAND: sudo openssl req -new -newkey rsa:2048 -nodes -keyout key_name.key -out certificate_request_name.csr<br>
ls to verify they're there.<br>

(this parts easier through ssh)<br>
cat your .csr file and copy ALL of it.<br>
Go to your CA website and request a certificate.<br>
Paste the text from your .csr file and select the web server template/<br>
Download it as BASE-64 encoded. Open it in notepad so you can copy it.<br>
Go back to your linux machine and paste the text in a new .crt file.<br>

To start using this cert edit /etc/httpd/conf.d/ssl.conf and update these lines:
SSLCertificateFile /etc/ssl/certs/cert_name.crt<br>
SSLCertificateKeyFile /etc/ssl/private/key_name.key<br>

Now you should be able to access your linux machine's website through a browser and view your certificate details!
Write and quit then restart httpd.<br>