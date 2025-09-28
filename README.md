# 📘 Persistent Prometheus Task

## 1. Install the repo

already done from the lecture

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

## 2. Prepare a Custom Values File

to keep prom presistent we do this in `values.yaml`

```yaml
prometheus:
  prometheusSpec:
    storageSpec:
      volumeClaimTemplate:
        spec:
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 20Gi
```

but i also made grafana presistent (not the best way)

```yaml
grafana:
  persistence:
    enabled: true
    accessModes: ["ReadWriteOnce"]
    size: 5Gi
  initChownData:
    enabled: false
```

## 3. Render Templates Before and After

```bash
helm template my-kps prometheus-community/kube-prometheus-stack -f values.yaml > after.yaml

helm template my-kps prometheus-community/kube-prometheus-stack > before.yaml
```

Now run a diff:

```bash
code --diff before.yaml after.yaml  
```

![alt text](images/{DC4BAAA3-DA85-45E0-80D1-B45AB73FD62C}.png)
![alt text](images/{AD4FF6EF-9567-485D-8DF0-E7602410F81E}.png)

This confirms persistence was added via a PVC request.

## 5. Install the Chart

```bash
helm install monitoring prometheus-community/kube-prometheus-stack -n default -f values.yaml
```

## 6. Verify Persistent Storage

Check the PersistentVolumeClaim (PVC) for Prometheus:

```bash
kubectl get pvc -n default
```

![alt text](images/{14F2A86F-7185-4BEB-918F-6A0C2B87BD49}.png)

Prometheus now stores metrics persistently, so data will not be lost if the pod restarts.

## 7. See Data Stored

i did this from 2 days so i should have the data of the time it was running at

we need to export grafana and prometheus to ports (to use them on localhost)

```bash
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 -n default
kubectl port-forward svc/monitoring-grafana 3000:80 -n default
 ```

we can see it has data in the pase 2 days :D (the stats are for 1 week)
![alt text](images/{034A0610-5798-4B2A-9D40-14DF393562C9}.png)

## 8. Add local prometheus and dashboard in the yaml file

we add a configmap from the json file of the dashboard we want to use

(<https://grafana.com/grafana/dashboards/1860-node-exporter-full/>)

```bash
kubectl create configmap grafana-custom-dashboard --from-file=1860_rev41.json -n default
```

then we add a new datasource and dashboard in the grafana part in the `values.yaml` file
in the url i put the minikube ip because its the local host i have for this project and i mapped prometheus (the local one not in pods) to 9091 for no conflicts

```yaml
additionalDataSources:
      - name: Prometheus-Secondary
        type: prometheus
        url: http://192.168.49.2:9091   
        access: proxy
        isDefault: false

  dashboardsConfigMaps:
    default: "grafana-custom-dashboard"
```

then we upgrade

```bash
helm upgrade monitoring prometheus-community/kube-prometheus-stack -n default -f values.yaml
```

export ports again

```bash
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 -n default
kubectl port-forward svc/monitoring-grafana 3000:80 -n default
 ```

and now we got the datasource and dashboard

![alt text](images/{65E7AC75-71A1-4722-BBBE-950FE60AB945}.png)

![alt text](images/{20B385B6-0F1D-48D6-A9AB-7AC90105BBD7}.png)

we can also see the data stored from 2 days (presistent data :D)
![alt text](images/{D762C218-2514-41AF-A49F-237E3FE17B57}.png)
