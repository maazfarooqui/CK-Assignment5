Assignment 5
-Maaz Ahmad Farooqui

Q1) command to get process list : atop
        command to kill the process : kill <pid> (37741 in this case)

or

ps aux --sort=-%mem | head
kill 166993






Q2) creating a user : sudo adduser devops
        granting sudo privileges: sudo usermod -aG sudo devops




      



Q3)  sudo apt install
sudo apt install openssh-server
sudo systemctl start ssh
sudo systemctl enable ssh
sudo systemctl status ssh

scp -rf Documents/remotedir navneet-tiwari@10.1.210.42:/home/navneet-tiwari/Documents

Q4) ps aux |grep java > javafile.txt

Q5)

ssh-keygen -t rsa -b 4096 -C "my first key pair"
Generating public/private rsa key pair.
Enter file in which to save the key (/home/maaz-ahmad-farooqui/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/maaz-ahmad-farooqui/.ssh/id_rsa
Your public key has been saved in /home/maaz-ahmad-farooqui/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:WMb37aOO8ICtLZtNv/BNZYmCz3GPiSs9YTYllNT3MRw my first key pair
The key's randomart image is:
+---[RSA 4096]----+
|         ..o  .  |
|       .  o .E.+ |
|        +..  ...o|
|       + o...o ..|
|      . S oo+ =  |
|       o o== B   |
|      . *++o+ +  |
|      .*.Bo= . . |
|      +oo.B++    |
+----[SHA256]-----+



 maaz-ahmad-farooqui@CK-maazahmadfarooqui:~/Documents$ ssh-copy-id navneet-tiwari@10.1.210.42
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
navneet-tiwari@10.1.210.42's password: 

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'navneet-tiwari@10.1.210.42'"
and check to make sure that only the key(s) you wanted were added.

maaz-ahmad-farooqui@CK-maazahmadfarooqui:~/Documents$ ssh navneet-tiwari@10.1.210.42
Welcome to Ubuntu 24.04.3 LTS (GNU/Linux 6.14.0-35-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

11 additional security updates can be applied with ESM Apps.
Learn more about enabling ESM Apps service at https://ubuntu.com/esm

Last login: Wed Nov  5 16:29:41 2025 from 10.1.210.1

Q6) grep “error” /var/log/syslog > errors_found.txt

Q7) sudo find /etc -type f -name ".conf" | sort > ~/conf_list.txt

Q8) sudo cut -d: -f7 /etc/passwd | uniq | wc -l > shell_count.txt

Q9) vim demo.txt
        i→ for insert mode
        esc→ to toggle between modes
       :w → to overwrite changes
      :wq to save and quit
      :q to quit

Q10) devops@CK-maazahmadfarooqui:/home/maaz-ahmad-farooqui$ passwd
Changing password for devops.
Current password: 
New password: 
Retype new password: 
Sorry, passwords do not match.
New password: 
Retype new password: 
passwd: password updated successfully

sudo reboot

Q11) sudo apt update

maaz-ahmad-farooqui@CK-maazahmadfarooqui:~/Downloads$ sudo apt install /mysql-workbench-community_8.0.44-1ubuntu24.04_amd64.deb

Q12) maaz-ahmad-farooqui@CK-maazahmadfarooqui:~/Documents$ scp PPTs.tar.gz navneet-tiwari@10.1.210.42:/home/navneet-tiwari/Documents
navneet-tiwari@10.1.210.42's password: 
PPTs.tar.gz                                   100%    0     0.0KB/s   00:00 

tar -xvxf PPTs.tar.gz


 