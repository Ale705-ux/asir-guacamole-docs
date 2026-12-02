# Manual de usuario y troubleshooting

## 1. Acceder a Guacamole

Guacamole **no es accesible desde Internet**. Hay que abrir antes el túnel SSH.

1. En una terminal del portátil, abre el túnel y déjalo abierto:

   ```powershell
   ssh guac-tunnel
   ```

2. En el navegador, entra en:

   ```text
   http://localhost:8080/guacamole/
   ```

3. Inicia sesión con tu usuario de Guacamole.
4. Para terminar, cierra la sesión web y escribe `exit` en la terminal del túnel.

## 2. Entrar al servidor por terminal

```powershell
ssh guac-server
```

## 3. Comandos de mantenimiento

Desde `~/stacks/guacamole` en el servidor:

```bash
docker compose ps                # estado de los contenedores
docker compose logs -f guacamole # logs en directo
docker compose restart           # reiniciar el stack
docker compose pull && docker compose up -d   # actualizar imágenes
```

## 4. Resolución de problemas (troubleshooting)

| Síntoma | Causa probable | Solución |
|---|---|---|
| El navegador da `ERR_CONNECTION_REFUSED` en `localhost:8080` | El túnel no está abierto | Ejecuta `ssh guac-tunnel` y déjalo abierto |
| `ssh guac-tunnel` termina con error de *forward* | El 8080 del portátil ya está en uso | Cierra el proceso que lo usa o cambia el puerto local en `LocalForward` |
| `ERR_CONNECTION_TIMED_OUT` con la IP pública | Es lo esperado: el 8080 no es público | Usa el túnel |
| Nada responde por SSH tras aplicar el cortafuegos | Regla del 22/tcp mal puesta | Entra por la consola del proveedor del VPS y revisa `iptables -L INPUT -n -v` |
| Un contenedor no está `Up` | Fallo de arranque o contraseña distinta | `docker compose logs <servicio>` |
| Error de autenticación de Guacamole con PostgreSQL | `.env` cambiado tras la primera inicialización | Restaura la contraseña original o recrea el volumen (`docker compose down -v`, **borra los datos**) |
| `permission denied` al usar `docker` | El usuario no está en el grupo `docker` | `sudo usermod -aG docker $USER` y volver a entrar |

## 5. Comprobaciones rápidas

```bash
docker ps -a                 # tres contenedores en Up
sudo ss -tlnp                # 8080 solo en 127.0.0.1
sudo iptables -L INPUT -n -v # política DROP y solo SSH
```
