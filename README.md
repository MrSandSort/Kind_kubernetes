# Kind kubernetes
kind will be used for running in our local machine without needing for cloud environments to practise and learn kubernetes.

### What is Kubeadm?

Kubeadm was created to simplify cluster setup. It is an official tool from Kubernetes that:
1. Automates the bootstrapping of the cluster (generates certs, configs, kubeconfigs).
2. Initializes the control plane correctly with best practices.
3. Provides a standard, production-grade way to install Kubernetes (portable across environments).
4. Makes it easy to add worker nodes securely.
5. Provides a safe way to upgrade clusters without downtime.

Kubeadm is usually used when we have two servers running and we need to make one as a master node and another as slave.
For that we will use script and containerd:

A. [Common Installation for both servers](./Kubeadm_install/CommonInstallation.sh)
B. [Master Node Server Installation](./Kubeadm_install/MasterInstallation.sh)
C. [Slave Node Server Installation](./Kubeadm_install/SlaveInstallation.sh)


### Install kind:
Install the kind from the [kind-script](./install.sh)

### Create cluster in kind:
kind create cluster --name <name> --config=<config-file>
Get the config file from [kind-config](./kind-config.yml)
![kind-cluster](./images/kind-cluster.png)
