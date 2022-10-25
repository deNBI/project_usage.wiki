# Production Compose

## Credentials
There are multiple points in the production where authentication is needed, i.e. login
credentials for Grafana and most importantly between the Portal-Prometheus and the site
HAProxy instance. Unfortunately Prometheus does not support expansion of environment
values inside its configuration (see
[prometheus/prometheus#2357](https://github.com/prometheus/prometheus/issues/2357)).
Therefore, a few steps are necessary to get started.

## Site
### Requirements
This guide assumes that `OS_AUTH_URL` is not exclusively accessible by a specified IP range. If that should be the case,
you may need to adjust the docker-compose.site.yml and prod/docker-compose.site.override.yml files yourself.  

Your machine needs docker, docker-compose and python >= 3.6 installed.  

### Set-up
First, you need to clone this repository:
<pre>git clone git@github.com:deNBI/project_usage.git</pre>

Next, you need to provide an `openrc` file (tested with `v3`) and save it as `usage-openrc` in your project_usage directory.
Download it from inside *horizon* and modify it to only contain `key=value` pairs.
Quotes around `values` are not allowed. Example:

```bash
OS_AUTH_URL=your_url
OS_PROJECT_ID=your_id
OS_PROJECT_NAME=admin
OS_USER_DOMAIN_NAME=Default
OS_USERNAME=your_username
OS_PROJECT_DOMAIN_ID=default
OS_PASSWORD=your_password
OS_REGION_NAME=your_region
OS_INTERFACE=public
OS_IDENTITY_API_VERSION=3
```
(Possibly fewer values are needed, I would be glad about a pull request :wink:)

#### Environment Variables
##### Site environment variables
Take a look at `.site.default.env` and copy it to `.site.env` in case you want to make changes.  

`USAGE_EXPORTER_PROJECT_DOMAINS` is commented in and the default value set in the exporter application is
`elixir`.
If the OpenStack projects are running in a different domain, uncomment the field and add the appropriate domain.  
In case the OpenStack user in your openrc file is not allowed to list all domains, you need to uncomment
`USAGE_EXPORTER_PROJECT_DOMAIN_ID` and add the appropriate ID of the domain. **Please note:** in that case only the usage data from
the projects of that specific domain will be exported and from no other domain.

If you want to export usage data of SimpleVM projects, please uncomment and fill in `USAGE_EXPORTER_SIMPLE_VM_PROJECT_ID`
with the ID of the SimpleVM pool project.
Further, add the domain where the SimpleVM pool project is running to `USAGE_EXPORTER_PROJECT_DOMAINS` 
and uncomment the `USAGE_EXPORTER_SIMPLE_VM_PROJECT_TAG=project_name` line.  
In case you are using the `USAGE_EXPORTER_PROJECT_DOMAIN_ID` field, the SimpleVM pool project needs to run
in the specified domain.
##### Shared environment variables
Take a look at `.shared.default.env` and copy it to `.shared.env`.  

Request the value for `$PORTAL_AUTH_TOKEN` from the administrator of the portal prometheus instance.  

You do not need to adjust the **grafana** credentials, as the grafana container is disabled for the site stack.  

Please change `PROXY_PORT` if you do not want to access the usage data with port 80. The `PROXY_PORT` variable
maps the haproxy container ports to `PROXY_PORT:80`, i.e. you will be able to get the usage data by contacting this 
port. Please make sure that your chosen port is accessible from the outside!  

### Run
To run the stack use the following command (you may have to use sudo, depending on your docker installation):
```shell script
bin/project_usage-compose.py prod site up -d
```

The script collects the required `*.env` files and `exec`s `docker-compose` with the
correct environment. See `bin/project_usage-compose.py --help` for more information,
especially `--dry-run` and `--print-env` could be of interest to you.

You can test a successful connection to your openstack instance by taking a look at the
logs of the container (`docker logs project_usage_exporter`) or by inspecting the
exported usage values.

```shell script
curl $(docker inspect project_usage_exporter | jq --raw-output \
  '.[].NetworkSettings.Networks.projectusage_usage_exporter.IPAddress'):8080
```

You can also test the exported values by curling the prometheus proxy. Replace `${PORTAL_AUTH_TOKEN}`, `${MACHINE_IP_OR_DNS}`
and `${PROXY_PORT}` accordingly or export the values beforehand.

```shell script
curl -H 'Authorization: Bearer ${PORTAL_AUTH_TOKEN}' "https://${MACHINE_IP_OR_DNS}:${PROXY_PORT}/federate?match%5B%5D=%7Bjob%3D%22project_usages%22%2C__name__%3D~%22project_.%2A_usage%22%7D"
```

## Portal
### Requirements
You need a machine with docker, docker-compose and python >= 3.6.
### Set-up
First, you need to clone this repository:
<pre>git clone git@github.com:deNBI/project_usage.git</pre>
#### Environment variables
##### Portal environment variables
Take a look at `.portal.default.env` and copy it to `.portal.env`.  

Change the influxdb admin and user credentials and fill in your perun login credentials. Adjust the `PROMETHEUS_FILE_PATH` 
to point to your prometheus.yml which you will have to create (see below).
##### Shared environment variables
Take a look at `.shared.default.env` and copy it to `.shared.env`. 

Change the `CREDITS_TAG` to match the OS_credits release.  

Set the `PORTAL_AUTH_TOKEN` here to a strong password, which is the authentication token the credits system will use to authenticate 
at the different sites.  

Change the **grafana** login credentials to a strong password.  
##### Prometheus config file
Take a look at `prod/portal_prometheus/prometheus.yml.in` and copy it to the path you set in `PROMETHEUS_FILE_PATH` in your
`.portal.env`.  
Take a look at the `- job_name: 'denbi_cloud_project_usage'` key and further at the `static_configs:` key inside this job_name
block. Here you may add different sites to scrape.
```yaml
static_configs:
  - targets: ['SITE_PUBLIC_URL:SITE_PUBLIC_PORT']
    labels:
      location: SITE_LOCATION_NAME
      location_id: SITE_RESOURCE_ID
```
Also you will have to enter your `PORTAL_AUTH_TOKEN` here as well.
##### Docker-compose settings
Take a look at `prod/docker-compose.portal.override.yml`.  
If you are using a reverse proxy, you may need to adjust the `web.external-url` value to your URL and subpath.  
If you are not using a reverse proxy, please comment in or delete the `command` key, the `web.external-url` key and 
the `config.file` key.
### Run
To run the stack use the following command (you may have to use sudo, depending on your docker installation):
```shell script
bin/project_usage-compose.py prod portal up -d
```

The script collects the required `*.env` files and `exec`s `docker-compose` with the
correct environment. See `bin/project_usage-compose.py --help` for more information,
especially `--dry-run` and `--print-env` could be of interest to you.  

Take a look at the portal_credits logs with
```shell script
docker logs portal_credits
```
to check if portal_credits is receiving and updating credits. Also please take a look at YOUR-URL/prom to see the prometheus jobs
and if you configured a grafana endpoint, also at YOUR-URL/GRAFANA-ENDPOINT.
# Development Compose

1. Insert the development credentials into your copy of ``.portal.default.env``
2. Run ``bin/project_usage-compose.py dev up -d``

**Attention**: No volumes are mounted when using the *development* profile and therefore
all data are discard on every restart.

Take a look at [[Introduction|Introduction]] for more information.
