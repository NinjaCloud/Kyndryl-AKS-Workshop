
# AKS Lab: Pod Scheduling Techniques in Kubernetes

## Objective

Learn and implement four Pod scheduling techniques in an AKS cluster:

1. nodeName
2. nodeSelector
3. Node Affinity
4. Taints and Tolerations

## Prerequisites

- AKS cluster with two worker nodes.
- kubectl configured and connected to AKS.
- Basic understanding of Kubernetes Pods and Nodes.

## Step 1: Identify AKS Worker Nodes

Check the available worker nodes:

```bash
kubectl get nodes -o wide
```

Note down both node names.

Set environment variables:

```bash
export NODE1=<NODE-1-NAME>
export NODE2=<NODE-2-NAME>
```

Verify:

```bash
echo $NODE1
echo $NODE2
```

## Step 2: Manual Scheduling Using nodeName

Create a file named `pod-nodename.yaml`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-nodename
spec:
  nodeName: NODE-1-NAME
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

Replace `NODE-1-NAME` with the actual Node 1 name.

Create the Pod:

```bash
kubectl apply -f pod-nodename.yaml
```

Verify:

```bash
kubectl get pods -o wide
```

## Step 3: Scheduling Using nodeSelector

### 3.1 Add a Label to Node 1

Add a label to Node 1:

```bash
kubectl label nodes $NODE1 environment=production
```

Verify the label:

```bash
kubectl get nodes --show-labels
```

### 3.2 Create a Pod Using nodeSelector

Create `pod-nodeselector.yaml`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-nodeselector
spec:
  nodeSelector:
    environment: production
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

Create the Pod:

```bash
kubectl apply -f pod-nodeselector.yaml
```

Verify:

```bash
kubectl get pods -o wide
```

The Pod should run on Node 1.

## Step 4: Scheduling Using Node Affinity

### 4.1 Add a Label to Node 2

```bash
kubectl label nodes $NODE2 environment=testing
```

Verify:

```bash
kubectl get nodes --show-labels
```

### 4.2 Create a Pod Using Required Node Affinity

Create `pod-node-affinity.yaml`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-node-affinity
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: environment
            operator: In
            values:
            - testing
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

Create the Pod:

```bash
kubectl apply -f pod-node-affinity.yaml
```

Verify:

```bash
kubectl get pods -o wide
```

The Pod should run on Node 2.

### 4.3 Create a Pod Using Preferred Node Affinity

Create `pod-preferred-affinity.yaml`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-preferred-affinity
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
          - key: environment
            operator: In
            values:
            - testing
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

Create the Pod:

```bash
kubectl apply -f pod-preferred-affinity.yaml
```

Verify:

```bash
kubectl get pods -o wide
```

## Step 5: Scheduling Using Taints and Tolerations

### 5.1 Apply a Taint to Node 2

Apply a taint:

```bash
kubectl taint nodes $NODE2 app=backend:NoSchedule
```

Verify:

```bash
kubectl describe node $NODE2
```

### 5.2 Create a Pod Without Toleration

Create `pod-without-toleration.yaml`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-without-toleration
spec:
  nodeSelector:
    environment: testing
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

Create the Pod:

```bash
kubectl apply -f pod-without-toleration.yaml
```

Verify:

```bash
kubectl get pods -o wide
```

Check the Pod events:

```bash
kubectl describe pod nginx-without-toleration
```

The Pod should remain in Pending state because Node 2 has a taint and the Pod does not have a matching toleration.

### 5.3 Create a Pod With Toleration

Create `pod-with-toleration.yaml`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    release: qa
  name: tolerations-release-qa
spec:
  containers:
  - image: nginx
    name: nginx
  dnsPolicy: ClusterFirst
  restartPolicy: Always
  tolerations:
    - key: "app"
      operator: "Equal"
      value: "backend"
      effect: "NoSchedule"
```

Create the Pod:

```bash
kubectl apply -f pod-with-toleration.yaml
```

Verify:

```bash
kubectl get pods -o wide
```

The Pod should run on Node 2.

### 5.4 Remove the Taint

```bash
kubectl taint nodes $NODE2 app=backend:NoSchedule-
```

Verify:

```bash
kubectl describe node $NODE2
```

## Step 6: Student Practice Assignment

1. Create an Nginx Pod and assign it to Node 1 using `nodeName`.
2. Add the label `team=devops` to Node 1 and schedule an HTTPD Pod using `nodeSelector`.
3. Add the label `team=testing` to Node 2 and schedule an Nginx Pod using required Node Affinity.
4. Apply the following taint to Node 2:

```bash
kubectl taint nodes $NODE2 department=security:NoSchedule
```

5. Create an HTTPD Pod targeting Node 2 without toleration.
6. Verify that the Pod remains Pending.
7. Create another HTTPD Pod with the appropriate toleration.
8. Verify that the Pod runs on Node 2.

## Step 7: Cleanup

Delete all Pods created during this lab:

```bash
kubectl delete pods --all
```

Remove custom labels:

```bash
kubectl label nodes $NODE1 environment-
kubectl label nodes $NODE2 environment-
kubectl label nodes $NODE1 team-
kubectl label nodes $NODE2 team-
```

Remove the taint:

```bash
kubectl taint nodes $NODE2 department=security:NoSchedule-
```
