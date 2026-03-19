practica I
sudo apt update
sudo apt install nfs-kernel-server -y

sudo mkdir /srv/OS3
cd /srv/OS3
for i in {1..100}; do touch Adrian$i.txt; done
ls
sudo chmod 777 /srv/OS3
sudo chown -R nobody:nogroup /srv/OS3
sudo nano /etc/exports
/srv/OS3 192.168.***.**/24(rw,sync,no_subtree_check)/24
sudo exportfs -a
sudo systemctl restart nfs-kernel-server
sudo exportfs -v

pasar al clone cliente 
sudo apt update
sudo apt install nfs-common -y
sudo mkdir -p /mnt/OS3
sudo mount 192.168.***.**:/srv/OS3 /mnt/OS3
ls /mnt/OS3
para montaje automatico
sudo nano /etc/fstab
192.168.***.**:/srv/OS3  /mnt/OS3  nfs  defaults  0  0
sudo reboot
ls /mnt/OS3
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
PRACTICA II 
sudo systemctl status samba  
sudo mkdir -p /srv/sambashared
sudo groupadd sambashare
crear usuario
sudo useradd -M -s /sbin/nologin adrian1
sudo usemod -aG sambashare adrian1
creaer contraseña    sudo smbpasswd -a Adrian 
 sudo chown -R adrian1:sambashare /srv/samba/shared 
sudo chmod -R 2770 /srv/samba/shared
sudo nano /etc/dsmbs/smb.conf ir al final 
agregar [shared]
    path = /srv/samba/shared
    browseable = yes
    writable = yes
    valid users = @sambashare
    create mask = 0660
    directory mask = 2770

sudo systemctl restart smdb
cd /srv/samba/shared
sudo su despues hacer for I in $(seq 1 100); do touch adrian$i,txt
ls 
 despues ir a windows vm para mapear this pc en explorer  darle a computer  clin map network drive 
 poner en el buscacador \\192.168.***.**\shared 
  Adrian1 y la contraseña de usuario 

ir a  Debian sudo chown -R adrian1:sambashare /srv/samba/shared
sudo chmod -R 7770 /srv/samba/shared
despues ir a maquina windows buscar Adrian 99 selecionar y pegar  el zumzum de la carabela
ir a Debian ls y cat adrian99.txt para ver 
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////
practica III
su
date
sudo apt update && sudo apt upgrade -y
sudo apt install samba krb5-user winbind smbclient dnsutils -y
Durante la instalación de Kerberos

Default Kerberos realm: SO3.INET solo una vez
enter y enter 
crear el dominio 
sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.back

sudo samba-tool domain provision --use-rfc2307 --interactive

Realm	SO3.INET
Domain	SO3 enter vacio 
Server Role	dc enter vacio 
DNS backend	SAMBA_INTERNAL enter vacio 
DNS forwarder IP poner 	8.8.8.8
Administrator password	carlos@26
iniciar servicio active directory 
sudo systemctl stop smbd nmbd winbind
sudo systemctl disable smbd nmbd winbind

sudo systemctl unmask samba-ad-dc
sudo systemctl enable samba-ad-dc
sudo systemctl start samba-ad-dc
sudo systemctl status samba-ad-dc
para revisiar el control del dominio 
sudo samba-tool domain info 127.0.0.1
crear el usuario para windows 
sudo samba-tool user create lanegracubana 2024-1251cc
lista disponibles 
sudo samba-tool user list

sudo nano /etc/resolv.conf

borramos todo

poner search SO3.INET
 poner nameserver 127.0.0.1
para ver si el DNS funciona 
host -t A so3.inet


 en el  CMD windows  ejecuta:

ipconfig /flushdns
nslookup so3.inet
ping so3.inet
para unir el windows  al dominide samba 
window + r  sysdm.cpl
ir a cambiar seleccionar el dominio  

SO3.INET
ok
Usuario: Administrator
Contraseña: carlos@26  
SO3\lanegracubana contraseña 2024-1251cc
