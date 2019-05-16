This summarizes one of the proposals in Environments WG on how to provide easy installation 
for demo with the new installer.

# The easy option - no pre-existing Istio

The easy installation assumes a clean cluster, without Istio installed. Upgrading from previous demo installers is not supported, nor installing a full Istio without removing the demo installer. 

A user who wants to use an istio similar with 1.1 demo will only need to type:

```
  kubectl apply -k github.com/istio/installer/crds
  kubectl apply -k github.com/istio/installer/test/demo
```

To uninstall:

```
  kubectl delete ns istio-system
  kubectl delete ValidatingWebhookConfiguration  istio-galley
  kubectl delete MutatingWebhookConfiguration istio-sidecar-injector-istio-system
  kubectl delete crds -l istio-profile=demo
```

# Installing the 1.2 demo - with an existing Istio

This should be used if you have a cluster that runs Istio 1.0 or 1.1, and you want to test 
Istio 1.2, in preparation for an upgrade. 

1. Install the current CRDs. We are not making backward incompatible changes - this will make sure any new 
CRD is registered with k8s. This step is also the first step of a 'production' install of Istio 1.2

```
  kubectl apply -k github.com/istio/installer/crds
```

2. Install the Istio demo environment in istio-testing:

```
  kubectl apply -k github.com/istio/test/demo/istio-testing
```

At the end of this, you will have an istio environment including all 1.2 control plane components in
istio-testing namespace. 

You can install bookinfo or other applications by either labeling the 
namespace with 'istio-env: istio-testing' or running istioctl

```
istioctl apply -i istio-testing kube-inject ...
```

Cleanup: 

```
kubectl delete ns istio-testing
kubectl delete MutatingWebhookConfiguration istio-sidecar-injector-istio-testing  
```


# TODO
- demo with separate namespace (citadel still needs to be in istio-system)
- fix citadel to allow it to include/exclude namespaces
- check how much customization can be done to the demo