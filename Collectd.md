### Collectd

The main Collectd configuration `etc-collectd/collectd.conf.example`.

**Hostname** or **FQDNLookup** must be set prior to starting Collectd.

1. `cd etc-colletd`
1. `cp collectd.conf.example collectd.conf`
1. Edit resulting `collectd.conf` accordingly:
   1. Static IP and valid forward and reverse DNS for the hostname to be used.
      1. Comment **Hostname** `#Hostname`
      1. Ensure **FQDNLookup** set to **true** `FQDNLookup true`
   1. Dynamic IP and ephemeral hostname to be used.
       1. Update **Hostanme** `Hostname "test.local"`
       1. Ensure **FQDNLookup** set to **false** `FQDNLookup false`


### Collectd writer

At least one Collectd *writer* plugin, in `etc-collectd/conf.d`, must be enabled for Collectd to run correctly.

1. Copy one, or more, of the example (network, write_graphite, write_http, csv) configurations to file(s) with a `.conf` extension.
1. Edit the resulting configuration file.
1. Note, configurations are not dynamically loaded by Collectd. If the Collectd container is already running, a restart will be required to pick up configuration changes and the addition of new configuration files.


#### Collectd Graphite writer

InfluxDB also has a Graphite plugin which can be used by this configuration.

1. Determine fqdn or ip of the destination (graphite or influxdb) host.
1. Determine destination protocol and port (e.g. tcp 2003).
1. `cd etc-collectd/conf.d && cp write_graphite.conf.example write_graphite.conf`
1. Edit `write_graphite.conf`
1. Update applicable settings for target. *Host*, *Port*, and *Protocol* at a minimum.


#### Collectd Network writer

InfluxDB also has a native Collectd plugin which can be used by this configuration.

1. Determine fqdn or ip of the destination (graphite or influxdb) host.
1. Determine destination port (e.g. collectd's default is 25826).
1. `cd etc-collectd/conf.d && cp network.conf.example network.conf`
1. Edit `network.conf`
1. Update *Server* setting (one-line or block form) and any others applicable to target. Note format for *Server* is `Server "IP||FQDN" "port"`.


#### Collectd HTTP writer

1. Determine destination URL.
1. `cd etc-collectd/conf.d && cp write_http.conf.example write_http.conf`
1. Edit `write_http.conf`
1. Update applicable setting(s), *URL* at a minimum.


#### Collectd CSV writer

1. `cd etc-collectd/conf.d && cp csv.conf.example csv.conf`
1. Edit `csv.conf`
1. Update *DataDir*, default is `/opt/collectd/csv`. Update to write to a mounted volume if the data is needed outside of the container. (export, easier access for testing, etc.)
