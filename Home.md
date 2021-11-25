### Kubernetes:

#### Prerequisite:
1. Minikube (for locally running)
2. Azure Kubernetes Service (for deploy the node to the cloud)
3. Kubernetes installed on your machine
4. Enable kubernetes on your Docker desktop
5. Dockerized image to deploy and push it docker hub

[To know basics of kubernetes](https://auth0.com/blog/kubernetes-tutorial-step-by-step-introduction-to-basic-concepts/)  

To install kubernetes 

```
 curl -LO https://dl.k8s.io/release/v1.22.0/bin/windows/amd64/kubectl.exe
```

[To install minikube](https://minikube.sigs.k8s.io/docs/start/)

[Here there is a basic for building an docker image](https://github.com/zhellDarwin/Docker-wiki)



[For your Reference](https://www.section.io/engineering-education/deploy-docker-container-to-kubernetes-cluster/)



Type `docker images` on your CLI

![image](https://github.com/zhellDarwin/Kubernetes-wiki/blob/master/Images/1.png)

I'm Going to use `deathstroke45/shoppingui:latest` image to deploy it on kubernetes

Save below template as \<some-name>.yaml
```
apiVersion: v1
kind: Service
metadata:
  name: shopui-service
  labels:
    app: angular
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 8080
  selector:
    app: angular
  type: LoadBalancer
---
apiVersion: v1
kind: Pod
metadata:
  name: shopui-app
  labels:
    app: angular
    component: shopui-app
spec:
  containers:
    - image: deathstroke45/shoppingui:latest
      name: ui
      ports:
        - containerPort: 8080
```

**Replace the `image` , ` container port` , `name` , `type `, ` target port`  that suits your project.**

#### Basics commands for kubernetes

- To create a namespace
```
kubectl create ns  
```

- To get all (service,deployment,pods) in the given namespace
```
kubectl get all -n \<namespace name> 
```

- To get pods in the given namespace
```
kubectl get pods -n \<namespace name> 
```
- To get service in the given namespace
```
kubectl get service  -n \<namespace name> 
```
- To get deployment in the given namespace
```
kubectl get deployment -n \<namespace name> 
```
- To get logs for the given pod (debug purpose)
```
kubectl logs \<pod name> -n \<namespace name>  
```
**note:**  you can log for the (pod, service ,deployment) just replace the respective name instead of pod name in the above commands.

- Same as logs but it will describe more information
```
kubectl describe \<pod name> -n \<namespace name> 
```
- To apply what are all the things declared inside the file
```
kubectl  apply -f \<file name> -n \<namespace name> 
```
 - To delete what are all the things declared inside the file
```
kubectl  delete -f \<file name> -n \<namespace name>
```

[To know more commands](https://phoenixnap.com/kb/wp-content/uploads/2021/06/kubectl-commands-cheat-sheet-by-PhoenixNAP.pdf)

---

1. To start the local kubernetes engine
 ```
minikube start 
```
 
 ![image](https://github.com/zhellDarwin/Kubernetes-wiki/blob/master/Images/2.png)

2. To list all the namespaces in the minikube
```
 kubectl get ns 
```
![image](https://github.com/zhellDarwin/Kubernetes-wiki/blob/master/Images/3.png)

3. 
```
kubectl create ns \<namespace name>
```
![image](https://github.com/zhellDarwin/Kubernetes-wiki/blob/master/Images/4.png)

4. 
```
kubectl apply -f  “\<file name of the above template>” -n \<namespace name>
```
![image](https://github.com/zhellDarwin/Kubernetes-wiki/blob/master/Images/5.png)

5.
```
kubectl logs \<pod name> -n \<namespace name>
```
![image](https://github.com/zhellDarwin/Kubernetes-wiki/blob/master/Images/6.png)

Here the container is successfully created and running 

6.
```
minikube service \<service name> -n \<namespace>
```
![image](https://github.com/zhellDarwin/Kubernetes-wiki/blob/master/Images/7.png)

The webpage will start running in your browser automatically.

[To do this in cloud refer this](https://github.com/karthikeyanVK/KluelesswithKube/wiki)

