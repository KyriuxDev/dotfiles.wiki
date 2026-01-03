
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
```


