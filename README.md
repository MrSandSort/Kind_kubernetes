# Kind kubernetes
kind will be used for running in our local machine without needing for cloud environments to practise and learn kubernetes.

## Install kind:
Install the kind from the [kind-script](./install.sh)

### Create cluster in kind:
kind create cluster --name <name> --config=<config-file>
Get the config file from [kind-config](./kind-config.yml)
![kind-cluster](./images/kind-cluster.png)
