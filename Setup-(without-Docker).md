# Prometheus setup for the federated de.NBI cloud
This wiki entry contains the prometheus monitoring setup for the de.NBI cloud, especially for the
cloud site Tübingen. A general wiki and more in detail how to use Docker container can be found [here](https://github.com/deNBI/project_usage/wiki). If you want to use Docker container follow the instructions there. In the following is described how to set up prometheus bare metal.

## Used components

- Prometheus
- OpenStack projekt usage exporter
- HAProxy (or something similar)
- Grafana Dashboard (can be used but is not required)

## Installation
Everything described in the following is installed on `osm03`.

### Prometheus installation

1. Create new user `prometheus` and change to user `prometheus`
<pre>useradd -m -s /bin/bash prometheus
su - prometheus</pre>

2. Download and unpack  Prometheus sources
<pre>wget https://github.com/prometheus/prometheus/releases/download/v2.6.0/prometheus-2.6.0.linux-amd64.tar.gz
tar -xzvf prometheus-2.6.0.linux-amd64.tar.gz</pre>

3. Rename the directory
<pre>mv prometheus-2.6.0.linux-amd64/ prometheus/</pre>

4. Configure Prometheus to run as a systemd service (change back to root user)
Create new service file
<pre>vim /etc/systemd/system/prometheus.service</pre>

Enter the following lines:
<pre>[Unit]
Description=Prometheus Server
Documentation=https://prometheus.io/docs/introduction/overview/
After=network-online.target

[Service]
User=prometheus
Restart=on-failure

#Change this line if you download the 
#Prometheus on different path user
ExecStart=/home/prometheus/prometheus/prometheus \
  --config.file=/home/prometheus/prometheus/prometheus.yml \
  --storage.tsdb.path=/home/prometheus/prometheus/data

[Install]
WantedBy=multi-user.target</pre>

Save and exit the file.

Start Prometheus via systemd
<pre>systemctl daemon-reload
systemctl enable prometheus
systemctl start prometheus</pre>

Check if it is running correct (default port is `9090`)
<pre>systemctl status prometheus
netstat -plntu</pre>

5. Check if the dashboard is available 
Open a browser and access the URL `http://localhost:9090`. You should now have access to the Prometheus webinterface.
Choose a graph to test if everything works.


### Install the Prometheus OpenStack usage exporter
The OpenStack usage exporter has been implemented by Tillmann Luettje an can be found [here](https://github.com/gilbus/OS_project_usage_exporter). All the following steps are performed as `root`

1. Clone git repository
<pre>git clone https://github.com/gilbus/OS_project_usage_exporter</pre>

2. As the usage exporter requires `Python 3.7` this has be installed if not already there
Download and unpack Python 3.7
<pre>wget https://www.python.org/ftp/python/3.7.2Python-3.7.2.tgz
tar -xf Python-3.7.2.tgz</pre>

Install Python 3.7 without breaking system Python, make sure to have the packages `libffi-devel` and openssl-devel installed via yum. Otherwise the installation will fail. After the installation make sure that `python3.7` is in your path.
<pre>cd Python-3.7.2/
./configure --prefix=/usr/local --enable-shared LDFLAGS="-Wl,-rpath /usr/local/lib"
make && make altinstall</pre>

3. Create pipenv for the exporter and test the exporter
The exporter is written to be handled by a `pipenv` virtual environment.
Install pipenv for python 3.7
<pre>pip3.7 install pipenv</pre>

Change to the exporter git repo
<pre>cd OS_project_usage_exporter</pre>

Run the following commands to create the environment for this directory with all require dependencies
<pre>pipenv --python 3.7
pipenv install</pre>

You can test if everything worked fine by displaying the help output
<pre>pipenv run ./project_usage_exporter.py -h</pre>

In order to run the exporter in production it is required that the OpenStack credentials has been sourced as environment variables.
<pre>source /root/admin</pre>

You can test know if the exporter runs without any errors
<pre>pipenv run ./project_usage_exporter.py -s 2018-12-01 -p 8095</pre>

This will start the exporter using data since 12.01.2018 and it is running on port 8095. API calls will be made
every 300s. There might come some INFO messages about projects without any data.

4. Integrate the exporter into Prometheus
In order to make our Prometheus installation aware of the exporter we have edit the configuration.
Change to the user `prometheus` and open the config file
<pre>su - prometheus
vim /home/prometheus/prometheus/prometheus.yml</pre>

Add the following part after the line `- targets: ['localhost:9090']`

<pre>- job_name: project_usages
    metrics_path: /

    # do not collect any metrics of the python client
    params:
      'match[]':
        - '{__name__=~"project_.*_usage"}'

    static_configs:
      - targets: ['localhost:8095']</pre>

Now the Prometheus and the exporter should be connected. You can check if everything is okay through the 
Prometheus web interface. Open the web interface and go to `Status`  then to `Targets`. The `State` should be up and no errors should be displayed.

If everything is working we will write a systemd script to handle the exporter more conveniently.

5. Create systemd script for prometheus exporter

Before we start with the systemd file we need an additional file for the OpenStack credentials as they have to be sourced 
in advance to get the OpenStack API access. You can copy the admin file under `/root/admin` and delete the export commands
so that only the environment variables are left. The file is placed under `/root/prometheus_credentials`.

Create a systemd file
<pre>vim /etc/systemd/system/prometheus-usage-exporter.service</pre>

Enter the following lines

<pre>[Unit]
Description=Prometheus exporter for OpenStack usage statistics
After=multi-user.target

[Service]
Restart=always
Type=simple
EnvironmentFile=/root/prometheus_credentials
WorkingDirectory=/root/OS_project_usage_exporter
ExecStart=/usr/local/bin/pipenv run /root/OS_project_usage_exporter/project_usage_exporter.py -s 2018-12-01 -p 8095

[Install]
WantedBy=multi-user.target</pre>

Please make sure that the `EnvironmentFile` and `WorkingDirectory` paths are set correctly. 
The `EnvironmentFile` is required to load the OpenStack credentials.
The `WorkingDirectory` is required for the `pipenv run` as it uses the current working directory.

Afterwards stop the running exporter on the commandline of not stopped already and start the
systemd service.
<pre>systemctl daemon-reload
systemctl enable prometheus-usage-exporter
systemctl start prometheus-usage-exporter</pre>  

Check if everything is running fine
<pre>systemctl status prometheus-usage-exporter</pre>

Check also the webinterface if everything is up and data is collected.

Now Prometheus and the Exporter are fully installed.


### Establish connection to global Prometheus instance in Bielefeld
In this setup an HAProxy is used to establish the connection.

1. Enable URL access and add Bearer Token
Open the `/etc/haproxy/haproxy.cfg` file and enter the following lines

<pre>listen prometheus
    bind 193.196.20.3:9091 ssl crt /etc/pki/tls/private/combinded.pem
    balance source
    http-response set-header Strict-Transport-Security "max-age=15552000; includeSubDomains; preload;"
    mode http
    option tcpka
    server localhost localhost:9090 check</pre>
    capture request header Authorization len 50
    capture request header User-Agent len 64

    # Authorization header, called 'bearer token' inside prometheus config
    # must be the same as in the global_prometheus config
    acl auth_header req.fhdr(Authorization) "Bearer suv!a0ooy]e0boo[raGhee7Zee1pu"
    http-request deny if ! auth_header

    # %5B%5D equals [] escaped
    # match={job="project_usages",__name__=~"project_.*_usage"}
    acl valid_query urlp(match%5B%5D) %7Bjob%3D%22project_usages%22%2C__name__%3D~%22project_.%2A_usage%22%7D
    http-request deny if ! valid_query</pre>

Through the used certificate the Prometheus Dashboard is now available under `https://api.denbi.uni-tuebingen.de:9091`

2. Update `iptables` config
As not the whole world should have access to the Prometheus Interface iptables are used
to limit the connections to the University network and one IP address from Bielefeld but further security (password) are necessary.

<pre>iptables -A INPUT -s 134.2.0.0/16 -d 193.196.20.3/32 -p tcp -m tcp --dport 9091 -m comment --comment "Prometheus webapi - accept" -j ACCEPT</pre>
<pre>iptables -A INPUT -s 129.70.51.27/32 -d 193.196.20.3/32 -p tcp -m tcp --dport 9091 -m comment --comment "Prometheus webapi - accept" -j ACCEPT</pre>
<pre>iptables -A INPUT -d 193.196.20.3/32 -p tcp -m tcp --dport 9091 -m comment --comment "Prometheus webapi - drop" -j DROP</pre>

3 Query the desired information
If everything is set up correctly you should now be able to access the Prometheus API and run the following curl query to get the results.

<pre>curl 'https://api.denbi.uni-tuebingen.de:9091/api/v1/series?match%5B%5D=%7Bjob%3D%22project_usages%22%2C__name__%3D~%22project_.%2A_usage%22%7D' -H 'Authorization:Bearer suv!a0ooy]e0boo[raGhee7Zee1pu'</pre>