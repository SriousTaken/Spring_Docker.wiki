* Prometheus reads from "<service_name>:<service_port>/actuator/prometheus", which is set in the prometheus.yml used when helm installs Prometheus

* Grafana uses Prometheus-Service as data source by referencing "http://prometheus-server:80.