# Challenge 2 - Deploy Laravel with Docker (Hard)

> Note: Execute in node02

#### 1. Make Directory challenge2
Make Directory challenge2, change to directory challenge2

![create directory](../../images/13/13.2/create_dir.png)

#### 2. Clone repository 
- Clone repository from https://github.com/academynusa/perpus-laravel.git
![clone laravel](../../images/13/13.2/git_clone_laravel.png)

- Check Laravel project repository\
![clone laravel](../../images/13/13.2/project_laravel_files.png)

#### 3. Create Image 
Create Image `img-perpus-username` (`img-perpus-aqmal101`) with Dockerfile
- Create `.dockerignore`

  ```powershell
  vim .dockerignore
  ```
    ![create .dockerignore](../../images/13/13.2/dockerignore.png)\
    \
    exeception reason for files/directory
   - `.git/`: Histori Git tidak dibutuhkan aplikasi
   - `.env`: Berisi konfigurasi dan kemungkinan secret
   - `vendor/`: Dependency akan diinstal melalui Composer
   - `node_modules/`: Tidak dibutuhkan jika tidak melakukan build frontend
   - `storage/logs/*`: Log lama tidak perlu dibawa
   - `.DS_Store`:	File metadata macOS

- Create `docker-entrypoint.sh`
    ```powershell
    #!/bin/bash

    set -e

    cd /var/www/html

    echo "Preparing Laravel application..."

    # Create .env
    if [ ! -f .env ]; then
        cp .env.example .env
    fi

    # Generate APP_KEY
    if ! grep -q '^APP_KEY=base64:' .env; then
        php artisan key:generate --force
    fi

    # Run database migration
    php artisan migrate --force

    # Run database seeder
    php artisan db:seed --force

    echo "Starting Apache..."

    exec "$@"
    ```
  ![docker entrypoint.sh](../../images/13/13.2/docker-entrypoint.sh.png)

- Create `Dockerfile`\
    ````powershell
    # 1. PHP 7.2 + Apache
    FROM php:7.2-apache

   
    # 2. Install system dependencies
    RUN sed -i \
        -e 's|deb.debian.org/debian|archive.debian.org/debian|g' \
        -e 's|security.debian.org/debian-security|archive.debian.org/debian-security|g' \
        /etc/apt/sources.list \
        && sed -i '/buster-updates/d' /etc/apt/sources.list \
        && apt-get -o Acquire::Check-Valid-Until=false update \
        && apt-get install -y --no-install-recommends \
            git \
            unzip \
            libonig-dev \
        && rm -rf /var/lib/apt/lists/*


    # 3. Install PHP extensions
    RUN docker-php-ext-install \
        pdo_mysql \
        mbstring

    # 4. Install Composer
    COPY --from=composer:2.2 /usr/bin/composer /usr/bin/composer

    # 5. Set working directory
    WORKDIR /var/www/html

    # 6. Copy Laravel project
    COPY . .

    # 7. Install Laravel dependencies
    RUN COMPOSER_ALLOW_SUPERUSER=1 composer update --no-interaction --prefer-dist

    # 8. Configure Apache document root
    ENV APACHE_DOCUMENT_ROOT=/var/www/html/public

    RUN sed -ri \
        -e 's!/var/www/html!${APACHE_DOCUMENT_ROOT}!g' \
        /etc/apache2/sites-available/000-default.conf \
        && a2enmod rewrite

    # 9. Set Laravel permissions
    RUN chmod -R 775 storage bootstrap/cache

    # 10. Configure entrypoint
    COPY docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh

    RUN chmod +x /usr/local/bin/docker-entrypoint.sh

    ENTRYPOINT ["docker-entrypoint.sh"]

    # 11. Expose HTTP port
    EXPOSE 80
    ````
    ![dockerfile](../../images/13/13.2/dockerfile.png)

- Create `docker-compose.yml` to manage container Laravel and MariaDB
    ![docker compose yml](../../images/13/13.2/docker_compose.png)

    

#### 4. Run the container
Run the container with image `img-perpus-username` (`img-perpus-aqmal101`), expose port 8000, and name it `perpus-username`

- Build Image with tag `img-perpus-aqmal101` and run image with name `perpus-aqmal101`\
    ```powershell
    services:
        database:
            image: mariadb:10.6
            container_name: perpus-db
            restart: unless-stopped
            environment:
            MARIADB_ROOT_PASSWORD: rootpass123
            MARIADB_DATABASE: perpusku_gc
            MARIADB_USER: homestead
            MARIADB_PASSWORD: secret
            volumes:
            - perpus-db-data:/var/lib/mysql
            healthcheck:
            test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
            interval: 5s
            timeout: 5s
            retries: 10

        app:
            build: .
            image: img-perpus-aqmal101
            container_name: perpus-aqmal101
            restart: unless-stopped
            ports:
            - "8000:80"
            environment:
            DB_CONNECTION: mysql
            DB_HOST: database
            DB_PORT: 3306
            DB_DATABASE: perpusku_gc
            DB_USERNAME: homestead
            DB_PASSWORD: secret
            depends_on:
            database:
                condition: service_healthy
    volumes:
        perpus-db-data:
    ```
  ![docker compose build up](../../images/13/13.2/docker_compose_build_up.png)

#### Clue
- Use PHP 7.2
- Run Command `composer update` (in directory perpus)
- Copy .env.example `cp .env.example .env`
- Run Command `php artisan key:generate` to generate APP_KEY in .env
- Make sure you have database `perpusku_gc`
- Setting database configuration in `.env`
- Run Command `php artisan migrate`
- Also Run Command `php artisan db:seed`
- Make sure **no manual** steps are executed. to overcome that you can create a bash script which will be run when the container runs.


> Note: Make sure you can access Dashboard.

### Test Browsing
![access as admin](../../images/13/13.2/access_as_admin.png)
![access as user](../../images/13/13.2/access_as_user.png)



> Login admin\
username : admin123\
password : admin123

> Login user\
username : user123\
password : user123


## Challenge Summary

This challenge tests student ability to deploy Laravel with Docker.  It involves building a custom Docker image with a Dockerfile and running the application container alongside a MariaDB database container.

Docker Compose is used to manage both containers, their networking, environment variables, and dependencies. The configuration is defined in docker-compose.yml 

This challenge also require student to follow the **use no manual** steps rule. To achive thus student must create `docker-entrypoint.sh` script to automate Laravel initialization process, includes:
- Creating and configuring the .env file.
- Generating the Laravel application key.
- Waiting for the MariaDB database to become available.
- Running database migrations.
- Executing database seeders.
- Setting the required Laravel directory permissions.
- Starting the Apache web server.