# 🖥️ HomeLab Server en Hardware Legacy (32-bit)

**Transformando un portátil antiguo de 32 bits y 1 GB de RAM en un servidor doméstico seguro, autónomo, respaldado, monitorizado y autorreparable con Debian 12.**

![Debian](https://img.shields.io/badge/Debian-12_Bookworm-A81D33?logo=debian&logoColor=white)
![Pi-hole](https://img.shields.io/badge/Pi--hole-v6-96060C?logo=pi-hole&logoColor=white)
![Unbound](https://img.shields.io/badge/Unbound-DNSSEC-1E88E5)
![WireGuard](https://img.shields.io/badge/WireGuard-VPN-88171A?logo=wireguard&logoColor=white)
![Samba](https://img.shields.io/badge/Samba-NAS-2E7D32)
![Cockpit](https://img.shields.io/badge/Cockpit-Panel_web-0066CC)
![Monit](https://img.shields.io/badge/Monit-Autorreparación-F57C00)
![Security](https://img.shields.io/badge/Security-UFW_+_Fail2ban-455A64)
![Telegram](https://img.shields.io/badge/Telegram-Bot_+_Alertas-26A5E4?logo=telegram&logoColor=white)

---

## 📋 Descripción del Proyecto

Este proyecto documenta el despliegue completo de un servidor HomeLab *headless* sobre un portátil reciclado de arquitectura **i386 (32 bits)** con recursos muy limitados (**1 GB de RAM**), apostando por servicios nativos de Debian en lugar de contenedores pesados.

El servidor centraliza la gestión de red doméstica (DHCP + DNS recursivo con bloqueo de publicidad y rastreadores), ofrece almacenamiento compartido en LAN, proporciona acceso cifrado desde el exterior con DDNS, cuenta con endurecimiento SSH, panel web bajo demanda, **autorreparación de servicios con Monit**, un **bot de Telegram interactivo con Wake-on-LAN**, **detección de dispositivos nuevos en la red**, alertas en tiempo real y copias de seguridad automáticas, manteniendo un consumo en reposo de **~26 % de RAM y 0 B de swap**.

---

## ⚙️ Especificaciones y Rendimiento Real

| Componente | Detalle |
|---|---|
| **Arquitectura** | x86 (32-bit / kernel `686-pae`) |
| **Sistema Operativo** | Debian 12 (Bookworm) sin entorno gráfico (*headless*). Soporte LTS para i386 hasta junio de 2028 |
| **Memoria RAM** | 989 Mi totales (~255 Mi usados / ~734 Mi disponibles / 0 B Swap) |
| **Interfaz de Red** | Fast Ethernet `enp1s0` (IP estática `192.168.1.200/24`) |
| **Interfaz VPN & DDNS** | WireGuard `wg0` (`10.19.174.1/24` — `51820/UDP`) + DuckDNS |
| **Acceso y Seguridad** | SSH solo por clave `ed25519` + UFW (*deny incoming*) + Fail2ban |
| **Vigilancia** | Monit: chequeo de procesos y protocolos (DNS, SSH, SMB), RAM, carga y disco con reinicio automático |
| **Adaptación Hardware** | Tapa ignorada vía `systemd-logind`, teclado PS/2 dañado anulado vía kernel, funcionamiento solo con cable (sin batería) |

---

## 🌐 Topología de Red

Debido a las limitaciones del router del ISP (**Livebox 6**) para personalizar DNS locales, el servidor asume el rol de **DHCP y DNS principal** de toda la red local, resolviendo consultas recursivamente sin depender de terceros.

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
┌──────────────────────┐         ┌──────────────────────────────────────┐
│  Dispositivos LAN    │◄──DHCP──┤      Servidor HomeLab Debian 12      │
│  PCs, Móviles, TVs   │──DNS───►│            192.168.1.200             │
│                      │──SMB───►│                                      │
│                      │──:9090─►│  • UFW + Fail2ban + SSH (ed25519)    │
│                      │◄──WoL───┤  • Pi-hole v6 (DHCP + HaGeZi Pro)    │
└──────────────────────┘         │       └──► Unbound (127.0.0.1:5335)  │
                                 │  • Samba (NAS /srv/compartido)       │
                                 │  • WireGuard (wg0 10.19.174.x)       │
                                 │  • Cockpit (:9090 bajo demanda)      │
                                 │  • Monit (vigilancia + autoarranque) │
                                 │  • Bot Telegram (comandos + WoL)     │
                                 │  • Detector de dispositivos nuevos   │
                                 │  • Cron: DuckDNS + Backups + Alerts  │
                                 └──────────────────▲───────────────────┘
                                                    │
                              ┌─────────────────────┴─────────────────────┐
                              │                                           │
                 (Túnel cifrado 4G/5G / Wi-Fi)                (Alertas ⇅ Comandos)
                              │                                           ▼
                  ┌───────────────────────┐                  ┌─────────────────────────┐
                  │   Clientes Remotos    │                  │   Bot de Telegram API   │
                  │  (iPhone / Portátil)  │                  │   (Alertas + Comandos)  │
                  └───────────────────────┘                  └─────────────────────────┘
```

---

## 🧩 Stack de Servicios y Automatización

| Servicio / Componente | Función | Puerto / Ejecución | Consumo en Reposo | Estado |
|---|---|---|---|---|
| `pihole-FTL` | Bloqueo DNS a nivel de red + Servidor DHCP | `53/TCP-UDP`, `67/UDP`, `80/TCP` | Residente ligero | 🟢 active |
| `unbound` | Servidor DNS recursivo local con validación DNSSEC | `127.0.0.1:5335` (interno) | Residente ligero | 🟢 active |
| `smbd` | Almacenamiento en red (NAS ligero en `/srv/compartido`) | `445/TCP` (solo LAN/VPN) | Residente ligero | 🟢 active |
| `wg-quick@wg0` | VPN WireGuard (acceso LAN + bloqueo de anuncios en 4G/5G) | `51820/UDP` (kernel) | ~0 MiB | 🟢 active |
| `ufw` | Cortafuegos *stateful* (política restrictiva *deny incoming*) | N/A | ~0 MiB | 🟢 active |
| `fail2ban` | Prevención de fuerza bruta SSH (systemd) + aviso a Telegram | `22/TCP` | Residente ligero | 🟢 active |
| `ssh` (Hardened) | Acceso administrativo exclusivo con claves `ed25519` | `22/TCP` (solo LAN/VPN) | Residente ligero | 🟢 active |
| `cockpit.socket` | Panel web de administración Linux (*socket activation*) | `9090/TCP` (solo LAN/VPN) | 0 MiB (bajo demanda) | 🟢 active |
| `monit` | Vigilancia de servicios, protocolos, RAM, carga y disco + reinicio automático con aviso | `2812/TCP` (solo `localhost`) | Residente ligero | 🟢 active |
| `telebot` | Bot de Telegram interactivo (estado, RAM, disco, IP, dispositivos, **Wake-on-LAN**) | *Long polling* saliente (sin puertos abiertos) | Residente ligero | 🟢 active |
| `detector-dispositivos.timer` | Aviso de dispositivos nuevos en la red (leases DHCP + tabla ARP) | Timer systemd cada 2 min | 0 MiB (puntual) | 🟢 active |
| Automatización Sysadmin | DuckDNS, MOTD, alertas Telegram y backups semanales | `cron` / PAM / login | 0 MiB (puntual) | 🟢 active |

---

## 🛠️ Guía de Configuración Técnica

### 1. Modo Headless y Desactivación del Teclado Integrado (GRUB)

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

### 2. Pi-hole v6 + Unbound (DNS Recursivo Privado)

Pi-hole gestiona el DHCP de la red y reenvía únicamente las consultas limpias a Unbound (`127.0.0.1#5335`), eliminando intermediarios DNS y logrando respuestas en caché local de 0 ms.

<details>
<summary>📄 Ver configuración de Unbound (<code>/etc/unbound/unbound.conf.d/pi-hole.conf</code>)</summary>

<!-- 👉 CONSERVA AQUÍ EL CONTENIDO QUE YA TENÍAS -->

</details>

**Listas de bloqueo optimizadas para 1 GB de RAM:**

- Lista base de **StevenBlack**
- **HaGeZi Multi Pro** (formato Adblock nativo en Pi-hole v6, evitando duplicidades con OISD):
  `https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt`
- **Ajuste para VPN:** `Settings → DNS → Interface settings → Permit all origins`.

### 3. Almacenamiento en Red con Samba (NAS)

Carpeta compartida accesible en red local y a través de la VPN en `\\192.168.1.200\Compartido` con autenticación por usuario. También aloja la subcarpeta `/srv/compartido/backups` para facilitar el volcado externo de copias de seguridad.

<details>
<summary>📄 Ver bloque de configuración en <code>/etc/samba/smb.conf</code></summary>

<!-- 👉 CONSERVA AQUÍ EL CONTENIDO QUE YA TENÍAS -->

</details>

### 4. Acceso Remoto con WireGuard (PiVPN) + DuckDNS

Desplegado mediante **PiVPN** sobre `wg0` (`10.19.174.0/24`) y respaldado por **DuckDNS** para mantener el túnel operativo aunque el ISP cambie la IP pública:

- Redirección NAT/PAT en el router del puerto `51820/UDP` hacia `192.168.1.200`.
- **Bloqueo de fugas IPv6** activado para evitar que las operadoras móviles esquiven el filtrado DNS de Pi-hole en 4G/5G.
- **Activación bajo demanda (*On-Demand*) en iOS** excluyendo el SSID doméstico: la VPN se enciende automáticamente al salir de casa y se apaga al volver al Wi-Fi local.
- Endpoint configurado con dominio dinámico (`TU_DOMINIO.duckdns.org:51820`), actualizado también en `/etc/pivpn/wireguard/setupVars.conf` (`pivpnHOST=TU_DOMINIO.duckdns.org`).

<details>
<summary>📄 Ver script de DuckDNS (<code>/opt/duckdns/duck.sh</code>)</summary>

<!-- 👉 CONSERVA AQUÍ EL CONTENIDO QUE YA TENÍAS (sin el token real) -->

</details>

### 5. Endurecimiento y Seguridad (SSH Ed25519 + UFW + Fail2ban)

#### Acceso SSH exclusivo con claves `ed25519`

Configuración modular en `/etc/ssh/sshd_config.d/99-hardening.conf` deshabilitando el inicio de sesión por contraseña y el acceso directo como root:

```text
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

```bash
sudo sshd -t && sudo systemctl reload ssh
```

#### Reglas del Firewall (UFW)

Política por defecto de denegación entrante (*deny incoming*), limitando todos los servicios internos y de administración a la subred local y al túnel VPN:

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

> Los nuevos componentes (bot de Telegram, detector y Monit) **no requieren abrir ningún puerto**: el bot usa *long polling* saliente y la interfaz de Monit solo escucha en `localhost`.

#### Fail2ban sobre systemd + Integración con Telegram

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

### 6. Administración Sysadmin, Alertas por Telegram y Backups

#### Cockpit (Panel Web bajo demanda)

Instalado sin paquetes recomendados (`--no-install-recommends`) para evitar conflictos con la red estática y activar únicamente el socket (`cockpit.socket`): consume **0 MiB en reposo** y se cierra automáticamente al abandonar `https://192.168.1.200:9090`.

```bash
sudo apt update && sudo apt install --no-install-recommends cockpit -y
sudo systemctl enable --now cockpit.socket
```

#### MOTD Personalizado al iniciar sesión SSH

Script ligero en `/etc/update-motd.d/99-homelab` que muestra uptime, consumo de RAM, espacio en disco y estado de los 7 servicios clave en cada inicio de sesión SSH.

<details>
<summary>📄 Ver script de MOTD (<code>/etc/update-motd.d/99-homelab</code>)</summary>

<!-- 👉 CONSERVA AQUÍ EL CONTENIDO QUE YA TENÍAS -->

</details>

#### Alertas en Tiempo Real por Telegram (0 MiB RAM)

Un bot propio notifica al móvil ante los eventos clave mediante un único script central protegido (`chmod 700`):

- **Accesos SSH:** Disparado desde `/etc/pam.d/sshd` con `pam_exec.so` en modo `optional` y en segundo plano (`&`) para no bloquear nunca una sesión si fallase internet.
- **Baneos de Fail2ban:** Acción personalizada `/etc/fail2ban/action.d/telegram.conf` con IP bloqueada y número de intentos.
- **Arranque tras cortes de luz o reinicios:** Tarea `@reboot` en cron con espera de 25 segundos.
- **Resultado de copias de seguridad:** Aviso con el tamaño del archivo generado o alerta inmediata en caso de error.
- **Caídas y recuperaciones de servicios** (Monit, ver sección 9) y **dispositivos nuevos en la red** (ver sección 8).

<details>
<summary>📄 Ver scripts de Telegram y acción de Fail2ban</summary>

<!-- 👉 CONSERVA AQUÍ EL CONTENIDO QUE YA TENÍAS (sin token ni chat_id reales) -->

</details>

#### Copias de Seguridad Semanales con Rotación

El script `/usr/local/bin/homelab-backup.sh` empaqueta toda la configuración crítica (Pi-hole sin la base de datos pesada de historial `pihole-FTL.db`, Unbound, WireGuard/PiVPN, Samba, UFW, Fail2ban, GRUB, MOTD, SSH, DuckDNS y scripts de Telegram), verifica la integridad del `.tar.gz`, conserva únicamente las **4 copias más recientes** en `/srv/compartido/backups` y envía el estado por Telegram.

<details>
<summary>📄 Ver script de backups (<code>/usr/local/bin/homelab-backup.sh</code>) y crontab completo</summary>

<!-- 👉 CONSERVA AQUÍ EL CONTENIDO QUE YA TENÍAS -->

</details>

### 7. Bot de Telegram Interactivo + Wake-on-LAN

Además de enviar alertas, el servidor **responde a comandos** desde el móvil mediante un script Bash con *long polling* (`getUpdates`), ejecutado como servicio systemd:

| Comando | Función |
|---|---|
| `/estado` | Uptime, RAM, disco y estado (🟢/🔴) de todos los servicios |
| `/ram` · `/disco` | Detalle de memoria (`free -h`) y espacio (`df -h /`) |
| `/ip` | IP pública actual |
| `/dispositivos` | Lista de dispositivos conocidos de la red |
| `/equipos` · `/wol <equipo>` | Lista de equipos y encendido remoto por **Wake-on-LAN** (paquete mágico al broadcast `192.168.1.255`) |
| `/ayuda` | Lista de comandos |

**Diseño de seguridad:**

- Usuario de sistema dedicado `telebot` **sin shell ni privilegios de root**.
- *Sandbox* de systemd: `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`.
- **Filtro por `chat_id`**: cualquier mensaje que no venga del chat del administrador se ignora.
- Secretos fuera del código, en `/etc/telebot/telebot.env` (`640 root:telebot`), compartidos con el detector y con Monit.
- Sin puertos abiertos: solo conexiones salientes HTTPS hacia la API de Telegram.

```bash
sudo apt install --no-install-recommends jq wakeonlan
sudo useradd --system --no-create-home --shell /usr/sbin/nologin telebot
sudo install -d -o root -g telebot -m 750 /etc/telebot
```

<details>
<summary>📄 Ver script del bot (<code>/usr/local/bin/telebot.sh</code>)</summary>

```bash
#!/usr/bin/env bash
# Bot interactivo de Telegram para el HomeLab
set -u

source /etc/telebot/telebot.env          # TOKEN y CHAT_ID
EQUIPOS=/etc/telebot/equipos.conf        # formato: "nombre MAC"
OFFSET_FILE=/var/lib/telebot/offset
API="https://api.telegram.org/bot${TOKEN}"
SERVICIOS="pihole-FTL unbound smbd wg-quick@wg0 ufw fail2ban cockpit.socket"
BROADCAST="192.168.1.255"

OFFSET=$(cat "$OFFSET_FILE" 2>/dev/null || echo 0)

enviar() {
  curl -s -m 15 -X POST "$API/sendMessage" \
    --data-urlencode "chat_id=${CHAT_ID}" \
    --data-urlencode "text=$1" > /dev/null
}

lista_equipos() {
  awk '!/^#/ && NF {print $1}' "$EQUIPOS" | xargs
}

estado() {
  echo "🖥️ $(hostname) · $(uptime -p)"
  echo "RAM: $(free -m | awk '/^Mem/ {print $3 " / " $2 " MiB"}')"
  echo "Disco: $(df -h / | awk 'NR==2 {print $3 " / " $2 " (" $5 ")"}')"
  for s in $SERVICIOS; do
    if systemctl is-active --quiet "$s"; then echo "🟢 $s"; else echo "🔴 $s"; fi
  done
}

wol() {
  local nombre="${1:-}" mac=""
  [ -n "$nombre" ] && mac=$(awk -v n="$nombre" '!/^#/ && $1==n {print $2}' "$EQUIPOS")
  if [ -z "$mac" ]; then
    enviar "Uso: /wol <equipo>
Equipos: $(lista_equipos)"
    return
  fi
  if wakeonlan -i "$BROADCAST" "$mac" > /dev/null; then
    enviar "⚡ Paquete mágico enviado a $nombre ($mac)"
  else
    enviar "❌ Error al enviar WoL a $nombre"
  fi
}

procesar() {
  local cmd arg
  read -r cmd arg <<< "$1"
  cmd="${cmd%@*}"                         # quita @NombreDelBot
  case "$cmd" in
    /start|/ayuda) enviar "Comandos:
/estado · resumen del servidor
/ram · memoria
/disco · espacio en disco
/ip · IP pública
/dispositivos · equipos conocidos de la red
/equipos · equipos para WoL
/wol <equipo> · encender un equipo" ;;
    /estado)  enviar "$(estado)" ;;
    /ram)     enviar "$(free -h)" ;;
    /disco)   enviar "$(df -h /)" ;;
    /ip)      enviar "🌍 IP pública: $(curl -s -m 10 https://api.ipify.org)" ;;
    /equipos) enviar "💻 Equipos: $(lista_equipos)" ;;
    /wol)     wol "$arg" ;;
    /dispositivos) enviar "📋 Dispositivos conocidos ($(wc -l < /var/lib/telebot/vistos)):
$(awk '{print "• " $3 " · " $2 " · " $1}' /var/lib/telebot/vistos)" ;;
    *)        enviar "No entiendo «$cmd». Escribe /ayuda" ;;
  esac
}

while true; do
  RESP=$(curl -s -m 60 "$API/getUpdates?timeout=50&offset=${OFFSET}") || { sleep 10; continue; }
  [ "$(jq -r '.ok' <<< "$RESP" 2>/dev/null)" = "true" ] || { echo "Error de la API: $RESP" >&2; sleep 10; continue; }

  while IFS=$'\t' read -r update_id chat texto; do
    OFFSET=$((update_id + 1))
    echo "$OFFSET" > "$OFFSET_FILE"
    [ "$chat" = "$CHAT_ID" ] || { echo "Ignorado mensaje del chat $chat" >&2; continue; }
    [ -n "$texto" ] && procesar "$texto"
  done < <(jq -r '.result[] | [.update_id, (.message.chat.id // ""), (.message.text // "")] | @tsv' <<< "$RESP")
done
```

</details>

<details>
<summary>📄 Ver servicio systemd (<code>/etc/systemd/system/telebot.service</code>)</summary>

```ini
[Unit]
Description=Bot interactivo de Telegram del HomeLab
After=network-online.target
Wants=network-online.target

[Service]
User=telebot
Group=telebot
ExecStart=/usr/local/bin/telebot.sh
Restart=always
RestartSec=15
StateDirectory=telebot
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
```

</details>

### 8. Detección de Dispositivos Nuevos en la Red

Un *timer* de systemd ejecuta cada 2 minutos un script (como el usuario `telebot`) que combina dos fuentes para no perder ningún equipo:

- **Leases DHCP de Pi-hole** (`/etc/pihole/dhcp.leases`): dispositivos con IP automática y su nombre de host.
- **Tabla ARP** (`ip -4 neigh`): también los dispositivos con IP fija que nunca pasan por el DHCP.

En la primera ejecución entra en **modo aprendizaje** (marca como conocido todo lo que ya está conectado, sin avisar). A partir de ahí, cada MAC nueva genera **un único aviso** por Telegram con nombre, IP y MAC, indicando si se trata de una **MAC aleatoria** (típica de móviles). Consumo: **0 MiB en reposo**.

<details>
<summary>📄 Ver script del detector (<code>/usr/local/bin/detector-dispositivos.sh</code>)</summary>

```bash
#!/usr/bin/env bash
# Avisa por Telegram cuando aparece un dispositivo nuevo en la red
set -u

source /etc/telebot/telebot.env          # TOKEN y CHAT_ID
API="https://api.telegram.org/bot${TOKEN}"
LEASES=/etc/pihole/dhcp.leases
VISTOS=/var/lib/telebot/vistos
IFACE=enp1s0

enviar() {
  curl -s -m 15 -X POST "$API/sendMessage" \
    --data-urlencode "chat_id=${CHAT_ID}" \
    --data-urlencode "text=$1" > /dev/null
}

# Dispositivos actuales, una línea por MAC: "mac ip nombre"
actuales() {
  {
    awk 'NF >= 4 {print tolower($2), $3, $4}' "$LEASES" 2>/dev/null
    ip -4 neigh show dev "$IFACE" | awk '/lladdr/ && !/FAILED|INCOMPLETE/ {
      for (i = 1; i <= NF; i++) if ($i == "lladdr") print tolower($(i+1)), $1, "*"
    }'
  } | awk '!visto[$1]++'
}

# Primera ejecución: aprender lo que ya hay, sin avisar
if [ ! -f "$VISTOS" ]; then
  actuales > "$VISTOS"
  enviar "🔍 Detector de dispositivos activado: $(wc -l < "$VISTOS") dispositivos marcados como conocidos."
  exit 0
fi

actuales | while read -r mac ip nombre; do
  grep -qi "^$mac " "$VISTOS" && continue
  echo "$mac $ip $nombre" >> "$VISTOS"

  aviso=""
  case "${mac:1:1}" in
    2|6|a|e) aviso=$'\n'"ℹ️ MAC aleatoria: probablemente un móvil" ;;
  esac

  enviar "🚨 Dispositivo nuevo en la red
Nombre: $nombre
IP: $ip
MAC: $mac$aviso"
done
```

</details>

<details>
<summary>📄 Ver servicio y timer systemd</summary>

```ini
# /etc/systemd/system/detector-dispositivos.service
[Unit]
Description=Detector de dispositivos nuevos en la red
After=network-online.target pihole-FTL.service
Wants=network-online.target

[Service]
Type=oneshot
User=telebot
Group=telebot
ExecStart=/usr/local/bin/detector-dispositivos.sh
StateDirectory=telebot
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
```

```ini
# /etc/systemd/system/detector-dispositivos.timer
[Unit]
Description=Ejecuta el detector de dispositivos cada 2 minutos

[Timer]
OnBootSec=2min
OnUnitActiveSec=2min

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now detector-dispositivos.timer
```

</details>

### 9. Autorreparación de Servicios con Monit

**Monit** revisa cada 2 minutos que los servicios no solo estén en ejecución, sino que **respondan de verdad** (consultas DNS reales a Pi-hole y Unbound, protocolo SSH, puerto SMB). Si un servicio cae, ejecuta un script que lo **reinicia vía systemd** y notifica por Telegram si se ha recuperado o requiere intervención manual. También vigila RAM (> 85 %), carga del sistema y disco (> 85 %), avisando tanto del problema como de la recuperación.

```bash
sudo apt install --no-install-recommends monit
```

<details>
<summary>📄 Ver configuración de Monit (<code>/etc/monit/conf.d/homelab</code>)</summary>

```text
# --- Interfaz local (necesaria para "monit summary") ---
set httpd port 2812 and
    use address localhost
    allow localhost

# --- Sistema ---
check system homelab
    if memory usage > 85% for 3 cycles then exec "/usr/local/bin/monit-telegram.sh"
        else if succeeded then exec "/usr/local/bin/monit-telegram.sh"
    if loadavg (5min) > 3 for 5 cycles then exec "/usr/local/bin/monit-telegram.sh"
        else if succeeded then exec "/usr/local/bin/monit-telegram.sh"

check filesystem raiz with path /
    if space usage > 85% then exec "/usr/local/bin/monit-telegram.sh"
        else if succeeded then exec "/usr/local/bin/monit-telegram.sh"

# --- Servicios (el nombre del check = nombre de la unidad systemd) ---
check process pihole-FTL matching "pihole-FTL"
    if does not exist then exec "/usr/local/bin/monit-reiniciar.sh" repeat every 3 cycles
    if failed host 127.0.0.1 port 53 type udp protocol dns for 2 cycles then exec "/usr/local/bin/monit-reiniciar.sh" repeat every 3 cycles

check process unbound matching "unbound"
    if does not exist then exec "/usr/local/bin/monit-reiniciar.sh" repeat every 3 cycles
    if failed host 127.0.0.1 port 5335 type udp protocol dns for 2 cycles then exec "/usr/local/bin/monit-reiniciar.sh" repeat every 3 cycles

check process smbd matching "smbd"
    if does not exist then exec "/usr/local/bin/monit-reiniciar.sh" repeat every 3 cycles
    if failed host 127.0.0.1 port 445 type tcp for 2 cycles then exec "/usr/local/bin/monit-reiniciar.sh" repeat every 3 cycles

check process ssh with pidfile /run/sshd.pid
    if does not exist then exec "/usr/local/bin/monit-reiniciar.sh" repeat every 3 cycles
    if failed host 127.0.0.1 port 22 protocol ssh for 2 cycles then exec "/usr/local/bin/monit-reiniciar.sh" repeat every 3 cycles

check process fail2ban matching "fail2ban-server"
    if does not exist then exec "/usr/local/bin/monit-reiniciar.sh" repeat every 3 cycles

check process telebot matching "telebot.sh"
    if does not exist then exec "/usr/local/bin/monit-reiniciar.sh" repeat every 3 cycles

# --- WireGuard (no es un proceso: se comprueba con systemd) ---
check program wireguard with path "/usr/bin/systemctl is-active --quiet wg-quick@wg0"
    if status != 0 for 2 cycles then exec "/usr/local/bin/monit-telegram.sh"
        else if succeeded then exec "/usr/local/bin/monit-telegram.sh"
```

</details>

<details>
<summary>📄 Ver scripts de aviso y reinicio (<code>monit-telegram.sh</code> y <code>monit-reiniciar.sh</code>)</summary>

```bash
#!/usr/bin/env bash
# /usr/local/bin/monit-telegram.sh — Aviso de Monit por Telegram (Monit rellena las variables MONIT_*)
source /etc/telebot/telebot.env
TEXTO="🛟 Monit · ${MONIT_SERVICE:-?}
${MONIT_DESCRIPTION:-${MONIT_EVENT:-evento}}"
curl -s -m 15 -X POST "https://api.telegram.org/bot${TOKEN}/sendMessage" \
  --data-urlencode "chat_id=${CHAT_ID}" \
  --data-urlencode "text=${TEXTO}" > /dev/null
```

```bash
#!/usr/bin/env bash
# /usr/local/bin/monit-reiniciar.sh — Reinicia el servicio (nombre del check = unidad systemd) y avisa
UNIDAD="${MONIT_SERVICE:?}"
systemctl restart "$UNIDAD"
sleep 5
if systemctl is-active --quiet "$UNIDAD"; then
  RESULTADO="✅ Reiniciado correctamente"
else
  RESULTADO="❌ No ha podido arrancar: revisar a mano"
fi
MONIT_DESCRIPTION="${MONIT_DESCRIPTION:-Servicio caído}
${RESULTADO}" /usr/local/bin/monit-telegram.sh
```

```bash
sudo chmod 750 /usr/local/bin/monit-telegram.sh /usr/local/bin/monit-reiniciar.sh
sudo monit -t && sudo systemctl restart monit
sudo monit summary
```

> Para parar un servicio a propósito sin que Monit lo resucite: `sudo monit unmonitor <servicio>` y, al terminar, `sudo monit monitor <servicio>`.

</details>

---

## 🔍 Verificación de Estado

Comando de comprobación rápida de memoria y servicios activos:

```bash
free -h && systemctl is-active pihole-FTL unbound smbd wg-quick@wg0 ufw fail2ban cockpit.socket monit telebot detector-dispositivos.timer
```

```text
               total       usado       libre  compartido   búf/caché   disponible
Mem:           989Mi       255Mi       232Mi        12Mi       652Mi       734Mi
Inter:         974Mi          0B       974Mi
active
active
active
active
active
active
active
active
active
active
```

Estado detallado de la vigilancia:

```bash
sudo monit summary
```

---

## 🧠 Retos Técnicos Resueltos

- **Bloqueo en el arranque desatendido:** El teclado interno dañado enviaba pulsaciones fantasma que detenían la cuenta atrás de GRUB. Solucionado anulando el temporizador (`GRUB_TIMEOUT=0`) y deshabilitando el bus PS/2 del teclado en el kernel (`i8042.nokbd`) sin afectar periféricos USB.
- **Optimización en 1 GB de RAM:** Uso exclusivo de servicios nativos de Debian, selección de HaGeZi Multi Pro en formato Adblock en lugar de apilar listas redundantes y despliegue de Cockpit con `--no-install-recommends` vía *socket activation* para mantener 0 MiB de consumo en reposo. Tras añadir bot, detector y Monit, el consumo sigue en ~26 % de RAM y 0 B de swap.
- **Integración VPN + Firewall + DDNS:** Configuración explícita de `ufw route allow in on wg0 out on enp1s0`, *Permit all origins* en Pi-hole, bloqueo de fugas IPv6 en clientes móviles y actualización automática de IP mediante DuckDNS cada 5 minutos.
- **Seguridad y resiliencia en producción:** Endurecimiento modular de OpenSSH (`ed25519` obligatorio), Fail2ban sobre `backend = systemd`, notificaciones PAM no bloqueantes y backups verificados con rotación automática.
- **Notificaciones fiables en la autorreparación:** La regla `if changed pid` de Monit no generaba aviso cuando era el propio Monit quien reiniciaba el servicio. Solucionado sustituyendo el reinicio implícito por una acción `exec` que reinicia la unidad vía systemd, comprueba el resultado y lo notifica (`✅`/`❌`), con reintentos cada 3 ciclos.
- **Bot interactivo seguro sin abrir puertos:** *Long polling* saliente en lugar de webhook, usuario de sistema sin privilegios con *sandbox* de systemd, filtro estricto por `chat_id` y secretos centralizados en un único fichero `640`. Los tokens se introducen con `read -s` para que no queden en el historial de la shell.
- **Detección de dispositivos con IP fija:** Los leases de DHCP no muestran los equipos con IP estática; combinarlos con la tabla ARP (`ip neigh`) permite detectarlos todos, con modo aprendizaje inicial para evitar falsos positivos.

---

## 🚀 Roadmap

### Completado

- [x] Pi-hole v6 (DHCP/DNS) + Unbound recursivo con DNSSEC y listas HaGeZi Pro.
- [x] Almacenamiento compartido en red local y VPN mediante Samba.
- [x] Acceso remoto cifrado con WireGuard (PiVPN) + DDNS automático con DuckDNS.
- [x] Panel web de administración bajo demanda (Cockpit) y MOTD personalizado.
- [x] Sistema de alertas en tiempo real por Telegram (SSH, Fail2ban, `@reboot` y backups).
- [x] Autenticación SSH exclusiva mediante claves `ed25519` y desactivación de contraseñas.
- [x] Copias de seguridad semanales automatizadas con verificación y rotación.
- [x] Bot de Telegram interactivo (estado, RAM, disco, IP, dispositivos) con usuario sin privilegios y *sandbox* systemd.
- [x] Wake-on-LAN remoto desde Telegram para encender equipos de la LAN.
- [x] Detección y aviso de dispositivos nuevos en la red (leases DHCP + ARP).
- [x] Autorreparación de servicios con Monit (procesos, DNS, SSH, SMB, RAM, carga y disco) con avisos por Telegram.

### Próximas Ideas

- [ ] Activación de `zram-tools` para compresión de memoria en RAM.
- [ ] Nube web privada / acceso HTTP-WebDAV sobre `/srv/compartido` (FileBrowser / Nginx).
- [ ] Sincronización automática entre dispositivos (Syncthing) o servidor multimedia ligero (MiniDLNA).
