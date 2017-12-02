Kubernetes is open source system for automating deployments, scaling,  and management of containerrized applications

Groups containers that make up an appllication into  logical units,  for easy management and discovery
POD - It is small group of tightly coupled contianers
LABELS: Identyfying metadata attached to the objects

SELECTOR- A query against labels
Controller -  A reconciliation loop that Drives ccurrent state to desired state

Service - A set of pods that work together

Architecture:
### Kubernetes Master: 
Main controlling unit. It runs multiple components to manage cluster wide workload and directs communication across system.

### Etcd
 - Data store, Configuration representing the overall state of the cluster at any point of time is stored in etcd.

### API server:
 RESTFUL interface, used by user to configure workloads and container across nodes With the help of with different tools and libraries.

### Scheduler -
 Binds a pod to a node based on resource availability score on that node..Scheduler tracks resource utilization  on each node and makes sure that workload is not scheduled in excess of the available resources.
### Controller - 
Relication controller Enhanced version of POD- Replication controller is the means through which pods can scale horizontally across the cluster. RC maintains decired number of replicas at any point of time.

### Kub8ns minion /nodes - 
The server where contianers(workloads) are deployed is called worker node. Minions run components that are required to communicate with the master and configure networking for containers.

### Kubelet - 
It is reposnsible for whats running on an indivdidual node.. Woks as a process supervisor, but more focused on running containers.- It has one job, given a set of containers to run , make sure thay all ar erunning.
