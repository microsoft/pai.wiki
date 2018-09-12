# CPU & memory requirement

|  namespace  |    kind     |    name                 | memory requests/G | memory limits/G | cpu requests/core | cpu limits/core |  qosClass  |
|:-----------:|-------------|-------------------------|:-----------------:|:---------------:|:-----------------:|:---------------:|:----------:|
| kube-system | static pod  | kube-scheduler          |         1         |        1        |         1         |        1        | Guaranteed |
| kube-system | static pod  | kube-controller-manager |         1         |        1        |         1         |        1        | Guaranteed |
| kube-system | static pod  | kube-apiserver          |         1         |        1        |         1         |        1        | Guaranteed |
| kube-system | Deployments | kubernetes-dashboard    |         1         |        3        |        0.5        |        3        |  Burstable |
| kube-system | Daemon Sets | kube-proxy              |        n/a        |       n/a       |        n/a        |       n/a       | BestEffort |
|   default   | static pod  | etcd                    |         1         |        1        |         1         |        1        | Guaranteed |
|    total    |             |                         |         5         |        7        |        4.5        |        7        |            |