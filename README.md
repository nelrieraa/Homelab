<div align="center">

# 🖥️ HomeLab Server en Hardware Legacy (32-bit)

**Transformando un portátil antiguo de 32 bits y 1 GB de RAM en un servidor doméstico seguro, autónomo y de bajo consumo con Debian 12.**

![Debian](https://img.shields.io/badge/OS-Debian%2012%20(32--bit)-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Pi-hole](https://img.shields.io/badge/DNS%20%26%20DHCP-Pi--hole%20v6-96060C?style=for-the-badge&logo=pihole&logoColor=white)
![Unbound](https://img.shields.io/badge/Recursive%20DNS-Unbound-007ACC?style=for-the-badge&logo=cloudflare&logoColor=white)
![WireGuard](https://img.shields.io/badge/VPN-WireGuard%20(PiVPN)-88171A?style=for-the-badge&logo=wireguard&logoColor=white)
![Samba](https://img.shields.io/badge/NAS-Samba%20SMB-E95420?style=for-the-badge&logo=linux&logoColor=white)
![Security](https://img.shields.io/badge/Security-UFW%20%2B%20Fail2ban-2EA043?style=for-the-badge&logo=gnuprivacyguard&logoColor=white)

</div>

---

## 📋 Descripción del Proyecto

Este proyecto documenta el despliegue completo de un servidor **HomeLab *headless*** sobre un portátil reciclado de arquitectura `i386` (32 bits) con recursos muy limitados (**1 GB de RAM**).

El objetivo es centralizar la gestión de red doméstica, eliminar publicidad y rastreadores a nivel de red, garantizar privacidad DNS sin intermediarios, ofrecer almacenamiento compartido en LAN y permitir acceso cifrado desde el exterior —todo ello manteniendo un consumo de memoria inferior al **25 %** y **0 B de swap**.

---

## ⚙️ Especificaciones y Rendimiento Real

| Componente | Detalle |
| :--- | :--- |
| **Arquitectura** | x86 (32-bit / kernel `686-pae`) |
| **Sistema Operativo** | Debian 12 (Bookworm) sin entorno gráfico (*headless*) |
| **Memoria RAM** | 989 Mi totales (**222 Mi usados** / **767 Mi disponibles** / **0 B Swap**) |
| **Interfaz de Red** | Fast Ethernet `enp1s0` (IP estática `192.168.1.200/24`) |
| **Interfaz VPN** | WireGuard `wg0` (`10.19.174.1/24` — Puerto `51820/UDP`) |
| **Adaptación Hardware** | Tapa ignorada vía `systemd-logind` y teclado PS/2 dañado anulado vía kernel |

---

## 🌐 Topología de Red

Debido a las limitaciones del router del ISP (Livebox 6) para personalizar DNS locales, el servidor asume el rol de **DHCP y DNS principal** de toda la red local, resolviendo consultas recursivamente sin depender de terceros.

```text
                       [ Internet ]
                            │
                (Puerto 51820/UDP - NAT/PAT)
                            ▼
                 ┌─────────────────────┐
                 │  Router ISP Livebox │
                 │     192.168.1.1     │
                 │  (DHCP desactivado) │
                 └──────────┬──────────┘
                            │
           ┌────────────────┴────────────────┐
           │      Red Local (192.168.1.0/24) │
           ▼                                 ▼
┌──────────────────────┐         ┌───────────────────────────────┐
│  Dispositivos LAN    │◄──DHCP──┤    Servidor HomeLab Debian    │
│  PCs, Móviles, TVs   │──DNS───►│         192.168.1.200         │
│                      │──SMB───►│                               │
└──────────────────────┘         │  • UFW + Fail2ban (Escudo)    │
                                 │  • Pi-hole v6 (DHCP + Filtros)│
                                 │       └──► Unbound (127.0.0.1)│
                                 │  • Samba (NAS /srv/compartido)│
                                 │  • WireGuard (wg0 10.19.174.x)│
                                 └───────────────▲───────────────┘
                                                 │
                                    (Túnel cifrado 4G/5G / Wi-Fi)
                                                 │
                                     ┌───────────────────────┐
                                     │   Clientes Remotos    │
                                     │  (iPhone / Portátil)  │
                                     └───────────────────────┘
```

---

## 🧩 Stack de Servicios Desplegados

| Servicio (`systemd`) | Función | Puerto / Protocolo | Estado |
| :--- | :--- | :--- | :---: |
| **`pihole-FTL`** | Bloqueo DNS a nivel de red + Servidor DHCP | `53/TCP-UDP`, `67/UDP`, `80/TCP` | 🟢 `active` |
| **`unbound`** | Servidor DNS recursivo local con validación DNSSEC | `127.0.0.1:5335` (interno) | 🟢 `active` |
| **`smbd`** | Almacenamiento en red (NAS ligero en `/srv/compartido`) | `445/TCP` (solo LAN/VPN) | 🟢 `active` |
| **`wg-quick@wg0`** | VPN WireGuard (acceso LAN + bloqueo de anuncios en 4G/5G) | `51820/UDP` | 🟢 `active` |
| **`ufw`** | Cortafuegos *stateful* (política restrictiva *deny incoming*) | N/A | 🟢 `active` |
| **`fail2ban`** | Prevención de ataques de fuerza bruta sobre SSH (`systemd`) | `22/TCP` | 🟢 `active` |

---

## 🛠️ Guía de Configuración Técnica

### 1. Modo *Headless* y Desactivación del Teclado Integrado (GRUB)

Para permitir que el portátil funcione 24/7 con la tapa cerrada y evitar bloqueos en el menú de arranque causados por pulsaciones fantasma de su teclado PS/2 integrado (`AT Translated Set 2 keyboard` en `isa0060/serio0/input0`), manteniendo operativo cualquier teclado USB externo:

```bash
# /etc/default/grub
GRUB_DEFAULT=0
GRUB_TIMEOUT=0
GRUB_TIMEOUT_STYLE=hidden
GRUB_RECORDFAIL_TIMEOUT=0
GRUB_CMDLINE_LINUX_DEFAULT="quiet i8042.nokbd"
```

```bash
sudo update-grub
```

---

### 2. Pi-hole v6 + Unbound (DNS Recursivo Privado)

Pi-hole gestiona el DHCP de la red y reenvía únicamente las consultas limpias a **Unbound** (`127.0.0.1#5335`), eliminando intermediarios DNS y logrando respuestas en caché local de **0 ms**.

<details>
<summary><strong>📄 Ver configuración de Unbound (<code>/etc/unbound/unbound.conf.d/pi-hole.conf</code>)</strong></summary>

```text
server:
    verbosity: 0
    interface: 127.0.0.1
    port: 5335
    do-ip4: yes
    do-udp: yes
    do-tcp: yes
    do-ip6: no
    prefer-ip6: no
    harden-glue: yes
    harden-dnssec-stripped: yes
    use-caps-for-id: no
    edns-buffer-size: 1232
    prefetch: yes
    num-threads: 1
    so-rcvbuf: 1m
    private-address: 192.168.0.0/16
    private-address: 169.254.0.0/16
    private-address: 172.16.0.0/12
    private-address: 10.0.0.0/8
```

```bash
# Evitar sobreescritura de resolv.conf en Debian 12
sudo systemctl disable --now unbound-resolvconf.service
sudo systemctl restart unbound

# Verificación de resolución y caché local
dig pi-hole.net @127.0.0.1 -p 5335
```

</details>

* **Listas de bloqueo optimizadas para 1 GB de RAM:**
  * Lista base de `StevenBlack`
  * **HaGeZi Multi Pro** (formato Adblock nativo en Pi-hole v6, evitando duplicidades con OISD):
    ```text
    [https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt)
    ```
* **Ajuste para VPN:** `Settings → DNS → Interface settings → Permit all origins`.

---

### 3. Almacenamiento en Red con Samba (NAS)

Carpeta compartida accesible en red local y a través de la VPN en `\\192.168.1.200\Compartido` con autenticación por usuario.

<details>
<summary><strong>📄 Ver bloque de configuración en <code>/etc/samba/smb.conf</code></strong></summary>

```ini
[Compartido]
   path = /srv/compartido
   browseable = yes
   read only = no
   valid users = servidor
   create mask = 0664
   directory mask = 0775
```

```bash
sudo mkdir -p /srv/compartido
sudo chown -R servidor:servidor /srv/compartido
sudo chmod -R 775 /srv/compartido
sudo smbpasswd -a servidor
sudo systemctl enable --now smbd
```

</details>

---

### 4. Acceso Remoto con WireGuard (PiVPN)

Desplegado mediante **PiVPN** sobre `wg0` (`10.19.174.0/24`) con:
* Redirección **NAT/PAT** en el router del puerto `51820/UDP` hacia `192.168.1.200`.
* **Bloqueo de fugas IPv6 activado** para evitar que las operadoras móviles esquiven el filtrado DNS de Pi-hole en redes 4G/5G.
* Enrutado de todo el tráfico remoto a través de **Pi-hole + Unbound** y acceso completo a SSH y Samba sin exponer servicios internos a internet.

```bash
# Gestión de clientes WireGuard
pivpn add -n <dispositivo>
pivpn -qr <dispositivo>
pivpn -c
```

---

### 5. Endurecimiento y Seguridad (UFW + Fail2ban)

#### Reglas del Firewall (UFW)
Política por defecto de denegación entrante (`deny incoming`), limitando todos los servicios críticos a la subred local y al túnel VPN, más la regla de enrutamiento necesaria para que los clientes de WireGuard tengan salida a internet:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Servicios restringidos a LAN (192.168.1.0/24)
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 53
sudo ufw allow from 192.168.1.0/24 to any port 80 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 443 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 445 proto tcp

# Acceso y enrutamiento VPN (wg0 -> enp1s0)
sudo ufw allow in on wg0
sudo ufw route allow in on wg0 out on enp1s0

# DHCP (LAN) y punto de entrada WireGuard (WAN)
sudo ufw allow 67/udp
sudo ufw allow 51820/udp

sudo ufw enable
sudo systemctl enable --now ufw
```

#### Fail2ban sobre `systemd` (Debian 12)
Configurado en `/etc/fail2ban/jail.local` utilizando `backend = systemd` al no emplear `rsyslog`:

```ini
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
backend  = systemd

[sshd]
enabled = true
port    = ssh
```

---

## 🔍 Verificación de Estado

Comando de comprobación rápida del sistema y consumo de memoria tras el despliegue completo:

```bash
free -h && systemctl is-active pihole-FTL unbound smbd wg-quick@wg0 ufw fail2ban
```

```text
               total       usado       libre  compartido   búf/caché   disponible
Mem:           989Mi       222Mi       613Mi       8,9Mi       296Mi       767Mi
Inter:         974Mi          0B       974Mi
active
active
active
active
active
active
```

---

## 🧠 Retos Técnicos Resueltos

* **Bloqueo en el arranque desatendido:** El teclado interno dañado enviaba pulsaciones fantasma que detenían la cuenta atrás de GRUB. Solucionado anulando el temporizador (`GRUB_TIMEOUT=0`) y deshabilitando el bus PS/2 del teclado en el kernel (`i8042.nokbd`) sin afectar periféricos USB.
* **Optimización en 1 GB de RAM:** Selección de **HaGeZi Multi Pro** en formato Adblock en lugar de apilar listas redundantes (como OISD + HaGeZi), manteniendo el uso total de RAM por debajo de 230 MiB con los 6 servicios activos.
* **Integración VPN + Firewall:** Configuración explícita de `ufw route allow in on wg0 out on enp1s0` y *Permit all origins* en Pi-hole para que el tráfico remoto salga a internet filtrado sin ser descartado por el cortafuegos.
* **Compatibilidad de Fail2ban en Debian 12:** Ajuste a `backend = systemd` para monitorizar el journal de `sshd.service` sin dependencias heredadas de `/var/log/auth.log`.

---

## 🚀 Próximas Mejoras (Roadmap)

- [ ] Autenticación SSH mediante claves `ed25519` y desactivación del acceso por contraseña.
- [ ] Configuración de DNS dinámico (**DuckDNS**) para mitigar posibles cambios de IP pública del ISP.
- [ ] Script automatizado de copias de seguridad de `/etc` y configuración de Pi-hole (`Teleporter`).
