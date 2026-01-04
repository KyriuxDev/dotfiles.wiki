
## 🛠️ Fase 3: Tooling de Desarrollo (Kyriux Stack)

Configuración de las herramientas esenciales para mi flujo de trabajo diario:

```bash
# Herramientas de compilación y editores
apt install build-essential neovim bash-completion fonts-inter-ui

```


## Qemu

``` bash
sudo apt update && sudo apt upgrade
egrep -c '(vmx|svm)' /proc/cpuinfo
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER
sudo reboot
groups
kyriux@debian:~$ groups
kyriux cdrom floppy sudo audio dip video plugdev users netdev bluetooth libvirt kvm
kyriux@debian:~$ sudo systemctl status libvirt
[sudo] contraseña para kyriux: 
Unit libvirt.service could not be found.
kyriux@debian:~$ sudo systemctl status libvirtd
○ libvirtd.service - libvirt legacy monolithic daemon
     Loaded: loaded (/usr/lib/systemd/system/libvirtd.service; enabled; preset:>
     Active: inactive (dead) since Sat 2026-01-03 14:16:09 CST; 28s ago
   Duration: 2min 55ms
 Invocation: bbd9312f818f4dc9a5f6083806d43bb7
TriggeredBy: ● libvirtd-ro.socket
             ● libvirtd.socket
             ● libvirtd-admin.socket
       Docs: man:libvirtd(8)
             https://libvirt.org/
    Process: 944 ExecStart=/usr/sbin/libvirtd $LIBVIRTD_ARGS (code=exited, stat>
   Main PID: 944 (code=exited, status=0/SUCCESS)
   Mem peak: 19.7M
        CPU: 193ms

ene 03 14:14:09 debian systemd[1]: Starting libvirtd.service - libvirt legacy m>
ene 03 14:14:09 debian systemd[1]: Started libvirtd.service - libvirt legacy mo>
ene 03 14:16:09 debian systemd[1]: libvirtd.service: Deactivated successfully.
kyriux@debian:~$ sudo systemctl start libvirtd
kyriux@debian:~$ sudo systemctl status libvirtd
● libvirtd.service - libvirt legacy monolithic daemon
     Loaded: loaded (/usr/lib/systemd/system/libvirtd.service; enabled; preset:>
     Active: active (running) since Sat 2026-01-03 14:17:03 CST; 2s ago
 Invocation: 0d7ef8d856c7470b8d06edd8fb1200f7
TriggeredBy: ● libvirtd-ro.socket
             ● libvirtd.socket
             ● libvirtd-admin.socket
       Docs: man:libvirtd(8)
             https://libvirt.org/
   Main PID: 3070 (libvirtd)
      Tasks: 21 (limit: 32768)
     Memory: 6.6M (peak: 9M)
        CPU: 199ms
     CGroup: /system.slice/libvirtd.service
             └─3070 /usr/sbin/libvirtd --timeout 120

ene 03 14:17:03 debian systemd[1]: Starting libvirtd.service - libvirt legacy m>
ene 03 14:17:03 debian systemd[1]: Started libvirtd.service - libvirt legacy mo>
lines 1-18/18 (END)

```

## Webmin
~~~
kyriux@debian:~$ curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
sudo sh webmin-setup-repo.sh
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 19737  100 19737    0     0  95211      0 --:--:-- --:--:-- --:--:-- 94889
Setup Webmin stable repository? (y/N) y
  Downloading Webmin Developers key ..
  .. done
  Installing Webmin Developers key ..
  .. done
  Setting up Webmin stable repository ..
  .. done
  Cleaning repository metadata ..
  .. done
  Downloading repository metadata ..
  .. done
Webmin and Usermin can be installed with:
  apt-get install --install-recommends webmin usermin
kyriux@debian:~$ 
kyriux@debian:~$ sudo apt-get install webmin --install-recommends
~~~

Access

After successful Webmin installation, you can access its interface by entering https://<Your-Server-IP>:10000 in your browser. Check that your firewall configuration allows access through port 10000.

## VirtualManager

~~~
kyriux@debian:~$ sudo virsh net-list --all
[sudo] contraseña para kyriux: 
 Nombre    Estado     Inicio automático   Persistente
-------------------------------------------------------
 default   inactivo   no                  si

kyriux@debian:~$ sudo virsh net-start default
La red default se ha iniciado

kyriux@debian:~$ sudo virsh net-list --all
 Nombre    Estado   Inicio automático   Persistente
-----------------------------------------------------
 default   activo   no                  si

kyriux@debian:~$ sudo virsh net-autostart default
La red default ha sido marcada para iniciarse automáticamente

kyriux@debian:~$ sudo virsh net-list --all
 Nombre    Estado   Inicio automático   Persistente
-----------------------------------------------------
 default   activo   si                  si

kyriux@debian:~$ 

~~~

<img width="1365" height="336" alt="imagen" src="https://github.com/user-attachments/assets/5512b33b-ac5e-475b-8f85-e39eab904c2a" />

## Samba

~~~
kyriux@debian:~$ sudo aptitude install samba
Se instalarán los siguiente paquetes NUEVOS:      
  attr{a} samba{b} samba-common{a} 
0 paquetes actualizados, 3 nuevos instalados, 0 para eliminar y 0 sin actualizar.
Necesito descargar 1 436 kB de ficheros. Después de desempaquetar se usarán 6 028 kB.
No se satisfacen las dependencias de los siguientes paquetes:
 samba : Depende: samba-common-bin (= 2:4.22.6+dfsg-0+deb13u1) pero no es instalable
         Depende: samba-libs (= 2:4.22.6+dfsg-0+deb13u1) but 2:4.23.4+dfsg-1~bpo13+1 is installed
Las acciones siguientes resolverán estas dependencias

     Mantener los paquetes siguientes en la versión actual:
1)     samba [Sin instalar]                                



¿Acepta esta solución? [Y/n/q/?]n
Las acciones siguientes resolverán estas dependencias

     Instalar los paquetes siguientes:                                          
1)     samba-common-bin [2:4.22.6+dfsg-0+deb13u1 (stable)]                      

     Desactualizar los paquetes siguientes:                                     
2)     libldb2 [2:2.11.0+samba4.23.4+dfsg-1~bpo13+1 (now, stable-backports) -> 2
3)     libsmbclient0 [2:4.23.4+dfsg-1~bpo13+1 (now, stable-backports) -> 2:4.22.
4)     samba-libs [2:4.23.4+dfsg-1~bpo13+1 (now, stable-backports) -> 2:4.22.6+d

     Leave the following dependencies unresolved:                               
5)     samba-common-bin recomienda python3-samba                                



¿Acepta esta solución? [Y/n/q/?]y
Se DESACTUALIZARÁN los siguientes paquetes:
  libldb2 libsmbclient0 samba-libs 
Se instalarán los siguiente paquetes NUEVOS:
  attr{a} samba samba-common{a} samba-common-bin{a} 
0 paquetes actualizados, 4 nuevos instalados, 3 desactualizados, 0 para eliminar y 0 sin actualizar.
Necesito descargar 9 087 kB de ficheros. Después de desempaquetar se usarán 11.0 MB.
¿Quiere continuar? [Y/n/?] y
Des: 1 http://deb.debian.org/debian trixie/main amd64 samba-common all 2:4.22.6+dfsg-0+deb13u1 [61.5 kB]
Des: 2 http://deb.debian.org/debian trixie/main amd64 libsmbclient0 amd64 2:4.22.6+dfsg-0+deb13u1 [97.7 kB]
Des: 3 http://deb.debian.org/debian trixie/main amd64 samba-libs amd64 2:4.22.6+dfsg-0+deb13u1 [6 043 kB]
Des: 4 http://deb.debian.org/debian trixie/main amd64 libldb2 amd64 2:2.11.0+samba4.22.6+dfsg-0+deb13u1 [178 kB]
Des: 5 http://deb.debian.org/debian trixie/main amd64 samba-common-bin amd64 2:4.22.6+dfsg-0+deb13u1 [1 332 kB]
Des: 6 http://deb.debian.org/debian trixie/main amd64 samba amd64 2:4.22.6+dfsg-0+deb13u1 [1 331 kB]
Des: 7 http://deb.debian.org/debian trixie/main amd64 attr amd64 1:2.5.2-3 [44.0 kB]
Descargados 9 087 kB en 2s (5 890 kB/s)
Seleccionando el paquete samba-common previamente no seleccionado.
(Leyendo la base de datos ... 144736 ficheros o directorios instalados actualmente.)
Preparando para desempaquetar .../0-samba-common_2%3a4.22.6+dfsg-0+deb13u1_all.deb ...
Desempaquetando samba-common (2:4.22.6+dfsg-0+deb13u1) ...
dpkg: atención: downgrading libsmbclient0:amd64 (2:4.23.4+dfsg-1~bpo13+1) to (2:4.22.6+dfsg-0+deb13u1)
Preparando para desempaquetar .../1-libsmbclient0_2%3a4.22.6+dfsg-0+deb13u1_amd64.deb ...
Desempaquetando libsmbclient0:amd64 (2:4.22.6+dfsg-0+deb13u1) sobre (2:4.23.4+dfsg-1~bpo13+1) ...
dpkg: atención: downgrading samba-libs:amd64 (2:4.23.4+dfsg-1~bpo13+1) to (2:4.22.6+dfsg-0+deb13u1)
Preparando para desempaquetar .../2-samba-libs_2%3a4.22.6+dfsg-0+deb13u1_amd64.deb ...
Desempaquetando samba-libs:amd64 (2:4.22.6+dfsg-0+deb13u1) sobre (2:4.23.4+dfsg-1~bpo13+1) ...
dpkg: atención: downgrading libldb2:amd64 (2:2.11.0+samba4.23.4+dfsg-1~bpo13+1) to (2:2.11.0+samba4.22.6+dfsg-0+deb13u1)
Preparando para desempaquetar .../3-libldb2_2%3a2.11.0+samba4.22.6+dfsg-0+deb13u1_amd64.deb ...
Desempaquetando libldb2:amd64 (2:2.11.0+samba4.22.6+dfsg-0+deb13u1) sobre (2:2.11.0+samba4.23.4+dfsg-1~bpo13+1) ...
Seleccionando el paquete samba-common-bin previamente no seleccionado.
Preparando para desempaquetar .../4-samba-common-bin_2%3a4.22.6+dfsg-0+deb13u1_amd64.deb ...
Desempaquetando samba-common-bin (2:4.22.6+dfsg-0+deb13u1) ...
Seleccionando el paquete samba previamente no seleccionado.
Preparando para desempaquetar .../5-samba_2%3a4.22.6+dfsg-0+deb13u1_amd64.deb ...
Desempaquetando samba (2:4.22.6+dfsg-0+deb13u1) ...
Seleccionando el paquete attr previamente no seleccionado.
Preparando para desempaquetar .../6-attr_1%3a2.5.2-3_amd64.deb ...
Desempaquetando attr (1:2.5.2-3) ...
Configurando attr (1:2.5.2-3) ...
Configurando samba-common (2:4.22.6+dfsg-0+deb13u1) ...
Creating config file /etc/samba/smb.conf with new version
Configurando libldb2:amd64 (2:2.11.0+samba4.22.6+dfsg-0+deb13u1) ...
Configurando samba-libs:amd64 (2:4.22.6+dfsg-0+deb13u1) ...
Configurando samba-common-bin (2:4.22.6+dfsg-0+deb13u1) ...
Configurando libsmbclient0:amd64 (2:4.22.6+dfsg-0+deb13u1) ...
Configurando samba (2:4.22.6+dfsg-0+deb13u1) ...
Created symlink '/etc/systemd/system/smb.service' → '/usr/lib/systemd/system/smbd.service'.
Created symlink '/etc/systemd/system/multi-user.target.wants/smbd.service' → '/usr/lib/systemd/system/smbd.service'.
Created symlink '/etc/systemd/system/nmb.service' → '/usr/lib/systemd/system/nmbd.service'.
Created symlink '/etc/systemd/system/multi-user.target.wants/nmbd.service' → '/usr/lib/systemd/system/nmbd.service'.
Procesando disparadores para man-db (2.13.1-1) ...
Procesando disparadores para libc-bin (2.41-12) ...
                                                  
kyriux@debian:~$ sudo chmod -R 777 /home/kyriux/Documentos/Compartido
kyriux@debian:~$ host name
kyriux@debian:~$ hostname
debian
kyriux@debian:~$ ping 192.168.122.83
PING 192.168.122.83 (192.168.122.83) 56(84) bytes of data.
64 bytes from 192.168.122.83: icmp_seq=1 ttl=128 time=0.344 ms
64 bytes from 192.168.122.83: icmp_seq=2 ttl=128 time=0.304 ms
^C
--- 192.168.122.83 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1016ms
rtt min/avg/max/mdev = 0.304/0.324/0.344/0.020 ms
kyriux@debian:~$ 


~~~
<img width="1080" height="433" alt="imagen" src="https://github.com/user-attachments/assets/92b30214-5143-453e-a2f6-f2941d0020c5" />

<img width="1080" height="433" alt="imagen" src="https://github.com/user-attachments/assets/4b5eb3a4-f6af-4a73-8748-547a309578e0" />

<img width="1080" height="433" alt="imagen" src="https://github.com/user-attachments/assets/c55a66ad-c2d1-45fe-94b7-53895db73370" />

Set-SmbClientConfiguration -EnableInsecureGuestLogons $true -Force

Set-SmbClientConfiguration -RequireSecuritySignature $false -Force

Set-SmbServerConfiguration -RequireSecuritySignature $false -Force 
