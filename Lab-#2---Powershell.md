First thing we did was create aliases:<br>
Test Alias: Set-alias -name ifconfig -value ipconfig<br><br>
The Alias I did was "Set-Alias -name read -value type"<br>
I created a test directory (mkdir) and a test file (New-Item "testfile.txt" -ItemType "File" -Value "TEST FILE") to make sure this alias worked.<br>

I also made a function in Powershell:<br>
<img width="521" height="85" alt="image" src="https://github.com/user-attachments/assets/9ae225f6-d2f8-43b9-b36e-e55855f9b91c" />
<br>
The function takes in 1 parameter, name, which is used to write out a message addressed to that name.<br>