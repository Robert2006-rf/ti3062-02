# Guía de implementación TI3062 · lista 02 (red 10.2.0.0/16: la IP no lleva cero a la izquierda)


Regla de oro: hostname `web-02` / `bd-02` visible en TODAS las capturas, y cada captura se sube al sistema como evidencia con su tarea/control.

## 1. Red en AWS (consola)
- Subred pública 10.2.1.0/24 (auto-asignar IP pública: sí) + IGW-02 + tabla de rutas con 0.0.0.0/0 → IGW.
- Subred privada 10.2.2.0/24 (auto-asignar IP pública: NO) + tabla de rutas propia solo local.
- sg-web-02: 80/443 desde 0.0.0.0/0; 22 desde TU IP/32.
- sg-bd-02: 3306 (o 5432) origen = sg-web-02; 22 origen = sg-web-02.
- Instalar paquetes en bd-02: ruta/NAT temporal, luego eliminarla y capturar tabla de rutas + `ping 8.8.8.8` fallido.
- Snapshots de ambos volúmenes (EC2 > Volúmenes > Crear snapshot).

## 2. Hardening (en AMBAS instancias)
```bash
sudo hostnamectl set-hostname web-02        # bd-02 en la otra
# Grupos y usuarios (máx. 3 usuarios, sufijo 02)
sudo groupadd admin-02; sudo groupadd dev-02; sudo groupadd audit-02
sudo useradd -m -s /bin/bash -G admin-02,sudo adm_02
sudo useradd -m -s /bin/bash -G dev-02 dev_02
sudo useradd -m -s /bin/bash -G audit-02 aud_02
sudo mkdir -p /srv/{admin,dev,audit}-02
sudo chgrp admin-02 /srv/admin-02; sudo chgrp dev-02 /srv/dev-02; sudo chgrp audit-02 /srv/audit-02
sudo chmod 770 /srv/*-02
# sudoers con comandos específicos (nunca ALL para no admin)
echo '%dev-02 ALL=(root) /usr/bin/systemctl restart apache2, /usr/bin/systemctl status apache2' | sudo tee /etc/sudoers.d/dev-02
echo '%audit-02 ALL=(root) /usr/bin/ausearch, /usr/bin/aureport, /usr/bin/journalctl' | sudo tee /etc/sudoers.d/audit-02
sudo chmod 440 /etc/sudoers.d/*; sudo visudo -c
# Llaves ED25519 por usuario (genéralas en tu PC con ssh-keygen -t ed25519 y pega la pública)
sudo -u dev_02 mkdir -m700 /home/dev_02/.ssh   # pegar clave en authorized_keys (chmod 600)
```
`/etc/ssh/sshd_config.d/99-hard.conf`:
```
PermitRootLogin no
PasswordAuthentication no
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
MaxSessions 2
AllowGroups admin-02 dev-02 audit-02
```
Valida con `sudo sshd -t && sudo systemctl restart ssh`. **No cierres tu sesión actual hasta probar una nueva.**

**MFA TOTP (admin):**
```bash
sudo apt install -y libpam-google-authenticator
sudo -u adm_02 google-authenticator -t -d -f -r 3 -R 30 -w 3   # NO captures el QR ni el secreto
# /etc/pam.d/sshd  -> agregar: auth required pam_google_authenticator.so
# sshd_config.d: KbdInteractiveAuthentication yes ; UsePAM yes
# AuthenticationMethods publickey,keyboard-interactive   (solo para el admin vía bloque Match Group admin-02)
```
**UFW:**
```bash
# web
sudo ufw default deny incoming; sudo ufw allow 80,443/tcp; sudo ufw allow from TU_IP to any port 22 proto tcp; sudo ufw enable
# bd
sudo ufw default deny incoming; sudo ufw allow from 10.2.1.0/24 to any port 3306 proto tcp; sudo ufw allow from 10.2.1.0/24 to any port 22 proto tcp; sudo ufw enable
```
**LUKS en /respaldos (bd-02):** usa un volumen EBS adicional o un archivo contenedor.
```bash
sudo fallocate -l 2G /luks.img
sudo cryptsetup luksFormat /luks.img && sudo cryptsetup open /luks.img respaldos
sudo mkfs.ext4 /dev/mapper/respaldos && sudo mkdir /respaldos && sudo mount /dev/mapper/respaldos /respaldos
sudo cryptsetup close respaldos     # P8: intenta montar/leer cerrado -> ilegible (file /luks.img)
```
**auditd:** `sudo apt install -y auditd` y en `/etc/audit/rules.d/hard.rules`:
```
-w /usr/bin/sudo -p x -k sudo_uso
-w /etc/passwd -p wa -k passwd
-w /etc/sudoers -p wa -k sudoers
-w /etc/sudoers.d/ -p wa -k sudoers
-w /etc/ssh/sshd_config -p wa -k sshd
-w /var/log/auth.log -p r -k ssh_acceso
```
`sudo augenrules --load; sudo auditctl -l`

## 3. Base de datos (bd-02, MariaDB)
```sql
CREATE DATABASE ti3062_02;
CREATE USER 'app_02'@'10.2.1.%' IDENTIFIED BY 'CLAVE_FUERTE';   -- nunca '%'
GRANT SELECT,INSERT ON ti3062_02.* TO 'app_02'@'10.2.1.%';
```
En `/etc/mysql/mariadb.conf.d/50-server.cnf`: `bind-address = 10.2.2.X` (IP privada de bd). Mínimo 2 tablas relacionadas (ej. `categorias` y `registros` con FOREIGN KEY). Credenciales de la app en un `.env` fuera del repo/webroot (y `.gitignore`).

**Respaldo diario + restauración:**
```bash
# /usr/local/bin/backup_bd.sh (chmod 700; credenciales en ~/.my.cnf de root)
mysqldump ti3062_02 | gzip > /respaldos/ti3062_02_$(date +%F).sql.gz
# crontab -e (root):  0 2 * * * /usr/local/bin/backup_bd.sh
# Restauración probada: gunzip < archivo.sql.gz | mysql ti3062_02_test
```
(El volumen /respaldos debe estar montado al ejecutar el cron.)

## 4. Comandos de pruebas P1–P8
| ID | Comando | Esperado |
|---|---|---|
| P1 | navegador a `http://IP_web` + insertar y listar | Operativa |
| P2 | `nmap -Pn -p- IP_o_nombre_bd` desde tu PC | Sin acceso / sin IP pública |
| P3 | `mysql -h 10.2.2.X -u app_02 -p ti3062_02` desde web-02 (y fallo desde otro origen) | Solo desde web |
| P4 | `ping -c3 8.8.8.8; curl -m5 https://example.com` en bd-02 | Falla |
| P5 | `ssh -o PubkeyAuthentication=no usuario@IP` y `ssh root@IP` | Rechazado |
| P6 | SSH admin sin código TOTP | Rechazado |
| P7 | `sudo apt update` como dev_02; luego `sudo ausearch -k sudo_uso` | Denegado + registrado |
| P8 | `sudo cryptsetup close respaldos; file /luks.img; strings /luks.img \| head` | Ilegible |

Mapa NIST sugerido: AC-6 (mínimo privilegio, sudoers), IA-2(1) (MFA), SC-7 (SG/UFW/subredes), AU-2/AU-12 (auditd), SC-28 (LUKS), CP-9 (respaldos), AC-17 (SSH).

## 5. Entrega
1. Repo público `ti3062-02` con `index.html`, `README.md` y `data/proyecto-02.json` (Exportar JSON desde el sistema). Mínimo 15 commits en 3 días distintos: haz commits pequeños y reales a medida que avanzas (un commit por módulo/avance).
2. Cloudflare Pages: Workers & Pages > Create > Pages > conectar GitHub > proyecto `ti3062-02` (sin build, directorio raíz).
3. README: descripción, autor, URL publicada, instrucciones de uso.
4. Antes de la defensa: infraestructura encendida, prueba Exportar/Importar JSON y Generar PDF modificando un dato.
5. Oculta IPs públicas parcialmente; jamás subas llaves privadas, secretos MFA ni QR.
