### Collectd CAdvisor plugin

This configures the script which gathers metrics from CAdvisor and emits them to Collectd. The documentation and descriptions of the settings are contained within the YAML file. The CAdvisor script is intentionally an *Exec* plugin script. Electing this method versus a direct *Python* plugin module makes verifying configurations and debugging more straight-forward.

Comes in two *flavors*, **Exec** and **Python plugin**. The plugin version is supposed to be more efficient but, the 'host' portion of a metric name cannot be augmented. (it can be changed entirely but not **manipulated**.) The exec version is, less optimal given it executes a separate process every interval but, it does offer the ability to manipulate the 'host' portion of a metric.

#### Plugin

#### Exec

1. `cd etc-collectd && cp cadvisor.yaml.example cadvisor.yaml`
2. Edit `cadvisor.yaml`
3. Read descriptions and update settings accordingly.
