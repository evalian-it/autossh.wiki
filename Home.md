yes | ssh-keygen -b 4096 -t rsa -f /home/kali/.ssh/id_rsa -q -N ""


systemctl enable ssh


ssh-keygen -f "/root/.ssh/known_hosts" -R "[localhost]:6668"

ssh -L 6668:localhost:6667 root@[ip]

ssh kali@localhost -p 6668