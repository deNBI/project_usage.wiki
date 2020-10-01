# Setup instructions

## Production Compose

### Credentials
There are multiple points in the production where authentication is needed, i.e. login
credentials for Grafana and most importantly between the Portal-Prometheus and the site
HAProxy instance. Unfortunately Prometheus does not support expansion of environment
values inside its configuration (see
[prometheus/prometheus#2357](https://github.com/prometheus/prometheus/issues/2357)).
Therefore, a few steps are necessary to get started.

### Site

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

1. Take a look at `.site.default.env` and copy it to `.site.env` in case you want to
   make changes.  
   Especially `USAGE_EXPORTER_SIMPLE_VM_PROJECT_ID` and `USAGE_EXPORTER_PROJECT_DOMAINS` respectively 
   `USAGE_EXPORTER_PROJECT_ID` should be set if you want to export SimpleVM usage data or if you want to export only from
   specific domains.
2. Same goes for `.shared.default.env`, copy it to `.shared.env`, request the values for
   `$PORTAL_AUTH_TOKEN` from the administrator of the portal prometheus instance. Change
   the *Grafana* credentials as well.  
   Also, you may need to change the `EXPORTER_PORT`, which binds the exporter ports to `EXPORTER_PORT:8080`. 
   `EXPORTER_PORT` can also be an IP:Port value.

#### Run
To run the stack use the following command:
```
bin/project_usage-compose.py prod site up --detach
```

The script collects the required `*.env` files and `exec`s `docker-compose` with the
correct environment. See `bin/project_usage-compose.py --help` for more information,
especially `--dry-run` and `--print-env` could be of interest to you.

You can test a successful connection to your openstack instance by taking a look at the
logs of the container (`docker logs project_usage_exporter`) or by inspecting the
exported usage values.

```bash
curl $(docker inspect project_usage_exporter | jq --raw-output \
  '.[].NetworkSettings.Networks.project_usage_usage_exporter.IPAddress'):8080
```

### Portal

- TODO

## Development Compose

1. Insert the development credentials into your copy of ``.portal.default.env``
2. Run ``bin/project_usage-compose.py dev up --detach``

**Attention**: No volumes are mounted when using the *development* profile and therefore
all data are discard on every restart.

Take a look at [Introduction](Introduction) for more information.
