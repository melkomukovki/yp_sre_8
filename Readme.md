## Yandex practicum. SRE Course

### Sprint №9

### VM auth spec:
```
Имя ресурса: r-1node-k8s-module-9-2-1082060954
Данные для подключения к виртуальной машине. IP-адрес -- 178.154.216.53.
Приватный ключ: << hidden >>
```

#### Grafana user/pass:
`admin:Rw3rGopkSpPWqCzN9i7Dbiw6vE0BFEHbGggptv4O`

#### Port forwarding:
```
Prometheus:
  kubectl --namespace monitoring port-forward service/mon-kube-prometheus-stack-prometheus 9090:9090

Grafana:
  kubectl --namespace monitoring port-forward service/mon-grafana 80:80
  
Alertmanager:
   kubectl --namespace monitoring port-forward service/mon-kube-prometheus-stack-alertmanager 9093:9093
   
MKDocs:
  kubectl --namespace monitoring port-forward service/mkdocs 63273:80
 
```

#### Telegram Token
```
    Secret deleted from k8s !!!!!!!
```
 