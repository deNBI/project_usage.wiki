# Setup instructions

## Production Compose

### Credentials

There are multiple points in the production where authentication is needed, i.e. login
credentials for grafana and most importantly between the Portal-Prometheus and the local
HAProxy instance. Unfortunately Prometheus does not support expansion of environment
values inside its configuration (see
[prometheus/prometheus#2357](https://github.com/prometheus/prometheus/issues/2357)).
Therefore a small
helper script `insert_production_placeholder.py` has been developed to assist you in
this area.

**! If you only want to setup a site continue at the next section !**

Configuration files with placeholders for credentials can be recognized by their `*.in`
extension and since the python `string.Template` was used the placeholder syntax is
similar to bash variable syntax. All placeholders are stored collected inside the helper
script along with a description, run `./insert_production_placeholders.py -h` to get an
overview. Running `./insert_production_placeholders.py` will try to read your chosen
values from the environment or you pass them as command line arguments. The following
steps describe the recommended workflow:

1. Generate a template to store all your credentials:

```bash
./insert_production_placeholders.py -g > .env
```

2. Insert your chosen values, i.e. use `pwgen` to generate secure passwords.
3. Let the script build the config files by executing
```bash
# The enclosing brackets create a subshell and therefore prevent the environment
# variables from being added to your environment.
(source .env && ./insert_production_placeholders.py)
```

### Site

You need to provide an `openrc` file (tested with `v3`) and save it as `usage-openrc`.
Download it from inside *horizon* and modify it to only contain `key=value` pairs.
Quotes around `values` are not allowed. Example:

```bash
OS_AUTH_URL=your_url
OS_PROJECT_ID=your_id
OS_PROJECT_NAME=admin
OS_USER_DOMAIN_NAME=Default
OS_PROJECT_DOMAIN_ID=default
OS_PASSWORD=your_passwd
OS_REGION_NAME=your_region
OS_INTERFACE=public
OS_IDENTITY_API_VERSION=3
```
(Possibly less values are needed, i would be glad about a pull request :wink:)


If you only want to setup the site-part of the production setup, your last preparation
step is to copy `prod/haproxy/etc/haproxy.cfg.in` to `prod/haproxy/etc/haproxy.cfg`
and replace `$PROMETHEUS_AUTH_TOKEN` with a token of your choice, e.g. the output of
`pwgen -y -n 30 1`. If you want your site to be monitored by an existing Portal-Setup
ask the administrator of it for the used token.
Additionally you are advised to change the credentials of the grafana container for your
site, by editing `prod/site_grafana.env`.

You can start all `Local-*` services with the following command:
```
docker-compose --file docker-compose.site.yml up --detach --build
```

Afterwards `docker ps` should include the following lines (names will be different, depending on the name of `$PWD`):
```
CONTAINER ID  IMAGE                                   COMMAND                  CREATED         STATUS         PORTS     NAMES
84438ff5ebda  haproxy:1.8-alpine                      "/docker-entrypoint.…"   15 minutes ago  Up 15 minutes  80/tcp    project_usage_prometheus_proxy_1
e0da4eb94024  prom/prometheus                         "/bin/prometheus --c…"   15 minutes ago  Up 15 minutes  9090/tcp  project_usage_prometheus_1
beaffc7f68e6  tluettje/os_project_usage_exporter:v2   "python project_usag…"   16 hours ago    Up 10 minutes  8080/tcp  project_usage_exporter_1
```

You can test a successful connection to your openstack instance by taking a look at the
logs of the container (`docker logs project_usage_exporter_1`) or by inspecting the
exported usage values.

```bash
curl $(docker inspect project_usage_exporter_1 | jq --raw-output \
  '.[].NetworkSettings.Networks.project_usage_usage_exporter.IPAddress'):8080
```

### Portal

```bash
docker-compose -f docker-compose.portal.yml \
               -f prod/docker-compose.portal.override.yml up -d --build
```

This will start the following containers:

```
CONTAINER ID  IMAGE                  COMMAND                 CREATED        STATUS        PORTS     NAMES
c249ffe81080  influxdb:1.7-alpine    "/entrypoint.sh infl…"  7 seconds ago  Up 4 seconds  8086/tcp  project_usage_influx_db_1
7a2f3f870744  grafana/grafana:5.4.0  "/run.sh"               22 hours ago   Up 3 seconds  3000/tcp  project_usage_grafana_1
004f5f72fa70  prom/prometheus        "/bin/prometheus --c…"  22 hours ago   Up 5 seconds  9090/tcp  project_usage_global_prometheus_1
```

A named volume `portal_influxdb` is created to save the data of the *InfluxDB* instance,
most likely its name will be `project_usage_portal_influxdb`, again depending on the
value of `$PWD`.

If you want to test your setup but do not have access to an OpenStack instance (yet) try
the dummy mode of the prometheus
[exporter](https://github.com/gilbus/OS_project_usage_exporter). See instructions below
how to start a developer compose setup. All you have to do afterwards is to make your
HAProxy instance available to your Global-Prometheus instance.

## Development Compose

```
docker-compose -f docker-compose.portal.yml \
               -f dev/docker-compose.override.yml up -d --build
```

This setup includes all services shown in the diagram and additionally:
- 2 *Local-* Stacks according to the diagram above, the two
  [exporter](https://github.com/gilbus/OS_project_usage_exporter) are running in dummy
  mode

Most of the services bind to local ports, use `docker ps` to determine the mappings.
