# Command Line locally

```bash
go run main.go --volume-dir=practices:E:\practices
```

![](https://raw.githubusercontent.com/mnadeem/volume_exporter/master/docs/img/run_command_line.png)

![](https://github.com/mnadeem/volume_exporter/blob/master/docs/img/metrics_command_line.png)

# Docker Locally

```bash
 docker run  -p 9889:9888 -it mnadeem/volume_exporter --volume-dir=bin:/bin
```

![](https://github.com/mnadeem/volume_exporter/blob/master/docs/img/docker_run.png?raw=true)

![](https://github.com/mnadeem/volume_exporter/blob/master/docs/img/metrics_docker_run.png?raw=true)

# Deploy It in Cloud

Add as a sidecar

```
          - name: prometheus-config
            mountPath: /etc/prometheus
            readOnly: true
        - name: volume-exporter
          image:  mnadeem/volume_exporter
          imagePullPolicy: "Always"
          args:
            - --volume-dir=prometheus:/prometheus
          ports:
          - name: metrics-volume
            containerPort: 9888
          volumeMounts:
          - mountPath: /prometheus
            name: prometheus-data
            readOnly: true
        restartPolicy: Always
        volumes:
          - name: prometheus-config
            configMap:
              defaultMode: 420
              name: prometheus

    volumeClaimTemplates:
    - metadata:
        name: prometheus-data
      spec:
        accessModes: [ "ReadWriteOnce" ]
        resources:
          requests:
            storage: 15Gi
```

![](https://github.com/mnadeem/volume_exporter/blob/master/docs/img/metrics_cloud1.png?raw=true)

![](https://github.com/mnadeem/volume_exporter/blob/master/docs/img/metrics_cloud2.png?raw=true)

![](https://github.com/mnadeem/volume_exporter/blob/master/docs/img/metrics_cloud3.png?raw=true)
