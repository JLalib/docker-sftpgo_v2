# 📁  SFTPGO en Docker

Despliega **SFTPGO**, servidor SFTP/FTP/WebDAV con administración web, usando Docker.

---

## 🚀  Descripción

SFTPGO es un servidor SFTP/FTP/WebDAV con autenticación flexible, dominio de usuario granular y soporte para multiplataforma. Este archivo `docker-compose.yml` configura el despliegue complet
o con:

- **WebAdmin** en `http://localhost:8080` para gestionar usuarios y reglas.
- **SFTP** en el puerto `2022` (puerto estándar).
- **FTP** en el puerto `2121` (opcional, pero evita conflictos con el puerto `21` estándar).
- **WebDAV** vía HTTP en el puerto `80` (opcional).
- **Persistencia de datos**: Todos los archivos de configuración y home de usuarios se guardan en volúmenes.

---

## ⚙️  Configuración

### `docker-compose.yml`

```yaml
services:
  sftpgo:
    image: drakkan/sftpgo:latest
    container_name: sftpgo
    restart: unless-stopped
    ports:
      - "8080:8080"   # WebAdmin (http://localhost:8080)
      - "2022:2022"   # SFTP
      - "2121:2121"   # FTP (opcional)
      - "80:80"       # WebDAV HTTP (opcional)
    volumes:
      - sftpgo-data:/srv/sftpgo    # Configuración (usuarios, reglas)
      - sftpgo-home:/var/lib/sftpgo # Home de usuarios

volumes:
  sftpgo-data:
  sftpgo-home:
```

---

## 🌊  Primeros Pasos

### Despliegue y acceso
1. **Despliega el contenedor:**
   ```bash
   docker-compose up -d
   ```

2. **Accede al WebAdmin:**
   - Abre `http://localhost:8080` en tu navegador.
   - **Credenciales iniciales:**
     - **Usuario:** `admin`
     - **Contraseña:** `admin`
     *(Cambia estas credenciales al primer acceso).*

---

## 📂  Persistencia

| Volumen       | Descripción                                                                                  | Ruta en el Contenedor     |
|---------------|----------------------------------------------------------------------------------------------|-----------------------------|
| `sftpgo-data` | Almacena configuración del servidor (usuarios, reglas, plugins, etc.).                       | `/srv/sftpgo`               |
| `sftpgo-home` | Contiene los directorios `/home/` de los usuarios SFTP.                                        | `/var/lib/sftpgo`           |

---

## 💻  Configuración Avanzada

### Crear un usuario desde la línea de comandos
1. **Ingresa a la consola del contenedor:**
   ```bash
   docker exec -it sftpgo sh
   ```

2. **Crea un usuario:**
   ```bash
   sftpgo createuser \
     -u nombre_usuario \
     -p contraseña_segura \
     -h /var/lib/sftpgo/nombre_usuario
   ```

- **Argumentos:**
  `-u`: Nombre del usuario.
  `-p`: Contraseña del usuario.
  `-h`: Ruta home absoluta.

---

### Activar WebDAV

1. Abre **Configuración > WebDAV** en el WebAdmin.
2. Configura reglas y certificados SSL (opcional).
3. Guarda cambios y reinicia.

---

## ⚠️  Seguridad

- **Cambia `admin:admin` al iniciar.**
- Restringe puertos con **firewall**, usa autenticación **LDAP/OAuth** y configura límites de ancho de banda.
- Evita exponer servicios innecesarios.

---

## 🛠️  Comandos Útiles

| Acción                     | Comando                     |
|----------------------------|-----------------------------|
| Iniciar/Reiniciar          | `docker-compose up -d`      |
| Ver logs                   | `docker logs -f sftpgo`     |
| Detener                    | `docker-compose down`       |
| Acceder a la consola       | `docker exec -it sftpgo sh` |

---

## 🔗  Enlaces

- **OFICIAL**: [https://sftpgo.webclouds.com/](https://sftpgo.webclouds.com/)
