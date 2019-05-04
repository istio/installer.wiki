This summarizes one of the proposals in Environments WG on how to provide easy installation 
for demo with the new installer.

# The easy option 

The easy installation assumes a clean cluster, without Istio
installed. Upgrading from previous demo installers is not supported, nor installing a full Istio without 
removing the demo installer. 

A user who wants to use an istio similar with 1.1 demo will only need to type:

```
  kubectl apply -k github.com/istio/installer/test/demo
```

To uninstall:

```
  kubectl delete all -n istio-system -l istio-profile=demo
  kubectl delete ValidatingWebhookConfiguration  istio-galley
  kubectl delete MutatingWebhookConfiguration istio-sidecar-injector-istio-system
  kubectl delete ns istio-system
```

The uninstall steps above will not remove the CRDs. To also delete the CRDs - which will delete any user config
using the CRDs:

```
    kubectl delete crds -l istio-profile=demo
```
# Harder 

A slightly harder install allows testing a new release of Istio alongside an existing install, or 
installing the demo and then installing a 'production' version of Istio. 

It involves 4 steps:

1. Install the current CRDs. We are not making backward incompatible changes - this will make sure any new 
CRD is registered with k8s. This step is also the first step of a 'production' install of Istio.

```
  kubectl apply -k github.com/istio/installer/crds

```

2. Install or kustomize the CA. This is the second step of a 'production' install - Istio requires a single  
root CA in istio-system for the entire mesh. 

WIP: If you have a 1.1 or 1.0 istio installed in istio-system, this step is optional, after we fix generating
self-signed certs for the webhooks.

```
  kubectl apply -k github.com/istio/kustomize/citadel
```
3. Optional. Install Galley validation in istio-system. If you have an existing istio installation, it is
not recommended as it will interfere with the running Istio.

```
  kubectl apply -k github.com/istio/kustomize/validation
```

4. Install the Istio demo environment in istio-testing:

```
  kubectl apply -k github.com/istio/test/demo/istio-testing
```

At the end of this, you will have an istio environment including all control plane components in
istio-testing namespace. You can install bookinfo or other applications by either labeling the 
namespace with 'istio-env: istio-testing' or running istioctl

```
istioctl apply -i istio-testing kube-inject ...
```

Cleanup: 

```
kubectl delete ns istio-testing
kubectl delete ValidatingWebhookConfiguration  istio-galley
kubectl delete MutatingWebhookConfiguration istio-sidecar-injector-istio-testing
  
```


# TODO
- demo with separate namespace (citadel still needs to be in istio-system)
- fix citadel to allow it to include/exclude namespaces
- check how much customization can be done to the demo