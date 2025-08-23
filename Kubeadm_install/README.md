# Kubeadm Installation Guide

This will help you to setup a Kubernetes cluster using kubeadm.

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


## Prerequisites
- Ubuntu OS
- sudo privileges
- Internet access
- t2.medium instances type or higher

## AWS Setup:

1. Ensure that all instances are in the same Security Group.
2. Expose port 6443 in the Security Group to allow worker nodes to join the cluster.
3. Expose port 22 in the Security Group to allows SSH access to manage the instance..

### Setup in AWS

1. Login to the AWS Management Console
2. Locate Security Groups 
3. Create a New Security Groups
4. Add Inbound RUles for Port 22(SSH) and Port 6443(KUBERNETES API TRAFFIC) in SG
5. Save the rules.
6. Select the SG Group while creating an instances
7. Execute installation scripts for both nodes [Both nodes](./CommonInstallation.sh).
8. Execute for master nodes [master](./MasterInstallation.sh)
9. Execute for slave nodes [slaves](./SlaveInstallation.sh)

### 