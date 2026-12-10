# Despliegue de la aplicación del caso (lista 02)
**bd-02:** `sudo apt install -y mariadb-server` → `sudo mysql < schema.sql` (cambia la clave antes). Configura `bind-address` a la IP privada de bd-02 y `sudo systemctl restart mariadb`.
**web-02:** `sudo apt install -y apache2 php libapache2-mod-php php-mysql` y copia `index.php` a `/var/www/html/`.
Credenciales (NO van al repositorio):
```
sudo mkdir /etc/app02 && sudo tee /etc/app02/app.env <<'EOF'
DB_HOST=10.2.2.X
DB_NAME=ti3062_02
DB_USER=app_02
DB_PASS=LA_CLAVE
EOF
sudo chown root:www-data /etc/app02/app.env && sudo chmod 640 /etc/app02/app.env
```
Si instalas paquetes en bd-02, usa salida temporal (NAT/ruta) y quítala al terminar.
