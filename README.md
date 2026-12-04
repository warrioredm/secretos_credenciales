# Credenciales y Secretos

# Instalación y configuración de Vaultwarden con Docker y Nginx


<img width="1674" height="714" alt="image" src="https://github.com/user-attachments/assets/15a9842a-381d-4fc6-82e6-25811e41b0b5" />


## 1. Descripción

Este documento describe el procedimiento para desplegar **Vaultwarden** utilizando Docker Compose y Nginx como proxy inverso, habilitando conexiones HTTPS mediante un certificado SSL autofirmado.

### Componentes utilizados

- Linux (Ubuntu/Debian)
- Docker y Docker Compose
- Vaultwarden
- Nginx
- OpenSSL
- Argon2

### Configuración del entorno

| Parámetro | Valor |
|-----------|-------|
| Dominio | indesap.local |
| Protocolo | HTTPS |
| Puerto HTTP | 80 |
| Puerto HTTPS | 443 |
| Certificado | Autofirmado |
| Directorio del proyecto | ~/vaultwarden/ |
| Directorio de certificados | /etc/ssl/vaultwarden/ |

> **Nota:** Este procedimiento supone que Docker y Docker Compose ya se encuentran instalados y funcionando.

---

## 2. Generación del certificado SSL autofirmado

Para habilitar HTTPS se debe generar un certificado autofirmado utilizando OpenSSL.

### 2.1. Crear el directorio de certificados

Desde la ruta home/ de WSL ejecutar:

<img width="803" height="77" alt="image" src="https://github.com/user-attachments/assets/a417f4f3-681f-46ff-9551-e280f206902f" />


```bash
sudo mkdir -p /etc/ssl/vaultwarden
```

### 2.2. Generar el certificado

Ejecutar el siguiente comando:

```bash
sudo openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
  -keyout /etc/ssl/vaultwarden/origin.key \
  -out /etc/ssl/vaultwarden/origin.pem \
  -subj "/CN=indesap.local" \
  -addext "subjectAltName=DNS:indesap.local"
```

Este comando genera los siguientes archivos:

| Archivo | Descripción |
|---------|-------------|
| origin.key | Clave privada del certificado SSL |
| origin.pem | Certificado SSL autofirmado |

El certificado tendrá una vigencia de **365 días**.

### 2.3. Proteger la clave privada

Se recomienda restringir los permisos de la clave privada:

```bash
sudo chmod 600 /etc/ssl/vaultwarden/origin.key
sudo chmod 644 /etc/ssl/vaultwarden/origin.pem
```

> **Importante:** Al tratarse de un certificado autofirmado, los navegadores mostrarán una advertencia de seguridad hasta que el certificado sea incorporado como confiable en los equipos cliente.

---

## 3. Configuración de resolución DNS local en Windows

Para acceder a Vaultwarden mediante el dominio `indesap.local`, es necesario configurar la resolución del nombre hacia la dirección IP de la máquina virtual.

### 3.1. Editar el archivo hosts

En el equipo Windows:

1. Abrir el **Bloc de notas** como administrador.
2. Seleccionar **Archivo > Abrir**.
3. Navegar hasta la siguiente ruta:

```text
C:\Windows\System32\drivers\etc\hosts
```

4. En WSL ejecutar `ifconfig` y buscar la IP que expone, aparece como eth0 y una vez con la IP agregar la siguiente entrada en el archivo hosts de Windows:

```text
<IP-VM> indesap.local
```

Reemplazar `<IP-VM>` por la dirección IP real de la máquina virtual donde se encuentra instalado Vaultwarden.

Ejemplo:

```text
192.168.1.100 indesap.local
```
<img width="724" height="538" alt="image" src="https://github.com/user-attachments/assets/e9c9ca50-8ef6-4b4f-99d2-acc7ecc863b9" />

---

## 4. Creación del proyecto Vaultwarden

Crear un directorio para almacenar los archivos de configuración y los datos persistentes del servicio.

### 4.1. Crear la carpeta del proyecto

Desde el directorio personal del usuario:

```bash
cd ~
mkdir -p vaultwarden/
cd vaultwarden/
```

### 4.2. Estructura esperada del proyecto

La estructura será la siguiente:

```text
vaultwarden/
├── docker-compose.yaml
├── nginx.conf
└── vw-data/
```

El directorio `vw-data/` será utilizado para almacenar los datos persistentes de Vaultwarden y se creará cuando se inicie el contenedor.

Los certificados SSL se almacenarán fuera del proyecto:

```text
/etc/ssl/vaultwarden/
├── origin.key
└── origin.pem
```

---

## 5. Generación del hash de la contraseña de administración

Vaultwarden permite proteger el acceso al panel administrativo mediante la variable `ADMIN_TOKEN`.

Por seguridad, se recomienda utilizar un hash Argon2id en lugar de almacenar la contraseña directamente.

### 5.1. Instalar Argon2

Ejecutar:

```bash
sudo apt update
sudo apt install argon2 -y
```

### 5.2. Generar el hash

Ejecutar:

```bash
echo -n "<CONTRASEÑA_ADMIN>" | argon2 "$(openssl rand -base64 32)" -e -id -k 65540 -t 3 -p 4
```

Reemplazar `<CONTRASEÑA_ADMIN>` por la contraseña que se desea utilizar para acceder al panel administrativo.

El comando genera un hash Argon2id.

Ejemplo de estructura del resultado:

```text
$argon2id$v=19$m=65540,t=3,p=4$SALT$HASH
```

> **Importante:** El resultado generado debe conservarse para configurarlo posteriormente en el archivo `docker-compose.yaml`.
>
> Cuando se utiliza directamente en Docker Compose, cada símbolo `$` del hash debe duplicarse como `$$` para evitar que Docker Compose lo interprete como una variable.

---

## 6. Configuración de Docker Compose

Dentro del directorio `vaultwarden/`, crear el archivo:

```bash
nano docker-compose.yaml
```

Agregar la siguiente configuración:

```yaml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: unless-stopped

    environment:
      ADMIN_TOKEN: <HASH generado por argon2id>
      DOMAIN: "https://indesap.local"
      SIGNUPS_ALLOWED: "true"
      IP_HEADER: "X-Real-IP"

    volumes:
      - ./vw-data:/data

    networks:
      - vaultwarden-net

  nginx:
    image: nginx:1.30.7
    container_name: nginx
    restart: unless-stopped

    ports:
      - "80:80"
      - "443:443"

    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - /etc/ssl/vaultwarden:/etc/ssl/vaultwarden:ro

    depends_on:
      - vaultwarden

    networks:
      - vaultwarden-net

networks:
  vaultwarden-net:
    driver: bridge
```

### 6.1. Parámetros principales

| Parámetro | Descripción |
|-----------|-------------|
| `ADMIN_TOKEN` | Hash de la contraseña del panel administrativo |
| `DOMAIN` | URL utilizada para acceder a Vaultwarden |
| `SIGNUPS_ALLOWED` | Permite o restringe el registro de nuevos usuarios |
| `IP_HEADER` | Encabezado utilizado para identificar la IP del cliente |
| `./vw-data:/data` | Directorio de almacenamiento persistente - Volumen |
| `restart: unless-stopped` | Reinicia automáticamente el contenedor, salvo que se detenga manualmente |
| `vaultwarden-net` | Red interna utilizada por los contenedores |

### 6.2. Consideraciones de seguridad

**Token administrativo**

Reemplazar el valor de ejemplo de `ADMIN_TOKEN` por el hash generado en el paso anterior.

No almacenar contraseñas administrativas en texto plano.

**Registro de usuarios**

La configuración:

```yaml
SIGNUPS_ALLOWED: "true"
```

Permite registrar nuevos usuarios.

Una vez creadas las cuentas necesarias, se recomienda modificarla a:

```yaml
SIGNUPS_ALLOWED: "false"
```

**Persistencia de información**

El directorio:

```text
./vw-data
```

Contiene información persistente de Vaultwarden.

Se recomienda implementar copias de seguridad periódicas y restringir su acceso.

---

## 7. Configuración de Nginx como proxy inverso

Nginx permitirá publicar Vaultwarden mediante HTTPS y redirigir automáticamente las conexiones HTTP.

### 7.1. Crear el archivo de configuración

Desde el directorio del proyecto:

```bash
nano nginx.conf
```

### 7.2. Configuración de Nginx

Agregar el siguiente contenido:

```nginx
server {
    listen 80;
    server_name indesap.local;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;

    server_name indesap.local;

    ssl_certificate /etc/ssl/vaultwarden/origin.pem;
    ssl_certificate_key /etc/ssl/vaultwarden/origin.key;

    ssl_protocols TLSv1.2 TLSv1.3;

    client_max_body_size 128M;

    location / {
        proxy_pass http://vaultwarden:80;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

### 7.3. Descripción de la configuración

| Directiva | Función |
|-----------|---------|
| `listen 80` | Escucha conexiones HTTP |
| `return 301` | Redirige las solicitudes HTTP hacia HTTPS |
| `listen 443 ssl` | Habilita conexiones HTTPS |
| `http2 on` | Habilita HTTP/2 |
| `ssl_certificate` | Define la ubicación del certificado SSL |
| `ssl_certificate_key` | Define la ubicación de la clave privada |
| `ssl_protocols` | Permite TLS 1.2 y TLS 1.3 |
| `client_max_body_size` | Establece el tamaño máximo del cuerpo de una solicitud |
| `proxy_pass` | Redirige las solicitudes hacia Vaultwarden |
| `proxy_set_header` | Transmite información de la solicitud original |

---

## 8. Despliegue de los contenedores

Una vez creados los archivos de configuración, iniciar los servicios mediante Docker Compose.


### 8.1. Iniciar los contenedores

Ejecutar:

```bash
docker compose up -d
```

### 8.2. Verificar el estado

Ejecutar:

```bash
docker compose ps
```

Se espera encontrar los siguientes contenedores en ejecución:

```text
vaultwarden
nginx
```

### 8.3. Consultar los registros

Para revisar los registros de los servicios:

```bash
docker compose logs -f
```

Para consultar únicamente los registros de Vaultwarden:

```bash
docker compose logs -f vaultwarden
```

Para consultar los registros de Nginx:

```bash
docker compose logs -f nginx
```

---

## 9. Validación del servicio

Desde el equipo Windows donde se configuró el archivo `hosts`, abrir un navegador e ingresar a:

**https://indesap.local**

Se deberá visualizar la interfaz de Vaultwarden.

### 9.1. Acceso al panel administrativo

Para ingresar al panel administrativo, utilizar:

**https://indesap.local/admin**

Introducir la contraseña utilizada durante la generación del hash Argon2id.

### 9.2. Validaciones recomendadas

- [ ] El dominio `indesap.local` resuelve correctamente.
- [ ] Los contenedores Vaultwarden y Nginx se encuentran activos.
- [ ] El puerto 443 está disponible.
- [ ] La conexión HTTPS funciona.
- [ ] El certificado SSL corresponde al dominio configurado.
- [ ] La interfaz de Vaultwarden es accesible.
- [ ] El panel administrativo solicita autenticación.
- [ ] Los datos se almacenan en el directorio persistente.

---

## 10. Comandos de administración

### Iniciar los servicios

```bash
docker compose up -d
```

### Detener los servicios

```bash
docker compose down
```

### Reiniciar los servicios

```bash
docker compose restart
```

### Consultar el estado

```bash
docker compose ps
```

### Consultar los registros

```bash
docker compose logs -f
```

### Validar la configuración de Nginx

```bash
docker exec nginx nginx -t
```

### Aplicar cambios en la configuración

```bash
docker compose up -d
```

> **Nota:** Si únicamente se modifica `nginx.conf`, puede ser necesario recargar Nginx mediante `docker exec nginx nginx -s reload` para aplicar la nueva configuración.

---

## 11. Recomendaciones de seguridad

Para un entorno empresarial se recomienda:

1. **Certificados SSL:** Utilizar certificados emitidos por una autoridad certificadora confiable cuando sea posible.
2. **Protección administrativa:** Mantener una contraseña robusta para el panel administrativo.
3. **Registro de usuarios:** Deshabilitar el registro público una vez creadas las cuentas necesarias.
4. **Acceso de red:** Restringir el acceso a Vaultwarden mediante reglas de firewall.
5. **Persistencia:** Proteger el directorio `vw-data/` mediante permisos adecuados.
6. **Copias de seguridad:** Implementar respaldos periódicos de los datos de Vaultwarden.
7. **Actualizaciones:** Mantener actualizadas las imágenes de Vaultwarden y Nginx.
8. **Gestión de secretos:** Evitar almacenar credenciales, tokens reales o claves privadas en repositorios Git.
9. **Control de acceso:** Limitar el acceso al panel administrativo a usuarios y redes autorizadas.
10. **Validación:** Comprobar periódicamente el estado de los contenedores y la vigencia del certificado.

---

## 12. Resultado esperado

Al finalizar el procedimiento se contará con:

- Vaultwarden desplegado mediante Docker.
- Nginx configurado como proxy inverso.
- Acceso HTTPS mediante certificado autofirmado.
- Resolución local del dominio `indesap.local`.
- Panel administrativo protegido mediante Argon2id.
- Persistencia de datos mediante volúmenes Docker.
- Servicios administrados mediante Docker Compose.

**URL de acceso:** https://indesap.local

**Panel administrativo:** https://indesap.local/admin
