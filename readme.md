# Práctica Servidor Web - Semana 6

## Despliegue de una Arquitectura Multi-contenedor para WordPress + MySQL + phpMyAdmin con Docker Compose

---

## 2. Tiempo de duración
30 min

## 3. Fundamentos:

Docker permite empaquetar aplicaciones y dependencias dentro de contenedores ligeros y portables.  
A diferencia de las máquinas virtuales tradicionales, los contenedores comparten el kernel del sistema operativo host, reduciendo significativamente el consumo de recursos.

En escenarios reales, las aplicaciones modernas suelen estructurarse en múltiples servicios independientes.  
Para simplificar la administración de estos servicios se utiliza Docker Compose, herramienta que permite definir toda la infraestructura mediante un único archivo YAML.

En esta práctica se utilizarán:

- Servicios
- Redes
- Volúmenes
<img src="7.png" alt="Comparación Teórica: Máquinas Virtuales vs Contenedores" width="800px">

## 4. Conocimientos previos.
   
- Comandos básicos de Linux:
  ```bash
  cd
  mkdir
  nano


- Conceptos básicos de Docker:
  - Contenedores
  - Imágenes
  - Docker Hub

- Puertos y redes
- Sintaxis YAML

## 5. Objetivos a alcanzar

- Implementar contenedores interconectados mediante Docker Compose.
- Configurar servicios WordPress, MySQL y phpMyAdmin.
- Manipular archivos YAML correctamente.
- Implementar almacenamiento persistente mediante volúmenes.
- Configurar redes bridge para comunicación segura entre servicios.

## 6. Equipo necesario:


- Computador con:
  - Windows

- Navegador web moderno:
  - Google Chrome


- Cuenta en Killercoda
- Docker Engine


---

## 7. Material de apoyo.
- Documentación oficial de Docker y guías de referencia de Docker Compose (docs.docker.com).
- Guía teórica y rúbrica de la asignatura correspondiente a la Semana 6.
- Hoja de referencia rápida de comandos Linux (Linux Cheat Sheet para terminal).
- Repositorio oficial de imágenes verificadas en Docker Hub (WordPress, MySQL y phpMyAdmin).

## 8. Procedimiento

## Paso 1: Ingresar a Killercoda

Inicie sesión en la plataforma Killercoda y seleccione un entorno Ubuntu o Docker básico.

---

## Paso 2: Crear el archivo docker-compose.yml

Ejecute:

```bash
nano docker-compose.yml
```

---

## Paso 3: Configurar Docker Compose

Pegue el siguiente contenido dentro del archivo:

```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: wordpress_db
    restart: always

    environment:
      MYSQL_ROOT_PASSWORD: root_password_seguro
      MYSQL_DATABASE: wordpress_db
      MYSQL_USER: wordpress_user
      MYSQL_PASSWORD: wordpress_password

    volumes:
      - db_data:/var/lib/mysql

    networks:
      - wp_network

  phpmyadmin:
    image: phpmyadmin:5.2
    container_name: wordpress_phpmyadmin
    restart: always

    depends_on:
      - mysql

    environment:
      PMA_HOST: mysql
      PMA_ARBITRARY: 1

    ports:
      - "8080:80"

    networks:
      - wp_network

  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    restart: always

    depends_on:
      - mysql

    environment:
      WORDPRESS_DB_HOST: mysql:3306
      WORDPRESS_DB_USER: wordpress_user
      WORDPRESS_DB_PASSWORD: wordpress_password
      WORDPRESS_DB_NAME: wordpress_db

    ports:
      - "8000:80"

    volumes:
      - wp_data:/var/www/html

    networks:
      - wp_network

networks:
  wp_network:
    driver: bridge

volumes:
  db_data:
    driver: local

  wp_data:
    driver: local
```

---

##  Guardar el archivo

En nano:

- `CTRL + O` → Guardar
- `ENTER` → Confirmar
- `CTRL + X` → Salir

---

# Paso 4: Levantar los contenedores

Ejecute:

```bash
docker-compose up -d
```

O en versiones modernas:

```bash
docker compose up -d
```

Este comando:

- Descarga las imágenes
- Crea la red bridge
- Genera los volúmenes
- Inicia los contenedores

---

#  Paso 5: Verificar el estado de los servicios

Ejecute:

```bash
docker-compose ps
```

Salida esperada:

```bash
NAME                     STATUS          PORTS
wordpress_app            Up              0.0.0.0:8000->80/tcp
wordpress_db             Up              3306/tcp
wordpress_phpmyadmin     Up              0.0.0.0:8080->80/tcp
```

---

#  Acceso a las Aplicaciones

## WordPress

Abrir el puerto:

```text
8000
```

Se mostrará el asistente de instalación de WordPress.

---

## phpMyAdmin

Abrir el puerto:

```text
8080
```

### Credenciales

| Parámetro | Valor |
|---|---|
| Usuario | wordpress_user |
| Contraseña | wordpress_password |

---

#  Arquitectura del Sistema

```text
                ┌────────────────────┐
                │     WordPress      │
                │      Puerto 8000   │
                └─────────┬──────────┘
                          │
                          │ Red Bridge
                          │
                ┌─────────▼──────────┐
                │       MySQL        │
                │   Base de Datos    │
                └─────────┬──────────┘
                          │
                          │
                ┌─────────▼──────────┐
                │    phpMyAdmin      │
                │     Puerto 8080    │
                └────────────────────┘
```

---

#  Resultados Esperados

Al finalizar correctamente la práctica:

- Los tres contenedores deben estar en estado `Up`.
- WordPress debe abrir correctamente en el puerto `8000`.
- phpMyAdmin debe conectarse exitosamente a MySQL.
- Los datos deben persistir mediante volúmenes Docker.

---

#  Comandos Útiles

## Ver contenedores activos

```bash
docker ps
```

## Ver logs

```bash
docker logs wordpress_app
```

## Detener servicios

```bash
docker-compose down
```

## Reiniciar servicios

```bash
docker-compose restart
```

---

#  Evidencias Recomendadas

Agregar capturas de pantalla de:

1. Archivo `docker-compose.yml`

<img src="1.png" alt="Archivo docker-compose.yml" width="800px">

2. Ejecución de:
   ```bash
   docker-compose up -d
   <img src="2.png" alt="Ejecución de docker-compose up" width="800px">
   <img src="3.png" alt="Codigo nano" width="800px">

   ```
3. Resultado de:
   ```bash
   docker-compose ps
![alt text](image.png)
   
   ```
4. WordPress funcionando  
<img src="5.png" alt="Archivo docker-compose.yml" width="800px">  
<img src="6.png" alt="Archivo docker-compose.yml" width="800px">


---

#  Bibliografía

- Docker Documentation. (2026). *Docker Compose Overview*. Docker Docs.  
  https://docs.docker.com/compose/

- Oracle. (2024). *MySQL 8.0 Reference Manual*. Oracle Corporation.

- WordPress Foundation. (2025). *How to install WordPress with Docker*.  
  https://wordpress.org/
