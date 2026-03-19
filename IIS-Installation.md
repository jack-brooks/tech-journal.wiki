Downloaded IIS by following this path:<br>
Control Panel > Programs > Programs and Features > Turn Windows features on or off > check Internet Information Services

Tested that it's there by going to http://localhost<br>
***
Created a site by going to IIS Manager and right clicking sites and pressing Add Website<br>
(physical path is set to C:\inetpub\SEC260Site)<br>
((SEC260Site was created from browse))<br>

Start Website Immediately on port 80 (the defaults)<br>
Stop Default Web Site and start new site.
***
On new site double click Authentication > Anonymous Authentication > Check Application pool identity<br>
This allows anonymous users to access website.