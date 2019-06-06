## Quick Start

https://ithelp.ithome.com.tw/articles/10193232

https://ithelp.ithome.com.tw/articles/10202177

### build docker using Dockerfile
docker build .

docker build . -t foosi/demo:v2

```
FROM node:6.2.2
WORKDIR /app
ADD ./app /app
RUN npm install
EXPOSE 3000
CMD npm start
```

### run the docker with port mapping -p [local]:[container]
docker run -p 3000:3000 -it [image-id]

### tag the image
docker tag image-id foosi/docker-demo

### push to docker hub
docker push foosi/docker-demo

### push image
docker pull nginx

### k8s pod
one pod contains more than one container

### define pod by using yaml
```
# my-first-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    app: webserver
spec:
  containers:
  - name: pod-demo
    image: zxcvbnius/docker-demo
    ports:
    - containerPort: 3000
```

### use k8s to run the container
kubectl create -f my-first-pod.yaml 



### check pods
kubectl get pods

### check pods information

kubectl describe pods [pods]

### expose the port

kubectl port-forward my-pod 8000:3000 

### expose the service
kubectl expose pod my-pod --type=NodePort --name=my-pod-service

### check service
kubectl get services

### attach to the pod
kubectl attach [pod-name] -i

### exec command
kubectl exec [pod] -- ls

define the container name if more than one containers in the pod

kubectl exec -it hello-deployment-67f4dc5cf-7g9kr --container my-alpine -- bash

### check label
kubectl get pods --show-labels

### apply label
kubectl label pods my-pods version=latest

### create pod for checking another container
kubectl run -i --tty alpine --image=alpine --restart=Never -- sh

apk add curl

### need to know the different of cluster ip and the pod ip

### node is the physical machine or virtual machine

check node 
kubectl get nodes

### architecture

client => load balance => node / node / node / ... => iptable => [kubelet | kube-proxy ] / pod1 - container

kubelet is node agent and use to communicate with master node
kube-proxy is used to update iptable with the latest pod information

### define rc yaml
```
apiVersion: v1
kind: ReplicationController
metadata:
  name: my-replication-controller
spec:
  replicas: 3
  selector:
    app: hello-pod-v1
  template:
    metadata:
      labels:
        app: hello-pod-v1
    spec:
      containers:
      - name: my-pod
        image: zxcvbnius/docker-demo
        ports:
        - containerPort: 3000
```

### check rc
kubectl get rc

### scale rc
kubectl scale --replicas=4 -f ./my-replication-controller.yaml

### use deployment instead of directly using rc or rs
### check deployment

### define replica
```
apiVersion: apps/v1 # for kubectl versions >= 1.9.0 use apps/v1
kind: ReplicaSet
metadata:
  name: my-replica-set
spec:
  replicas: 3
  selector:
    matchLabels:
      env: dev
    matchExpressions:
      - {key: env, operator: In, values: [dev]}
      - {key: env, operator: NotIn, values: [prod]}
  template:
    metadata:
      labels:
        app: hello-pod-v1
        env: dev
        version: v1
    spec:
      containers:
      - name: my-pod
        image: zxcvbnius/docker-demo
        ports:
        - containerPort: 3000
```

### define deployment
```
apiVersion: apps/v1 # for kubectl versions >= 1.9.0 use apps/v1
kind: Deployment
metadata:
  name: hello-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-deployment
  template:
    metadata:
      labels:
        app: my-deployment
    spec:
      containers:
      - name: my-pod
        image: zxcvbnius/docker-demo:latest
        ports:
        - containerPort: 3000
```

kubectl describe deployment [deployment-id]

kubectl get all

### expose deployment
kubectl expose deploy hello-deployment --type=NodePort --name=my-deployment-service

### upgrade image
### upgrade the image in the hello-deployment
kubectl set image deploy/hello-deployment my-pod=zxcvbnius/docker-demo:v2.0.0

### check rollout status
kubectl rollout status deploy hello-deployment

### use edit to edit the image
kubectl edit deploy hello-deployment

### check rollout history
kubectl rollout history deploy hello-deployment

### undo
kubectl rollout undo deployment hello-deployment

### define service

```
apiVersion: v1
kind: Service
metadata:
  name: hello-service
spec:
  type: NodePort
  ports:
  - port: 3000
    nodePort: 30390
    protocol: TCP
    targetPort: 3000
  selector:
    app: my-deployment
```

the service is created for the deployment with the label app: my-deployment

### define pod with labels and also with node selector

```
### ResourcesapiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    app: webserver
    tier: backend
  annotations:
    version: latest
    release_date: 2017/12/28
    contact: zxcvbnius@gmail.com
spec:
  containers:
  - name: pod-demo
    image: zxcvbnius/docker-demo
    ports:
    - containerPort: 3000
  nodeSelector:
    hardware: high-memory
```

the node must have the label hardware: high-memory

apply the label to node 

    kubectl label node minikube hardware=high-memory

### create deployment with health checking

```
apiVersion: apps/v1beta2 # for kubectl versions >= 1.9.0 use apps/v1
kind: Deployment
metadata:
  name: hello-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-deployment
  template:
    metadata:
      labels:
        app: my-deployment
    spec:
      containers:
      - name: webapp
        image: zxcvbnius/docker-demo
        ports:
        - name: webapp-port
          containerPort: 3000
        livenessProbe:
          httpGet:
            path: /
            port: webapp-port
          initialDelaySeconds: 15
          periodSeconds: 15
          timeoutSeconds: 30  
          successThreshold: 1
          failureThreshold: 3
```

use http to check the health status 

in production, there is an end-point, for example, /health to return the status



## Resources

Basic Introduction

https://blog.gcp.expert/kubernetes-gke-introduction/

https://blog.gcp.expert/tutorials-kubernetes-engine-load-balancer/

Baisc Tutorial

https://ithelp.ithome.com.tw/articles/10192490

Install kubectl

https://kubernetes.io/docs/tasks/tools/install-kubectl/

Install minikube for testing

https://github.com/kubernetes/minikube

https://kubernetes.io/

minikube - local kubernetes cluster for learning, testing and development, need to use virtual box

https://github.com/kubernetes/minikube

kubernetes interactive tutorial

https://www.katacoda.com/courses/kubernetes
