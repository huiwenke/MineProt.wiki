# Docker
Before deployment, please make sure `docker-compose` is installed. Run the following commands, and visit your MineProt site at http://localhost:<port\>.
```bash
git clone https://github.com/huiwenke/MineProt.git
cd MineProt
toolkit/setup.sh -p <port> -d </path/for/repo>
```
***
Podman deployment is also supported. Please refer to the following steps:

0. Disable SELinux;
1. Install `podman-plugins` and `podman-compose`;
2. Set `network_backend = "cni"` in `/usr/share/containers/containers.conf`;
3. Run `toolkit/setup.sh -c podman` for deployment.

# Non-docker
## Dependencies
This project and its components depend on the following packages and libraries:
```
PHP 5.5.9+ with cURL
Elasticsearch 7.12.1
WebServer basic platform (NGINX, Apache, etc.)
MAXIT 11.100
US-align (Version 20220924)
```

> So far, we have not successfully installed [MAXIT](https://sw-tools.rcsb.org/apps/MAXIT/index.html) on the Windows platform, which is required by [MineProt PDB2CIF API](https://github.com/huiwenke/MineProt/wiki/API-manual#pdb-cif-converter). It means deploying MineProt on non-docker-Windows will disable its PDB-CIF format converting service.

> If you need to store proteins in FCZ format, please download [foldcomp](https://github.com/steineggerlab/foldcomp).

## Steps
0. Get all the dependencies ready;
1. Download the latest [MineProt release](https://github.com/huiwenke/MineProt/releases), and copy all files in the [**web**](https://github.com/huiwenke/MineProt/tree/master/web) folder to your web root directory;
2. Set these environment variables for your PHP:

| Name             | Description                                    | Example               |
| ---------------- | ---------------------------------------------- | --------------------- |
| MP_REPO_PATH     | The directory for storing protein repositories | /var/www/data/        |
| MP_LOCALHOST     | URL of MineProt site                           | http://127.0.0.1 |
| MP_ELASTICSEARCH | URL of Elasticsearch                           | http://127.0.0.1:9200 |
| RCSBROOT         | Parent directory of MAXIT installation         | /opt/maxit            |
| PATH             | PATH including installation directories of MAXIT and US-align    | /opt/maxit/bin:/opt/usalign/bin:$PATH  |

3. Rewrite `/api/es/*` to `/api/es/` and alias `/repo/` to the `MP_REPO_PATH` in your web server config;
4. Visit your MineProt site at the `MP_LOCALHOST`.

# Production
If you want to deploy MineProt in production for data sharing with the public, please note:

- Remove or set access restrictions to these files:
  
    ```
    web/api/cache/*
    web/api/es/add.php
    web/api/es/del.php
    web/api/import2repo/*
    ```
- Elasticsearch is a memory guzzler, please allocate at least 4G RAM for your production environment, or set memory limit in [app/elasticsearch/Dockerfile](https://github.com/huiwenke/MineProt/blob/master/app/elasticsearch/Dockerfile), for example:
  ```Dockerfile
  ENV ES_JAVA_OPTS="-Xms512m -Xmx512m"
  ```
- It is recommended to set a scheduled task to update the Browse cache and clear the Salign cache. For Docker or non-docker-Linux deployment, you can use [MineProt Cache Processing API](https://github.com/huiwenke/MineProt/wiki/API-manual#update).
- If you don't have enough storage resources, you can just store `.pdb.gz` or `.fcz` in your MineProt repositories, while you need to appropriately increase `pm.max_children` in [php-fpm.conf](https://github.com/huiwenke/MineProt/blob/master/config/php/php-fpm.conf).
- If you deposit a very large number (e.g. more than 30,000) of proteins in one repository, it's recommended to set `sys_temp_dir = /dev/shm` in [php.ini](https://github.com/huiwenke/MineProt/blob/master/config/php/php.ini) to speed up browse page caching.