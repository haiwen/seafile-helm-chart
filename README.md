# Seafile-Helm-Chart

This is a public repository for storing charts related to quick deployment of Seafile using ***Helm***.

>[!TIP]
>If your K8S environment is planned to be deployed on NFS and you plan to use Nginx-Ingress in a Seafile 12.0 & 13.0 cluster, you can refer to the Forge repository provided by [Aleridia](https://github.com/Aleridia/seafile-helm-chart/tree/main).

## Deployment

### Preparation

- Create namespace

    ```
    kubectl create namespace seafile
    ```

- Create secret

    ```sh
    # for pro/cluster
    kubectl create secret generic seafile-secret --namespace seafile \
        --from-literal=JWT_PRIVATE_KEY='<required>' \
        --from-literal=SEAFILE_MYSQL_DB_PASSWORD='<required>' \
        --from-literal=INIT_SEAFILE_ADMIN_PASSWORD='<required>' \
        --from-literal=INIT_SEAFILE_MYSQL_ROOT_PASSWORD='<required>' \
        --from-literal=REDIS_PASSWORD='' \
        --from-literal=S3_SECRET_KEY='' \
        --from-literal=S3_SSE_C_KEY='' \
        --from-literal=SEASEARCH_TOKEN='' \
        --from-literal=ELASTICSEARCH_PASSWORD=''

    # for ce
    kubectl create secret generic seafile-secret --namespace seafile \
        --from-literal=JWT_PRIVATE_KEY='<required>' \
        --from-literal=SEAFILE_MYSQL_DB_PASSWORD='<required>' \
        --from-literal=INIT_SEAFILE_ADMIN_PASSWORD='<required>' \
        --from-literal=INIT_SEAFILE_MYSQL_ROOT_PASSWORD='<required>' \
        --from-literal=REDIS_PASSWORD=''
    ```

    where `JWT_PRIVATE_KEY` can be generated with `pwgen -s 40 1`

## Install Seafile helm chart

- Copy and modify the `my-values.yaml` according to your configurations

    ```sh
    wget -O my-values.yaml https://haiwen.github.io/seafile-helm-chart/values/latest/cluster.yaml

    nano my-values.yaml
    ```

>[!TIP]
>- Please go [here](https://github.com/haiwen/seafile-helm-chart/tree/main/repo) to view the list of `chartVersion`
>- It is not necessary to use the `my-values.yaml` we provided (i.e., you can create an empty `my-values.yaml` and add the required fields, as the others have defined default values in our chart), because it destroys the flexibility of deploying with Helm, but it contains some examples of how Seafile Helm Chart reads these configurations, as well as all the environment variables and secret variables that can be read directly.

- To install the chart use the following:

    ```sh
    helm repo add seafile https://haiwen.github.io/seafile-helm-chart/repo
    helm upgrade --install seafile seafile/<ce, pro, cluster> --version <release version> --namespace seafile --create-namespace --values my-values.yaml
    ```

>[!TIP]
>- The default service type of Seafile is ***ClusterIP***. You need to use an appropriate ingress strategy to make Seafile accessible from the external network.
>- After the first-time startup, you can remove all initial variables (i.e., `INIT_*`) and set `initMode` to `false`.

>[!NOTE]
>- For `pro` edition, you should modify the hostname of ***Memcached*** / ***Redis*** and search backends (SeaSearch / Elasticsearch) if enabled after first-time startup according to [here](https://manual.seafile.com/latest/setup/k8s_single_node/#start-seafile-server), then restart the instances by running:
>   ```sh
>   kubectl delete pod seafile -n seafile
>   ```
>- For `cluster`, you should disable `initMode` (i.e., set to `false`) after first-time startup, then upgrade the chart:
>   ```sh
>   helm upgrade seafile seafile/cluster --version <release version> --namespace seafile  --values my-values.yaml
>   ```

### Use an existing PVC (since 14.0)

For CE, Pro, or Cluster, create and bind a PVC in the same namespace as your Helm release, then set its **PVC name** (not the PV name) in your values:

```yaml
seafile:
  configs:
    seafileDataVolume:
      existingClaim: seafile-nfs-pvc
```

The chart mounts the claim at `/shared` without creating a PVC or running the `set-ownership` init container. Make sure the volume is writable by Seafile before deploying. Cluster mounts the same claim in the frontend and backend; use `ReadWriteMany` if they can run on different nodes. `existingClaim` takes precedence over `disablePVC`, and settings for the chart-created PVC (such as `storage` and `storageClassName`) do not apply.

> [!WARNING]
> When switching an existing release from a chart-managed PVC, Helm may delete the old PVC during the upgrade. Before switching, back up your data, verify the old PV's reclaim policy, and migrate the data to the external claim. Setting `existingClaim` does not migrate data or transfer ownership of an existing chart-managed PVC.

## Version Control

By default, it will follow the latest Chart and the latest Seafile. If you want to use a different version of Seafile, you can use the following command to control the version:

```sh
helm upgrade --install seafile seafile/ce --namespace seafile --create-namespace --values my-values.yaml --version 1.0
```

and roll back to an old version by:

```sh
helm rollback seafile -n seafile <revision>
```

## Uninstall Seafile Helm Chart

```sh
helm delete seafile --namespace seafile
```


## Migration notes (13.0 → 14.0)

- Secret keys must match container env names: use `S3_SECRET_KEY` / `S3_SSE_C_KEY` / `REDIS_PASSWORD` (do **not** use `INIT_S3_SECRET_KEY`).
- Pro/Cluster may also store `SEASEARCH_TOKEN` and `ELASTICSEARCH_PASSWORD` in the same `seafile-secret`.
- Cluster no longer uses `CLUSTER_INIT_ES_HOST` / `CLUSTER_INIT_ES_PORT`. Configure search via `ENABLE_SEARCH`, `SEARCH_ENGINE`, and `SEASEARCH_*` / `ELASTICSEARCH_*` instead.
- `ENABLE_FACE_RECOGNITION` has been removed from chart values (14.0).
