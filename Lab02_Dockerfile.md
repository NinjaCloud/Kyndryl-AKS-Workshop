# Lab : Building a Dockerfile to Set Up an Ubuntu Container with WordPress Application

This lab provides a step-by-step guide to building a Dockerfile for an Ubuntu container, configuring it to host a WordPress application, and deploying it alongside a MySQL container.

---

## Prerequisites
1. Docker installed on your system.
2. Basic knowledge of Dockerfile syntax and commands.

---

## Task 1: Deploying MySQL and WordPress Containers

### Steps:

### Step 1: Create a Directory for the WordPress Project
1. Create a new directory to store your Dockerfile:
   ```bash
   mkdir wordpress
   cd wordpress
   ```

2. Create a Dockerfile using a text editor:
   ```bash
   vi Dockerfile
   ```

3. Paste the following content into the Dockerfile:
```dockerfile
   
FROM ubuntu:22.04

LABEL maintainer="ADMIN <admin@cloudthat.com>"

ENV DEBIAN_FRONTEND=noninteractive

# Install Apache, PHP and required extensions
RUN apt-get update && \
    apt-get install -y \
    apache2 \
    php \
    php-fpm \
    php-mysql \
    libapache2-mod-php \
    curl \
    tar && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Download latest WordPress
ADD https://wordpress.org/latest.tar.gz /tmp/latest.tar.gz

# Extract and copy WordPress files
RUN tar -xzf /tmp/latest.tar.gz -C /tmp && \
    cp -R /tmp/wordpress/* /var/www/html/ && \
    rm -rf /tmp/wordpress /tmp/latest.tar.gz

# Remove default Apache page
RUN rm -f /var/www/html/index.html && \
    chown -R www-data:www-data /var/www/html

# Enable Apache
RUN a2enmod php*

EXPOSE 80

CMD ["apachectl", "-D", "FOREGROUND"]

```

   Save and exit the editor.

> **Tip**: Alternatively, download the Dockerfile using the following command:
   ```bash
   wget https://hpe-content.s3.ap-south-1.amazonaws.com/Dockerfile
   ```

---

### Step 2: Build the WordPress Docker Image
1. Build the Docker image from the Dockerfile:
   ```bash
   docker build -t ct-wordpress:v1 .
   ```

2. Verify the created image:
   ```bash
   docker image ls
   ```

---

### Step 3: Create a Docker Network
1. Create a custom Docker bridge network:
   ```bash
   docker network create --driver bridge ct-bridge
   ```

---

### Step 4: Deploy the MySQL Container
1. Run a MySQL container connected to the `ct-bridge` network:
   ```bash
   docker run -d --network ct-bridge --name mysql \
       -e MYSQL_DATABASE=wordpress \
       -e MYSQL_USER=admin \
       -e MYSQL_PASSWORD=password \
       -e MYSQL_ROOT_PASSWORD=password \
       mysql:5.7
   ```

2. Verify the running container:
   ```bash
   docker ps
   ```

---

### Step 5: Deploy the WordPress Container
1. Run the WordPress container, exposing it on port 80:
   ```bash
   docker run -d --network ct-bridge -p 80:80 ct-wordpress:v1
   ```

2. Verify the running containers:
   ```bash
   docker ps
   ```

---

### Step 6: Test the Deployment
1. Open a web browser and navigate to the server's IP address or hostname on port 80:
   ```
   http://<server-ip>
   ```

2. You should see the WordPress setup page. Follow the on-screen instructions to complete the installation.

---

### Step 7: Push image to hub.docker.com 

Check local images
```
sudo docker images
```
Tag the image
```
sudo docker tag nginx:latest USERNAME/ubuntu-demo:v1
```

Login to Docker Hub
```
sudo docker login -u USERNAME
```

Push image
```
sudo docker push USERNAME/ubuntu-demo:v1
```

Pull image
```
sudo docker pull USERNAME/ubuntu-demo:v1
```

Run container from Docker Hub image
```
sudo docker run -d -p 8082:80 USERNAME/ubuntu-demo:v1
```
