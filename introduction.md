# Introduction

This page will give you an introduction of the workings of all services which are part
of the "OpenStack Credits Service" setup. It will show you how the setups of the
master thesis *Accounting and Reporting of OpenStack Cloud Instances via Prometheus* are
actually working with the help of the *development* profile of this repository. Please
read the relevant sections of the thesis first and than come back here to reproduce the
steps/follow on your local machine.

## Further preparation

Make sure that the *Perun* groups used for this setup, *os_credits_1* and
*os_credits_2*, have a positive value for ``credits_granted`` and delete the attribute
``Credits Current`` (``Credits Used`` once it has been renamed).

To ease further commands export all environment variables used by the *development*
profile into your current shell and use the following helper functions:

```bash
export $(bin/project_usage-compose.py --print-env dev | xargs)
container_ip(){
  docker inspect "$1"| jq --raw-output '.[].NetworkSettings.Networks | to_entries | .[0].value.IPAddress'
}
```

Note: This requires [jq](https://stedolan.github.io/jq/)

## Step by Step

This steps assert two running dummy *Site* stacks, ``site-a`` and ``site-b``

### Site Stack

- See the exported metrics directly

```bash
curl http://$(container_ip site-a_exporter):8080/metrics
# Reduced to usage metrics
curl http://$(container_ip site-a_exporter):8080/metrics | grep project_
```

- Take a look at the value inside inside the [*Site* prometheus
  instance](http://localhost:9091/graph?g0.range_input=1h&g0.expr=project_mb_usage&g0.tab=0)
- Or the local grafana instance

  ```bash
  # echo the credentials in use
  echo $GF_SECURITY_ADMIN_USER $GF_SECURITY_ADMIN_PASSWORD
  ```

  Open http://localhost:3001, enter the credentials, under 'Home' select 'Project Usages'
