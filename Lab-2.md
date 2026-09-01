Example commands:<br>
echo "first line" > text.txt <br>
echo "second line" >> text.txt <br>

">" means that it will write/overwrite what is in the file<br>
">>" means that it will attach to the end of the text that is already in the file<br>

### Creating links
Example commands:<br>
ln -s original.txt shortcut.txt<br>
ln original.txt hardlink.txt<br>

A softlink (ln -s) points to original.txt while a hardlink (ln) points to the original data, so basically copies it.<br>

If original.txt gets deleted, the softlink will no longer work but the hardlink will!<br>

## Other commands:<br>
ls -i: shows inode number<br>
ls -li: shows detailed information with inode number<br>