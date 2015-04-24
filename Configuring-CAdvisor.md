# Files

```shell
etc-collectd/cadvisor.yaml.example
etc-collectd/cadvisor-cli.yaml.example
etc-collectd/conf.d/cadvisor-exec.conf.example
etc-collectd/conf.d/cadvisor-plugin.conf.example
```

Configuring the CAdvisor plugin is required. Collectd will not collect any metrics with its default configuration, which is empty. The reason is that Collectd looks at the **local** system to collect metrics. Since it is running in a container, its local system is limited to the container. CAdvisor provides an option for gathering metrics from the host and other containers which is a much simpler alternative versus altering Collectd.

There are two options for running the CAdvisor collector.

1. As a [Python plugin](https://collectd.org/wiki/index.php/Plugin:Python)
	* **+** More efficient use of resources.
	* **-** No ability to manipulate the *host* portion of the metric name.
2. As an [Exec Plugin](https://collectd.org/wiki/index.php/Plugin:Exec)
	* **-** Less efficient use of resources, a process is spawned to collect metrics at each interval. 
	* **+** Ability to manipulate the *host* portion of the metric name to assist in maintaining metric continuity.
	* **!** The origin of the mounted docker socket may have permissions that prevent the exec plugin from accessing. Collectd exec plugin **must** run as a user other than **root**.


## Basic plugin configuration options

Both the *plugin* and *exec* variants support the same configuration options, though in different configuration file formats.

Name       | Default                       | Description
---------- | ----------------------------- | ------------
Host       | `docker/cadvisor`             | <ul><li><code>IP</code> - use specific IP to connect to cadvisor</li><li><code>docker/(id\|name)</code> - retrieve IP to use from Docker</li></ul>
Port       | 8080                          | Number of the port on which the cadvisor container is listening.
ConfigFile | `/etc/collectd/cadvisor.yaml` | Path of the cadvisor plugin feature configuration file.

> Note:
> 
> Derived cadvisor connection information will retrieve the information from the docker socket. The keys it will use are the equivalents of:
> 
> * `docker inspect -f {{.NetworkSettings.IPAddress}} cadvisor`, for the IP address.
> * `docker inspect -f {{.Config.ExposedPorts}} cadvisor`, the first TCP/port found in the list.


### Using the Python plugin

```shell
cd etc-collectd/conf.d && cp cadvisor-plugin.conf.example cadvisor.conf
vi cadvisor.conf
```

### Using the Exec plugin

```shell 
cd etc-collectd/conf.d && cp cadvisor-exec.conf.example cadvisor.conf
cd .. && cp cadvisor-cli.yaml.example cadvisor-cli.yaml
vi cadvisor-cli.yaml
```

Note, there are no options or changes required to `cadvisor-exec.conf.example` beyond copying it to `cadvisor.conf`.


## Feature configuration

```shell
cd etc-collectd && cp cadvisor.yaml.example cadvisor.yaml
vi cadvisor.yaml
```


### Host system metrics

Name | Type | Default | Description
---- | ---- | ------- | -----------
system_enabled | boolean | true | Enable metrics from cadvisor '/'
system_fs_metrics | boolean | false| Enable metrics from filesystems from cadvisor '/'
system_services | map | - | service filtering options
.options | map | - | group options
..include_mounts | boolean | false | Include metrics from '\*.mount' items
..include_socket | boolean | false | Include metrics from '*.socket' items
..include_docker_scopes | boolean | false | Include metrics from 'docker-\*.scope' items
..include_system_slice | boolean | false | Include metrics from '/system.slice' items
..include_user_slice | boolean | false | Include metrics from '/user.slice' items
..include_other_slices | boolean | false | Include metrics from '\*.slice' items (which are not '/(user\|system).slice')
system_services.include | list | [] | List of services to include
system_services.exclude | list | [] | List of services to exclude

> **Filtering modes and how they are triggered:**
> 
> 1. **Everything** -- all metrics from all items are included
>    * system_services.include is unset or an empty list
>    * system_services.exclude is unset or an empty list
> 1. **Include** - whitelist: implicit exclude, explicit include - only metrics from items in the *include* list are sent
>    * system_services.include is unset or an empty list
>    * system_services.exclude contains "*"
> 1. **Exclude** - blacklist: implicit include, explicit exclude - metrics are sent from all items **not** in the *exclude* list
>    * system_services.include contains "*"
>    * system_services.exclude is unset or an empty list
> 1. The term *items* in the above modes is further qualified by, "not controlled by system_services.options.\*". 

**Examples:**

Enable system metrics:

```yaml
system_enabled: false
```

Enable filesystem metrics (system_enabled must be *true* for filesystem metrics):

```yaml
system_enabled: true
system_fs_metrics: true
```

All system services (filter mode is *everything*):

```yaml
system_services:
  options:
    include_mounts: true
    include_sockets: true
    include_docker_scopes: true
    include_system_slice: true
    include_user_slice: true
    include_other_slices: true
  include:
  exclude:
```

Systems services (filter mode is *include*, only the services containing 'docker.service', 'mesos', 'consul' and 'marathon' are included):

```yaml
system_services:
  include:
    - "mesos"
    - "consul"
    - "marathon"
    - "docker.service"
  exclude:
    - "*"
```

Systems services (filter mode is *exclude*, everything except services containing 'mesos', 'consul', and 'marathon', and 'docker.service'):

```yaml
system_services:
  include:
    - "*"
  exclude:
    - "mesos"
    - "consul"
    - "marathon"
    - "docker.service"
```


## Docker specific settings

Name | Type | Default | Description
---- | ---- | ------- | -----------
docker_enabled | boolean | true | Enable collecting metrics from docker containers.
docker_socket | string | "/var/run/docker.sock" | Path of the docker socket to use for direct communication with docker (communications are readonly, retrieve information).
docker_containers | list | ["*"] | List of docker containers to include, or "\*" for all. List can contain names or container IDs.

All containers:

```yaml
docker_enabled: true
docker_socket: "/var/run/docker.sock"
docker_containers:
  - "*"
```

Specific containers, zookeeper, http, mysql, and the container with ID 2e7390098010.

```yaml
docker_enabled: true
docker_socket: "/var/run/docker.sock"
docker_containers:
  - zookeeper
  - http
  - mysql
  - "2e7390098010"
```

## Namespacing

Manipulate metric names to aid in grouping across cluster/infrastructure, as well as, carrying metrics across persistent instances with ephemeral execution.

### Available macros:

* {cn}  container name (as in, from 'docker ps' output name column).
* {cid} container id (as in, from 'docker ps' output container id column, 12 character hex string).
* {hn}  the hostname as set by collectd when exec plugin runs command.

Name | Type | Default | Description
---- | ---- | ------- | -----------
ns_host | string | "{hn}" | host portion of metric name (applies to exec plugin form only)
ns_plugin | string | "{cn}." | plugin portion of the metric name

> ### Metric Continuity
> 
> Goal: maintain continuity of metrics for a given abstracted context across its physical manifestations.
> 
> As our operating environments become more and more dynamic, maintaining metric and monitoring integrity for the infrastructure becomes increasingly complex and difficult. This ephemeral nature of state makes a *host-centric* view of the operating environment dysfunctional in a metrics context. Any given instance of a service may start/stop, migrate to a different host, migrate to a different DC, etc. Having metrics which are tied to the running state or physical assets on which the instance is/was running disrupts the ability to easily have a continuous stream of metric information on the service instance itself.
> 
> Given *serviceA instance1* (a1) and *serviceB instance1* (b1) with *host1*, *host2*, and *host3*. In the current world, most tools simply apply assumed *ownership* of any metrics from a1 or b1 to whichever host instances are physically running. It is further assumed that if the instance stops, that is the finite end of its life. If a1 moves to host2, the metrics for a1 from host1 just stop, and the metrics from a1 on host2 start and appear as new. Maintaining metric continuity for s1 has just become more complex. The complexity extrapolates from this point. More hosts, more services, more instances, backends treating the metric names differently, etc.
> 
> To help work around these issues, there are fledgeling namespace capabilities within the cadvisor plugin configuration which allow manipulating the host and plugin portions of the collectd [metric name](https://collectd.org/wiki/index.php/Naming_schema). Collectd also provides a capability called [chains](https://collectd.org/wiki/index.php/Chains) which can apply transformations to the metric names. Leveraging Collectd's changes *may* become an option in a later release of cadvisor-collectd, chains are a complex feature and difficult to get working correctly.
> 
> The purpose of the namespacing, which can be configured in the cadvisor and mesos plugins, is to help maintain the continuity of the metrics stream from the perspective of the abstraction (e.g. an instance of a service) regardless of where the stream originates at any point in time. This is a relatively naive implementation, striving to provide the most minimal solution for one specific use-case.
 
 TODO: add demonstration examples


## Metric control

Define which, specific, metrics should be collected and sent to Collectd.

### Options:

1. "all" (default), all available metrics from section
1. "none", no metrics from section
1. a list of specific metrics from section

### Defaults & examples:

```yaml
metrics_cpu:
  - all
  #- none
  #- load_average
  #- usage
  #- system
  #- total
  #- user
  
metrics_diskio:
  - all
  #- none
  #- io_merged
  #- io_queued
  #- io_service_bytes
  #- io_service_time
  #- io_serviced
  #- io_time
  #- io_wait_time
  #- sectors
  
metrics_load_stats:
  - all
  #- none
  #- nr_sleeping
  #- nr_running
  #- nr_stopped
  #- nr_uninterruptible
  #- nr_io_wait
  
metrics_memory:
  - all
  #- none
  #- usage
  #- working_set
  #- container_data
  #- hierarchial_data
  
metrics_network:
  - all
  #- none
  #- rx_bytes
  #- tx_bytes
  #- rx_dropped
  #- tx_dropped
  #- rx_errors
  #- tx_errors
  #- rx_packets
  #- tx_packets
```

# Troubleshooting
<br />

### CAdvisor API access

```shell
#
# context: host running the containers
#
curl -s "$(docker inspect --format '{{ .NetworkSettings.IPAddress }}' cadvisor):8080/api/v2.0/machine" | python -m json.tool
```
### List of services

```shell
#
# context: host running the containers
#
curl "http://$(docker inspect -f '{{.NetworkSettings.IPAddress}}' cadvisor):8080/api/v2.0/stats?recursive=true&count=1" | python -c 'import json,sys,pprint;obj=json.load(sys.stdin);pprint.pprint(obj.keys());'
```

### Missing service metrics

If certain metrics do not show up for system services, check:

1. Settings of `DefaultCPUAccounting`, `DefaultBlockIOAccounting`, and `DefaultMemoryAccounting` in `/etc/systemd/system.conf`
2. Settings of `CPUAccouting`, `MemoryAccounting`, and `BlockIOAccounting` in the service unit file.

