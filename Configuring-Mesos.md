# Files

```
etc-collectd/mesos.yaml.example
etc-collectd/mesos-cli.yaml.example
etc-collectd/conf.d/mesos-exec.conf.example
etc-collectd/conf.d/mesos-plugin.conf.example
```

Enabling and configuring the [Mesos](http://mesos.apache.org/) plugin(s) is pretty straight-forward and many settings are defaulted to acceptable values. It is *optional*, obviously only applicable if one is running part of Mesos.

As with the Collectd collector, there are two options for running the Mesos collector.

1. As a [Python plugin](https://collectd.org/wiki/index.php/Plugin:Python)
	* **+** More efficient use of resources.
	* **-** No ability to manipulate the *host* portion of the metric name.
2. As an [Exec Plugin](https://collectd.org/wiki/index.php/Plugin:Exec)
	* **-** Less efficient use of resources, a process is spawned to collect metrics at each interval. 
	* **+** Ability to manipulate the *host* portion of the metric name to assist in maintaining metric continuity.


## Basic plugin configuration options
<br />

### Using the Python plugin

**Python plugin configuration**

```
cd etc-collectd/conf.d
cp mesos-plugin.conf.example mesos.conf
vi mesos.conf
```

### Using the Exec plugin

**Client configuration**

```
cd etc-collectd
cp mesos-cli.yaml.example mesos-cli.yaml
vi mesos-cli.yaml
```

**Exec plugin configuration**
```
cd etc-collectd/conf.d
cp mesos-plugin.conf.example mesos.conf
vi mesos.conf
```


1. `cd etc-collectd/conf.d && cp mesos.conf.example mesos.conf`
1. Edit `mesos.conf`
1. Uncomment the master, slave, or both section(s).
1. Update settings accordingly.
   * `Host` - IP of target mesos host
      * IP (e.g. 127.0.0.1)
      * `docker:gateway` to use the value of *NetworkSettings.Gateway* for the current container. (as in, from `docker inspect collectd`)
      * `docker/container_name` to use the value of *NetworkSettings.IPAddress* for the named container. (as in, from `docker inspect container_name`)
   * `Port` - port to use (master default: 5050, slave default: 5051)
   * `Separator` - optional, character to use to separate elements of a mesos metric name when it is used as collectd type-instance. (e.g. '.' instead of the mesos default of '/')
   *  `TrackingName` - applies **only** to active mesos master
      1. maintain metric continuity at the service level, regardless of which physical host is running the active master currently.
      2. send master metrics using common, virtual hostname/identifier.
   * `MetricConfigFile` - location of mesos metric configuration file. Should be fine at its default of `/etc/collectd/mesos.yaml`.

## Metrics configuration

Controls the mesos to collectd metric type translations. Provides facility to ignore specific mesos metrics (information, redundant, etc.).

1. `cd etc-collectd && cp mesos.yaml.example mesos.yaml`
2. Edit `mesos.yaml`
3. Read descriptions and update settings accordingly.

