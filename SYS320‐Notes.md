## Identity and Permissions in Linux
ID - returns uid, group id, primary group, and what groups you belong to.<br>
ls -l outputs a full list of permissions for:
-rwx rwx rwx
* File(read, write Execute
* Directory(list contents, creat/delete/rename entries, traverse/access)<br>
```
rwx rwx rwx
|    |   |__ other
|    |__ group
|__owner
```

Permissions as numbers:<br>
r = 4<br>
w = 2<br>
x = 1<br>
owner permissions = 4 + 2 + 1 = 7<br>

To change permissions:<br>
chmod 754 file.txt<br>
* owner = rwx<br>
* group = r-x<br>
* other = r--<br>

You need admin permissions to change the permissions of the file.<br>