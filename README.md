# Homelab
Un repositorio en el que ire contando mi experiencia y pasos de como configuro mi propio homelab con un portatil antiguo de apenas 1GB de ram
# HomeLab Server — Debian 12 + Pi-hole (x86 32-bit)

Documentación técnica completa del despliegue, configuración de red y administración de un servidor doméstico dedicado 24/7, construido reutilizando un equipo portátil heredado con arquitectura de 32 bits. El objetivo principal es centralizar la resolución DNS, bloquear publicidad y rastreadores a nivel de red local y servir como entorno de prácticas de administración de sistemas Linux.

## 🛠️ Especificaciones del Hardware y Sistema

|   |   |
|---|---|
|**Parámetro**|**Configuración / Valor**|
|**Hostname**|`servidor`|
|**Usuario Administrador**|`servidor` (con privilegios `sudo`)|
|**Arquitectura**|x86 32-bit (`i386` / Kernel `6.1.0-57-686-pae`)|
|**Memoria RAM**|1 GB (~8-10 % en uso en reposo con Pi-hole activo)|
|**Interfaz de Red**|Ethernet Fast Ethernet 100 Mbps (`enp1s0`)|
|**Controladora de Red**|Marvell 88E8038 (módulo/driver `sky2`)|
|**Sistema Operativo**|Debian GNU/Linux 12 (Bookworm) — Instalación mínima sin entorno gráfico (CLI)|
|**Modo de Operación**|Headless 24/7 (tapa cerrada sin suspensión)|

## 🌐 Topología y Arquitectura de Red

Dado que el router del operador (**Livebox 6**) bloquea por firmware la modificación de los servidores DNS en su servidor DHCP integrado, se delegó la gestión DHCP completa al servidor Debian mediante Pi-hole.

```
                       [ Internet / WAN ]
                               │
                               ▼
              ┌─────────────────────────────────┐
              │       Router Livebox 6          │
              │       IP LAN: 192.168.1.1       │
              │       DHCP IPv4: DESACTIVADO    │
              └────────────────┬────────────────┘
                               │ Cable Ethernet (100 Mbps)
              ┌────────────────┴────────────────┐
              │                                 │
              ▼                                 ▼
┌───────────────────────────┐     ┌───────────────────────────┐
│   Servidor HomeLab        │     │   Clientes Red Local      │
│   IP Fija: 192.168.1.200  │◄───►│   (PCs, iPhone, Smart TV) │
│   - Debian 12 (i386)      │ DNS │   Rango IP asignado:      │
│   - Pi-hole + DHCP Server │  &  │   192.168.1.19 - .150     │
│   - SSH Server (Puerto 22)│DHCP │   DNS Primario: .200      │
└───────────────────────────┘     └───────────────────────────┘
```

### Parámetros de Direccionamiento

- **Puerta de Enlace (Gateway):** `192.168.1.1`
    
- **Máscara de Subred:** `255.255.255.0` (`/24`)
    
- **IP Estática del Servidor:** `192.168.1.200` (fuera del pool DHCP para evitar colisiones)
    
- **Rango DHCP Activo (Pi-hole):** `192.168.1.19` – `192.168.1.150`
    
- **DNS Distribuido a Clientes:** `192.168.1.200` (sin DNS secundario externo para evitar fugas de tráfico publicitario)
    
- **IPv6:** Deshabilitado / sin direccionamiento activo en LAN, evitando bypass de consultas DNS por IPv6.
    

## ⚙️ Guía de Despliegue y Configuración Paso a Paso

### 1. Preparación Base y Privilegios (`sudo`)

Tras instalar Debian 12 sin entorno de escritorio ni `sudo` preinstalado, se configuró el acceso administrativo desde `root`:

```
su -
apt update && apt upgrade -y
apt install sudo curl -y
usermod -aG sudo servidor
```

### 2. Configuración de IP Estática (`/etc/network/interfaces`)

Se sustituyó la asignación dinámica por una interfaz estática permanente en `enp1s0`:

```
auto enp1s0
iface enp1s0 inet static
    address 192.168.1.200/24
    gateway 192.168.1.1
    dns-nameservers 1.1.1.1 8.8.8.8
```

Aplicación y verificación de conectividad:

```
systemctl restart networking
ping -c 3 8.8.8.8
```

### 3. Configuración Headless (Operación con Tapa Cerrada)

Para evitar que el equipo entre en suspensión al cerrar la tapa del portátil, se modificó el demonio `systemd-logind` en `/etc/systemd/logind.conf`:

```
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
```

Reinicio del servicio para aplicar los cambios sin reiniciar el sistema:

```
sudo systemctl restart systemd-logind
```

### 4. Instalación y Configuración de Pi-hole

Despliegue mediante el script oficial y configuración posterior desde el panel web (`http://192.168.1.200/admin`):

```
curl -sSL https://install.pi-hole.net | bash
```

- **Interfaz vinculada:** `enp1s0`
    
- **Lista base activa:** > 80.600 dominios bloqueados en el despliegue inicial.
    
- **Servidor DHCP integrado:** Activado en _Settings → DHCP_ con rango `192.168.1.19` – `192.168.1.150` y gateway `192.168.1.1`, tras desactivar el servidor DHCP IPv4 en el Livebox 6.
    
- **Validación:** Verificación de asignación de concesiones (_DHCP leases_) a dispositivos clientes y pruebas de bloqueo de banners y rastreadores mediante herramientas de diagnóstico (`canyoublockit.com`).
    

## 🔧 Troubleshooting / Resolución de Incidencias

|   |   |   |
|---|---|---|
|**Incidencia Detectada**|**Causa Raíz**|**Solución Aplicada**|
|**`Fallo temporal al resolver «security.debian.org»` y bloqueo en `dhclient`**|El chip de red antiguo Marvell 88E8038 (`LOWER_UP` activo) presentaba retardos y fallos al negociar DHCP con el router moderno.|Se omitió el cliente DHCP y se configuró una IP estática manual (`192.168.1.200/24`) en `/etc/network/interfaces`, restaurando la conectividad al instante con 0 % de pérdida de paquetes.|
|**DNS bloqueadas en Livebox 6**|El firmware de Orange bloquea los campos de DNS primario y secundario en la interfaz web del router.|Se desactivó el servidor DHCP IPv4 del Livebox 6 y se habilitó el servidor DHCP nativo de Pi-hole para repartir `192.168.1.200` como DNS a toda la red.|
|**`sudo: orden no encontrada`**|Instalación mínima de Debian 12 con contraseña definida para `root`.|Instalación manual del paquete `sudo` desde `su -` y adición del usuario `servidor` al grupo `sudo`.|

## 💻 Comandos Útiles de Mantenimiento

```
# Administración remota por SSH
ssh servidor@192.168.1.200

# Comprobar estado y estadísticas de Pi-hole
pihole status

# Actualizar las listas de bloqueo (Gravity)
pihole -g

# Cambiar contraseña de acceso al panel web de Pi-hole
pihole -a -p

# Monitorizar consumo de RAM, CPU y procesos en tiempo real
free -h && top
```

## 📋 Roadmap (Próximas Implementaciones)

- [ ] **Unbound:** Configurar resolución DNS recursiva local (`127.0.0.1#5335`) para eliminar la dependencia de proveedores DNS externos y mejorar la privacidad.
    
- [ ] **WireGuard (PiVPN):** Desplegar túnel VPN ligero para administración remota segura y bloqueo de publicidad en dispositivos móviles fuera de la red doméstica.
    
- [ ] **Samba (`smbd`):** Habilitar almacenamiento compartido en red local (NAS ligero) para transferencia de archivos y copias de seguridad en LAN.
    
- [ ] **Seguridad Base (`UFW` + `Fail2ban`):** Configurar reglas de cortafuegos y bloqueo automático de IPs ante intentos de fuerza bruta por SSH.
    
- [ ] **Listas de Bloqueo Avanzadas:** Incorporar listas adicionales (OISD / HaGeZi) manteniendo el consumo de memoria bajo control.
