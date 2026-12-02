# Arquitectura

## 1. Visión general

El servidor ejecuta tres contenedores en una red interna creada por Docker Compose. El único servicio que escucha en el exterior es SSH (22/tcp). La aplicación web se publica **solo en `127.0.0.1:8080`**, y el administrador llega a ella mediante un túnel SSH.

```mermaid
flowchart LR
    subgraph Cliente["Portátil del administrador"]
        N[Navegador<br/>http://localhost:8080/guacamole]
        S[Cliente SSH<br/>Host guac-tunnel]
    end
    subgraph VPS["VPS Debian · cortafuegos INPUT = DROP salvo 22/tcp"]
        SSHD[sshd :22]
        subgraph Docker["Red interna Docker 172.18.0.0/16"]
            G[guacamole<br/>127.0.0.1:8080]
            D[guacd]
            P[(postgres 16<br/>volumen pgdata)]
        end
    end
    N -->|localhost:8080| S
    S ==>|Túnel SSH cifrado| SSHD
    SSHD -->|LocalForward| G
    G --> D
    G --> P
    D -.->|RDP / VNC / SSH| T[Máquinas destino]
```

## 2. Contenedores

| Contenedor | Imagen | Puertos publicados | Persistencia |
|---|---|---|---|
| `guacd` | `guacamole/guacd:latest` | ninguno | — |
| `guac-postgres` | `postgres:16` | ninguno | volumen `pgdata` |
| `guacamole` | `guacamole/guacamole:latest` | `127.0.0.1:8080` | — |

Los contenedores se comunican por nombre de servicio (`guacd`, `postgres`) dentro de la red interna `172.18.0.0/16`.

## 3. Flujo de arranque

```mermaid
sequenceDiagram
    participant A as Administrador
    participant C as docker compose
    participant PG as postgres
    participant GU as guacamole
    A->>C: docker compose up -d
    C->>PG: Crea contenedor y monta ./init
    PG->>PG: Ejecuta initdb.sql (23 tablas)
    C->>GU: Arranca tras guacd y postgres (depends_on)
    GU->>PG: Conecta con POSTGRESQL_* del .env
```

## 4. Modelo de seguridad por capas

```mermaid
flowchart TB
    A[Internet] --> B{Cortafuegos iptables<br/>política INPUT DROP}
    B -->|22/tcp| C[sshd: solo clave ed25519]
    B -->|resto| X[Descartado]
    C --> D[Túnel LocalForward]
    D --> E[127.0.0.1:8080 solo loopback]
    E --> F[Guacamole + autenticación propia]
```

- **Binding local:** el puerto 8080 no se publica en `0.0.0.0`.
- **Cortafuegos:** solo entran loopback, conexiones establecidas, SSH e ICMP; IPv4 e IPv6.
- **Secretos:** la contraseña de PostgreSQL se genera con `openssl rand` y vive en `.env` con permisos `600`, nunca en el compose.

## 5. Estructura del proyecto en el servidor

```text
~/stacks/guacamole/
├── docker-compose.yaml
├── .env                # POSTGRES_PASSWORD (chmod 600)
└── init/
    └── initdb.sql      # esquema de Guacamole para PostgreSQL
```
