Add the following to your alerts rule

```yaml
        - alert: VolumeUsage
          expr: volume_percentage_used > 90
          for: 5m
          labels:
            severity: warning
            service: okd
            scope: infrastructure
          annotations:
            title: High volume usage {{ $value }}
            description: Volume running out (> 90%)

```

Refer [this](https://github.com/mnadeem/openshift-templates/blob/main/prometheus-template.yaml) for detailed example