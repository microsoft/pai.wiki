# CPU & memory requirements for a SingleBox

| Namespace   | Kind        | Name                                       | Memory Requests/G | Memory Limits/G | CPU Requests/core | CPU Limits/core | QosClass   |
|-------------|-------------|--------------------------------------------|-------------------|-----------------|-------------------|-----------------|------------|
| kube-system | Static Pod  | kube-scheduler                             | 1                 | 1               | 1                 | 1               | Guaranteed |
| kube-system | Static Pod  | kube-controller-manager                    | 1                 | 1               | 1                 | 1               | Guaranteed |
| kube-system | Static Pod  | kube-apiserver                             | 1                 | 1               | 1                 | 1               | Guaranteed |
| kube-system | Deployments | kubernetes-dashboard                       | 1                 | 3               | 0.5               | 1               | Burstable  |
| kube-system | Daemon Sets | kube-proxy                                 | N/A               | N/A             | N/A               | N/A             | BestEffort |
| default     | Static Pod  | etcd                                       | 1                 | 1               | 1                 | 1               | Guaranteed |
| Total       |             |                                            | 5                 | 7               | 4.5               | 5               |            |
|             |             |                                            |                   |                 |                   |                 |            |
| default     | Daemon Sets | drivers                                    | 1                 | 1               | N/A               | N/A             | Burstable  |
| default     | Daemon Sets | frameworklauncher                          | 4                 | 4               | N/A               | N/A             | Burstable  |
| default     | Daemon Sets | hadoop-data-node                           | 1                 | 1               | N/A               | N/A             | Burstable  |
| default     | Daemon Sets | hadoop-name-node                           | 4                 | 4               | N/A               | N/A             | Burstable  |
| default     | Daemon Sets | hadoop-jobhistory-service                  | 1                 | 1               | N/A               | N/A             | Burstable  |
| default     | Daemon Sets | hadoop-node-manager                        | 4                 | 4               | N/A               | N/A             | Burstable  |
| default     | Daemon Sets | hadoop-resource-manager                    | 16                | 16              | N/A               | N/A             | Burstable  |
| default     | Daemon Sets | node-exporter(node-exporter, gpu-exporter) | 2                 | 2               | N/A               | N/A             | Burstable  |
| default     | Daemon Sets | pylon                                      | 1                 | 1               | N/A               | N/A             | Burstable  |
| default     | Daemon Sets | rest-server                                | 2                 | 2               | N/A               | N/A             | Burstable  |
| default     | Daemon Sets | webportal                                  | 1                 | 1               | N/A               | N/A             | Burstable  |
| default     | Daemon Sets | zookeeper                                  | 1                 | 1               | 1                 | 1               | Guaranteed |
| default     | Deployments | end-to-end-test-deployment                 | N/A               | N/A             | N/A               | N/A             | BestEffort |
| default     | Deployments | grafana                                    | 1                 | 1               | N/A               | N/A             | Burstable  |
| default     | Deployments | prometheus                                 | 1                 | 1               | N/A               | N/A             | Burstable  |
| default     | Deployments | watchdog                                   | 1                 | 1               | N/A               | N/A             | Burstable  |
| Total       |             |                                            | 41                | 41              | 1                 | 1               |            |
|             |             |                                            |                   |                 |                   |                 |            |
|             |             |                                            |                   |                 |                   |                 |            |
| Sum         |             |                                            | 46                | 48              | 5.5               | 6               |            |