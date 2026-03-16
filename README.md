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
