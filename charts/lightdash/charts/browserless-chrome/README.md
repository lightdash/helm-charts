# browserless-chrome

![Version: 0.0.6](https://img.shields.io/badge/Version-0.0.6-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 1.48.0](https://img.shields.io/badge/AppVersion-1.48.0-informational?style=flat-square)

Chrome as a service container. Bring your own hardware or cloud.

**Homepage:** <https://www.browserless.io/>

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| sagikazarmark | mark.sagikazar@gmail.com | https://sagikazarmark.hu |

## Source Code

* <https://github.com/browserless/chrome>
* <https://github.com/sagikazarmark/helm-charts/tree/master/charts/browserless-chrome>

## Requirements

Kubernetes: `>=1.16.0-0`

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` | [Affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity) configuration. See the [API reference](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#scheduling) for details. |
| autoscaling | object | Disabled by default. | Autoscaling configuration (see [values.yaml](values.yaml) for details). |
| env | object | `{}` | Additional environment variables passed directly to containers. See the [API reference](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#environment-variables) for details. |
| envFrom | list | `[]` | Additional environment variables mounted from [secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-secrets-as-environment-variables) or [config maps](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/#configure-all-key-value-pairs-in-a-configmap-as-container-environment-variables). See the [API reference](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#environment-variables) for details. |
| fullnameOverride | string | `""` | A name to substitute for the full names of resources. |
| image.pullPolicy | string | `"IfNotPresent"` | [Image pull policy](https://kubernetes.io/docs/concepts/containers/images/#updating-images) for updating already existing images on a node. |
| image.repository | string | `"browserless/chrome"` | Name of the image repository to pull the container image from. |
| image.tag | string | `""` | Image tag override for the default value (chart appVersion). |
| imagePullSecrets | list | `[]` | Reference to one or more secrets to be used when [pulling images](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/#create-a-pod-that-uses-your-secret) (from private registries). |
| livenessProbe | object | `{"tcpSocket":{"port":"http"}}` | Container [liveness probe](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/). |
| nameOverride | string | `""` | A name in place of the chart name for `app:` labels. |
| networkPolicy.additionalIngress | list | `[]` | Additional ingress rules. |
| networkPolicy.egress.additionalEgress | list | `[]` | Additional egress rules. |
| networkPolicy.egress.blockedCIDRs | list | `["10.0.0.0/8","172.16.0.0/12","192.168.0.0/16","169.254.0.0/16","100.64.0.0/10"]` | IPv4 ranges the browser may not reach on TCP 80/443: private, link-local (cloud metadata servers) and shared address ranges. Setting this replaces the whole list. Add the cluster's Service and Pod ranges when they are not private (e.g. GKE's default Service range `34.118.224.0/20`). A public control-plane endpoint is not covered. |
| networkPolicy.egress.dnsCIDRs | list | `[]` | Addresses the browser may send DNS to, e.g. a node-local DNS cache (`169.254.20.10/32`). |
| networkPolicy.egress.dnsNamespaceSelector | object | `{"matchLabels":{"kubernetes.io/metadata.name":"kube-system"}}` | Namespaces the browser may send DNS (UDP and TCP 53) to. Keep this even when `dnsCIDRs` is set: on some network plugins (e.g. GKE Dataplane V2 with NodeLocal DNSCache) this rule is what lets DNS through. Overrides merge with this default, so to select by another label, also set `kubernetes.io/metadata.name: null`. |
| networkPolicy.egress.enabled | bool | `false` | Also restrict what the browser can connect to: DNS, and TCP 80/443 to IPv4 addresses outside `blockedCIDRs`. Everything else is blocked, including all IPv6 traffic. Off by default, because a DNS rule that does not match the cluster breaks rendering. The browser loads Lightdash through `SITE_URL`, or `INTERNAL_LIGHTDASH_HOST` when set. Allow it with `additionalEgress` when that is an in-cluster address (e.g. the backend Service on port 8080), a private load balancer address, a port other than 80/443, or a public address the cluster routes straight to pods (an in-cluster LoadBalancer Service). |
| networkPolicy.enabled | bool | `true` | Allow ingress to the browser only on TCP 3000 and only from this release's Lightdash pods (backend, scheduler and workers). Anything else that calls the browser is cut off: another release sharing it, a LoadBalancer or NodePort Service in front of it, a service mesh's own ports. Allow those with `additionalIngress`. |
| networkPolicy.nodeCIDRs | list | `[]` | Node CIDRs allowed to reach the browser, for network plugins (e.g. some Cilium setups) that identify cross-node pod traffic as node traffic. |
| nodeSelector | object | `{}` | [Node selector](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#nodeselector) configuration. |
| podAnnotations | object | `{}` | Annotations to be added to pods. |
| podLabels | object | `{}` | Labels to be added to pods. |
| podSecurityContext | object | `{}` | Pod [security context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/#set-the-security-context-for-a-pod). See the [API reference](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#security-context) for details. |
| readinessProbe | object | `{"tcpSocket":{"port":"http"}}` | Container readiness probe. A TCP check, because `/pressure` answers 401 without the token once `TOKEN` is set. |
| replicaCount | int | `1` | Number of replicas (pods) to launch. |
| resources | object | No requests or limits. | Container resource [requests and limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/). See the [API reference](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#resources) for details. |
| securityContext | object | `{}` | Container [security context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/#set-the-security-context-for-a-container). See the [API reference](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#security-context-1) for details. |
| service.annotations | object | `{}` | Annotations to be added to the service. |
| service.externalTrafficPolicy | string | `nil` | Route external traffic to node-local or cluster-wide endoints. Useful for [preserving the client source IP](https://kubernetes.io/docs/tasks/access-application-cluster/create-external-load-balancer/#preserving-the-client-source-ip). |
| service.loadBalancerIP | string | `nil` | Only applies when the service type is LoadBalancer. Load balancer will get created with the IP specified in this field. |
| service.loadBalancerSourceRanges | list | `[]` | (list) If specified (and supported by the cloud provider), traffic through the load balancer will be restricted to the specified client IPs. Valid values are IP CIDR blocks. |
| service.nodePort | int | `nil` | Service node port (when applicable). |
| service.port | int | `80` | Service port. |
| service.type | string | `"ClusterIP"` | Kubernetes [service type](https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types). |
| serviceAccount.annotations | object | `{}` | Annotations to be added to the service account. |
| serviceAccount.create | bool | `true` | Enable service account creation. |
| serviceAccount.name | string | `""` | The name of the service account to use. If not set and create is true, a name is generated using the fullname template. |
| tolerations | list | `[]` | [Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) for node taints. See the [API reference](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#scheduling) for details. |
| volumeMounts | list | `[]` | Additional [volume mounts](https://kubernetes.io/docs/tasks/configure-pod-container/configure-volume-storage/). See the [API reference](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#volumes-1) for details. |
| volumes | list | `[]` | Additional storage [volumes](https://kubernetes.io/docs/concepts/storage/volumes/). See the [API reference](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#volumes-1) for details. |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.7.0](https://github.com/norwoodj/helm-docs/releases/v1.7.0)
