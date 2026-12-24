# Lab: Deploy WordPress on AKS Using Helm

**Level:** Beginner  
**Duration:** 30–45 minutes  
**Platform:** Existing Azure Kubernetes Service (AKS) cluster

## Objective

In this lab, you will use a ready-made Helm chart to install WordPress on an existing AKS cluster. You will also verify the deployment, access WordPress, upgrade the Helm release, and uninstall it.

## Prerequisites

- An existing, running AKS cluster.
- `kubectl` connected to that AKS cluster.
- Helm 3.8 or later installed.
- Permissions to create Kubernetes resources in the cluster.
- A default StorageClass available in the cluster.

> This lab does not cover creating an AKS cluster.

## Step 1: Verify cluster access and Helm

Check that `kubectl` is connected to your AKS cluster:

```bash
kubectl get nodes
```

Check the Helm version:

```bash
helm version
```

## Step 2: Create a namespace

Create a namespace for the WordPress application:

```bash
kubectl create namespace wordpress-lab
```

Verify the namespace:

```bash
kubectl get namespaces
```

## Step 3: Add the Helm repository

Add the Bitnami Helm repository:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

Update the local repository information:

```bash
helm repo update
```

Verify that the repository has been added:

```bash
helm repo list
```

## Step 4: Search for the WordPress chart

Search the Bitnami repository for WordPress:

```bash
helm search repo bitnami/wordpress
```

The chart reference used in this lab is:

```text
bitnami/wordpress
```

## Step 5: Inspect the chart

View the chart information:

```bash
helm show chart bitnami/wordpress
```

View the default configuration values:

```bash
helm show values bitnami/wordpress
```

This lets you inspect the settings available in the chart, such as WordPress credentials, database settings, service type, and storage configuration.

## Step 6: Set WordPress and database passwords

For this lab, generate passwords in your Linux/macOS terminal:

```bash
export WP_PASSWORD="WordPress123"
export DB_PASSWORD="MariaDB123"
export DB_ROOT_PASSWORD="Root123"
```

Keep these values available in the same terminal. Do not share them with other students.

## Step 7: Install WordPress using Helm

Run the following command to install WordPress:

```bash
helm install my-wordpress bitnami/wordpress \
  --namespace wordpress-lab \
  --set wordpressUsername=admin \
  --set-string wordpressPassword="$WP_PASSWORD" \
  --set-string mariadb.auth.password="$DB_PASSWORD" \
  --set-string mariadb.auth.rootPassword="$DB_ROOT_PASSWORD" \
  --set service.type=LoadBalancer
```

Command explanation:

| Option | Description |
|---|---|
| `helm install` | Installs a chart. |
| `my-wordpress` | Name of the Helm release. |
| `bitnami/wordpress` | WordPress chart from the Bitnami repository. |
| `--namespace wordpress-lab` | Namespace where the application is installed. |
| `--set` | Overrides a chart configuration value. |
| `service.type=LoadBalancer` | Creates a LoadBalancer Service to expose WordPress externally. |

## Step 8: Verify the installation

List the Helm releases:

```bash
helm list --namespace wordpress-lab
```

Check the release status:

```bash
helm status my-wordpress --namespace wordpress-lab
```

Check the Kubernetes resources:

```bash
kubectl get all --namespace wordpress-lab
```

Check the persistent volume claims:

```bash
kubectl get pvc --namespace wordpress-lab
```

Wait for the pods to become ready:

```bash
kubectl get pods --namespace wordpress-lab --watch
```

Press `Ctrl+C` when the pods are running and ready.

## Step 9: Access WordPress

Get the Services:

```bash
kubectl get services --namespace wordpress-lab
```

Find the WordPress Service and note its `EXTERNAL-IP`. If the IP is shown as `<pending>`, wait a few minutes and run the command again.

Open WordPress in your browser:

```text
http://<EXTERNAL-IP>
```

Open the WordPress administration page:

```text
http://<EXTERNAL-IP>/wp-admin
```

Log in with:

- **Username:** `admin`
- **Password:** The value stored in `$WP_PASSWORD`

## Step 10: Upgrade the Helm release

Change the WordPress Service from `LoadBalancer` to `ClusterIP`:

```bash
helm upgrade my-wordpress bitnami/wordpress \
  --namespace wordpress-lab \
  --reuse-values \
  --set service.type=ClusterIP
```

Verify the Service type:

```bash
kubectl get services --namespace wordpress-lab
```

Check the release history:

```bash
helm history my-wordpress --namespace wordpress-lab
```

To expose WordPress externally again, change the Service back to `LoadBalancer`:

```bash
helm upgrade my-wordpress bitnami/wordpress \
  --namespace wordpress-lab \
  --reuse-values \
  --set service.type=LoadBalancer
```

## Step 11: Uninstall WordPress

Remove the Helm release:

```bash
helm uninstall my-wordpress --namespace wordpress-lab
```

Verify that the release has been removed:

```bash
helm list --namespace wordpress-lab
```

Delete the lab namespace:

```bash
kubectl delete namespace wordpress-lab
```

## Helm commands covered in this lab

| Command | Purpose |
|---|---|
| `helm repo add bitnami https://charts.bitnami.com/bitnami` | Add the Bitnami chart repository. |
| `helm repo update` | Refresh local repository information. |
| `helm search repo bitnami/wordpress` | Search the added repository for the WordPress chart. |
| `helm show chart <CHART>` | Display chart information. |
| `helm show values <CHART>` | Display chart configuration values. |
| `helm install <RELEASE> <CHART>` | Install a chart. |
| `helm list -n <NAMESPACE>` | List Helm releases. |
| `helm status <RELEASE> -n <NAMESPACE>` | Show release status. |
| `helm upgrade <RELEASE> <CHART>` | Upgrade a release. |
| `helm history <RELEASE> -n <NAMESPACE>` | Show release history. |
| `helm uninstall <RELEASE> -n <NAMESPACE>` | Uninstall a release. |
