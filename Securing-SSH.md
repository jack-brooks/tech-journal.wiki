sudo vim /etc/ssh/sshd_config to edit the file to deny root permissions

change #PermitRootLogin to PermitRootLogin no

sudo systemctl restart sshd to confirm changes

journal ctl -u sshd to check sshd logs

