https://claude.ai/chat/0ca0e873-81d4-4dae-ab6c-8cef9b44e57f

1. Display all Kubernetes nodes. kubectl get nodes
2. Identify the Kubernetes version. kubectl version –client
3. Display all namespaces. kubectl get namespaces
4. List all Pods in the kube-system namespace. kubectl get pods -n kube-system
5. Describe the Kubernetes node kubectl describe nodes

use the httpd docker image
create a pod

k8s commands

```bash

kubectl create deployment httpd-pod –image=httpd

#verify that the pod is running
kubectl get pods

#examine the application logs
kubectl logs httpd-pod

#access the container shell
kubectl exec -it httpd-pod -- /bin/bash

#delete the pod
#remember that you must delete hpa or replicas (.yaml file)

#cat /usr/local/apache2/htdocs/index.html # the default "It works!" page
#cat /usr/local/apache2/conf/httpd.conf # Apache config

#create deployment named student-website
#use the nginx image
#start with two replicas
kubectl create deployment student-website --image=nginx --replicas=2

#verify the pods
#scale the deployment to 5 replicas
kubectl scale deployment student-website --replicas=5

#scale it down to 1 replica
kubectl scale deployment student-website --replicas=1

#expose the student-website deployment using a nodePort service
#verify the service
kubectl expose deployment student-website –-type=NodePort –port=80
kubectl get services

#access the application on browser using port forwarding
kubectl port-forward service/student-website 8080:80

#delete one pod
#verify that the website remains accessible

kubectl apply -f main.yaml
kubectl get deployments
kubectl get pods

```
