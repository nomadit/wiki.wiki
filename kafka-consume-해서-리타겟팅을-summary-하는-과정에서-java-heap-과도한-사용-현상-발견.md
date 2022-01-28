![image](https://user-images.githubusercontent.com/6948150/151535790-34b15789-3283-480c-bde0-890e7c8309c9.png)

helm 설정
```
resources:
  heap:
    xms: 256m
    xmx: 16g
  requests:
    cpu: 1.6
    memory: 256Mi
  limits:
    cpu: 8
    memory: 16Gi

n2c container limit
cpu: 8
memory: 16Gi
n2c pod limit
cpu: 16
memory: 16Gi
```

Kubernetes는 Linux Container를 기반으로 동작한다.
Linux Container는 리소스(CPU, memory, filesystem, network, etc)에 대한 isolation을 지원한다. (cgroups - abbreviated from control groups)
top, free, ps, JVM은 이러한 Linux Container 안에서 동작하게 최적화가 안 되었다.



