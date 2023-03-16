# Provisioning a Server (LNPP Stack)
The following write up is to help explain what all needs to be done to provision a server for the website to work. These operations are done directly on the server OS as this was the route we've opted to go for performance and the likelihood of only having to do this once. Docker is an alternative solution and would be simpler to maintain however would result in more memory consumption on the server and possibly more monetary and performance costs.

The operations provided are not all encompassing, merely what I've written down as the large strokes. There are likely many details such as permissions or smaller dependencies that are not part of my notes that were used in order to provision the server. Knowledge of linux and dev ops is expected. Searching for tutorials on how to set up any of the mentioned services should have significant overlap with the operations below.

At any time, [reference Laravel docs](https://laravel.com/docs/deployment) for help.

Finally, the instructions below are using `vi` for the terminal editor as it is my preference and installed by default for most linux distributions. If you're unfamiliar with this, simply substitute for your terminal editor of choice in the commands where `vi` is used. If you accidentally get stuck in `vi` exit by hitting escape and type `:q!` and hit enter. Be happy knowing you're a meme.

## Overview
 - [Server Provider](#server-provider)
 - [Package and OS Updates](#package-and-os-updates)
 - [Firewall](#firewall)
 - [Services](#services)
   - [PHP](#php)
   - [Postgresql](#postgresql)
   - [NGINX](#nginx)
   - [Meilisearch](#meilisearch)
- [Laravel](#laravel)

## Server Provider
Any server provide should be fine as long as they can spin up a linux distribution. We are using Ubuntu as our linux distro. Commands will obviously change should we deploy on a different distro. Do not select any stacks or premade configurations as many of those do not align with our planned provision and they accomplish what the operations in this document specify. Building from them is likely to lead to more conflicts.

## Firewall
We are using `ufw` for the firewall. This will block ports of incoming requests to the server. We want to white list which ports we allow connections on.
We will be turning this on immediately after spinning up the server in order to block any requests into the server that we don't expect.

`ufw` should be installed by default.

```
sudo ufw app list
sudo ufw enable
sudo ufw allow OpenSSH
sudo ufw status
```
For now lets just allow OpenSSH.

## Package and OS Updates
It's important that we update our system, this includes the packages and the distro version. Caution, that upgrading the distro version can lead to many packages breaking. On the other hand, many packages may simply not work unless you are using the most recent distro version.

Choose default options for most.
```
sudo apt update
sudo do-release-upgrade
sudo apt update
sudo apt upgrade
```

## Services
### PHP
For the most recent versions of php we'll need to add a new PPA as the distro's version is behind.

```
sudo add-apt-repository ppa:ondrej/php
sudo apt update
```

Now we need to install php and the required extensions. At time of writing we are using php8.1

```
sudo apt install php8.1 php8.1-cli php8.1-common php8.1-pgsql php8.1-zip php8.1-curl php8.1-gd php8.1-mbstring php8.1-xml php8.1-bcmath php8.1-fpm php8.1-phpdbg php8.1-cgi libphp8.1-embed libapache2-mod-php8.1
```

We'll be using PHP-FPM since it is more performant. However we'll need to make one configuration change. There is default option that can be dangerous if you're not aware of it. So we'll be fixing it. [See details here](https://serverfault.com/questions/627903/is-the-php-option-cgi-fix-pathinfo-really-dangerous-with-nginx-php-fpm)

```
sudo vi /etc/php/8.1/fpm/php.ini
```

Search for `cgi.fix_pathinfo`, uncomment line and change value to `0`.

Then we'll reload the service to apply the changes.

```
sudo systemctl restart php8.1-fpm
```

### Postgresql
We are using a self hosted sql database. I chose postgresql because it's open source and mysql was broken at time of writing. Laravel supports most options and doesn't change how we use our application at all.

```
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql.service
sudo systemctl enable postgresql.service
```

Next we'll need to create the role and database for postgresql. Note that these are **not** the same as the linux users and groups. postgresql assumes however the role you're using is equal to your linux username.

```
sudo -u postgres psql
psql=# \conninfo
psql=# CREATE DATABASE archive;
psql=# CREATE USER <host_username> WITH ENCRYPTED PASSWORD '<password>';
psql=# GRANT ALL PRIVILEGES ON DATABASE 'archive' to <host_username>;
psql=# \exit
psql -d archive
psql=# \conninfo
psql=# \exit
```

The username and password should be noted and put in the Laravel `.env` file.
### NGINX
We are using Nginx for our web server. It is easily configurable for multiple sites and in my opinion is cleaner and easier.

#### Remove Apache
When I did our provisioning, `apache` was already installed. I decided to remove it to save server space and confusion.
```
sudo systemctl stop apache2
sudo systemctl disable apache2
sudo purge apache2 apache2-utils apache2.2-bin apache2-common
sudo apt autoremove
whereis apache2
sudo rm -rf /etc/apache2/
```

#### NGINX Installation
We'll be making a root level `srv` folder and putting our websites there. NGINX comes with a default site, so we'll want to move it there for reference purposes.
```
sudo apt install nginx
sudo mkdir -p /srv/default
sudo mv /var/www/html/index.nginx-debian.html /srv/default/
sudo rm -rf /var/www
sudo systemctl restart nginx.service
```

Next let's allow connections to our webserver.

```
sudo ufw allow 'Nginx Full'
sudo ufw status
```

Check nginx default configuration if you want.
```
sudo vi /etc/nginx/sites-available/default
```

To check if the server is running, hit the IP. If it doesn't work, see if `/etc/nginx/sites-enabled/default` is/has a symlink to `/etc/nginx/sites-available/default`

Next we'll want to create our archive's configuration. Laravel contains a (nginx configuration)[https://laravel.com/docs/deployment#nginx] that should handle most things till we setup https.

```
sudo vi /etc/nginx-sites-avaiable/abidanarchive.com
```
### Meilisearch
For our full text search, we'll being using [Laravel Scout](https://laravel.com/docs/scout) which leverages [Meilisearch](https://www.meilisearch.com/).

This required a lot of configuration, I mostly followed meilisearch's documentation.

```
curl -L https://install.meilisearch.com | sh
sudo mv ./meilisearch /usr/local/bin
sudo chmod +x /usr/local/bin/meilisearch
sudo curl https://raw.githubusercontent.com/meilisearch/meilisearch/latest/config.toml > /etc/meilisearch.toml
sudo chmod 755 /etc/meilisearch.toml
sudo chown meilisearch:meilisearch /etc/meilisearch.toml
sudo vi /etc/meilisearch.toml
```

Look for the following configuration lines and change to following:
```
env = "production"
master_key = "YOUR_MASTER_KEY_VALUE"
db_path = "/var/lib/meilisearch/data"
dump_dir = "/var/lib/meilisearch/dumps"
snapshot_dir = "/var/lib/meilisearch/snapshots"
```
Make sure you set a master key to a secure password. We'll need this in our laravel `.env` later.

Now let's make those directories 
```
sudo mkdir -p /var/lib/meilisearch/{data,dumps,snapshots}
sudo chown -R meilisearch:meilisearch /var/lib/meilisearch
sudo chmod 750 /var/lib/meilisearch
```

Check and see if melisearch runs properly before continuing
```
sudo -u meilisearch /usr/local/bin/meilisearch --config-file-path /etc/meilisearch.toml
```

Finally we need to create a service file for meilisearch to run as a background process on the server.
```
sudo vi /etc/systemd/system/meilisearch.service
```

And paste the following
```
[Unit]
Description=Meilisearch
After=systemd-user-sessions.service

[Service]
Type=simple
WorkingDirectory=/var/lib/meilisearch
ExecStart=/usr/local/bin/meilisearch --config-file-path /etc/meilisearch.toml
User=meilisearch
Group=meilisearch
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Then enable and start it
```
sudo systemctl start meilisearch.service
sudo systemctl enable meilisearch.service
sudo systemctl status meilisearch.service
```

The documentation suggest a loop back with nginx however we won't be making calls to it outside of our backend so we don't need to do this.

### Laravel
Our Laravel application should be setup from out deployment script in `.github/workflows/deploy-application.yml` in the repo. The deployment script overwrites `.env` values from github secrets. In addition, the after hooks cache our configurations and any `.env` file values won't be read. Ideally the `.env` is very similar to `.env.example` so you can quickly tell what is required.

Just make sure that the `.env` is set properly in github secrets with:
- `DB_DRIVER=psql`
- `DB_USERNAME=<username>`
- `DB_PORT=<db_port>`
    - Post listed from `\conninfo` in `psql`
- `DB_PASSWORD=<db_password>`
    - We set this earlier
- `SCOUT_DRIVER=meilisearch`
- `MEILISEARCH_HOST=https://127.0.0.1:7700`
- `MEILISEARCH_KEY=<meilisearch_password>`
    - We set this earlier
- `APP_NAME='Abidan Archive'`
- `APP_ENV=production`
- `APP_DEBUG=false`
- `APP_KEY=<generated via php artisan key:generate>`
    - Should be unique to production, **never leak this**

If things aren't deploying or working properly, check database connections, logs, and this file for issues.
