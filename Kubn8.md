 K8s, is a system for automating deployment, scaling and management of containerized applications.

Links:  
https://medium.freecodecamp.org/learn-kubernetes-in-under-3-hours-a-detailed-guide-to-orchestrating-containers-114ff420e882 
 [Link2](https://blog.sourcerer.io/a-kubernetes-quick-start-for-people-who-know-just-enough-about-docker-to-get-by-71c5933b4633)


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

### Etcd - Global configuration store  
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

### Kubernetes objects   
Single unit that  exists in  the cluster  and include  deployments, replica sets,  services,  pods and much more.


***

K8

### Namespaces
Namespaces in kubernetes 


`kubectl get ns`

Describe the name space: 

`kubectl describe ns auth`

list namespaced objects such as our pod podintest, run following command as 

`kubectl get pods --namespace=namespace_name`

Create  

`kubectl create -f https://raw.githubusercontent.com/mhausenblas/kbe/master/specs/ns/ns.yaml`
`namespace "test" created`

launch 
              

`kubectl create --namespace=test -f https://raw.githubusercontent.com/mhausenblas/kbe/master/specs/ns/pod.yaml`




### PODs  - PODs are collection of one or more containers sharing network(storage and specification on how to run containers) and namespaces and is basic unit of kubernetes.  
`kubectl get pods`

### Replicasets - give pods a label and  control their replication
### Labels 

Labels are a mechanism you use to organize Kubernetes objects

`kubectl get pods --show-label`

### Replication controller is supervisor of long running pods 

 Deployments 

###Deployments
A deployment is a supervisor for pods and replica sets, giving you fine-grained control over how and when a new pod version is rolled out as well as rolled back to a previous state.

### Services 
A service is an abstraction for pods, providing a stable, virtual IP (VIP) address. While pods may come and go, services allow clients to reliably connect to the containers running in the pods, using the VIP. The virtual in VIP means it’s not an actual IP address connected to a network interface but its purpose is purely to forward traffic to one or more pods. Keeping the mapping between the VIP and the pods up-to-date is the job of kube-proxy, a process that runs on every node, which queries the API server to learn about new services in the cluster.

`kubectl get svc `


***
https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-initialization/ .  
***
logs:

` kubectl logs pods -n name_space_name`

***
###Take logs from container running on a particular pod   
kubectl logs pod_name -c init-container-tls
***

###Find if a pod has init container  
kubectl describe pod pod_name|grep  -i tls
***
### Get config maps
kubectl get configmaps .  
kubectl get configmaps podname -o yaml  

### Get list of pads with names spaces and all the  internal containers
kubectl get pods --all-namespaces -o=custom-columns=NameSpace:.metadata.namespace,NAME:.metadata.name,CONTAINERS:.spec.containers[*].name

### https://www.weave.works/blog/kubernetes-best-practices - K8 best practices  

### kubectl delete pod pod_name -n namespace_name
