Issues with image pulling again:

```bash
kubectl logs deployment/product-service -n ecommerce
Error from server (BadRequest): container "product-service" in pod "product-service-cd9b48858-vkqcl" is waiting to start: ErrImageNeverPull
```

Reason:

1. imagePullPolicy: Never
2. docker start registry (or restart)
3. push image to registry

```bash
#build images
docker build -t ecommerce-frontend:v1 ./frontend

kubectl get all

#check hpa
kubectl

#check logs
kubectl logs deployment/frontend -n ecommerce

#port forwarding (open on browser)
kubect port-forward service/frontend-service 8080:5000 -n ecommerce

#into service pod
kubectl exec -it deployment/order-service -n ecommerce -- sh

#into db
kubectl exec -it deployment/database -n ecommerce -- sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'

#curl to /orders from cli
#reason: orders-service is ClusterIP
kubectl port-forward service/order-service 5002:5002 -n ecommerce
curl -X POST http://localhost:5002/orders -H "Content-Type: application/json" -d "{\"customer_name\":\"Student\",\"product_id\":1,\"quantity\":2,\"total_price\":2400}"

#note: to run on localhost w/o port forwarding, change service type to NodePort and LB
```
