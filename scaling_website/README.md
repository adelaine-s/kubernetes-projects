Docker image fetch issue:

- company-website:v1 is in your local Docker images
- Your manifest sets imagePullPolicy: Never, so Kubernetes won't download the image. It only uses a copy already stored on the node
- Your node is a desktop-control-plane, which runs its own containerd. That means you're using Docker Desktop's kind cluster mode, and it doesn't share Docker's image store. The pod events confirm this: Container image "company-website:v1" is not present with pull policy of Never

Fix:

```yaml
image: localhost:5001/company-website:v1
imagePullPolicy: IfNotPresent
```

Why use a local registry? bc kind doesn’t support pulling images from the same node, kubeamd does but i want to use kind

Local registry:

```bash
docker run -d -p 5001:5000 --name registry registry:2
docker tag company-website:v1 localhost:5001/company-website:v1
docker push localhost:5001/company-website:v1
```

k8s commands

```bash

#get logs
kubectl describe deployment company-website

#update docker image
kubectl set image deployment/company-website company-website=company-website:v2

#access pod
kubectl exec - it <pod-name> -- /bin/bash

```
