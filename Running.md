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

