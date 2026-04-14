

## 1. Fundamentos de Hardware y Entorno de Arranque
- [ ] 1.1 ISO de Arch Linux (Imagen de instalación)
- [ ] 1.2 Entorno Live (Live Mode)
- [ ] 1.3 BIOS vs. UEFI
- [ ] 1.4 Modo de arranque (Boot Mode)
- [ ] 1.5 TTY (Teletipo / Consolas virtuales)

## 2. Almacenamiento y Estructura de Datos
- [ ] 2.1 GPT vs. MBR
- [ ] 2.2 Tabla de particiones
- [ ] 2.3 Sistemas de archivos (Ext4, Btrfs, XFS, FAT32)
- [ ] 2.4 Inodos (Estructura de archivos)
- [ ] 2.5 Partición del sistema EFI (ESP)
- [ ] 2.6 Swap (Memoria de intercambio)
- [ ] 2.7 LVM (Logical Volume Management)
- [ ] 2.8 LUKS (Cifrado de disco)
- [ ] 2.9 TRIM (Optimización para SSD)
- [ ] 2.10 RAID por software (mdadm)

## 3. Proceso de Instalación y Preparación Base
- [ ] 3.1 Puntos de montaje (Mount points)
- [ ] 3.2 Jerarquía de directorios (Root, Home, Boot)
- [ ] 3.3 Mirrorlist (Lista de espejos) y Mirror Ranking
- [ ] 3.4 Pacstrap (Script de instalación de base)
- [ ] 3.5 Mount Flags (Opciones de montaje: noatime, rw, nodev)
- [ ] 3.6 fstab (File Systems Table)

## 4. Configuración del Sistema Core (Post-Instalación)
- [ ] 4.1 chroot (Change Root / arch-chroot)
- [ ] 4.2 Zona horaria (Timezone)
- [ ] 4.3 Localización y Generación de Locales (locale-gen)
- [ ] 4.4 Configuración de teclado (vconsole.conf)
- [ ] 4.5 Hostname (Nombre de la máquina)
- [ ] 4.6 Gestión de usuarios y Grupos
- [ ] 4.7 Contraseña de Root
- [ ] 4.8 Privilegios de Sudo y Visudo

## 5. El Kernel y el Proceso de Boot
- [ ] 5.1 Kernel de Linux (linux, linux-lts, linux-zen)
- [ ] 5.2 Firmware (linux-firmware)
- [ ] 5.3 Módulos del núcleo (Kernel Modules)
- [ ] 5.4 Monolítico vs. Microkernel
- [ ] 5.5 initramfs (Initial RAM Filesystem) y mkinitcpio
- [ ] 5.6 Microcódigo (Actualizaciones de seguridad Intel/AMD)
- [ ] 5.7 Cargador de arranque (Bootloader: GRUB, systemd-boot)

## 6. Arquitectura Interna y Gestión de Recursos
- [ ] 6.1 Userspace vs. Kernelspace
- [ ] 6.2 Llamadas al sistema (Syscalls)
- [ ] 6.3 Shared Libraries (Librerías compartidas / .so)
- [ ] 6.4 Entropía del sistema
- [ ] 6.5 D-Bus (Comunicación entre procesos)
- [ ] 6.6 Gestión de Procesos (Zombie y Orphan Processes)
- [ ] 6.7 ZRAM vs. ZSWAP

## 7. Gestión del Sistema con Systemd
- [ ] 7.1 Init System (Systemd vs otros)
- [ ] 7.2 Systemd Units (Services, Timers, Sockets, Targets)
- [ ] 7.3 Runlevels y Targets
- [ ] 7.4 Journaling (Registro de eventos)

## 8. Redes y Conectividad
- [ ] 8.1 Conectividad básica (iwctl, ip link)
- [ ] 8.2 Sincronización de tiempo (NTP / timedatectl)
- [ ] 8.3 NetworkManager vs. systemd-networkd
- [ ] 8.4 DNS Resolver (systemd-resolved / resolv.conf)
- [ ] 8.5 SSH (Secure Shell y llaves RSA/Ed25519)

## 9. Seguridad y Control de Acceso
- [ ] 9.1 Permisos Octales (755, 644)
- [ ] 9.2 Sticky Bit y SUID/SGID
- [ ] 9.3 Firewall (iptables, nftables, ufw)
- [ ] 9.4 SELinux vs. AppArmor
- [ ] 9.5 PAM (Pluggable Authentication Modules)

## 10. Gestión de Paquetes y Ecosistema Arch
- [ ] 10.1 Pacman (Gestor de paquetes)
- [ ] 10.2 Repositorios (Core, Extra, Multilib)
- [ ] 10.3 Rolling Release (Modelo de actualización)
- [ ] 10.4 AUR (Arch User Repository)
- [ ] 10.5 PKGBUILD y Makepkg
- [ ] 10.6 Pacman Hooks
- [ ] 10.7 Paquetes huérfanos (Orphans)
- [ ] 10.8 Base y Base-devel (Grupos de paquetes)
- [ ] 10.9 Arch Wiki (Documentación)

## 11. Entorno Gráfico y Visualización
- [ ] 11.1 Servidores gráficos (Xorg, Wayland)
- [ ] 11.2 Controladores de video (Mesa, NVIDIA, AMD, Intel)
- [ ] 11.3 Display Manager (Login Manager)
- [ ] 11.4 Entorno de escritorio (DE) vs. Gestor de ventanas (WM)
- [ ] 11.5 Compositor de Ventanas (Picom, Hyprland, Sway)
- [ ] 11.6 Toolkits Gráficos (GTK vs. Qt)
- [ ] 11.7 XDG User Directories

## 12. La Terminal y Experiencia de Usuario (UX)
- [ ] 12.1 Terminal Emulators (Alacritty, Kitty, Foot)
- [ ] 12.2 Shell Scripting (Bash / Zsh)
- [ ] 12.3 Shell Prompts (Starship, Oh My Zsh)
- [ ] 12.4 Terminal Multiplexers (tmux, zellij)
- [ ] 12.5 Variables de Entorno ($PATH, $HOME)
- [ ] 12.6 Fonts (Nerd Fonts / Tipografías)
- [ ] 12.7 Scripts de Bienvenida (Neofetch, Fastfetch)

## 13. Personalización Estética (Ricing) 
- [ ] 13.1 Tiling Window Managers (i3, bspwm, sway)
- [ ] 13.2 Stacking y Dynamic Window Managers (Openbox, dwm)
- [ ] 13.3 Status Bars (Polybar, Waybar)
- [ ] 13.4 App Launchers (Rofi, dmenu)
- [ ] 13.5 Notification Daemons (Dunst, Mako)
- [ ] 13.6 Docks y System Tray
- [ ] 13.7 Temas de Sistema (GTK/Qt, Iconos, Cursor)
- [ ] 13.8 Color Schemes y Pywal
- [ ] 13.9 Dotfiles (Archivos de configuración)
- [ ] 13.10 Hotkeys y Keybindings Daemon (sxhkd)
- [ ] 13.11 Lockscreen (Bloqueo de pantalla)
### 14. Mantenimiento y Recuperación 

- [ ] **14.1 Mirrorlist automática:** Uso de `reflector` para actualizar espejos por velocidad y estado.
- [ ] **14.2 Limpieza de Cache:** Gestión de `/var/cache/pacman/pkg/` mediante `paccache` (para no quedarte sin espacio).
- [ ] **14.3 Manejo de archivos .pacnew y .pacsave:** Qué hacer cuando una actualización cambia un archivo de configuración que tú editaste.
- [ ] **14.4 Downgrading:** Cómo volver a una versión anterior de un paquete si la nueva rompe el sistema (`ala` - Arch Linux Archive).
- [ ] **14.5 Rescate desde Live ISO:** Cómo montar tus particiones y usar `arch-chroot` para arreglar un sistema que no arranca.
### 15. Gestión de Audio y Multimedia
- [ ] **15.1 Servidores de Sonido:** La transición de **ALSA/PulseAudio** hacia **PipeWire**.
- [ ] **15.2 PipeWire ecosystem:** `pipewire-pulse`, `pipewire-alsa`, y `pipewire-jack`.
- [ ] **15.3 Session Managers:** Uso de `wireplumber`.
- [ ] **15.4 Codecs:** Instalación de `gst-plugins` y soporte para formatos propietarios.

### 16. Contenedores y Aislamiento

- [ ] **16.1 Flatpak:** Configuración y permisos (usando `flatseal`).
- [ ] **16.2 Virtualización:** Configuración de **KVM/QEMU** y **Virt-Manager** (el estándar de alto rendimiento en Linux).
- [ ] **16.3 Docker/Podman:** Diferencias básicas y cómo gestionar contenedores sin privilegios de root (Rootless).
### 17. Optimización y Monitoreo de Recursos

- [ ] **17.1 Monitoreo avanzado:** Uso de `btop`, `htop` o `glances`.
- [ ] **17.2 Logs del Kernel:** Uso de `dmesg` para diagnosticar fallos de hardware en tiempo real.
- [ ] **17.3 Power Management:** Optimización de batería en laptops con `tlp`, `power-profiles-daemon` o `auto-cpufreq`.
### 18. Desarrollo y Compilación (Opcional pero útil)

- [ ] **18.1 Entornos de ejecución:** Gestión de múltiples versiones de Python, Node o Rust (uso de `pyenv`, `nvm`, etc.).
- [ ] **18.2 Git para Dotfiles:** Cómo usar un repositorio `bare` de Git para gestionar tus configuraciones en lugar de copiarlas a mano.
## 19. Seguridad Avanzada y Hardening

- [ ] **19.1 Microcódigo (Microcode):** Asegurar que las actualizaciones de seguridad del procesador (Intel/AMD) se carguen desde el bootloader.
- [ ] **19.2 Hardened Kernel:** Probar y entender el paquete `linux-hardened` (aplica parches de seguridad que el kernel normal no tiene).
- [ ] **19.3 Gestión de Entradas de Memoria:** Entender **ASLR** (Address Space Layout Randomization) para prevenir exploits de desbordamiento de búfer.
- [ ] **19.4 Cifrado de Partición de Intercambio (Swap Encryption):** Evitar que datos sensibles queden en el disco tras apagar la PC.
- [ ] **19.5 USBGuard:** Proteger el sistema contra dispositivos USB maliciosos (BadUSB).
- [ ] **19.6 Auditoría de Sistema (Lynis):** Uso de herramientas de escaneo para encontrar debilidades en la configuración actual.
- [ ] **19.7 DNS sobre TLS/HTTPS:** Configurar la privacidad de tus consultas DNS para que tu proveedor de internet no rastree tu navegación.
## 20. Automatización, Infraestructura y Portabilidad

- [ ] **20.1 Gestión de Dotfiles con GNU Stow:** Aprender a usar enlaces simbólicos (symlinks) para gestionar tus configuraciones de forma organizada.
- [ ] **20.2 Scripts de Post-Instalación:** Crear tu propio script en Bash para automatizar la instalación de tus paquetes esenciales tras un formateo.
- [ ] **20.3 Introducción a Ansible:** (Opcional) Usar herramientas de "Infraestructura como Código" para configurar tu sistema Arch de forma declarativa.
- [ ] **20.4 SSH Hardening:** Configurar el acceso remoto usando solo llaves (sin contraseñas) y cambiando el puerto por defecto.
- [ ] **20.5 Integración de Git con la Terminal:** Configurar GPG para firmar tus commits y mejorar la seguridad en tus repositorios.
- [ ] **20.6 Wayland Protocols:** Si vas por el camino de Wayland, entender herramientas como `xdg-desktop-portal` para compartir pantalla y portapapeles.
## 21. Entornos de Servidor y Desarrollo Web (LAMP/LEMP)

- [ ] **21.1 Servidores Web:** Diferencias entre **Apache (httpd)** y **Nginx**. Configuración de _Virtual Hosts_ y bloques de servidor.
- [ ] **21.2 Motores de Base de Datos:** Instalación y securización de **MariaDB/MySQL**. Uso de `mariadb-install-db` y `mysql_secure_installation`.
- [ ] **21.3 Procesamiento Lado Servidor:** Configuración de **PHP-FPM** para Nginx o el módulo de PHP para Apache.
- [ ] **21.4 Integración Python/Django:** Configuración de **Gunicorn** o **uWSGI** como puente entre el servidor web y tu aplicación Django.
- [ ] **21.5 Gestión de Permisos de Servidor:** Manejo del usuario `http` y los permisos de grupo en `/srv/http/` o `/var/www/`.
- [ ] **21.6 Certificados SSL:** Implementación de HTTPS local o real mediante **Certbot (Let's Encrypt)**.
- [ ] **21.7 Reverse Proxy:** Configurar Nginx como proxy inverso (útil para aplicaciones Node.js o contenedores Docker).