# Despliegue de LAMP con Docker

**Autor:** Francisco Aldarias Raya ([f.aldariasraya@edu.gva.es](mailto:f.aldariasraya@edu.gva.es))  
**Curso:** 2025-26  
**Módulo:** PI2 ASIR  
**Licencia:** Reconocimiento-NoComercial-CompartirIgual (BY-NC-SA). No se permite el uso comercial de la obra original ni de sus posibles obras derivadas; estas deben distribuirse con la misma licencia.

## Índice

1. [Introducción](#introducción)
2. [Repositorio](#repositorio)
3. [Docker Compose](#docker-compose)
4. [Apache](#apache)
5. [Base de datos](#base-de-datos)
6. [Aplicación web](#aplicación-web)
7. [MySQL](#mysql)
8. [Bibliografía](#bibliografía)

## Introducción

Esta guía explica cómo instalar un entorno LAMP con Docker. LAMP reúne Linux, Apache, MySQL y PHP. Se necesita Docker y Docker Compose.

## Repositorio

Clona el repositorio de ejemplo y entra en su carpeta:

```bash
git clone https://github.com/jcavat/docker-lamp.git
cd docker-lamp
```

## Docker Compose

Desde la carpeta del repositorio, inicia los servicios:

```bash
docker-compose up -d
docker ps -a
```

La configuración de la aplicación y la base de datos se define en `docker-compose.yml`:

```yaml
version: "3.1"

services:
  www:
    build: .
    ports:
      - "8001:80"
    volumes:
      - ./www:/var/www/html/
    links:
      - db
    networks:
      - default

  db:
    image: mysql:8.0
    ports:
      - "3306:3306"
    command: --default-authentication-plugin=mysql_native_password
    environment:
      MYSQL_DATABASE: myDb
      MYSQL_USER: user
      MYSQL_PASSWORD: test
      MYSQL_ROOT_PASSWORD: test
    volumes:
      - ./dump:/docker-entrypoint-initdb.d
      - ./conf:/etc/mysql/conf.d
      - persistent:/var/lib/mysql
    networks:
      - default

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    links:
      - db:db
    ports:
      - "8000:80"
    environment:
      MYSQL_USER: user
      MYSQL_PASSWORD: test
      MYSQL_ROOT_PASSWORD: test

volumes:
  persistent:
```

Las contraseñas del ejemplo son valores de demostración: no las uses en un entorno real. Publicar el puerto `3306` también expone MySQL en el anfitrión; mantenlo limitado al laboratorio y no lo abras a redes no confiables.

## Apache

Abre la aplicación web en:

[http://localhost:8001/](http://localhost:8001/)

## Base de datos

El fichero `dump/mydb.sql` se ejecuta al iniciar MySQL y contiene la estructura y los datos de ejemplo:

```sql
CREATE TABLE `Person` (
  `id` int(11) NOT NULL,
  `name` varchar(20) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

INSERT INTO `Person` (`id`, `name`) VALUES
(1, 'William'),
(2, 'Marc'),
(3, 'John');
```

## Aplicación web

La aplicación se guarda en `www/index.php`. Este ejemplo consulta la tabla `Person` y muestra sus registros:

```php
<html>
<body>
    <?php echo "<h1>Hi! I'm happy</h1>"; ?>

    <?php
    // Connexion et sélection de la base
    $conn = mysqli_connect('db', 'user', 'test', 'myDb');

    $query = 'SELECT * FROM Person';
    $result = mysqli_query($conn, $query);

    echo '<table class="table table-striped">';
    echo '<thead><tr><th></th><th>id</th><th>name</th></tr></thead>';

    while ($value = $result->fetch_array(MYSQLI_ASSOC)) {
        echo '<tr>';
        echo '<td><a href="#"><span class="glyphicon glyphicon-search"></span></a></td>';

        foreach ($value as $element) {
            echo '<td>' . $element . '</td>';
        }

        echo '</tr>';
    }

    echo '</table>';

    /* Libération du jeu de résultats */
    $result->close();
    mysqli_close($conn);
    ?>
</body>
</html>
```

## MySQL

Abre phpMyAdmin en:

[http://localhost:8000/](http://localhost:8000/)

También puedes acceder a MySQL desde la terminal del contenedor:

```bash
docker-compose exec db mysql -u root -p
```

El comando solicitará la contraseña configurada en `MYSQL_ROOT_PASSWORD`.

## Bibliografía

- [Set up a LAMP server with Docker](https://linuxhint.com/lamp_server_docker/)
