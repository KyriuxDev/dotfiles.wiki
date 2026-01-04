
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
<img width="1080" height="433" alt="imagen" src="https://github.com/user-attachments/assets/92b30214-5143-453e-a2f6-f2941d0020c5" />

<img width="1080" height="433" alt="imagen" src="https://github.com/user-attachments/assets/4b5eb3a4-f6af-4a73-8748-547a309578e0" />

<img width="1080" height="433" alt="imagen" src="https://github.com/user-attachments/assets/c55a66ad-c2d1-45fe-94b7-53895db73370" />

Set-SmbClientConfiguration -EnableInsecureGuestLogons $true -Force

Set-SmbClientConfiguration -RequireSecuritySignature $false -Force

Set-SmbServerConfiguration -RequireSecuritySignature $false -Force 
