<!-- $theme: default -->

<!-- $size: A4 -->

# Introduction to Kubernetes (K8S)

---

<!-- footer: Introduction -->

<!-- page_number: true -->

## Kubernetes – Container Orchestration at Scale

### Greek for **“Helmsman”**

### Container Cluster Manager
  - Inspired by the technology that runs Google

### Runs anywhere
- Public cloud
- Private cloud
- Bare metal

### Strong ecosystem
- Partners: Red Hat, VMware, CoreOS..
- Community: clients, integration

---

## FEATURES

Kubernetes provides orchestration for containers along with scheduling and service discovery

- Automate the deployment and replication of containers
- Auto scaling of your containers - scale in or out containers on the fly
- Organize containers in to groups and provide automatic load balancing between them via Labels
- Easily roll out new versions of application containers and redirect traffic to the new versions
- Provide container resilience
  - if a container dies it gets replaced via Replication Controllers

---

<!-- footer: Introduction -->

## Kubernetes Architecture

![](img/k8s-architecture.png)

---

![](img/k8s-architecture-2.png)

---

<!-- footer: Concepts -->

## CONCEPTS

### Cluster
- Set of nodes where Kubernetes is installed. Can be baremetal or VMs

### Pods
- Group of co-located containers representing an application
- Smallest unit that can be scheduled within Kubernetes
- Containers share the same network namespace within a Pod
- Ephemeral not permanent 

### Labels
- User defined key/value tags used to attach attributes to Pods
- Used to group pods in to logical groups
- Used by Replication controllers and Services to find Pods

---

### Scheduler
- Schedules pods to run on nodes
- Global scheduler for long running jobs
- Best fit chosen based on pod requirements
- Pluggable

### Replication Controllers
- Ensure a certain number of Pods are running always
- Replaces pods that die automatically
- Can be used to scale up and down a set of labelled pods

### Services
- Defines a set of Pods and a policy to access them
- Abstraction to allow transparent handling of the ephemeral nature of the Pods
- Provides auto load balancing over a set of labelled pods

---

<!-- footer: Services in Action -->

![](img/k8s-svc1.png)

---

![](img/k8s-svc2.png)

---

![](img/k8s-svc3.png)

---

<!-- footer: Concepts -->

## Replica and Deployment Sets

### Replica Set
- Next generation Replication Controller
- Uses different selector support – Set based
- Mainly used internally with Deployments

### Deployments
- Used to update Pods and Replica Sets
- Can create new resources or update existing resources
- Rate of update can be controlled
  - So, you get a rolling update across all your containers
- Allows rolling back of updates, can stop a bad deployment automatically

---

## Replica and Daemon Sets

### Stateful Sets
- Provides a unique identity to  pods
- Useful when you need stable network ids, persistent storage
- Ordered deployment scaling and termination
- Pod Identity persists over pod reschedules

### Daemon Sets
- Used to run a pod on all (or some) Nodes
- Primarily used to run storage, log collection or node monitoring deamons

---

## Master and Node (Minion)

### Node
- A node is a worker machine in Kubernetes
- May be a VM or physical machine
- Runs the following services
  - Container Runtime (Docker, Rkt)
  - Kubelet
  - Kube-proxy

### Kubernetes Master
- Unified view of the cluster
- Runs API server
- Controllers live here
  - like Replication, StatefulSet , ReplicaSet, DeamonSet, Deployment

---

## SERVICE DISCOVERY

- Kubernetes creates Docker Link compatible environment variables in all Pods 
- Containers can use the environment variable to talk to the service endpoint
- The DNS server watches Kubernetes API for new Services 
- The DNS server creates a set of DNS records for each Service 
- Services can be resolved by the name within the same namespace 
- Pods in other namespaces can access the Service by adding the namespace to the DNS path my-service.my-namespace

---

## Kube-Proxy (iptables)

![](img/k8s-iptables.png)

---

<!-- footer: Installation -->

### GCE
### Kubeadm
- Ships with Kubernetes
- Assumes machines are up and running
- Integrates with your existing orchestration system

### Kops
- Fully automated installation
- Uses DNS to identify clusters
- Self-healing: everything runs in Auto-Scaling Groups
- Limited OS support
  - Debian preferred, Ubuntu 16.04 supported, early support for CentOS & RHEL)
- High-Availability support & can directly provision terraform manifests

---



