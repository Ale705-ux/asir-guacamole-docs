# Guía de despliegue

Guía para desplegar Guacamole **desde cero** en un VPS Debian. Sustituye `<IP_VPS>` por la IP de tu servidor y `<usuario>` por tu usuario SSH.

## 1. Requisitos previos

- VPS Debian con acceso SSH por clave (usuario con `sudo`).
- Puerto 22/tcp accesible desde tu equipo.
- Cliente OpenSSH en tu portátil.
- Conexión a Internet en el servidor (descarga de imágenes, ~500 MB).

Comprueba la versión del sistema:

```bash
cat /etc/os-release
```

## 2. Instalar Docker Engine y Compose

```bash
. /etc/os-release
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/$ID/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/$ID $VERSION_CODENAME stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker $USER
```

Cierra sesión y vuelve a entrar para que el grupo `docker` se aplique. Verifica:

```bash
docker --version && docker compose version
docker run --rm hello-world
```

## 3. Preparar el stack

Script `crear_stack.sh`: crea las carpetas, genera el SQL del esquema y una contraseña aleatoria.

```bash
#!/bin/bash
set -e
mkdir -p ~/stacks/guacamole/init
cd ~/stacks/guacamole
docker run --rm guacamole/guacamole:latest /opt/guacamole/bin/initdb.sh --postgresql > init/initdb.sql
chmod 644 init/initdb.sql
echo "POSTGRES_PASSWORD=$(openssl rand -hex 16)" > .env
chmod 600 .env
ls -la ~/stacks/guacamole ~/stacks/guacamole/init
```

```bash
chmod +x crear_stack.sh && ./crear_stack.sh
```

### Variables de entorno

| Variable | Dónde | Descripción |
|---|---|---|
| `POSTGRES_PASSWORD` | `.env` | Contraseña de `guacamole_user`; la leen `postgres` y `guacamole` |

## 4. Fichero `docker-compose.yaml`

```yaml
services:
  guacd:
    image: guacamole/guacd:latest
    container_name: guacd
    restart: unless-stopped

  postgres:
    image: postgres:16
    container_name: guac-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: guacamole_db
      POSTGRES_USER: guacamole_user
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - ./init:/docker-entrypoint-initdb.d:ro
      - pgdata:/var/lib/postgresql/data

  guacamole:
    image: guacamole/guacamole:latest
    container_name: guacamole
    restart: unless-stopped
    depends_on:
      - guacd
      - postgres
    environment:
      GUACD_HOSTNAME: guacd
      POSTGRESQL_HOSTNAME: postgres
      POSTGRESQL_DATABASE: guacamole_db
      POSTGRESQL_USER: guacamole_user
      POSTGRESQL_USERNAME: guacamole_user
      POSTGRESQL_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "127.0.0.1:8080:8080"

volumes:
  pgdata:
```

## 5. Arrancar y comprobar

```bash
cd ~/stacks/guacamole
docker compose up -d
docker ps -a
```

Resultado esperado: tres contenedores en estado `Up`.

```bash
docker logs guac-postgres 2>&1 | grep -E "initdb.sql|CREATE TABLE" | head -15
docker exec guac-postgres psql -U guacamole_user -d guacamole_db -c '\dt'
```

Resultado esperado: 23 tablas. Comprueba que el 8080 escucha solo en loopback:

```bash
sudo ss -tlnp
```

Debe aparecer `127.0.0.1:8080`, no `0.0.0.0:8080`.

## 6. Cortafuegos

Script `firewall.sh`: solo permite loopback, conexiones establecidas, SSH e ICMP.

> **Importante:** mantén abierta una segunda sesión de root mientras lo aplicas, por si te quedas fuera.

```bash
#!/bin/bash
set -e
sudo apt install -y iptables iptables-persistent
for T in iptables ip6tables; do
  sudo $T -A INPUT -i lo -j ACCEPT
  sudo $T -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
  sudo $T -A INPUT -p tcp --dport 22 -j ACCEPT
done
sudo iptables -A INPUT -p icmp -j ACCEPT
sudo ip6tables -A INPUT -p ipv6-icmp -j ACCEPT
sudo iptables -P INPUT DROP
sudo ip6tables -P INPUT DROP
sudo netfilter-persistent save
```

```bash
chmod +x firewall.sh && ./firewall.sh
sudo iptables -L INPUT -n -v
```

## 7. Verificar desde el cliente

En PowerShell del portátil:

```powershell
Test-NetConnection <IP_VPS> -Port 8080
Test-NetConnection <IP_VPS> -Port 22
```

Esperado: 8080 → `TcpTestSucceeded : False`; 22 → `True`.

## 8. Configurar el túnel en el cliente

Añade al fichero `~/.ssh/config` (usa codificación ASCII):

```text
Host guac-server
    HostName <IP_VPS>
    User <usuario>
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

Host guac-tunnel
    HostName <IP_VPS>
    User <usuario>
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    LocalForward 8080 127.0.0.1:8080
    ServerAliveInterval 30
    ServerAliveCountMax 3
    ExitOnForwardFailure yes
```

Para el uso diario consulta el [manual de usuario](user_manual.md).
