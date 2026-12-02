# asir-guacamole-docs

Documentación técnica (*Docs as Code*) del despliegue de **Apache Guacamole** en un VPS Debian con Docker Compose, acceso blindado y túnel SSH.

> Proyecto de **2º ASIR · IES Politécnico Jesús Marín · curso 2026/2027**. Autor: Alejandro Padilla Acedo.

## Visión general

Guacamole es un *gateway* de escritorio remoto sin cliente: desde el navegador permite abrir sesiones RDP, VNC o SSH. Aquí se despliega con tres contenedores y se deja **sin ningún puerto web abierto a Internet**: solo se llega a él por un túnel SSH.

## Tecnologías

| Componente | Versión / imagen | Función |
|---|---|---|
| Debian (VPS) | 13 | Servidor |
| Docker + Compose | Docker 29.10 · Compose v5.8 | Orquestación |
| `guacamole/guacd` | `latest` | Demonio proxy de protocolos remotos |
| `guacamole/guacamole` | `latest` | Aplicación web |
| `postgres` | `16` | Base de datos de usuarios y conexiones |
| iptables-persistent | — | Cortafuegos persistente |
| OpenSSH | — | Acceso y túnel |

## Documentación completa

- [Arquitectura](docs/architecture.md): diagramas de red, contenedores y flujo de acceso.
- [Despliegue](docs/deployment.md): guía paso a paso desde cero.
- [Manual de usuario y troubleshooting](docs/user_manual.md): acceso por túnel y resolución de problemas.

## Inicio rápido

```bash
git clone https://github.com/Ale705-ux/asir-guacamole-docs.git
cd asir-guacamole-docs
# seguir docs/deployment.md
```

## Licencia

MIT.
