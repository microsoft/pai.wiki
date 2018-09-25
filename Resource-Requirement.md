# CPU & memory requirement for a Singlbox

For SingleBox installation, we reserve 40G memory for OS and Kubernetes, memory for user jobs is `total_mem - 40g`.

For cluster installation, each PAI-Worker reserve 12G memory for OS and K8S, memory for user jobs is `total_mem - 12g`.

|  Namespace   | Kind        | Name                                       | Memory Requests/G | Memory Limits/G | CPU Requests/core | CPU Limits/core | QosClass   | Master/Worker     |
|-------------|-------------|--------------------------------------------|-------------------|-----------------|-------------------|-----------------|------------|-------------------|
| kube-system | Static Pod  | kube-scheduler                             | 1                 | 1               | 1                 | 1               | Guaranteed | Master            |
| kube-system | Static Pod  | kube-controller-manager                    | 1                 | 1               | 1                 | 1               | Guaranteed | Master            |
| kube-system | Static Pod  | kube-apiserver                             | 1                 | 1               | 1                 | 1               | Guaranteed | Master            |
| kube-system | Deployments | kubernetes-dashboard                       | 1                 | 3               | 0.5               | 1               | Burstable  | Master            |
| kube-system | Daemon Sets | kube-proxy                                 | N/A               | N/A             | N/A               | N/A             | BestEffort | Master            |
| default     | Static Pod  | etcd                                       | 1                 | 1               | 1                 | 1               | Guaranteed | Master            |
| Total       |             |                                            | 5                 | 7               | 4.5               | 5               |            |                   |
|             |             |                                            |                   |                 |                   |                 |            |                   |
| default     | Daemon Sets | frameworklauncher                          | 4                 | 4               | N/A               | N/A             | Burstable  | Master            |
| default     | Daemon Sets | hadoop-name-node                           | 8                 | 8               | N/A               | N/A             | Burstable  | Master            |
| default     | Daemon Sets | hadoop-jobhistory-service                  | 1                 | 2               | N/A               | N/A             | Burstable  | Master            |
| default     | Daemon Sets | hadoop-resource-manager                    | 8                 | 8               | N/A               | N/A             | Burstable  | Master            |
| default     | Daemon Sets | pylon                                      | 1                 | 1               | N/A               | N/A             | Burstable  | Master            |
| default     | Daemon Sets | rest-server                                | 0.5               | 0.5             | N/A               | N/A             | Burstable  | Master            |
| default     | Daemon Sets | webportal                                  | 0.5               | 0.5             | N/A               | N/A             | Burstable  | Master            |
| default     | Daemon Sets | zookeeper                                  | 2                 | 2               | 1                 | 1               | Guaranteed | Master            |
| default     | Deployments | end-to-end-test-deployment                 | N/A               | N/A             | N/A               | N/A             | BestEffort | Master            |
| default     | Deployments | grafana                                    | 0.25              | 0.25            | N/A               | N/A             | Burstable  | Master            |
| default     | Deployments | prometheus                                 | 0.25              | 0.25            | N/A               | N/A             | Burstable  | Master            |
| default     | Deployments | watchdog                                   | 0.25              | 0.25            | N/A               | N/A             | Burstable  | Master (optional) |
| default     | Daemon Sets | drivers                                    | 0.25              | 0.25            | N/A               | N/A             | Burstable  | Worker & Worker   |
| default     | Daemon Sets | node-exporter(node-exporter, gpu-exporter) | 0.25              | 0.25            | N/A               | N/A             | Burstable  | Master & Worker   |
| default     | Daemon Sets | hadoop-data-node                           | 1                 | 1               | N/A               | N/A             | Burstable  | Worker            |
| default     | Daemon Sets | hadoop-node-manager                        | 4                 | 4               | N/A               | N/A             | Burstable  | Worker            |
| Total       |             |                                            | 31.25             | 32.25           | 1                 | 1               |            |                   |
|             |             |                                            |                   |                 |                   |                 |            |                   |
|             |             |                                            |                   |                 |                   |                 |            |                   |
| Sum         |             |                                            | 36.25             | 39.25           | 5.5               | 6               |            |                   |