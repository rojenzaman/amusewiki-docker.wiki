# Amusewiki Docker Usage

 - The default username is: `amusewiki`
 - The default password is: `changeme`
 - The default domain is: [https://amusewiki.localdomain](https://amusewiki.localdomain)

To change them, read: [Environment Variables](#environment-variables)

## Persistent Volume

You should keep these directories/files as a volume/directory:

 - `/var/lib/amusewiki/repo`  **git**
 - `/var/lib/amusewiki/thumbnails`  **thumb**
 - `/var/lib/amusewiki/staging` **staging**
 - Depending on the database path:
   - `/var/lib/dbconfig-common/sqlite3/amusewiki` **db** (for debian package installation)
   - `/var/lib/amusewiki/sqlite.db` **db** and `/var/lib/amusewiki/dbic.yaml`  **db-conf** (for git installation)
 - `/etc/nginx/sites-enabled` **web**

The following docker-compose examples are connected as a persistent directory.


### docker-compose

Clone the repo:

```bash
git clone https://github.com/rojenzaman/amusewiki-docker
```

#### ![](https://img.shields.io/docker/image-size/rojen/amusewiki/package):package

To use container with official packages, go to `package` directory:

```bash
cd amusewiki-docker/package
```

#### ![](https://img.shields.io/docker/image-size/rojen/amusewiki/texlive-base):texlive-base

To use container with amusewiki git source and texlive-base, go to `texlive-base` directory:

```bash
cd amusewiki-docker/texlive-base
```

#### ![](https://img.shields.io/docker/image-size/rojen/amusewiki/texlive-full):texlive-full

To use container with amusewiki git source and texlive-full, go to `texlive-full` directory:

```bash
cd amusewiki-docker/texlive-full
```

Create sqlite database and repo files for the amusewiki docker-compose stack (if you have please [replace with them](#persistent-volume)):

```bash
make setup-example-stack
```

Then build/pull and run:

```bash
# to build and run
docker-compose up -d --build

# to pull and run
cp lib/testing.yml docker-compose.yml
docker-compose up -d
```

### podman-compose (rootless)
If you want to run under rootless podman, please execute the following instead of above:

```bash
make setup-example-rootless-podman-stack
```

```bash
# to build and run:
podman-compose up -d --build

# to pull and run:
cp lib/testing.yml docker-compose.yml
podman-compose up -d
```

## Environment Variables

| Name | Required | Description
|---|---|---
| `POST_DOMAIN` | No | Change domain
| `CONTAINER_IS_BEHIND_HTTPS_TRAEFIK` | No | Setting this to `true` will enable HTTPS Traefik support
| `AMW_WORKERS` | No | Specify number of process set by script/init-fcgi.pl
| `AMW_NPROC` | No | Specify number of perl-fcgi process
| `CHANGE_PASSWORD_BEFORE_RUN` | No | Setting this to `true` will enable password changing
| `AMW_USERNAME` | No | Set username
| `AMW_PASSWORD` | No | Set password
| `HOST_SSH_PUBLIC_KEY` | No | Authorize host ssh public key
| `GENERATE_NEW_SSH_KEY` | No | Setting thist to `true` will crate new ssh key
| `NGX_PREFIX` | No | `amusewikidebian` or `amusewiki`
| `AMUSEWIKI_SWITCH_BRANCH` | No | Switch to given branch before run (*texlive-base*, *texlive-full* only)


### Change Domain

The default domain is [amusewiki.localdomain](http://amusewiki.localdomain). To change it, edit this line in `lib/container.env`:

```bash
#POST_DOMAIN=localhost
```

### Change Password

To change default password, edit this line in `lib/container.env`:

```bash
#CHANGE_PASSWORD_BEFORE_RUN=true
#AMW_USERNAME=amusewiki
#AMW_PASSWORD=changeme
```

### Set workers

To set workers, edit this line in `lib/container.env`:

```bash
AMW_WORKERS=5
```

### AMW_NPROC

not added yet

### HTTPS Traefik

If your container is running under Traefik, please set the variable `CONTAINER_IS_BEHIND_HTTPS_TRAEFIK` to `true` in `lib/container.env`.

```bash
#CONTAINER_IS_BEHIND_HTTPS_TRAEFIK=true
```

### Set SSH Public Key

To set SSH public key, edit this line in `lib/container.env`:

```bash
#HOST_SSH_PUBLIC_KEY=
```

Expose port `22`:

```yaml
ports:
  - '6022:22'
```

Define the amusewiki container address to the ssh configuration `~/.ssh/config`:

```conf
host amusewiki.localdomain
hostname 127.0.0.1
StrictHostKeyChecking no
user amusewiki
port 6022
```

If you want to generate new SSH private key, set the `GENERATE_NEW_SSH_KEY` variable to `true` or mount your keys to `/var/lib/amusewiki/.ssh/id_rsa` and `/var/lib/amusewiki/.ssh/id_rsa.pub`.


### AMUSEWIKI_SWITCH_BRANCH

not added yet

### CREATE_MISSING_STAGING_FILES

not added yet

## Examples

### NGINX Reverse Proxy


```conf
# the port to proxy is set to 6080, change it according to yourself

server {
	listen X.X.X.X:80;
	#listen [XXXX:XXXX:XXXX:XXXX:XXXX:XXXX:XXXX:XXXX]:80;

	server_name prod.org;
        access_log /var/log/nginx/prod.org.log;
        error_log  /var/log/nginx/prod.org.err.log;

	server_tokens  off;
        port_in_redirect off;

	location / {
		proxy_pass http://127.0.0.1:6080;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header Upgrade           $http_upgrade;
                proxy_set_header Connection        "upgrade";
                proxy_set_header Host              $host;
                proxy_set_header X-Real-IP         $remote_addr;
                proxy_set_header X-Forwarded-Proto $scheme;
                proxy_set_header X-Forwarded-Host  $host;
                proxy_set_header X-Forwarded-Port  $server_port;
	}
}

server {
        listen X.X.X.X:443 ssl;
	#listen [XXXX:XXXX:XXXX:XXXX:XXXX:XXXX:XXXX:XXXX]:443 ssl;

        server_name prod.org;
	access_log /var/log/nginx/prod.org.log;
	error_log  /var/log/nginx/prod.org.err.log;

        ssl_certificate /etc/ssl/certs/prod.org.pem;
        ssl_certificate_key /etc/ssl/private/prod.org.key;

        server_tokens  off;
        port_in_redirect off;

        location / {
                proxy_pass https://127.0.0.1:6443;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header Upgrade           $http_upgrade;
                proxy_set_header Connection        "upgrade";
                proxy_set_header Host              $host;
                proxy_set_header X-Real-IP         $remote_addr;
                proxy_set_header X-Forwarded-Proto $scheme;
                proxy_set_header X-Forwarded-Host  $host;
                proxy_set_header X-Forwarded-Port  $server_port;
        }
}
```

An example docker-compose.yml for reverse proxy:
```yaml
version: '3.4'
services:
  app:
    image: rojen/amusewiki:package
    ports:
      -	'6080:80'
      -	'6443:443'
      #- '6022:22'
    volumes:
      - repo:/var/lib/amusewiki/repo
      - thumb:/var/lib/amusewiki/thumbnails
      - staging:/var/lib/amusewiki/staging
      - db:/var/lib/dbconfig-common/sqlite3/amusewiki
      - web:/etc/nginx
    env_file: lib/container.env
volumes:
  repo:
  thumb:
  db:
  web:
```


### HTTPS Traefik

 [coop-cloud/amusewiki](https://git.coopcloud.tech/coop-cloud/amusewiki): Run amusewiki on [Co-op Cloud](https://docs.coopcloud.tech) with HTTPS Traefik.

### Play with Docker

Quickly deploy a demo on [Play with Docker](https://labs.play-with-docker.com/?stack=https://gist.github.com/rojenzaman/c6bd978a3dca9a90661baba96186c46d/raw/05683239655b2f46d462c117f9ed8c00cc34246c/stack.yml&stack_name=amusewiki)

[![Try in PWD](https://raw.githubusercontent.com/play-with-docker/stacks/master/assets/images/button.png)](https://labs.play-with-docker.com/?stack=https://gist.github.com/rojenzaman/c6bd978a3dca9a90661baba96186c46d/raw/05683239655b2f46d462c117f9ed8c00cc34246c/stack.yml&stack_name=amusewiki)

Click the button above then click **start**, wait for it to deploy. Then click **80**.

 - The default username is: `amusewiki`
 - The default password is: `changeme`


### Run a specific branch or older releases

not added yet

