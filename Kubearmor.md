# KubeArmor Openshift Partial Support

Starting from version 0.5, kubearmor has added support for Cri-O docker runtime, thus made it possible to install karmor on **OpenShift Container Platform** with **Cri-O** runtime for observability. *Podman* is another container runtime which comes with Openshift. 

## Added support for Cri-O:

Kubearmor has two components:

- **Kubearmor Client**, which takes care of finding out what's the container runtime available on the target cluster and then get's the required configuration from kabearmor to deploy.

- **Kubearmor**  which has all the configuration required tosupport various vendors, container runtime and has the core functionality of monitoring and enforcing policies.

As a part of installation, karmor installs created various kubernetes objects such as service accounts, cluster role and binding, services, deployments, CRDs , daemonset, etc. 

Out of all the components created *Daemonset* is responsible to interact with container runtime on all nodes. To interact with container runtime on host machine, it needs information about what container runtime is available and then decides what paths to mount as volume mounts.

With adding code to decide the container runtime in the kubearmor client and required volume mount paths of container runtime socket path and metadata storage path, we are ready to support monitoring for openshift.

