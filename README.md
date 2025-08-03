# Linux-Project-1-Set-up-a-Linux-VM-and-Create-Users-for-a-Small-Company

#Company: TechNova Inc.

#Roles:

Admins: Alice, Bob

Developers: Carol, Dave

Interns: Eve

#Create Groups
sudo groupadd admins
sudo groupadd developers
sudo groupadd interns

#Create Users and Assign to Groups
sudo adduser alice
sudo usermod -aG admins alice

sudo adduser bob
sudo usermod -aG admins bob

sudo adduser carol
sudo usermod -aG developers carol

sudo adduser dave
sudo usermod -aG developers dave

sudo adduser eve
sudo usermod -aG interns eve

#Verify Setup
getent group admins
getent group developers
getent group interns
