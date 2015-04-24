# Files

```shell
etc-collectd/collectd.conf.example
etc-collectd/conf.d/write_csv.conf.example
etc-collectd/conf.d/write_graphite.conf.example
etc-collectd/conf.d/write_http.conf.example
etc-collectd/conf.d/write_network.conf.example
```

> Note, configurations are not dynamically loaded by Collectd. If the container is already running, a restart `docker restart collectd` will be required to pick up configuration changes or the addition of new configuration files.


# Main

```shell
cd etc-collectd && cp collectd.conf.example collectd.conf
```
There are two settings in this file which are host specific. For the sake of clarity **host** is the system on which all of this is running. The **host** runs **containers**. The **host** knows about the containers but, the **containers** have limited knowledge of the host itself and any other containers running on the host.

In the context of a container *hostname* is the **container**'s hostname, not the **host**'s actual hostname. Collectd is a *host-centric* metric collection system. To this end we have to tell the cadvisor-collectd container what we want it to think of as its hostname.

Collectd exposes two configuration options to address this: **Hostname** and **FQDNLookup**. These **must** be set prior to starting Collectd.

> There are two configuration choices:
> 
> * Dynamic IP -- Most likely choice, container gets a host-private IP assigned via DHCP and is given an ephemeral hostname -- e.g. the container Id in the case of Docker.
> * Static IP --  Not very likely, container has a static IP and an FQDN with valid forward and reverse DNS entries.

1. Dynamic IP
   1. Update **Hostanme** e.g. `Hostname "test.local"`
   1. Ensure **FQDNLookup** set to **false** e.g. `FQDNLookup false`
1. Static IP
   1. Comment **Hostname** e.g. `#Hostname`
   1. Ensure **FQDNLookup** set to **true** e.g. `FQDNLookup true`

The example collectd.conf has both sets of these already in there, commented out. Simply uncomment the appropriate section and set the Hostname if applicable.


# Writer(s)

Collectd requires that **at least one** write plugin be enabled for it to start. Makes sense, it is a reasonable assumption that there would be some disposition of the collected metrics.

The configurations for the write plugins are contained in `etc-collectd/conf.d`. There are four write plugin examples configurations distributed in this repository.

Plugin   | Example configuration
-------- | -------------------------------------------------
Network  | `etc-collectd/conf.d/write_network.conf.example`
Graphite | `etc-collectd/conf.d/write_graphite.conf.example`
HTTP     | `etc-collectd/conf.d/write_http.conf.example`
CSV      | `etc-collectd/conf.d/write_csv.conf.example`


## Network writer

Circonus, InfluxDB, and many other backends have native built-in support for the Collectd binary protocol which can also be used by this configuration.

1. Determine IP or FQDN of the destination backend.
1. Determine destination port (e.g. Collectd's default is 25826).
1. Copy example configuration file.
1. Edit the resulting configuration file.
1. Update *Server* setting (one-line or block form) and any others applicable to destination.
   * Note, format for *Server* is `Server "IP|FQDN" "port"`.

```shell
cd etc-collectd/conf.d && cp write_network.conf.example write_network.conf`
vi write_network.conf
```

* More information...
  * <https://collectd.org/wiki/index.php/Plugin:Network>
  * <https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_network>
  * <https://collectd.org/wiki/index.php/Binary_protocol>
  * <https://collectd.org/wiki/index.php/Troubleshooting>


## Graphite writer

InfluxDB also has a Graphite plugin which can be used by this configuration.

1. Determine IP or FQDN of the destination backend.
1. Determine destination protocol and port (e.g. Carbon default TCP/2003).
1. Copy example configuration file.
1. Edit the resulting configuration file.
1. Update applicable settings for target. *Host*, *Port*, and *Protocol* at a minimum.

```shell
cd etc-collectd/conf.d && cp write_graphite.conf.example write_graphite.conf
vi write_graphite.conf
```

* More information...
   * <https://collectd.org/wiki/index.php/Plugin:Write_Graphite>
   * <https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_write_graphite> 


## HTTP writer

1. Determine destination URL.
1. Copy example configuration file.
1. Edit the resulting configuration file.
1. Update applicable setting(s), *URL* at a minimum.

```shell
cd etc-collectd/conf.d && cp write_http.conf.example write_http.conf
vi write_http.conf
```

* More information...
   * <https://collectd.org/wiki/index.php/Plugin:Write_HTTP>
   * <https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_write_http> 

## CSV writer

1. Copy example configuration file.
1. Edit the resulting configuration file.
1. Update *DataDir*, default is `/opt/collectd/csv`. Update to write to a mounted volume if the data is needed outside of the container. (export, easier access for testing, etc.)

```shell
cd etc-collectd/conf.d && cp write_csv.conf.example write_csv.conf
vi write_csv.conf
```

* More information...
   * <https://collectd.org/wiki/index.php/Plugin:CSV>
   * <https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_csv>
