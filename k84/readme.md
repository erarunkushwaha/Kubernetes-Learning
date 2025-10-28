Create a manifest that starts two pods which share the same volume

kubectl logs -f <pod-name>

kubectl logs -f <pod-name> -c= <container-name> # for specific container

mertic server: for local : add in args

- --kubelet-insecure-tls
- --kubelet-preferred-address-types=InternalIP,Hostname,ExternalIP

restart metrics server:

kubectl rollout restart deployment metrics-server -n kube-system
