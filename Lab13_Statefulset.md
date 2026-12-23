
# AKS Lab: Deploying StatefulSet in Kubernetes

## Objective

Learn how to create and manage a StatefulSet in an AKS cluster and understand stable Pod names, persistent storage, and volume claims.

## Prerequisites

- AKS cluster with at least two worker nodes.
- kubectl configured and connected to AKS.
- Basic knowledge of Pods, Deployments, and Services.

## Step 1: Verify AKS Cluster

Check the available nodes:

```bash
kubectl get nodes
```

Check the available StorageClasses:

```bash
kubectl get storageclass
```

Verify that the `standard` StorageClass is available.

## Step 2: Create a Headless Service

StatefulSet requires a Headless Service to provide stable network identities to its Pods.

Create a file named `nginx-service.yaml`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  clusterIP: None
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    name: web
```

Create the Service:

```bash
kubectl apply -f nginx-service.yaml
```

Verify:

```bash
kubectl get services
```

## Step 3: Create a StatefulSet

Create a file named `statefulset.yaml`.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  selector:
    matchLabels:
      app: nginx
  serviceName: "nginx"
  replicas: 3
  template:
    metadata:
      labels:
        app: nginx
    spec:
      terminationGracePeriodSeconds: 10
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
          name: web
        volumeMounts:
        - name: www
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: "standard"
      resources:
        requests:
          storage: 1Gi
```

Create the StatefulSet:

```bash
kubectl apply -f statefulset.yaml
```

## Step 4: Verify StatefulSet Pods

Check the StatefulSet:

```bash
kubectl get statefulsets
```

Check the Pods:

```bash
kubectl get pods -o wide
```

Expected Pod names:

```text
web-0
web-1
web-2
```

## Step 5: Verify Persistent Volume Claims

Check the PVCs created automatically by the StatefulSet:

```bash
kubectl get pvc
```

Expected PVC names:

```text
www-web-0
www-web-1
www-web-2
```

Check Persistent Volumes:

```bash
kubectl get pv
```

Each StatefulSet Pod gets its own Persistent Volume Claim and storage.

## Step 6: Test Persistent Storage

Create a file inside the first StatefulSet Pod:

```bash
kubectl exec -it web-0 -- bash
```

Inside the container, execute:

```bash
echo "This is data from web-0" > /usr/share/nginx/html/index.html
```

Exit the container:

```bash
exit
```

Read the file:

```bash
kubectl exec web-0 -- cat /usr/share/nginx/html/index.html
```

Expected output:

```text
This is data from web-0
```

## Step 7: Delete and Recreate a StatefulSet Pod

Delete the first Pod:

```bash
kubectl delete pod web-0
```

Check the Pods:

```bash
kubectl get pods
```

Kubernetes will automatically recreate the Pod with the same name.

Verify the data:

```bash
kubectl exec web-0 -- cat /usr/share/nginx/html/index.html
```

Expected output:

```text
This is data from web-0
```

## Step 8: Scale the StatefulSet

Increase the number of replicas from 3 to 5:

```bash
kubectl scale statefulset web --replicas=5
```

Verify:

```bash
kubectl get pods
```

Expected Pod names:

```text
web-0
web-1
web-2
web-3
web-4
```

Check the PVCs:

```bash
kubectl get pvc
```

Two additional PVCs should be created for the new Pods.

## Step 9: Scale Down the StatefulSet

Reduce the replicas from 5 to 2:

```bash
kubectl scale statefulset web --replicas=2
```

Verify:

```bash
kubectl get pods
```

Only `web-0` and `web-1` should remain.

Check PVCs:

```bash
kubectl get pvc
```

The PVCs associated with the removed Pods are retained by default.

## Step 10: Cleanup

Delete the StatefulSet:

```bash
kubectl delete statefulset web
```

Delete the Headless Service:

```bash
kubectl delete service nginx
```

Delete the PVCs:

```bash
kubectl delete pvc www-web-0 www-web-1 www-web-2 www-web-3 www-web-4
```

