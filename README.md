<div align="center">

# 🖥️ HomeLab Server en Hardware Legacy (32-bit)

**Transformando un portátil antiguo de 32 bits y 1 GB de RAM en un servidor doméstico seguro, autónomo, monitorizado y de bajo consumo con Debian 12.**

![Debian](https://img.shields.io/badge/OS-Debian%2012%20(32--bit)-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Pi-hole](https://img.shields.io/badge/DNS%20%26%20DHCP-Pi--hole%20v6-96060C?style=for-the-badge&logo=pihole&logoColor=white)
![Unbound](https://img.shields.io/badge/Recursive%20DNS-Unbound-007ACC?style=for-the-badge&logo=cloudflare&logoColor=white)
![WireGuard](https://img.shields.io/badge/VPN-WireGuard%20%2B%20DuckDNS-88171A?style=for-the-badge&logo=wireguard&logoColor=white)
![Samba](https://img.shields.io/badge/NAS-Samba%20SMB-E95420?style=for-the-badge&logo=linux&logoColor=white)
![Cockpit](https://img.shields.io/badge/Admin-Cockpit-0066CC?style=for-the-badge&logo=redhat&logoColor=white)
![Security](https://img.shields.io/badge/Security-UFW%20%2B%20Fail2ban-2EA043?style=for-the-badge&logo=gnuprivacyguard&logoColor=white)
![Telegram](https://img.shields.io/badge/Alerts-Telegram%20Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)

</div>

---

## 📋 Descripción del Proyecto

Este proyecto documenta el despliegue completo de un servidor **HomeLab *headless*** sobre un portátil reciclado de arquitectura `i386` (32 bits) con recursos muy limitados (**1 GB de RAM**), apostando por servicios nativos en Debian frente a contenedores pesados.

El objetivo es centralizar la gestión de red doméstica, eliminar publicidad y rastreadores a nivel de red, garantizar privacidad DNS sin intermediarios, ofrecer almacenamiento compartido en LAN, permitir acceso cifrado desde el exterior con DDNS y contar con administración visual y alertas en tiempo real —todo ello manteniendo un consumo en reposo inferior al **25 % de RAM** y **0 B de swap**.

---

## ⚙️ Especificaciones y Rendimiento Real

| Componente | Detalle |
| :--- | :--- |
| **Arquitectura** | x86 (32-bit / kernel `686-pae`) |
| **Sistema Operativo** | Debian 12 (Bookworm) sin entorno gráfico (*headless*) |
| **Memoria RAM** | 989 Mi totales (**~222 Mi usados** / **~767 Mi disponibles** / **0 B Swap**) |
| **Interfaz de Red** | Fast Ethernet `enp1s0` (IP estática `192.168.1.200/24`) |
| **Interfaz VPN & DDNS** | WireGuard `wg0` (`10.19.174.1/24` — `51820/UDP`) + DuckDNS |
| **Adaptación Hardware** | Tapa ignorada vía `systemd-logind` y teclado PS/2 dañado anulado vía kernel |

---

## 🌐 Topología de Red

Debido a las limitaciones del router del ISP (Livebox 6) para personalizar DNS locales, el servidor asume el rol de **DHCP y DNS principal** de toda la red local, resolviendo consultas recursivamente sin depender de terceros.

```text
                       [ Internet ]
                            │
           (DuckDNS DDNS + 51820/UDP NAT/PAT)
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
┌──────────────────────┐         ┌──────────────────────────────────┐
│  Dispositivos LAN    │◄──DHCP──┤     Servidor HomeLab Debian      │
│  PCs, Móviles, TVs   │──DNS───►│          192.168.1.200           │
│                      │──SMB───►│                                  │
│                      │──:9090─►│  • UFW + Fail2ban (Escudo)       │
└──────────────────────┘         │  • Pi-hole v6 (DHCP + Filtros)   │
                                 │       └──► Unbound (127.0.0.1)   │
                                 │  • Samba (NAS /srv/compartido)   │
                                 │  • WireGuard (wg0 10.19.174.x)   │
                                 │  • Cockpit (:9090 bajo demanda)  │
                                 │  • MOTD + DuckDNS + Telegram Bot │
                                 └────────────────▲─────────────────┘
                                                  │
                              ┌───────────────────┴───────────────────┐
                              │                                       │
                 (Túnel cifrado 4G/5G / Wi-Fi)           (Alertas SSH / Ban / Boot)
                              │                                       ▼
                  ┌───────────────────────┐              ┌─────────────────────────┐
                  │   Clientes Remotos    │              │   Bot de Telegram API   │
                  │  (iPhone / Portátil)  │              │  (Notificaciones Push)  │
                  └───────────────────────┘              └─────────────────────────┘
```

---

## 🧩 Stack de Servicios y Automatización

| Servicio / Componente | Función | Puerto / Ejecución | Consumo en Reposo | Estado |
| :--- | :--- | :--- | :---: | :---: |
| **`pihole-FTL`** | Bloqueo DNS a nivel de red + Servidor DHCP | `53/TCP-UDP`, `67/UDP`, `80/TCP` | Residente ligero | 🟢 `active` |
| **`unbound`** | Servidor DNS recursivo local con validación DNSSEC | `127.0.0.1:5335` (interno) | Residente ligero | 🟢 `active` |
| **`smbd`** | Almacenamiento en red (NAS ligero en `/srv/compartido`) | `445/TCP` (solo LAN/VPN) | Residente ligero | 🟢 `active` |
| **`wg-quick@wg0`** | VPN WireGuard (acceso LAN + bloqueo de anuncios en 4G/5G) | `51820/UDP` (kernel) | ~0 MiB | 🟢 `active` |
| **`ufw`** | Cortafuegos *stateful* (política restrictiva *deny incoming*) | N/A | ~0 MiB | 🟢 `active` |
| **`fail2ban`** | Prevención de fuerza bruta SSH (`systemd`) + aviso a Telegram | `22/TCP` | Residente ligero | 🟢 `active` |
| **`cockpit.socket`** | Panel web de administración Linux (*socket activation*) | `9090/TCP` (solo LAN/VPN) | 0 MiB (bajo demanda) | 🟢 `active` |
| **DuckDNS + Telegram + MOTD** | Actualización DDNS, alertas de seguridad/arranque y estado SSH | `cron` / PAM / login | 0 MiB (puntual) | 🟢 `active` |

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

### 4. Acceso Remoto con WireGuard (PiVPN) + DuckDNS

Desplegado mediante **PiVPN** sobre `wg0` (`10.19.174.0/24`) y respaldado por **DuckDNS** para mantener el túnel operativo aunque el ISP cambie la IP pública:

* Redirección **NAT/PAT** en el router del puerto `51820/UDP` hacia `192.168.1.200`.
* **Bloqueo de fugas IPv6 activado** para evitar que las operadoras móviles esquiven el filtrado DNS de Pi-hole en 4G/5G.
* **Activación bajo demanda** (*On-Demand*) en iOS excluyendo el SSID doméstico: la VPN se enciende automáticamente al salir de casa y se apaga al volver al Wi-Fi local.
* Endpoint configurado con dominio dinámico (`TU_DOMINIO.duckdns.org:51820`), actualizado también en `/etc/pivpn/wireguard/setupVars.conf` (`pivpnHOST=TU_DOMINIO.duckdns.org`).

<details>
<summary><strong>📄 Ver script y tarea programada de DuckDNS (<code>/opt/duckdns/duck.sh</code>)</strong></summary>

```bash
#!/bin/bash
curl -s "[https://www.duckdns.org/update?domains=TU_DOMINIO&token=TU_TOKEN_DUCKDNS&ip=](https://www.duckdns.org/update?domains=TU_DOMINIO&token=TU_TOKEN_DUCKDNS&ip=)" > /opt/duckdns/duck.log
```

```bash
sudo chmod 700 /opt/duckdns/duck.sh

# En sudo crontab -e (actualización cada 5 minutos)
*/5 * * * * /opt/duckdns/duck.sh >/dev/null 2>&1
```

</details>

---

### 5. Endurecimiento y Seguridad (UFW + Fail2ban)

#### Reglas del Firewall (UFW)
Política por defecto de denegación entrante (`deny incoming`), limitando todos los servicios internos y de administración a la subred local y al túnel VPN:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Servicios restringidos a LAN (192.168.1.0/24)
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 53
sudo ufw allow from 192.168.1.0/24 to any port 80 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 443 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 445 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 9090 proto tcp

# Acceso y enrutamiento VPN (wg0 -> enp1s0)
sudo ufw allow in on wg0
sudo ufw route allow in on wg0 out on enp1s0

# DHCP (LAN) y punto de entrada WireGuard (WAN)
sudo ufw allow 67/udp
sudo ufw allow 51820/udp

sudo ufw enable
sudo systemctl enable --now ufw
```

#### Fail2ban sobre `systemd` + Integración con Telegram
Configurado en `/etc/fail2ban/jail.local` con `backend = systemd` y acción personalizada para notificar bloqueos al instante:

```ini
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
backend  = systemd

[sshd]
enabled = true
port    = ssh
action  = %(action_)s
          telegram
```

---

### 6. Administración Sysadmin, MOTD y Alertas por Telegram

#### Cockpit (Panel Web bajo demanda)
Instalado sin paquetes recomendados (`--no-install-recommends`) para evitar conflictos con la red estática y activar únicamente el *socket* (`cockpit.socket`): consume **0 MiB** en reposo y se apaga automáticamente tras cerrar la sesión web en `https://192.168.1.200:9090`.

```bash
sudo apt update && sudo apt install --no-install-recommends cockpit -y
sudo systemctl enable --now cockpit.socket
```

#### MOTD Personalizado al iniciar sesión SSH
Script ligero en `/etc/update-motd.d/99-homelab` que muestra *uptime*, consumo de RAM, espacio en disco y el estado de los 7 servicios clave cada vez que se abre una terminal SSH.

<details>
<summary><strong>📄 Ver script de MOTD (<code>/etc/update-motd.d/99-homelab</code>)</strong></summary>

```bash
#!/bin/bash
echo ""
echo "================ HOMELAB DEBIAN 12 ================"
echo " Uptime : $(uptime -p)"
echo " RAM    : $(free -h | awk '/^Mem:/ {print $3 " usados / " $2 " (" $7 " disp.)"}')"
echo " Disco  : $(df -h / | awk 'NR==2 {print $3 " / " $2 " (" $5 ")"}')"
echo "---------------------------------------------------"
for s in pihole-FTL unbound smbd wg-quick@wg0 ufw fail2ban cockpit.socket; do
    printf " %-16s : %s\n" "$s" "$(systemctl is-active $s)"
done
echo "==================================================="
echo ""
```

</details>

#### Sistema de Alertas en Tiempo Real por Telegram (0 MiB RAM)
Un bot propio envía notificaciones push al móvil ante tres eventos críticos mediante un único script central protegido (`chmod 700`):

1. **Accesos SSH:** Disparado desde `/etc/pam.d/sshd` con `pam_exec.so` en modo `optional` y en segundo plano (`&`) para no bloquear nunca un inicio de sesión si fallase internet.
2. **Baneos de Fail2ban:** Acción personalizada `/etc/fail2ban/action.d/telegram.conf` que informa de la IP bloqueada y el número de intentos fallidos.
3. **Arranque tras cortes de luz o reinicios:** Tarea `@reboot` en el `crontab` de `root` con espera de 25 segundos para garantizar red activa antes del envío.

<details>
<summary><strong>📄 Ver scripts de alertas de Telegram y configuración de <code>cron</code> / PAM / Fail2ban</strong></summary>

**Script central (`/usr/local/bin/tg-notify.sh`):**
```bash
#!/bin/bash
TOKEN="TU_TOKEN_BOT_TELEGRAM"
CHAT_ID="TU_CHAT_ID"
curl -s --max-time 10 -X POST "[https://api.telegram.org/bot$](https://api.telegram.org/bot$){TOKEN}/sendMessage" \
     -d chat_id="${CHAT_ID}" \
     --data-urlencode "text=$1" > /dev/null
```

**Alerta SSH (`/usr/local/bin/tg-ssh-alert.sh` + `/etc/pam.d/sshd`):**
```bash
#!/bin/bash
if [ "$PAM_TYPE" = "open_session" ]; then
    /usr/local/bin/tg-notify.sh "🔐 Acceso SSH detectado
Usuario: $PAM_USER
IP origen: $PAM_RHOST
Fecha: $(date '+%d/%m/%Y %H:%M:%S')" &
fi
```
```text
# Línea añadida al final de /etc/pam.d/sshd
session optional pam_exec.so seteuid /usr/local/bin/tg-ssh-alert.sh
```

**Acción Fail2ban (`/etc/fail2ban/action.d/telegram.conf`):**
```ini
[Definition]
actionstart =
actionstop =
actioncheck =
actionban = /usr/local/bin/tg-notify.sh "🚫 Fail2ban [<name>] bloqueó la IP <ip> tras <failures> intentos fallidos."
actionunban =
```

**Tareas programadas (`sudo crontab -e`):**
```text
*/5 * * * * /opt/duckdns/duck.sh >/dev/null 2>&1
@reboot sleep 25 && /usr/local/bin/tg-notify.sh "✅ HomeLab encendido y conectado ($(date +\%d/\%m/\%Y\ \%H:\%M))."
```

</details>

---

## 🔍 Verificación de Estado

Comando de comprobación rápida de memoria y servicios activos:

```bash
free -h && systemctl is-active pihole-FTL unbound smbd wg-quick@wg0 ufw fail2ban cockpit.socket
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
active
```

---

## 🧠 Retos Técnicos Resueltos

* **Bloqueo en el arranque desatendido:** El teclado interno dañado enviaba pulsaciones fantasma que detenían la cuenta atrás de GRUB. Solucionado anulando el temporizador (`GRUB_TIMEOUT=0`) y deshabilitando el bus PS/2 del teclado en el kernel (`i8042.nokbd`) sin afectar periféricos USB.
* **Optimización en 1 GB de RAM:** Uso exclusivo de servicios nativos de Debian, selección de **HaGeZi Multi Pro** en formato Adblock en lugar de apilar listas redundantes y despliegue de **Cockpit** con `--no-install-recommends` vía *socket activation* para no consumir RAM ni CPU en segundo plano.
* **Integración VPN + Firewall + DDNS:** Configuración explícita de `ufw route allow in on wg0 out on enp1s0`, *Permit all origins* en Pi-hole, bloqueo de fugas IPv6 en clientes móviles y actualización automática de IP mediante DuckDNS cada 5 minutos.
* **Alertas no bloqueantes y compatibilidad en Debian 12:** Ajuste de Fail2ban a `backend = systemd` y ejecución de notificaciones SSH mediante `pam_exec.so` en modo `optional` y en segundo plano para garantizar resiliencia ante caídas de red.

---

## 🚀 Roadmap de Mejoras

- [x] Configuración de DNS dinámico (**DuckDNS**) integrada con WireGuard.
- [x] Panel de administración web bajo demanda (**Cockpit**) y **MOTD** personalizado.
- [x] Sistema de alertas en tiempo real por **Telegram** (SSH, Fail2ban y `@reboot`).
- [ ] Autenticación SSH exclusiva mediante claves `ed25519` y desactivación del acceso por contraseña.
- [ ] Script automatizado de copias de seguridad de `/etc` y configuración de Pi-hole (`Teleporter`).
