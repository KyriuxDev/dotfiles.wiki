# 🌀 Debian Build Log: The Kyriux Way

> Guía de construcción de mi entorno de desarrollo

## 🏁 Fase 1: La Base (Debian Stable)

Ocupamos una instalación limpia de debian, sin entorno de escritorio ni nada, solamente terminal

```bash
# Actualización inicial
apt update && apt upgrade -y
```

## 🖥️ Fase 2: Entorno Gráfico Minimalista

Para mantener la ligereza, opté por **Gnome-Core** omitiendo los paquetes recomendados (juegos, utilidades extra, etc.).

```bash
# Instalación del núcleo de GNOME y el servidor de video
sudo apt install --no-install-recommends gnome-core
```
Igualmente fix del error de wifi Qualcom Atheros QAC877(creo)

~~~
# Verifica el estado actual
nmcli device status

# Asegúrate de que la interfaz esté habilitada
sudo nmcli radio wifi on

# Reactiva la interfaz
sudo ip link set wlp2s0 up

# Escanea redes manualmente
sudo nmcli device wifi rescan

# Lista las redes disponibles
nmcli device wifi list

# Si después de esto sigue sin detectar redes, reinicia NetworkManager:
sudo systemctl restart NetworkManager

# Y si aún no funciona, un reinicio completo del sistema suele resolver cualquier estado inconsistente:
sudo reboot
~~~
 

El problema era un conflicto de gestión de red. Tenías dos sistemas intentando controlar tu tarjeta WiFi al mismo tiempo:

1. `/etc/network/interfaces` (sistema tradicional de Debian)

- Configuración manual y estática
- Se activa al arrancar el sistema
- No tiene interfaz gráfica


2. `NetworkManager` (sistema moderno usado por GNOME)

- Gestión dinámica y automática
- Tiene interfaz gráfica
- Necesita control exclusivo de las interfaces

**Lo que pasaba:**
Cuando interfaces gestiona una interfaz de red, NetworkManager la detecta pero la marca como "sin gestión" (unmanaged) para evitar conflictos. Por eso no aparecían las redes WiFi en GNOME - NetworkManager veía la tarjeta pero no podía controlarla.

**La solución:**
Al comentar las líneas de wlp2s0 en /etc/network/interfaces, le dijiste al sistema tradicional que dejara de gestionar el WiFi, permitiendo que NetworkManager tomara el control completo. Ahora solo hay un gestor activo, y GNOME puede usar su interfaz gráfica normalmente.

### Control de ventanas 

Instalar retoques

~~~ bash
sudo apt install gnome-tweaks
~~~

### Instalación de xorg y xinit

#### ¿Qué instalé?
- **xorg**: Servidor gráfico que permite mostrar interfaces visuales
- **xinit**: Herramienta para iniciar el servidor X manualmente

#### ¿Para qué sirve?
Proporciona la base del sistema gráfico en Linux. Sin xorg, solo tendrías terminal de texto.

Crea manualmente el archivo de sesión de GNOME en X11:
```
sudo nano /usr/share/xsessions/gnome-xorg.desktop
```

Y agrega este contenido:
```
[Desktop Entry]
Name=GNOME on Xorg
Comment=This session logs you into GNOME
Exec=env GNOME_SHELL_SESSION_MODE=classic gnome-session --session=gnome
TryExec=gnome-session
Type=Application
DesktopNames=GNOME
X-GDM-SessionRegisters=true
```

#### Uso típico
Permite usar entornos de escritorio o gestores de ventanas para tener una interfaz gráfica.

## 🛠️ Fase 3: Tooling de Desarrollo (Kyriux Stack)

Configuración de las herramientas esenciales para mi flujo de trabajo diario:

```bash
# Herramientas de compilación y editores
apt install build-essential neovim bash-completion fonts-inter-ui

```

## 🚀 Optimizaciones Finales

* **Monitorización:** `apt install htop fastfetch`.
---

**Resultado Final:** Un sistema Debian robusto, con un uso de RAM en reposo menor a 1.5 GB, listo para la producción.

---