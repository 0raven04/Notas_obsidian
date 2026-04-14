

## 🛠️ Metadatos

> [!info] Información del Sistema
> 
> **OS:** Arch Linux (Kernel LTS)
> 
> **GPU:** NVIDIA RTX 4060 (Ada Lovelace)
> 
> **UI:** Hyprland + GRUB (HyperFluent)
> 
> **Perfil:** Full Stack Developer + AI Agent Integration

---

## 📂 Fase A: Preparación y Dual Boot Seguro

### 1. Configuración Previa (Windows/UEFI)

- [ ] **Secure Boot:** Desactivar en la BIOS (Arch no lo soporta nativamente).
    
- [ ] **Fast Boot:** Desactivar en Windows para evitar bloqueos de partición.
    

### 2. Partición NTFS Compartida

Instalación del driver:

Bash

```
sudo pacman -S ntfs-3g
```

Configuración de montaje automático en `/etc/fstab`:

Bash

```
# Identifica tu UUID con: lsblk -f
UUID=TU_UUID_AQUÍ /mnt/compartida ntfs-3g defaults,uid=1000,gid=1000,umask=000 0 0
```

### 3. GRUB y Tema HyperFluent

Personalización visual del arranque:

Bash

```
sudo cp -r fluent /usr/share/grub/themes/
sudo nano /etc/default/grub
```

Añadir/Modificar:

Plaintext

```
GRUB_TERMINAL_OUTPUT="gfxterm"
GRUB_THEME="/usr/share/grub/themes/fluent/theme.txt"
GRUB_DISABLE_OS_PROBER=false
```

Regenerar configuración:

Bash

```
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

---

## 🚀 Fase B: Configuración Crítica NVIDIA + Hyprland

### 1. Controladores Propietarios (Kernel LTS)

Bash

```
sudo pacman -S nvidia-lts nvidia-utils lib32-nvidia-utils
```

### 2. Early Loading (mkinitcpio)

Editar `/etc/mkinitcpio.conf`:

Plaintext

```
MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm)
```

Actualizar initramfs:

Bash

```
sudo mkinitcpio -P
```

### 3. Parámetros del Kernel (Wayland)

Añadir a la línea `GRUB_CMDLINE_LINUX_DEFAULT` en `/etc/default/grub`:

Plaintext

```
nvidia_drm.modeset=1 nvidia_drm.fbdev=1
```

### 4. Variables de Entorno en `hyprland.conf`

Evitar flickering y problemas de renderizado:

Plaintext

```
env = LIBVA_DRIVER_NAME,nvidia
env = XDG_SESSION_TYPE,wayland
env = GBM_BACKEND,nvidia-drm
env = __GLX_VENDOR_LIBRARY_NAME,nvidia
env = ELECTRON_OZONE_PLATFORM_HINT,auto
```

---

## 💻 Fase C: Ecosistema de Desarrollo Full Stack

### 1. Seguridad y Firewall (UFW)

Bash

```
sudo pacman -S ufw
sudo systemctl enable --now ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

### 2. Automatización de Inicio

En `~/.config/hypr/hyprland.conf`:

Plaintext

```
exec-once = ~/.local/bin/dev-startup.sh  # Script de Docker/Servicios
exec-once = waybar & mako & swaybg
```

---

## 🤖 Fase D: Integración de IA Agente (Local-First)

### 1. Ollama + CUDA

Bash

```
sudo pacman -S ollama
sudo systemctl enable --now ollama
# Descargar modelo
ollama run llama3
```

### 2. Atajos para el Agente (Hyprland)

Configura accesos rápidos para tu asistente:

Plaintext

```
# Abrir Agente Aider en terminal flotante
bind = SUPER, I, exec, kitty --class floating_ai -e aider --model ollama/llama3

# Procesar portapapeles con Fabric
bind = SUPER, V, exec, wl-paste | fabric --pattern analyze_logs | makoctl set-mode
```

---

## ⚠️ Troubleshooting (NVIDIA + Hyprland)

> [!warning] Problemas Comunes
> 
> - **Pantalla Negra:** Verifica que `nvidia_drm.modeset=1` esté activo en el GRUB.
>     
> - **Flickering en VS Code:** Asegúrate de usar la bandera `--ozone-platform-hint=auto` o forzar x11 si el parpadeo persiste.
>     
> - **Lags:** Desactiva efectos de desenfoque (blur) pesados en la config de Hyprland si la GPU se satura.
>     

---

## ✅ Checklist Final de Seguridad

- [ ] **SSH:** `PermitRootLogin no` en `/etc/ssh/sshd_config`.
    
- [ ] **Llaves SSH:** Generadas con `ssh-keygen -t ed25519`.
    
- [ ] **UFW:** Estado activo (`sudo ufw status`).
    
- [ ] **Docker:** Usuario añadido al grupo docker (`sudo usermod -aG docker $USER`).
    

---

**¿Te gustaría que te ayude a crear los archivos `.json` para importar los dashboards de monitoreo de esta configuración en Obsidian usando el plugin Dataview?**
