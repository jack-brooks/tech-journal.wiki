Creating the directories:
sudo mkdir ...

' about

' locations

' specials

' locations/Montreal

' locations/Detroit

' locations/Berlin

' locations/Burlington

ls to check directories are there
ls locations to check locations

creating index.html files:
cd /var/www/html/about
vi index.html

--- repeat for each directory ---

cd to each directory and type "vi index.html"
in each roughly follow this structure:

< html >

< head >

< title >

TITLE

< /title >

< /head >

< body >

< h1 >optional header< /h1 >

BODY

Links:

< a href="/something or other/index.html">PAGE< /a >< br >

(add more links if needed)

< a href="http://YOUR_IP">Home Page< /a >< br >

< /body>

< /html>

