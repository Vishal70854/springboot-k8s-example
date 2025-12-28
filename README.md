## Connect Minikube and Kubectl

### Download and install latest version of following
1. Minikube
2. Kubectl (check for latest version in /bin of your Docker folder in local)
3. Docker Desktop(if already present then fine)

## start minikube
minikube start --driver=docker

## check the status of minikube k8s cluster
minikube status

## get the information about the minikube cluster
kubectl cluster-info

## get the information about the node in cluster
kubectl get node

# connect minikube with minikube's docker deamon
minikube docker-env

-- After the above command paste the last command from the output in the same console
-- and minikube will be connected with its own docker deamon and
-- now we will be able to use Kubernetes docker and build images inside k8s cluster
```
ex: copy and paste below in terminal/powershell
        & minikube -p minikube docker-env --shell powershell | Invoke-Expression
```
-- After pasting the above command now your minikube is configured with minikube's internal docker-deamon

# build images of docker by going to the path of Dockerfile of your project
docker build -t <image_name>:<tag> .

-- After the above command, docker image will be build in k8s cluster(via docker) which will only be available in k8s docker, not in local docker desktop deamon

### To create deployment object via deployment.yaml file type below command
Note: first go to the directory where your deployment.yaml file exists
```
kubectl apply -f  <your deployment file name with extension>
```
Note: deployment object will create and manage the pods (replicas number you mentioned in deployment.yaml file)
the job of deployment object is to create and manage the pods and its replicas

-- After this you will see a message like
deployment.apps/<your deployment name> created


### Check whether deployment is created or not
kubectl get deployments

## check how many instances of pods running( the number of replicas mentioned in deployment.yaml file)
kubectl get pods

### Inorder to check which pod will handle the request coming to our application
## Kubernetes we have Service Object which will act as a loadBalancer and Service Discovery so that
## both Kubernetes and Developer will know which pod is handling the request

first create a service.yaml file which will store configurations for creating service object

-- Once the service object is created then we will be able to connect to pod from outside of cluster

```
kubectl apply -f k8s-service.yaml
where k8s-service.yaml is your service.yaml file name
```

you will get a prompt like service/<service yaml file name> created

### Check whether service is running or not
```
kubectl get svc
	OR
kubectl get service
```

### get the node IP and node PORT
```
 kubectl get nodes -o wide
	OR
minikube ip
-- this command will also give the node ip of your service
```

--- copy the node IP from above command and nodeport from kubectl get svc command

## NOTE:
If the above nodeIP:nodePort does not work then

- Use kubectl port-forward
```
kubectl port-forward svc/springboot-k8s-service 8080:8080
```
- Then access at:
```
http://localhost:8080
```		
		OR

### Get Service url to access our app from browser
```
minikube service <service name> --url
```
-- now we will be able to access all the endpoints of our service

### Get minikube dashboard
```
minikube dashboard
```
-- A UI will be displayed with all the information about our cluster, nodes, pods, deployment, service and many more


=======================================================

### Before Shutting down(close and delete all services and minikube cluster):

## delete kubectl service
kubectl delete service <service name>

## delete deployment object
kubectl delete deployment <deployment object name>

## verify if any pods, services or deployments are running or not(if yes, then delete all before leaving)
kubectl get pods
kubectl get svc
kubectl get deployments

## stop minikube and then delete minikube cluster
minikube stop (this command will stop the local minikube cluster in our machine)

## finally delete the minikube cluster
minikube delete

======================================================================

### Links for Reference on Kubernetes Deployment of Docker image as container with Minikube cluster and kubectl command line interface:

Youtube : https://www.youtube.com/watch?v=7o7e8OAAWyg&list=PLVz2XdJiJQxybsyOxK7WFtteH42ayn5i9&index=6

Blog : https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbDhla01waUN2TUpvRjd1VDBMdEdndXFUVHo2d3xBQ3Jtc0tuYWRwbVBucHU0cHZDNkhoaFAyZE4wUEFjcWhfdnh1cFdwVlpYMml0ZDFiVGxtSG5TVjBmclBMNnNmV1Z2ejhjV3J1a3JxdE5LR1hoMkNkUlZXQ1hLd3VmT3E0aENTNVNINGVOYlFGV3phVldjOHZlUQ&q=https%3A%2F%2Fmedium.com%2F%40javatechie%2Fkubernetes-tutorial-run-deploy-spring-boot-application-in-k8s-cluster-using-yaml-configuration-3b079154d232&v=7o7e8OAAWyg

https://medium.com/@javatechie/kubernetes-installation-guide-windows-mac-f65105146127

https://www.geeksforgeeks.org/devops/how-to-deploy-java-application-in-kubernetes/


