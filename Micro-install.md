1. Install Istio CRDs: ```kubectl apply -k github.com/istio/installer/crds```

2. Install micro profile: ```kubectl apply -k github.com/istio/installer/kustomize/micro```

The profile will run only Pilot and Ingress gateway, in istio-micro namespace. 
There is no automatic injection, telemetry or Istio certificate management. 

It is recommended to only run this profile in production if the network CNI plugin has 
built-in encryption ( IPSec, Wireguard, or other secure VPC solutions), since Istio 
mtls is not configured by default. 

The installed ingress can work with non-Istio workloads. To inject a sidecar, use:

```
istioctl kube-inject -f .../servicesToBeInjected.yaml \
		-n istio-micro \
		--meshConfigFile mesh.yaml \
		--valuesFile values.yaml \
		--injectConfigFile istio-control/istio-autoinject/files/injection-template.yaml \
	 | kubectl apply -n simple-micro -f -
```

Users can also optionally add Prometheus/Grafana. 

