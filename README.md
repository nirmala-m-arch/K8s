# K8s
Kubernetes voting system

Short notes:

K8s,
Concepts - containers, k8s clusters, pods, replicasets, deployments, services, kubectl. Control plane (Master node), worker nodes.
Node - Physical or virtual machine where k8s is installed.

Master node comps.
1. Kube apiserver - acts as a frontend for k8s, where users/ 3rd party applications/ management devices can communicate to k8s clusters
2. Etcd - stores data of information of the clusters as distributed reliable key value pair
3. Controller manager - brain of orchestration ,creates pods in available space if pod fails it notices and decides to bring up the new pods
4. Kube scheduler - responsible for distributing works across multiple nodes.

Worker node comps
1. Kubelet - its an agent running on the node to make sure containers are running as expected in nodes
2. Kube proxy - to maintain rules on the nodes so that they can communicate with each other.
3. Container runtime - containerD

Kubectl - command line tool to operate in k8s cluster.

Pods,
Smallest unit or instance running as an application. Containers are encapsulated in k8s object called pods.
Only one pod can run on one node.

Replicatsets,
multiple instances of single pod in k8s cluster are rs. 
2 reasons why we need rs,
— if any one pod fails, it automatically brings up another one
— to share work load across pods

Deployments,
Basically doing upgrades(upgrading the images or rs) to the pods - so called as rolling updates.

Services,
Enables communication in k8s clusters. K8s automatically assigns ip to the pods at creation.
Types, 
NodePort - externally exposed in node for the users
Cluster IP - not exposed to outsiders
Load balancer - distributes work across nodes.

Labels and selectors - are used to monitor the same set of pods which runs same applns in all pods.

